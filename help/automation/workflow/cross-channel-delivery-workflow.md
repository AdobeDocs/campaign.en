---
product: campaign
title: Cross-channel delivery workflow
description: Learn more about cross-channel delivery workflows
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fb498233-4df8-4c9e-a082-3e657c6756c9
TQID: 'https://experienceleague.adobe.com/pZMIH1ybEjeTJjrkSWK9Rch79y9MDFqK0Tjzl3g7hnQ'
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
---
# Cross-channel delivery workflow{#cross-channel-delivery-workflow}

>[!BEGINSHADEBOX]

**On this page:** Learn how to build an audience, create an email with an offer, and segment recipients by behavior so that you can send an email to a group and an SMS message to another group.

>[!ENDSHADEBOX]

This use case presents an example involving a cross-channel delivery workflow. The general concept of cross-channel deliveries is presented in [this section](cross-channel-deliveries.md).

The objective is to segment an audience from the recipients of your database into different groups with the aim of sending an email to a group and an SMS message to another group.

The main implementation steps for this use case are as follows:

1. Creating a **[!UICONTROL Query]** activity to target your audience.
1. Creating an **[!UICONTROL Email delivery]** activity containing a link to an offer.
1. Using a **[!UICONTROL Split]** activity to:

    * Send another email to the recipients who did not open the first email.
    * Send an SMS to the recipients who opened the email but did not click the link to the offer.
    * Add to the database the recipients who opened the email and clicked the link.

![Workflow from a Gold members query and email, through Wait and Split, to Reminder email, SMS and List update](assets/wkf_cross-channel_7.png)

## Step 1: Build the audience {#step-1--build-the-audience}

To define your target, create a query to identify the recipients.

1. Create a campaign. Learn more in [Create marketing campaigns](../campaigns/marketing-campaign-create.md).
1. In the **[!UICONTROL Targeting and workflows]** tab of your campaign, add a **Query** activity to your workflow. For more on using this activity, refer to [this section](query.md).
1. Define the recipients who will receive your deliveries. For example, select 'Gold' members as the target dimension.
1. Add filtering conditions to your query. In this example, select recipients who have an email address and a mobile number.

   ![Filter window for List Gold members with conditions Email is not empty and Mobile is not empty](assets/wkf_cross-channel_3.png)

1. Save your changes.

## Step 2: Create an email including an offer {#step-2--create-an-email-including-an-offer}

1. Create an email delivery.
1. Design the message and insert a link including an offer into the content.

   ![Offer management window with the Offer selection options, Offer space field and Exclude non-eligible recipients](assets/wkf_cross-channel_1.png)

   For more on integrating an offer into the body of a message, refer to [Send emails with Adobe Campaign](../../v8/send/email.md).

1. Save your changes.
1. Right-click the **[!UICONTROL Email delivery]** activity to open it.
1. Select the **[!UICONTROL Generate an outbound transition]** option to recover the population and the tracking logs.

   ![Email delivery activity with Generate an outbound transition selected](assets/wkf_cross-channel_2.png)

   This will enable you to use this information to send another delivery depending on the recipients' behaviors when receiving the first email.

1. Add a **[!UICONTROL Wait]** activity to let a few days for the recipients to open the email.

   ![Wait activity with the Duration field set to 3d](assets/wkf_cross-channel_4.png)

## Step 3: Segment the resulting audience {#step-3--segment-the-resulting-audience}

Once your target is identified and your first delivery created, you need to segment the target into different populations using filtering conditions.

1. Add a **Split** activity to the workflow and open it. For more on using this activity, refer to [this section](split.md).
1. Create three segments from the population computed upstream in the query.

   ![Split activity Subsets tab with three subsets: Did not open the email, Opened but did not click the link, Clicked](assets/wkf_cross-channel_6.png)

1. For the first subset, select the **[!UICONTROL Add a filtering condition on the inbound population]** option and click **[!UICONTROL Edit]**.

   ![Split subset Did not open the email with Add a filtering condition on the inbound population and the Edit link](assets/wkf_cross-channel_8.png)

1. Select **[!UICONTROL Recipients of a delivery]** as the restriction filter and click **[!UICONTROL Next]**.

   ![Targeting and filtering dimension window with Recipients of a delivery selected in the restriction filters list](assets/wkf_cross-channel_9.png)

1. In the filter settings, select **[!UICONTROL Recipients who have not opened or clicked (email)]** from the **[!UICONTROL Behavior]** drop-down list and select the email including the offer you want to send from the delivery list. Click **[!UICONTROL Finish]**.

   ![Target element window with Behavior set to Recipients who have not opened or clicked (email) and a delivery selected](assets/wkf_cross-channel_10.png)

1. Proceed similarly for the second subset and select **[!UICONTROL Recipients who have not clicked (email)]** from the **[!UICONTROL Behavior]** drop-down-list.

   ![Behavior list open with Recipients who have not clicked (email) selected](assets/wkf_cross-channel_11.png)

1. For the third subset, after selecting the **[!UICONTROL Add a filtering condition on the inbound population]** and clicking **[!UICONTROL Edit]**, select the **[!UICONTROL Use a specific filtering dimension]** option.
1. Select **[!UICONTROL Recipient tracking log]** from the **[!UICONTROL Filtering dimension]** drop-down list, highlight **[!UICONTROL Filtering conditions]** from the **[!UICONTROL List of restriction filters]** and click **[!UICONTROL Next]**.

   ![Use a specific filtering dimension selected with Filtering dimension set to Recipient tracking log](assets/wkf_cross-channel_12.png)

1. Select the filter conditions as follows:

   ![Filter conditions: Type equal to Email click, delivery Label equal to Email with winter offer, and offer winter offer](assets/wkf_cross-channel_13.png)

1. Click **[!UICONTROL Finish]** to save your changes.

## Step 4: Finalize the workflow {#step-4--finalize-the-workflow}

1. Add the relevant activities to your workflow after the three subsets resulting from the **[!UICONTROL Split]** activity:

    * Add an **[!UICONTROL Email delivery]** activity to send a reminder email to the first subset.
    * Add a **[!UICONTROL Mobile delivery]** activity to send an SMS message to the second subset.
    * Add a **[!UICONTROL List update]** activity to add the corresponding recipients to the database.

1. Double-click the delivery activities in your workflow to edit them. 
1. Double-click the **[!UICONTROL List update]** activity and select the **[!UICONTROL Generate an outbound transition]** option.
1. Click the **Start** button in the action bar to execute the workflow.

The population targeted by the **Query** activity will be segmented to receive an email or an SMS delivery according to the recipients' behaviors. The remaining population will be added to the database using the **[!UICONTROL List update]** activity.
