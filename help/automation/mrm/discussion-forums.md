---
product: campaign
title: Discussion forums
description: Learn how to use Campaign discussion forums
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: c2336507-beea-4ddb-aa8c-1ec591eb5683
TQID: 'https://experienceleague.adobe.com/I855vY4L1Lz8qBtecg-bvTf-Rh2ci6Wd8MCsKJ7UqVo'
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
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
subfeature_v2:
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Discussion forums{#discussion-forums}

>[!BEGINSHADEBOX]

**On this page:** Learn how to access and post to a forum, subscribe to it so that you can receive a notification email each time a message is posted, and troubleshoot notification delivery.

>[!ENDSHADEBOX]

Adobe Campaign operators can use discussion forums to share information. The following elements each have their own forum: plans, programs, campaigns, marketing resources, simulations, stocks. Each operator also has a personal forum. All discussions are public, even on personal forums.

Operators can subscribe to a forum to receive a notification email each time a message is posted.

## Access a forum {#accessing-a-forum}

To access a forum, browse to a dashboard and click the **[!UICONTROL Forum]** link in the upper right corner. 

![Campaign dashboard with an arrow pointing to the Forum link and the list of discussions.](assets/mrm-forum-icon.png)

Messages and their responses are shown from newest to oldest.

To start a new thread, click the **[!UICONTROL Add a discussion]** button in the top right-hand corner. The **[!UICONTROL Discussion forum]** box comes up (see below).

![Discussion forum dialog with Subject, Message, Operator to notify, Attach a document and Create the message.](assets/mrm-forum-new-thread.png)


Enter your text in the **[!UICONTROL Message]** field and a discussion title in the **[!UICONTROL Subject]** field.

Operators who have already posted a message in this forum are notified by default. You can select an additional operator to notify. To notify several operators, select a group of operators.

You can add an attachment to the message, using the  **[!UICONTROL Browse...]** button. The attachment will also be included in the notification email. Attachments may only be sent individually: to send several files, you need to compress them in a .zip file.

>[!CAUTION]
>
>Once a message has been posted to the forum, it can no longer be changed or deleted.

## Post to the personal forum of an operator {#posting-to-the-personal-forum-of-an-operator}

You can post a message to the forum of an operator. Personal forums are public and all operators can see your message. The operator receives an email notification each time someone posts to their personal forum.

To access an operator's forum, you can:

* Browse to the **[!UICONTROL Administration > Access management > Operators]** folder of Campaign explorer, select the operator to open its dashboard, then click the **[!UICONTROL Forum]** link in the top right corner.
* Find the name of the operator in Adobe Campaign UI (via a message posted to the forum by this operator, a task being assigned to them) and click on it to access the operator dashboard.

## Subscribe to a forum {#subscribing-to-a-forum}

Subscribing to a forum lets you follow all discussions. Once subscribed, you receive an email notification each time a message is posted to the forum. 

To answer a message, click in the email body, then log in to the Adobe Campaign web interface. 

* To subscribe to a forum, click the **[!UICONTROL Follow discussions]** button in the top right hand section above the list of messages.

  The section goes blue and shows that you are subscribed to the forum.

* To unsubscribe from a forum, click the **[!UICONTROL Unsubscribe]** button.

* Your personal dashboard lists the forums which you are subscribed to. Click the **[!UICONTROL Subscription to discussion forums]** link to display the list, then click the item that interests you to access its forum.

  ![Operator dashboard with the Subscriptions to discussion forums list highlighted.](assets/forum-subscribed.png)


## Troubleshoot notification delivery {#checking-notification-delivery}

If operators subscribed to a forum are not receiving notifications as expected:

* Check that email addresses are entered in the operator's profiles.
* Browse to the **[!UICONTROL Administration > Production > Technical workflows > Campaign processes]** folder of Campaign explorer and check the **[!UICONTROL Jobs in discussion forums]** workflow is started with no errors.
* Check the delivery logs:

    * On the Adobe Campaign home page, browse to **[!UICONTROL Campaigns > Navigation > Deliveries]**, then open the **[!UICONTROL Discussion forum notification]** delivery.
    * In Campaign explorer, browse to **[!UICONTROL Administration > Production > Objects created automatically > Technical deliveries > Workflow notifications]**, then click **[!UICONTROL Discussion forum notifications]**.

  In the **[!UICONTROL Discussion forum notifications]** box, the delivery logs are found in the **[!UICONTROL Edit > Delivery]** tab. You can also view the **[!UICONTROL Tracking > Log]** and the **[!UICONTROL Exclusion causes]** tabs.
