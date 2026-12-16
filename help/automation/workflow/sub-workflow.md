---
product: campaign
title: Sub-workflow
description: Learn more about the Sub-workflow activity
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: c530fb4e-d21e-4059-88e1-77a8d33a7832
TQID: 'https://experienceleague.adobe.com/XS5rd13a3naqU6284JA3zTwHzZuNx1Efql-C-Ud-oV8'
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
---
# Sub-workflow{#sub-workflow}

>[!BEGINSHADEBOX]

**On this page:** Learn how to build a sub-workflow with Jump activities, call it from a primary workflow, and review what happens to it once run so that you can use complex workflows while using a simplified interface.

>[!ENDSHADEBOX]

The **[!UICONTROL Sub-workflow]** activity lets you trigger the execution of another workflow and recover the result. This activity lets you use complex workflows while using a simplified interface.

You can call multiple sub-workflows in a single workflow. Sub-workflows are executed synchronously.

In the example below, a primary workflow is calling a sub-workflow using jumps. For more on jump-type graphical objects, see [Jump (start point and end point)](jump-start-point-and-end-point.md).

1. Create a workflow that you will use as a sub-workflow in another workflow.
1. Insert a **[!UICONTROL Jump (end point)]** activity with a priority of 1 at the beginning of the workflow. If you have multiple "end point" type jumps, Adobe Campaign will use the "end point" jump with the lowest number.
1. Insert a **[!UICONTROL Jump (start point)]** activity with a priority of 2 at the end of the workflow. If you have multiple "start point" type jumps, Adobe Campaign will use the "start point" jump with the highest number.

   ![Sub-workflow diagram starting with Jump (end point) 1 and ending with Jump (start point) 2 around queries and a Union.](assets/subworkflow_jumps.png)

   >[!NOTE]
   >
   >If the sub-workflow activity references a workflow with several **[!UICONTROL Jump]** activities, the sub-workflow is executed between the "end point" type jump with the lowest number and the "start point" type jump with the highest number.
   >
   >For the sub-workflow to be run correctly, you must have only one "end point" type jump with the lowest number, and only one "start point" type jump with the highest number.

1. Complete and save this "sub-workflow".
1. Create a primary workflow.
1. Insert a **[!UICONTROL Sub-workflow]** activity and open it.
1. Select the workflow that you want to use from the **[!UICONTROL Workflow template]** drop-down list.

   ![Sub-workflow activity with the Workflow template drop-down listing available workflows, Sub-workflow (WKF55) selected.](assets/subworkflow_selection.png)

1. You can also add a configuration script to alter the referenced workflow.
1. Click **[!UICONTROL Ok]**. It will automatically create an outbound transition with the label of the **[!UICONTROL Jump (start point)]** activity from the selected workflow.

   ![Primary workflow with Call Sub-workflow and an outbound transition labeled Jump (start point) 2.](assets/subworkflow_outbound.png)

1. Run the workflow.

Once run, the workflow that was called as a sub-workflow remains in **[!UICONTROL Being edited]** status, which means the following:

* You cannot right-click the transitions to display the target.
* The count of intermediate populations cannot be displayed.
* The sub-workflow logs display in the primary workflow.

   ![Audit tab of the primary workflow showing sub-workflow log messages for the Result query.](assets/subworkflow_logs.png)

>[!NOTE]
>
>If any error occurs in the sub-workflow, the primary workflow will pause and a copy of the sub-workflow will be created.

## Input parameters (optional) {#input-parameters--optional-}

* tableName
* schema

Each inbound event must specify a target defined by these parameters.

## Output parameters {#output-parameters}

* tableName
* schema
* recCount

This set of three values identifies the population targeted by the query. **[!UICONTROL tableName]** is the name of the table that records the target identifiers, **[!UICONTROL schema]** is the schema of the population (usually nms:recipient) and **[!UICONTROL recCount]** is the number of elements in the table.

* targetSchema: This value is the schema of the work table. This parameter is valid for all transitions with **[!UICONTROL tableName]** and **[!UICONTROL schema]**.
