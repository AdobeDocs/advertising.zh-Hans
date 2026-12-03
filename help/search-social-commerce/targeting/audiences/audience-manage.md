---
title: 管理受众
description: 了解受众库以及如何管理[!DNL Google Ads]、[!DNL Microsoft Advertising]和[!DNL ChatGPT Ads]支持的受众。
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
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 939c2d3f0d6f9230313d7f68423a05bb39512c08
workflow-type: tm+mt
source-wordcount: '2151'
ht-degree: 0%
---
# 管理受众

仅&#x200B;*[!DNL Google Ads]、[!DNL Microsoft Advertising]和[!DNL ChatGPT Ads]帐户*

受众是一组用户，您可以将其用作[target](audience-targets-manage.md)或同一广告网络中受支持营销活动和广告组的[排除项](audience-exclusions.md)。 广告网络决定了受众必须有多大才能成为目标。

对于[!DNL ChatGPT Ads]，在[营销活动设置](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)中选择要包含或排除的受众，而不是在[!UICONTROL Targets]和[!UICONTROL Exclusions]视图中。

## 关于[!UICONTROL Library]视图 {#audience-view-about}

[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Library]视图列出了选定广告商的受众。

### 按网络划分的受众

使用&#x200B;**[!UICONTROL Network]**&#x200B;菜单选择要查看的受众：

* **[!UICONTROL All Other Network]：** [!DNL Google Ads]和[!DNL Microsoft Advertising]受众，包括：

  * **[!DNL Google Ads]：**&#x200B;基于客户数据、市场内和类似受众。

  * **[!DNL Microsoft Advertising]：**&#x200B;再营销、动态再营销、自定义、客户匹配、市场内和类似受众。

* **[!UICONTROL ChatGPT Ads]：**&#x200B;客户列表受众属于单个[!DNL ChatGPT Ads]帐户。

### 所需权限

* **[!UICONTROL View Audiences]：**&#x200B;查看受众数据。

* **[!UICONTROL Edit Audience Library]：**&#x200B;创建和编辑支持的受众，选择行，并删除支持的受众。

### 可用操作

* [从客户列表创建 [!DNL ChatGPT Ads] 自定义受众](#audience-chatgpt-create)

* [从客户数据列表创建客户匹配受众](#audience-customer-list-create)

* [从 [!DNL Adobe] 受众创建 [!DNL Google Ads] 受众](#audience-adobe-create)

* [创建Microsoft Advertising动态再营销受众](#audience-dynamic-create)

* [使用客户数据列表更新客户匹配受众](#audience-customer-list-edit)

* [编辑动态二次营销受众](#audience-dynamic-edit)

* [删除动态二次营销受众](#audience-delete)

* [将选定行中的所有数据复制到剪贴板](#copy-to-clipboard)

## 受众数据源 {#audience-data-sources}

您可以使用基于以下数据源的受众：

* **Adobe受众区段：**&#x200B;选择加入Adobe Audience Manager或Adobe Analytics帐户的广告商可以根据其现有的[!DNL Adobe]区段使用[!DNL Google Ads]客户匹配受众。

  * 对于帐户为[!DNL Analytics]且没有Audience Manager的广告商，受众将使用与Adobe CX Enterprise共享的[!DNL Analytics]区段中的用户ID。

  * 对于具有Audience Manager帐户的广告商，受众会使用将Search、Social和Commerce作为目标的Audience Manager区段中的用户ID。 这些区段可以包括发布到Adobe CX Enterprise的[!DNL Analytics]区段和使用Adobe CX Enterprise受众库创建的区段。

  [!DNL Google Ads]帐户必须[符合客户匹配](https://support.google.com/adspolicy/answer/6299717)的条件，并选择加入[用户ID段](https://support.google.com/google-ads/answer/9199250)。 还必须将Search、Social和Commerce中的广告商帐户配置为允许创建客户匹配受众。 请联系您的Adobe客户团队以启用该功能。

  基于客户数据的受众的[!DNL Adobe]区段数据和Cookie同步文件每天同步到[!DNL Google Ads]。

* **Adobe Campaign电子邮件列表：**&#x200B;您的Adobe客户团队可帮助您设置工作流，以从[!DNL Campaign]中的电子邮件列表创建和更新[!DNL Google Ads]客户匹配受众。 工作流是在[!DNL Campaign]中配置的，而不是在受众库中配置的。 请参阅“从Adobe Campaign电子邮件列表[&#128279;](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/google-audience-from-campaign-email-list.md)创建客户匹配受众”。

* **客户数据列表：**&#x200B;具有合格[!DNL Google Ads]或[!DNL Microsoft Advertising]帐户的广告商可以使用基于包含来自其客户关系管理(CRM)系统的主要标识符的CSV文件的客户匹配受众。 [!DNL ChatGPT Ads]帐户支持[从CSV或TXT客户列表创建的自定义受众](#audience-chatgpt-create)。

* **动态再营销列表：**&#x200B;拥有[!DNL Microsoft Advertising]帐户的广告商可以使用基于最近与其产品交互的用户的受众，如产品查看者或过去的购买者。 这些受众需要相关网页上的广告网络的JavaScript转化和受众跟踪标记。

  动态二次营销受众可与搜索和受众网络上的购物营销活动一起使用，以通过产品广告重新定位用户，也可与搜索营销活动一起使用，以通过文本广告和动态搜索广告重新定位用户。

  >[!NOTE]
  >
  >动态二次营销受众目标的竞价修饰符未在具有[!UICONTROL Auto-optimize Bid Adjustment Values]设置的项目组合中进行优化。

>[!NOTE]
>
>对于[!DNL Google Ads]和[!DNL Microsoft Advertising]受众，Search、Social和Commerce不存储您上传的客户数据或用于创建或编辑受众的[!DNL Adobe]区段中的客户数据。

## 从客户列表创建[!DNL ChatGPT Ads]自定义受众 {#audience-chatgpt-create}

[!DNL ChatGPT]中的&#x200B;*广告是[!DNL OpenAI]*&#x200B;的试点功能

从客户列表中创建自定义受众，以在[!DNL ChatGPT Ads]营销活动中定位或排除人员。 创建受众需要[!UICONTROL Edit Audience Library]权限。

创建[!DNL ChatGPT Ads]受众后，您无法对其进行编辑。 若要使用其他客户列表，请创建新受众并更新[促销活动设置](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)。

### 准备受众文件

使用大小不超过500 MB的CSV或TXT文件。 支持的标识符包括原始或SHA-256哈希处理的电子邮件地址和电话号码，以及原始Android广告ID (GAID)。

* **CSV：**&#x200B;包含标识每列数据的标头。 支持的标头为`email`、`phone_number`、`phone`、`email_sha256`、`phone_number_sha256`和`gaid`。

* **TXT：**&#x200B;每行包括一个标识符，没有标题行。 上传文件时将选择标识符类型。

### 上传列表并创建受众

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Library]**&#x200B;选项卡。

1. 从&#x200B;**[!UICONTROL Network]**&#x200B;菜单访问Select **[!UICONTROL ChatGPT Ads]**。

1. 单击&#x200B;**[!UICONTROL Create Audience]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，选择[!DNL ChatGPT Ads]和帐户。

1. 在&#x200B;**[!UICONTROL Audience Details]**&#x200B;中，输入&#x200B;**[!UICONTROL Audience Name]**&#x200B;和可选的&#x200B;**[!UICONTROL Description]**。

1. 阅读链接的[!DNL Adobe]和[!DNL ChatGPT]隐私策略，然后选中此复选框以表示您同意其条款。

1. 对于&#x200B;**[!UICONTROL Audience file]**，从设备或网络中选择文件。

1. （仅限TXT文件）Select **[!UICONTROL Identifier type]**： *[!UICONTROL Email]*、*[!UICONTROL Phone]*、*[!UICONTROL Android advertising ID (GAID)]*、*[!UICONTROL Hashed Email (SHA-256)]*&#x200B;或&#x200B;*[!UICONTROL Hashed Phone (SHA-256)]*。

1. 单击&#x200B;**[!UICONTROL Upload File]**&#x200B;并等待上传完成。

1. 单击&#x200B;**[!UICONTROL Review and Save]**。

1. 查看设置。 要更改设置，请单击适用部分中的&#x200B;**[!UICONTROL Edit]**。

1. 单击&#x200B;**[!UICONTROL Create]**。

处理可能需要一些时间。 在[!UICONTROL Library]视图中，单击&#x200B;**[!UICONTROL Refresh]**&#x200B;以更新受众数据。

处理后，在[营销活动设置](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)的&#x200B;**[!UICONTROL Include audience]**&#x200B;或&#x200B;**[!UICONTROL Exclude audience]**&#x200B;中选择受众。 受众必须属于与营销活动相同的帐户，并符合包含或排除的资格要求。

## 从客户数据列表创建客户匹配受众 {#audience-customer-list-create}

符合客户资格的&#x200B;*[!DNL Google Ads]和[!DNL Microsoft Advertising]帐户仅匹配*

对于[!DNL Microsoft Advertising]，该文件可以包含电子邮件地址。 对于[!DNL Google Ads]，该文件可包括电子邮件地址、邮寄地址、电话号码、用户ID或移动设备ID。

1. 以所需格式准备一个大小不超过10 MB的客户数据的CSV文件。

   名字、姓氏、电子邮件地址和电话号码必须使用SHA-256进行哈希处理。 对于所选的标识符类型，请遵循广告网络的格式要求。 请参阅[Google广告格式准则](https://support.google.com/google-ads/answer/7476159)或有关准备客户匹配列表的[Microsoft Advertising说明](https://help.ads.microsoft.com/#apex/ads/en/56921)。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Library]**&#x200B;选项卡。

1. 从&#x200B;**[!UICONTROL Network]**&#x200B;菜单访问Select **[!UICONTROL All Other Network]**。

1. 单击&#x200B;**[!UICONTROL Create Audience]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，选择广告网络和帐户。

1. 在&#x200B;**[!UICONTROL Data Source]**&#x200B;中，选择客户列表选项。

1. 输入&#x200B;**[!UICONTROL Audience Name]**&#x200B;并选择&#x200B;**[!UICONTROL Data Upload Type]**：

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**、**[!UICONTROL User IDs]**&#x200B;或&#x200B;**[!UICONTROL Mobile Device IDs]**。

     仅当[!DNL Google Ads]帐户符合条件并选择加入用户ID段时，才使用用户ID列表。

1. （仅移动设备ID列表）Select **[!UICONTROL OS Type]**&#x200B;并输入&#x200B;**[!UICONTROL App ID]**。

   对于Android应用，在[!DNL Google Play]中使用其包名称，例如`https://play.google.com/store/apps/details?id=com.example.game`中的`com.example.game`。 对于iOS应用程序，使用[!DNL App Store]中的应用程序ID，如`id284882215`。 您的开发团队可以提供ID。

1. 在&#x200B;**[!UICONTROL Select File]**&#x200B;中，从设备或网络中选择CSV文件。

1. Select此复选框表示您同意[!DNL Adobe]和广告网络隐私政策。

1. （[!DNL Google Ads]；可选）如果您在欧洲经济区(EEA)或英国(UK)开展业务并已收集到所有必需的用户同意，请选中“同意”复选框，以将同意状态发送为&#x200B;**[!UICONTROL GRANTED]**，以用于广告和广告个性化。

   如果不选中该复选框，则同意状态将作为&#x200B;**[!UICONTROL UNSPECIFIED]**&#x200B;发送。 [!DNL Google Ads]会忽略同意状态未指定的EEA和英国用户的数据，这可能会导致数据不一致和性能问题。

1. 单击&#x200B;**[!UICONTROL Upload File]**&#x200B;并等待上传完成。

1. 配置任何剩余的受众设置，包括&#x200B;**[!UICONTROL Membership Days]**&#x200B;可用设置。

   成员资格天数指定用户<!-- cookies -->在受众中停留的时间。 对于选定的帐户和受众类型，请遵循表单中显示的限制。

1. 单击&#x200B;**[!UICONTROL Review and Save]**。

1. 查看设置。 要更改设置，请单击适用部分中的&#x200B;**[!UICONTROL Edit]**。

1. 单击&#x200B;**[!UICONTROL Create]**。

广告网络可能需要长达24小时来处理文件。 请参阅[Google广告文档，了解客户匹配及其限制](https://support.google.com/displayvideo/answer/9539301)。

## 从[!DNL Adobe]受众中创建[!DNL Google Ads]个客户匹配受众 {#audience-adobe-create}

*仅集成Adobe Advertising-Adobe Audience Manager或Adobe Advertising-Adobe Analytics的广告商*

为每个选定的[!DNL Adobe]区段创建单独的[!DNL Google Ads]受众。 每个新受众与原始[!DNL Adobe]受众具有相同的名称。 无法在库中编辑这些受众。

1. 完成以下先决条件：

   1. 请咨询[!DNL Adobe]管理员或客户经理以启用广告商的客户匹配受众。

   1. 实施[Adobe Experience Platform Identity服务](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=zh-Hans){target="_blank"}版本2.0或更高版本。

   1. 在广告商的网页上尽可能高地部署以下标记，应从中跟踪受众：

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      将`Advertising_Cloud_UserID`替换为广告商的唯一数字用户ID。

   1. 让授权用户[在Adobe CX Enterprise](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md)中配置与广告商组织帐户的同步。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Library]**&#x200B;选项卡。

1. 从&#x200B;**[!UICONTROL Network]**&#x200B;菜单中Select **[!UICONTROL All Other Network]**，然后单击&#x200B;**[!UICONTROL Create Audience]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，选择[!DNL Google Ads]和帐户。

1. 在&#x200B;**[!UICONTROL Data Source]**&#x200B;中，选择[!DNL Adobe]受众选项。

   如果表单提示您联系Adobe客户经理，则不会为广告商启用该功能。 启用之前无法继续。

1. 在&#x200B;**[!UICONTROL Adobe Audience]**&#x200B;中，选择一个或多个可用区段。 您可以搜索列表。

1. 在&#x200B;**[!UICONTROL Audience Type]**&#x200B;中Select可用的客户列表用户ID选项。

1. Select此复选框表示您同意[!DNL Adobe]和广告网络隐私政策。

1. 配置任何剩余的受众设置，包括&#x200B;**[!UICONTROL Membership Days]**&#x200B;可用设置。

   对于选定的帐户和受众类型，请遵循表单中显示的限制。

1. 单击&#x200B;**[!UICONTROL Review and Save]**，查看设置，然后单击&#x200B;**[!UICONTROL Create]**。

Search、Social和Commerce会自动将[!DNL Google]跟踪URL推送回每个源区段，以便[!DNL Google]可以跟踪受众。 [!DNL Google]可能需要24小时来处理受众。

>[!TIP]
>
>对于实时分段，请使用Audience Manager创建的受众。 同步到Adobe CX Enterprise的[!DNL Analytics]区段可能具有较小的人口，因为它们每天都进行同步。 符合区段资格的用户可能直到第二天才会包括在内。

## 创建Microsoft Advertising动态再营销受众 {#audience-dynamic-create}

您可以使用同一跟踪标记创建多个动态再营销受众。

1. 在相关网页上使用所需的产品ID和页面类型参数[&#128279;](https://help.ads.microsoft.com/#apex/ads/en/56910/1/网站#exp85)实施Microsoft Advertising通用事件跟踪(UET)标记。 识别标记的名称。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Library]**&#x200B;选项卡。

1. 从&#x200B;**[!UICONTROL Network]**&#x200B;菜单中Select **[!UICONTROL All Other Network]**，然后单击&#x200B;**[!UICONTROL Create Audience]**。

1. 在&#x200B;**[!UICONTROL Basic Settings]**&#x200B;中，选择[!DNL Microsoft Advertising]和帐户。

1. 在&#x200B;**[!UICONTROL Data Source]**&#x200B;中，选择动态再营销列表选项。

1. 输入&#x200B;**[!UICONTROL Audience Name]**。

1. 在&#x200B;**[!UICONTROL Tag Name]**&#x200B;中，在其用户构成受众的网页上选择UET标记。

1. 在&#x200B;**[!UICONTROL Whom to add to your audience]**&#x200B;中，选择&#x200B;**[!UICONTROL General Visitors]**、**[!UICONTROL Product Searchers]**、**[!UICONTROL Product Viewers]**、**[!UICONTROL Past Buyers]**&#x200B;或&#x200B;**[!UICONTROL Shopping Cart Abandoners]**。

1. 配置任何剩余的受众设置，包括&#x200B;**[!UICONTROL Membership Days]**&#x200B;可用设置。 请遵循表单中显示的限制。

1. 单击&#x200B;**[!UICONTROL Review and Save]**，查看设置，然后单击&#x200B;**[!UICONTROL Create]**。

一旦动态二次营销受众包含至少300个用户，则符合定位条件。

## 使用客户数据列表更新客户匹配受众 {#audience-customer-list-edit}

仅&#x200B;*[!DNL Google Ads]和[!DNL Microsoft Advertising]帐户*

您可以更新从数据文件创建的客户匹配受众，但不能更新从[!DNL Adobe]受众创建的[!DNL Google Ads]受众。 您可以添加或删除成员，或者替换所有现有成员。 您无法一次编辑多个库受众或更改&#x200B;**[!UICONTROL Audience Name]**、**[!UICONTROL Data Source]**&#x200B;或&#x200B;**[!UICONTROL Data Upload Type]**。

1. 使用与原始列表相同的数据类型，以所需格式准备最多10 MB的CSV文件。

   名字、姓氏、电子邮件地址和电话号码必须使用SHA-256进行哈希处理。 对于所选的标识符类型，请遵循广告网络的格式要求。 请参阅[Google广告格式准则](https://support.google.com/google-ads/answer/7476159)或有关准备客户匹配列表的[Microsoft Advertising说明](https://help.ads.microsoft.com/#apex/ads/en/56921)。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Library]**&#x200B;选项卡。

1. 从&#x200B;**[!UICONTROL Network]**&#x200B;菜单访问Select **[!UICONTROL All Other Network]**。

1. Select一个受众旁边的复选框，然后单击批量操作工具栏中的&#x200B;**[!UICONTROL Edit]**。

1. （仅限移动设备ID列表）使用与原始列表相同的应用程序和操作系统，Select **[!UICONTROL OS Type]**&#x200B;并再次输入&#x200B;**[!UICONTROL App ID]**。

1. 在&#x200B;**[!UICONTROL Select Action]**&#x200B;中，选择：

   * **[!UICONTROL Add]：**&#x200B;添加上传文件中不在此受众中的成员。

   * **[!UICONTROL Delete]：**&#x200B;从受众中删除上传文件中的成员。

   * **[!UICONTROL Replace]：**&#x200B;将所有现有受众成员替换为上载的数据。

1. 在&#x200B;**[!UICONTROL Select File]**&#x200B;中，选择CSV文件，接受隐私政策，并配置适用的同意设置。

   每次更新受众时，都需要上传新的文件并接受隐私政策。

1. 单击&#x200B;**[!UICONTROL Upload File]**&#x200B;并等待上传完成。

1. 单击&#x200B;**[!UICONTROL Review and Save]**，查看设置，然后单击&#x200B;**[!UICONTROL Update]**。

广告网络可能需要一段时间来处理受众更新。

## 编辑动态二次营销受众 {#audience-dynamic-edit}

您可以更改[!DNL Microsoft Advertising]动态再营销受众的名称、UET标记和访客类型。 您无法一次编辑多个库受众。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Library]**&#x200B;选项卡。

1. 从&#x200B;**[!UICONTROL Network]**&#x200B;菜单访问Select **[!UICONTROL All Other Network]**。

1. Select一个动态再营销受众旁边的复选框，然后单击批量操作工具栏中的&#x200B;**[!UICONTROL Edit]**。

1. 编辑&#x200B;**[!UICONTROL Audience Name]**、**[!UICONTROL Tag Name]**&#x200B;或&#x200B;**[!UICONTROL Whom to add to your audience]**。

1. 配置表单中可编辑的任何其他设置。

1. 单击&#x200B;**[!UICONTROL Review and Save]**，查看设置，然后单击&#x200B;**[!UICONTROL Update]**。

## 删除动态二次营销受众 {#audience-delete}

您可以一次删除一个[!DNL Microsoft Advertising]动态二次营销受众。 您无法从库中删除其他[!DNL Google Ads]或[!DNL Microsoft Advertising]受众类型。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Targeting]>[!UICONTROL Audiences]**，然后单击&#x200B;**[!UICONTROL Library]**&#x200B;选项卡。

1. 从&#x200B;**[!UICONTROL Network]**&#x200B;菜单访问Select **[!UICONTROL All Other Network]**。

1. Select一个动态再营销受众旁边的复选框。

1. 在批量操作工具栏中，单击&#x200B;**[!UICONTROL Delete]**。

1. 在确认消息中，单击&#x200B;**[!UICONTROL Confirm]**。

## 将选定行中的所有数据复制到剪贴板 {#copy-to-clipboard}

根据应用的筛选条件和视图中可见的列，复制选定行中的可见信息。 信息将另存为制表符分隔值(TSV)。

1. Select要复制其数据的每一行旁边的复选框。

1. 在批量操作工具栏中，单击&#x200B;**[!UICONTROL Copy]**。

>[!MORELIKETHIS]
>
>* [管理 [!DNL Google Ads] 和 [!DNL Microsoft Advertising]](audience-targets-manage.md)的受众目标
>* [管理 [!DNL Google Ads] 和 [!DNL Microsoft Advertising]](audience-exclusions.md)的受众排除
