---
title: 项目组合的自动竞价周期
description: 了解优化项目组合的竞价、竞价调整和促销活动预算可能何时发生变化。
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
source-wordcount: '360'
ht-degree: 0%
---
# 项目组合的自动竞价周期

搜索、Social和Commerce可以在以下时间更改优化项目组合中CPC促销活动的竞价和自动竞价调整。 所有时间均在广告商所在的时区内。

## 竞价和竞价调整执行 {#bid-execution}

| 执行时间 | 适用的项目组合 | 条件 |
| --- | --- | --- |
| 00:00 （午夜） | 所有符合条件的优化项目组合 | 常规的每日竞价执行周期开始。 |
| 07:00-11:00，每小时 | 启用了当天优化的合格旧关键词级别项目组合 | 根据需要对[!DNL Google Ads]和[!DNL Microsoft Advertising]营销活动中的竞价单位进行了更改。 |
| 12:00 （中午） | 符合条件的优化项目组合 | 启用[!UICONTROL Automatically adjust campaign budget limits]后，11:30之前进行的支出目标更改可能需要在常规执行周期之间更改预算和竞价。 对于当天优化的项目组合，当不需要更改竞价时，将跳过此周期。 |
| 13:00-17:00，每小时 | 启用了当天优化的合格旧关键词级别项目组合 | 根据需要对[!DNL Google Ads]和[!DNL Microsoft Advertising]营销活动中的竞价单位进行了更改。 |

当启用自动设备、位置或受众竞价调整时，相关调整可能会在同一执行时间发生变化。

>[!NOTE]
>
>当趋势稳定并与预测一致或更改不会影响收入时，竞价和竞价调整不会更改。 当投资组合因零印象投标而超支超过20%时，它们也不会改变。

## Campaign预算调整 {#budget-adjustments}

启用[!UICONTROL Automatically adjust campaign budget limits]后，促销活动预算调整在21:00开始，然后才开始正常竞价。 在常规执行周期之间更改项目组合支出目标可能还需要中午对活动预算进行调整。

对于具有[!UICONTROL Enable Intraday Model And Optimize]的旧版关键词级别项目组合，对[!DNL Google Ads]和[!DNL Microsoft Advertising]营销活动预算的必要更改将在下一小时的（而不是等到中午）执行。 例如，在10:30进行的更改可能会导致在11:00进行预算调整。

混合项目组合具有一个单独的[!UICONTROL Enable Intraday Pacing]选项，该选项每天多次调整营销活动预算。 这不是旧版当天竞价执行计划。 有关这两个选项的适用性和概述，请参阅[关于项目组合](portfolio-about.md#intraday-bidding)。

您可以使用“[查看产品组合的更改历史记录和竞价更改历史记录](portfolio-view-change-history.md)”来查看竞价更改。

>[!MORELIKETHIS]
>
>* [关于项目组合](portfolio-about.md)
>* [Portfolio设置](portfolio-settings.md)
>* [查看项目组合的更改历史记录和竞价更改历史记录](portfolio-view-change-history.md)
>* [监视和管理项目组合性能](portfolio-monitor-manage-performance.md)
