---
name: qq-grafana
license: Apache-2.0
description: Check and write Grafana JSON Model.
---

# QQ Grafana

> **Docs**: https://grafana.com/docs/grafana/latest.md

本技能用于对照 kb 知识库文档，检查、优化并补全 Grafana dashboard JSON model 文件。每次执行时必须先读取相关 kb 文档，再依据其中的业务数据结构和 SQL 规范对 JSON 进行校验和修正。

---

## 工作流程

### 第一步：读取 kb 文档

找到与当前 dashboard 对应的 kb 文件，查找顺序：

1. **workspace 根目录**下的 `kb/` 目录（优先，例如 `/path/to/project/kb/pair-marching-activity.md`）
2. skill 目录下的 `kb/` 目录（备选，例如 `skills/qq-grafana/kb/`）

若两处均不存在对应 kb 文件，报告"kb 文件缺失，无法进行业务 SQL 校验"并继续执行其余检查项。

提取以下内容：

- 核心数据表及其 schema（字段名、字段类型、含义）
- 关键业务逻辑：订单类型、状态枚举、跨库 JOIN 关系
- 同步规则（T+1 / 实时同步）及其对查询的影响

### 第二步：检查 JSON Model

逐项核查以下问题，并记录每条问题的：
- 面板 `id`
- 面板 `title`（panel 的 `title` 字段值）
- 面板 `type`（panel 的 `type` 字段值）
- 问题所在 JSON 行号（通过逐行扫描 JSON 文件定位，格式如 `L97`、`L2228`）

#### 2.1 数据源（datasource）

- `datasource.uid` 与面板所查询的库（mgeact / mg_ecom / xm 等）是否匹配
- 同一 panel 内多个 target 若查不同库，需使用 `-- Mixed --` datasource
- 旧式字符串写法（`"datasource": "-- Grafana --"`）应升级为对象形式

#### 2.2 SQL 正确性

对照 kb 中的表结构，逐条检查 `rawSql`：

- 表名、字段名拼写是否正确（尤其注意中文注释 vs 实际字段名）
- JOIN 条件是否使用正确的关联键（见 kb 中各表主键/外键定义）
- 过滤条件是否符合业务语义：
  - 订单类型区分：虚拟订单 `order_type=127 / trans_from='pair_matching'`；实物订单 `trans_from='pair_matching_post'`
  - 订单状态：`ostatus` 枚举含义（0-待支付，1-已支付，-1-已取消）
  - 过期/邮寄状态：`post_state`（0-未邮寄，1-已邮寄，2-已过期）
- T+1 同步表（`active_duipeng_activity`、`active_goods_type12`）不适合用于实时监控；若用于实时场景需加注释说明
- `$__timeFilter` 宏所绑定的时间列是否与实际查询列一致；`rawQuery=true` 时若查询不用时间列，`where` 数组里的 `$__timeFilter` 宏为冗余项
- SQL 中引用了但 kb 未定义的表，需标记为"待确认"

#### 2.3 Panel 配置

- `gridPos`：检查行内面板的 `x + w` 总和是否等于 24；相邻面板的 `y` 值是否连续（row 展开后 y 应递增）
- `id`：所有 panel（含折叠行内嵌套 panel）的 `id` 必须全局唯一
- `pluginVersion`：与 dashboard `schemaVersion` 是否一致或兼容
- collapsed row 内嵌套面板的 `gridPos.y` 应从该 row 展开后的行位开始计算，而非 dashboard 顶层的绝对 y 值；若 y 值明显与 row 位置不符，标记为疑似错误
- `transformations`：
  - `organize` 中 `excludeByName` / `renameByName` / `indexByName` 引用的字段名需与 SQL 实际返回列名吻合
  - `calculateField` 的 `binary.left` / `binary.right` 需与前序 transformation 的输出列名吻合
  - `merge` 要求各 target 的 `format` 均为 `table`

#### 2.4 模板变量（templating）

- `hide: 2` 的变量（如 `trans_from`、`trans_from2`）是否与实际 SQL 中的引用值一致
- 查询型变量（`type: query`）的 `datasource.uid` 是否可用
- `type: textbox` 变量的默认值是否为合理的测试值，生产时是否有使用提示

#### 2.5 通用字段

- 顶层 `uid` 应为非空且在同 Grafana 实例内唯一
- `title` 不应含有调试/临时标记（如"开发中"、"20261127"）——若确实是临时标记请保留并注释说明，不自动移除
- `schemaVersion` 与 `pluginVersion` 组合是否兼容（Grafana 8.x 对应 schemaVersion 33~36）

### 第三步：输出检查报告

用以下结构输出，不遗漏任何发现的问题：

```
## 检查报告

### ❌ 错误（影响功能，需修复）
| Panel ID | 标题（title） | 类型（type） | 问题描述 | 问题行号 | 建议修复 |
|----------|--------------|-------------|----------|----------|----------|

### ⚠️ 警告（可能影响功能或可读性）
| Panel ID | 标题（title） | 类型（type） | 问题描述 | 问题行号 | 建议修复 |
|----------|--------------|-------------|----------|----------|----------|

### 💡 建议（可选优化）
| Panel ID | 标题（title） | 类型（type） | 问题描述 | 问题行号 | 建议 |
|----------|--------------|-------------|----------|----------|------|

### ✅ 未发现问题的检查项
（列举已核查且通过的关键项）
```

### 第四步：输出修复后的 JSON（按需）

用户确认修复范围后，输出修改后的完整 JSON，或仅输出受影响的 panel 片段（大型 dashboard 时优先后者）。修改时：

- 只改有据可查的问题，不做无关重构
- 每处修改在 JSON 旁添加 `// fix: <原因>` 行内注释（Grafana 在导入时会忽略注释，不影响使用）
- 若某处无法确定正确值，插入 `// TODO: 需人工确认 - <问题描述>` 占位

---

## 常见错误速查

| 错误现象 | 根因 | 修复方向 |
|----------|------|----------|
| 表格显示空数据 | SQL 时间列与 `$__timeFilter` 绑定列不符 | 修正 `timeColumn` 或在 `rawSql` 中去掉无效 WHERE 宏 |
| 折叠行展开后面板 y 轴错位 | 嵌套 panel `gridPos.y` 未随 row 位置重算 | 重新计算各 panel 展开后的绝对 y 值 |
| Stat 面板合并后字段丢失 | `merge` transformation 后 `organize` 引用了不存在的列 | 比对各 target 实际返回列再更新 `renameByName` |
| `calculateField` 结果全为 null | 依赖字段名与前序 transformation 输出不一致 | 检查列名大小写及中文字符 |
| 过滤条件漏掉测试活动排除 | SQL 未加 `not title rlike '作废\|测试'` | 参照 kb 中同类查询加上排除条件 |
| 实物/虚拟订单数据混淆 | `trans_from` 变量值与实际业务区分不符 | 对照 kb 中订单类型定义拆分查询 |
| CASE 逻辑写反，null 时返回 null | `is null` 条件与 `else` 分支互换，优先返回了 null 值 | 改为 `is not null and <> ''` 判断，优先返回自定义名称，fallback 到默认名称 |

---

## 知识库文件约定

| kb 文件 | 对应 dashboard | 核心表 |
|---------|----------------|--------|
| `kb/pair-marching-activity.md` | 啪嗒碰活动系列 dashboard | `active_duipeng_*`、`active_locker`、`active_post*`、`active_goods_type12` |

新增业务 dashboard 时，先在 `kb/` 目录创建对应文档（包含建表 SQL、字段含义、业务规则），再执行本技能的检查流程。

## References

- [`references/dashboard-json.md`](references/dashboard-json.md) — full dashboard JSON model + template variables + common problems (uid uniqueness, gridPos arithmetic, datasource uid matching)
- [`references/dashboards.md`](references/dashboards.md) — dashboard workflows, settings, variables, annotations, sharing, versions, playlists, and provisioning-as-code
- [`references/datasources.md`](references/datasources.md) — data source setup and query examples for Prometheus, Loki, Tempo, SQL, CloudWatch, and plugins
- [`references/panel-types.md`](references/panel-types.md) — panel-type table + decision guide for picking the right one
- [`references/panels.md`](references/panels.md) — panel editor, visualization options, field config, transformations, query options, inspection, and performance tips
- [`references/alerting.md`](references/alerting.md) — alerting concepts, contact points, notification policies, templates, silences, and common rule examples
- [`references/api.md`](references/api.md) — full Grafana OSS API reference (dashboards, data sources, users, service accounts, annotations) with verification curls and common failure modes
- [`references/config.md`](references/config.md) — `grafana.ini` server / database / SMTP / auth / security / feature-toggle config + restart-required issues
