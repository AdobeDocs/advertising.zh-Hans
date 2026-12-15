---
title: （新UI）关于项目组合
description: 了解项目组合如何使用目标、预测模型和支出管理来优化活动效果。
feature: Search Portfolios, Search Optimization
exl-id: 8d023c22-a1dd-4608-8c72-0a61f055e7e5
TQID: 'https://experienceleague.adobe.com/w-NpuD1q3atytkO8AL-ekUWzwhX3NHH-byW9ZIY7WdU'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: ebef6e6f-6552-40b6-b842-0c5256698a4e
    internal-label: Predictive modeling
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '2873'
ht-degree: 0%
---
# （新UI）关于项目组合

*Beta功能*

项目组合是Search、Social和Commerce共同管理的一组广告营销活动或广告集（包括其关联的关键字和广告），以实现单一的业务目标。 组合中的所有营销活动使用相同的货币。

某些用户角色可以创建和配置项目组合。 根据项目组合类型，项目组合设置可能包括项目组合目标、分配的活动、支出策略、任何项目组合级别的竞价约束以及建模和优化参数。 当您准备好进行搜索、Social和Commerce以开始优化项目组合时，请将状态更改为“已优化”。

您可以选择将项目组合分组到[项目组合组](portfolio-group-manage.md)中，以便查看整个组的组合数据。

有关设置和持续管理的概述，请参阅[启动和管理项目组合概述](portfolio-launch-manage.md)。 有关评估结果和调整策略的指导，请参阅[监控和管理项目组合绩效](portfolio-monitor-manage-performance.md)。

## 项目组合的工作方式 {#how-portfolios-work}

### 投资组合理论方法 {#portfolio-theory}

就像投资组合一样，广告投资组合将具有不同表现特征的资产组合在一起。 Portfolio理论运用数学模型，通过权衡每项资产的风险和回报，实现整体回报的最大化。 搜索、Social和Commerce使用人工智能驱动模型来应用此方法，以评估跨营销活动及其竞价单位的竞价、预算和竞价策略目标组合。

与单独评估单个[竞价单位](/help/search-social-commerce/glossary.md#a-b)的基于规则的方法不同，组合方法考虑每个竞价单位如何影响整个组合的绩效。

由于促销活动和竞价单位可能花费不同的金额或实现不同的回报，因此单个竞价单位不必自行达到投资组合的目标。 例如，一个关键字的每笔交易成本可能高于项目组合目标，如果其贡献与其他竞价单位一起有助于项目组合实现更高的总体回报，同时满足项目组合范围的目标。

### Portfolio目标 {#portfolio-objectives}

目标指定了要跟踪和优化的转化量度及其相对权重。 Search、Social和Commerce使用这些量度构建点击和收入模型，并使用总加权转化率评估绩效，这称为组合的&#x200B;*目标值*。

例如，在线杂志可能会在USD20处估算基本在线订阅的价值，在USD40处估算高级在线订阅的价值，在USD30处估算印刷订阅的价值。 权重1、2和1.5分别表示这些相对值。

目标与支出策略协同工作：目标定义要最大化的内容，支出策略定义预算或绩效目标，如每月预算或目标ROI。 活动竞价策略确定支持的目标类型和权重。 您可以将同一目标用于多个项目组合，每个项目组合都有自己的支出策略。

有关详细信息，请参阅“[关于目标](/help/search-social-commerce/goals/objectives/objective-about.md)”。

### 将点击次数与转化次数关联起来 {#clicks-to-conversions}

搜索、Social和Commerce会使用点击和转化数据来建立绩效模型并优化项目组合投标、活动预算和竞价策略目标（如果适用于项目组合类型和活动竞价策略）。 准确的跟踪和完整的转化数据对于这些模型至关重要。

有关跟踪选项，请参阅“[关于搜索、社交和Commerce的跟踪](/help/search-social-commerce/tracking/tracking-about.md)”。 有关通过集成提供的转化和归因数据，请参阅“[关于 [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md)的概述”和“[关于Adobe Advertising与 [!DNL Adobe Customer Journey Analytics]](/help/integrations/customer-journey-analytics/overview.md)之间集成的概述”。

## 优化级别和竞价策略支持 {#optimization-by-bid-strategy}

优化级别决定了Search、Social和Commerce管理组合的方式。 营销活动或广告组竞价策略可确定“搜索”、“社交”和“Commerce”以及广告网络执行的操作。

### 优化级别 {#portfolio-types}

* *促销活动级别优化：*&#x200B;搜索、Social和Commerce优化促销活动预算以及促销活动级别的支持的每次客户获取成本(CPA)或广告支出回报率(ROAS)目标以及CPC促销活动的竞价。

* *广告组级别优化：*&#x200B;搜索、社交和Commerce在广告组级别优化支持的CPA或ROAS目标。 营销活动预算仍然在营销活动级别进行管理，并且可以针对CPC营销活动优化竞价。

* *关键词级别优化：*&#x200B;搜索、社交和Commerce优化关键词级别的竞价和促销活动预算。 这是旧版优化级别。

营销活动和广告组级别优化将搜索、社交和Commerce模型与广告网络的竞价技术相结合。 对于智能竞价活动，广告网络使用搜索词、语言和操作系统等信号控制拍卖时间竞价。

即使组合中只包含CPC营销活动，也建议使用营销活动或广告组级别优化。 有关更改优化级别时的配置详细信息和注意事项，请参阅“[Portfolio设置](portfolio-settings.md)”。

### 何时考虑营销活动或广告组级别优化 {#when-to-use}

在下列情况下，请考虑这些优化级别：

* 投资组合的表现停滞或下滑。

* 您希望使用熟悉的Search、Social和Commerce控件测试智能竞价。

* 您希望使用具有第三方自动化和监督功能的智能竞价。

* 帐户包含许多广泛匹配关键词。

### 按竞价策略列出的支持 {#bid-strategy-support}

下表列出了每个营销活动或广告组竞价策略支持的操作。 竞价单位列按广告网络标识支持的优化级别。 具有营销活动和广告组级别优化的组合还可以优化CPC营销活动的关键词竞价，因此组合的优化级别和单个营销活动的竞价单位不一定相同。

对于使用手动CPC竞价的营销活动，搜索、Social和Commerce可以直接优化竞价。 对于采用自动竞价的营销活动，广告网络可控制最终竞价，而搜索、社交和Commerce可以优化支持的营销活动预算和竞价策略目标。

>[!NOTE]
>
>“智能竞价”和“自动竞价”经常互换使用，但它们不是一回事。 智能竞价仅引用使用拍卖时间竞价的[!DNL Google Ads]和[!DNL Microsoft Advertising]自动竞价策略，这意味着广告网络会在每次拍卖时优化转化或转化值。

<!-- Add "Frequency of Bidding (or other actions, like adjusting campaign budget or bid adjustment values?) -->

| 竞价策略 | 明智的竞价？ | 关键字/产品组级别的竞价？ | 支持级别 | 目标类型 | 竞价单位 | Adobe设置了哪些内容？ | 广告网络设置什么？ |
|---|---|---|---|---|---|---|---|
| 手动CPC （仅[!DNL Google Ads]选项） | — | 是 | 创建、编辑、优化 | 具有任何权重值的单属性或多属性目标 | 关键字+匹配类型+促销活动 | 关键字竞价、促销活动预算、竞价调整值 | 不适用 |
| ECPC（增强CPC） | 是 | 是 | 创建、编辑、优化 | 具有任何权重值的单属性或多属性目标 | 关键字+匹配类型+促销活动 | 关键词竞价、营销活动预算 | 实时调整竞价 |
| 最大化点击次数[^1] | — | — | 创建、编辑、优化 | 无；仅针对点击次数进行优化 | 营销活动 | 营销活动预算 | 实时调整竞价以最大限度地提高预算内的点击次数 |
| 最大化转化<br>（无论是否有TCPA） | 是 | — | 创建、编辑、优化 | 使用权重1的单属性目标 | 营销活动或广告组([!DNL Google Ads])<br>仅限营销活动([!DNL Microsoft Advertising]) | 促销活动预算，设置<br>TCPA时的目标CPA可以是[!DNL Microsoft Advertising]中的独立竞价策略) | 实时调整竞价以在预算内最大化订单/商机，在设置目标时实现CPA目标 |
| 最大化转化值<br>（无论是否有TROAS） | 是 | — | 创建、编辑、优化 | 具有任何权重值的多属性目标，或权重值大于1的单属性目标（表示货币值） | 营销活动或广告组([!DNL Google Ads])<br>仅限营销活动([!DNL Microsoft Advertising]) | 促销活动预算，设置<br>TROAS时的目标ROAS可以是[!DNL Microsoft Advertising]中的独立竞价策略) | 实时调整竞价以最大限度地提高预算内的收入/利润，从而在设置目标时实现ROAS目标 |
| 目标展示份额 | — | — | 创建，编辑 | 不适用 | 不适用 | 不适用 — 无法分配给项目组合 | 实时调整竞价以实现展示份额目标 |

[^1]：广告网络上的[!UICONTROL Maximize Clicks]竞价策略设置与Search、Social和Commerce目标[!UICONTROL Maximize Clicks]不同。 如果竞价策略为[!UICONTROL Maximize Clicks]，则应仅将其分配给具有营销活动级别或广告组级别优化的项目组合，而不是具有关键词级别优化的项目组合。

### 营销活动和广告组级别优化的转化数据要求 {#conversion-data}

对于具有营销活动和广告组级别优化的项目组合，“搜索”、“社交”和“Commerce”以及广告网络必须优化为相同的转化量度。 支持的来源取决于项目组合中的营销活动和目标。 如果您不确定哪种来源最适合您的组织，请咨询您的Adobe客户团队。

#### [!DNL Google Ads]个跟踪的转化 {#google-conversions}

对于仅包含[!DNL Google Ads]个营销活动的营销活动和广告组级别优化项目组合，您可以使用仅包含[!DNL Google Ads]个跟踪转化（每个转化具有1个权重）的目标。 所选转化必须匹配[!DNL Google Ads]优化项目组合中促销活动的转化。

有关可用的量度和数据同步，请参阅“[[!DNL Google Ads] 转化数据](/help/search-social-commerce/tracking/google-conversion-data.md)”。

#### [!DNL Microsoft Advertising]个跟踪的转化 {#microsoft-conversions}

对于仅包含[!DNL Microsoft Advertising]个营销活动的营销活动和广告组级别优化项目组合，您可以使用仅包含[!DNL Microsoft Advertising]个跟踪转化（每个转化具有1个权重）的目标。 所选转化必须匹配[!DNL Microsoft Advertising]优化项目组合中促销活动的转化。

有关可用的量度和数据同步，请参阅“[[!DNL Microsoft Advertising] 转化数据](/help/search-social-commerce/tracking/microsoft-conversion-data.md)”。

#### [!DNL Adobe]和其他第一方转化数据 {#first-party-conversions}

要使用包含Adobe Advertising跟踪的转化、[!DNL Adobe Analytics]跟踪的标准指标和自定义指标或第一方企业馈送的转化在内的目标进行营销活动和广告组级别优化，请启用目标上传。

这些组合可以包括具有CPC和支持的自动竞价策略的[!DNL Google Ads]和[!DNL Microsoft Advertising]营销活动，以及其他广告网络的CPC营销活动。

有关设置和转化目标的要求，请参阅“[启用将目标上传到广告网络](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)”。

## 预测和建模 {#forecasting-models}

Search、Social和Commerce使用预测模型来估计不同支出级别的促销活动效果。 优化功能使用这些预测作出分配决策，而模拟有助于在应用这些预测之前评估潜在更改。

可用的建模选项取决于项目组合类型。 有关配置详细信息，请参阅[Portfolio设置](portfolio-settings.md)以及可在Search、Social和Commerce中找到的优化指南。

### 竞价单位预测 {#bid-unit-forecasts}

根据历史绩效，优化功能使用两种类型的模型预测不同支出级别竞价单位的成本、流量和收入：

* *成本模型*&#x200B;可以预测赢得拍卖所需的出价、点击或展示数量，以及适用于营销渠道的每次点击成本(CPC)或每千次展示成本(CPM)。

* *收入模型*&#x200B;根据点击或展示数据以及项目组合目标中的转化量度，预测转化率和预期回报。

预测质量取决于历史数据的可用性、对低数量竞价单位建模的能力以及对变化条件的适应性。 尾部关键字每天收到的点击次数通常少于一次，并且几乎没有自己的数据。 搜索、Social和Commerce使用有限混合模型来群集来自多个竞价单位的点击和收入数据，并为这些低流量术语构建通用模型。

每天都会重建模型，以应对竞争、季节性、用户行为和广告网络算法的变化。 营销活动定位、匹配类型和登陆页面更改也会影响性能。 模型半衰期控制最近数据的加权程度，日期排除可防止非典型数据影响预测。

您可以从“[查看项目组合性能详细信息](portfolio-details.md)”中检查单个关键词预测。

### Portfolio模拟 {#portfolio-simulations}

Portfolio级别的预测（称为&#x200B;*模拟*）估计支出与业务目标之间的折衷。 它们显示多个支出级别的预期成本、点击次数、目标值和转化量度，以及相应的预算或目标。 使用这些量度来评估实现绩效目标可能需要多少预算，以及您在该预算中可能期望的回报。

每周模拟使用项目组合的当前设置。 自定义模拟可以评估不同的支出策略和其他设置，而无需更改项目组合本身。 仿真结果是预测，而不是保证。

有关详细信息和说明，请参阅“[关于模拟](/help/search-social-commerce/plan/simulations/simulation-about.md)”和“[从[!UICONTROL Portfolios]视图](portfolio-create-simulation.md)运行并下载模拟”。

对于具有相同目标和货币的优化和活动项目组合，[!UICONTROL Spend Planner]使用每周模拟数据来建议最佳预算分配。 请参阅“[使用[!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)”。

### 关键词学习和泄露 {#learning-and-exposure}

学习与曝光选项有助于测试新的或未经测试的竞标单位，而不是将整个预算分配给成熟的执行者：

* *学习*&#x200B;使用[!UICONTROL Set Learning Budget]将组合支出目标的百分比分配给测试未学习的竞价单位。 此选项适用于营销活动级别和旧版关键词级别的优化。

* *零印象曝光*&#x200B;使用[!UICONTROL Manually manage zero impression bid units]通过指定的增量、间隔和竞价限制来增加对缺少足够数据以生成成本模型的CPC竞价单位的竞价。 支出可能超过分配的学习预算。

### 当天优化 {#intraday-bidding}

当天优化有助于响应当天的更改。 可用的选项取决于项目组合类型和促销活动竞价策略：

* [!UICONTROL Enable Intraday Pacing]每天多次调整促销活动预算，而不会永久更改产品组合的每日支出目标。 它适用于具有营销活动级和广告组级优化的项目组合，其中仅包含[!DNL Google Ads]和[!DNL Microsoft Advertising]智能竞价活动。

* [!UICONTROL Enable Intraday Model And Optimize]在一天中检索其他点击和成本数据、更新模型并根据需要调整竞价。 它适用于旧版关键词级别项目组合中的[!DNL Google Ads]和[!DNL Microsoft Advertising]营销活动。

有关执行时间，请参阅“[项目组合的自动竞价周期](portfolio-automated-bid-cycles.md)”。

### 成本与收入模型的半衰期 {#model-half-lives}

模型半衰期控制模型根据各成本事件或其年龄加权以回应市场环境变化的速度。 来自半衰期之前的数据占最新数据权重的一半。

例如，如果收入模型的半衰期为30天，则来自30天前的收入将获得最新收入权重的50%，而来自60天前的收入将获得25%。 半衰期越短，对最近变化的响应就越快；半衰期越长，旧数据的影响力就越大。

### 从模型排除日期 {#exclude-model-dates}

使用[!UICONTROL Date Exclusions]从当前项目组合或帐户中所有项目组合的成本或收入模型中排除非典型或缺失的数据。 删除排除项将继续使用模型中的该数据。

有关调整学习、半衰期和排除项的指导，请参阅“[监控和管理项目组合性能](portfolio-monitor-manage-performance.md#adjust-modeling)”。

## 支出管理 {#spend-management}

支出管理选项取决于组合类型和促销活动竞价策略。

### 支出策略 {#spending-strategies}

支出策略可以优化目标值，同时尝试每天、每周、每月或根据一周或一月中个别天的预算支出指定金额。 其他策略可优化目标值，同时努力实现投资回报率(ROI)、每笔交易成本(CPT)或边际CPT目标。 对于性能目标策略，您可以配置最小和最大每日支出目标。

### 优化了营销活动预算 {#campaign-budgets}

搜索、Social和Commerce可以自动调整单个促销活动预算限制，以管理整个产品组合中的支出。 它根据历史绩效和竞价环境来估计每日促销活动支出。 您可以为预测支出指定最低营销活动预算和乘数。

在广告网络上设置的促销活动预算限制是以下各项中的较大者：

* 预测的促销活动支出乘以配置的乘数。

* 最低营销活动预算限制。

### 网络支出份额 {#network-spend-share}

对于在至少两个受支持的广告网络上具有营销活动的项目组合，[!UICONTROL Network spend share]将按网络设置最小和最大预算份额。 它支持每日、每周、每周日、每月日和每月支出策略，并且仅在禁用[!UICONTROL Manually set campaign budget limits]时可用。

当搜索、社交和Commerce自动调整促销活动预算时，网络支出约束会在配置的促销活动预算倍数和最低促销活动预算设置范围内运行。

### 优化了CPC促销活动的竞价调整 {#bid-adjustments}

对于优化项目组合中的合格CPC促销活动， Search、Social和Commerce可以按设备、促销活动或广告组级别支持的受众目标以及促销活动级别的[!DNL Google Ads]位置目标自动调整竞价。

受众和位置排除项未优化。 每个调整类型使用适用的广告网络的性能数据单独计算。 调整通常在[每日竞价周期](portfolio-automated-bid-cycles.md)期间更新，或者在当天优化应用时更频繁地更新。

### 品牌知名度 {#brand-awareness}

品牌关键字可在稍后单击非品牌关键字后帮助转化，即使不接收直接转化点数也是如此。 评估转化路径以确定可能需要更多暴露的术语。 对于优化的旧关键词级别项目组合中的合格竞价单位，约束可以支持品牌曝光，但会覆盖优化程序的竞价决策。 有关评估指导，请参阅“[监控和管理项目组合性能](portfolio-monitor-manage-performance.md#brand-strategy)”。

## Portfolio状态 {#portfolio-status}

项目组合可以具有以下状态：

<!-- **Link to include file for "Portfolio status"** -->

{{$include /help/_includes/search-portfolio-status.md}}

## [!UICONTROL Portfolios]视图

[!UICONTROL Portfolios]视图列出筛选视图中的所有现有项目组合，其中包含可自定义的性能数据。 您可以[自定义视图](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md)中的列，并从工具栏[&#128279;](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md)或[列标题](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md)筛选数据以包含特定项目组合。

### 可用操作 {#available-actions}

* [创建项目组合](portfolio-create.md)

* [复制项目组合](portfolio-duplicate.md)

* 编辑设置：

  * [重命名项目组合](portfolio-rename.md)

  * [编辑完整的项目组合设置](portfolio-edit.md)

  * 直接在项目组合行中编辑某些设置，包括项目组合状态。

  * [使用批量工作表文件批量编辑项目组合设置](portfolio-bulksheets.md)

* 深入查看项目组合中包含的广告网络、帐户、促销活动、广告组和广告，还可以选择深入查看所包含促销活动的关键词。 要开始，请单击项目组合名称。 该信息首先在筛选的[!UICONTROL Networks]视图中按广告网络列出。 单击广告网络可查看已筛选[!UICONTROL Accounts]视图中包含的帐户，单击帐户可查看已筛选[!UICONTROL Campaigns]视图中的促销活动，依此类推。

  要从筛选的[!UICONTROL Campaigns]视图中打开[!UICONTROL Keywords]视图中的关键字列表，请单击[!UICONTROL Keywords]列中的值。

* 打开项目组合的所有约束列表，包括约束级别和类型。 要查看约束列表，请单击[!UICONTROL Constraints]列中的[!UICONTROL Yes]。 为项目组合或其关联的营销活动和子营销活动实体配置影响支出的任何约束（包括网络、营销活动预算、目标、CPC限制或竞价单位约束）时，此选项可用。

* [查看视图中所有项目组合的性能图](portfolio-view-performance-graph.md)

* [查看项目组合绩效详细信息](portfolio-details.md)

* [运行自定义模拟或下载每周模拟](portfolio-create-simulation.md)

* [查看项目组合的更改历史记录](portfolio-view-change-history.md)

* [在[!UICONTROL Portfolios]视图中下载数据](portfolio-view-report.md)

* [将项目组合添加到项目组合组并管理项目组合组](portfolio-group-manage.md)

>[!MORELIKETHIS]
>
>* [启动和管理项目组合概述](portfolio-launch-manage.md)
>* [监视和管理项目组合性能](portfolio-monitor-manage-performance.md)
>* [创建项目组合](portfolio-create.md)
>* [复制项目组合](portfolio-duplicate.md)
>* [编辑项目组合](portfolio-edit.md)
>* [从[!UICONTROL Portfolios]视图管理数据视图报告](portfolio-view-report.md)
