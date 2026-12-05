---
title: 基于性能的标准广告推荐
description: 在Adobe Advertising Creative中查看和下载基于性能的推荐，生成灵活的HTML5广告变体，并为体验分配新广告。
feature: Creative Experiences
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f89723691b6140a47782006518a8d49f1598ca09
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 0%
---
# 基于性能的标准广告推荐

*Beta功能*

**[!UICONTROL Recommendations]**&#x200B;功能提供了更改体验中使用的标准广告中的单个广告元素（如标题、CTA和背景图像）的建议。 查看推荐及其对关键绩效指标(KPI)的预计影响，然后使用[!UICONTROL Ad Variations Generator]为符合条件的灵活HTML5显示创意创建新变体。

“推荐”可帮助您确定要更改的广告内容。 它们不会自动更改现有广告或替换用于确定提供哪些广告的[创意轮换和优化设置](experience-about.md#ad-serving-and-optimization)。

>[!NOTE]
>
>预计影响是估计值，不能保证促销活动性能会有所改善。

## 可用性 {#availability}

必须为您的帐户启用&#x200B;**[!UICONTROL Recommendations]**&#x200B;功能。 **[!UICONTROL Recommendations]**&#x200B;列在&#x200B;**[!UICONTROL Experiences]**&#x200B;的卡片视图和表视图中均可供具有功能访问权限的用户使用，无论是否启用了&#x200B;**[!UICONTROL Metrics]**。

基于推荐的广告生成可用于灵活的HTML5显示创意。 对于具有决策树定位的体验，选定的捆绑包必须至少包含一个灵活的创意内容。 对于没有决策树定位的体验，选定的创意内容必须灵活。

当有推荐可用时，您可以查看其他标准创意的推荐，但无法为不包含灵活创意的选择打开基于推荐的生成器。 当前不支持动态广告推荐。

## 查看推荐 {#view-recommendations}

1. 在主菜单中，单击&#x200B;**[!UICONTROL Creative]** > **[!UICONTROL Experiences]**。

1. 在体验的&#x200B;**[!UICONTROL Recommendations]**&#x200B;列中，单击信息图标。

   此摘要显示推荐总数、**[!UICONTROL Addressed]**&#x200B;和&#x200B;**[!UICONTROL Open]**&#x200B;计数以及最多三个包含最开放推荐的包或创意内容。

1. 单击&#x200B;**[!UICONTROL View all recommendations]**。

   推荐视图打开，其中选择了&#x200B;**[!UICONTROL Overall]**&#x200B;选项卡。 该可视化图表显示摘要计数和预计的KPI影响，然后是按照体验结构组织的推荐：

   * **具有决策树定位的体验：**&#x200B;每个&#x200B;**[!UICONTROL Target]**&#x200B;组都表示一个定位分支并包含其创意捆绑包的行。

   * **没有决策树定位的体验：**&#x200B;每个&#x200B;**[!UICONTROL Tag]**&#x200B;组代表一个广告标记并包含其创意的行。

1. 展开捆绑包或创意行以查看其推荐。

   每一行包括推荐计数和性能量度，如展示次数、点击次数、CTR、点进和显示到达转化。 建议包括建议的更改和预计的提升，当受影响的创意内容具有不同影响值时，这两个值可能会显示为一个范围。

1. （可选）单击截断的推荐旁边的&#x200B;**[!UICONTROL Show more]**&#x200B;以读取全文。 单击&#x200B;**[!UICONTROL Show less]**&#x200B;以将其折叠。

>[!NOTE]
>
>当体验没有打开的推荐时，**[!UICONTROL View all recommendations]**&#x200B;被禁用。 本摘要说明各项建议目前是否不可用，或所有建议是否已得到处理。

## 下载推荐 {#download-recommendations}

1. [打开推荐视图](#view-recommendations)。

1. 执行以下操作之一：

   * 要在整个体验中下载推荐，请单击标题中的&#x200B;**[!UICONTROL Download]**。

   * 要下载一个定位分支或广告标记的建议，请单击该组的下载图标。

   推荐将下载为CSV文件。

## 从推荐生成广告变体 {#generate-variations}

### 打开生成器 {#open-generator}

1. [打开推荐视图](#view-recommendations)。

1. 在适用的包或创意内容旁边，单击&#x200B;**[!UICONTROL Apply Recommendations]**。

   [!UICONTROL Ad Variations Generator]打开，其中包含源创意上下文。 对于具有决策树定位的体验，会话的范围是选定的定位分支和包。 对于没有决策树定位的体验，其范围限定于选定的广告标记和创意。

   >[!NOTE]
   >
   >如果禁用&#x200B;**[!UICONTROL Apply Recommendations]**，请将光标悬停在按钮上以查看原因。 选择可能不包含灵活的创造性，或者打开生成器所需的定位详细信息可能不可用。 仅暂停的捆绑包不会阻止您生成变体。

### Select和应用推荐 {#apply-recommendations}

1. 在&#x200B;**[!UICONTROL AI Assistant]**&#x200B;面板中，单击&#x200B;**[!UICONTROL Show me all the recommendations]**，或在聊天字段中输入请求。

   您还可以单击&#x200B;**[!UICONTROL Show me recommendations for specific creative]**&#x200B;以开始单个创意内容的请求。

1. 查看建议核对清单。 每个建议会显示广告元素、建议的更改、KPI影响以及受影响的大小。 非英语变体包括语言。

   标记为&#x200B;**[!UICONTROL Out of scope]**&#x200B;的推荐可见，但无法选择。

1. 查看选定的复选框，然后取消选择任何您不希望应用的推荐。 默认情况下，将选择新清单中的范围内建议。

1. 单击&#x200B;**[!UICONTROL Apply selected]**。

   所选推荐被发送到AI助手以生成广告变体。 查看画布上生成的概念和变体。

1. （可选）通过在聊天中发送跟进请求来优化结果。 要引用特定概念或变体，请使用其&#x200B;**[!UICONTROL Add to chat]**&#x200B;操作。

   有关常规画布和编辑控件，请参阅[在Creative Studio中管理标准广告](/help/creative/creative-studio/creative-studio-manage-standard-ads.md#generate-standard-ads)。 在基于推荐的会话中，您可以删除概念，但&#x200B;**[!UICONTROL Delete]**&#x200B;操作不可用于各个变体。 保存方式也不同，如下所述。

### 提供反馈或恢复建议 {#recommendation-feedback}

* 要将推荐标记为有帮助，请将光标悬停在推荐上，然后单击缩览图按钮。 这记录反馈；它不会生成或激活广告。

* 要隐藏推荐，请将光标悬停在推荐上，然后单击向下缩略图按钮。 该请求将发送到AI助手。

* 如果核对清单显示隐藏的建议和&#x200B;**[!UICONTROL Restore selected]**&#x200B;操作，可以选择选择要还原的建议并单击&#x200B;**[!UICONTROL Restore selected]**。

应用推荐或发送另一条聊天消息后，以前的核对清单将变为只读。 使用当前清单选择推荐。

## 保存并分配生成的广告 {#save-and-assign}

>[!IMPORTANT]
>
>保存生成的广告会在创意库中创建新创意。 它不会自动将新创意或捆绑包分配给体验。 在体验中使用新广告之前，完成以下适用的分配和优化步骤。

### 使用决策树定位的体验 {#save-targeted}

1. 如果您对生成的概念感到满意，请单击标题中的&#x200B;**[!UICONTROL Save Standard Ads]**。

1. 在&#x200B;**[!UICONTROL Save Standard Ads]**&#x200B;对话框中：

   * 查看&#x200B;**[!UICONTROL Advertiser]**&#x200B;和&#x200B;**[!UICONTROL Creative Library]**。 它们从源上下文中预填充，不可编辑。

   * Select要保存的概念，并取消选择您不希望保存的任何概念。

   * 对于每个选定的概念，查看或更改新创意所附加到的&#x200B;**[!UICONTROL Bundle name]**。 名称使用源包名称，后跟`-recommendations-`和计数器预填充。 每个选定的概念将保存到其命名捆绑包中。

   * 查看或更改每个变量的&#x200B;**[!UICONTROL Name]**、**[!UICONTROL Language]**&#x200B;和点进URL。

1. 单击&#x200B;**[!UICONTROL Save Standard Ads]**。

   创意和捆绑包将保存到源创意库，然后您返回到原始体验。 对于已发布的实时决策树，将打开分支的捆绑包分配和优化对话框。

1. 如果分支的捆绑包分配和优化对话框打开：

   1. 在&#x200B;**[!UICONTROL Assign Bundles]**&#x200B;选项卡上，选中要分配的每个新包旁边的复选框。

   1. （可选）在&#x200B;**[!UICONTROL Creative optimisation]**&#x200B;选项卡上，查看或更改[轮换和计划设置](experience-optimization-scheduling-targeting.md#rotation-settings)。

   1. 单击&#x200B;**[!UICONTROL Save]**&#x200B;以保存分支更改。

   如果该对话框未打开，则[编辑体验](experience-edit-targeting.md)到[分配包](experience-assign-creative-bundles.md)和[配置优化和计划](experience-optimization-scheduling-targeting.md)。 对于您使用的编辑器，请按照适用的保存和发布步骤操作。

### 没有决策树定位的体验 {#save-nontargeted}

1. 如果您对生成的概念感到满意，请单击标题中的&#x200B;**[!UICONTROL Save Standard Ads]**。

1. 在&#x200B;**[!UICONTROL Save Standard Ads]**&#x200B;对话框中：

   * 查看&#x200B;**[!UICONTROL Advertiser]**&#x200B;和&#x200B;**[!UICONTROL Creative Library]**。 它们从源上下文中预填充，不可编辑。

   * Select要保存的概念，并取消选择您不希望保存的任何概念。

   * 查看或更改每个变量的&#x200B;**[!UICONTROL Name]**、**[!UICONTROL Language]**&#x200B;和点进URL。

1. 单击&#x200B;**[!UICONTROL Save Standard Ads]**。

   保存新创意时，不会将附件捆绑到源创意库，并且您可以返回到原始广告标记。

1. [将新创意分配给广告标记](experience-tag-assign-creatives.md)，然后查看[创意优化和计划设置](experience-optimization-scheduling-no-targeting.md)。

>[!MORELIKETHIS]
>
>* [关于Advertising Creative中的体验](experience-about.md)
>* [在Creative Studio中管理标准广告](/help/creative/creative-studio/creative-studio-manage-standard-ads.md)
>* [生成灵活HTML5创意的变体](/help/creative/creative-libraries/creative-generate-variations.md)
>* [向最终节点分配和取消分配创意包](experience-assign-creative-bundles.md)
>* [将创意内容分配给无定位体验的广告标记](experience-tag-assign-creatives.md)
