---
product: campaign
title: Build a workflow
description: Learn how to build a workflow
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: a6003fdb-1035-4b80-8831-73f30a0b4fb2
TQID: https://experienceleague.adobe.com/EzHUErLy7-OcfF0lxH4UHXm1N1HYGt6kP9Io1LIyJi4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Build a workflow {#build-a-workflow}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create a workflow, add and link activities, configure activities with comments, and duplicate workflows to avoid the conflicts and errors that copying and pasting activities across workflows could lead to.

>[!ENDSHADEBOX]

## Create a new workflow {#create-a-new-workflow}

Workflow creation flow depends on the type of workflows. You can:

* Create [Targeting workflows](#targeting-workflows) from  the **[!UICONTROL Profiles and Targets]** > **[!UICONTROL Jobs]** > **[!UICONTROL Targeting workflows]** node of the Explorer or from the **[!UICONTROL Profiles and Targets]** tab of the home page, via the **[!UICONTROL Targeting workflows]** sub-tab.

  ![Targeting workflows list on the Profiles and targets tab with the Create button highlighted](assets/create-targeting-wf.png)

* Create [Campaign workflows](#campaign-workflows) from the **[!UICONTROL Targeting and workflows]** tab of a campaign

* Create [Technical workflows](#technical-workflows) from  the **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** node of the Explorer. Best practice is to create a specific workflow folder to save your technical workflows.

Click the **[!UICONTROL New]** button located above the list of workflows.

![Targeting workflows list with the New button highlighted above the list](assets/create_a_wf_icon.png)

Enter a label and click **[!UICONTROL Save]**.

## Add and link activities {#add-and-link-activities}

You must now define the various activities and link them together in the diagram. At this stage of the configuration, we can see the diagram label and the workflow status (Editing in progress). The lower section of the window is used for editing the diagram only. It contains a toolbar, a palette of activities (on the left) and the diagram itself (on the right).

![Workflow editor with label, Being edited status, toolbar, activity palette and empty diagram area](assets/new-workflow-2.png)

>[!NOTE]
>
>If the palette is not shown, click the first button on the workflow toolbar to display it.

Activities are grouped by category in the different tabs of the palette. Available tabs and activities can vary depending on the workflow type (technical, targeting or campaign workflow).

* The first tab contains targeting and data manipulation activities. These activities are detailed in [Targeting activities](targeting-activities.md).
* The second tab contains the scheduling activities, which are mainly used for coordinating other activities. These activities are detailed in [Flow control activities](flow-control-activities.md).
* The third tab contains tools and actions that can be used in the workflow. These activities are detailed in [Action activities](action-activities.md).
* The fourth tab contains activities that depend on a given event, such as the receipt of an email or the arrival of a file on a server. These activities are detailed in [Event activities](event-activities.md).

To create the diagram

1. Add an activity by selecting it in the palette and by moving it to the diagram using a drag-and-drop operation.

   Add a **Start** activity and then a **Delivery** activity on the diagram.

   ![Diagram with a Start activity and a Delivery activity being dropped onto it](assets/new-workflow-3.png)

1. Link the activities together by dragging the **Start** activity transition and dropping it on to the **Delivery** activity.

   ![Start activity linked by a transition to the Delivery activity](assets/new-workflow-4.png)

   You can automatically link an activity to the previous one by placing the new activity at the end of the transition.

1. Add the activities you need and link them together as shown in the diagram below.

   ![Workflow diagram linking Start, Delivery, Approval, Delivery control and End with Yes and No transitions](assets/new-workflow-5.png)

>[!CAUTION]
>
>You can copy and paste activities within a same workflow. However, we do not recommend to copy paste activities across different workflows. Some settings attached to activities like Deliveries and Scheduler could lead to conflicts and errors while executing the destination workflow. Instead, we recommended you to  **Duplicate** workflows. For more information, see [Duplicate workflows](#duplicate-workflows).

You can change the display and layout of the chart using the following elements:

* **Use the toolbar**

  The diagram editing toolbar gives you access to the layout and execution functions of the workflow.

  ![Diagram editing toolbar highlighted above a workflow with queries, union, deduplication, split and deliveries](assets/wf-toolbar.png)

  This lets you adapt the layout of the editing tool: display of the palette and the overview, size and alignment of graphical objects.

  ![Toolbar groups: Display and layout, Tracking and Execution, plus the Properties button](assets/s_user_segmentation_toolbar.png)

  Icons related to progress and logs display are detailed in these sections:
  
    * [Display progress](monitor-workflow-execution.md#displaying-progress)
    * [Display logs](monitor-workflow-execution.md#displaying-logs)

* **Object alignment**

  To align icons, select them and click the **[!UICONTROL Align vertically]** or **[!UICONTROL Align horizontally]** icon.

  Use the **CTRL** key to select several scattered activities or to deselect one or more activities. Click on the diagram background to deselect everything.

* **Image management**

  You can customize the background image of the diagram as well as those related to the various activities. Refer to [Change activity images](change-activity-images.md).

## Configure activities {#configure-activities}

Double-click an activity to configure it or right-click and select **[!UICONTROL Open...]**.

>[!NOTE]
>
>Campaign workflow activities are detailed in [About workflow activities](activities.md).

The first tab contains the basic configuration. The **[!UICONTROL Advanced]** tab contains the additional parameters, which are used particularly for defining behavior when an error is encountered, specifying the execution duration for an activity, and for entering an initialization script.

For a better understanding of the activities and to improve workflow legibility, you can enter comments in the activities.

![Query activity Advanced tab with a comment entered in the Comment field](assets/example1-comment.png)

These comments are displayed automatically when operators scroll over the activity.

![Comment text displayed in a tooltip when the pointer is over the Split activity in the diagram](assets/example2-comment.png)


## Workflow templates {#workflow-templates}

Workflow templates contain the overall configuration of properties and possibly a range of activities concatenated within a diagram. This configuration can be reused for creating new workflows containing a certain number of pre-configured elements

You can create new workflow templates based on existing templates or change a workflow into a template directly.

Workflow templates are stored in the **[!UICONTROL Resources > Templates > Workflow templates]** node of the Explorer.

In addition to the usual workflow properties, the template properties allow you to specify the execution file for workflows created based on this template.

![Workflow properties General tab with the Execution folder selector open on the Workflows folder](assets/wf-template-properties.png)

## Duplicate workflows {#duplicate-workflows}

You can duplicate different types of workflows. Once duplicated, modifications of the workflow are not carried over to the copy of the workflow.

Adobe recommends to duplicate a workflow rather than performing a copy/paste of activities. When an activity is copied, all its settings is kept. For channel activities, the delivery object associated to the activity is also copied, which can lead to major issues.

1. Right-click on a workflow.
1. Click **Duplicate**.

     ![Workflows list with the right-click menu open and the Duplicate option highlighted](assets/duplicate-workflows.png)

1. In the workflow window, change the workflow label.
1. Click **Save**.

