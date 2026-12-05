---
title: 将创意捆绑包分配和取消分配给体验中的最终节点
description: 了解如何将创意分配给广告体验中的每个目标。
feature: Creative Experiences
exl-id: 5449a760-6ade-41c0-9cab-bd92026b150b
TQID: 'https://experienceleague.adobe.com/HqTq2fiJadk-QIBwYkOxC2N9sTMm29LIXRzSubPuv9M'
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
source-git-commit: e62c50e9c4086c66f28fce1885f1dde2e2ecee4c
workflow-type: tm+mt
source-wordcount: '460'
ht-degree: 0%
---
# 将创意捆绑包分配和取消分配给体验中的最终节点

*仅具有决策树定位的体验*

您可以将创意捆绑包分配给体验决策树中最低级别的目标节点。 对于尚未配置目标的体验，最低级别位于“全部”下。

对于标准广告体验，您只能分配标准创意包。 对于动态广告体验，只能分配动态创意包。

>[!NOTE]
>
>如果不向每个最终节点至少分配一个创意捆绑包，则在[保存体验](experience-create-targeting.md)时，可以选择为每个未分配的节点使用默认创意内容。 要发布体验，您必须分配捆绑包或为每个最终节点使用默认创意。

## 使用AI驱动编辑器(Beta) {#ai-editor}

当您[创建](experience-create-targeting.md#ai-editor)或[编辑](experience-edit-targeting.md#ai-editor)体验时，请使用画布控件：

1. 执行以下操作之一：

   * 对于没有捆绑包的最终节点，请单击&#x200B;**[!UICONTROL Assign Bundles]**。

   * 对于具有现有捆绑包的节点，在其创意叶节点上单击&#x200B;**[!UICONTROL ...]** > **[!UICONTROL Edit Bundles]**。

1. 在&#x200B;**[!UICONTROL Assign Bundles]**&#x200B;选项卡上，选中要分配的每个捆绑旁边的复选框，然后取消选中要取消分配的每个捆绑旁边的复选框。

   仅列出体验（标准或动态）的相关类型的包。

1. （可选）打开&#x200B;**[!UICONTROL Creative optimisation]**&#x200B;选项卡以[自定义循环和计划](experience-optimization-scheduling-targeting.md)。

1. 在对话框中单击&#x200B;**[!UICONTROL Save]**&#x200B;以更新工作树。

1. （可选） [自定义跟踪URL](experience-tracking-urls-targeting.md#ai-editor)。

1. 从树标头[保存体验](#save)以保留您的更改。

## 使用手动编辑器 {#manual-editor}

[在执行以下步骤之前，请打开手动编辑器](experience-edit-targeting.md#experience-open)。

1. 执行以下操作之一：

   * （没有创意的最终节点）在节点下，单击&#x200B;**[!UICONTROL Assign Bundles]**。

   * （具有现有创意的节点）将光标悬停在目标节点下方的创意包框上，然后单击&#x200B;**[!UICONTROL ...]** > **[!UICONTROL Edit Bundles]**。

1. Select要分配给目标节点的每个捆绑旁边的复选框，并取消选中要取消分配的每个捆绑旁边的复选框。

   仅列出体验（标准或动态）的相关捆绑类型的捆绑包。

1. 单击&#x200B;**[!UICONTROL Save]**。

1. （可选） [为分配的捆绑包自定义创意优化和计划](experience-optimization-scheduling-targeting.md)。

1. （可选） [自定义分配的包中创作的跟踪URL](experience-tracking-urls-targeting.md)。

## 保存体验 {#save}

以下步骤适用于两个编辑器。 仅保存捆绑包对话框不会保存或发布体验。

{{$include /help/_includes/experience-save.md}}

>[!MORELIKETHIS]
>
>* [保存并分配根据推荐生成的广告](experience-performance-based-recommendations.md#save-targeted)
>* [将目标节点添加到最终级别](experience-target-node-add-final.md)
>* [在节点之间插入目标节点](experience-target-node-add-inner.md)
>* [在节点之间添加同级目标节点](experience-target-node-add-sibling.md)
>* [将子节点和创意复制到同一级别的其他节点](experience-target-node-copy.md)
>* [使用决策树定位创建体验](experience-create-targeting.md)
>* [使用决策树定位编辑体验](experience-edit-targeting.md)
>* [目标体验设置](experience-settings-targeting.md)
>* [导出和实施实时体验的广告体验标记](experience-tag-export.md)
>* [查看体验的更改日志](/help/creative/experiences/experience-view-change-log.md)
