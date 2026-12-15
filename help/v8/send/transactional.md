---
title: Campaign Transactional messaging
description: Get started with Transactional messaging
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 06fdb279-3776-433f-8d27-33d016473dee
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/BJSTLxMSilUemXKftd0YVYd5-6oBumTvihQWpeFWEJU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Get Started with Transactional messaging{#send-transactional-messages}

Transactional messaging (Message Center) is a Campaign module designed for managing trigger messages. These notifications are generated from events triggered from information systems, and can be: invoice, order confirmation, shipping confirmation, password change, product unavailability notification, account statement, website account creation, etc.

>[!NOTE]
>
>As a Managed Cloud Services user, [contact Adobe](../start/campaign-faq-comprehensive.md#support){target="_blank"} to configure Campaign Transactional messaging in your environment.

Transactional messages are used to send:

* notifications, such as order confirmations or password resets for example
* an individual real-time response to a customer action
* non-promotional content

Transactional messaging settings are detailed in [Campaign Transactional messaging settings](../config/transactional-msg-settings.md).

Understand transactional messaging architecture on [Message Center architecture](../architecture/architecture.md#transac-msg-archi).

## Transactional messaging operating principle {#transactional-messaging-operating-principle}

The Adobe Campaign Transactional messaging module integrates into an information system which returns events to be changed into personalized transactional messages. These messages can be sent individually or in batches via email, SMS or push notifications.

For example, imagine you are a company with a website where your customers can buy products.

Adobe Campaign allows you to send a notification email to customers who have added products to their cart. When one of them leaves your website without going through with their purchases (external event which triggers a Campaign event), a cart abandonment email is automatically sent to them (transactional message delivery).

The main steps for putting this into place are detailed below:

1. [Create an event type](#create-event-types).
1. [Create and design the message template](transactional-template.md#create-message-template). You must link an event to your message during this step.
1. [Test the message](transactional-template.md#test-message-template).
1. [Publish the message template](transactional-template.md#publish-message-template).

Once you have designed and published the transactional message template, if a corresponding event is triggered, the relevant data are sent to Campaign via the PushEvent and PushEvents [SOAP methods](../send/event-description.md), and the delivery is sent to the targeted recipients.

## Create event types {#create-event-types}

To make sure each event can be changed into a personalized message, you first need to create **event types**.

When [creating a message template](#create-message-template), you will select the type of event that matches the message you want to send.

>[!CAUTION]
>
>You must create event types before being able to use them in message templates.

To create event types that will be processed by Adobe Campaign, follow the steps below:

1. Browse to the **[!UICONTROL Administration > Platform > Enumerations]** folder of Campaign explorer. 
1. Select the **[!UICONTROL Event type]** enumeration from the list.
1. Click **[!UICONTROL Add]** to create an enumeration value. This can be an order confirmation, password change, order delivery change, etc.

   ![Event type enumeration under Administration > Platform > Enumerations, with Add and the Enumeration value dialog](assets/messagecenter_eventtype_enum_001.png)

   >[!CAUTION]
   >
   >Each event type must match a value in the **[!UICONTROL Event type]** enumeration.

1. Once the itemized list values have been created, log off and back on to your instance for the creation to be effective.

>[!NOTE]
>
>Learn more about [enumerations](../config/enumerations.md).

For the next step, learn how to [create and publish your template for Transactional messaging](transactional-template.md).
