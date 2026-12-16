---
title: Configure tracked links
description: Learn how to configure tracked links in deliveries
feature: Monitoring
role: User, Developer
level: Beginner
exl-id: ed88e1d6-c0d5-4a85-9f3e-be670f4bcc10
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/VeDV3OsmWKOlAGNhUiDb5uDmjX0lXWa1RnA3KHm6F-w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Configure tracked links {#how-to-configure-tracked-links}

>[!BEGINSHADEBOX]

**On this page:** Learn how to display URLs, set the tracking mode and category of each link, and enclose URLs in delimiters so that you can track recipient behavior and avoid broken links.

>[!ENDSHADEBOX]

For each delivery, you can track the reception of messages and the activation of the links inserted in the message content. This lets you track the behavior of recipients following the delivery actions which they were targeted by.

>[!NOTE]
>
>The links in email content that contain personalization need specific syntax to be tracked. Learn more about how to add links in emails that can be personalized and that support tracking in [Track personalized links](personalized-links.md).

Message tracking is enabled by default. To personalize how URLs are tracked, follow the steps below:

1. Select the **[!UICONTROL Display URLs]** option in the lower section of the delivery assistant, under the message content.

   ![Delivery HTML content with the Display URLs option below the content, not yet selected](assets/s_ncs_user_email_del_display_urls.png)

   When you select a URL from the tracked URLs list, it is highlighted in the delivery content - except for the link in the mirror page and the unsubscription link that are provided by default.

   ![Tracked URLs list with a selected URL and its matching link highlighted in the delivery content](assets/s_ncs_user_email_del_show_urls.png)

1. For each URL of the message, select whether or not to activate tracking.

   >[!IMPORTANT]
   >
   >When the URL of the link is used as a label, it is recommended to deactivate tracking to avoid risks of rejection due to phishing.
   >
   >For example, if the www.adobe.com URL is inserted into the message and tracking activated on it, the content of the hypertext link will be modified to https://nlt.adobe.net/r/?id=xxxxxx. This means that it could be considered as fraudulent by recipient message clients.

1. If needed, change the tracking label, double-click the label and enter a new one.

   >[!NOTE]
   >
   >The labels of the tracked URLs and the labels can be modified to simplify the reading of information when tracking deliveries. Two URLs or two labels with the same name will be added together when calculating the click count.

1. If needed, change the tracking mode, select a new mode in the **[!UICONTROL Tracking]** column which matches the targeted link, as shown below:

   ![Tracking column drop-down listing the tracking modes for a URL, from Enabled to Mirror page](assets/s_ncs_user_select_tracking_mode.png)

   For each individual URL, you can set tracking mode to one of these values:

   * **[!UICONTROL Enabled]**: activates tracking on this URL.
   * **[!UICONTROL Not tracked]**: deactivates tracking on this URL.
   * **[!UICONTROL Always enabled]**: always activates tracking of this URL. This information is saved so that the next time, if the URL appears again in a future message content, its tracking is automatically activated.
   * **[!UICONTROL Never tracked]**: never activates tracking of this URL. This information is saved so that the next time, if the URL appears again in a future message, its tracking is automatically deactivated.
   * **[!UICONTROL Opt-out]**: considers this URL as an opt-out or unsubscription URL.
   * **[!UICONTROL Mirror page]**: considers this URL to be a mirror page URL.

1. In addition, you can select a category for each tracked URL in the drop-down list of the **[!UICONTROL Category]** column. These categories can be displayed in reports, as for example in the **[!UICONTROL URLs and click streams]** report (see [URLs and click streams](../reporting/delivery-reports.md#urls-and-click-streams)). Categories are defined in a specific enumeration: **[!UICONTROL urlCategory]**. Learn more about how to work with enumerations in [Manage enumerations](../config/enumerations.md).

## Best practices for URL delimiters {#url-delimiters}

We strongly recommend that you enclose URLs in delimiters in the **[!UICONTROL Text content]** tab before applying the tracking formula. The URL delimiters that you enter in this tab are used by Adobe Campaign to identify URLs within character strings. You can use these pairs of delimiters:

* Parentheses ( )
* Brackets [ ]
* Braces { }

In this example, the URL https://www.adobe.com is followed by a semicolon. The semicolon may be interpreted by recipient email clients as a part of the URL. As a result, the link may be broken. To avoid this issue, you can enclose the URL in delimiters in one of these ways:

* (https://www.adobe.com);
* [https://www.adobe.com];
* {https://www.adobe.com};
