---
title: 启动和管理项目组合概述
description: 了解启动和优化项目组合的初始设置和持续管理任务。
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
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '786'
ht-degree: 0%
---
# 启动和管理项目组合概述

Adobe Advertising可与每个广告商合作，设置启动新项目组合所需的数据。 启动后，Adobe客户团队、代理团队或广告商将监控产品组合，并根据需要调整其组件和设置，以实现广告商的目标。 这些任务的责任取决于service level agreement。

启动项目组合意味着将其状态更改为已优化，以便Search、Social和Commerce开始对其进行优化。 执行的操作取决于项目组合类型和营销活动竞价策略；请参阅[关于项目组合](portfolio-about.md#optimization-by-bid-strategy)。

使用[项目组合生命周期工作流](#portfolio-workflow)进行初始设置和持续管理。 有关特定于具有营销活动和广告组级别优化的项目组合的指导，请参阅[优化注意事项](#campaign-ad-group-optimization)。

## Portfolio生命周期工作流 {#portfolio-workflow}

### 初始设置和启动 {#initial-setup}

在Adobe Advertising中提供促销活动数据后，使用以下工作流程。 链接的主题提供了详细的说明和要求。

1. 创建业务目标，除非您将使用现有目标。 请参阅&quot;[创建目标](/help/search-social-commerce/goals/objectives/objective-create.md)&quot;。

1. 创建项目组合、分配其目标和营销活动，并配置其设置。 请参阅“[创建项目组合](portfolio-create.md)”和“[Portfolio设置](portfolio-settings.md)”。

   对于具有营销活动和广告组级别优化的项目组合，另请查看下面的“[关于项目组合](portfolio-about.md#conversion-data)”以了解转化数据要求和[启动注意事项](#launch-considerations)。

1. （可选；旧版关键词级别项目组合中符合条件的竞价单位）设置竞价约束。 请参阅“[管理约束](/help/search-social-commerce/goals/constraints-manage.md)”。

1. 在优化之前收集点击和收入数据并建立性能基线。 请参阅“[建立项目组合绩效基准](portfolio-establish-baseline.md)”。

1. 如果基线分析指示需要进行更改，请调整项目组合设置。 请参阅“[编辑项目组合](portfolio-edit.md)”。

1. 查看启动项要求，然后将活动项目组合的状态更改为&#x200B;**[!UICONTROL Optimized]**。 请参阅&quot;[更改项目组合的状态](portfolio-change-status.md)&quot;。

### 持续管理 {#ongoing-management}

启动后，继续评估结果并根据需要调整项目组合：

* 使用自定义警报每天监控性能问题。 审查项目组合绩效、包含的营销活动实体和报表以评估趋势。

* 至少每周审查预测性能和模拟，并调查实际性能和预测性能之间的显着差异。

* 当业务目标或市场条件发生变化时，调整项目组合预算、目标、建模参数以及包含的竞价单位。

* 对于符合条件的旧关键词级别项目组合，请根据需要查看和调整竞价约束。

* （可选）使用项目组合组查看组合性能数据。 组仅影响报表，不影响优化。 请参阅“[管理项目组合组](portfolio-group-manage.md)”。

有关监视节奏、报告和进行这些更改的指导，请参阅“[监视和管理项目组合性能](portfolio-monitor-manage-performance.md)”。

#### 根据需要更改项目组合状态 {#manage-status}

将项目组合状态更改为暂停或继续建模与优化，或者在不再需要某个不活动的项目组合时将其删除。

有关说明，请参阅&quot;[更改项目组合的状态](portfolio-change-status.md)&quot;。 有关完整的状态定义，请参阅“[关于项目组合](portfolio-about.md#portfolio-status)”。

#### 了解更改何时生效 {#execution-timing}

有关竞价、竞价调整和促销活动预算执行时间，请参阅[项目组合的自动竞价周期](portfolio-automated-bid-cycles.md)。

## 具有营销活动和广告组级别优化的项目组合注意事项 {#campaign-ad-group-optimization}

以下启动和测试注意事项对具有营销活动和广告组级别优化的项目组合的[初始设置和启动](#initial-setup)和[持续管理](#ongoing-management)工作流进行了补充。 有关何时使用这些优化级别的指导，请参阅“[关于项目组合](portfolio-about.md#when-to-use)”。

### Launch注意事项 {#launch-considerations}

最初，使用每日支出策略，支出目标基于最近的实际支出，促销活动预算乘数为1.5-2.0。 乘数不是硬性支出限制；如果市场波动或预算不灵活，请使用较低的值。 请参阅&quot;[关于项目组合](portfolio-about.md#campaign-budgets)&quot;，了解促销活动预算限制的计算方式。

在广告网络内，禁用分配给项目组合的营销活动的共享预算和共享竞价策略。

在启用优化之前，请遵循“[建立项目组合性能的基准](portfolio-establish-baseline.md)”。

### 测试优化 {#testing}

使用检验前和检验后比较来区分竞价策略更改的影响和组合优化的影响。

#### [!DNL Google Ads] {#testing-google}

1. 测试将活动竞价策略从CPC更改为项目组合外的智能竞价。

1. 将项目组合之外的智能竞价活动与具有活动或广告组级别优化的项目组合中的活动进行比较。

>[!IMPORTANT]
>
>请勿使用控制和试验营销活动共享预算或更改一个营销活动的预算同时更改两个预算的测试设置。 Search、Social和Commerce需要独立管理营销活动预算以测试项目组合优化。

#### [!DNL Microsoft Advertising] {#testing-microsoft}

测试目标上传时，比较促销活动开始优化已上传目标量度之前和之后的性能。 衡量广告网络中这些指标的ROI和转化率的变化。

避免季节性期间、预算的大幅变动以及与测试无关的变动，这样比较就会隔离使用上传指标的影响。

有关目标上载设置，请参阅“[启用将目标上载到广告网络](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)”。

>[!MORELIKETHIS]
>
>* [关于项目组合](portfolio-about.md)
>* [创建项目组合](portfolio-create.md)
>* [建立项目组合绩效基准](portfolio-establish-baseline.md)
>* [编辑项目组合](portfolio-edit.md)
>* [更改项目组合的状态](portfolio-change-status.md)
>* [监视和管理项目组合性能](portfolio-monitor-manage-performance.md)
>* [项目组合的自动竞价周期](portfolio-automated-bid-cycles.md)
