---
code: LY-M-no_intention_rate
title: "无意向占比"
kind: spec
revision: "2026-11-16"
applies_to: []
---
# 无意向占比（no_intention_rate）

## 定义
无意向人数 ÷ 总人数。

## 属性
| 项 | 值 |
|---|---|
| 类型 | 比率 |
| 单位 | 比率 |
| 方向 | 未声明 |
| 漏斗阶段 | 线索-客流转化 |
| 业务目标 | 质量高 |
| 指标层级 | 未列入模版 |
| 可加性 | 任何维度上都不可相加或求平均，只能读取对应行的值 |
| 重算方式 | no_intention_cnt ÷ tagged_cnt |
| 口径状态 | 已有定义 |

## 数据位置与覆盖
| 表 | 列 | 覆盖 |
|---|---|---|
| customer_intention | no_intention_rate | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |
