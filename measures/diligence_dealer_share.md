---
code: LY-M-diligence_dealer_share
title: "勤勉度分档经销商占比"
kind: spec
revision: "2026-11-16"
applies_to: []
---
# 勤勉度分档经销商占比（diligence_dealer_share）

## 定义
每一档 = 该勤勉度指标落在这一档的经销商家数 ÷ 有数据经销商总家数。三个指标（跟进覆盖度、首跟间隔、跟进次数）各自分档，每档的指标和区间不同。（数据字典以其中一项为例：跟进覆盖度低于 80% 的经销商家数 ÷ 有数据经销商总家数。经销商占比，不是线索组占比；四档合计约 100%，因四舍五入可能略有差异。）

## 属性
| 项 | 值 |
|---|---|
| 类型 | 分布占比 |
| 单位 | 比率 |
| 方向 | 未声明 |
| 漏斗阶段 | 线索-客流转化 |
| 业务目标 | 跟得快 |
| 指标层级 | 未列入模版 |
| 可加性 | 可在以下维度相加：同一指标的各分档 |
| 重算方式 | 不可由现有列重算，按存量值读取 |
| 口径状态 | 已有定义 |

## 数据位置与覆盖
| 表 | 列 | 覆盖 |
|---|---|---|
| dealer_diligence | follow_rate_dealer_share_lt80 | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | follow_rate_dealer_share_80_90 | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | follow_rate_dealer_share_90_95 | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | follow_rate_dealer_share_ge95 | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | first_follow_hours_dealer_share_lt1h | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | first_follow_hours_dealer_share_1_2h | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | first_follow_hours_dealer_share_2_3h | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | first_follow_hours_dealer_share_3_4h | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | first_follow_hours_dealer_share_gt4h | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | follow_times_dealer_share_lt1 | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | follow_times_dealer_share_1_1p5 | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | follow_times_dealer_share_1p5_2 | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | follow_times_dealer_share_2_3 | MTD: 2025-10 至 2026-10，13/13 行有值 |
| dealer_diligence | follow_times_dealer_share_gt3 | MTD: 2025-10 至 2026-10，13/13 行有值 |

## 注意
三个勤勉度指标的每个分档各占一列，列名 <指标>_dealer_share_<分档>；字典中 13 个分档字段合并为这一条。
