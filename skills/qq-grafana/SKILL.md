---
name: qq-grafana
license: Apache-2.0
description: Check, fix, rename and extend Grafana dashboard JSON models (Grafana 8.x) - validates SQL against kb, enforces naming conventions, and exports reports.
---

# QQ Grafana

> **Docs**: https://grafana.com/docs/grafana/latest.md

本技能用于对照 kb 知识库文档，检查、优化并补全 Grafana dashboard JSON model 文件。每次执行时必须先读取相关 kb 文档，再依据其中的业务数据结构和 SQL 规范对 JSON 进行校验和修正。

---

## 项目规范（强制）

- **每次 check 必归档**：在 dashboard 同目录生成带时间戳的 `grafana检查报告-YYYYMMDD-HHMMSS.md`，含基线、kb 路径、完整报告；后续改动以「补充记录」追加，不改写历史行（详见第三步）
- 以磁盘最新 JSON 为基线，禁止回退用户 UI 保存；改动前按版本备份，不覆盖历史备份
- 备份、修复、新增面板/变量都要同步写入当天 `.workbuddy/memory/YYYY-MM-DD.md` 工作日志
- Row/Panel 命名、stat 文本规格、SQL 别名与测试过滤按本技能对应章节执行
- **版本号只在用户明确提出「升级版本/版本号 +1」时才 +1**：常规修复、新增面板/变量、重命名一律保持 `version` 不变，也不主动改 `iteration`；用户未要求时报告中记录基线版本即可
- **Custom 类型变量的选项格式**：`显示文案 : 值`（先 key 后 value，冒号前后各一个空格、逗号前后各一个空格，值在后），例如 `待处理 : -2 , 待补全 : -1 , 待审核 : 0`；禁止写成 `-2:待处理` 这类「值:文案」形式；同时必须写全 `options` 数组（首项 selected=true）与 `current`（selected=true，指向首项）、`queryValue: ""`，详见 2.4 标准配置示例
- **面板数值显示遵循 XIAOMANG 主题**：默认 `decimals=0`，金额/均值类与比率类字段按 `references/theme-xm.md` 的 regex override 设置（详见「主题规范」章节）
- **默认数据仓库为 StarRocks**：SQL 按 StarRocks 方言编写；JSON 字段解析统一用 `get_json_string(表别名.other_info,'$.key')`，禁止 MySQL 的 `JSON_UNQUOTE(JSON_EXTRACT(...))` / `JSON_EXTRACT(...)`（详见「SQL 编写与修复约定」）

## 工作流程

### 第零步：读取当前文件与版本基线

- 每次动手前**重新读取目标 JSON**：用户可能正在 Grafana UI 中编辑并保存，`version` / `iteration` 会在两次操作之间变化。以磁盘上最新版本为准，禁止回退用户的 UI 改动。
- 记录基线：`version`、`iteration`、`uid`、顶层/总面板数、Row 数、面板 id 最大值。
- 修改前按当前版本备份，例如 `grafrna.json.v23.bak`；不要覆盖历史备份。
- 回写时保持格式最小化 diff：先验证 `json.dumps(obj, ensure_ascii=False, indent=2)`（无尾随换行）与原文件一致，再写回。纯文案替换也要先统计出现次数并断言，避免误替。
- 用户要求"全量文案处理"时：先按业务语义确定替换顺序（如 `福袋数`→`次数` 先于 `福袋`→`次数`），并检查 `\uXXXX` 转义写法与顶层 `title`。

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
- 默认数据仓库为 StarRocks，通过 MySQL 协议接入 Grafana，故 `datasource.type` 保持 `mysql`；新增面板时复用同 dashboard 已有数据源 uid（`yC_9d2Pnz` / `girE4EFIz`），不要臆造

#### 2.2 SQL 正确性

对照 kb 中的表结构，逐条检查 `rawSql`：

- 表名、字段名拼写是否正确（尤其注意中文注释 vs 实际字段名）
- JOIN 条件是否使用正确的关联键（见 kb 中各表主键/外键定义）
- 过滤条件是否符合业务语义：
  - 订单类型区分：虚拟订单 `order_type=127 / trans_from='pair_matching'`；实物订单 `trans_from='pair_matching_post'`
  - 订单状态：`ostatus` 枚举含义（0-待支付，1-已支付，-1-已取消）；邮寄单 `active_post.ostatus`（-1-已取消，0-待支付，1-待发货）
  - 邮寄状态：`post_state`（0-未邮寄，1-已邮寄，2-不可邮寄，一般为强行删除）；「已过期」不由 `post_state=2` 表示，需按 `DATE_ADD(active_locker.created_at, INTERVAL 活动主表.post_end_in DAY) < NOW()` 实时计算（已邮寄优先，不判过期）
  - 试玩：`active_duipeng_record.is_trial=1` 不累计抽奖券/不入寄存柜，统计抽取量时必须排除
- T+1 同步表（`active_duipeng_activity`、`active_goods_type12`）不适合用于实时监控；若用于实时场景需加注释说明
- `$__timeFilter` 宏所绑定的时间列是否与实际查询列一致；`rawQuery=true` 时若查询不用时间列，`where` 数组里的 `$__timeFilter` 宏为冗余项，新增面板应设 `where: []`
- SQL 中引用了但 kb 未定义的表，需标记为"待确认"
- 别名规范：`active_duipeng_activity→active_activity`、`active_duipeng_order→active_order`、`active_duipeng_record→active_record`、`active_duipeng_goods→active_goods`；所有字段带表别名
- 凡 JOIN `active_duipeng_activity`，必须带 `not active_activity.title rlike '作废|测试'`
- 一对多关联只做存在性判断时用 `exists (select 1 ...)`，不要 JOIN，否则 `sum` 会因行膨胀而重复
- 多个数据源按同一维度汇总时，先在子查询中 `GROUP BY` 再 `LEFT JOIN`，避免乘积放大
- 自定义奖品名优先：`case when active_goods.goods_name is not null and active_goods.goods_name <> '' then active_goods.goods_name else goods_info.goods_name end`
- JSON 字段解析必须用 StarRocks 函数 `get_json_string(col,'$.key')`（如 `get_json_string(goods_info.other_info,'$.goods_type')`）；出现 `JSON_UNQUOTE(JSON_EXTRACT(...))` 或 `JSON_EXTRACT(...)` 属错误级（StarRocks 不兼容 MySQL JSON 函数）
- 凡按 `sys_goods_label.label_name` 筛选商品关联标签，必须追加 `label_type` 或 `label_desc` 额外条件实现统计去重（同名标签可因 `label_type`/`store_id` 不同命中多行导致行膨胀）；如 `sys_goods_label.label_type = 100 and sys_goods_label.label_desc like '202_IP项目' and sys_goods_label.label_name like '%JYP%'`。同一项目下的 KPI/趋势/TOP10 面板须共用同一组去重条件
- **复制模板后清理旧条件**：基于已有面板复制新建时，须逐行核查 FROM/JOIN/WHERE，删除模板中残留的原标签 JOIN（如 `sys_goods_label`）及 `label_type`/`label_desc`/`label_name` 条件，仅保留新面板自身筛选条件，避免与 `label_id` 形成交集导致无数据
- **口径冲突先审核**：新增分组/面板时，若用户给出的筛选条件（如 `label_id`、`goods_type`、`label_name`、部门/项目名称对应关系）与既有分组、KPI 或 `readme.md` 中的定义冲突，**必须先用问题选择弹窗列出候选（按用户给定值 / 按既有定义 / 其他）让用户审核确认**，确认后再实施并同步 JSON、readme 与检查报告，不得自行假定

#### 2.3 Panel 配置

- `gridPos`：检查行内面板的 `x + w` 总和是否等于 24；相邻面板的 `y` 值是否连续（row 展开后 y 应递增）
- `id`：所有 panel（含折叠行内嵌套 panel）的 `id` 必须全局唯一
- `pluginVersion`：与 dashboard `schemaVersion` 是否一致或兼容
- Row 结构：**展开行不能内嵌 panels**；`collapsed: false` 的 Row 其面板必须是 dashboard 顶层条目、紧跟该 Row 之后，且 Row 不带 `panels` 字段；只有 `collapsed: true` 的 Row 才能把面板放在自己的 `panels` 数组里。两者混用会导致 Grafana 只显示一行且无法保存（详见「Row 结构与保存校验」）
- 嵌套面板的 `gridPos.y` 使用展开后的绝对坐标，从 `row.y + 1` 开始递增；展开行的面板 y 也必须按高度递增，避免与后续 Row 重叠
- `transformations`：
  - `organize` 中 `excludeByName` / `renameByName` / `indexByName` 引用的字段名需与 SQL 实际返回列名吻合
  - `calculateField` 的 `binary.left` / `binary.right` 需与前序 transformation 的输出列名吻合；若 SQL 无来源列（如 `retention_sum`），须移除 calculateField 及 organize/override 中的依赖配置
  - `merge` 要求各 target 的 `format` 均为 `table`
  - 用户在 UI 删除 target 后，organize 常残留幽灵字段；清理 `excludeByName` / `renameByName` / `indexByName` / `fieldConfig.overrides` 中的孤儿项
- `fieldConfig.overrides` 的 `byName` 必须对应实际展示名；stat 字号按「主题规范」章节的 XIAOMANG 两套档位执行（≤4 指标 24/64、>4 指标 24/48），不再固定 24/64

#### 2.4 模板变量（templating）

- `hide: 2` 的变量（如 `trans_from`、`trans_from2`）是否与实际 SQL 中的引用值一致
- 查询型变量（`type: query`）的 `datasource.uid` 是否可用
- `type: textbox` 变量的默认值是否为合理的测试值，生产时是否有使用提示
- 变量已定义但无 SQL 引用属于待完善项；新增分区时可复用（如 `$goods_id`）
- **SQL 引用的变量必须在 `templating.list` 中定义**（新项目/跨看板复制高频问题）：正则扫描所有 `rawSql` 的 `$var` / `${var}`，排除 `__timeFilter`、`__timeGroupAlias` 等 Grafana 内置宏后，逐一核对是否已在 templating 定义；未定义变量（如从福袋看板复制残留的 `trans_from` / `uuid` / `cid`）会导致 Grafana 渲染为空、查询返回零数据，属错误级。同时注意变量已定义但 SQL 硬编码（如已有 `$active_type` 却写 `active_type in (3,4)`）属警告
- `type: custom` 变量选项必须写成 `显示文案 : 值`，冒号前后各一个空格、逗号前后各一个空格（如 `待处理 : -2 , 待补全 : -1`）；写成 `-2:待处理` 属于错误
- **Custom 变量不能只写 `query`**：必须把 `options` 数组逐项写全（每项含 `selected` / `text` / `value`），首项 `selected: true`；`current` 必须指向该首项且 `selected: true`，并带 `queryValue: ""`。`options: []` + `current.selected: false` 会导致 Grafana 无法正确初始化变量显示值
- Custom 变量标准配置示例（Grafana UI 保存后的正确形态）：

```json
{
  "current": { "selected": true, "text": "待处理", "value": "-2" },
  "hide": 0,
  "includeAll": false,
  "label": "审核状态",
  "multi": false,
  "name": "audit_status",
  "options": [
    { "selected": true, "text": "待处理", "value": "-2" },
    { "selected": false, "text": "待补全", "value": "-1" },
    { "selected": false, "text": "待审核", "value": "0" },
    { "selected": false, "text": "已通过", "value": "1" },
    { "selected": false, "text": "已驳回", "value": "2" }
  ],
  "query": "待处理 : -2 , 待补全 : -1 , 待审核 : 0 , 已通过 : 1 , 已驳回 : 2",
  "queryValue": "",
  "skipUrlSync": false,
  "type": "custom"
}
```

#### 2.5 通用字段与命名

- 顶层 `uid` 应为非空且在同 Grafana 实例内唯一
- `title` 不应含有调试/临时标记（如"开发中"、"20261127"）；默认保留并提示，用户明确要求清理时按「命名规范」处理，并在报告中记录
- `schemaVersion` 与 `pluginVersion` 组合是否兼容（Grafana 8.x 对应 schemaVersion 33~36）
- Row 与 Panel 的命名检查见「命名规范」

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

- **每次 check 都必须归档报告到本地文件**，无论用户是否要求：保存到**被检查 dashboard 的同目录**，文件名带时间戳 `grafana检查报告-YYYYMMDD-HHMMSS.md`（如 `grafana检查报告-20261129-194804.md`）；时间戳用 `date` 命令获取，禁止手算
- 归档文件包含：检查基线（uid / version / iteration / 面板数 / 最大 id）、kb 文件路径、完整检查报告（错误/警告/建议/通过项）；对话回复中给摘要即可
- 报告是某个时间点的快照：后续改动以「补充记录」章节追加，**不改写历史行**；每次修复或新增面板/变量都在同一报告里追加一条记录
- 每轮修复在报告中记录：备份文件名、version/iteration 基线、改了哪些 ID、验证结果、未修项

### 第四步：修复 JSON（按需）

用户确认修复范围后，输出修改后的完整 JSON，或仅输出受影响的 panel 片段（大型 dashboard 时优先后者）。修改时：

- 只改有据可查的问题，不做无关重构
- 注释写在 SQL 内：`-- fix: <原因>` / `-- TODO: 需人工确认 - <问题>`；**不要在 JSON 中插入 `//` 注释**，会破坏标准 JSON 导致导入失败
- 按第零步备份、回写、校验；无法确定的值保留 TODO 并列入报告「未修项」

### 第五步：新增分区/面板（按需）

- 先按「命名规范」确定 Row 编码、Emoji、参数括号，再按「Row 结构与保存校验」选择结构
- 新面板 id 取当前最大 id + 1；从同 dashboard 已有同类面板复制最小可用配置（见「Row 结构与保存校验」）
- 新 SQL 必须：字段带别名、排除测试活动、$vars 用单引号包裹、无冗余 `$__timeFilter`、一对多关系用 `exists` 或预聚合
- 新面板的 `organize.renameByName` / `indexByName` 键必须与 SQL 输出列逐一对应，`fieldConfig.overrides.byName` 只能引用重命名后的展示名
- 新增后验证：id 唯一、Row 结构合法、y 不重叠、字段无幽灵、JSON 合法

### 第六步：校验与交付

每轮改动结束前执行：

- [ ] JSON 可解析；`version` / `iteration` / `uid` 与当前磁盘版本一致（未被回退）
- [ ] 面板 id 全局唯一，总面板数符合预期
- [ ] 所有展开 Row 无 `panels` 字段，所有折叠 Row 有嵌套面板
- [ ] 新增/修改面板的 transformation 字段与 SQL 输出列一一对应，无幽灵 override
- [ ] 命名符合规范；目标文案残留为 0（含 `\uXXXX` 形式）
- [ ] 备份存在；报告已追加补充记录；工作日志已追加

---

## 命名规范

### Row

- 格式：`编码 + Emoji + 业务分区名（$系统参数）`
- 编码：`00`（KPI）、`A1~A5`（整体数据）、`B1~B5`（指定活动）、`C2~C5`（指定用户）、`D1`（库存/监控）、`E1`（指定订单）、`F1~F3`（商品/奖品）、`P1~P4`（产品页面）；新增模块顺延字母，不复用已有编码
- Emoji 分区：🎯 KPI、🌍 整体/页面、🎫 活动、👨 用户、📦 订单/监控、🎁 商品奖品
- （）**只放真实系统参数**：`$cid`、`$uuid`、`$lib`、`$order_id`、`$goods_id`、`$group_var`；多参数用 `（$lib / $cid）`
- 禁止把"订单口径""玩法活动口径""20261127"等非参数说明放进（）；临时日期/调试标记须移除
- 无编码的 Row 补上合理编码；Row 标题中的参数写法统一为 `$var`，不用 `${var}`

### Panel

- 格式：`指标 + 维度 + 明细/趋势/概览/核心指标`
- 消除"运营数据""基本数据""成交数据"等含糊标题，以及多个同名为"页面转化漏斗"的重复标题（按页面/分页面/分端/分端活动区分）
- Panel 不重复 Row 中已有的参数括号；仅当原面板带参数（如 `订单量趋势（$group_var）`）或参数是其唯一区分点时保留
- 文案替换：先替长词再替短词（如 `福袋数`→`次数` 后再处理 `福袋`），替换后全文扫描残留

---

## 主题规范（XIAOMANG 面板数值）

面板数值显示统一遵循 [`references/theme-xm.md`](references/theme-xm.md) 定义的 **Panel Value Theme - XIAOMANG**：

- **默认值**：`fieldConfig.defaults.decimals = 0`（未命中 override 的字段一律 0 位小数）
- **Override 1（金额/均值类）**：字段名匹配正则 `.*元.*|.*金额.*|.*平均.*|.*人均.*` → `decimals = 2`、`unit = locale`（Locale format）
- **Override 2（比率类）**：字段名匹配正则 `.*率.*` → `decimals = 2`、`unit = percent`（Percent 0-100；主题文件原文已由用户手动确认为 `Percent (0-100)`，Grafana unit id 为 `percent`）
- **Override 3（进度类，补充）**：字段名匹配正则 `.*进度.*` → `unit = percent`（Percent 0-100）；用于 S1 等含「进度」字段的面板，主题默认 regex 只覆盖「率」，「进度」须单独补登，否则退化为纯数字

对应 `fieldConfig.overrides` 配置结构：

```json
[
  {
    "matcher": { "id": "byRegexp", "options": ".*元.*|.*金额.*|.*平均.*|.*人均.*" },
    "properties": [
      { "id": "decimals", "value": 2 },
      { "id": "unit", "value": "locale" }
    ]
  },
  {
    "matcher": { "id": "byRegexp", "options": ".*率.*" },
    "properties": [
      { "id": "decimals", "value": 2 },
      { "id": "unit", "value": "percent" }
    ]
  },
  {
    "matcher": { "id": "byRegexp", "options": ".*进度.*" },
    "properties": [
      { "id": "unit", "value": "percent" }
    ]
  }
]
```

**Stat 字号档位**（按面板内一行展示的指标数分档，详见 `references/theme-xm.md` 的 Stat Panel Theme）：

| 一行指标数 | 档位 | `options.text.titleSize` | `options.text.valueSize` |
|-----------|------|--------------------------|--------------------------|
| ≤ 4 个 | 大号 | 24 | 64 |
| > 4 个（如 6 / 7） | 中号 | 24 | 48 |

> 注意：「一行几个」指**面板内展示的指标数**，不是 `gridPos.w`。本节取代 2.3 中「stat 统一 title 24 / value 64」的旧口径。

- 应用范围：新增/美化面板默认套用；已有面板若用户未要求改样式则保持原样，check 时把「未套用 XIAOMANG 数值主题」列为 💡 建议

---

## Row 结构与保存校验

| 状态 | 合法结构 | 面板位置 | 常见错误 |
|------|----------|----------|----------|
| `collapsed: true` | Row 内含 `panels: [...]` | 嵌套在 Row 内，`gridPos.y` 为展开后的绝对坐标（从 `row.y+1` 起） | 嵌套面板 y 与 Row 位置明显不符 |
| `collapsed: false` | Row **不带** `panels` 字段 | 面板平铺在 dashboard 顶层，紧跟 Row 之后，y 从 `row.y+1` 起按面板高度递增 | 把面板放进 `row.panels`，导致只显示一行且无法保存 |

- 一个 dashboard 中两种结构可以共存，但**同一 Row 不能混用**
- 拆分为多行时：每行 `h=1, w=24, x=0`；面板 `w=24`，y 按上一面板 `y + h` 递增，避免与下一 Row 重叠
- Grafana 8.x table 面板最小可用配置（新增时按此结构复制）：

```json
{
  "fieldConfig": { "defaults": { "color": {"mode":"thresholds"}, "custom": {"align":"auto","displayMode":"auto","minWidth":60}, "mappings":[], "noValue":"0", "thresholds":{"mode":"absolute","steps":[{"color":"green","value":null},{"color":"red","value":80}]} }, "overrides": [] },
  "gridPos": {"h":14,"w":24,"x":0,"y":38},
  "id": 279,
  "options": {"footer":{"fields":"","reducer":["sum"],"show":false},"showHeader":true,"sortBy":[]},
  "pluginVersion": "8.3.0",
  "targets": [{
    "datasource": {"type":"mysql","uid":"yC_9d2Pnz"},
    "format":"table","group":[],"hide":false,"metricColumn":"none",
    "rawQuery":true,"rawSql":"SELECT ...","refId":"A",
    "select":[[{"params":["floor_id"],"type":"column"}]],
    "table":"sys_special_floor","timeColumn":"created_at","timeColumnType":"timestamp","where":[]
  }],
  "transformations": [{"id":"organize","options":{"excludeByName":{},"indexByName":{},"renameByName":{}}}],
  "title": "商品抽取明细",
  "type": "table"
}
```

---

## SQL 编写与修复约定

- 表别名统一：`active_activity` / `active_order` / `active_record` / `active_goods` / `active_locker` / `active_post_item` / `goods_info` / `users`
- 测试过滤统一：`not active_activity.title rlike '作废|测试'`
- 未知列处理：先对照 kb 找替代（`round_inventory→total_inventory`、`order_time→created_at` 可作为输出别名保留源列 `created_at`）；无替代则删除列并清理 organize / overrides / calculateField 中的依赖
- 一对多关联：
  - 存在性判断（如"活动ID=$cid 的奖品邮寄订单"）用 `exists`
  - 多指标汇总按同一维度分组时，先子查询聚合再 `LEFT JOIN`
- `post_state` 统计：`0-未邮寄 / 1-已邮寄 / 2-不可邮寄（强行删除）`；「已过期」需按 `DATE_ADD(active_locker.created_at, INTERVAL 活动主表.post_end_in DAY) < NOW()` 实时计算（仅对 `post_state=0` 判定，已邮寄优先）；统计"已寄数量"默认与全局 KPI 一致用 `active_locker.post_state=1`；如口径是实物邮寄件数则用 `active_post_item.post_amount`
- 聚合后用 `GROUP BY 1,2,...` 位置引用，兼容 StarRocks（默认）/ MySQL
- JSON 字段解析（StarRocks 默认仓库）：统一 `get_json_string(表别名.other_info,'$.key')`，如 `get_json_string(goods_info.other_info,'$.goods_type')`；判空用 `get_json_string(...) is null` 或 `= ''`，字符串比较统一用单引号；禁止 `JSON_UNQUOTE(JSON_EXTRACT(...))` / `JSON_EXTRACT(...)`
- 商品关联标签名称筛选去重：JOIN `sys_goods_label` 时仅用 `label_name like` 会因同名多标签造成统计重复，必须追加 `label_type` 或 `label_desc` 条件（见 `kb/goods.md`「商品标签名称筛选与去重规范」）
- SQL 内注释用 `-- fix:` / `-- TODO:`，不写 `//`

---

## 常见错误速查

| 错误现象 | 根因 | 修复方向 |
|----------|------|----------|
| 只显示一个 Row、保存失败 | `collapsed: false` 的 Row 内嵌了 `panels` | 面板移到 dashboard 顶层紧跟 Row，移除 Row 的 `panels`；或改为 `collapsed: true` 保留嵌套 |
| 表格显示空数据 | SQL 时间列与 `$__timeFilter` 绑定列不符 | 修正 `timeColumn` 或在 `rawSql` 中去掉无效 WHERE 宏 |
| 折叠行展开后面板 y 轴错位 | 嵌套 panel `gridPos.y` 未随 row 位置重算 | 重新计算各 panel 展开后的绝对 y 值（从 `row.y+1` 起） |
| Stat 面板合并后字段丢失 | `merge` transformation 后 `organize` 引用了不存在的列 | 比对各 target 实际返回列再更新 `renameByName` |
| `calculateField` 结果全为 null | 依赖字段名与前序 transformation 输出不一致，或 SQL 无来源列 | 对齐列名；无来源则移除 calculateField 及 organize/override 依赖 |
| UI 删除 target 后 organize 报错 | `excludeByName` / `renameByName` / `indexByName` 残留幽灵字段 | 清理孤儿字段及对应 override |
| 过滤条件漏掉测试活动排除 | SQL 未加 `not active_activity.title rlike '作废\|测试'` | 参照 kb 中同类查询加上排除条件 |
| 邮寄订单金额/件数被重复计算 | JOIN `active_post_item` 一对多导致行膨胀 | 改用 `exists` 或在子查询中先聚合 |
| 实物/虚拟订单数据混淆 | `trans_from` 变量值与实际业务区分不符 | 对照 kb 中订单类型定义拆分查询 |
| CASE 逻辑写反，null 时返回 null | `is null` 条件与 `else` 分支互换，优先返回了 null 值 | 改为 `is not null and <> ''` 判断，优先返回自定义名称，fallback 到默认名称 |
| 标题含"开发中"/日期/口语化命名 | 临时标记未清理或命名未按规范 | 按「命名规范」重命名 Row/Panel，（）只保留系统参数 |
| 修改后丢失用户 UI 编辑 | 使用了过期的 JSON 副本 | 写前重新读取磁盘文件，基于最新 `version/iteration` 修改，不回退 |
| 导入报错 / 保存失败 | JSON 中插入了 `// fix:` 注释 | 注释只写在 SQL 内（ `-- fix:` ），删除 JSON 行的 `//` |
| StarRocks 执行报函数不存在 | JSON 解析用了 MySQL 的 `JSON_UNQUOTE(JSON_EXTRACT(...))` / `JSON_EXTRACT(...)` | 改为 StarRocks 的 `get_json_string(col,'$.key')`，如 `get_json_string(goods_info.other_info,'$.goods_type')` |
| 按标签名称统计金额/件数被重复放大 | 仅用 `sys_goods_label.label_name like` 命中同名多标签，JOIN 行膨胀 | 追加 `label_type` 或 `label_desc` 限定去重，如 `and sys_goods_label.label_type = 100 and sys_goods_label.label_desc like '202_IP项目'` |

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
- [`references/theme-xm.md`](references/theme-xm.md) — XIAOMANG panel value theme (default decimals + regex overrides for 金额/比率/进度) + stat text size tiers by metric count
