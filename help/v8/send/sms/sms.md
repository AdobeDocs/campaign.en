---
title: Send SMS with Adobe Campaign
description: Get started with SMS in Campaign
feature: SMS
role: User, Developer
level: Beginner
exl-id: e2e2922a-2058-4588-b1b5-6997f29ee663
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/7ChOYJmYScxaAoqnruyMv-8n0AkXgYAIlt1783hTjvY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
---
# Get started with SMS {#gs-sms-channel}

Use Adobe Campaign to send text messages to your customers on their mobile devices. You can create, personalize, and preview messages in text format from the SMS editor.

To deliver SMS to mobile devices with Adobe Campaign, you need:

* An external account configured on the **[!UICONTROL Mobile (SMS)]** channel. Learn how to configure the SMS channel on your [mid-sourcing infrastructure](sms-mid-sourcing.md). For this configuration, you need to understand the [SMPP external account parameters](smpp-external-account.md) and the [SMS channel characteristics](sms-channel.md).
    After this setup, check your SMPP connection and know how to troubleshoot it if needed. [Learn more](smpp-connection.md).

* An SMS delivery template that is correctly linked to this external account.

Adobe Campaign supports two SMS connectors used for sending SMS messages to your customers. [Learn more](sms-connectors.md).

>[!NOTE]
>
>You can also use Adobe Campaign to send [push notifications](../push.md) and [LINE](../line/line.md) messages to mobile devices.

<table style="table-layout:fixed"><tr style="border: 0;">
<td>
<a href="create-sms.md">
<img alt="Create SMS" src="../../assets/do-not-localize/sms-sending.jpg">
</a>
<div><a href="create-sms.md"><strong>Create an SMS delivery</strong>
</div>
<p>
</td>
<td>
<a href="sms-content.md">
<img alt="SMS content" src="../../assets/do-not-localize/sms-create.jpeg">
</a>
<div>
<a href="sms-content.md"><strong>Define your SMS content</strong></a>
</div>
<p></td>
<td>
<a href="sms-audience.md">
<img alt="SMS audience" src="../../assets/do-not-localize/sms-opt-out.jpg">
</a>
<div>
<a href="sms-audience.md"><strong>Select the audience</strong></a>
</div>
<p>
</td>
<td>
<a href="smpp-external-account.md">
<img alt="SMS configuration" src="../../assets/do-not-localize/sms-config.jpg">
</a>
<div>
<a href="smpp-external-account.md"><strong>Configure SMS channel</strong></a>
</div>
<p>
</td>
</tr></table>
