---
title: 管理[!DNL Google Ads]和[!DNL Microsoft Advertising]的受众目标
description: 了解如何管理Google广告和Microsoft Advertising的受众目标及其竞价调整。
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
source-wordcount: '787'
ht-degree: 0%
---
# 管理[!DNL Google Ads]和[!DNL Microsoft Advertising]的受众目标

仅&#x200B;*[!DNL Google Ads]和[!DNL Microsoft Advertising]帐户*

>[!NOTE]
>
>此页面上的过程不适用于[!DNL ChatGPT Ads]。 要在[!DNL ChatGPT Ads]营销活动中定位自定义受众，请在[营销活动设置](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)的“[!UICONTROL Include audience]”设置中选择它们，而不是[!UICONTROL Targets]视图中。

[!DNL Google Ads]营销活动和广告组以及[!DNL Microsoft Advertising]广告组可以定位来自同一广告网络的特定[受众](audience-manage.md)。 广告网络决定了受众必须有多大才能成为目标。

受众目标可将现有受众与营销活动或广告组关联。 您可以编辑现有目标的竞价调整和状态。

>[!NOTE]
>
>[受众排除项](audience-exclusions.md)始终覆盖目标。

## 关于[!UICONTROL Targets]视图 {#audience-targets-view-about}

[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Targets]视图在筛选视图中列出了选定广告商的受众目标。

查看数据需要[!UICONTROL View Audiences]权限。 创建、编辑、更改目标的状态以及删除目标需要[!UICONTROL Edit Audience Targets]权限。

### 可用操作

* [配置受众目标](#audience-targets-create)

* [编辑受众目标竞价调整和状态](#audience-targets-edit)

* [更改受众目标的状态或删除受众目标](#audience-targets-status)

* [将选定行中的所有数据复制到剪贴板](#copy-to-clipboard)

## 配置受众目标 {#audience-targets-create}

创建目标需要[!UICONTROL Edit Audience Targets]权限。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Targets]**&#x200B;选项卡。

1. 单击&#x200B;**[!UICONTROL Create Target]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，选择广告网络和帐户。

1. 从帐户中Select一个或多个受众。 您可以搜索列表。

   [!DNL Google Ads]客户匹配受众仅适用于搜索和购物营销活动。

1. Select至少要定位一个营销活动或广告组：

   * 要选择营销策划，请在&#x200B;**[!UICONTROL Campaigns]**&#x200B;列中单击其旁边的选择圆圈。

   * 要选择单个广告组，请单击营销策划旁边的箭头以显示&#x200B;**[!UICONTROL Adgroups]**&#x200B;列，然后单击每个适用广告组旁边的选择圆圈。

   * 要查找特定的促销活动或广告组，请单击适用列标题中的过滤器图标，然后输入搜索文本。

   您的选择显示在&#x200B;**[!UICONTROL Selection]**&#x200B;区域的&#x200B;**[!UICONTROL Included]**&#x200B;下。 您可以单独选择营销活动及其广告组。

1. 单击&#x200B;**[!UICONTROL Review and Save]**。

1. 查看选择。 要进行更改，请单击适用部分中的&#x200B;**[!UICONTROL Edit]**。

1. 单击&#x200B;**[!UICONTROL Create]**。

要在创建目标后选择设置竞价调整，请[编辑目标](#audience-targets-edit)。

## 编辑受众目标竞价调整和状态 {#audience-targets-edit}

您可以一次编辑一个或多个受众目标。 您的更改将应用于所有选定的目标。

您还可以直接在数据表中编辑单个目标的竞价调整，方法是单击&#x200B;**[!UICONTROL Bid Adjustment]**&#x200B;列中的该目标的值。

>[!NOTE]
>
>当父营销活动使用CPC竞价策略并且在配置为自动优化受众目标竞价调整值的项目组合中时，Search、Social和Commerce会自动优化竞价修饰符。 未优化[!DNL Microsoft Advertising]动态再营销受众目标的竞价修饰符。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Targets]**&#x200B;选项卡。

1. Select每个要编辑的目标旁边的复选框。

   有关选择多行的提示，请参阅&quot;[Select多行](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;。

1. 在批量操作工具栏中，单击&#x200B;**[!UICONTROL Edit]**。

1. 编辑[受众目标设置](#audience-targets-edit-settings)。

   字段保持不变，以保留现有值。

1. 单击&#x200B;**[!UICONTROL Save]**。

## 更改受众目标的状态或删除受众目标 {#audience-targets-status}

您可以暂停活动的受众目标以禁用对该目标的竞价，稍后通过激活它来恢复竞价。 您还可以删除活动或暂停的目标。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Targets]**&#x200B;选项卡。

1. （可选）筛选列表以包含特定的受众目标。

1. Select要更改其状态的每个目标旁边的复选框。

1. 在批量操作工具栏中，单击下列选项之一：

   * **[!UICONTROL Activate]**&#x200B;以激活所选目标。

   * **[!UICONTROL Pause]**&#x200B;以暂停所选目标。

   * **[!UICONTROL Delete]**&#x200B;以删除所选目标。

1. 在确认消息中，单击&#x200B;**[!UICONTROL Confirm]**。

## 将选定行中的所有数据复制到剪贴板 {#copy-to-clipboard}

根据应用的筛选条件和视图中可见的列，复制选定行中的可见信息。 信息将另存为制表符分隔值(TSV)。

1. Select要复制其数据的每一行旁边的复选框。

1. 在批量操作工具栏中，单击&#x200B;**[!UICONTROL Copy]**。

## 受众目标设置 {#audience-targets-edit-settings}

*现有受众目标*

**[!UICONTROL Bid Modifier]：**&#x200B;如何更改受众竞价调整：

* *[!UICONTROL Set To]：*&#x200B;将现有竞价调整替换为指定的百分比。

* *[!UICONTROL Increase]：*&#x200B;将现有值增加指定的百分比。

* *[!UICONTROL Decrease]：*&#x200B;按指定的百分比减少现有值。

对于[!UICONTROL Increase]和[!UICONTROL Decrease]，请输入非负值。

对于设置的值，0%不调整竞价。 其他支持的值介于–90%到900%之间。 例如，如果关键词级别的竞价为1 USD，而受众竞价调整为50%，则该受众的竞价将增加到1.50 USD。

**[!UICONTROL Status]：** Select **[!UICONTROL Active]**&#x200B;启用竞价，或&#x200B;**[!UICONTROL Paused]**&#x200B;禁用目标的竞价。

编辑单个目标时，其当前状态为选中。 编辑多个目标时，该字段最初显示&#x200B;**[!UICONTROL No change]**。

**[!UICONTROL Project Name]：**&#x200B;编辑作业的可选名称，在&#x200B;**[!UICONTROL ADDITIONAL DETAILS]**&#x200B;中可用。 系统会自动生成一个名称，您可以更改该名称。

**[!UICONTROL Description]：**&#x200B;编辑作业的可选说明，可在&#x200B;**[!UICONTROL ADDITIONAL DETAILS]**&#x200B;中找到。

>[!MORELIKETHIS]
>
>* [管理受众](audience-manage.md)
>* [管理 [!DNL Google Ads] 和 [!DNL Microsoft Advertising]](audience-exclusions.md)的受众排除
