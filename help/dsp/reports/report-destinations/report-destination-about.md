---
title: 关于报表目标
description: 了解如何管理自定义报告的投放位置。
feature: DSP Custom Reports
exl-id: f1cc7a0d-13cb-4a27-816b-897f373984a6
TQID: 'https://experienceleague.adobe.com/l9Fbughu2gYhR6rZujlWI0NNXtvMXtk3flVcmYZTceQ'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '223'
ht-degree: 3%
---
# 关于报表目标

您可以为自定义报告创建和管理称为&#x200B;*[!DNL report destinations]*&#x200B;的投放位置。 配置报表目标后，您可以将每个自定义报表设置为发送到单一目标类型的一个或多个位置。 保存报表后，便无法更改目标类型。

## 可用[!UICONTROL Destination Types]

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL（测试版）
* [!DNL Google Sheets]：保存的目标包含服务帐户凭据。 每个报表分别指定其目标电子表格和工作表，并且报表表单接受一个活动目标。 若要在[!DNL Google Data Studio]功能板中使用传送的数据，请参阅“在Google Data Studio中使用自定义报表数据[”。](/help/dsp/reports/report-google-data-studio.md)
* SFTP

>[!NOTE]
>
> 您还可以将自定义报表发送给不需要保存报表目标的电子邮件收件人。 您可以在报表设置中指定电子邮件收件人，而不是保存的目标。

## [!UICONTROL Report Destinations]视图

[!UICONTROL Report Destinations]视图显示所有现有目标和链接到每个目标的报表数。 您可以按目标类型筛选列表。

您可以从此视图创建新目标，以及编辑和删除现有目标。

>[!NOTE]
>
>只要凭据有效，更新现有报表目标的凭据就不会中断报表投放。

![报告目标](/help/dsp/assets/report-destinations.png)

>[!MORELIKETHIS]
>
>* [创建报告目标](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [报告目标设置](/help/dsp/reports/report-destinations/report-destination-settings.md)
>* [编辑[!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [删除报表目标](/help/dsp/reports/report-destinations/report-destination-delete.md)
