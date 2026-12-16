---
title: Monitor your deliveries in Campaign UI
description: Learn how to access the list of deliveries and use the delivery dashboard to monitor your deliveries
feature: Monitoring
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 254765d3-f664-4200-9a70-f8876f2b2933
TQID: 'https://experienceleague.adobe.com/pkDQp2NsMTR2iy9QsA3NjxJs-h-wud0pKdqOuE3foIs'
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
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Monitor your deliveries in Campaign UI {#delivery-dashboard}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use the delivery list, the delivery dashboard tabs, and troubleshooting for slow deliveries so that you can monitor your deliveries and eventual issues encountered during the sending of messages.

>[!ENDSHADEBOX]

Monitoring your deliveries is essential to ensure your campaigns are efficient and reach your customers. Adobe Campaign provides you with tools to access your deliveries and monitor their performance through the delivery list and the delivery dashboard.

## Access the list of deliveries {#list-of-deliveries}

You can access deliveries from the delivery list, via the **[!UICONTROL Campaign Management > Deliveries]** node of the tree.

![Deliveries list under Campaign Management with status and message counts, and the selected delivery dashboard below](assets/deliveries-list.png)

By default, the list of deliveries contains the names and statuses of the deliveries created in the selected node. It also shows the number of messages to send, processed and sent with success.

* The number of **[!UICONTROL Messages to send]** corresponds to the number of recipients targeted after analysis and prior to delivery.
* The number of messages in the **[!UICONTROL Success]** column corresponds to the number of messages sent by the server and received by the recipients.
* The number of **[!UICONTROL Processed]** messages corresponds to the number of messages received plus the number of messages with errors.

>[!NOTE]
>
>For large deliveries, you may wish to update these values. To do this, select the delivery in question and then right-click it. Select **[!UICONTROL Action > Recompute delivery and tracking indicators...]** and then use the assistant to update this information.

## Delivery dashboard overview {#delivery-dashboard-overview}

The **delivery dashboard** is key to monitor your deliveries and eventual issues encountered during the sending of messages.

It allows you to retrieve information on a delivery and edit it if necessary. Note that tab contents may no longer be changed once the delivery has been sent.

Here is the information you can monitor using the several tabs that are available in the dashboard:

* [Delivery summary](#delivery-summary)
* [Delivery reports](#delivery-reports)
* [Delivery logs, mirror pages, exclusions](#delivery-logs-and-history)
* [Delivery tracking logs and history](#tracking-logs)
* [Delivery rendering](#delivery-rendering)
* [Delivery audit](#delivery-audit-)

![Delivery dashboard Summary tab with to send, processed and success figures, status and email configuration](assets/s_ncs_user_del_details.png)

**Related topics:**

* [Understand delivery failures](delivery-failures.md)
* [Quarantine management](quarantines.md)
* [Delivery best practices](../start/delivery-best-practices.md)
* [Managing deliverability](about-deliverability.md)

## Delivery summary {#delivery-summary}

The **[!UICONTROL Summary]** tab contains the characteristics of the delivery: delivery status, channel used, information about the sender, subject, information concerning execution.

## Delivery reports {#delivery-reports}

The **[!UICONTROL Reports]** link, which is accessible from the **[!UICONTROL Summary]** tab, lets you look at a set of reports related to the delivery action: general delivery report, detailed report, delivery report, distribution of failed messages, opening rate, clicks and transactions, etc.

The contents of this tab can be configured according to your requirements. For more on delivery reports, refer to [Adobe Campaign built-in delivery reports](../reporting/delivery-reports.md).

![Reports view of the delivery Summary tab listing the available delivery reports](assets/delivery-report.png)

## Delivery logs, history and exclusions {#delivery-logs-and-history}

The **[!UICONTROL Delivery]** tab gives a history of the occurrences in this delivery. It contains the delivery logs, i.e. the list of messages sent and their status and the associated messages.

For a delivery, you can display (for example) only recipients with a failed delivery or an address in quarantine. To do this, click the **[!UICONTROL Filters]** button and select **[!UICONTROL By state]**. Then select the state in the drop-down list. Various statuses are listed in the [delivery statuses page](delivery-statuses.md).

>[!NOTE]
>
>The list displaying the delivery logs can be customized, as any list in Campaign. You can, for example, add a column to know which IP address sent each email in a delivery. For more on configuring list display, refer to [Manage and customize lists](../config/ui-settings.md#customize-lists).

![Delivery tab Logs sub-tab with the Status filter drop-down listing the delivery log statuses](assets/s_ncs_user_delivery_delivery_tab.png)

The **[!UICONTROL Display the mirror page for this message...]** link lets you view the mirror page for the contents of the delivery selected from the list in a new window.

The mirror page is available only for deliveries for which HTML content has been defined. For more on this, refer to [Link to the mirror page](mirror-page.md).

![Delivery logs list with the Display the mirror page for this message link highlighted](assets/s_ncs_user_wizard_miror_page_link.png)

## Delivery tracking logs and history {#tracking-logs}

The **[!UICONTROL Tracking]** tab lists the tracking history for this delivery. This tab displays tracking data for the messages sent, i.e. all URLs subject to tracking by Adobe Campaign. The tracking data is updated hourly.

>[!NOTE]
>
>If tracking is not enabled for a delivery, this tab is not displayed.

Tracking configuration is performed at the appropriate stage in the delivery assistant. See [How to configure tracked links](tracking.md).

**[!UICONTROL Tracking]** data is interpreted in the delivery reports. See [Adobe Campaign built-in delivery reports](../reporting/delivery-reports.md).

![Tracking tab Logs sub-tab listing tracked opens and clicks with date, label, type and recipient](assets/s_ncs_user_delivery_tracking_tab.png)

## Inbox rendering {#delivery-rendering}

The **[!UICONTROL Inbox rendering]** tab allows you to preview the message in the different contexts in which it may be received and check the compatibility in major desktops and applications.

This way, you can make sure that your message will be displayed to the recipients in an optimal way on a variety of web clients, web mails and devices.

For more on inbox rendering, refer to [Inbox rendering in Campaign](inbox-rendering.md)


## Delivery audit {#delivery-audit-}

The **[!UICONTROL Audit]** tab contains the delivery log and all the messages concerning the proofs.

The **[!UICONTROL Refresh]** button lets you update the data. Use the **[!UICONTROL Filters]** button to define a filter on the data.

Special icons enable you to identify errors or warnings. See [Delivery analysis](delivery-analysis.md).

The **[!UICONTROL Proofs]** sub-tab lets you view the list of proofs that have been sent.

![Audit tab Proofs sub-tab listing the proofs sent for the delivery with messages to send, processed and success](assets/s_ncs_user_delivery_log_tab.png)

You can modify the information displayed in this window (and that of the **[!UICONTROL Delivery]** and **[!UICONTROL Tracking]** tabs) by selecting the columns to be displayed. To do this, click the **[!UICONTROL Configure list]** icon located in the lower right-hand corner. For more on configuring list display, refer to [Manage and customize lists](../config/ui-settings.md#customize-lists).

## Delivery dashboard synchronization {#delivery-dashboard-synchronization}

From your delivery dashboard, you want to check the processed messages and delivery logs to be sure that your delivery was successfully sent.

Some indicators or status can be incorrect or not up-to-date, this may be resolved with the following solutions:

* If your delivery status is incorrect, check that all necessary approvals have been done for this delivery or that the **[!UICONTROL operationMgt]** and **[!UICONTROL deliveryMgt]** technical workflows are running without errors. 

* If your delivery counter does not match your delivery, try to recompute the indicators by right-clicking the relevant delivery in the Adobe Campaign explorer and selecting **[!UICONTROL Actions]** > **[!UICONTROL Recompute delivery and tracking indicators]** to resynchronize. For more information on tracking indicators, refer to this [section](../reporting/delivery-reports.md#tracking-indicators).

You can also track your deliveries with different reports via the delivery dashboard. For more on this, refer to this [section](../reporting/delivery-reports.md).

>[!NOTE]
>
>As a Campaign v8 Managed Cloud Services user, the infrastructure is monitored and managed by Adobe. If you experience persistent issues with delivery indicators or dashboard synchronization, contact Adobe Customer Care.

## Troubleshooting slow deliveries {#troubleshooting-slow-deliveries}

If your delivery seems to take longer than usual after clicking the **[!UICONTROL Send]** button, check the following potential causes:

### IP address reputation issues

Some email providers might have added your IP addresses to a denylist. Check your delivery logs (broadlogs) in the **[!UICONTROL Delivery]** tab for bounce messages indicating reputation issues. Consult the [deliverability monitoring](monitoring-deliverability.md) section for guidance on reputation management.

### Delivery size and complexity

Your delivery might be too large to be processed quickly. This may occur with:

Heavy JavaScript personalization that requires significant data processing for each recipient.

Delivery weighing more than 60 kilobytes due to large HTML content, embedded images, or extensive personalization.

Refer to [Delivery best practices](../start/delivery-best-practices.md) to learn about content guidelines and personalization best practices. The recommended maximum size is about 35KB for optimal performance.

### System performance

System issues can prevent servers from processing deliveries efficiently. If you suspect performance issues, check the delivery logs for timeout errors or communication issues.

>[!NOTE]
>
>As a Campaign v8 Managed Cloud Services user, server infrastructure monitoring is managed by Adobe. If you experience persistent performance issues with delivery sending, contact Adobe Customer Care with your delivery logs.
