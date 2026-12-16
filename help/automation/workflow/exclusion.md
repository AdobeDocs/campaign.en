---
product: campaign
title: Exclusion
description: Learn more about the Exclusion workflow activity
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8ea831e2-8e6e-4ef0-ac05-f27ebf89ccb9
TQID: 'https://experienceleague.adobe.com/N3G0NbmUjk9fbgjKW957QneAHZ7Oy12seBK-AfO6puM'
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
# Exclusion{#exclusion}

>[!BEGINSHADEBOX]

**On this page:** Learn how to configure the Exclusion activity, generate a complement, and exclude residents of Paris from recipients aged 18 to 30 so that you can create a target from a main target minus other targets.

>[!ENDSHADEBOX]

An **Exclusion**-type activity creates a target based on a main target from which one or more other targets are extracted.

To configure this activity, enter its label and select the main recipient set: the population from the main set lets you construct the result. Profiles shared by the main set and at least one of the entry activities will be excluded.

![Exclusion activity with the Primary set, exclusion rules, Result label and Generate complement option.](assets/s_user_segmentation_exclu.png)

>[!NOTE]
>
>For more on configuring and using the exclusion activity, refer to [Excluding a population (Exclusion)](targeting-workflows.md#exclude-a-population--exclusion-).

Check the **[!UICONTROL Generate complement]** option if you wish to exploit the remaining population. The complement will contain the main incoming population minus the outgoing population. An additional output transition will then be added to the activity, as follows:

![Exclusion activity with two outbound transitions labeled Result and Complement.](assets/s_user_segmentation_exclu_compl.png)

## Exclusion examples {#exclusion-examples}

The following example seeks to compile a list of recipients aged between 18 and 30 years old, while excluding residents of Paris.

1. Insert and open an **[!UICONTROL Exclusion]** -type activity following two queries. The first query targets recipients living in Paris. The second query targets those aged 18 to 30.
1. Enter the main set. Here the main set is the **18-30 years old** query. Elements pertaining to the second set will be excluded from the final result.
1. Check the **[!UICONTROL Generate complement]** option if you wish to exploit the data that remains after the exclusion. In this case, the complement is made up of recipients aged 18 to 30 that live in Paris.
1. Approve the exclusion configuration then insert an update list activity to the result. You can also insert an additional list update to the complement where necessary.
1. Execute the workflow. In this example, the result is made up of recipients aged 18 to 30, but those living in Paris are excluded and sent to the complement.

   ![Workflow where 18-30 and live in paris queries feed an Exclusion with Result and Complement each going to a List update.](assets/exclusion_example.png)

## Input parameters {#input-parameters}

* tableName
* schema

Each inbound event must specify a target defined by these parameters.

## Output parameters {#output-parameters}

* tableName
* schema
* recCount

This set of three values identifies the target resulting from the exclusion. **[!UICONTROL tableName]** is the name of the table that records the target identifiers, **[!UICONTROL schema]** is the schema of the population (usually nms:recipient) and **[!UICONTROL recCount]** is the number of elements in the table.

The transition associated with the complement has the same parameters.
