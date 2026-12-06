---
code: LY-M-refusal_mention_cnt
title: "拒绝原因提及人数"
kind: spec
revision: "2026-12-01"
applies_to: []
---
# 拒绝原因提及人数（refusal_mention_cnt）

## 定义
有意向但拒绝到店的客户中，提及“没时间或临时在外地”原因的人数。多选计数，一人可命中多个原因；源表数量区与提及率区使用同一列名，此处按区加注。

## 各项含义（数据字典原文）
| 原因（表头简写） | 列 | 数据字典对这一原因的说明 |
|---|---|---|
| 临时在外地 | refusal_away_cnt | 有意向但拒绝到店的客户中，提及“没时间或临时在外地”原因的人数。多选计数，一人可命中多个原因；源表数量区与提及率区使用同一列名，此处按区加注。 |
| 非本地线索 | refusal_non_local_cnt | 有意向但拒绝到店的客户中，提及“非本地线索 / 异地购车”原因的人数。多选计数。注意：与渠道效率表的“非本地线索率”不是同一指标。 |
| 购车需求不急 | refusal_not_urgent_cnt | 有意向但拒绝到店的客户中，提及“购车需求不急”原因的人数。多选计数。 |
| 价格及优惠力度 | refusal_price_cnt | 有意向但拒绝到店的客户中，提及“价格及优惠力度”原因的人数。多选计数。 |
| 门店太远 | refusal_store_far_cnt | 有意向但拒绝到店的客户中，提及“门店太远”原因的人数。多选计数。 |
| 线上已满足了解需求 | refusal_online_enough_cnt | 有意向但拒绝到店的客户中，提及“线上已满足了解需求”原因的人数。多选计数。 |
| 对比其他门店 | refusal_compare_stores_cnt | 有意向但拒绝到店的客户中，提及“对比其他门店”原因的人数。多选计数。 |
| 已试驾 | refusal_test_driven_cnt | 有意向但拒绝到店的客户中，提及“已到其他门店或已试驾”原因的人数。多选计数；表头简写为“已试驾”。 |
| 提车久等 | refusal_long_wait_cnt | 有意向但拒绝到店的客户中，提及“无现车、无期望配置、提车久等”原因的人数。多选计数；表头简写为“提车久等”。 |

## 属性
| 项 | 值 |
|---|---|
| 类型 | 人数（多选） |
| 单位 | 人 |
| 方向 | 未声明 |
| 漏斗阶段 | 线索-客流转化 |
| 业务目标 | 质量高 |
| 指标层级 | 未列入模版 |
| 可加性 | 任何维度上都不可相加或求平均，只能读取对应行的值 |
| 重算方式 | 不可由现有列重算，按存量值读取 |
| 口径状态 | 已有定义 |

## 数据位置与覆盖
| 表 | 列 | 覆盖 |
|---|---|---|
| customer_intention | refusal_away_cnt | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |
| customer_intention | refusal_non_local_cnt | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |
| customer_intention | refusal_not_urgent_cnt | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |
| customer_intention | refusal_price_cnt | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |
| customer_intention | refusal_store_far_cnt | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |
| customer_intention | refusal_online_enough_cnt | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |
| customer_intention | refusal_compare_stores_cnt | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |
| customer_intention | refusal_test_driven_cnt | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |
| customer_intention | refusal_long_wait_cnt | MTD: 2026-04 至 2026-08，25/25 行有值；YTD: 2026-08 至 2026-08，5/5 行有值 |

## 注意
九类原因各占一列，列名 refusal_<原因>_cnt；一人可命中多个原因，各原因不可相加。
