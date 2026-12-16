---
product: campaign
title: Intersection
description: Intersection
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 12777107-5ccc-4f19-9dcd-8f6cade3ee98
TQID: 'https://experienceleague.adobe.com/YZ8ONYG9SwzsTKbVi7RwDkv2BIBq45DfMchcFAVr3Gw'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Intersection{#intersection}

>[!BEGINSHADEBOX]

**On this page:** Learn how to configure the Intersection activity, generate a complement for the remaining population, and create a list from the results of several queries so that you can extract the population that is common to all inbound activity results.

>[!ENDSHADEBOX]

An **Intersection**-type activity creates a target from the intersection of the targets received.

An intersection lets you extract only the population that is common to all inbound activity results. The target is created with all results received: all prior activities must therefore be finished before the intersection can be executed. To configure this activity, you need to enter a label for it as well as the options concerning the result.

![Intersection activity with reconciliation set to Keys only, a Result label and the Generate complement option](assets/s_user_segmentation_inter.png)

For more on configuring and using the intersection activity, refer to [Extracting joint data (Intersection)](targeting-workflows.md#extract-joint-data--intersection-).

Check the **[!UICONTROL Generate complement]** option if you wish to process the remaining population. The complement will contain the union of the results of all inbound activities minus the intersection. An additional outbound transition will then be added to the activity, as follows:

![Intersection activity with two outbound transitions, Result and Complement](assets/s_user_segmentation_inter_compl.png)

## Intersection example {#intersection-example}

In the following example, the aim of the intersection is to calculate the recipients common to three simple queries in order to create a list.

1. After three simple queries, insert an **[!UICONTROL Intersection]** -type activity.

   In this example; the queries respectively target men, recipients living in Paris and recipients aged between 18 and 30 years old.

1. Configure the intersection. To do this, select the **[!UICONTROL Keys only]** reconciliation method since the populations resulting from the queries contain consistent data.
1. If you have inputted additional data for the queries, you may choose to keep only those that are shared by recipients by checking the relevant box.
1. If you wish to use the rest of the data (in regard to the queries but not their intersection), check the **[!UICONTROL Generate complement]** box.
1. Add a list update activity after the intersection result. You can also add a list update to the complement should you wish to use this too.
1. Execute the workflow. Here, two recipients apply to all three inputted queries at the same time. The complement is made up of five recipients who only apply to one or two of the three queries.

   The intersection result is sent to the first list update. If you have chosen to use the complement, it is also sent to the second list update.

   ![Three queries feeding an Intersection whose Result and Complement go to two List update activities](assets/intersection_example.png)

## Input parameters {#input-parameters}

* tableName
* schema

Each inbound event must specify a target defined by these parameters.

## Output parameters {#output-parameters}

* tableName
* schema
* recCount

This set of three values identifies the target resulting from the intersection. **[!UICONTROL tableName]** is the name of the table that records the target identifiers, **[!UICONTROL schema]** is the schema of the population (usually **[!UICONTROL nms:recipient]**) and **[!UICONTROL recCount]** is the number of elements in the table.
