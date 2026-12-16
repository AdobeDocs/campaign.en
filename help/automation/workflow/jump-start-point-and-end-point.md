---
product: campaign
title: Jump (start point and end point)
description: Jump (start point and end point)
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: b96ebf8c-9846-44c3-bd9b-9d617e389b1c
TQID: 'https://experienceleague.adobe.com/-EMtfOTZ2xklfuPoQ9ORXe8YVOFTxYF197vrw3zT4D4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Jump (start point and end point){#jump-start-point-and-end-point}

>[!BEGINSHADEBOX]

**On this page:** Learn how to pair start point and end point jumps and identify them by number so that you can improve the readability of a complex diagram, particularly one with crossing transitions.

>[!ENDSHADEBOX]

 **[!UICONTROL Jump]** -type graphical objects are used to improve the readability of a complex diagram, particularly one with crossing transitions.

Jumps are transitions without arrows.

They go from one activity to another, as in the following example:

![Workflow where start point jumps replace long transitions to two end point jumps feeding a Union and a Deduplication.](assets/s_user_segmentation_jump_sample.png)

For each "start point"-type transition, an "end point"-type transition must be positioned.

You can insert several start point and end point jumps in the same workflow. They are identified by a number that must be entered in the parameters:

![Jump (start point) activity with the Label field and the Jump number field set to 1.](assets/s_user_segmentation_jump_in.png)

To improve the readability of the diagram, you can change the image associated with jumps to display the related number. See [Change activity images](change-activity-images.md).
