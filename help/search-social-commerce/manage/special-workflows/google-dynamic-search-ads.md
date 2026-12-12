---
title: 实施[!DNL Google Ads]动态搜索广告
description: 了解用于设置[!DNL Google Ads]动态搜索广告的工作流。
exl-id: 69e5069f-3f82-4ee3-841a-0c1292677223
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2HsYFUdcvlEr9-LZHMtgS07jZ5A0DOMEj-byGZlf6aE'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '599'
ht-degree: 0%
---
# 实施[!DNL Google Ads]动态搜索广告

*[!DNL Google Ads]仅搜索具有创意级别或关键词和创意级别跟踪的营销活动*

动态搜索广告使用网站中的内容而不是关键字来确定何时显示广告。 您可以定义网站中的页面，这些页面的内容将用于定位动态搜索广告，方法是为广告组设置单独的动态搜索目标，或者选择促销活动级别的设置，以使用网站内容定位您的广告。

您可以单独设置动态搜索广告，也可以使用批量工作表进行设置。 以下说明包含创建单个实体的链接。

## 设置[!DNL Google Ads]动态搜索广告的步骤

1. [为动态搜索广告创建营销活动](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create)：

   1. 在[!UICONTROL Budget Options]选项卡上，最初将营销活动预算设置为每日搜索营销活动支出的10%。

      您可以在广告证明其价值后增加预算。

   1. （如果您希望[!DNL Google Ads]根据您网站的内容显示您的动态搜索广告）请在[!UICONTROL DSA Options]选项卡上指定&#x200B;**[!UICONTROL Website Domain]**&#x200B;中的根域以及&#x200B;**[!UICONTROL DSA Language]**&#x200B;中的域的语言。

      >[!NOTE]
      >
      >您的域必须按[!DNL Google Ads]有机搜索索引编制索引才能定位。 此外，如果域包含多种语言的页面，并且您希望定位所有语言，则请为每个语言创建单独的营销活动。

      如果您不使用网站域来定位广告，则请为每个广告组创建动态搜索目标（请参阅步骤4）。 您可以单独创建目标[&#128279;](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create)或使用[批量工作表](/help/search-social-commerce/set-up/bulksheets/about.md)。

   1. 在[!UICONTROL Basic Settings]选项卡上，将&#x200B;**[!UICONTROL Campaign Type]**&#x200B;设置为&#x200B;**[!UICONTROL Search Network Only]**（不是显示网络）。

   1. （可选）在[!UICONTROL Additional Campaign Information]选项卡上的&#x200B;**[!UICONTROL Negative Keywords]**&#x200B;中排除关键字。

   1. （可选）在[!UICONTROL URL Options]选项卡上配置营销活动级别&#x200B;**[!UICONTROL Tracking Template]**，该级别将覆盖帐户级别跟踪模板，但可以在较低级别覆盖。

      （使用Adobe Analytics但不包含服务器端跟踪的广告商）要包含对Search、Social和Commerce中指向[!DNL Analytics]的数据馈送的跟踪，请将AMO ID跟踪代码添加到帐户级别[!UICONTROL Landing Page Suffix]，从而将该代码附加到最终URL中。 较低级别的后缀将覆盖帐户级别的后缀，因此请将AMO ID包含在任何覆盖的后缀中。 查看 [!DNL Analytics]&#x200B;[&#128279;](/help/integrations/analytics/ids.md)使用的Adobe Advertising ID。

1. [在营销活动中创建一个广告组](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create)，包括以下步骤：

   1. 在[!UICONTROL Ad Group Details]选项卡上，将&#x200B;**[!UICONTROL Ad Group Type]**&#x200B;设置为&#x200B;**[!UICONTROL Search Dynamic]**。

   1. 在[!UICONTROL Budget Options]选项卡上，为所有广告设置默认&#x200B;**[!UICONTROL Bid]**。

      您可以覆盖单个动态搜索目标的默认竞价（如果进行了配置）。

   1. （可选）在[!UICONTROL URL Options]选项卡上配置广告组级别&#x200B;**[!UICONTROL Tracking Template]**，该级别将覆盖更高级别的任何跟踪模板，但可以在广告级别覆盖。

1. [在广告组内创建每个动态搜索广告](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create)。

   在[!UICONTROL Basic Settings]中Select网络、帐户、营销活动、广告组和广告类型，然后指定[扩展的动态搜索广告设置](/help/search-social-commerce/manage/ads/ad-settings-google-dsa.md)。

   [!DNL Google Ads]动态生成每个广告的标题、显示URL和登陆页面URL。 您可以选择将重定向和跟踪添加到[!UICONTROL Tracking URL]中的广告级别&#x200B;**[!UICONTROL Tracking Template]**，这将覆盖更高级别的跟踪模板。

1. （当您在促销活动设置的[!UICONTROL DSA Options]选项卡上不包含根域和域的语言时，此为必填字段；否则为可选字段）[为广告组创建动态搜索目标](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create)。 您可以选择使用目标级别竞价覆盖广告组级别竞价。

   目标定义广告网络使用网站中的所有页面还是部分页面来定位动态搜索广告。 要最佳跟踪性能，请为每个动态搜索目标配置一个广告组的营销活动，并包含定向所有标准的广告组。

1. 如有必要，[编辑营销活动设置](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit)以调整营销活动预算，并通过从营销活动中排除其他关键字来优化流量。
