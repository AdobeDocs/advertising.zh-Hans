---
title: 建立项目组合绩效基准
description: 了解如何在启动项目组合之前评估历史数据、模型覆盖率和模拟。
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
source-wordcount: '656'
ht-degree: 0%
---
# 建立项目组合绩效基准

在启动项目组合之前，您或Adobe客户团队应建立性能基线。 搜索、Social和Commerce使用历史成本和转化数据来预测绩效，因此它需要足够可靠的数据来构建模型并按当前预算或绩效目标评估产品组合的潜力。

1. 收集数据并开始建模：

   * 确认已实施点击和转化跟踪，并且目标中的量度可用。 请参阅&quot;[关于搜索、社交和Commerce的跟踪](/help/search-social-commerce/tracking/tracking-about.md)&quot;。

   * 将项目组合设置为&#x200B;**[!UICONTROL Active]**&#x200B;以在不优化的情况下对数据进行建模。 请参阅&quot;[更改项目组合的状态](portfolio-change-status.md)&quot;。

   * 在项目组合设置中，使用[!UICONTROL Start Modeling From]选择包含完整数据的第一个日期，或将其留空以在项目组合变为活动时开始建模。 根据需要排除数据不准确或不完整的日期。

   * 留出足够的时间收集有代表性的数据。 对于使用Adobe Advertising基于像素的转化跟踪的广告商，应收集至少14天的数据。 在启动前评估模拟时，应至少使用两周的数据。

   如果您提供现有广告网络帐户的历史收入馈送数据，则Search、Social和Commerce会在与这些帐户同步时检索历史点击数据。

1. （CPC和eCPC竞价单位）评估是否有足够的竞价单位具有成本和收入模型：

   * [成本模型覆盖范围](/help/search-social-commerce/glossary.md#c-d)表示具有足够风险敞口的竞价单位可以构建成本模型。

   * [收入模型覆盖范围](/help/search-social-commerce/glossary.md#q-r)指示具有收入模型的竞价单位。

   适当的覆盖范围取决于投资组合的预算、规模和营销活动组合；每个投资组合没有最低的百分比。 例如，一个每日预算为10,000个USD且只有10个模型竞价单位的产品组合，除非仅包含品牌术语，否则可能是一个糟糕的候选发布产品。 如果产品组合有数百万个竞价单位，但成本模型覆盖率仅为1%，收入模型覆盖率仅为0.05%，那么在推出该产品之前，可能还需要增加曝光次数。

   使用“[查看项目组合绩效详细信息](portfolio-details.md)”来审查单个竞价单位预测和历史绩效。

1. （CPC和eCPC竞标单位）调查模型覆盖面不足的问题：

   * *低曝光：*&#x200B;在代表性竞价级别为相关关键词提供足够的展示次数和点击次数，而不反复达到促销活动预算上限。 逐步增加竞价并监控结果。

   * *低成本模型覆盖范围：*&#x200B;检查低出价或有限的市场量是否防止了风险。 查看项目组合的学习和无印象曝光设置。 当前控件为[!UICONTROL Set Learning Budget]和[!UICONTROL Manually manage zero impression bid units]；它们的适用性不同。 请参阅“[关于项目组合](portfolio-about.md#learning-and-exposure)”。

   * *低收入模型覆盖率：*&#x200B;如果项目组合中有数千个竞价单位仍在评估中，则至少再等待一周后再重新检查覆盖率。 如果营销活动预算正在限制流量，请查看[!UICONTROL Automatically adjust campaign budget limits]。 如果竞价太低，请查看学习和曝光设置。

   * *潜在收入低：*&#x200B;请考虑删除无效竞价单位、添加相关竞价单位或添加负关键字。 请参阅“[监控和管理项目组合性能](portfolio-monitor-manage-performance.md#bid-unit-set)”。

   学习和自动预算调整在优化期间生效。 活动项目组合继续对数据建模，而不优化竞价或预算。

1. 使用“[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)”监视实际性能。 在项目组合的目标中包含所有转化量度。

1. 使用项目组合的当前设置运行自定义模拟，以估计当前预算或目标的基线性能。

   运行自定义模拟需要[!UICONTROL Create Simulation]权限。 请参阅“[从[!UICONTROL Portfolios]视图](portfolio-create-simulation.md#run-simulation)运行并下载模拟”。

   将预测与广告商的历史结果和预期进行比较。 如果预计的性能低于预期，请在启动之前调查并解决问题。 您可能需要在另一个模拟中测试不同的参数，然后调整项目组合设置。

1. （具有相同目标和货币的多个活动或优化项目组合）使用[!UICONTROL Spend Planner]评估项目组合集中的预算分配。 请参阅“[使用[!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)”。

当基线支持计划的策略且项目组合满足启动要求时，将其状态更改为&#x200B;**[!UICONTROL Optimized]**。 请参阅“[启动和管理项目组合概述](portfolio-launch-manage.md#initial-setup)”。

>[!MORELIKETHIS]
>
>* [关于项目组合](portfolio-about.md)
>* [启动和管理项目组合概述](portfolio-launch-manage.md)
>* [Portfolio设置](portfolio-settings.md)
>* [查看项目组合绩效详细信息](portfolio-details.md)
>* [从[!UICONTROL Portfolios]视图](portfolio-create-simulation.md)运行并下载模拟
>* [监视和管理项目组合性能](portfolio-monitor-manage-performance.md)
