---
title: 实施[!DNL Google Ads]个效果最佳的营销活动
description: 了解用于设置效果最佳的[!DNL Google Ads]营销活动的工作流。
exl-id: 4208774c-e4dd-499d-987e-933fe073c04f
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2vNnyo0W66ZuIZ3cY1nlSYWTjEPOiNXkc-ppbuxNMnI'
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '334'
ht-degree: 0%
---
# 实施[!DNL Google Ads]个效果最佳的营销活动

在[!DNL Google Ads]个效果最佳的营销活动中，您无需设置广告组、广告或关键字。 相反，您可以在促销活动设置中指定一个或多个资产组，包括标题、说明以及上传的图像、徽标和[!DNL YouTube videos]。 [!DNL Google Ads]自动组合资源以根据渠道（如[!DNL YouTube]、[!DNL Gmail]或[!DNL Search]）提供广告。

您可以在[!UICONTROL Manage] > [!UICONTROL Campaigns]视图中查看效果最佳的现有营销活动，以及采用表格和趋势图格式的效果数据。 报告和Adobe Analytics中也提供了营销活动级别的效果数据（适用于具有[Analytics集成](/help/integrations/analytics/overview.md)的广告商）。 资产组性能数据在“[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)”中可用。 要在[!DNL Analytics]中查看效果最佳的营销活动的效果数据，该营销活动必须使用[升级的AMO ID跟踪代码](https://experienceleague.adobe.com/zh-hans/docs/analytics/components/dimensions/amo-id#dimension-items)（用于跟踪营销活动ID和广告组ID）。

>[!NOTE]
>
>* 您可以上传图像和徽标，也可以从[!UICONTROL Asset Library]中选择它们。 指向[!DNL Google Merchant Center]产品馈送的链接不受支持。
>* 只有必需的设置可用。 对于可选设置，请登录到[!DNL Google Ads]编辑器。
>* 不支持列出组。 要管理和查看列表组的数据，请登录[!DNL Google Ads]编辑器。

## 设置[!DNL Google Ads]效果最佳营销活动的步骤

您可以从[!UICONTROL Manage] > [!UICONTROL Campaigns]视图中单独设置效果最佳的营销活动。

1. [在[!UICONTROL Basic Settings]选项卡上创建一个将&#x200B;**[!UICONTROL Campaign Type]**&#x200B;设置为&#x200B;**[!UICONTROL Performance Max]**&#x200B;的营销活动](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create)。

   指定[!UICONTROL Campaign Details]、[!UICONTROL Budget Options]、[!UICONTROL Campaign Targeting]和[!UICONTROL URL Options]选项卡上的设置。 在[!UICONTROL Additional Campaign Information]选项卡上，可选地输入&#x200B;**[!UICONTROL Negative Keywords]**，输入&#x200B;**[!UICONTROL Negative Websites]**，和/或覆盖&#x200B;**[!UICONTROL Campaign Tracking]**&#x200B;选项。

1. 在营销活动设置的[!UICONTROL Asset Groups]部分中，创建资源组并指定营销活动的资源：

   1. 指定第一个资产组的设置，包括图像、徽标和可选[!DNL YouTube]视频。 您可以上传图像和徽标或从[!UICONTROL Asset Library]中选择它们；对于视频，您可以输入URL或从[!UICONTROL Asset Library]中选择视频。

      请参阅资产组设置的[说明](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md)以了解要求和规范。

   1. 根据需要添加其他资源组。

1. 单击&#x200B;**[!UICONTROL Review and Save]**，查看设置，然后单击&#x200B;**[!UICONTROL Create]**。

1. （可选）将营销活动添加到混合项目组合以进行优化。
