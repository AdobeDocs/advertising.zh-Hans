---
title: '[!DNL ChatGPT Ads]营销活动设置'
description: 引用[!DNL ChatGPT Ads]营销活动的设置。
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '543'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]营销活动设置

[!DNL ChatGPT]中的&#x200B;*广告是[!DNL OpenAI]*&#x200B;的试点功能

## [!UICONTROL Basic Settings]选项卡

*仅新营销活动*

**[!UICONTROL Network]：**&#x200B;广告网络。

**[!UICONTROL Account]：**&#x200B;广告网络帐户。

**[!UICONTROL Campaign Type]：**&#x200B;放置广告的位置：唯一选项是&#x200B;*[!UICONTROL Standard]*，可在[!DNL ChatGPT]中显示广告。

## [!UICONTROL Campaign Details]选项卡

**[!UICONTROL Campaign Name]：**&#x200B;帐户中唯一的促销活动名称。

**[!UICONTROL Status]：**&#x200B;促销活动的显示状态： *活动*&#x200B;或&#x200B;*已暂停*。 新广告营销活动的默认值为&#x200B;*活动*。

**[!UICONTROL Objective]：**&#x200B;促销活动目标： *[!UICONTROL Reach]*、*[!UICONTROL Clicks]*&#x200B;或&#x200B;*[!UICONTROL Conversions]*。 目标确定可用的[广告组竞价选项](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md)：点击支持目标CPC竞价，转化支持目标CPA竞价。 目标CPC和目标CPA竞价不适用于触及营销活动。 保存营销活动后，无法更改目标。

**[!UICONTROL Billing Event]：** （具有目标[!UICONTROL Conversions]的营销活动）是根据&#x200B;*[!UICONTROL Impressions (CPM)]*&#x200B;还是根据&#x200B;*[!UICONTROL Clicks (CPC)]*&#x200B;向您收费。 新营销活动的默认值为&#x200B;*[!UICONTROL Impressions (CPM)]*。 目标确定促销活动优化的内容；开单事件确定计费方式。

**[!UICONTROL Conversion events]：**&#x200B;要与营销活动关联的帐户的现有转化事件：

* 对于目标为&#x200B;*[!UICONTROL Conversions]*&#x200B;的新营销活动，请只选择一个事件。 保存活动后，无法更改事件。

* 对于目标&#x200B;*[!UICONTROL Clicks]*&#x200B;或&#x200B;*[!UICONTROL Reach]*&#x200B;的营销活动，您可以选择选择多个事件。

您可以从[!UICONTROL Goals] > [!UICONTROL Conversions] > [!UICONTROL ChatGPT Ads] [创建转化事件](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)。 要查看性能，请[将转化量度添加到营销活动视图](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md)。

**[!UICONTROL Location Targets]：**&#x200B;支持的用户地理位置，可作为目标包含或从营销活动中排除。 默认情况下，会定向所有受支持的位置。

* 要定位所有位置，请勿选择任何位置。

* 要包括一个位置及其子位置，请单击相邻圆一次。

* 要排除某个位置及其子位置，请单击相邻圆两次。

* 要将位置展开到其子组件中（如地区、地区或城市），请单击位置名称。

* 要搜索位置，请在输入字段中输入或粘贴位置的前三个字符。

**[!UICONTROL Platform Targets]：** （可选）广告可以在其上运行的设备平台： *[!UICONTROL Android app]*、*[!UICONTROL Android web]*、*[!UICONTROL Desktop web]*、*[!UICONTROL iOS app]*&#x200B;和&#x200B;*[!UICONTROL iOS web]*。 默认情况下，将选择所有平台。 要缩小定位范围，请删除不想定位的平台。 您必须至少定位一个平台。

**[!UICONTROL Landing Page Suffix]：**（可选）任何要附加到登陆页面URL末尾以跟踪信息的参数。 示例： `param1=value1&param2=value2`。

**[!UICONTROL Include audience]：**（可选）其用户有资格在营销活动中查看广告的帐户的现有[自定义受众](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create)。 只有已就绪且具有至少25,000个匹配用户的受众才可选。 受众规模将显示为范围，而不是确切计数。

**[!UICONTROL Exclude audience]：**（可选）对于其用户不应在营销活动中看到广告的帐户，其现有[自定义受众](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create)。 只有准备就绪的受众才可供选择。 可以排除匹配用户数少于25,000的就绪受众，即使不能包含这些受众也是如此。

仍在处理的受众、没有匹配的用户或处理失败的受众不可用于包含或排除。

**[!UICONTROL Budget type]：**&#x200B;促销活动预算的类型： *[!UICONTROL Daily budget]*&#x200B;或&#x200B;*[!UICONTROL Campaign total budget]*。 保存活动后，无法更改预算类型。

**[!UICONTROL Budget]：**&#x200B;指定预算类型的预算（以帐户的币种表示）。 每日预算的最小值为25，营销活动总预算的最小值为100。

<!-- **[!UICONTROL Start Date]:** -->

{{$include /help/_includes/start-date.md}}

<!-- **[!UICONTROL End Date]:** -->

{{$include /help/_includes/end-date.md}}

## [!UICONTROL Campaign Tracking]选项卡

**[!UICONTROL Enable Tracking]：**&#x200B;是否从[!UICONTROL Search, Social, & Commerce Tracking]为营销活动启用基于登陆页面后缀的跟踪。 新营销活动最初使用帐户的跟踪设置。 您可以更改单个营销策划的设置。

若要将营销活动数据发送到[!DNL Adobe Analytics]，请在帐户设置[&#128279;](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#adobe-analytics)的[!UICONTROL Set up Adobe Analytics]选项卡上选择报表包。

>[!MORELIKETHIS]
>
>* [管理营销活动](campaign-manage.md)
>* [创建 [!DNL ChatGPT Ads] 像素](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)
>* [创建 [!DNL ChatGPT Ads] 转化事件](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)
