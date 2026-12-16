---
product: campaign
title: Inbound SMS
description: Learn more about the Inbound SMS workflow activity
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 2c12c45b-4429-4e60-bc96-ff70a95d4c9e
TQID: 'https://experienceleague.adobe.com/ZZcWkqyokq5qWLAHGLW7TNJimNc5a9MUEQkSr0fgKgc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Inbound SMS{#inbound-sms}

>[!BEGINSHADEBOX]

**On this page:** Learn how to select the external account for SMS routing and set the script, schedule, and expiration tabs so that you can download and process text messages from an external account.

>[!ENDSHADEBOX]

The **Inbound SMS** activity lets you download and process text messages from an external account.

## Properties {#properties}

![Inbound SMS activity with the External account field, the Filters messages to process link and a Script area.](assets/sms_rec_edit.png)

The first tab of the **Inbound SMS** activity lets you enter the routing parameters for SMS messages and enter the script to be executed on receiving each message. The second tab lets you assign a schedule to the activity, and the third tab defines the expiration conditions of the activity.

1. **[!UICONTROL SMS routing]**: Select the external account to be used for SMS recovery. External accounts are configured via the **[!UICONTROL Administration > Platform > External accounts]** node of the tree. [Learn more](../../v8/config/external-accounts.md)
1. **[!UICONTROL Script]** 
1. **[!UICONTROL Schedule]** 

   ![Inbound SMS Schedule tab with Plan execution checked and Stop schedule as soon as an SMS has been received checked.](assets/sms_rec_edit_2.png)

1. **[!UICONTROL Expiration]**

The **[!UICONTROL Script]**, **[!UICONTROL Schedule]** and **[!UICONTROL Expiry]** tabs are detailed in [Inbound Emails](inbound-emails.md).
