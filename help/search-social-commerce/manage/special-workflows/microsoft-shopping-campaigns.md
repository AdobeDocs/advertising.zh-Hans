---
title: 实施[!DNL Microsoft Advertising]购物营销活动
description: 了解用于设置[!DNL Microsoft Advertising]购物营销活动的工作流。
exl-id: fd10237b-864d-4808-8644-3fcb18edebde
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2SXWaNmPPcXmljB2DUKq9DNWgPv9Qb-0t3SJcdO6aR8'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 0%
---
# 实施[!DNL Microsoft Advertising]购物营销活动

购物营销活动中的广告使用有关您现有[!DNL Microsoft Merchant Center]产品信息源中的产品的数据（而不是关键字）来确定显示广告的方式和位置。

[!DNL Microsoft]购物营销活动以[!DNL Microsoft Advertising Shopping Network]为目标。 购物营销活动的设置包括销售产品的指定国家/地区和优先级（[!DNL High]、[!DNL Medium]或[!DNL Low]）。 您可以选择筛选库存以通告具有特定属性的产品，以及定位或排除特定位置和设备类型。

通过在广告组级别设置多级&#x200B;*[产品组](/help/search-social-commerce/manage/product-groups-manage.md)*，您可以控制哪些产品与购物广告一起显示。 产品组基于任何产品属性（类别、产品类型、品牌、条件、产品ID和自定义标签），您最多可以创建七个级别的产品组来包含或从竞价中排除，不包括“[!UICONTROL All Products]”。 您可以在最低级别的产品组中设置竞价，对所有匹配产品使用相同的竞价。 当同一产品包含在多个促销活动中时，[!DNL Microsoft Advertising]将首先使用促销活动级别的优先级来确定哪个促销活动（及相关竞价）符合广告竞价的条件。 如果所有促销活动具有相同的优先级，则具有最高竞价的促销活动符合条件。

## 设置[!DNL Microsoft Advertising]购物营销活动的步骤

您可以使用针对[!DNL Microsoft Advertising]（旧版UI）的[库存馈送模板](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md)、使用[批量处理工作表](/help/search-social-commerce/set-up/bulksheets/about.md)或者单独设置购物营销活动。 以下说明包含创建单个实体的链接。

1. 设置您的[!DNL Microsoft Merchant Center]帐户并使用产品数据填充该帐户。

1. [允许搜索、社交和Commerce从 [!DNL Microsoft Merchant Center] 帐户](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account)下载数据。

1. [在[!UICONTROL Basic Settings]选项卡上创建一个将&#x200B;**[!UICONTROL Campaign Type]**&#x200B;设置为&#x200B;**[!UICONTROL Shopping Network]**&#x200B;的营销活动](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create)。

1. [在营销活动中创建一个广告组](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create)，并在[!UICONTROL Budget Options]选项卡中设置默认&#x200B;**[!UICONTROL Bid]**。

   您可以覆盖单个产品组的默认出价。

1. 为广告组创建产品组：

   1. [创建“[!UICONTROL All Products]”产品组](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products)。

   1. （可选） [创建子产品组](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child)。

   1. （可选）创建包含[&#128279;](/help/search-social-commerce/manage/ads/ad-settings-microsoft-product.md)促销行的[产品广告](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create)，以使其可能包含在广告组中的每个购物广告中。

      Microsoft Advertising会为每个广告动态生成广告副本和登陆页面URL。

      >[!NOTE]
      >
      >即使广告组不包含广告实体，[!DNL Microsoft Advertising]仍会显示产品的广告。

1. （可选）要跟踪广告的点击次数，请使用[购物广告跟踪模板格式](/help/search-social-commerce/tracking/formats-click-tracking-microsoft.md)创建跟踪URL。 最佳实践是在帐户、营销活动或产品组设置中将跟踪URL添加到&#x200B;**[!UICONTROL Tracking Template]**。 为便于维护，请尽可能将其添加到最高级别。

   或者，您也可以将跟踪URL添加到[!DNL Microsoft Merchant Center]帐户内的产品数据中。 为此，请在产品信息源的自定义列“[bingads_redirect](https://help.ads.microsoft.com/#apex/3/en/51084)”中包含跟踪URL以及相应的“link”或“mobile_link”字段中的值。 “bingads_redirect”字段中的值将替换“link”和“mobile_link”字段中的值。 使用此方法生成的URL不包括“搜索”、“Social”和“Commerce”帐户或营销活动设置中指定的任何跟踪参数。

1. 由[生成](/help/search-social-commerce/reports/management/report-manage.md)“[[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md)”监视性能。

1. 根据需要：

   1. [编辑营销活动设置](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit)以调整营销活动预算。

      如果促销活动属于某个项目组合，则项目组合设置“[!UICONTROL Auto adjust campaign budget limits]”允许Search、Social和Commerce优化该项目组合中所有促销活动的预算。

   1. [调整现有产品组的最高出价](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc)，[删除您不再想为其创建广告的产品组](/help/search-social-commerce/manage/product-groups-manage.md#node-delete)，或者添加[新的“[!UICONTROL All Products]”产品组](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products)或[新的子产品组](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child)为其他产品创建广告。

>[!NOTE]
>
>* 查看使用[批量处理工作表](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-microsoft.md)和[库存馈送模板](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-microsoft-shopping.md)管理[!DNL Microsoft Shopping]营销活动和产品组的必填字段（旧版UI）。
>* 有关[!DNL Microsoft Shopping]营销活动的详细信息，请参阅[[!DNL Microsoft Advertising] 文档](https://help.ads.microsoft.com/#apex/3/en/50903)。
