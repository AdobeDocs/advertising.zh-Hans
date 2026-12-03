---
title: 管理[!DNL ChatGPT Ads]个对话式广告营销活动
description: 了解如何创建和管理[!DNL ChatGPT Ads]营销活动、广告组和聊天卡广告，这是一项Beta版功能，可在AI助理对话中放置广告。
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
source-wordcount: '1660'
ht-degree: 0%
---
# 管理[!DNL ChatGPT Ads]对话式广告营销活动、广告组和广告

*Beta功能*

在[对话式广告帐户](account-manage.md)中管理[!DNL ChatGPT Ads]促销活动、广告组和聊天卡广告。

当月末您的其他发票使用[!DNL ChatGPT Ads]时，您将记帐。 有关计费问题，请联系您的Adobe客户团队。

## [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns]视图 {#campaign-views-about}

[!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns]视图包含三个选项卡： [!UICONTROL Campaigns]、[!UICONTROL Ad Groups]和[!UICONTROL Ads]。 每个选项卡都列出了选定帐户的促销活动、广告组或广告，以及选定日期范围的效果数据。 营销活动、广告组和广告级别的效果数据包括[!UICONTROL Impressions]、[!UICONTROL Clicks]、[!UICONTROL Conversions]、[!UICONTROL Media Cost]、[!UICONTROL Total Cost]、[!UICONTROL CTR]、[!UICONTROL Avg CPC]和[!UICONTROL Avg CPM]。

[!UICONTROL Media Cost]是媒体支出。 [!UICONTROL Total Cost]包括媒体支出、[!DNL Adobe]技术费用和预计税费。 成本值以[!DNL ChatGPT Ads]帐户的货币表示。

### 可用操作

<!-- * [Refresh information about your campaigns](#refresh) -- Add topic below. -->

* [创建](#campaign-create)或[编辑](#campaign-edit)营销活动

* [创建](#ad-group-create)或[编辑](#ad-group-edit)现有营销活动的广告组

* [创建](#ad-create)或[编辑](#ad-edit)现有广告组的广告

* [激活或暂停营销活动、广告组或广告](#pause-activate)

* [存档营销活动、广告组或广告](#archive)

* [从促销活动向下展开至广告组和广告](#drill-down)

* [刷新营销活动、广告组或广告列表](#refresh)

## 营销活动

### 创建[!DNL ChatGPT Ads]对话式广告营销活动 {#campaign-create}

在创建营销活动时，您可以选择创建其第一个广告组和广告。 每个步骤都会在您单击&#x200B;**[!UICONTROL Next]**&#x200B;后立即创建该实体，因此您无法返回上一步 — 如果您随后需要更改某些内容，请在向导关闭后对其进行编辑。

对于具有[!UICONTROL Conversions]目标的营销活动，首先[为帐户创建转化事件](conversion-event-create.md)。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子菜单中，单击&#x200B;**[!UICONTROL Campaigns]**&#x200B;选项卡。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 单击右上角的&#x200B;**[!UICONTROL Create]>[!UICONTROL Campaign]**。

1. 指定[营销活动设置](#campaign-settings)。

1. 单击&#x200B;**[!UICONTROL Next]**&#x200B;以保存营销活动设置。

1. 执行以下任一操作：

   * 如果不想为营销活动创建广告组，请单击&#x200B;**[!UICONTROL Close]**。

     >[!TIP]
     >
     >若要稍后创建广告组或广告，请参阅“[创建广告组](#ad-group-create)”或“[创建广告](#ad-create)”。

   * （可选）创建广告组：

     1. 指定[广告组设置](#ad-group-settings)。

     1. 单击&#x200B;**[!UICONTROL Next]**&#x200B;保存广告组设置。

     1. （可选）如果您不想为促销活动创建广告，请单击&#x200B;**[!UICONTROL Close]**。

   * （创建广告组后可选）创建广告：

     1. 指定[广告设置](#ad-settings)。

     1. 单击&#x200B;**[!UICONTROL Create ad]**。

### 编辑[!DNL ChatGPT Ads]对话式广告促销活动设置 {#campaign-edit}

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在左侧的子菜单中，单击&#x200B;**[!UICONTROL Campaigns]**。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. （如有必要）在数据表上方，单击&#x200B;**[!UICONTROL Campaigns]**&#x200B;选项卡。

1. 将光标悬停在行上并单击&#x200B;**[!UICONTROL ...]>[!UICONTROL Edit]**。

1. 编辑[营销活动设置](#campaign-settings)。

1. 单击&#x200B;**[!UICONTROL Save]**。

### [!DNL ChatGPT Ads]对话式广告营销活动设置 {#campaign-settings}

**[!UICONTROL Campaign name]：**&#x200B;营销活动的唯一名称。 名称必须至少包含三个字符。

**[!UICONTROL Campaign type]：** （只读） *Standard*&#x200B;是唯一可用的类型。

**[!UICONTROL Objective]：**&#x200B;营销活动要重点处理的指标： *达到*、*点击次数*&#x200B;或&#x200B;*转化次数*。 目标确定可用的[广告组竞价策略](#ad-group-settings)。 创建营销活动后，无法更改目标。

**[!UICONTROL Billing event]：** （仅具有[!UICONTROL Conversions]目标的营销活动）收费方式： *点击次数(CPC)* （默认）或&#x200B;*展示次数(CPM)*。 创建营销活动后，您无法更改计费事件。 目标为[!UICONTROL Reach]的营销活动按展示次数计费，目标为[!UICONTROL Clicks]的营销活动按点击计费。

**[!UICONTROL Conversion event]**&#x200B;或&#x200B;**[!UICONTROL Conversion events]：**&#x200B;要用于营销活动的帐户的[转化事件](conversion-event-create.md)：

* 具有[!UICONTROL Conversions]目标的营销活动需要一个要优化的事件。 创建营销活动后，便无法更改事件。

* 目标为[!UICONTROL Reach]或[!UICONTROL Clicks]的营销活动可以选择跟踪多个事件。 您可以稍后更改所选的事件。

**[!UICONTROL Enable Tracking]：**&#x200B;是否为该营销活动启用基于登陆页面后缀的跟踪。 默认情况下，新营销活动使用[帐户的跟踪设置](account-manage.md#account-settings)。 您可以更改单个营销活动的跟踪设置。

启用跟踪后，DSP会管理其发送到[!DNL OpenAI]的登陆页面后缀中的`ef_id`跟踪参数。 对于具有Adobe Analytics集成的帐户，DSP还管理AMO ID (`s_kwcid`)参数。 对于Adobe Analytics测量，您可以确认在[帐户设置](account-manage.md#account-settings)中将[!DNL ChatGPT Ads]帐户数据发送到的[!DNL Analytics]报表包。

[!UICONTROL Enable Tracking]设置与[!DNL OpenAI]跟踪像素和转化事件不同。

**[!UICONTROL Landing page suffix]：**（可选）要附加到登陆页面URL的其他参数，如`utm_source=chatgpt&utm_medium=cpc`。 输入参数为`key=value`对，以`&`分隔，不带前导`?`或`&`，不带空格。

**[!UICONTROL Locations]：**（可选）要定位的一个或多个国家/地区、州或城市。 要将目标定位到除任何排除项之外的所有受支持位置，请将此设置留空。 要查找位置，请在名称中输入至少两个字符，然后在搜索结果中选择该位置。

**[!UICONTROL Excluded locations]：**（可选）您不希望在其运行广告的一个或多个国家/地区、州或城市。 以与[!UICONTROL Locations]相同的方式搜索和选择位置。

**[!UICONTROL Platforms]：**&#x200B;运行广告的平台： *Android应用程序*、*Android web*、*桌面web*、*iOS应用程序*&#x200B;和&#x200B;*iOS web*。 默认情况下，将选择所有平台。 Select至少有一个平台。

**[!UICONTROL Include audience]：**（可选）要定位的一个或多个[自定义受众](audience-manage.md)。 只能包含至少有25,000个匹配用户的就绪受众。

**[!UICONTROL Exclude audience]：**（可选）要排除的一个或多个[自定义受众](audience-manage.md)。 受众必须准备就绪，但排除项没有最低匹配用户数。 您不能同时包含和排除相同的受众。

**[!UICONTROL Budget type]：** *每日预算*&#x200B;或&#x200B;*生命周期预算*。

**[!UICONTROL Budget]：**&#x200B;指定预算类型的预算（以帐户的币种表示）。 该值必须大于零(0)。

**[!UICONTROL Start date]：**&#x200B;营销活动开始的日期，以帐户的时区表示。

**[!UICONTROL Set an end date]：**（可选）允许您指定营销活动的结束日期。 选择此选项时，请指定&#x200B;**[!UICONTROL End date]**。

## 广告组

### 为现有营销活动创建[!DNL ChatGPT Ads]广告组 {#ad-group-create}

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子菜单中，单击&#x200B;**[!UICONTROL Campaigns]**&#x200B;选项卡。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 单击右上角的&#x200B;**[!UICONTROL Create]>[!UICONTROL Ad Group]**。

1. 指定[广告组设置](#ad-group-settings)，包括父营销活动。

1. 单击&#x200B;**[!UICONTROL Create ad group]**。

## 编辑[!DNL ChatGPT Ads]广告组 {#ad-group-edit}

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在左侧的子菜单中，单击&#x200B;**[!UICONTROL Campaigns]**。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 在数据表上方，单击&#x200B;**[!UICONTROL Ad Groups]**&#x200B;选项卡。

1. 将光标悬停在行上并单击&#x200B;**[!UICONTROL ...]>[!UICONTROL Edit]**。

1. 编辑[广告组](#ad-group-settings)设置。

1. 单击&#x200B;**[!UICONTROL Save]**。

### [!DNL ChatGPT Ads]广告组设置 {#ad-group-settings}

**[!UICONTROL Parent campaign]：** （仅现有营销活动的广告组）广告组所属的营销活动。

**[!UICONTROL Ad group name]：**&#x200B;广告组的唯一名称。 名称必须至少包含三个字符。

**[!UICONTROL Bid strategy]：** （仅具有[!UICONTROL Clicks]或[!UICONTROL Conversions]目标的营销活动）竞价设置方式：

* **[!UICONTROL Autobid]：**（新广告组的默认值）自动设置竞价以在营销活动预算内获得最多点击次数或转化次数，具体取决于营销活动目标。

* **[!UICONTROL Target CPC]：** （仅目标为[!UICONTROL Clicks]的营销活动）优化为每次点击的平均成本。

* **[!UICONTROL Target CPA]：** （仅具有[!UICONTROL Conversions]目标的营销活动）优化为每次转换的平均成本。

使用手动最高竞价的现有广告组也显示[!UICONTROL Manual: Max bid]。 竞价金额是只读的，除非您切换到[!UICONTROL Autobid]、[!UICONTROL Target CPC]或[!UICONTROL Target CPA]（如果适用），否则将保留竞价金额。

**[!UICONTROL Target CPC]**&#x200B;或&#x200B;**[!UICONTROL Target CPA]：** （当您选择目标竞价策略时）您想以帐户的货币支付的每次点击或转换的平均金额。 该值必须大于零(0)。 单个点击或转化的成本可能高于或低于目标；目标不是最高出价。

**[!UICONTROL Maximum CPM bid]：** （仅具有[!UICONTROL Reach]目标的营销活动）您以帐户的货币为1,000次展示支付的最大金额。 该值必须大于零(0)。 出价越高，拍卖会就越多。

**[!UICONTROL Context hints]：** （可选）与您的产品或服务相关的对话、主题或关键字的说明。 这些提示可指导匹配，但不是完全匹配的定位规则。

## 广告

### 为现有广告组创建[!DNL ChatGPT Ads]聊天卡广告 {#ad-create}

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子菜单中，单击&#x200B;**[!UICONTROL Campaigns]**&#x200B;选项卡。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 单击右上角的&#x200B;**[!UICONTROL Create]>[!UICONTROL Ad]**。

1. 指定[广告设置](#ad-settings)，包括父营销活动和广告组。

1. 单击&#x200B;**[!UICONTROL Create ad]**。

## 编辑[!DNL ChatGPT Ads]聊天卡广告 {#ad-edit}

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在左侧的子菜单中，单击&#x200B;**[!UICONTROL Campaigns]**。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 在数据表上方，单击&#x200B;**[!UICONTROL Ads]**&#x200B;选项卡。

1. 将光标悬停在行上并单击&#x200B;**[!UICONTROL ...]>[!UICONTROL Edit]**。

1. 编辑[ad](#ad-settings)设置。

1. 单击&#x200B;**[!UICONTROL Save]**。

### [!DNL ChatGPT Ads]聊天卡广告设置 {#ad-settings}

**[!UICONTROL Parent campaign]**&#x200B;和&#x200B;**[!UICONTROL Parent ad group]：** （仅现有广告组中的广告）广告所属的营销活动和广告组。

**[!UICONTROL Ad name]：**&#x200B;广告的唯一名称。 名称必须至少包含三个字符。

**[!UICONTROL Ad URL (Link)]：**&#x200B;登陆页面URL，以`http://`或`https://`开头。

**[!UICONTROL Title (headline)]：**&#x200B;广告标题。 标题必须为3至50个字符。 **注意：**&#x200B;在某些版面类型中，标题可能会被截断。

**[!UICONTROL Description]：**&#x200B;广告的正文文本。 描述必须介于3到100个字符之间。

**[!UICONTROL Ad image]：**&#x200B;要包含在广告中的JPG或PNG图像。 要上传图像，请单击（新广告） **[!UICONTROL Upload image (PNG/JPG)]**&#x200B;或&#x200B;**[!UICONTROL Change image]**，然后在您的设备或网络上查找并选择文件。

**[!UICONTROL Preview]：**&#x200B;基于广告设置的广告预览。

## 激活或暂停[!DNL ChatGPT Ads]营销活动、广告组或广告 {#pause-activate}

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在左侧的子菜单中，单击&#x200B;**[!UICONTROL Campaigns]**。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 在&#x200B;**[!UICONTROL Campaigns]**、**[!UICONTROL Ad Groups]**&#x200B;或&#x200B;**[!UICONTROL Ads]**&#x200B;选项卡上，查找行。

1. 在&#x200B;**[!UICONTROL Active]**&#x200B;列中，执行以下操作之一：

   * 要激活暂停的项目，请打开切换开关（位于右侧）。

   * 要暂停活动项目，请关闭切换开关（左侧）。

## 存档[!DNL ChatGPT Ads]营销活动、广告组或广告 {#archive}

存档将从[!UICONTROL Conversational Ads]视图中永久删除营销活动、广告组或广告。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在左侧的子菜单中，单击&#x200B;**[!UICONTROL Campaigns]**。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 在&#x200B;**[!UICONTROL Campaigns]**、**[!UICONTROL Ad Groups]**&#x200B;或&#x200B;**[!UICONTROL Ads]**&#x200B;选项卡上，将光标悬停在行上并单击&#x200B;**[!UICONTROL ...]>[!UICONTROL Archive]**。

## 从[!DNL ChatGPT Ads]营销活动深入到广告组和广告 {#drill-down}

* 单击促销活动行以在&#x200B;**[!UICONTROL Ad Groups]**&#x200B;选项卡上仅查看其广告组，或单击广告组行以在&#x200B;**[!UICONTROL Ads]**&#x200B;选项卡上仅查看其广告。

要删除筛选器并查看视图中的所有行，请单击数据表上方筛选器中的&#x200B;**X**。

## 刷新营销活动、广告组或广告列表 {#refresh}

当其他用户可能已进行更改或添加时，重新显示促销活动、广告组或广告的列表。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在&#x200B;**[!UICONTROL Campaigns]**、**[!UICONTROL Ad Groups]**&#x200B;或&#x200B;**[!UICONTROL Ads]**&#x200B;视图中，单击数据表上方的&#x200B;**[!UICONTROL Refresh]**。

>[!MORELIKETHIS]
>
>* DSP中的[关于 [!DNL ChatGPT Ads] &#x200B;](about.md)
>* [管理对话式广告帐户](account-manage.md)
>* [创建转化事件](conversion-event-create.md)
>* [管理自定义受众](audience-manage.md)
>* [查看更改历史记录](change-history-view.md)
