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
source-git-commit: e8b0ea68e69738457b4cd7b7384209ff92216736
workflow-type: tm+mt
source-wordcount: '762'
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

## 最佳实践

* 围绕通用主题组织每个资源组，例如产品类别或服务类型。 您可以组合同一组中的资产以创建广告，从而确保它们一起工作。 提供各种高质量文本、图像和视频资产，以支持更多广告格式和库存。 请参阅[!DNL Google Ads]帮助&quot;[资产组的工作方式](https://support.google.com/google-ads/answer/10724748?hl=en)&quot;。

* 运行新的营销活动至少六周，以便给[!DNL Google Ads]个机器学习时间来收集数据并优化性能，然后再评估结果。 避免在此初始学习期间频繁更改预算、竞价策略或营销活动状态。 查看[!DNL Google Ads]帮助“针对所有业务类型[&#128279;](https://support.google.com/google-ads/answer/11385582?hl=en)的Performance Max促销活动的优化提示”。

## 与搜索营销活动的交互

效果最佳的营销活动补充了基于关键字的搜索营销活动。 [!DNL Google Ads]确定当同一帐户中的多个营销活动可以匹配一个搜索时，符合条件的广告将提供哪个广告：

* 与搜索词相同的符合条件的完全匹配关键词具有高于效果最佳的营销活动的优先级。 这并非每个匹配类型的搜索关键词的一揽子首选项。

* 相同的短语和广泛匹配的关键字以及性能最高的搜索主题具有下一级别的优先级。 对于与搜索词不相同的候选人，[!DNL Google Ads]考虑相关性。 当候选广告具有相同优先级时，将优先显示广告排名最高的广告。

* 对于同时符合[!DNL AI Max]搜索词匹配和最大性能条件的搜索，[!DNL Google Ads]使用广告排名选择提供的广告。

这些偏好设置取决于资格。 预算限制、定位、搜索量小或者广告或登陆页面不批准，可能会阻止搜索促销活动提供服务。 首选项也不适用于购物广告格式。

有关详细信息和例外，请参阅[!DNL Google Ads]帮助“[关于Google广告帐户中的广告组和资源组优先级](https://support.google.com/google-ads/answer/2756257?hl=en)”和“[有关搜索促销活动的AI Max的常见问题解答](https://support.google.com/google-ads/answer/15913066?hl=en)”。

## [!DNL Google Ads]中旅行目标的最高性能

[!DNL Google Ads]还为旅行目标提供最高性能，以帮助酒店在其广告渠道中推动预订。 这些营销活动使用特定于资产的资产组，并且可以从酒店数据中建议图像、标题、描述和URL。 您可以在[!DNL Google Ads]中创建属性列表或链接现有的[!DNL Hotel Center]帐户，并使用特定于属性的报表来评估每个酒店的绩效。 直接在[!DNL Google Ads]中设置旅行目标营销活动。 有关特定于属性的设置和报告，请参阅[!DNL Google Ads]帮助&quot;[关于旅游目标的性能最大值](https://support.google.com/google-ads/answer/12200336?hl=en)&quot;和&quot;[关于旅游目标入门](https://support.google.com/google-ads/answer/12415140?hl=en)&quot;。
