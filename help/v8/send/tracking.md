---
title: Get started with message tracking
description: Learn more about tracking capabilities in Adobe Campaign
feature: Monitoring, Email
role: User
level: Beginner
exl-id: f3de901f-519f-42ae-846c-f20c7cb560df
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ICNcjYpWx5Pa-ZqvTcAAAIlQSi5PWwIUxSz7l9dmEKE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Get started with message tracking {#get-started-tracking}

Thanks to its tracking functionalities, Adobe Campaign enables you to track the messages sent and check the behavior of recipients: opening, clicks on links, unsubscription, and more.

This information is retrieved in the **[!UICONTROL Tracking]** tab of the profile of each recipient of the delivery. This tab presents all the URL links tracked and clicked by the recipient selected from the list. This is the accumulation of all URLs tracked in the deliveries that are still present in the delivery screen. The list can be configured and typically will contain: the URL clicked, the date and time of the click, and the document in which the URL was found.

The **delivery dashboard** is also a key tool to monitor your deliveries and potential issues during the sending of messages.

The following diagram shows the stages of the dialog between the user and the various servers.

<img src="assets/tracking-diagram.png" width="70%">

>[!NOTE]
>
>Tracking configuration is performed by Adobe for Managed Cloud Services deployments.

## Message tracking {#message-tracking}

**Tracked links**

You can track the reception of messages and the activation of the links inserted in the message content to better understand the behavior of recipients.

[Learn more about tracked links](tracked-links.md)

**URL tracking**

Tracking options can be configured by activating or deactivating tracked URLs.

[Learn more about URL tracking options](url-tracking.md)

**Tracked link personalization**

Campaign tracking capabilities allow you to add links in emails that can be personalized and that support tracking.

[Learn more about personalized links tracking](personalized-links.md)

**Tracking logs**

The **Tracking** technical workflow retrieves the tracking data once the delivery has been sent and tracking activated. This data can be found in the Tracking tab of your delivery.

[Learn more about tracking logs](tracking-logs.md)

**Testing tracking**

Before sending your messages with your tracking, you can test the tracking on your mirror page, email logs and links.

[Learn more about testing tracking](testing-tracking.md)

## Tracking reports {#tracking-reports}

**Tracking statistics**

This report provides statistics on opens, clicks and transactions and lets you track the marketing impact of the delivery.

[Learn more about tracking reports](../reporting/delivery-reports.md#tracking-indicators)

**URLs and click streams**

This report shows the list of pages visited following a delivery.

[Learn more about URLs and click streams](../reporting/delivery-reports.md#urls-and-click-streams)

**Person/people and recipients**

Better understand the tracking difference between a person/people and a recipient in Adobe Campaign with this example.

[Learn more about targeted persons and recipients](../reporting/metrics-calculation.md#targeted-persons---recipients)

**Tracking indicators**

This report combines the key indicators for tracking the behavior of recipients upon receiving the delivery such as open, click-through rates and click streams.

[Learn more about tracking indicators](../reporting/delivery-reports.md#tracking-indicators)

**Indicator calculation**

The different tables give you the list of indicators used in the different reports and their calculation formula depending on the delivery type.

[Learn more about indicator calculation](../reporting/metrics-calculation.md)


