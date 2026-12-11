---
title: 关于自定义报表
description: 了解用于手动或使用预配置的报表模板创建自定义报表的选项。
feature: DSP Custom Reports
exl-id: 321062f3-754b-4379-9587-003862c4221b
TQID: 'https://experienceleague.adobe.com/s4EiBrtWrkDbweibjuPa7KAv4s8pMtbLYEG-CEeXBdY'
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
  - id: d9510790-d834-436d-8423-8d69cd50464a
    internal-label: Ads
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '1760'
ht-degree: 0%
---
# 关于自定义报表

通过自定义报表，您可以使用对您最重要的促销活动维度（例如广告商、版面、网站或地标）和量度来自定义报表数据。 您可以：

* 在粒度级别配置营销活动效果报表。

* 从预配置的报表模板中进行选择，并可以选择进一步自定义它们。

您可以生成一次报表，或根据指定条件（例如每15天或每月第一天）在指定时区的03:00安排每日、每周或每月生成报表。 生成报告后，您可以从[!UICONTROL Reports] > [!UICONTROL Custom Reports]或链接的[报告目标](/help/dsp/reports/report-destinations/report-destination-about.md)以下类型下载报告：

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL <!-- (in beta) -->
* [!DNL Google Sheets]
* SFTP

>[!NOTE]
>
>您还可以在相关促销活动管理视图[&#128279;](/help/dsp/campaign-management/reports/campaign-reports-about.md)中查看促销活动的所有级别（促销活动、包、投放位置或广告）的按需数据。

## 可用报表类型

* **[!UICONTROL Custom]：**&#x200B;此报表是一个空白模板，您可以使用它创建自己的自定义报表，其中使用了大多数维度和量度。 [!UICONTROL Conversion]、[!UICONTROL Device]、[!UICONTROL Geo]和[!UICONTROL Site]报告是此模板的变体，具有针对其各自用例预先选择的列和维度。

* 预配置的报告模板

  * **[!UICONTROL All-in Cost]**：（仅同时具有Advertising Creative和Advertising DSP的广告商）使用此报表可查看Advertising DSP的广告投放与Adobe Creative的广告投放相关的支出金额。 您可以在促销活动、资源包、版面和广告级别查看创意、属性、目标和其他数据。

  * **[!UICONTROL Billing]：**&#x200B;使用此报告了解按营销活动列出的关键计费量度，如媒体计费的支出量度。 您可以按日期和按每个包含的包、包投放、投放、区段、馈送或设备的属性查看详细信息。 数据不可用于以通用ID为目标的投放位置。

    >[!NOTE]
    >
    >本报告乃根据印象所属之区段而编制。 当向用户或设备提供属于多个区段的展示时，只有一个区段将计为展示次数，而支出合计为实际（已计费）总额。

  * **[!UICONTROL Content]：**&#x200B;请使用此报告按照指定的内容维度（如流派、生产质量和内容评级）了解展示投放和其他量度，以便优化定位并确保品牌安全。 除了内容维度之外，该报表还包含大多数标准维度、量度和过滤器。 按内容维度的数据可用于[!DNL FreeWheel]、[!DNL Index]、[!DNL Magnite]、[!DNL Microsoft]、[!DNL Nexxen]、[!DNL Pubmatic]、[!DNL Sharethrough]和[!DNL Triplelift]。 发布者在竞价流期间传递内容信号，具体取决于可用性。

  * **[!UICONTROL Conversion]：**&#x200B;请使用此报表根据通过Adobe Advertising转化跟踪捕获的转化量度，了解营销活动的执行情况。 此报表包含多点接触归因。

  * **[!UICONTROL Custom Creative]：** （仅使用Advertising Creative的广告商）使用此报告可跨Advertising Creative广告体验监控性能。

  * **[!UICONTROL Device]：**&#x200B;使用此预填充模板按设备相关的维度查看关键量度。

  * **[!UICONTROL DSP Self-Attributed Conversions]：**&#x200B;使用此报表可查看Advertising DSP对转化的贡献，包括DSP在其中发挥了作用但后来又有所接触的客户历程（如Adobe Advertising搜索点击）在其他报表中获得了最后点击点数。 有关详细信息，请参阅[关于自定义报告的常见问题解答](/help/dsp/reports/faq-reports.md)。

    **重要信息：**&#x200B;此报表不会更改Adobe Analytics报表中的现有归因方法或归因。 它提供了特定于DSP的转化贡献补充视图。

  * **[!UICONTROL Frequency (by Impression)]：**&#x200B;使用此报告了解向独特查看者显示的展示次数分布（例如，有多少独特查看者查看了一个展示次数、两个展示次数、三个展示次数等）。 数据按投放位置或营销活动提供。

    >[!NOTE]
    >
    >* 数据在2019年3月1日后可用。
    >* 基于数据采样来估计频率。
    >* 对于某些库存，发布者不会传递设备标识符，这会阻止频率跟踪。 此报表仅包含设备标识符可用的展示次数。

  * **[!UICONTROL Frequency (by App/Site)]：**&#x200B;请使用此报告了解您的广告对每个应用程序或网站的覆盖范围。 您还可以查看仅通过特定应用程序或网站（“不同独特用户”）访问您广告的独特用户数。

    >[!NOTE]
    >
    >* 数据在2018年11月15日后可用。
    >* 对于某些私有库存，发布者不会传递设备标识符，这会阻止频率跟踪。

  * **[!UICONTROL Geo]**：使用此预填充模板按地理维度查看关键量度。

  * **[!UICONTROL Household Conversions]：**&#x200B;使用此报表可查看基于IP地址的家庭级别（而非设备/Cookie级别）的浏览转化情况。 使用见解衡量和优化促销活动效果。 有关详细信息，请参阅[关于自定义报告的常见问题解答](/help/dsp/reports/faq-reports.md)。 数据不可用于以通用ID为目标的投放位置。 此报表类型不支持[!DNL Google Sheets]目标。

  * **[!UICONTROL Household Reach & Frequency]：**&#x200B;使用此报表可根据IP地址而不是设备/Cookie级别，在家庭级别查看跨广告格式的单个维度的展示次数、覆盖范围和频率。 利用这些见解优化您的媒体组合、提高性能并发现增量访问的机会。 有关详细信息，请参阅[关于自定义报告的常见问题解答](/help/dsp/reports/faq-reports.md)。 数据不可用于以通用ID为目标的投放位置。

  * **[!UICONTROL Margin]：**&#x200B;使用此报表按促销活动或投放位置查看利润、利润和其他关键支出指标。 数据不可用于以通用ID为目标的投放位置。

  * **[!UICONTROL Path to Conversion]：**&#x200B;请使用此报告确定如何优化预算并根据表现最佳的广告交互序列对广告进行个性化设置。 报表会显示同一家庭中导致指定数据范围内每个选定转化量度的交互点序列。 报表在首次交互和转化之间使用指定的回顾时间段，并可包含一个维度：

    * [!UICONTROL Channel Assist Type]：显示以下营销渠道如何协助转换过程：[!UICONTROL Audio Impression]、[!UICONTROL CTV Impression]、[!UICONTROL Display Click]、[!UICONTROL Display Impression]、[!UICONTROL Native Click]、[!UICONTROL Native Impression]、[!UICONTROL Search Click]、[!UICONTROL Video Click]或[!UICONTROL Video Impression]。

    * [!UICONTROL Campaign ID]或[!UICONTROL Campaign Name]：显示哪些营销活动协助了转换过程。

    * [!UICONTROL Ad ID]或[!UICONTROL Ad Name]显示哪些DSP广告产生了转化。

    * [!UICONTROL Ad ID & Paid Keyword (SSC)]或[!UICONTROL Ad Name & Paid Keyword (SSC)]显示哪些Search、Social和Commerce关键字导致了转化。

    报表中的列包括“[!UICONTROL Event #1]”到“[!UICONTROL Event #10]”、“[!UICONTROL Path Length]”、“% \&lt;转化量度名称1\>”、“% \&lt;转化量度名称2\>”等。

    包括最近的10个交互点。 路径行按转化次数排序。

    若要将此报告与[!DNL Advanced Measurement Services]和Adobe Analytics创建的报告进行比较，请参阅[关于自定义报告的常见问题解答](/help/dsp/reports/faq-reports.md)。

  * **[!UICONTROL Path Length]：**&#x200B;使用此报表跟踪一段时间内转化所需的用户交互点数，以便您选择最佳广告频率。 此报表按路径长度（交互点）显示转化次数，例如用户仅有一个广告交互、两个广告交互等后发生的转化次数。 报表可以包含多个转化量度的数据，并在首次交互和转化之间使用指定的回顾时间段。 报表中的列包括“[!UICONTROL Path Length]”、“[!UICONTROL Number of] \&lt;转化量度名称1\>”、“% \&lt;转化量度名称1\>”、“\&lt;转化量度名称2\>”、“% \&lt;转化量度名称2\>”等。

    显示每个路径长度不超过10的数据；将路径长度大于10的数据分组在一起。

  * **[!UICONTROL Segment]：**&#x200B;使用此预填充模板按目标受众区段评估性能。 此报表包括区段名称、描述和键以及区段提供程序名称。 您可以包含转化量度和自定义目标数据，但不能包含频率或任何家庭级别的量度。

    >[!NOTE]
    >* 如果展示与多个区段匹配，则展示及其所有标准、支出和绩效指标都将被归因到每个匹配区段。 组合区段行的量度可能高于促销活动总计。
    >* 区段的转化量度和自定义目标数据在2019年8月2日之后可用。 区段的所有其他数据自2018年6月1日后开始可用。

  * **[!UICONTROL Site]：**&#x200B;默认情况下，包括按网站列出的标准量度、媒体净支出总额和可计费净支出总额。

  * **[!UICONTROL Time to Conversion]：**&#x200B;使用此报告可确定最佳的归因回顾时间范围，并识别转化时间较长的营销活动，这可能会受益于重新定位。 此报表按自上次交互（广告曝光或点击）到转化的时间长度（以天为单位）显示转化的次数。 报表可以包含多个转化量度的数据，并在首次交互和转化之间使用指定的回顾时间段。 报表中的列包括“[!UICONTROL Time Taken (in days)]”、“[!UICONTROL Number of] \&lt;转化量度名称1\>”、“% \&lt;转化量度名称1\>”、“\&lt;转化量度名称2\>”、“% \&lt;转化量度名称2\>”等。 需要超过回顾期间的转化将分组在一行中（例如，如果报表使用的回顾期间为30天，则所有需要超过30天的转化将分组在一行中，其中的“[!UICONTROL Time Taken (in days)]”值为“30+”）。

## 跨帐户报告 {#cross-account-reporting}

任何拥有多个DSP帐户的组织都可以根据需要选择在自定义报表中启用跨帐户数据。 例如，您可以授予帐户A访问帐户B数据的权限，并授予帐户B访问帐户C（但不访问帐户A）数据的权限。 要启用并配置此功能，请联系您的Adobe客户团队。

为您的组织启用该功能后，您就可以按帐户[筛选](report-settings.md)以下任何报表类型： [!UICONTROL Custom]、[!UICONTROL Site]、[!UICONTROL Segment]、[!UICONTROL Geo]、[!UICONTROL Device]、[!UICONTROL Frequency (by Impression)]和[!UICONTROL Conversion]。

位于[!UICONTROL Settings] > [!UICONTROL Account]的帐户设置表示a)其数据可用于您的帐户的其他帐户，以及b)可以访问您帐户数据的其他帐户。

## [!UICONTROL Custom Reports]视图

[!UICONTROL Reports] > [!UICONTROL Custom Reports]列出了您的现有报告，包括已生成的报告、计划将来生成的报告以及失败的报告。 “[!UICONTROL Report Run]”列显示从2024年8月22日开始触发报告的日期。 默认情况下，将列出用户创建的所有未存档报表，最新的报表位于顶部。 您可以按状态（报表是定期还是单次）、报表类型、目标类型和报表创建者进一步筛选列表。

您可以创建新自定义报告，编辑现有报告或复制它们以创建新报告，立即运行报告，下载过去四个月的任何报告实例和删除报告。

## 报表状态 {#custom-report-status}

* **[!UICONTROL Yet to start]：**&#x200B;报告从未运行。

* **[!UICONTROL Report generating]：**&#x200B;当前正在创建报告。

* **[!UICONTROL Ready to download]：** （仅定期报告）报告的一个或多个实例可供下载，并且已计划多个报告实例。

* **[!UICONTROL Failed]：**&#x200B;报告作业失败。 要了解报表行的单个报表实例失败的原因，请单击[!UICONTROL Download]旁边的![向下箭头](/help/dsp/assets/chevron-down.png "向下箭头")。 失败的报表作业指示有错误图标(![错误指示器](/help/dsp/assets/indicator-critical.png "错误指示器"))。 将光标悬停在错误图标上可查看错误说明。

* **[!UICONTROL Completed]：**&#x200B;对于非周期性报表，报表已完成。 对于定期报表，已完成所有报表实例。 您可以下载过去四个月内完成的所有报表。

* **[!UICONTROL Archived]：**&#x200B;报告已存档，无法运行。 当报表生成多次失败，则会设置此状态。 目前，您无法从用户界面设置此状态。

>[!MORELIKETHIS]
>
>* [创建自定义报告](/help/dsp/reports/report-create.md)
>* [下载自定义报告](/help/dsp/reports/report-download.md)
>* [自定义报表设置](/help/dsp/reports/report-settings.md)
>* 有关自定义报告的[常见问题解答](/help/dsp/reports/faq-reports.md)
>* [促销活动管理视图中的性能报告类型](/help/dsp/campaign-management/reports/campaign-reports-about.md)
>* [可用的报表列](/help/dsp/reports/report-columns.md)
>* [关于报告目标](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [在Google Data Studio中使用自定义报表数据](/help/dsp/reports/report-google-data-studio.md)
