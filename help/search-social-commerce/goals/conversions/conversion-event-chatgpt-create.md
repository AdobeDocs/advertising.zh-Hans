---
title: 创建[!DNL ChatGPT Ads]转化事件
description: 了解如何为[!DNL ChatGPT Ads]帐户创建转化事件并将其与营销活动关联。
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
source-wordcount: '314'
ht-degree: 0%
---
# 创建[!DNL ChatGPT Ads]转化事件

[!DNL ChatGPT]中的&#x200B;*广告是[!DNL OpenAI]*&#x200B;的试点功能

转化事件定义了您要测量的操作，如购买或注册。 为[!DNL ChatGPT Ads]帐户创建事件，然后将其与营销活动关联。

开始之前，[为帐户创建并实施像素](conversion-pixel-chatgpt-create.md)。 创建转化事件需要编辑转化的权限。

## 创建转化事件

1. 在主菜单中，单击&#x200B;**[!UICONTROL Goals]>[!UICONTROL Conversions]**。

1. 单击&#x200B;**[!UICONTROL ChatGPT Ads]**&#x200B;选项卡。

1. 从&#x200B;**[!UICONTROL ChatGPT ad account]**&#x200B;列表中，选择帐户。

1. 单击&#x200B;**[!UICONTROL Conversion Events]**，然后单击右上角的&#x200B;**[!UICONTROL Create conversion event]**。

1. 指定[转化事件设置](#conversion-event-settings)。

1. 单击&#x200B;**[!UICONTROL Create event]**。

在Search、Social和Commerce中创建事件时，不会在您的网站上实施该事件。 按照[!DNL OpenAI] [转化测量说明](https://help.openai.com/en/articles/20001409-conversion-measurement)从您的网站发送相应的事件。

## 转化事件设置 {#conversion-event-settings}

**[!UICONTROL Conversion name]：**&#x200B;包含1-30个字符的名称。 该名称将显示在报告和营销策划设置中。

**[!UICONTROL Data source]：**&#x200B;发送事件的像素。 Select帐户的一个现有像素。 如果没有可用的像素，请[先创建像素](conversion-pixel-chatgpt-create.md)。

**[!UICONTROL Base event]：**&#x200B;要跟踪的操作，如&#x200B;*[!UICONTROL Order created]*&#x200B;或&#x200B;*[!UICONTROL Registration completed]*。

要指定自定义事件，请选择&#x200B;*[!UICONTROL Enter custom event]*&#x200B;并输入事件名称。 使用1-64个小写字母、数字、下划线或连字符。 该名称不能是内置事件名称，且必须与从您的网站发送的自定义事件匹配。

**[!UICONTROL Attribution window]：**&#x200B;用于将转化归因于广告交互的时段： *[!UICONTROL 7 days]*、*[!UICONTROL 14 days]*&#x200B;或&#x200B;*[!UICONTROL 30 days]*。 默认值为&#x200B;*[!UICONTROL 30 days]*。

## 将事件与营销活动关联

当您[创建或编辑营销活动](/help/search-social-commerce/manage/campaigns/campaign-manage.md)时，请在&#x200B;**[!UICONTROL Campaign Details]**&#x200B;选项卡上的&#x200B;**[!UICONTROL Conversion events]**&#x200B;中选择该事件。

* 对于目标为&#x200B;*[!UICONTROL Conversions]*&#x200B;的新营销活动，请只选择一个事件。 保存活动后，无法更改事件。

* 对于目标&#x200B;*[!UICONTROL Clicks]*&#x200B;或&#x200B;*[!UICONTROL Reach]*&#x200B;的营销活动，您可以选择选择多个事件。

要查看转化性能，请[将转化量度添加到促销活动视图](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md)。

>[!MORELIKETHIS]
>
>* [创建 [!DNL ChatGPT Ads] 像素](conversion-pixel-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] 营销活动设置](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
