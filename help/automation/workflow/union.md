---
product: campaign
title: Union
description: Learn more about the Union workflow activity
feature: Workflows, Targeting Activity
version: Campaign v8, Campaign Classic v7
exl-id: 4109e198-bf9d-4dd2-92a1-16bbadbe30e8
TQID: 'https://experienceleague.adobe.com/-P-pc2ps970pfhgXZfv8atoVKGB-vS0B8vBdrR0DLZQ'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
---
# Union{#union}

>[!BEGINSHADEBOX]

**On this page:** Learn how to combine two queries with a Union activity, choose the Keys only reconciliation method, and limit the size of the final population so that you can update a list with the set of recipients for both queries.

>[!ENDSHADEBOX]

A **[!UICONTROL Union]** groups the result of several inbound activities in a single target. The target is created with all results received: all prior activities must therefore be finished for the union to be executed. 

![Union activity with Reconciliation options, the Limit the size of the population generated checkbox and Results label](assets/s_user_segmentation_union.png)

>[!NOTE]
>
>For more on configuring and using the **[!UICONTROL Union]** activity, refer to [Combine several targets (Union)](targeting-workflows.md#combine-several-targets--union-).

## Union example {#union-example}

In the following example, the results from two queries have been combined in order to update the list. The two queries target the recipients. The results are therefore based on the same table.

1. Insert a **[!UICONTROL Union]** -type activity straight after the two queries and before an update-type activity of the list then open it.
1. You may enter a label.
1. Select the **[!UICONTROL Keys only]** reconciliation method since, in this example, the population resulting from queries contains consistent data.
1. If you have added additional data for the queries, you can decide to keep only the data that is shared.
1. If you wish to limit the size of the final population, check the **[!UICONTROL Limit size of generated population]** option.

   Specify this final number by entering the maximum number of recipients and by selecting the query whose population will take priority.

1. Approve the **[!UICONTROL Union]** activity then configure the [List update](list-update.md) activity.
1. Start the workflow. The number of results is displayed and the list defined in the list update activity is created or updated. This list contains the set of recipients for both queries or, where applicable, the number defined at the previous step.

   ![Workflow where two queries feed a Union activity, which outputs 5 results to a List update activity](assets/union_example.png)

## Input parameters {#input-parameters}

* tableName
* schema

Each inbound event must specify a target defined by these parameters.

## Output parameters {#output-parameters}

* tableName
* schema
* recCount

This set of three values identifies the target resulting from the union. **[!UICONTROL tableName]** is the name of the table that records the target identifiers, **[!UICONTROL schema]** is the schema of the population (usually nms:recipient) and **[!UICONTROL recCount]** is the number of elements in the table.
