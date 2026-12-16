---
title: Campaign Interaction Offer spaces
description: Learn how to create Offer spaces
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: c116d86a-d3e2-47e3-a641-e2d7c8cc575c
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/TKvl7xT7fg-r5vU8jW8sg0L-Xy-mC-JEvC2WeM4hmz4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
---
# Create offer spaces{#creating-offer-spaces}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create offer spaces, set the proposition status on creation depending on the information you want to display in the offer reports, set the status on acceptance, and preview offers per space.

>[!ENDSHADEBOX]

The content of the offer catalog is configured in offer spaces. By default, the content can include the following fields: **[!UICONTROL Title]**, **[!UICONTROL Destination URL]**, **[!UICONTROL Image URL]**, **[!UICONTROL HTML content]** and **[!UICONTROL Text content]**. The field sequence is configured in the offer space.

As a **technical administrator**, you can create offer spaces in the Design environment. You need to have access to the offer space sub-folder. Once created, these offer spaces are automatically duplicated into the Live environment during offer approval.

The HTML rendering is created via a rendering function. The sequence of the fields defined in the rendering function must be identical to the sequence configured in the content.

![Offer space properties with required fields Image URL, Destination URL, Title and a matching HTML rendering function](assets/offer_space_create_009.png)

To create a new offer space, follow the steps below:

1. From the list of offer spaces, click **[!UICONTROL New]**.

   ![Offer spaces list with the New button highlighted and an Email offer space selected](assets/offer_space_create_001.png)

1. Select the channel you want to use and change the label of the offer space.

   ![Offer space Properties tab with the Label set to Email / clients and the Channel set to Email](assets/offer_space_create_002.png)

1. Check the **[!UICONTROL Enable unitary mode]** option.

1. Go to the **[!UICONTROL Content field]** window and click **[!UICONTROL Add]**.

   ![Offer space Properties with the add button next to the offer content fields list](assets/offer_space_create_003.png)

1. Go to the **[!UICONTROL Content]** node and select the fields in the following order: **[!UICONTROL Title]**, then **[!UICONTROL Image URL]**, then **[!UICONTROL HTML content]**, then **[!UICONTROL Destination URL]**.

   ![Select an expression dialog listing the Content fields, such as Image URL, Text content and Title](assets/offer_space_create_004.png)

1. Check the **[!UICONTROL Required]** option to make each field mandatory.

   >[!NOTE]
   >
   >This option is used at the preview and makes offer spaces invalid when publishing if one of the mandatory fields is missing from the offer. However, if an offer is already live on an offer space, these criteria are not taken into account.

   ![Offer content fields list with Title, Image URL, HTML content and Destination URL, all required](assets/offer_space_create_005.png)

1. Click **[!UICONTROL Edit functions]** to create a rendering function.

   These functions are used to generate offer representations on an offer space. There are several possible formats: HTML or text.
   
    **Note** -  XML format is restricted to inbound interactions which are unavailable in this version of the product. [Learn more](../start/v7-to-v8.md#gs-unavailable-features)

   ![Offer space Properties with the Edit functions link under Rendering functions highlighted](assets/offer_space_create_006.png)_

1. Go to the **[!UICONTROL HTML rendering]** tab and select **[!UICONTROL Overload the HTML rendering function]**.
1. Insert your rendering function.

   ![HTML rendering tab with the Overload the HTML rendering function option and a sample function](assets/offer_space_create_007.png)

## Offer proposition statuses {#offer-proposition-statuses}

The offer proposition status varies depending on the interactions with the targeted population. Campaign Interaction module comes with a set of values that can be applied to the offer proposition throughout its life cycle. You need to configure the platform so that the status changes when the offer proposition is created and accepted.

>[!NOTE]
>
>Status update is an **asynchronous** process. It is carried out by the tracking workflow which is triggered every hour.

### Offer status list {#status-list}

Available offer statuses are:

* **[!UICONTROL Accepted]**
* **[!UICONTROL Scheduled]**
* **[!UICONTROL Generated]**
* **[!UICONTROL Interested]**
* **[!UICONTROL Presented]**
* **[!UICONTROL Rejected]**

These values are not applied by default: they have to be configured.

>[!NOTE]
>
>The status of an offer proposition will automatically be changed to "Presented" if the offer is linked to a delivery with the "Sent" status.

### Offer status when the proposition is created {#configuring-the-status-when-the-proposition-is-created}

When an offer proposition is **created**, its status is updated. 

In the **[!UICONTROL Design]** environment, for each offer space, configure the status to apply when a proposition is created, depending on the information you want to display in the offer reports.

To do this, follow the steps below:

1. Go to the **[!UICONTROL Storage]** tab of the desired space.
1. Select the status to apply to the proposition when it is created.

   ![Storage tab with the On proposition Status list open and the Presented status being selected](assets/offer_update_status_001.png)

### Offer status when the proposition is accepted {#configuring-the-status-when-the-proposition-is-accepted}

Once an offer proposition has been **accepted**, use one of the values provided by default to configure the proposition's new status. The update is applied when a recipient clicks on a link in the offer.

To do this, follow the steps below:

1. Go to the **[!UICONTROL Storage]** tab of the desired space.
1. Select the status that you want to apply to the proposition when it is accepted.

   ![Storage tab with the On acceptance Status list open and the Accepted status being selected](assets/offer_update_status_002.png)


**Inbound interaction**

The **[!UICONTROL Storage]** tab lets you define statuses for **proposed** and **accepted** offer propositions only. For inbound interaction, the status of offer propositions should be specified directly in the URL for calling the Offer engine, rather than through the interface. This way, you will be able to specify which status to apply in other cases, for example if an offer proposition is rejected.

```xml
<BASE_URL>?a=UpdateStatus&p=<PRIMARY_KEY_OF_THE_PROPOSITION>&st=<NEW_STATUS_OF_THE_PROPOSITION>&r=<REDIRECT_URL>
```

For instance, the proposition (identifier **40004**) that matches the **Home insurance** offer displayed on the **Neobank** site contains the following URL:

```xml
<BASE_URL>?a=UpdateStatus&p=<40004>&st=<3>&r=<"http://www.neobank.com/insurance/subscribe.html">
```

As soon as a visitor clicks the offer, and therefore the URL, the **[!UICONTROL Accepted]** status (value **3**) is applied to the proposition and the visitor is redirected to a new page of the **Neobank** site to take out the insurance contract.

>[!NOTE]
>
>If you want to specify another status in the url (for example if an offer proposition is rejected), use the value corresponding to the desired status. Example: **[!UICONTROL Rejected]** = "5", **[!UICONTROL Presented]** = "1" and so on.
>
>Statuses and their values can be retrieved in the **[!UICONTROL Offer propositions (nms)]** data schema. For more on this, refer to [Create a new schema in Campaign](../dev/create-schema.md).

**Outbound interaction**

You can automatically apply the **[!UICONTROL Interested]** status to an offer proposition when the delivery contains a link. Simply add the **_urlType="11"** value to the link:

```xml
<a _urlType="11" href="<DEST_URL>">Link inserted into the delivery</a>
```

## Offer preview per space {#offer-preview-per-space}

In the **[!UICONTROL Preview]** tab, you can view the offers for which the recipient is eligible via a chosen method. In the example below, the recipient is eligible for three offer proposals via mail.

![Offer space Preview tab with three eligible offers ranked by weight and the rendered offer content](assets/offer_space_overview_002.png)

If a recipient is not eligible for any offers, this is shown in the preview.

![Offer space Preview tab showing the message No offer is eligible](assets/offer_space_overview_001.png)


The preview can ignore contexts when they are restricted to a space. This is the case when the interaction schema has been extended to add fields referenced in a space using an inbound channel. 

 For more on this, refer to this sample in [Extension example](extension-example.md).