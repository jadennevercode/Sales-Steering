---
code: LY-M-visit_contribution_rate
title: "客流人数贡献%"
kind: spec
revision: "2026-11-16"
applies_to: []
---
# 客流人数贡献%（visit_contribution_rate）

## 定义
该渠道客流人数 ÷ 同期全部渠道客流人数 × 100%。平台贡献率合计等于 100%；分母为全渠道总客流（all/all/all），不是线上合计。用于看渠道结构占比。

## 属性
| 项 | 值 |
|---|---|
| 类型 | 占比 |
| 单位 | 比率 |
| 方向 | 合理范围 |
| 漏斗阶段 | 客流 |
| 业务目标 | 结构健康 |
| 指标层级 | 二级 |
| 可加性 | 任何维度上都不可相加或求平均，只能读取对应行的值 |
| 重算方式 | 该渠道 visit_cnt ÷ 同期 ALL 的 visit_cnt |
| 口径状态 | 已有定义 |

## 数据位置与覆盖
| 表 | 列 | 覆盖 |
|---|---|---|
| channel_efficiency | visit_contribution_rate | MTD: 2024-01 至 2026-10，467/469 行有值；YTD: 2024-01 至 2026-10，476/476 行有值 |
| funnel_by_channel | visit_share_all | MTD: 2024-01 至 2026-10，535/571 行有值；YTD: 2024-01 至 2026-10，544/578 行有值 |
