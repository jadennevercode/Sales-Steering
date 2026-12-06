---
code: LY-DATA
title: "OEM Steering 数据说明"
kind: manual
revision: "2026-11-16"
applies_to: []
---
# OEM Steering 数据说明

数据来源是手工维护的工作簿 `OEM framework 数据更新@20261102.xlsx`，全部是预聚合结果，没有线索、客流、订单的明细行。
源表声明的数据限制：剔除 NA6 和 NA8。

## 表清单

| 表 | 内容 | 粒度 | 行数 | 月份范围 | 源 sheet |
|---|---|---|---|---|---|
| funnel_by_channel | 漏斗结果：渠道 | 期间类型 × 月份 × 渠道层级 × 渠道 | 1149 | 2024-01 至 2026-10 | rawdata_performance结果复盘 (1102) |
| funnel_by_region | 漏斗结果：区域 × 渠道 | 期间类型 × 月份 × 区域 × 渠道层级 × 渠道 | 2922 | 2025-01 至 2026-10 | 区域表现分析结果（1102） |
| channel_efficiency | 渠道效率：基础值 | 期间类型 × 月份 × 渠道层级 × 渠道 | 945 | 2024-01 至 2026-10 | rawdata_渠道效率分析_数量及趋势（1103） |
| customer_intention | 客户意向 | 期间类型 × 月份 × 渠道层级 × 渠道 | 30 | 2026-04 至 2026-08 | 客户意向数据（1103） |
| dealer_diligence | 经销商勤勉度 | 期间类型 × 月份（仅全国） | 13 | 2025-10 至 2026-10 | rawdata_经销商勤勉度分析(1102) |

列级说明见 `data/tables.yaml`，指标定义见 `knowledge/measures/`。

## 渠道层级

事实表用 `channel_level` 与 `channel_code` 标识渠道。

| 代码 | 名称 | 层级 | 上级 | 说明 |
|---|---|---|---|---|
| ALL | 全渠道 | total | — |  |
| ON | 线上 | online_offline | ALL |  |
| OFF | 线下 | online_offline | ALL |  |
| ON.VERT | 垂媒集采 | category | ON |  |
| ON.SOCIAL | 社交媒体 | category | ON |  |
| ON.OTHER | 其他 | category | ON | 等于 BMW Channel 与 投放或活动 之和 |
| OFF.WALKIN | 自然进店 | category | OFF | 线下只有这一个渠道，源表在三个层级重复给出 |
| ON.VERT.AUTOHOME | 汽车之家 | platform | ON.VERT |  |
| ON.VERT.YICHE | 易车网 | platform | ON.VERT |  |
| ON.VERT.DONGCHEDI | 懂车帝 | platform | ON.VERT |  |
| ON.VERT.BAIDU | 百度有驾 | platform | ON.VERT |  |
| ON.VERT.PCAUTO | 太平洋汽车网 | platform | ON.VERT | 2026 年 MTD 多数月份缺数 |
| ON.SOCIAL.DOUYIN | 抖音 | platform | ON.SOCIAL |  |
| ON.SOCIAL.OTHER | 社交媒体-其他 | platform | ON.SOCIAL |  |
| ON.OTHER.BMW | BMW Channel | platform | ON.OTHER | 源表列在渠道大类一栏 |
| ON.OTHER.TACTICAL | 投放或活动 | platform | ON.OTHER | 源表列在渠道大类一栏 |
| ON.MIXED_OTHER | 其他平台（合并项） | platform | ON | 仅渠道效率表使用；线索人数等于 其他大类 + 社交媒体-其他，逐行核对一致 |

## 读数规则

1. 每次取数必须固定 `period_type`。YTD 是跨月去重后的累计，不等于各月 MTD 之和（订单量除外）。
2. 只在同一 `channel_level` 内比较或相加。平台层各行的线索、客流、订单相加等于全渠道合计；自然进店在三个层级都有行，跨层级相加会重复。
3. 比率、占比、均值、单位成本不可相加或求平均，直接读取所需粒度的那一行。
4. 区域表没有全国行。全国值取 `funnel_by_channel`；四区的线索、客流相加不等于全国。
5. 空值表示没有数。0 可能是真实为零，也可能是未产出，非本地线索率、空号率的 2024 年数据尤其如此。
6. 30 天、180 天转化是按线索留资月归集的 cohort 口径，最近月份因观察窗口未满而偏低。
7. 同比、环比、排名、趋势是源表预计算值。`funnel_by_channel` 的三个同比列在源表的字段名含 mom，实际是同比；`dealer_diligence` 的三个 `_mom` 列在源表中文表头写作 YOY，实际是环比。

## 相对源表所做的整理

- 多行表头、合并单元格、表顶说明行改为单行表头，列名唯一。
- 年、月两列合并为 `period`；`all/all/all` 这类写法改为 `channel_level` 加 `channel_code`。
- 文本 null 与空单元格统一为空值；数值保留源表原值，不做四舍五入。
- 一张源表对应一张表，不拆分。渠道效率表的派生列加前缀区分：rank_、mom_、yoy_、trend_。
- 重名列改为唯一名称：拒绝原因为 refusal_<原因>_cnt 与 refusal_<原因>_rate，勤勉度分档为 <指标>_dealer_share_<分档>。
- performance 表有 1102、1103 两版，载入的是分类更细的 1102 版，1103 版可由它汇总得到。

## 数值核对结果

- performance 1103 版 2652 个量值按 1102 版重算，不一致 0 个（1103 的平台「其他」= 其他大类 + 百度有驾 + 太平洋汽车网 + 社交媒体-其他）
- 平台层合计对全渠道合计（线索/客流/订单，204 组）：差值超过 1 的 0 组
- 其他大类 = BMW Channel + 投放或活动（204 组）：差值超过 1 的 0 组
- 四区合计相对全国（MTD，各月）：线索人数 +2.50% 至 +5.49%；客流人数 +0.26% 至 +0.43%；订单量 -0.00% 至 +0.00%
- 区域表数据区外的零散行（英文表头行、脚注数值）未载入：源表第 [2928, 2931, 2932, 2933, 2934] 行
- 渠道效率表平台「其他」（68 行）的线索人数与候选构成吻合行数：{"其他大类+社交媒体-其他": 68, "其他大类": 0, "BMW Channel+投放或活动+社交媒体-其他+百度有驾+太平洋": 0}
- 渠道效率表与 performance 表同键的线索/客流/订单 2627 个值：不一致 0 个
- 客户意向表四个平台的识别人数合计相对 all 行：-1.16% 至 +1.36%（all 行不是四平台之和）
