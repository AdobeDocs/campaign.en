---
product: campaign
title: Advanced parameters
description: Advanced parameters
feature: Workflows, Data Management
role: User, Admin
version: Campaign v8, Campaign Classic v7
exl-id: aafd977e-c8af-426b-904c-8388c9d8e595
TQID: 'https://experienceleague.adobe.com/ayYWipGQV7JpZMC1751hJD9Vj47UYT89zplV1pl-3Uo'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
---
# Advanced parameters{#advanced-parameters}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use the Advanced tab to control execution, set a warning for when the task takes too long without impacting workflow operation, and define the action to carry out when the activity has errors.

>[!ENDSHADEBOX]

The properties screen of an activity has an **[!UICONTROL Advanced]** tab that lets you define a behavior in case of errors, the execution period for the activity; and lets you enter an initialization script. There are two versions of this tab:

* a simplified version (for **[!UICONTROL Start]** and **[!UICONTROL End]** activities for instance)

  ![Simplified Advanced tab of a Start activity with Name, Image, Initialization script and Comment fields.](assets/wf-advanced-basic.png)

* a more detailed version (for the **[!UICONTROL Query]** activity, for instance)

  ![Detailed Advanced tab of a Query activity with Execution, Affinity, Behavior, Time zone and error management fields.](assets/wf-advanced-full.png)

The fields to be entered in the **[!UICONTROL Advanced]** tab are detailed in the following sections.

## Name {#name}

This field contains the internal name of the activity.

## Image {#image}

This field lets you change the image linked to an activity. For more on this, refer to [Change activity images](change-activity-images.md).

## Execution {#execution}

This field lets you define the action to be carried out when the task is triggered. There are three possible options:

These options are generally selected in the cart by right-clicking the activity.

* **[!UICONTROL Normal]**: the activity is executed as usual.
* **[!UICONTROL Do not activate]**: this task and all the following tasks (in the same branch) are not executed. 
* **[!UICONTROL Activate but do not execute]**: this task and all the following tasks (in the same branch) are automatically stopped. This can be useful if you want to be there when the task is started. To execute the task manually, right-click the activity and select **[!UICONTROL Normal execution]**.

## Affinity {#affinity}

You can choose to force the execution of a workflow or workflow activity on a specific machine. To do this, you must define one or more propensities at the level of the workflow or the concerned activity.


## Max. execution period {#max--execution-period}

This field lets you set a warning for when the task takes too long. It won't impact workflow operation. If the task isn't finished by the time the **[!UICONTROL Max. execution period]** is over, the **[!UICONTROL Instance monitoring]** page will show a warning for this workflow. This page is accessed via the **[!UICONTROL Monitoring]** tab of the home page.

## Behavior {#behavior}

This field lets you define the behavior to be applied for using asynchronous tasks. There are two possible options:

* **[!UICONTROL Several tasks authorized]**: several tasks can be executed at once, even if the first one isn't finished. 
* **[!UICONTROL The current task has priority]**: tasks in progress take priority. As long as a task is in progress, no other task will be executed.

## Time zone {#time-zone}

This field lets you select the time zone of the activity. For more on this: [Manage time zones](managing-time-zones.md).

## In case of errors {#in-case-of-errors}

This field lets you define the action to be carried out when the activity has errors. There are two possible options:

* **[!UICONTROL Suspend the process]**: the workflow is stopped automatically. Its status changes to **[!UICONTROL Failed]**. Once the problem is solved, re-start the workflow.
* **[!UICONTROL Ignore]**: this task and all the following tasks (in the same branch) aren't executed. This can be useful for recurring tasks. If the branch has a scheduler placed upstream, it will start as usual on the next execution date.
* **[!UICONTROL Abort on error]**: the workflow is stopped automatically and cannot be restarted. Its status changes to **[!UICONTROL Failed]**. 

## Initialization script {#initialization-script}

This field lets you initialize variables or modify activity properties. For more on this, refer to: [JavaScript scripts and templates](javascript-scripts-and-templates.md).

## Comment {#comment}

The **[!UICONTROL Comment]** field is a free field that lets you add a description.
