---
title: 关于DSP中的[!DNL ChatGPT Ads]
description: 了解DSP中的ChatGPT广告，包括资格、入门、Adobe Analytics跟踪、计费和促销活动管理。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 0%
---
# 关于DSP中的[!DNL ChatGPT Ads]

*Beta功能*

通过[!DNL Adobe] DSP与[!DNL OpenAI Ads]的集成，您可以运行[!DNL ChatGPT Ads]聊天卡广告，这些广告显示在[!DNL ChatGPT]对话中。 对于此功能，DSP会创建一个对话式广告帐户，并代表贵组织购买媒体。 您将无法从ads.openai.com访问广告帐户。 使用此功能测试AI媒体，而不与[!DNL ChatGPT Ads]建立直接关系。

您将单独管理[!DNL ChatGPT Ads]对话广告帐户，包括其促销活动、广告组和广告，并独立于结构不同的常规DSP促销活动。 您还将与您的DSP促销活动分开[查看 [!DNL ChatGPT Ads] 促销活动、广告组和广告](campaign-manage.md#campaign-views-about)的效果数据。

在[!UICONTROL Conversational Ads]内，您还可以[创建跟踪像素](conversion-pixel-create.md)和[转化事件](conversion-event-create.md)、[管理自定义受众](audience-manage.md)和[查看帐户的更改历史记录](change-history-view.md)。

## 资格 {#eligibility}

以下内容确定此功能是否适用：

* **现有[!DNL Search, Social, & Commerce]客户：**&#x200B;如果您的广告商已使用[!DNL Search, Social, & Commerce]，则[在Search、Social和Commerce](/help/search-social-commerce/manage/campaigns/campaign-manage.md)中而不是在DSP中创建和管理其 [!DNL ChatGPT Ads] 促销活动。

* **受限制的行业：**&#x200B;所有类别的广告商都可以创建对话式广告帐户。 受限制的类别（如金融服务和医疗保健）需要额外的[!DNL OpenAI]审核，并逐个审批。 帐户创建不能保证广告投放。

如果所选广告商不合格，则[!UICONTROL Accounts]和[!UICONTROL Campaigns]选项卡将指明原因。 您仍然可以使用广告商选择器切换到其他广告商。

要使用该功能，请联系您的[!DNL Adobe]客户团队以开始载入流程。

## [!DNL ChatGPT Ads]的[!DNL Adobe Analytics]跟踪 {#analytics-tracking}

通过[!DNL Adobe Analytics for Advertising]集成，您可以在[!DNL Analytics]中测量与[!DNL ChatGPT Ads]营销活动关联的网站活动。 DSP将以下信息发送到[!DNL Analytics]：您的聚合促销活动量度（展示次数、点击量和媒体支出）和点击级别跟踪器（包括唯一标识符[ef_id]和广告级别标识符[广告ID、广告组ID、促销活动ID和广告帐户ID]）。

请咨询您的[!DNL Adobe]帐户团队，以确认广告商的集成已配置为接收[!DNL ChatGPT Ads]数据。 要跟踪和报告营销活动数据，您将为每个[!DNL ChatGPT Ads]帐户指定[!DNL Analytics]报表包，而不是使用为广告商的[!DNL Analytics]集成指定的报表包。

创建或编辑帐户时，请在[帐户设置](account-manage.md#account-settings)中启用跟踪并指定报表包。 您还可以在[营销活动设置](campaign-manage.md#campaign-settings)中启用或禁用单个营销活动的跟踪。

此设置与创建[!DNL OpenAI] [跟踪像素](conversion-pixel-create.md)和[转化事件](conversion-event-create.md)是分开的。

## 计费 {#billing}

当月末使用其他发票时，使用您DSP帐户的计费货币和计费时区向您计费[!DNL ChatGPT Ads]（无论 [!DNL ChatGPT Ads] 帐户[&#128279;](account-manage.md#account-settings)使用的货币和时区如何）。 有关计费问题，请联系您的[!DNL Adobe]客户团队。

>[!MORELIKETHIS]
>
>* [管理 [!DNL ChatGPT Ads] 对话式广告帐户](account-manage.md)
>* [管理 [!DNL ChatGPT Ads] 对话式广告促销活动、广告组和广告](campaign-manage.md)
