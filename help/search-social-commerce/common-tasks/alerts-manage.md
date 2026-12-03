---
title: （新UI）管理自定义警报
description: 了解如何创建、配置、暂停、激活、删除、查看和导出自定义警报和警报模板。
feature: Search Alerts
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d26a7c77-52b3-5c68-80ee-315aaaaee689
    internal-label: Search Alerts
source-git-commit: 9be24f1fec8843d43a2e55c22d00957fae0c9a3a
workflow-type: tm+mt
source-wordcount: '1285'
ht-degree: 0%
---
# （新UI）管理自定义警报

创建警报模板，以识别在指定时间段内，任何产品组合、帐户、营销活动、广告组、广告、关键字或产品组何时满足特定条件（例如绩效指标），然后生成警报。 警报适用于单个广告商。 警报包括相关默认视图中的所有列。 例如，营销活动级别的警报包含默认[!UICONTROL Campaigns]视图中的所有列。

您可以从[!UICONTROL Custom Alerts]面板的[!UICONTROL Alert Templates]选项卡或任何页面顶部创建警报模板。

为警报模板触发警报实例时：

* 指定的收件人将收到电子邮件通知。 当警报包含最多1000条记录时，电子邮件通知包含一个包含警报数据的[CSV](/help/search-social-commerce/glossary.md#c-d)文件，其中包括触发警报的所有实体的数据。

* 警报列在[!UICONTROL Custom Alert Templates]面板的[!UICONTROL Triggered Alerts]选项卡中。<!-- Not available as of 5/22 for alerts triggered the day before:  A downloadable report is available for ten days after the alert is triggered. -->

<!-- This doesn't seem to be true as of 5/22 -- check on this behavior:    * The alert is listed in the [!UICONTROL Notifications] center in the applicable entity view, which is available from the right toolbar. Notifications remain in the [!UICONTROL Notifications] center unless you delete them or mark them as read. -->

## [!UICONTROL Custom Alerts]视图

要打开[!UICONTROL Custom Alerts]面板，请单击右上角的![自定义警报](/help/search-social-commerce/assets/custom-alert.png "自定义警报")。

[!UICONTROL Custom Alerts]面板包括[!UICONTROL Alert Templates]视图，该视图列出了为帐户创建的所有警报模板，您可以从中创建、编辑、暂停、重新激活和删除警报模板。 [!UICONTROL Triggered Alerts]视图列出了生成的警报实例。

## 可用操作

* [查看触发的警报](#alert-view)

* [查看自定义警报模板](#alert-template-view)

* [创建自定义警报模板](#alert-template-create)

* [编辑自定义警报模板](#alert-template-edit)

* [暂停自定义警报模板](#alert-template-pause)

* [激活自定义警报模板](#alert-template-activate)

* [删除自定义警报模板](#alert-template-delete)

<!-- Not available as of 5/22:  * [Export data for triggered alerts](#alert-export-data) -->

## 查看触发的警报 {#alert-view}

1. 单击任意页面右上角的![自定义警报](/help/search-social-commerce/assets/custom-alert.png "自定义警报")。

1. 单击&#x200B;**[!UICONTROL Triggered Alerts]**&#x200B;选项卡。

1. （可选）筛选列表以包含特定实体类型的警报，或在模板名称中搜索文本字符串。 搜索查询不区分大小写。

## 查看自定义警报模板 {#alert-template-view}

1. 在任意页面的右上角，单击![自定义警报](/help/search-social-commerce/assets/custom-alert.png "自定义警报")，此时将打开到[!UICONTROL Alert Templates]选项卡。

1. （可选）筛选列表以包含特定实体类型的警报，或在模板名称中搜索文本字符串。 搜索查询不区分大小写。

1. （可选）要查看警报模板的所有条件，请单击条件数（如![示例自定义警报条件按钮](/help/search-social-commerce/assets/custom-alert-criteria.png "示例自定义警报条件按钮")）。

## 创建自定义警报模板 {#alert-template-create}

新警报模板的状态为“[!UICONTROL Active]”。

1. 执行以下任一操作：

   * 单击任意页面右上角的![自定义警报](/help/search-social-commerce/assets/custom-alert.png "自定义警报") > **[!UICONTROL Create Custom Alert]**。

   * 在任意页面的右上角，单击![自定义警报](/help/search-social-commerce/assets/custom-alert.png "自定义警报") > **[!UICONTROL View Custom Alerts]**，这将打开到[!UICONTROL Alert Templates]选项卡。 单击&#x200B;**[!UICONTROL Create Alert]**。

1. 在[!UICONTROL Create Custom Alert]表单中，指定[警报设置](#alert-template-settings)： **[!UICONTROL Alert name]**、**[!UICONTROL What entity to monitor?]**、**[!UICONTROL Alert me when]**、**[!UICONTROL Data Window]**&#x200B;和&#x200B;**[!UICONTROL Notify me]**。

1. 单击&#x200B;**[!UICONTROL Create Alert]**。

## 编辑自定义警报模板 {#alert-template-edit}

1. 单击右上角的![自定义警报](/help/search-social-commerce/assets/custom-alert.png "自定义警报") > **[!UICONTROL View Custom Alerts]**，此时将打开到[!UICONTROL Alert Templates]选项卡。

1. （可选）筛选列表以包含特定实体类型的警报，或在模板名称中搜索文本字符串。 搜索查询不区分大小写。

1. 单击模板名称旁边的![编辑](/help/search-social-commerce/assets/edit-new.png "编辑")。

1. 在[!UICONTROL Edit Custom Alert]表单中，编辑[警报设置](#alert-template-settings)，包括&#x200B;**[!UICONTROL Alert name]**&#x200B;以及&#x200B;**[!UICONTROL Alert me when]**、**[!UICONTROL Data Window]**&#x200B;和&#x200B;**[!UICONTROL Notify me]**&#x200B;下的设置。

   编辑警报模板时无法更改受监视的实体类型。

1. 单击&#x200B;**[!UICONTROL Update Alert]**。

## 暂停自定义警报模板 {#alert-template-pause}

1. 单击右上角的![自定义警报](/help/search-social-commerce/assets/custom-alert.png "自定义警报") > **[!UICONTROL View Custom Alerts]**，此时将打开到[!UICONTROL Alert Templates]选项卡。

1. （可选）筛选列表以包含特定实体类型的警报，或在模板名称中搜索文本字符串。 搜索查询不区分大小写。

1. 在模板行中，选择&#x200B;*[!UICONTROL Paused]*。

## 激活自定义警报模板 {#alert-template-activate}

1. 单击右上角的![自定义警报](/help/search-social-commerce/assets/custom-alert.png "自定义警报") > **[!UICONTROL View Custom Alerts]**，此时将打开到[!UICONTROL Alert Templates]选项卡。

1. （可选）筛选列表以包含特定实体类型的警报，或在模板名称中搜索文本字符串。 搜索查询不区分大小写。

1. 在模板行中，选择&#x200B;*[!UICONTROL Active]*。

## 删除自定义警报模板 {#alert-template-delete}

您只能删除您创建的警报模板。

1. 单击右上角的![自定义警报](/help/search-social-commerce/assets/custom-alert.png "自定义警报") > **[!UICONTROL View Custom Alerts]**，此时将打开到[!UICONTROL Alert Templates]选项卡。

1. （可选）筛选列表以包含特定实体类型的警报，或在模板名称中搜索文本字符串。 搜索查询不区分大小写。

1. 在模板行中，单击![删除](/help/search-social-commerce/assets/delete-new.png "删除")。

1. 在确认消息框中，单击&#x200B;**[!UICONTROL Delete]**。

## 自定义警报模板设置 {#alert-template-settings}

| 部分 | 参数 | 描述 |
|--- |--- |--- |
|  | [!UICONTROL Alert name] | 警报的唯一名称。 必须至少包含五个字符。 |
|  | [!UICONTROL What entity to monitor?] | （仅限新警报模板）要计算的实体类型： <i>[!UICONTROL Portfolio]</i>、<i>[!UICONTROL Campaign]</i>、<i>[!UICONTROL Ad Group]</i>、<i>[!UICONTROL Keyword]</i>、<i>[!UICONTROL Ad]</i>、<i>[!UICONTROL Account]</i>或<i>[!UICONTROL Product Group]</i>。 |
| [!UICONTROL Alert me when] | \[定义的条件\] | 在[!UICONTROL Notify me]下指定的时间触发警报的条件。 可用列因图元类型而异。 所有条件都使用布尔函数AND进行连接，这意味着必须满足所有指定的条件。<ul><li><p>要定义条件，请执行以下操作：</p><ol><li><p>在[!UICONTROL Select Condition]菜单中，选择列名称。 （可选）键入文本字符串以筛选列名。</p></li><li><p>定义列的条件：</p><ul><li><p>（没有输入字段的条件）单击第二个菜单旁边的![向下箭头](/help/search-social-commerce/assets/arrow-down-expand.png "向下箭头")，然后选中要包含的每个值旁边的复选框。</p></li><li><p>（包含输入字段的所有其他条件）从第二个菜单中Select一个运算符，然后输入适用的值。</p><p>例如，如果已选择[!UICONTROL Clicks]列并且只想返回点击次数超过100次的行，请选择[!UICONTROL greater than]并在输入字段中输入100。</p><p>根据数据类型，可用运算符可能包括<i>[!UICONTROL greater than]</i>、<i>[!UICONTROL less than]</i>、<i>[!UICONTROL equals]</i>、<i>[!UICONTROL contains]</i>、<i>[!UICONTROL doesn't contain]</i>、<i>[!UICONTROL starts with]</i>、<i>[!UICONTROL ends with]</i>、<i>[!UICONTROL no value]</i>、<i>[!UICONTROL has value]</i>、<i>[!UICONTROL before]</i>、<i>[!UICONTROL after]</i>或<i>[!UICONTROL no date]</i>。</p><p>对于支持的数字量度，您还可以选择[!UICONTROL increases by]或[!UICONTROL decreases by]以比较跨日期范围的性能。 这些运算符不可用于[!UICONTROL Budget]之类的属性。 输入一个正数以标识至少该数量的增加或减少，然后选择下面描述的[!UICONTROL Date comparison format]。</p><p>**注意：**&#x200B;文本值不区分大小写。 例如，如果按名称中包含“loan”的促销活动进行过滤，则结果可能包括“Consumer Loans”和“loan application”。</p></li></ul></li></ol></li><li><p>要添加另一个条件，请单击[!UICONTROL Add Condition]并在新行中定义该条件。</p></li><li><p>要删除条件，请单击该条件旁边的![删除](/help/search-social-commerce/assets/delete.png "删除")。</p></li></ul> |
| [!UICONTROL Alert me when] | [!UICONTROL Date comparison format] | （当至少一个条件使用[!UICONTROL increases by]或[!UICONTROL decreases by]时）如何表示选定时段与比较时段之间的更改：<ul><li><i>[!UICONTROL Variance(#)]</i>（默认）：将更改表示为数字值。 比较条件值显示#后缀。</li><li><i>[!UICONTROL Percentage(%)]</i>：以百分比表示更改。 比较条件值显示%后缀。</li></ul>所选格式适用于使用警报中日期比较的所有量度。 它不会影响其他条件。 更改格式不会转换您输入的值；请根据需要查看和调整比较条件值。 |
| [!UICONTROL Data Window] | [!UICONTROL Select date range] | 评估警报条件的滚动日期范围。 将在日期范围内对指标进行汇总评估。 Select一个从&#x200B;*[!UICONTROL Yesterday]*&#x200B;到&#x200B;*[!UICONTROL Last 180 Days]*&#x200B;的预设，或选择&#x200B;*[!UICONTROL Custom]*&#x200B;以指定[!UICONTROL Window length]和[!UICONTROL Starting from]偏移。 自定义窗口是相对的时间间隔，而不是固定的日历日期，并在警报运行时向前移动。<br><br>对于使用[!UICONTROL increases by]或[!UICONTROL decreases by]的条件，Search、Social和Commerce会自动选择紧接在前的相同长度的比较时段。 例如，它将[!UICONTROL Last 7 Days]与[!UICONTROL Previous 7 Days]进行比较。 一个七天的定制窗口会与紧接该窗口之前的七天进行比较。 |
| [!UICONTROL Data Window] | [!UICONTROL Window length] | （选择[!UICONTROL Custom]时）滚动间隔中的天数。 输入至少1的整数。 初始值为7天。 |
| [!UICONTROL Data Window] | [!UICONTROL Starting from] | （选择[!UICONTROL Custom]时）用于定位滚动间隔的偏移（以天为单位）。 输入至少1的整数。 初始值为1天。 查看自定义窗口字段下方显示的计算间隔。 编辑警报模板时会恢复保存的值。 |
| [!UICONTROL Notify me] | [!UICONTROL Trigger frequency] | 警报检查指定条件的频率，并在满足所有条件时发送电子邮件通知。 Select [!UICONTROL Daily]、[!UICONTROL Weekly]或[!UICONTROL Every month]，然后选择适用的日期和时间。 **注意：**&#x200B;此值不会影响评估期。 |
| [!UICONTROL Notify me] | [!UICONTROL Email Recipients] | （仅警报模板的创建者可编辑；其他每个人仅可编辑）触发警报时要向其发送通知的已注册Search、Social和Commerce用户。 默认情况下，会选择用户帐户的名称。 （可选）添加或删除有权访问广告商数据的用户。<br><br>当警报包含最多1000条记录时，会将CSV版本的警报附加到电子邮件中。 |

<!-- Confirm the intended Starting from offset before adding a dated example. The current UI derives the window start by adding Window length and Starting from, rather than treating Starting from as the window's ending date. -->

<!--

Not available as of 5/22:

## Export data for triggered alerts {#alert-export-data}

You can export data for a triggered alert or data for the most recently triggered alert for an alert template as a [!DNL Microsoft Excel] workbook ([XLS](/help/search-social-commerce/glossary.md#w-x) file), a tab-separated values ([TSV](/help/search-social-commerce/glossary.md#s-t)) file, or a comma-separated values ([CSV](/help/search-social-commerce/glossary.md#c-d)) file. Downloadable reports are available for ten days after the alert is triggered and are then automatically deleted.

1. Do either of the following:

   * (To export data for the most recently triggered alert for an alert template) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

   * (To export data for a specific triggered alert) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"). Click **[!UICONTROL Triggered Alerts]**.

1. In the [!UICONTROL Export] column next to the template or report name, click the name of a format, and then open or save the file according to your browser's normal procedure:

   * **[!UICONTROL XLS]:** For an [!DNL Excel] workbook with a single worksheet (XLS). The report includes one worksheet, labeled at the top with the parameters, with one row for each included component when data for the component is available. Rows with no data are omitted. Basic reports include a total for each numeric column.

   * **[!UICONTROL TSV]:** For a TSV file. The report includes the parameters and one row for each included component.

   * **[!UICONTROL CSV]:** For a CSV file. The report includes the parameters and one row for each included component.

-->
