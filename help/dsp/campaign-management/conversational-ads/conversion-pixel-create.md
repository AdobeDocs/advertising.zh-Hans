---
title: 为[!DNL ChatGPT Ads]创建跟踪像素
description: 了解如何创建跟踪像素并复制其代码以测量ChatGPT广告的网站活动。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 0%
---
# 为[!DNL ChatGPT Ads]创建跟踪像素

*Beta功能*

创建跟踪像素以将网站活动发送到[!DNL ChatGPT Ads]。 像素属于一个[对话广告帐户](account-manage.md)，无法跨帐户共享。 创建像素后，[创建使用该像素的转化事件](conversion-event-create.md)。 每个营销活动都可以指定转化事件，以针对或跟踪进行优化。

这些跟踪像素与DSP的[!UICONTROL Settings] > [!UICONTROL Conversions]视图中的转化指标分开管理。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子菜单中，单击&#x200B;**[!UICONTROL Conversions]**。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 单击&#x200B;**[!UICONTROL Pixels]**&#x200B;选项卡。

1. 单击&#x200B;**[!UICONTROL Create pixel]**。

1. 输入3至30个字符的&#x200B;**[!UICONTROL Pixel name]**。

1. 单击&#x200B;**[!UICONTROL Create pixel]**。

1. 在&#x200B;**[!UICONTROL Copy pixel code]**&#x200B;对话框中，单击&#x200B;**[!UICONTROL Copy pixel code]**&#x200B;以复制代码。

   您还可以单击&#x200B;**[!UICONTROL Copy pixel ID]**&#x200B;单独复制ID。

1. 单击&#x200B;**[!UICONTROL Done]**。

1. 将像素代码添加到要测量其活动的网站的每个页面中。

有关实现像素和发送事件的信息，请参阅[!DNL OpenAI] [转化测量文档](https://help.openai.com/en/articles/20001409-conversion-measurement){target="_blank"}。

接下来，[创建一个使用像素](conversion-event-create.md)的转化事件。

>[!MORELIKETHIS]
>
>* DSP中的[关于 [!DNL ChatGPT Ads] &#x200B;](about.md)
>* [创建转化事件](conversion-event-create.md)
>* [管理对话式广告营销活动](campaign-manage.md)
