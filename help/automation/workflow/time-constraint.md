---
product: campaign
title: Time constraint
description: Learn more about the Time constraint workflow activity
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 0a922827-456d-425c-be04-d9efbb152c92
TQID: 'https://experienceleague.adobe.com/H5or5WZXA8Nl2OBYo6EkFGAwEguMYDCKs1CqLbzODkk'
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
# Time constraint{#time-constraint}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set the time frame of a Time constraint activity and choose whether to re-start the task outside it so that you can postpone the execution of a task or abandon it.

>[!ENDSHADEBOX]

A **Time constraint** activity lets you postpone the execution of a task or abandon it.

Enter the label for the activity and specify the time frame during which the workflow task is allowed to execute. The workflow will only run during this defined execution window and will remain paused outside of it.

When the **[!UICONTROL Try again later if outside of execution period]** option is selected, it lets you re-start the task outside of the execution time frame. if you want the workflow action to be abandoned for good after its suspension, deselect this option.

![Time constraint activity with Start and End times and Try again later if outside of execution period checked.](assets/s_user_scheduled_wait.png)
