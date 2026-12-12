---
title: 为潜在客户实施[!DNL Google Ads]增强型转化
description: 了解用于为潜在客户设置[!DNL Google Ads]增强型转化的工作流。
feature: Search Campaign Management, Conversions
exl-id: b708c9f2-2962-45d9-8780-4e96ef2ae8f7
TQID: 'https://experienceleague.adobe.com/yFJJ662wcsm2KLzCIpxXo6F8nPsklVItHMTBk1h6wHg'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '430'
ht-degree: 0%
---
# 为潜在客户实施[!DNL Google Ads]增强型转化

仅&#x200B;*[!DNL Google Ads]个帐户*

[[!DNL Google Ads] 潜在客户的增强型转化](https://support.google.com/google-ads/answer/9888656)允许您使用第一方转化数据将用户映射到离线转化。 在点击ID不可用的环境中对潜在客户使用增强型转化，例如跟踪由网站潜在客户产生的电话或电子邮件销售。

在Search、Social和Commerce中，您可以：

* [在[!UICONTROL Other Networks]选项卡上的[!UICONTROL Goals] > [!UICONTROL Conversions]中查看潜在客户](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md)的现有增强型转化。

  搜索、社交和Commerce每天在广告商所在时区的05:00同步您现有的潜在客户增强转化。

* 为潜在客户创建增强型转化。

* 上传第一方离线转化数据以映射到潜在客户的增强转化。

* 将潜在客户的增强转化作为指标包含在报表中，并将加权指标包含在优化目标中。

要使用此功能，请完成以下步骤。 您可以选择撤消创建转化跟踪标记和创建转化操作的步骤。

1. 在[!DNL Google Ads]内，选择启用潜在客户的增强型转化：

   1. 打开帐户的转换设置。

   1. Select为潜在客户提供了增强的转化选项，并接受服务条款。

   1. Select是使用[!DNL Google]标记还是[!DNL Google Tag Manager]创建转化标记。

1. 配置并实施标记以跟踪转化操作。

   有关说明，请参阅[!DNL Google Ads]帮助以使用 [!DNL Google] 标记[&#128279;](https://support.google.com/google-ads/answer/11021502)为潜在客户[创建增强型转化标记，或使用 [!DNL Google Tag Manager]](https://support.google.com/google-ads/answer/11347292)为创建标记。

1. 为[搜索、社交和Commerce](/help/search-social-commerce/goals/conversions/conversion-action-google-create.md)或[Google广告](https://support.google.com/google-ads/answer/12216226)中的潜在客户创建增强型转化操作。

   如果您在Search、Social和Commerce中创建转换操作，请选择&#x200B;**[!UICONTROL Create Conversion]**&#x200B;作为&#x200B;**[!UICONTROL Setup Method]**，选择&#x200B;**[!UICONTROL Import conversion]**&#x200B;作为&#x200B;**[!UICONTROL Type of conversions]**。 您可以为单个[!DNL Google Ads]帐户创建转换操作，而不是为经理帐户级别创建转换操作。

1. 根据需要，经常上传第一方数据（包括经过哈希处理的电子邮件地址或电话号码）以归因于指定帐户的转化。 您可以从[搜索、社交和Commerce](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)中或使用[!DNL Google Data Manager]完成此步骤。

   * 在Search、Social和Commerce中，您可以下载[!DNL Microsoft Excel]格式的模板，输入转化数据并将文件保存在本地，然后上传编辑后的文件。 该模板包含列，用于指示是否征得用户同意将数据上传到[!DNL Google]以用于广告和广告个性化。

     所有上传的数据已实时同步到[!DNL Google Ads]。

   * 有关使用[!DNL Google Data Manager]上载数据的详细信息，请参阅“[关于数据管理器](https://support.google.com/google-ads/answer/14639041)”。

>[!MORELIKETHIS]
>
>* [为潜在客户的 [!DNL Google Ads] 增强型转化创建转化操作](/help/search-social-commerce/goals/conversions/conversion-action-google-create.md)
>* [上载离线转化数据以进行增强型转化](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)
