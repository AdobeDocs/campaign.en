---
title: Create and publish your template for Transactional messaging
description: Learn how to create and publish your template for Transactional messaging
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 858c9216-c5a0-4bf9-b4b0-91e403293f73
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/uHf2o7h-iEwuPhNgjT-sAOES0A-uzpye9UGgZkgxdOA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Create and publish your template for Transactional messaging{#template-transactional-messages}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create a template and its content, test it with seed addresses, preview and proofs, then publish it so that you can send messages linked to real-time and batch events.

>[!ENDSHADEBOX]

Each event can trigger a personalized message. For this to happen, you need to create a message template to match each event type. Templates contain the necessary information for personalizing the transactional message. You can also use templates to test the message preview and send proofs using seed addresses before delivering to the final target.

## Create the template{#create-message-template}

To create a message template, follow the steps below:

1. Go to the **[!UICONTROL Message Center >Transactional message templates]** folder in the Adobe Campaign tree.
1. In the list of transactional message templates, right-click and select **[!UICONTROL New]** in the drop-down menu or click the **[!UICONTROL New]** button above the list of transactional message templates. 

   ![New button in the Transactional message templates list, used to create a message template](assets/messagecenter_create_model_001.png)

1. In the delivery window, select the delivery template suitable for the channel you want to use.

   ![Delivery template list with Android, Direct mail, Email, iOS and Mobile transactional message templates](assets/messagecenter_create_model_002.png)

1. Change its label if necessary.
1. Select the type of event that matches the message you want to send. Event types destined to be processed by Adobe Campaign must be created beforehand. [Learn more](../send/transactional.md#create-event-types)

   ![Event type drop-down in the new transactional message delivery window, listing purchase and command event types](assets/messagecenter_create_model_003.png)

   >[!CAUTION]
   >
   >An event type should never be linked to more than one template.

1. Enter a nature and a description, then click **[!UICONTROL Continue]** to create the message body.

## Create the content{#create-message-content}

The definition of the transactional message content is the same as for all deliveries in Adobe Campaign. For instance, for an email delivery, you can create content in HTML or text format, add attachments or personalize the delivery object. [Learn more](../start/create-message.md).

>[!CAUTION]
>
>Images included in the message must be publicly accessible. Adobe Campaign does not provide any image upload mechanism for transactional messages.  
>Unlike in JSSP or webApp, `<%=` doesn't have any default escaping.
>
>You have to escape each piece of data coming from the event properly. This escaping depends on how this field is used. For example, within a URL, please use encodeURIComponent. To be displayed in the HTML, you can use escapeXMLString.

Once you have defined your message content, you can integrate event information into the message body and personalize it. Event information is inserted into the body of the text thanks to personalization tags.

![HTML content editor with the Message menu open to insert personalization fields in a transactional message](assets/messagecenter_create_content.png)

* All the personalization fields are coming from the payload.
* It is possible to reference one or several personalization blocks in a transactional message. <!--The block content will be added to the delivery content during the publication to the execution instance.-->

To insert personalization tags into the body of an email message, apply the following steps:

1. In the message template, click the tab that matches the email format (HTML or text).
1. Enter the body of the message.
1. In the body of the text, insert the tag using the **[!UICONTROL Real time events>Event XML]** menus.

   ![Real time events menu with Event XML selected to insert an event personalization tag in the HTML content](assets/messagecenter_create_custo_1.png)

1. Fill in the tag using the following syntax: **element name**.@**attribute name** as shown below.

   ![Event personalization tags in the HTML content using the element name and attribute syntax, one tag underlined](assets/messagecenter_create_custo_2.png)

## Test the transactional message template {#test-message-template}

### Add seed addresses{#add-seeds}

A seed address lets you display a preview of your message, send a proof, and test message personalization before sending the message. Seed addresses are linked to the delivery and cannot be used for other deliveries.

1. In the transactional message template, click the **[!UICONTROL Seed addresses]** tab, then click the **[!UICONTROL Add]** button.

   ![Seed addresses tab of the template with the Add button highlighted](assets/messagecenter_create_seed_1.png)

1. Assign a label to it for easy selection later, then enter the seed address (email or mobile phone depending on the communication channel).

1. Enter the external identifier: this optional field allows you to enter a business key (unique ID, name + email, etc.) that is common to all applications on your website, used to identify your profiles. If this field is also present in the Adobe Campaign marketing database, you can then reconcile an event with a profile in the database.

   ![Seed address dialog with Label, Email and External identifier fields filled in](assets/messagecenter_create_seed_2.png)

1. Insert test data. [Learn more on personalization data in Campaign Classic v7 documentation](https://experienceleague.adobe.com/en/docs/campaign-classic/using/transactional-messaging/testing-message-templates#personalization-datal){target="_blank"}

   ![Seed address dialog with test data in the Content section, written as XML for the event context](assets/messagecenter_create_custo_3.png)

1. Click **[!UICONTROL Ok]** to confirm the creation of the seed address.

1. Repeat the process to create as many addresses as you need.

   ![Seed addresses tab listing three seed addresses created for the Purchase Delivery template](assets/messagecenter_create_seed_6.png)

Once the addresses are created, you can access their preview and personalization.

<!--
### Add personalization data{#personalization-data}

You can add data in the message template to test transactional message personalization. This will allow you to generate a preview or send a proof. If you install the **Deliverability** module, this data allows you to display a rendering of the messages for various desktop, web or mobile clients.

The purpose of this data is to test your messages before their final delivery. These messages do not coincide with actual data to be processed by Message Center.

However, the XML structure must be identical to that of the event stored in the execution instance, as shown below.

![](assets/messagecenter_create_custo_4.png)

This information enables you to personalize message content using personalization tags.

1. In the message template, click the **[!UICONTROL Seed addresses]** tab.
1. In the event content, enter the test information in XML format.

   ![](assets/messagecenter_create_custo_3.png)
-->

### Preview your transactional message{#transactional-message-preview}

Once you have created one or more seed addresses and the message body, you can preview the message and check its personalization.

1. In the message template, click the **[!UICONTROL Preview]** tab, then select **[!UICONTROL A seed address]** in the drop-down list.

   ![Preview tab with the Test personalization menu open and A seed address selected](assets/messagecenter_preview_1.png)

1. Select the seed address created previously to display the personalized message.

   ![Seed address selection dialog and the preview showing the personalized message content](assets/messagecenter_create_seed_7.png)

### Send a proof {#send-proof}

You can test message delivery by sending a proof to a previously created seed address.

Sending a proof involves the same process as for any delivery.

Learn more about proofs in [Send a proof](../send/preview-and-proof.md#proofs-send).

However, to send a proof of a transactional message, you need to carry out the following operations:

* Create one or more [seed addresses](#add-seeds) with personalization test data
* Create the message content

To send the proof:

1. Click the **[!UICONTROL Send a proof]** button in the delivery window.
1. Analyze the delivery.
1. Correct any errors and confirm the delivery.

   ![Send a proof dialog showing delivery preparation complete with Messages to send and the Confirm delivery button](assets/messagecenter_send_proof_001.png)

1. Check that the message was delivered to the seed address and that its content complies with your configuration.

   ![Received proof email with personalization values from the seed address data underlined](assets/messagecenter_send_proof_002.png)

Proofs can be accessed in each template via the **[!UICONTROL Audit]** tab.

![Audit tab of the template listing the proofs sent, with their messages to send, processed and success counts](assets/messagecenter_send_proof_003.png)

#### Transition from [!DNL Campaign Classic] v7 {#transition-from-v7}

If you are [transitioning from Campaign Classic v7](../start/v7-to-v8.md), all deliveries go through the mid-sourcing (MID) server.

However, when creating a transactional message template, the routing needed for the template to be successfully used is **internal email delivery**. This routing prevents you from sending proofs.

Consequently, to send a proof for your transactional message template, you must change the routing from internal email delivery to the **mid-sourcing routing account**.

![Delivery properties General tab with the Routing field and the Email routing using mid-sourcing account selected](assets/messagecenter_send_proof_004.png)

Once the proofs have been sent, you must change the routing back to internal email delivery prior to publishing the transactional message template.

## Publish the template {#publish-message-template}

When the message template created<!-- on the control instance--> is complete, you can publish it, which will allow you to send messages linked to real-time and batch events.

<!--
This process will also publish it on all execution instances.

NOTE: When publishing transactional message templates, typology rules are also automatically published on the execution instances.

Publication lets you automatically create two message templates on the execution instances, which will allow you to send messages linked to real-time and batch events.
-->

>[!CAUTION]
>
>Whenever you make any changes to a template, make sure you publish it again for these changes to be effective during transactional message delivery.

1. Go to the **[!UICONTROL Message Center > Transactional message templates]** folder of the tree.
1. Select the template you want to publish<!--on your execution instances-->.
1. Click **[!UICONTROL Publish]**.

   ![Publishing the template dialog with Process complete and the log of the publication, after clicking Publish](assets/messagecenter_publish_template.png)

Once publication is complete, both message templates to be applied to batch and real-time type events are created in the **[!UICONTROL Administration > Production > Message Center Execution> Default > Transactional message templates]** folder.

![Published template in the list and its two deployed templates in the Message Center Execution folder](assets/messagecenter_deployed_model.png)

Once a template is published, if the corresponding event is triggered, Adobe Campaign<!--execution instance--> will receive the event, link it to the transactional template and send the corresponding transactional message to each recipient.

<!--
>[!NOTE]
>
>If you replace an existing field of the transactional message template, such as the sender address, with an empty value, the corresponding field on the execution instance(s) will not be updated once the transactional message is published again. It will still contain the previous value.
>
>However, if you add a non-empty value, the corresponding field will be updated as usual after the next publication.
-->

## Unpublish a template

Once a message template is published <!--on the execution instances-->, it can be unpublished.

* Indeed, a published template can still be called if the corresponding event is triggered: if you are no longer using a message template, it is recommended to unpublish it. This is to avoid sending an unwanted transactional message by mistake.

    For example, you published a message template that you only use for Christmas campaigns. You may want to unpublish it after the Christmas period is over, and publish it again next year.

* Also, you cannot delete a transactional message template that has the **[!UICONTROL Published]** status. You must unpublish it first.

To unpublish a transactional message template, follow the steps below.

1. Browse to the **[!UICONTROL Message Center > Transactional message templates]** folder.
1. Select the template to unpublish.
1. Click **[!UICONTROL Unpublish]**.
1. Click **[!UICONTROL Start]**.

![Unpublishing the template dialog with the Start button, opened from the Unpublish button of a published template](assets/message-center-unpublish.png)

The transactional message template status changes back from **[!UICONTROL Published]** to **[!UICONTROL Being edited]**.

Once unpublication is complete:

* Both message templates (applied to batch and real-time type events) are deleted<!-- from each execution instance-->.

    They no longer appear in the **[!UICONTROL Administration > Production > Message Center Execution > Default > Transactional message templates]** folder.

* Once a template is unpublished, you can delete it<!-- from the control instance-->.

    To do so, select it from the list and click the **[!UICONTROL Delete]** button at the top right of the screen.
