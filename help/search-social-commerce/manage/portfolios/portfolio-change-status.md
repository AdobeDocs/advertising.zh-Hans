---
title: （新UI）更改项目组合的状态
description: 了解如何在不打开项目组合设置的情况下更改项目组合的状态或删除一个或多个非活动项目组合。
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 0%
---
# （新UI）更改项目组合的状态

*Beta功能*

您可以快速更改[项目组合的状态](/help/search-social-commerce/manage/portfolios/portfolio-about.md#portfolio-status)，而无需打开完整的项目组合设置。

要停止收集相关营销活动的成本/点击/展示次数数据和收入数据，请删除项目组合。 删除项目组合后，该组合在“搜索”、“社交”和“Commerce”中不可用。

项目组合状态的所有更改都记录在该项目组合的更改历史记录中。

>[!NOTE]
>
>您可以使用[项目组合批量处理工作表](portfolio-bulksheets.md)更改多个项目组合的状态。

## 从[!UICONTROL Portfolios]视图中优化、激活或停用项目组合

1. 在主菜单中，单击&#x200B;**[!UICONTROL Manage]>[!UICONTROL Portfolios]**。

1. 将光标悬停在项目组合行上，然后单击[!UICONTROL Portfolio Status]旁边的![编辑](/help/search-social-commerce/assets/edit.png "编辑")。

1. 更改状态：

   * 要激活非活动或优化的项目组合，请选择&#x200B;**[!UICONTROL Active]**。

   * 要停用活动或优化的项目组合，请选择&#x200B;**[!UICONTROL Inactive]**。

   * 要优化（启动）活动项目组合，请执行以下操作：

     1. Select **[!UICONTROL Optimized]**。

     1. 在确认消息中，单击&#x200B;**[!UICONTROL Update]**。

     1. 如果出现其他确认消息，请按照提示应用更改。

     >[!NOTE]
     >
     >* 仅当项目组合已处于活动状态并包含至少一个活动营销活动（其中至少包含一个活动广告和关键词/投放位置）时，您才可以将状态更改为已优化。
     >* 在将状态更改为已优化之前，必须在广告商的网页中实施转化跟踪标记。 此外，最佳实践是[执行基线分析](portfolio-establish-baseline.md)。
     >* 启动新项目组合时，请确保开始日期为当天或之后。
     >* 即使在性能波动的情况下，也不要在优化后的第一周更改产品组合。
     >* 搜索、Social和Commerce开始优化产品组合后，请让它管理所有未来的营销活动预算和（适用时）竞价更改（适用时）。 搜索、社交和Commerce将覆盖您在广告网络内所做的任何更改。
     >* 您可以通过创建和发布营销活动批量处理工作表，临时为产品组合中的任何优化的CPC营销活动设置手动竞价。 根据已发布的数据所导致的任何竞价更改均适用于一天。 之后，Search、Social和Commerce恢复根据其自身的优化策略设置竞价。

## 从[!UICONTROL Portfolios]视图中删除一个或多个非活动项目组合

您只能删除不活动的项目组合。 如果项目组合已优化或处于活动状态，则必须先将其状态更改为非活动状态，然后才能选择删除它。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Manage]>[!UICONTROL Portfolios]**。

1. 执行以下任一操作：

   * 要删除单个不活动的项目组合，请执行以下操作：

     1. 将光标悬停在项目组合行上并单击&#x200B;**[!UICONTROL ...]>[!UICONTROL Delete]**。

     1. 在确认消息中，单击&#x200B;**[!UICONTROL Confirm]**。

   * 要删除一个或多个不活动的项目组合，请执行以下操作：

     1. Select要删除的每个非活动项目组合旁边的复选框。

     1. 在批量操作工具栏中，单击![删除](/help/search-social-commerce/assets/delete-new.png "删除")。

     1. 在确认消息中，单击&#x200B;**[!UICONTROL Confirm]**。

>[!MORELIKETHIS]
>
>* [创建项目组合](portfolio-create.md)
>* [（新UI）编辑项目组合](portfolio-edit.md)
>* [关于项目组合](portfolio-about.md)
