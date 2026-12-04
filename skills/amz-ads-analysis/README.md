# Amazon Ads Analysis Skill

基于 `SKILL.md` 的 Amazon 广告分析技能，用于分析 Search Term、Keyword、Targeting、Ad Group、Campaign、Placement 数据，输出可执行优化建议和 HTML 报告。

目标：在保证核心词不断流的前提下，降低无效消耗、扩大高潜词覆盖、提升整体投产。

## 功能

- 分析 7 / 14 / 30 天广告趋势
- 计算 CPC、ACOS、CTR、CVR、CPA、ROAS
- 识别并保护核心大词、品牌词、类目词
- 输出 Keyword / Targeting 竞价建议
- 输出 Top of Search、Rest of Search、Detail Page 等 Placement 建议
- 从高转化 Search Term 提炼词根并扩词
- 输出否定词建议与误伤风险
- 生成 HTML 报告、摘要和结构化 JSON

## 核心原则

- 不要只看 ACOS。
- 必须结合 7 / 14 / 30 天趋势。
- 按 `Ad Group -> Placement -> Targeting -> Match Type -> Search Term` 分析。
- Search Term 是结果，Keyword / Targeting / Placement 才是可操作项。
- 竞价建议必须落在 Keyword 或 Targeting 层级。
- 否词必须结合历史 CVR、点击量、相关性和广告组结构。
- 核心词短期 ACOS 高时，先判断是否流量不足，不要直接停投或否定。

## 输入数据

Search Term 常见字段：

`Date, Campaign, Ad Group, Search Term, Keyword/Targeting, Match Type, Impressions, Clicks, Spend, Orders, Sales`

Placement 常见字段：

`Date, Campaign, Ad Group, Placement, Impressions, Clicks, Spend, Orders, Sales, Top of Search Impression Share`

## 使用方式

1. 将仓库作为 Skill 加载，或让 Agent 读取 `SKILL.md`。
2. 提供 Amazon Sponsored Products Search Term CSV 和 Placement CSV。
3. 让 Agent 运行 `scripts/` 下脚本，或自行生成可复用脚本。
4. 生成 HTML 报告，并基于报告做最终判断。

示例提示词：

```text
请使用 amazon-ads-analysis skill 分析我上传的 Search Term CSV 和 Placement CSV。
```

## 输出产物

| 文件 | 说明 |
|---|---|
| `<ReportName>.html` | 趋势、Campaign、Targeting、Search Term、Placement 计算底稿 |
| `<ReportName>_summary.md` | 关键指标摘要 |
| `<ReportName>_data.json` | 供 LLM 二次分析的结构化数据 |

## 免责声明

本 Skill 仅提供广告数据分析与优化建议，不构成收益保证。最终决策需结合业务目标、利润结构、库存、Listing 承接和平台规则综合判断。
