---
title: 在[!DNL Google Data Studio]中使用自定义报表数据
description: 了解如何将DSP自定义报表数据传送到[!DNL Google Sheets]以供在[!DNL Google Data Studio]中使用。
feature: DSP Custom Reports
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '491'
ht-degree: 0%
---
# 在[!DNL Google Data Studio]中使用自定义报表数据

您可以将DSP自定义报告数据提交到[!DNL Google Sheets]，并使用[!DNL Google Data Studio]中的本机[!DNL Google Sheets]连接器构建功能板。 DSP将报表数据发送到电子表格；[!DNL Google Data Studio]读取电子表格而不是直接连接到DSP。

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied workflow specifies replacement rather than appending; the delivery implementation wasn't found for independent verification. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

[!UICONTROL Household Conversions]报表不支持[!DNL Google Sheets]目标。

## 先决条件

* 具有有效JSON密钥和编辑目标电子表格权限的[!DNL Google Cloud]服务帐户。 查看“[报告目标设置](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)”中的“[!UICONTROL Google Sheets]目标设置”。
* 报表数据的现有[!DNL Google Sheets]电子表格和工作表。
* 使用可读取电子表格的[!DNL Google]帐户访问[!DNL Google Data Studio]。

使用专用工作表进行DSP交付。 将扩充数据和公式保留在单独的工作表中，并且不要将不同的报表配置为写入同一工作表。

## 配置报表交付

1. 按照“[创建报表目标](/help/dsp/reports/report-destinations/report-destination-create.md)”中的过程操作，为服务帐户使用&#x200B;**[!UICONTROL GCP Key (JSON content)]**&#x200B;创建[!DNL Google Sheets]目标。 查看[凭据要求](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)。

1. 按照“[创建自定义报表](report-create.md)”中的过程配置报表数据和计划提交。 Select **[!UICONTROL Google Sheets]**&#x200B;作为&#x200B;**[!UICONTROL Destination Type]**，从&#x200B;**[!UICONTROL GCP Key]**&#x200B;中选择保存的目标，并输入&#x200B;**[!UICONTROL Spreadsheet ID]**&#x200B;和&#x200B;**[!UICONTROL Sheet Name]**。 有关字段要求，请参阅[投放设置](report-settings.md)。

1. 报表运行后，验证电子表格中是否有预期的数据。

每次投放都会替换目标工作表中的现有报表数据，而不是追加新行。

## 将电子表格连接到[!DNL Google Data Studio]

要在[!DNL Google Data Studio]中创建功能板和可视化图表，请按照[连接到Google工作表](https://docs.cloud.google.com/data-studio/connect-to-google-sheets)中[!DNL Google]的说明操作，将[!DNL Google Data Studio]连接到DSP报表的交付设置中配置的工作表。

在构建功能板之前，请检查交付的DSP输出。 如果报表描述行（如报表名称或生成时间戳）显示在列标题上方，则请将这些行保留在连接器数据范围之外。 确认在数据源中正确解释了DSP日期和量度。

DSP报告生成和[!DNL Google Data Studio]数据新鲜度是分开的。 DSP报表计划可控制何时将新数据提交到电子表格；它不能保证打开的仪表板会立即显示新数据。

## 故障排除

* **无法保存目标：**&#x200B;请检查[服务帐户密钥要求](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)。
* **保存的目标未列出：**&#x200B;请检查[[!UICONTROL GCP Key]设置](report-settings.md#google-sheets-delivery)以了解帐户要求和刷新列表的说明。
* **电子表格未更新：**&#x200B;请检查报表状态、电子表格ID和确切的工作表名称。 验证工作表是否仍然存在，以及服务帐户是否仍具有编辑电子表格的权限。 如果您仍未收到预期的数据，请联系您的Adobe客户团队。
* **仪表板显示较旧的数据：**&#x200B;在调查[!DNL Google Data Studio]中数据源的刷新设置之前，请检查电子表格中的最新数据。
* **日期或量度的字段类型不正确：**&#x200B;请检查[!DNL Google Data Studio]中的源值和字段类型。 保持报表的列名和顺序与功能板的数据源一致。
* **服务帐户密钥更改：**&#x200B;使用[更新的凭据](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)按照“[编辑报告目标](/help/dsp/reports/report-destinations/report-destination-edit.md)”中的过程操作。

>[!MORELIKETHIS]
>
>* [关于自定义报告](report-about.md)
>* [自定义报告设置](report-settings.md)
>* [关于报告目标](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [报告目标设置](/help/dsp/reports/report-destinations/report-destination-settings.md)
