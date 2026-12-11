---
title: 关于自定义报表的常见问题解答
description: 详细了解自定义报表，包括家庭报表和转化路径分析报表。
exl-id: 3ffd178e-de41-4663-b85f-bd8ce3eb0dad
TQID: https://experienceleague.adobe.com/3AN4vKu3BF-c4jwMusI402Z7lTLY0Nf30uwLZWBUE1E
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 0%
---
# 关于自定义报表的常见问题解答

## [!DNL Google Sheets]目标已连接到[!DNL Google Data Studio]

### DSP是否直接连接到[!DNL Google Data Studio]？

不适用。 DSP使用[!DNL Google Sheets]目标向[!DNL Google Sheets]交付自定义报表数据。 您可以使用电子表格的原生[!DNL Google Sheets]连接器将其连接到[!DNL Google Data Studio]。 请参阅“[在Google Data Studio中使用自定义报表数据](report-google-data-studio.md)”。

### 新的DSP报表是否会立即刷新我的仪表板？

DSP报表交付和[!DNL Google Data Studio]数据新鲜度是分开的。 检查电子表格中的最新数据和[!DNL Google Data Studio]中数据源的刷新设置。

### 能否使用其他来源的数据扩充报表数据？

是的。 使用专用工作表进行DSP交付，并将扩充数据和公式保留在单独的工作表中。 请勿将不同的报表配置为写入同一交货工作表。

## 转化报表

### [!UICONTROL Conversion]报告与[!UICONTROL DSP Self-Attributed Conversions]报告有何不同？

两个报表使用相同的维度、量度和归因模型，包括点进和浏览划分。

在大多数报表中（包括[!UICONTROL Conversion]报表），某个转化将计入转化前的最后一次点击。 当客户在转化前看到DSP广告后单击搜索广告时，该DSP曝光度通常不会出现在转化数字中。

但是，[!UICONTROL DSP Self-Attributed Conversions]报表将转化连接回之前的DSP展示次数和点击次数，以便您了解DSP对历程的更广泛贡献。 将此报表视为DSP贡献的补充视图，而不是对[!UICONTROL Conversion]报表的更正。 它对于同时使用Advertising DSP和Advertising Search、Social和Commerce的广告商最有用。

由于这两个报表使用不同的方法将转化连接到广告，因此其量度总数不匹配。 这是正常现象，而非差异。

## 家庭报表

### [!UICONTROL Household Reach & Frequency]报告

#### [!UICONTROL Household Reach & Frequency]报告与其他自定义报告有何不同？

[!UICONTROL Household Reach & Frequency]报表根据IP地址在家庭级别跨各种维度测量访问范围、展示次数和频率。 其他自定义报表在设备或Cookie级别生成。

例如，即使一个展示次数提供给一个家庭中的三个设备，独特访问家庭数量度仍为1。

##### 支持的维度

[!UICONTROL Household Reach & Frequency]报表支持[以下维度](/help/dsp/reports/report-columns.md)：“[!UICONTROL Campaign]”、“[!UICONTROL Package]”、“[!UICONTROL Placement]”、“[!UICONTROL Site/Apps]”（不提供对重叠量度的访问权限）、“[!UICONTROL Media Type]”、“[!UICONTROL Feed Type]”、“[!UICONTROL Device]”、“[!UICONTROL Publisher]”、“[!UICONTROL Audience]”、“[!UICONTROL Creative Length]”和用户创建的投放位置“[!UICONTROL Tags]”。 |

##### 支持的指标

[可用量度](/help/dsp/reports/report-columns.md)包括：

* 重叠量度： [!UICONTROL Frequency Overlap]、[!UICONTROL Measurable Impressions (Overlap)]和[!UICONTROL Unique Household (Overlap)]。

  重叠量度是仅针对报告的维度或维度组合出现的值，而不针对其他维度出现的值。<!-- For example, it might show the ?? -->

* 非重叠量度： [!UICONTROL Frequency]、[!UICONTROL Incremental Household Reached]、[!UICONTROL % Incremental Household Reached]、[!UICONTROL Impressions]、[!UICONTROL Measurable Impressions]和[!UICONTROL Unique Household Reached]

不支持转化量度和自定义目标。

#### 重叠量度与非重叠量度之间有何区别？

下图显示了三个营销活动（A、B和C）的三个量度(已实现的独特家庭、已实现的增量家庭和已实现的增量家庭（重叠）)。

![家庭重叠量度的图示](/help/dsp/assets/household-overlap-metrics-illustration.png "家庭重叠量度的图示")

* 独特家庭访问量（总计）提供每个营销活动访问的独特家庭或每个圆的总面积。 在图中，A到达的唯一家庭=A + (A+B) + (A+C) +(A+B+C)到达的递增家庭

* Incremental Household Accessed是仅通过营销活动访问的独特家庭。 在图中，A、B、C到达的增量家庭是A、B、C分别到达的增量家庭。

* Incremental Household (Overlap)是活动或活动组合访问的唯一家庭。 在图中，A、C所实现的增量家庭为A+C。

#### 工作流

按照正常步骤[创建自定义报告](report-create.md)。

[!UICONTROL Household Reach & Frequency]报表只能包含一个维度。 它还可以包括a)按任何维度（网站/应用程序除外）列出的重叠量度，或b)非重叠量度，但不能同时包括两者。

#### [!UICONTROL Household Reach & Frequency]报表有哪些限制？

具有重叠量度的报表输出交叉点，最多三个值。 例如，如果对10个投放位置使用量度[!UICONTROL Unique Household (Overlap)]，则可以查看由单个投放位置到达的唯一家庭、由任意两个投放位置组合到达的共同家庭，以及由任意三个投放位置组合到达的共同家庭。 你看不到有四个或更多安置点的普通家庭。

对于营销活动、资源包或投放位置以外的维度，报表在每个维度中最多支持10个值。 例如，要为[!UICONTROL Audience]维度生成[!UICONTROL Unique Household Reached]报告，唯一受众的数量应少于或等于10。 如果包含10个以上的独特受众，则会生成空白报表。

#### 为什么我的[!UICONTROL Custom]报表与[!UICONTROL Household Reach & Frequency]报表之间的频度和唯一范围值不同？

[!UICONTROL Household]报表中的这些量度使用IP地址的实际计数进行计算，而[!UICONTROL Custom]报表中的量度使用使用使用模型计算的预计数量。 但是，差异应小于10%。

#### 如何为[!UICONTROL Placement Tags]维度配置报表？

若要创建投放位置的标记，请[打开投放位置设置](/help/dsp/campaign-management/placements/placement-edit.md)，然后在[[!UICONTROL Placement Tags]字段](/help/dsp/campaign-management/placements/placement-settings.md)中输入值。

当投放位置包含多个标记时，报表会将整个字符串视为一个标记。 对于每个唯一字符串，报表都包含一行。

### [!UICONTROL Household Conversions]报告

#### [!UICONTROL Household Conversions]报表支持哪些归因方法？

支持两种类型的归因方法：

* [!UICONTROL Unique]：计算维度值（如设备或投放位置）在转化路径上的次数。

* [!UICONTROL Multi-Touch Attribution (MTA)]：根据维度值（如设备或投放位置）在转换路径上的出现频率分配每次转换的点数。 例如，如果在转化前总共有10次展示，其中8次在CTV上，2次在移动设备上，则80%的点数(0.8)将授予CTV屏幕，0.2次授予Mobile。

#### 在Adobe Analytics中，家庭转化报表与CTV浏览转化报表有何不同？

* 在[!DNL Analytics]中，[!DNL CTV View-Through Conversion]报告显示转化之前CTV展示为最后一个接触点的转化次数。 相反，DSP [!UICONTROL Household Conversions]报表显示在转化之前定义的回顾时间范围内随时接触CTV展示的唯一家庭数量。

* 在[!DNL Analytics]中，归因逻辑将转化专门分配给Adobe Advertising中的最后一个接触点。 相比之下，DSP [!UICONTROL Household Conversions]报表支持其他归因模型&#x200B;*[!UICONTROL Unique]*&#x200B;和&#x200B;*[!UICONTROL Multi-Touch Attribution (MTA)]*。

* [!DNL Analytics]报表数据对于按营销渠道、网站参与量度等进行分析，尤其有用。 DSP [!UICONTROL Household Conversions]报表允许将转化数据拆分为各种维度（如媒体类型和发布者），以提供更细粒度的洞察。

### [!UICONTROL Household Reach & Frequency]和[!UICONTROL Household Conversions]报告与来自[!DNL Advanced Measurement Services]的数据

对于基于家庭的覆盖范围和频率或转化率的高级报告，[[!DNL Strategic Advertising Consulting] 团队](/help/dsp/introduction/advanced-measurement-services.md)可以提供高度可自定义的报告以及整体战略建议。 有关[!DNL Advanced Measurement Services]的详细信息，请与您的Adobe客户团队联系。

#### 如果我已经使用[!DNL Advanced Measurement Services]，为什么要使用[!UICONTROL Household Reach & Frequency]和[!UICONTROL Household Conversions]报告？

[!UICONTROL Household Reach & Frequency]和[!UICONTROL Household Conversions]报告使客户端能够分别实时自主提取家庭级访问范围、频率和转化量度。

#### 我可以同时使用[!UICONTROL Household Reach & Frequency]、[!UICONTROL Household Conversions]报告和[!DNL Advanced Measurement Services]吗？

理想的用例是同时使用[!UICONTROL Household]报表和[!DNL Advanced Measurement Services]报表和咨询服务。 将[!UICONTROL Household]报表视为事务型报表，旨在告知日常优化；将[!DNL Advanced Measurement Services]视为更具战略性的报表，旨在告知与总体业务目标相关的全面学习情况和收获。

## 转化路径分析报表

### 与[!DNL Advanced Measurement Services]和Adobe Analytics Analysis Workspace创建的报告相比，[!UICONTROL Path to Conversion]报告如何？

| | [!UICONTROL Path to Conversion]报告 | 高级测量服务对搜索报表的光晕影响 | Analysis Workspace中的报表 |
| --- | --- | --- |---|
| 客户价值 | 生成自助自定义报表，以了解广告历程的哪些路径导致了更多转化，从而促进优化 | 了解联网电视(CTV)策略对搜索点击量的影响 | 了解您的Adobe Advertising整体投资以及其他营销渠道对搜索点击量的影响 |
| 家庭级别 | 是 | 是 | 否 |
| 是否支持CTV？ | 是 | 是 | 是 |
| 归因方法 | 最近联系事件（展示或点击）必须在回顾窗口内。 | 独特 | 最近联系 |
| | 转化路径会考虑距上次接触事件超过30天的交互点。 | （CTV将获得点数，无论用户的单击路径中出现CTV暴露的位置） | （如果印象是回顾时间范围中的最后一个事件，并且在CTV曝光之前或之后没有来自其他格式的付费点击，则CTV获得点击） |
| 报告级别 | 粒度 | 粒度 | 广泛 |
| | （渠道类型、Creative/广告、关键字、路径、长度、转化时间） | (CTV Strategy， CTV App/Publisher) | （Adobe Advertising和其他营销渠道） |
| 营销渠道 | DSP +搜索（来自搜索、社交和Commerce） | DSP +搜索（来自搜索、社交和Commerce） | Adobe Advertising未通过EF ID跟踪的营销渠道（例如免费搜索、免费社交、电子邮件和附属活动） |
| 支持的转化量度 | 使用Adobe Advertising事件像素(AMO ID)和Adobe Analytics跟踪跟踪的指标 | 点击次数（无转化） | 使用Adobe Analytics跟踪跟踪的指标 |

有关高级测量服务对搜索报表的光晕影响的详细信息，请参阅“[高级测量解决方案](/help/dsp/introduction/advanced-measurement-services.md)”。

>[!MORELIKETHIS]
>
>* [关于自定义报告](/help/dsp/reports/report-about.md)
>* [创建自定义报告](/help/dsp/reports/report-create.md)
>* [编辑自定义报告](/help/dsp/reports/report-edit.md)
>* [自定义报表设置](/help/dsp/reports/report-settings.md)
>* [可用的报表列](/help/dsp/reports/report-columns.md)
