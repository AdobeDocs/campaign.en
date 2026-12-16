---
product: campaign
title: Cross-channel deliveries
description: Learn more about cross-channel deliveries
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fedcffcd-cf9b-4c3d-bd25-cb87dda30192
TQID: 'https://experienceleague.adobe.com/hD15kwTxO1uHeIQjrozZmONmVWI5ZrMn40ORMwrGbf8'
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
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Cross-channel deliveries{#cross-channel-deliveries}

>[!BEGINSHADEBOX]

**On this page:** Learn how to build a campaign workflow that targets recipients with a Query activity, divides them with a Split activity, and selects deliveries, with a Wait activity so that recipients do not receive too many deliveries at once.

>[!ENDSHADEBOX]

Cross-channel deliveries are available in the **[!UICONTROL Deliveries]** tab of [campaign workflow](campaign-workflows.md) activities.

Select the template on which you want to base your delivery and define its content.

You can specify a target for your delivery upstream of the workflow using the different targeting activities.

In the example below, learn how to create a workflow to send an email or an SMS for push notification subscribers then a push notification one week later. To do this:

1. Create a campaign.
1. In the **[!UICONTROL Targeting and workflows]** tab of your campaign, add a **[!UICONTROL Query]** activity.
1. Configure your query: select the recipients who are subscribed to push notifications as the target dimension.

   >[!NOTE]
   >
   >For the push notifications, use the **subscriber applications** target dimension.

   ![Query activity with the Subscriber applications schema selected as the document to filter on.](assets/cross_channel_delivery_1.png)

1. Add the filter conditions to your query. In this case, we will select recipients who have a mobile number or email address.

   ![Query filter with Mobile is not empty and an Or condition for Email is not empty.](assets/cross_channel_delivery_2.png)

1. Add a **[!UICONTROL Split]** activity to your workflow to divide recipients who have a mobile number and those who have an email address.
1. In the **[!UICONTROL Delivery]** tab, select a delivery for each of your targets.

   Create your delivery in the same way as with a classic delivery wizard by double-clicking the delivery activity in your workflow.

   ![Campaign workflow with a query and a Split leading to a Mobile delivery and an Email delivery.](assets/cross_channel_delivery_3.png)

1. Add and configure a **[!UICONTROL Wait]** activity in order for the recipients not to receive too many deliveries at once.
1. Add a **[!UICONTROL Split]** activity to divide subscribers of an iOS or Android mobile applications.

   Select a service for each of the operating systems. 

   ![Query dialog with Subscriber applications as targeting dimension and Subscribers of an Android mobile app selected.](assets/cross_channel_delivery_4.png)

1. Select and configure a mobile application delivery for each of the operating systems.

   ![Workflow with email and SMS deliveries joining a Wait activity, then a Split to Push iOS and Push Android deliveries.](assets/cross_channel_delivery_5.png)
