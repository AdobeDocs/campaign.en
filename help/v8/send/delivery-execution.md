---
title: Send and monitor transactional messages
description: Learn how to send and monitor transactional messages
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 084607f6-47d8-40c0-89ba-bfbb88fc2e53
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/lF4AHDlqHrKUs5Vp5ycT8aCX-EzMzJG5mdULfZIl0ZY'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Send and monitor transactional messages {#delivery-execution}

>[!BEGINSHADEBOX]

**On this page:** Learn how to send and monitor transactional messages and use the Message Center reports and monitor thresholds so that you can control the activity and smooth running of the execution instances.

>[!ENDSHADEBOX]

## Send messages{#send-transactional-msg}

Once the enrichment is complete and a delivery template has been linked to the event, the delivery is sent from the execution instance.

>[!NOTE]
>
>The transactional messages are prioritized over any other delivery.

All deliveries are grouped in the **[!UICONTROL Administration > Production > Message Center > Default > Deliveries]** folder.

By default, they are sorted into sub-folders by delivery month. This can be changed in the message template properties.

## Monitor messages {#monitor-transactional-msg}

To monitor your transactional messages, check the [delivery logs](send.md).

The transactional deliveries sent from the execution instance are synchronized back to the control instance through a technical workflow (**[!UICONTROL Message Center execution instance]**) that runs every hour.
 
>[!NOTE]
>
>The deliveries weekly accumulate the events based on the latest event update, and not on the event creation date. Therefore, when extracting transactional messaging delivery logs from the control instance, the delivery ID associated with each delivery log ID may change over time as the log is updated (for example, when an inbound bounce is received for the event).

<!--
To monitor the activity and running of the execution instance(s), see [Transactional messaging reports](transactional-messaging-reports.md).
-->

## Reporting{#reporting-transactional-msg}

Adobe Campaign offers several reports that allow you to control the activity and smooth running of the execution instances.

These Message Center reports can be accessed from the **[!UICONTROL Reports]** tab of the **control instance**. 

![Global reports page on the Reports tab with the three Message Center reports highlighted](assets/mc-reports.png)

### Message Center event history {#history-events}

The **[!UICONTROL Message Center event history]** report displays an overview of the Message Center module activity, i.e. the number of events processed and delivered as transactional messages.

When the report is opened, the information displayed by default coincides with the rate of successfully sent transactional messages. To view more levels, you can open the various nodes and place your cursor on the appropriate level to select it. 

You can view the data specific to each event type, per time period. The **[!UICONTROL Events]** column corresponds to the number of events received per control instance. The number of events transformed into personalized transactional messages is detailed in the **[!UICONTROL Sent]** column.


### Message Center processing time {#processing-time}

The **[!UICONTROL Message Center processing time]** report displays the main indicators related to the real time queue. This report can also be accessed via the **[!UICONTROL Monitoring]** tab on the control instance.

![Message Center processing time report with channel, instance and period filters, indicators and chart](assets/mc-processing-time-report.png)

You can choose to display global statistics or those relative to a particular execution instance. You can also filter the data by channel and over a specific period.

The indicators displayed in the **[!UICONTROL Indicators over the period]** section are calculated over the period selected:

* **[!UICONTROL Average queuing time]**: the average time that successfully processed events spent in Message Center. Only the processing time is taken into account.
* **[!UICONTROL Average message sending time (s)]**: the average time that successfully processed events spent in Message Center. Only the mta delivery time is taken into account.
* **[!UICONTROL Average processing time (s)]**: the average time that successfully processed events spent in Message Center. The calculation takes the processing time and the mta sending time into account.
* **[!UICONTROL Maximum number of queued events]**: maximum number of events present in the Message Center queue at any given moment.
* **[!UICONTROL Minimum number of queued events]**: minimum number of events present in the Message Center queue at any given moment.
* **[!UICONTROL Average number of queued events]**: average number of events present in the Message Center queue at any given moment.

>[!NOTE]
>
>The warning (orange) and alert (red) indicator thresholds can be configured in Adobe Campaign deployment wizard. Refer to [Monitor thresholds](#thresholds).



### Message Center service level {#service-level}

The **[!UICONTROL Message Center service level]** report displays the delivery statistics related to transactional messages as well as the breakdown of errors. You can click on an error type to display its details.

This report can also be accessed via the **[!UICONTROL Monitoring]** tab on the control instance.

You can choose to display global statistics or those relative to a particular execution instance. You can also filter the data by channel and over a specific period.

The indicators displayed in the **[!UICONTROL Indicators over the period]** section are calculated over the period selected:

* **[!UICONTROL Incoming (throughput event/h)]**: average hourly number of events entered in the Message Center queue.
* **[!UICONTROL Incoming (event vol)]**: number of events entered in the Message Center queue.
* **[!UICONTROL Outgoing (throughput msg/h)]**: average hourly number of successful outgoing Message Center events (sent by a delivery).
* **[!UICONTROL Outgoing (msg vol)]**: number of successful outgoing Message Center events (sent by a delivery).
* **[!UICONTROL Average sending time (seconds)]**: average time spent in Message Center for successfully processed events. The calculation takes the processing time and the mta sending time into account.
* **[!UICONTROL Error rate]**: number of events with errors compared to the number of events that have entered the Message Center queue. The following errors are taken into account: routing error, expired event (event that has been in the queue too long), delivery error, ignored by the delivery (quarantine, etc.).

>[!NOTE]
>
>The warning (orange) and alert (red) indicator thresholds can be configured in Adobe Campaign deployment wizard. Refer to [Monitor thresholds](#thresholds).

### Monitor thresholds {#thresholds}

You can configure the warning (orange) and alert (red) thresholds of the indicators that appear in the **Message Center service level** and **Message Center processing time** reports.

To do this, follow the steps below:

1. Open the deployment wizard on the **execution instance**, and browse to the **[!UICONTROL Message Center]** page.
1. Use the arrows to change the thresholds.

    ![Message Center configuration wizard with execution instance settings and warning and alert thresholds](assets/mc-thresholds.png)
