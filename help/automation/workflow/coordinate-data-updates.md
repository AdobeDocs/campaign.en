---
product: campaign
title: Coordinate data updates
description: Coordinate data updates
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9faf7ee7-07c1-415b-b234-a945994792c7
TQID: 'https://experienceleague.adobe.com/DmafsXGIr-CWPruj9mDR-XmcnWHeMk75-Sm-70-aCk4'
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
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
---
# Coordinate data updates{#coordinating-data-updates}

>[!BEGINSHADEBOX]

**On this page:** Learn how to build a workflow with a Scheduler, a Test activity, and an instance variable so that you can check that the update process has ended before executing another update operation.

>[!ENDSHADEBOX]

This use case details the creation of a workflow which lets you manage concomitant updates when using several executions of a workflow.

The aim is to check that the update process has ended before executing another update operation. To do this, we will set up an instance variable, and let the workflow test if the instance is running to decide whether or not to continue the execution of the workflow and perform the update.

![Workflow: Scheduler, Is running? test ending at End on Yes, or Query, Update data and End 2 on No.](assets/uc_dataupdate_wkf.png)

This workflow is made up of:

* a **Scheduler** activity, that executes the workflow on a specific frequency.
* a **Test** activity that checks if the workflow is already executing.
* **Query** and **Update data** activities in case the workflow is not already executing, followed by an **End** activity that reinitializes the workflow instance variable to false.
* An **End** activity if the workflow is already executing.

To build the workflow, follow the steps below:

1. Add a **Scheduler** activity, then configure its frequency according to your needs.
1. Add a **Test** activity to check if the workflow is already executing, then configure it as below.

   >[!NOTE]
   >
   >"isRunning" is the instance variable name we have chosen for this example. This is not a built-in variable.

   ![Is running? test activity with the Yes condition instance.vars.isRunning and the default branch labeled No.](assets/uc_dataupdate_test.png)

1. Add an **End** activity to the **No** fork. This way, nothing will be executed if the workflow is already executing.
1. Add the desired activities to the **Yes** fork. In our case, **Query** and **Update Data** activities.
1. Open the first activity, then add the **instance.vars.isRunning = true** command in the **[!UICONTROL Advanced]** tab. This way, the instance variable is set as running.

   ![Advanced tab of the Query activity with the initialization script instance.vars.isRunning = true.](assets/uc_dataupdate_query.png)

1. Add an **End** activity at the end of the **[!UICONTROL Yes]** fork, then add the **instance.vars.isRunning = false** command in the **[!UICONTROL Advanced]** tab.

   This way, no action will be executed as long the workflow is executing.

   ![Advanced tab of the End 2 activity with the initialization script instance.vars.isRunning = false.](assets/uc_dataupdate_end.png)

**Related topics:**

* [Prevent simultaneous multiple executions](monitor-workflow-execution.md#preventing-simultaneous-multiple-executions)
* [Update Data activity](update-data.md)
