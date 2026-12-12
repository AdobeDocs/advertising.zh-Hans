---
title: 管理商户中心帐户
description: 了解如何创建和管理Google商户中心和Microsoft商户中心帐户的帐户详细信息。
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 0%
---
# 管理商户中心帐户

搜索、Social和Commerce可以每天下载并显示广告商的[!DNL Google Merchant Center]和[!DNL Microsoft Merchant Center]帐户的产品数据。 要直接在Search、Social和Commerce中使用产品数据，请创建相应的帐户记录，其中包含已启用访问的帐户访问凭据。

要查看商家中心帐户，您必须具有[!UICONTROL View Products]权限。 要创建、编辑或重新验证帐户，您必须具有[!UICONTROL Edit Products]权限。

## 关于[!UICONTROL Accounts]选项卡 {#account-view-about}

在[!UICONTROL Library] > [!UICONTROL Products]中，[!UICONTROL Accounts]选项卡列出了您的商户中心帐户。 在此选项卡中，您可以创建和编辑帐户详细信息。 [!UICONTROL Products]选项卡列出了产品数据。

### 可用操作

* [创建商家帐户详细信息](#create-merchant-account)

* [编辑商家帐户详细信息](#edit-merchant-account)

* [重新验证商家帐户](#reauthenticate)

* [启用或禁用对商家帐户的访问](#enable-disable-merchant-account)

## 创建商家帐户详细信息 {#create-merchant-account}

要检索商家帐户的产品数据，请创建相应的帐户记录并启用对帐户的访问。

>[!NOTE]
>
>要在商家网络上创建实际的帐户，请访问该网络的网站。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Library]>[!UICONTROL Products]**，然后单击&#x200B;**[!UICONTROL Accounts]**&#x200B;选项卡。

1. 单击&#x200B;**[!UICONTROL Create Account]**&#x200B;或&#x200B;**[!UICONTROL +]**。

   显示的按钮取决于浏览器宽度。

1. Select **[!UICONTROL Google Merchant Center]**&#x200B;或&#x200B;**[!UICONTROL Bing Merchant Center]**（针对[!DNL Microsoft Merchant Center]），然后单击&#x200B;**[!UICONTROL Next]**。

1. 在[!UICONTROL Authenticate]选项卡上，使用广告商的凭据在弹出窗口中完成登录，并授予请求的帐户访问权限。

   设置屏幕会自动更新，并在身份验证成功时显示[!UICONTROL Authentication Successful]。 如果需要重新打开登录窗口，请单击&#x200B;**[!UICONTROL Open login again]**。 如果浏览器阻止窗口，请编辑浏览器设置以允许站点的弹出窗口。

1. 单击&#x200B;**[!UICONTROL Next]**。

1. 在[!UICONTROL Create Account]选项卡上，指定[商家帐户设置](#merchant-account-settings)，包括帐户名称和商店ID。 将&#x200B;**[!UICONTROL EF Account Type]**&#x200B;保留设置为&#x200B;**[!UICONTROL Enabled]**&#x200B;以检索产品数据。

1. 单击&#x200B;**[!UICONTROL Save]**。

   产品数据在下次每日同步后可用。

## 编辑商家帐户详细信息 {#edit-merchant-account}

要更改帐户名称、启用或禁用访问或刷新连接，请编辑帐户详细信息。 一次只能编辑一个商家帐户。

>[!NOTE]
>
>要编辑商家网络上的实际帐户，请转到该网络的网站。

1. 在主菜单中，单击&#x200B;**[!UICONTROL Library]>[!UICONTROL Products]**，然后单击&#x200B;**[!UICONTROL Accounts]**&#x200B;选项卡。

1. 通过以下任一方式Select帐户：

   * Select帐户名称旁边的复选框，然后单击批量操作工具栏中的&#x200B;**[!UICONTROL Edit]**。

   * 将光标放在帐户名称上，单击&#x200B;**[!UICONTROL ...]**，然后单击&#x200B;**[!UICONTROL Edit]**。

1. 在[!UICONTROL Account Details]选项卡上，编辑[商家帐户设置](#merchant-account-settings)。

   您无法更改现有帐户的产品源、商店ID或时区。

1. 单击&#x200B;**[!UICONTROL Save]**。

## 重新验证商家帐户 {#reauthenticate}

要刷新连接或更新权限，请重新验证帐户。

1. [打开商家帐户设置以进行编辑](#edit-merchant-account)。

1. 在[!UICONTROL Account Details]选项卡的[!UICONTROL Account Authentication]中，单击&#x200B;**[!UICONTROL Re authenticate]**。

1. 在弹出窗口中完成登录，并授予请求的帐户访问权限。

   身份验证成功后，将保存新凭据。

1. 如果您还更改了帐户名称或启用状态，请单击&#x200B;**[!UICONTROL Save]**&#x200B;保存这些更改。

## 启用或禁用对商家帐户的访问 {#enable-disable-merchant-account}

禁用商家帐户时，Search、Social和Commerce不会登录该帐户，因此不会检索更新的产品数据。 在启用帐户时收集的数据仍会存储，并且使用产品数据创建的现有广告不会根据馈送模板和馈送数据设置进行更新、暂停或删除。 您可以稍后启用帐户以继续检索产品数据。

1. [打开商家帐户设置以进行编辑](#edit-merchant-account)。

1. 在[!UICONTROL Account Details]选项卡的[!UICONTROL Account Synchronization and Management]中，打开或关闭&#x200B;**[!UICONTROL Account Enabled]**。

1. 单击&#x200B;**[!UICONTROL Save]**。

## 商家帐户设置 {#merchant-account-settings}

### [!UICONTROL Create Account]选项卡

*仅新帐户*

**[!UICONTROL Account Name]：**（必需）在Search、Social和Commerce中为帐户显示的名称。

**[!UICONTROL Store ID]：** （必需）商家中心帐户或商店的ID。

**[!UICONTROL EF Account Type]：** Search、Social和Commerce是否访问该帐户：

* *[!UICONTROL Enabled]*（默认）： Search、Social和Commerce可以登录帐户以检索产品数据。

* *[!UICONTROL Disabled]：* Search、Social和Commerce未登录到帐户或检索更新的产品数据。

**[!UICONTROL Time Zone]：**&#x200B;帐户的时区。 默认情况下，在有匹配时区可用时会选择广告商的时区。 您无法更改现有帐户的值。

### [!UICONTROL Account Details]选项卡

*仅现有帐户*

**[!UICONTROL Account Name]：**&#x200B;在Search、Social和Commerce中为帐户显示的名称。

**[!UICONTROL Store ID]：** （只读）商家中心帐户或商店的ID。

**[!UICONTROL Time Zone]：**（只读）帐户的时区。

**[!UICONTROL Account Enabled]：** Search、Social和Commerce是否访问帐户以检索产品数据。

**[!UICONTROL Re authenticate]：**&#x200B;使用刷新连接或更新权限。

>[!MORELIKETHIS]
>
>* [关于广告网络帐户](/help/search-social-commerce/manage/accounts/ad-network-account-about.md)
>* [实施 [!DNL Google Ads] 购物营销活动](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
>* [实施 [!DNL Microsoft Advertising] 购物营销活动](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)
