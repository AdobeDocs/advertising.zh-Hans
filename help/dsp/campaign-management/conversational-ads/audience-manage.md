---
title: 管理[!DNL ChatGPT Ads]的自定义受众
description: 了解如何创建和删除ChatGPT广告营销活动的客户列表受众。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 0%
---
# 管理[!DNL ChatGPT Ads]的自定义受众

*Beta功能*

从客户列表中创建自定义受众以在[!DNL ChatGPT Ads]营销活动中定位或排除人员。 这些受众属于选定的[对话广告帐户](account-manage.md)，与您的常规DSP受众分开管理。

[!UICONTROL Conversational Ads Beta] > [!UICONTROL Audiences]视图列出了每个受众的状态、匹配用户计数、描述和受众ID。 匹配的用户数显示为范围，而不是您上传的标识符数。

## 创建自定义受众 {#audience-create}

创建受众后，就无法对其进行编辑。 要使用其他客户列表，请创建新受众并更新[营销活动定位](campaign-manage.md#campaign-settings)。

### 准备受众文件

使用大小不超过500 MB的非空CSV或TXT文件。 支持的标识符包括原始或SHA-256哈希处理的电子邮件地址和电话号码，以及原始Android广告ID (GAID)。

* **CSV：**&#x200B;包含标识每列数据的标头。 支持的标头为`email`、`phone_number`、`phone`、`email_sha256`、`phone_number_sha256`和`gaid`。

* **TXT：**&#x200B;每行包括一个标识符。 上传文件时将选择标识符类型。

### 上传列表并创建受众

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子菜单中，单击&#x200B;**[!UICONTROL Audiences]**。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 单击&#x200B;**[!UICONTROL Create audience]**。

1. 输入&#x200B;**[!UICONTROL Audience name]**&#x200B;和可选的&#x200B;**[!UICONTROL Description]**。

1. 对于&#x200B;**[!UICONTROL Audience file]**，单击&#x200B;**[!UICONTROL Choose file]**，然后查找并选择该文件。

1. （仅限TXT文件）Select **[!UICONTROL Identifier type]**： *电子邮件*、*电话*、*Android广告ID (GAID)*、*哈希电子邮件(SHA-256)*&#x200B;或&#x200B;*哈希电话(SHA-256)*。

1. 阅读链接的隐私策略，然后选择&#x200B;**[!UICONTROL I agree to these privacy policies.]**。

1. 单击&#x200B;**[!UICONTROL Create audience]**。

处理可能需要一些时间。 单击&#x200B;**[!UICONTROL Refresh]**&#x200B;以更新受众的状态和匹配的用户计数。 如果创建时间比平时长，请在几分钟后再次检查列表，然后尝试再次创建受众。

### 在营销活动中使用受众 {#audience-eligibility}

在[营销活动设置](campaign-manage.md#campaign-settings)中使用[!UICONTROL Include audience]和[!UICONTROL Exclude audience]字段：

* **包含：**&#x200B;受众必须已准备就绪，并且至少有25,000个匹配用户。

* **排除项：**&#x200B;受众必须已准备就绪，但没有最低匹配用户数。

无法选择仍在处理、处理失败或没有匹配用户的受众。 您不能同时包含和排除相同的受众。

## 删除自定义受众 {#audience-delete}

正在删除受众以将其存档在[!DNL OpenAI]中。 无法撤消该操作。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Conversational Ads Beta]**。

1. 在子菜单中，单击&#x200B;**[!UICONTROL Audiences]**。

1. 在右上角，选择一个广告商和一个[!DNL ChatGPT Ads]帐户。

1. 在受众的&#x200B;**[!UICONTROL Actions]**&#x200B;列中，单击&#x200B;**[!UICONTROL ...]>[!UICONTROL Delete]**。

1. 在确认消息中，单击&#x200B;**[!UICONTROL Delete audience]**。

>[!MORELIKETHIS]
>
>* DSP中的[关于 [!DNL ChatGPT Ads] &#x200B;](about.md)
>* [管理对话式广告营销活动](campaign-manage.md)
>* [管理对话式广告帐户](account-manage.md)
