---
title: 报表目标设置
description: 按目标类型查看报表目标所需的详细信息。
feature: DSP Custom Reports
exl-id: 1437ceea-111a-4c2e-a439-037b3a35865c
TQID: 'https://experienceleague.adobe.com/VB5UY9vm147LQJMKKyGOlhZdNcq6mVDYTT0Ef4RcwVs'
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
  - id: e8b92199-d82f-4b20-9fc3-ffe694f93ce5
    internal-label: Planner
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d5a6146a6904947286f570f9acf0566b21d5b909
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---
# 报表目标设置

非电子邮件报表目标所需的详细信息因目标类型而异。

>[!NOTE]
>
> 您还可以将自定义报表发送给不需要保存报表目标的电子邮件收件人。 您可以在报表设置中指定电子邮件收件人，而不是保存的目标。

## [!UICONTROL FTP]

**[!UICONTROL Name]：**&#x200B;帮助您识别目标的名称。

**[!UICONTROL Server]：**&#x200B;服务器的主机名。

**[!UICONTROL Port]：**&#x200B;要在服务器上使用的端口号。 默认值为&#x200B;*[!UICONTROL 21]*。

**[!UICONTROL Username]：**&#x200B;登录服务器的用户名。

**[!UICONTROL Password]：**&#x200B;用于登录到服务器的密码。

**[!UICONTROL Path (Optional)]：**&#x200B;文件上载到的服务器路径。

## [!UICONTROL FTP SSL]

**[!UICONTROL Name]：**&#x200B;帮助您识别目标的名称。

**[!UICONTROL Server]：**&#x200B;服务器的主机名。

**[!UICONTROL Port]：**&#x200B;要在服务器上使用的端口号。 默认值为&#x200B;*[!UICONTROL 21]*。

**[!UICONTROL Username]：**&#x200B;登录服务器的用户名。

**[!UICONTROL Password]：**&#x200B;用于登录到服务器的密码。

**[!UICONTROL Path (Optional)]：**&#x200B;文件上载到的服务器路径。

## [!UICONTROL Google Sheets] {#google-sheets}

**[!UICONTROL Name]：**&#x200B;帮助您识别目标的名称。

**[!UICONTROL GCP Key (JSON content)]：**&#x200B;用于报表交付的[!DNL Google Cloud]服务帐户的完整JSON密钥内容，不是文件名或路径。 密钥必须是[!DNL Google]接受的有效服务帐户密钥。 在保存目标时，DSP将使用[!DNL Google]验证该键，但不检查对报表目标电子表格或工作表的访问权限。

展开&#x200B;**[!UICONTROL How to create a GCP key]**&#x200B;以获取有关启用[!DNL Google Sheets API]、创建服务帐户、下载其JSON密钥以及将电子表格作为&#x200B;*[!UICONTROL Editor]*&#x200B;与服务帐户共享的说明。

使用服务帐户电子邮件地址（JSON键中的`client_email`值）共享每个目标电子表格，并授予对其进行编辑的权限。 如果您使用其他服务帐户的凭据替换密钥，则向新服务帐户授予对链接报表使用的所有电子表格的访问权限。

如果密钥被拒绝，请检查JSON内容是否完整，并询问您的[!DNL Google Cloud]管理员密钥是否已禁用、删除或撤销。 如果[!DNL Google]验证超时或不可用，请重新尝试保存。

>[!IMPORTANT]
>
>JSON密钥包含专用凭据。 请勿将其包含在报表、电子表格或屏幕截图中。

目标仅存储凭据。 在[报表设置](/help/dsp/reports/report-settings.md#google-sheets-delivery)中指定目标电子表格和工作表。 有关在[!DNL Google Data Studio]功能板中使用交付数据的完整工作流程，请参阅“在Google Data Studio中使用自定义报表数据[”。](/help/dsp/reports/report-google-data-studio.md)

## [!UICONTROL S3]

**[!UICONTROL Name]：**&#x200B;帮助您识别目标的名称。

**[!UICONTROL S3 Bucket URL]：**&#x200B;报告上传到的[!DNL Amazon Simple Storage Service] (S3)存储段上的文件夹的完整路径。 示例： `s3://dsp_account/reports`

**[!UICONTROL Access Key ID]：** ([!DNL Amazon S3])存储段的访问密钥ID （由[!DNL Amazon]提供）。

**[!UICONTROL Secret Access Key]：** ([!DNL Amazon S3])存储段的访问密钥（由[!DNL Amazon]提供）。

## [!UICONTROL SFTP]

**[!UICONTROL Name]：**&#x200B;帮助您识别目标的名称。

**[!UICONTROL Server]：**&#x200B;服务器的主机名。

**[!UICONTROL Port]：**&#x200B;要在服务器上使用的端口号。 默认值为&#x200B;*[!UICONTROL 21]*。

**[!UICONTROL Username]：**&#x200B;登录服务器的用户名。

**[!UICONTROL Password]：**&#x200B;用于登录到服务器的密码。

**[!UICONTROL Path (Optional)]：**&#x200B;文件上载到的服务器路径。

>[!MORELIKETHIS]
>
>* [关于报告目标](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [创建报告目标](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [编辑[!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [删除报表目标](/help/dsp/reports/report-destinations/report-destination-delete.md)
