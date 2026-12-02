---
title: 创建[!DNL ChatGPT Ads]像素
description: 了解如何为[!DNL ChatGPT Ads]帐户创建像素并复制其安装代码。
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '230'
ht-degree: 0%
---
# 创建[!DNL ChatGPT Ads]像素

[!DNL ChatGPT]中的&#x200B;*广告是[!DNL OpenAI]*&#x200B;的试点功能

[!DNL ChatGPT Ads]像素用于测量[!DNL ChatGPT Ads]帐户的网站活动。 创建并实施像素后，可将其用作[转化事件](conversion-event-chatgpt-create.md)的数据源。 每个像素都会为所选的广告商保存，并且无法在广告商之间共享。

开始之前，[将您的广告帐户](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account)连接到Search、Social和Commerce。 创建像素需要编辑转换的权限。

有关转化测量如何在[!DNL ChatGPT Ads]中工作以及如何提高测量质量的更多信息，请参阅[[!DNL ChatGPT Ads] 有关转化测量的文档](https://help.openai.com/en/articles/20001409-conversion-measurement)。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Goals]>[!UICONTROL Conversions]**。

1. 单击&#x200B;**[!UICONTROL ChatGPT Ads]**&#x200B;选项卡。

1. 从&#x200B;**[!UICONTROL ChatGPT ad account]**&#x200B;列表中，选择帐户。

1. 单击&#x200B;**[!UICONTROL Pixel]**，然后单击右上角的&#x200B;**[!UICONTROL Create pixel]**。

1. 输入包含3-30个字符的&#x200B;**[!UICONTROL Pixel name]**。

1. 单击&#x200B;**[!UICONTROL Create pixel]**。

1. 在&#x200B;**[!UICONTROL Copy Pixel Code]**&#x200B;对话框中，单击该代码旁边的![复制像素代码](/help/search-social-commerce/assets/clone-new.png "复制像素代码&#x200B;")**[!UICONTROL Copy pixel code]**。

   要单独复制&#x200B;**[!UICONTROL Pixel ID]**，请单击ID旁边的![复制像素ID](/help/search-social-commerce/assets/clone-new.png "复制像素ID ")**[!UICONTROL Copy pixel ID]**。

1. 将复制的代码添加到要测量活动和转化率的网站的每个页面。 按照[!DNL OpenAI] [转换测量指令](https://help.openai.com/en/articles/20001409-conversion-measurement)实现您要跟踪的像素和事件。

接下来，[创建一个使用该像素作为其数据源的转化事件](conversion-event-chatgpt-create.md)。

>[!MORELIKETHIS]
>
>* [创建 [!DNL ChatGPT Ads] 转化事件](conversion-event-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] 营销活动设置](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
