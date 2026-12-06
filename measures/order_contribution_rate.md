---
code: LY-M-order_contribution_rate
title: "订单量贡献%"
kind: spec
revision: "2026-11-16"
applies_to: []
---
# 订单量贡献%（order_contribution_rate）

## 定义
该渠道订单量 ÷ 同期全部渠道订单量 × 100%。平台贡献率合计等于 100%；分母为全渠道总订单（all/all/all）。

## 属性
| 项 | 值 |
|---|---|
| 类型 | 占比 |
| 单位 | 比率 |
| 方向 | 合理范围 |
| 漏斗阶段 | 订单 |
| 业务目标 | 结构合适 |
| 指标层级 | 二级 |
| 可加性 | 任何维度上都不可相加或求平均，只能读取对应行的值 |
| 重算方式 | 该渠道 order_cnt ÷ 同期 ALL 的 order_cnt |
| 口径状态 | 已有定义 |

## 数据位置与覆盖
| 表 | 列 | 覆盖 |
|---|---|---|
| channel_efficiency | order_contribution_rate | MTD: 2024-01 至 2026-10，469/469 行有值；YTD: 2024-01 至 2026-10，476/476 行有值 |
| funnel_by_channel | order_share_all | MTD: 2024-01 至 2026-10，537/571 行有值；YTD: 2024-01 至 2026-10，544/578 行有值 |
