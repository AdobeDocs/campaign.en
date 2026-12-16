---
title: Quarantine management in Campaign
description: Understand quarantine management in Adobe Campaign
feature: Profiles, Monitoring
role: User, Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 220b7a88-bd42-494b-b55b-b827b4971c9e
TQID: 'https://experienceleague.adobe.com/Qn4CWccz3NcanKq9l-Awt0N9JiVzWoyPMxhqs9TrOVA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Quarantine {#quarantine-management}

>[!BEGINSHADEBOX]

**On this page:** Learn how quarantine differs from the denylist, why an email, phone, or device is quarantined, and how to access and remove quarantined addresses so that you avoid being added to the denylist by internet access providers.

>[!ENDSHADEBOX]

Adobe Campaign manages a list of quarantined addresses for online channels (email, SMS, push notification). Some internet access providers automatically consider emails as spam if the rate of invalid addresses is too high. Quarantine therefore allows you to avoid being added to the denylist by these providers. Moreover, quarantines help reducing SMS sending costs by excluding erroneous phone numbers from deliveries.

When their address or phone number is quarantined, recipients are excluded from the target during delivery analysis: you will not be able to send marketing messages, including automated workflow emails, to those contacts. If those quarantined addresses are also present in lists, they will be excluded when sending to those lists. An email address can be quarantined, for example, when the mailbox is full, if the address does not exist, or if the email server is unavailable.

<!--For more on best practices to secure and optimize your deliveries, refer to [this page](../start/delivery-best-practices.md).-->

## Quarantine versus denylist

**Quarantine** applies only to an **address**, a **phone number**, or a **device token**, but not to the profile itself. For example, a profile whose email address is quarantined can update their profile and enter a new address, and could then be targeted by delivery actions again. Likewise, if two profiles happen to have the same phone number, they will both be affected if the number is quarantined. The quarantined addresses or phone numbers are displayed in the [exclusion logs](#delivery-quarantines) (for a delivery) or in the [quarantine list](#non-deliverable-bounces) (for the entire platform).

>[!NOTE]
>
>When recipients report your message as spam or reply to an SMS message with a keyword such as "STOP", their address or phone number is quarantined as **[!UICONTROL Denylisted]**. Their profile is updated accordingly.

On the other hand, **profiles** can be on the **denylist**, such as after an unsubscription (opt-out), for a given channel: this implies that they are no longer targeted by any delivery. As a consequence, if a profile on the denylist for the email channel has two email addresses, both addresses will be excluded from delivery. You can check if a profile is on the denylist for one or more channels in the **[!UICONTROL No longer contact]** section of the profile's **[!UICONTROL General]** tab. [Learn more](../audiences/view-profiles.md)

>[!NOTE]
>
>Unsubscribed recipients through the ["mailto" List-Unsubscribe method](https://experienceleague.adobe.com/en/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations#mailto-list-unsubscribe){target="_blank"} are not sent to quarantine. They are either unsubscribed from the [service](../start/subscriptions.md) associated with the delivery, or sent to the denylist (visible in the profile's **[!UICONTROL No longer contact]** section) if no service was defined for the delivery.

<!--For the mobile app channel, device tokens are quarantined.-->

## Why is an email, phone or device sent to quarantine {#quarantine-reason}

Adobe Campaign manages quarantine according to the type of delivery failure and its reason. These are assigned during error message qualification. Learn more about delivery failure management [on this page](delivery-failures.md).

Two types of errors can be captured:

* **Hard error**: the email address, phone number or device is immediately sent to quarantine.
* **Soft error**: soft errors increment an error counter, and might quarantine an email, phone number or device token. Campaign performs [retries](delivery-failures.md#retries): when the error counter reaches the limit threshold, the address, phone number or device token is quarantined. [Learn more](delivery-failures.md#retries).

In the list of quarantined addresses, the **[!UICONTROL Error reason]** field indicates why the selected address was placed in quarantine. [Learn more](#non-deliverable-bounces).


If a user qualifies an email as spam, the message is automatically redirected towards a technical mailbox managed by Adobe. The user's email address is then automatically sent to quarantine with the **[!UICONTROL Denylisted]** status. This status refers to the address only, the profile is not on the denylist, so that the user continues receiving SMS messages and push notifications. Learn more about Feedback loops in the [Delivery Best Practices Guide](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/transition-process/infrastructure.html#feedback-loops){target="_blank"}.

>[!NOTE]
>
>Quarantine in Adobe Campaign is case sensitive. Make sure to import email addresses in lower case, so that they are not retargeted later on.

## Soft error management {#soft-error-management}

As opposed to hard errors, soft errors do not send an address to quarantine immediately, but instead they increment an error counter. When the error counter reaches the limit threshold, the address is quarantined. Learn more about retries and error types in [Understanding delivery failures](delivery-failures.md).

The error counter is reinitialized if the last significant error occurred more than 10 days ago. The address status then changes to **[!UICONTROL Valid]** and it is deleted from the list of quarantines by the **[!UICONTROL Database cleanup]** workflow. [Learn more about technical workflows](../config/workflows.md).

## Access quarantined addresses {#access-quarantined-addresses}

Quarantined addresses can be displayed for a specific delivery or for the entire platform.

### Quarantines for a delivery{#delivery-quarantines}

Quarantined addresses are listed during the delivery preparation phase, in the delivery logs of the delivery dashboard.

For each delivery, you can also check the **[!UICONTROL Delivery summary]** report: it shows the number of addresses in quarantine in the delivery target, and displays:

* The number of addresses placed in quarantine during the delivery analysis,
* The number of addresses placed in quarantine following the delivery action.

Learn more about delivery reports in [Get started with Adobe Campaign reporting tools](../reporting/gs-reporting.md).

### Non deliverable and bounce addresses{#non-deliverable-bounces}

To view the list of quarantined addresses **for the entire platform**, Campaign Administrators can browse to  **[!UICONTROL Administration > Campaign Management > Non deliverables Management > Non deliverables and addresses]**. This section lists quarantined elements for **email**, **SMS** and **Push notification** channels.  

![Quarantined address record with Quarantine status, error reason, error text and the delivery action](assets/tech-quarantine.png) 

>[!NOTE]
>
>The number of quarantines increases with time. For example, if the lifetime of an email address is considered to be three years and the recipients table increases by 50% each year, the increase in quarantines can be calculated as follows:
>
>End of Year 1: (1&#42;0.33)/(1+0.5)=22%.
>
>End of Year 2: ((1.22&#42;0.33)+0.33)/(1.5+0.75)=32.5%.

In addition, the **[!UICONTROL Non-deliverables and bounces]** built-in report, available from the **Reports** section of this home page, displays information about the addresses in quarantine, the types of error encountered, and a failure breakdown by domain. You can filter data for a specific delivery, or customize this report as needed.

Learn more about bounce addresses in the [Deliverability Best Practice Guide](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/metrics-for-deliverability/bounces.html){target="_blank"}.

### Quarantined email address {#quarantined-recipient}

You can look up the status of the email address of any recipient. 

To do this, select the recipient profile and click the **[!UICONTROL Deliveries]** tab. For all deliveries to that recipient, you can find out whether the address failed, was quarantined during analysis, etc. 

For each folder, you can display only the recipients whose email address is in quarantine, with the **[!UICONTROL Quarantined email address]** built-in filter, as below:

![Recipient list Filters menu with the Quarantined email address built-in filter highlighted](assets/quarantine-filter.png) 


## Remove a quarantined address {#remove-a-quarantined-address}

### Automatic updates {#unquarantine-auto}

Addresses that match specific conditions are automatically deleted from the quarantine list by the **[!UICONTROL Database cleanup]** built-in workflow.

The addresses are automatically removed from the quarantine list in the following cases:

* Addresses in a **[!UICONTROL With errors]** status will be removed from the quarantine list after a successful delivery.
* Addresses in a **[!UICONTROL With errors]** status will be removed from the quarantine list if the last soft bounce occurred more than 10 days ago. For more on soft error management, see [Soft error management](#soft-error-management).
* Addresses in a **[!UICONTROL With errors]** status that bounced with the **[!UICONTROL Mailbox full]** error will be removed from the quarantine list after 30 days.

Their status then changes to **[!UICONTROL Valid]**.

>[!CAUTION]
>
>Recipients with an address in a **[!UICONTROL Quarantine]** or **[!UICONTROL Denylisted]** status will never be removed, even if they receive an email.

### Manual updates {#unquarantine-manual}

You can also manually remove an address from the quarantine list. To manually remove an address from quarantine, you can change its status to **[!UICONTROL Valid]** from the **[!UICONTROL Administration > Campaign Management > Non deliverables Management > Non deliverables and addresses]** node.

![Address record with the Status drop-down list open and the Valid status selected to remove it from quarantine](assets/tech-quarantine-status.png)

### Bulk updates {#unquarantine-bulk}

You might need to perform bulk updates on the quarantine list in specific situations, such as an ISP outage during which emails are wrongly marked as bounces because they cannot be successfully delivered to their recipient.

To perform a bulk update:

1. Create a workflow and add a query on the quarantine table (**[!UICONTROL nms:address]**) to filter impacted recipients
2. Use query conditions to identify addresses that should be unquarantined, such as:
   * **Email domain (@domain)** equals the affected ISP domain(s)
   * **Update status (@lastModified)** within the timeframe of the outage
   * **Status (@status)** equals quarantine status
3. Add an **[!UICONTROL Update data]** activity to set the address status to **[!UICONTROL Valid]**

The addresses will then be automatically removed from the quarantine list by the **[!UICONTROL Database cleanup]** workflow and can be included in future deliveries.

## Related topics

* [Understanding delivery failures](delivery-failures.md) - Learn about the different types of delivery failures and how Campaign handles bounces
* [Monitor deliveries](delivery-dashboard.md) - Access delivery logs and monitor delivery performance
* [Delivery best practices](../start/delivery-best-practices.md) - Best practices for maintaining good deliverability and avoiding quarantines

