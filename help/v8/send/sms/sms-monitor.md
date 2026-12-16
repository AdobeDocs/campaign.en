---
title: Monitor and track a SMS
description: About the monitoring and tracking of an SMS delivery
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: 42be45db-3a90-4ad0-896d-f082afff1f8e
TQID: 'https://experienceleague.adobe.com/wETwv6lIEctnfT54WQjulzGxeCPo6lZDF-rxlwBtF4I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
---
# Monitor and track an SMS

>[!BEGINSHADEBOX]

**On this page:** Learn how to read the Summary, Delivery, Exclusions, Tracking, and Audit tabs of the SMS delivery dashboard and understand SMS failures so that you can be sure that your marketing campaigns are efficient.

>[!ENDSHADEBOX]

It is important to monitor your SMS delivery, in order to be sure that your marketing campaigns are efficient.

Here are the possibilities you have to know what happens after the sending of your delivery

## Understand the SMS delivery dashboard

The delivery dashboard gives you much information about your SMS. 

To access the dashboard, double-click on your delivery in the delivery list.

In the **[!UICONTROL Summary]** tab, you have the main data like the number of messages processed, and the number of success.

![SMS delivery dashboard Summary tab with messages to send, processed and success rates, and delivery status](assets/sms_summary.png){zoomable="yes"}

After the sending of the SMS, the **[!UICONTROL SMS]** tab, which is about the content of the delivery, is no longer accessible for a change.

In the **[!UICONTROL Delivery]** tab, you have the information about the delivery logs. For each address contacted, you can see if the SMS has been sent or not

![Delivery tab Logs list showing, for each address contacted, whether the SMS was sent, with status and reason](assets/sms_deliverylogs.png){zoomable="yes"}

You can see in the **[!UICONTROL Exclusions]** tab the details on why some addresses are excluded from the target.

![Delivery tab Exclusions tab listing ignored addresses with the reason, such as Denylisted address or Double](assets/sms_exclusions.png){zoomable="yes"}

The **[!UICONTROL Tracking]** tab is about the tracking. Below the example of a URL tracked in the SMS content.

![Tracking tab URLs list showing a tracked URL from the SMS content with its label, type and source URL](assets/sms_trackinglogs.png){zoomable="yes"}

And last, the **[!UICONTROL Audit]** tab with all the details during the launch of the delivery:

![Audit tab Log listing the messages recorded during the delivery launch, with date and message columns](assets/sms_audit.png){zoomable="yes"}

## Understand SMS failures

The failure types and reasons for failure for SMS are the same as for emails.

Learn more about [delivery failures](../delivery-failures.md) and specifically about [SMS quarantines](../delivery-failures.md#sms-quarantines).
