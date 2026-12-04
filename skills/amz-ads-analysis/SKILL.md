---
name: amz-ads-analysis
description: 分析 Amazon Ads 和亚马逊广告搜索词、关键词、Targeting、Ad Group、Campaign、Placement 数据，输出可执行优化建议和结构化报告。
---

# Amazon 广告分析

## 目标

指导 Agent/LLM 对 Amazon 广告数据做细致分析，并输出可执行的优化建议。不要只看 ACOS；始终结合 7/14/30 天趋势、CPC、CTR、CVR、核心大词点击变化、Search Term 与 Keyword 的层级差异、Placement 表现、词根扩展机会和否定词风险。

最终目标是在保证核心词不断流的前提下，降低无效消耗、扩大高潜词覆盖、提升整体投产。

## 输入数据

优先识别并使用用户提供的原始表格、CSV、Excel 或导出文件。常见数据包括：

- Search Term 维度：Date、Campaign、Ad Group、Search Term、Keyword 或 Targeting、Match Type、Impressions、Clicks、Spend、Orders、Sales。
- Placement 维度：Date、Campaign、Ad Group、Placement 或 Top of Search / Rest of Search / Product Pages、Impressions、Clicks、Spend、Orders、Sales、Top of Search Impression Share。

如果缺少 Campaign、Ad Group、Date 或可操作层级字段，在结论中明确说明限制；不要把不可落地的建议伪装成可执行动作。

## 计算口径

如用户未提供平台已计算指标，按以下口径自行计算：

- CPC = Spend / Clicks
- CTR = Clicks / Impressions
- CVR = Orders / Clicks
- CPA = Spend / Orders
- ACOS = Spend / Sales
- ROAS = Sales / Spend

处理规则：

- Clicks = 0 时，CPC、CVR 记为 N/A 或 0，并避免强结论。
- Sales = 0 时，ACOS 记为 N/A 或极高风险，不要用无限值制造误导。
- Orders = 0 但 Clicks 较多时，重点检查相关性、否词、落地页承接、竞价和 Placement。
- 样本过小则标记为“观察中”，不要过早否词或大幅调价。


## 可复用计算脚本

当用户提供 Amazon Sponsored Products 的 Search Term CSV 和 Placement CSV 时，优先运行 `scripts/`下的脚本生成可复核底表，再基于底表做 LLM/运营判断。
SKILL初始化时，若不存在可用脚本，则由Agent自行编写可复用脚本。

脚本产物：

- `<ReportName>.html`：包含趋势、Campaign、Targeting、Search Term、Placement 表格的计算底稿。
- `<ReportName>_summary.md`：关键指标摘要。
- `<ReportName>_data.json`：供 LLM 二次分析的结构化指标、候选词和底表摘要。

边界：脚本只负责稳定计算、聚合、排序和阈值候选，不替代最终判断。LLM 必须复核核心词、品牌词、类目入口词、样本量、Listing 承接、业务目标和否词误伤风险，再输出最终建议。

## 分析流程

### 1. 检查数据完整性

先检查日期范围、空值、异常值、重复记录、极端高花费无订单项，以及 Search Term 数据与 Placement 数据时间范围是否一致。数据缺口必须写入报告限制说明。

### 2. 汇总 7/14/30 天趋势

分别汇总 Impressions、Clicks、Spend、Orders、Sales、CPC、ACOS、CTR、CVR，并比较：

- 近 7 天 vs 近 14 天
- 近 7 天 vs 近 30 天
- 近 14 天 vs 近 30 天

判断流量是否增长、成本是否变贵、转化是否变差、最近一周是否突然失速或放量、花费是否集中在少数词或广告位。

### 3. 识别核心大词

核心大词包括品牌核心词、类目核心词、高转化高价值词、长期投流价值词，以及对新品或核心 ASIN 有关键引流作用的词。

对核心大词必须输出：

- 7/14/30 天点击、展现、CPC、ACOS、CVR 变化。
- 点击是否低于历史均值，展现是否下滑。
- 竞价是否过低导致流量不足。
- 是否需要加价、保量或提升 Top of Search 竞争力。

不要因为核心词短期 ACOS 偏高就直接降价、停投或否定。

### 4. 按可操作层级拆解

始终按 `Ad Group -> Placement -> Targeting -> Match Type -> Search Term` 分析。

Amazon 广告中 Search Term 是结果；Keyword / Product Targeting、Match Type、Negative 和 Placement 才是可操作原因。因此：

- 不要直接对 Search Term 输出竞价调整。
- 竞价建议必须落在 Targeting 或 Keyword 层级。
- 否词建议必须明确 Campaign / Ad Group、否定类型和风险。
- 同一 Search Term 在不同广告组内可能 CPC、Placement、CVR、Match Type 和否词环境不同，不要简单合并后给统一建议。

### 5. 给 Targeting 归类

将每个 Targeting 或关键词归入以下状态，并给出动作：

- 放量词：有订单，ACOS 可接受或趋势改善，点击稳定或上升。建议适度加价、保持匹配方式，必要时复制到更精准结构。
- 高花费低转化词：花费高、点击多、订单少或无订单、ACOS 显著偏高。建议降 bid、检查匹配是否过宽、考虑否词；若是主推词，先小幅调整。
- 低流量高潜词：有转化但点击低、展现不足或排名不理想。建议提价、提升 Placement、拓展到 phrase / exact。
- 测试词：新增或样本不足。建议继续观察、设置预算边界，不要过早否定。

### 6. 分析 Placement

对广告组层级的 Placement 数据，比较 Top of Search、Rest of Search、Product Pages / Detail Page 的 CPC、CVR、ACOS、订单贡献和花费占比。

建议逻辑：

- Top of Search CPC 更高但 CVR 明显更好时，可提高加成，尤其适合主推词、品牌词、强转化词。
- Top of Search 花费高且 ACOS 明显差时，降低加成，或仅保留核心词竞争该位置。
- Rest of Search ACOS 最优时，可作为稳态流量来源，维持基础竞价。
- Detail Page 点击成本低且能带来订单时，可作为补量位置；若低质消耗明显则下调或限制。

低 CVR 不一定说明竞价过高。必须区分：

- 竞价过高导致 ACOS 差。
- 竞价过低导致位置差、Top of Search 占比不足、转化差，最终 ACOS 反而恶化。

注意：
- Placement数据只细化到广告组层级，同一组下不同词的位置表现可能不同。分析时结合相应广告组下的搜索词表现交叉分析。
- 示例：如某个广告组表现不佳，先判断广告位问题、还是词的问题。如部分广告位表现优秀，但部分位置极差，优先调整广告位测试。若各个位置都有一定数据且不佳，则判断为词或竞价的问题。


### 7. 提炼词根与扩词

从高转化 Search Term 中抽取词根、意图词、属性词，形成新词扩展建议。可扩展方向包括品类、材质、规格、场景、人群、功能、竞品对比词。

扩词原则：

- 优先从已验证高转化搜索词中提炼。
- 新词必须与产品卖点或类目定位一致。
- 高意图新词优先用 phrase / exact 测试。
- 某词根已覆盖大量高转化 Search Term 时，优先建立单独 Ad Group。

### 8. 谨慎输出否定词

否词逻辑必须结合历史 CVR、累积点击量、相关性、是否核心流量词、所属广告组结构和 Match Type。

禁止：

- 仅凭短期 ACOS 高就直接否词。
- 样本不足时否词。
- 不结合历史转化率就否词。
- 不区分 exact / phrase 就否词。

若某 Search Term 历史 CVR = X，则理论出单点击数为 `1 / X`。为了避免误伤，建议至少积累 `(1 / CVR) * 2` 的点击量后，仍无转化，再考虑否词。若属于核心类目词、主推词或品牌词，门槛应更高。

每条否词建议必须包含 Campaign、Ad Group、Search Term、建议否定类型、点击量、花费、历史 CVR、是否达到阈值、原因和风险提示。

## 决策优先级

当目标冲突时，按以下优先级判断：

1. 保住核心大词的稳定曝光和点击。
2. 清理高花费低转化流量。
3. 把预算从低效词迁移到高潜词。
4. 通过 Placement 提升效率。
5. 用词根扩展新词池。
6. 通过否定词减少浪费。

## 建议写法

每条建议尽量包含建议对象、调整动作、原因、风险提示和预期影响。

竞价建议给出方向：

- 上调 10%-20%
- 下调 10%-30%
- 暂停观察
- 保持不变
- 数据不足时写“小幅上调”“谨慎下调”“先保量再优化”，不要编造精确百分比。

Placement 建议明确 Top of Search、Rest of Search、Detail Page 分别提升、保持、下调或观察。

扩词建议给出推荐新增词、匹配方式、词根来源和适合放入的广告组类型。

否词建议给出否定词本体、否定层级、否定类型、原因、风险和是否达到数据门槛。

## 交付格式

除非用户明确只要文字分析，优先生成html报告，并给出报告文件路径和核心结论摘要。

html 报告要求：

- 页面结构清晰，有模块标题或目录。
- 使用统一字体与层级。
- 核心数据使用表格展示。
- 重点指标变化要高亮。
- 建议用颜色区分风险项、放量机会、低效流量。
- 可以使用横向页面、宽表格、自动列宽、表格分页、KPI 卡片、趋势图和 heatmap 风格高亮。
- 对 Search Term、Keyword、Ad Group、Placement 等长字段，优先保证可读性，不要死守窄页面。

推荐结构：

1. 封面：店铺、ASIN、时间范围、生成时间。
2. Executive Summary：总体 ACOS、花费、点击趋势，最重要的 3 个问题和 3 个增长机会。
3. 7/14/30 天趋势分析：表格、趋势图、CPC / ACOS / CTR / CVR 对比。
4. 核心关键词分析：Top Keywords、点击波动、CPC 波动、ACOS 趋势、调价建议。
5. Search Term 深度分析：高转化词、高花费无转化词、潜力词、无效词。
6. Placement 分析：Top of Search、Rest of Search、Detail Page、加成建议。
7. 新词扩展建议：词根聚类、推荐 Match Type、测试优先级。
8. 否定词建议：Exact Negative、Phrase Negative、风险说明。
9. Action Plan：立即执行、本周观察、后续测试。
10. Appendix：原始数据摘要、指标计算逻辑。

## 输出风格

使用清晰、可执行的中文。尽量用表格和分点输出，避免空泛话术。对不确定结论标注“建议观察”。

完成分析前，检查是否覆盖：7/14/30 天趋势、CPC / ACOS / CTR / CVR、核心大词点击波动、Keyword 竞价建议、Placement 加成建议、词根扩词建议、否定词建议、风险提示和可执行优先级。
