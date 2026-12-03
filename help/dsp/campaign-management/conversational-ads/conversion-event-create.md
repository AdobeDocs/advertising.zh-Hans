---
title: 为[!DNL ChatGPT Ads]创建转化事件
description: 了解如何创建基于像素的转化事件以跟踪或优化ChatGPT广告促销活动。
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
source-wordcount: '198'
ht-degree: 0%
---
# 为[!DNL ChatGPT Ads]创建转化事件

*Beta功能*

转化事件定义了一个网站操作以衡量[!DNL ChatGPT Ads]营销活动。 在配置[营销活动](campaign-manage.md#campaign-settings)时，您可以选择转化事件来定义哪些网站操作会计为营销活动的转化。

在创建事件之前，[为同一对话式广告帐户创建一个跟踪像素](conversion-pixel-create.md)，用作转化活动的来源。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子菜单中，单击&#x200B;**[!UICONTROL Conversions]**。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 单击&#x200B;**[!UICONTROL Conversion Events]**&#x200B;选项卡。

1. 单击&#x200B;**[!UICONTROL Create event]**。

1. 指定事件设置：

   * **[!UICONTROL Conversion name]：**&#x200B;输入1-30个字符的名称。 此名称将显示在报告和营销活动设置中。

   * **[!UICONTROL Data source]：** Select发送事件的像素。

   * **[!UICONTROL Base event]：** Select要跟踪的操作，如&#x200B;*已创建订单*&#x200B;或已创建潜在客户&#x200B;**。 要指定自定义操作，请选择&#x200B;**&#x200B;[!UICONTROL Enter custom event]&#x200B;**，然后输入&#x200B;**&#x200B;[!UICONTROL Custom event name]**。 使用1-64个小写字母、数字、下划线(`_`)或连字符(`-`)。 自定义事件名称不能是内置事件名称或`custom`。

   * **[!UICONTROL Attribution window]：** Select *7天*、*14天*&#x200B;或&#x200B;*30天*（默认值）。

1. 单击&#x200B;**[!UICONTROL Create event]**。

>[!MORELIKETHIS]
>
>* DSP中的[关于 [!DNL ChatGPT Ads] &#x200B;](about.md)
>* [创建跟踪像素](conversion-pixel-create.md)
>* [管理对话式广告营销活动](campaign-manage.md)
