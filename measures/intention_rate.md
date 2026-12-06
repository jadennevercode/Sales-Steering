---
code: LY-M-intention_rate
title: "有意向人数占比"
kind: spec
revision: "2026-11-16"
applies_to: []
---
# 有意向人数占比（intention_rate）

## 定义
该渠道有意向客户数 ÷ 该渠道具备意向标签的客户总数（总人数）。有意向指 VCIC / AI 外呼解析的 L1“明确有购车意向”，包含高、中、低意向。分母只含已识别意向的客户，不是全部线索人数。渠道效率表该列当前为空，需从客户意向数据表按同期同渠道回填。

## 属性
| 项 | 值 |
|---|---|
| 类型 | 比率 |
| 单位 | 比率 |
| 方向 | 越高越好 |
| 漏斗阶段 | 线索-客流转化 |
| 业务目标 | 质量高 |
| 指标层级 | 二级 |
| 可加性 | 任何维度上都不可相加或求平均，只能读取对应行的值 |
| 重算方式 | intention_cnt ÷ tagged_cnt |
| 口径状态 | 已有定义 |

## 数据位置与覆盖
| 表 | 列 | 覆盖 |
|---|---|---|
| customer_intention | intention_rate | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |
| channel_efficiency | intention_rate | MTD: 全空；YTD: 全空 |

## 注意
channel_efficiency 表该列全空，取数用 customer_intention 表。
