# Grafana Panel Theme - XIAOMANG

## What is Panel Theme?

A panel theme is a set of visual styles and configurations that define the appearance of panels in a Grafana dashboard. It allows users to customize the look and feel of their dashboards consistently across multiple panels.

---

# Panel Value Theme - XIAOMANG

## default

Decimals = 0

## Override

### Override 1

  1. Fields with name matching regex = .*元.*|.*金额.*|.*平均.*|.*人均.*
  2. override property
  
     1. Standard options > Decimals = 2
     2. Standard options > Unit = Locale format (Grafana unit id: `locale`)


### Override 2

  1. Fields with name matching regex = .*率.*
  2. override property
  
     1. Standard options > Decimals = 2
     2. Standard options > Unit = Percent (0-100) (Grafana unit id: `percent`)


### Override 3（补充，含「进度」字段的面板）

  1. Fields with name matching regex = .*进度.*
  2. override property
  
     1. Standard options > Unit = Percent (0-100) (Grafana unit id: `percent`)

> 说明：Override 3 用于保留 S1 等面板「进度」字段的百分比显示（原 percentunit）。主题默认 regex 仅覆盖「率」，「进度」须单独补登，否则会退化为纯数字。

---

# Stat Panel Theme - XIAOMANG

## Text Size（按面板内一行展示的指标数分档）

| 一行指标数 | 档位 | Title font size | Value font size |
|-----------|------|-----------------|-----------------|
| 4 个 | 大号 | 24 | 64 |
| 6 个 | 中号 | 24 | 48 |

判定规则：面板内展示指标数 ≤ 4 用大号；> 4（如 6 / 7 个）用中号。写入 `options.text = {"titleSize": 24, "valueSize": 64 或 48}`。

## 数值格式

Stat 面板数值格式沿用 Panel Value Theme - XIAOMANG：默认 `decimals=0`；金额/均值类字段 override → `decimals=2` + `locale`；比率类 → `decimals=2` + `percent`；含「进度」字段额外补 `.*进度.* → percent`。
