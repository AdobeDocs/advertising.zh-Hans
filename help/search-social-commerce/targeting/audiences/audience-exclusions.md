---
title: 管理[!DNL Google Ads]和[!DNL Microsoft Advertising]的受众排除
description: 了解Google Ads和Microsoft Advertising受众排除项，包括如何删除Google Ads排除项。
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: cab5e6126ed2f5a2a5a5e2c67a56f54f98363129
workflow-type: tm+mt
source-wordcount: '458'
ht-degree: 0%
---
# 管理[!DNL Google Ads]和[!DNL Microsoft Advertising]的受众排除

仅&#x200B;*[!DNL Google Ads]和[!DNL Microsoft Advertising]帐户*

>[!NOTE]
>
>此页面上的过程不适用于[!DNL ChatGPT Ads]。 要从[!DNL ChatGPT Ads]营销活动中排除自定义受众，请在[营销活动设置](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)的“[!UICONTROL Exclude audience]”设置中选择它们，而不是[!UICONTROL Exclusions]视图中。

受众排除可阻止向特定[受众](audience-manage.md)中的用户显示促销活动或广告组中的广告。

您无法在此视图中编辑现有的受众排除项。

对于[!DNL Google Ads]帐户，您可以排除任何受众类型。 对于[!DNL Microsoft Advertising]帐户，您只能排除动态二次营销受众。

>[!NOTE]
>
>排除项始终会覆盖[受众目标](audience-targets-manage.md)。

## 关于[!UICONTROL Exclusions]视图 {#audience-exclusions-view-about}

[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Exclusions]视图在选定广告商的筛选视图中列出了受众排除。

查看数据需要[!UICONTROL View Audiences]权限。 创建排除项、选择行和删除支持的排除项需要[!UICONTROL Edit Audience Exclusions]权限。

### 可用操作

* [配置受众排除项](#audience-exclusions-create)

* [删除受众排除项](#audience-exclusions-delete)

* [将选定行中的所有数据复制到剪贴板](#copy-to-clipboard)

## 配置受众排除项 {#audience-exclusions-create}

创建排除项需要[!UICONTROL Edit Audience Exclusions]权限。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Exclusions]**&#x200B;选项卡。

1. 单击&#x200B;**[!UICONTROL Create Exclusion]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，选择广告网络和帐户。

1. 从帐户中Select一个或多个受众。 您可以搜索列表。

   [!DNL Google Ads]客户匹配受众仅适用于搜索和购物营销活动。

1. 要从中排除受众的Select至少具有一个营销活动或广告组：

   * 要选择营销策划，请在&#x200B;**[!UICONTROL Campaigns]**&#x200B;列中单击其旁边的选择圆圈。

   * 要选择单个广告组，请单击营销策划旁边的箭头以显示&#x200B;**[!UICONTROL Adgroups]**&#x200B;列，然后单击每个适用广告组旁边的选择圆圈。

   * 要查找特定的促销活动或广告组，请单击适用列标题中的过滤器图标，然后输入搜索文本。

   您的选择显示在&#x200B;**[!UICONTROL Selection]**&#x200B;区域的&#x200B;**[!UICONTROL Excluded]**&#x200B;下。 您可以单独选择营销活动及其广告组。

1. 单击&#x200B;**[!UICONTROL Review and Save]**。

1. 查看选择。 要进行更改，请单击适用部分中的&#x200B;**[!UICONTROL Edit]**。

1. 单击&#x200B;**[!UICONTROL Create]**。

## 删除受众排除项 {#audience-exclusions-delete}

仅&#x200B;*[!DNL Google Ads]个排除项*

您可以删除一个或多个[!DNL Google Ads]受众排除。 此视图不支持删除[!DNL Microsoft Advertising]排除项。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Exclusions]**&#x200B;选项卡。

1. （可选）筛选列表以包含特定受众排除项。

1. Select要删除的每个[!DNL Google Ads]排除项旁边的复选框。 请勿在所选内容中包含来自其他广告网络的排除项。

   有关选择多行的提示，请参阅&quot;[Select多行](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;。

1. 在批量操作工具栏中，单击&#x200B;**[!UICONTROL Delete]**。

1. 在确认消息中，单击&#x200B;**[!UICONTROL Confirm]**。

## 将选定行中的所有数据复制到剪贴板 {#copy-to-clipboard}

根据应用的筛选条件和视图中可见的列，复制选定行中的可见信息。 信息将另存为制表符分隔值(TSV)。

1. Select要复制其数据的每一行旁边的复选框。

1. 在批量操作工具栏中，单击&#x200B;**[!UICONTROL Copy]**。

>[!MORELIKETHIS]
>
>* [管理受众](audience-manage.md)
>* [管理 [!DNL Google Ads] 和 [!DNL Microsoft Advertising]](audience-targets-manage.md)的受众目标
