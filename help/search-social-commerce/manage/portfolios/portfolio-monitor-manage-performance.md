---
title: 监控和管理产品组合性能
description: 了解如何监控实际和预测的产品组合绩效、调整策略以及识别增长机会。
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '1915'
ht-degree: 0%
---
# 监控和管理产品组合性能

启动项目组合后，继续监视实际和预测的性能、分析趋势并根据需要调整其设置。 根据service level agreement的不同，Adobe客户团队、代理团队或广告商会执行这些任务。

可用的优化控制取决于项目组合类型和营销活动竞价策略。 有关功能适用性，请参阅“[关于项目组合](portfolio-about.md)”。 有关执行时间，请参阅“[项目组合的自动竞价周期](portfolio-automated-bid-cycles.md)”。

## 监测性能问题 {#monitor-issues}

每天查看自定义警报，了解帐户、营销活动和项目组合的当前或潜在问题。 触发警报时，指定的收件人会收到电子邮件通知，警报会显示在[!UICONTROL Custom Alerts]面板的[!UICONTROL Triggered Alerts]视图中。

为与您的目标相关的条件配置警报，例如无转化情况下的高成本或无花费的活动营销活动。 在选择评估期时，允许正常报告和归因延迟。 警报标识的是条件，而不是其原因。 请参阅&quot;[管理自定义警报](/help/search-social-commerce/common-tasks/alerts-manage.md)&quot;。

## 监测实际性能 {#monitor-actual}

每天审查项目组合绩效，使用七天平均支出和ROI趋势评估与短期和长期目标的符合性。 配置报表时，在项目组合的目标中包含所有转化量度。

### Portfolio性能

* 使用[!UICONTROL Portfolios]视图比较项目组合并深入到其广告网络、帐户、营销活动和子实体。 使用项目组合组查看组合绩效。 请参阅“[关于项目组合](portfolio-about.md)”和“[管理项目组合组](portfolio-group-manage.md)”。

* 查看项目组合详细信息，了解实际和预测的量度、模型准确性以及目标与实际支出的对比。 查看[查看项目组合性能详细信息](portfolio-details.md)。

* 运行可配置的“[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)”以随时间比较结果并将转化量度包含在目标中。

### 关键词性能

对于具有CPC活动的项目组合，审查展示次数、点击次数、CPC、RPC和转化率以识别积极和消极趋势：

* 从项目组合详细信息向下钻取到关键字，或将[!UICONTROL Keywords]视图筛选到适用的营销活动或广告组。

* 为项目组合或营销活动运行“[[!UICONTROL Keyword Report]](/help/search-social-commerce/reports/management/basic-advanced/keyword-report.md)”，包括目标中的所有转化量度。

每周查看您最重要的5个或10个关键词，以了解市场趋势的变化。 要将报表集中显示于最佳执行者，请按对您的目标最重要的指标进行排序，并限制行数。 例如，按降序排序并将报表限制为100行会显示顺序最多的100个关键词。

### 广告效果

在[!UICONTROL Ads]视图中查看相关帐户、营销活动或广告组的性能。 运行“[[!UICONTROL Ad Variation Report]](/help/search-social-commerce/reports/management/basic-advanced/ad-variation-report.md)”以比较广告，包括目标中的所有转化量度。

### 地理表现

使用“[[!UICONTROL Geo Distribution Report]](/help/search-social-commerce/reports/management/basic-advanced/geo-distribution-report.md)”评估所选项目组合或帐户中促销活动的付费点击估计地理分布和可用转化数据。 在目标中包含所有转化量度。 使用此信息评估地理定位机会。

## 监控预测的性能 {#monitor-predicted}

至少每周审查预测绩效，并在预测或实际结果显示问题或机会时调整设置。 能否访问模拟和报表取决于您的权限。

### 模拟

Portfolio模拟可估计当前支出目标以及较低和较高目标处的流量和目标值。 每周至少审查一次每周模拟，并在应用支出策略和其他设置之前使用自定义模拟来评估这些更改。

请参阅“[关于模拟](/help/search-social-commerce/plan/simulations/simulation-about.md)”和“[从[!UICONTROL Portfolios]视图](portfolio-create-simulation.md)运行并下载模拟”。

### 模型精度 {#model-accuracy}

比较至少过去7天的实际结果与预测，以了解星期几趋势：

| 预测 | 可接受的七天偏差 | 相应的实际到预测范围 |
| --- | --- | --- |
| 成本 | 10% | 实际支出是预测支出的90%-110%。 |
| 收入 | 15% | 实际收入为预测收入的85%-115%。 |

调查较大的偏差。 在“[查看项目组合性能详细信息](portfolio-details.md)”中查看项目组合模型准确性趋势以及基础竞价单位预测和历史记录。 广告商级别“[[!UICONTROL Forecast Accuracy Report]](/help/search-social-commerce/reports/management/model-accuracy/forecast-accuracy-report.md)”允许您跨项目组合比较每日预测准确性。

### 项目组合之间的预算分配

对于具有相同目标和货币的优化和活动项目组合，使用[!UICONTROL Spend Planner]评估预算分配。 请参阅“[使用[!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)”。

## 调整项目组合策略 {#adjust-strategies}

使用实际和预测的性能、不断变化的业务目标和市场状况来确定哪些设置需要调整。 有关说明，请参阅“[编辑项目组合](portfolio-edit.md)”。

### 使用模拟调整预算 {#adjust-budget}

在更改关键项目组合设置之前，请使用模拟来估计对转化和其他性能衡量标准的影响。 如果自模拟中使用的数据以来，市场条件发生了变化，请将实际结果与模拟结果进行比较，并解释计划时的差异。

* *长期规划：*&#x200B;将当前的模拟与几年的历史产品组合、关键词和广告数据相结合，以确定点击次数、CPC和转化率的流量趋势和季节性情况。 将未来业务计划和市场增长纳入年度预测。 每季度修订预测，并利用预测指导每月预算分配。

* *短期计划：*&#x200B;查看月内和周内趋势。 当需求或转化率每天都不同时，请使用受支持的支出策略，将较高的预算分配给较强劲的期间。 例如，短期贷款需求可能会在月中或月末见顶，而旅行需求可能在一周中的某天发生变化。

在当前分配不再支持其目标时调整投资组合的支出策略或目标。

### 调整目标 {#adjust-objective}

分析sales funnel以确定转化量度权重是否仍反映它们相对于业务的价值。 对于具有多个转化指标的目标，请联系Adobe客户团队，让其帮助使用回归分析计算适当的权重。

在业务优先级发生更改时添加或删除量度。 转化前指标有助于确定有利可图的尾术语的价值；与Adobe客户团队分享可用的转化前数据以供分析。 如果适用，请调整目标的点击值以更改相对于转化的点击权重。

请参阅“[编辑目标](/help/search-social-commerce/goals/objectives/objective-edit.md)”。 若要为项目组合分配其他目标，请参阅&quot;[编辑项目组合](portfolio-edit.md)&quot;。

### 调整建模参数 {#adjust-modeling}

有关学习、半衰期和日期排除的背景，请参阅“[关于项目组合](portfolio-about.md#forecasting-models)”。 有关配置详细信息，请使用Search、Social和Commerce中提供的“优化指南”。

#### 学习和零印象曝光

如果项目组合类型和营销活动竞价策略支持学习和零展示次数曝光，请考虑在以下情况下调整这些设置：

* 添加新的竞价单位。

* 对于CPC或eCPC竞价单位，成本或收入模型覆盖率较低。

* 单个竞价单位的竞价较低，无成本模式。

当未经测试的竞价单位消耗过多支出而不产生转化时，减少学习预算。 比较每天点击次数少于一次的尾词的实际成本和预测成本，以确定学习是否从老牌执行者那里转移了预算。

#### 成本与收入模型的半衰期

较短的半衰期会使模型更快地响应最近的更改，但会使性能更加不稳定。 较长的半衰期会保留更多的历史信息。

在以下情况下，请考虑降低成本模型的半衰期：

* 竞争、市场趋势、季节性或广告网络算法发生变化。

* 组合预算发生显着或频繁变化，或营销活动反复达到其预算上限。

* 广告、登陆页面或定价变化（包括在促销期间）。

* 出现异常搜索活动。

当广告、登陆页面、定价、竞争或市场趋势发生变化时，请考虑缩短收入模型的半衰期。 避免使其太短，从而丢失尾词的有用转换信息。

当转化数据因馈送或解析问题而延迟或暂时缺失时，请考虑延长收入模型的半衰期。 调查并解决底层数据问题。

#### 排除非典型或缺失的数据

在下列情况下，请考虑从成本或收入预测中排除日期：

* 在临时事件期间，点击、展示次数或收入是非典型的，不应影响未来的优化。

* 点击或收入馈送数据已丢失超过24小时。

当对应的模型半衰期较长时，一个非典型日的影响可能很小。 在排除它之前评估影响。

## 发现增长机会 {#growth-opportunities}

### 展开或修剪竞价单位集 {#bid-unit-set}

除了由产品选项和自然增长驱动的变化外，还要检查产品组合的竞价单位是否支持其目标。

#### 添加竞价单位或更改匹配类型

在下列情况下，请考虑展开竞价单位集：

* 与现有广泛匹配关键词匹配的搜索词每周会生成多个转化。 考虑将其添加为关键字。 使用“[[!UICONTROL AdWords Search Query Report]](/help/search-social-commerce/reports/management/specialty/adwords-search-query-report.md)”或“[[!UICONTROL Bing Ads Search Query Report]](/help/search-social-commerce/reports/management/specialty/bing-ads-search-query-report.md)”标识搜索词，并在可用时评估转化数据。

* 更广泛的匹配或短语匹配可以为完全匹配的关键字提供相关的额外流量。

* 成功的搜索竞价单位存在于一个广告网络中，但不存在于另一个广告网络中。 使用“[[!UICONTROL Keyword Report]](/help/search-social-commerce/reports/management/basic-advanced/keyword-report.md)”比较不同网络的覆盖范围。

* 组合无法支出预算，因为竞价单位太少，或现有竞价单位已达到其可用流量潜力。

* 在没有业务原因的情况下暂停或删除了高性能的竞价单位。 重新激活广告商之前，请先获得他们的批准。

>[!NOTE]
>
>* 添加或重新激活竞价单位可能会导致数据收集时性能不稳定。 系统通常在一到三周内进行调整。
>* 在[!DNL Google Ads]和[!DNL Microsoft Advertising]营销活动中，更改关键字的匹配类型会删除现有关键字并创建新关键字。
>* 对于旧版关键词级别优化，请考虑在添加竞价单位或更改匹配类型以便测试新竞价单位后启用学习和零展示曝光。

有关说明，请参阅&quot;[管理关键字](/help/search-social-commerce/manage/keywords/keyword-manage.md)&quot;。

#### 添加负关键字

对于生成付费流量但不导致转化的搜索词，请考虑使用负关键字。 只有在您确信某个术语不会产生有价值的转化时，才将其添加为负值。 如果它产生的转化次数较少，请考虑改用完全匹配关键词来保留该流量。

#### 删除竞价单位

审查出价高、但没有展示次数移除的竞价单位，除非它们支持深思熟虑的品牌策略。 在删除性能不佳的关键字之前，请检查它们是否通过使用“[[!UICONTROL Keyword Assist Report]](/help/search-social-commerce/reports/management/assist/keyword-assist-report.md)”帮助其他竞价单位的转化。

### 调整品牌策略 {#brand-strategy}

定期审查付费搜索转化路径，以确定品牌词是否值得进一步曝光。 “[[!UICONTROL Keyword Assist Report]](/help/search-social-commerce/reports/management/assist/keyword-assist-report.md)”显示关键词和投放模式及其对转化的贡献。 转化路径可以跨越营销渠道和产品组合。

使用模式作为进一步评估的证据，而不是证明提高竞价将导致更多转化：

| 转化路径 | 考虑 |
| --- | --- |
| 品牌关键字后跟非品牌关键字，例如“Acme Shoes”后跟“leather shoes” | 即使没有直接转换信用，品牌条款可能有助于以后的转换，并且值得更大的敞口。 |
| 品牌关键字后跟另一个品牌关键字 | 仅此图案并不表示需要额外曝光。 |
| 非品牌关键字后跟品牌关键字 | 用户最初对非品牌术语做出响应；仅模式本身并不表明需要提高品牌出价。 |

对于优化的旧关键词级别项目组合中的合格竞价单位，约束可以支持品牌曝光策略。 它们会覆盖优化器的竞价决策，因此请评估它们对项目组合性能的影响。 请参阅“[管理约束](/help/search-social-commerce/goals/constraints-manage.md)”。

### 调整地理定位 {#geographical-targeting}

使用“[[!UICONTROL Geo Distribution Report]](/help/search-social-commerce/reports/management/basic-advanced/geo-distribution-report.md)”可识别转化性能更强的区域。 例如，如果促销活动在加利福尼亚的转化率大幅提高，请考虑针对该地区进行更集中的定位。

使用营销活动设置和广告组设置（如果支持）更新地理目标。 适用的广告组设置会覆盖营销活动设置。 请参阅&quot;[管理营销活动](/help/search-social-commerce/manage/campaigns/campaign-manage.md)&quot;。

>[!CAUTION]
>
>市场的突然变化可能会让其他地区获利。 在排除区域之前评估趋势，并将地理定位与本地相关的关键词和广告相结合。

### 调整网站定位 {#site-targeting}

使用“[[!UICONTROL Domain Referral Report]](/help/search-social-commerce/reports/management/basic-advanced/domain-referral-report.md)”评估反向链接域和可用的转化数据。 如果广告网络的合作伙伴网站或特定网站始终未发生转化就生成流量，请考虑使用适用的促销活动或广告组控件将其排除。

在排除站点时请务必谨慎，因为内容和市场条件可能会快速更改其价值。 有关可用设置，请参阅&quot;[管理营销活动](/help/search-social-commerce/manage/campaigns/campaign-manage.md)&quot;。

>[!MORELIKETHIS]
>
>* [关于项目组合](portfolio-about.md)
>* [启动和管理项目组合概述](portfolio-launch-manage.md)
>* [编辑项目组合](portfolio-edit.md)
>* [查看项目组合绩效详细信息](portfolio-details.md)
>* [从[!UICONTROL Portfolios]视图](portfolio-create-simulation.md)运行并下载模拟
>* [管理自定义警报](/help/search-social-commerce/common-tasks/alerts-manage.md)
