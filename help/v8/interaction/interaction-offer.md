---
title: Campaign Interaction Offer
description: Learn how to create an offer
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 4dc2008d-681c-4a79-8fc8-c270c9224ab9
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RcdMeKFZIeitseKyZb72sz6O1y7lhtwajxwAr5V9vLo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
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
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Create an offer

>[!BEGINSHADEBOX]

**On this page:** Learn how to create an offer, set its eligibility period and filters, assign weights to enable the engine to decide between several offers, define its content, and preview it.

>[!ENDSHADEBOX]

To create an offer, follow the steps below:

1. Browse to the **[!UICONTROL Campaigns]** tab and click the **[!UICONTROL Offers]** link.

1. Click the **[!UICONTROL Create]** button.

1. Change the label and select the category the offer should belong to.

1. Click **[!UICONTROL Save]** to create the offer.

   The offer is available in the platform and its content can be configured.

## Eligibility settings 

You can now use the **[!UICONTROL Eligibility]** tab to define:

* The eligibility period of the offer. [Learn more](#eligibility-period)
* Filters on the offer target population. [Learn more](#filters-on-the-target)
* The offer weight. [Learn more](#offer-weight)

### Offer eligibility period{#eligibility-period}

In the **[!UICONTROL Eligibility]** tab of the offer, define the eligibility period of the offer. Use the drop-down lists to select a start and an end date in the calendar.

![Eligibility tab with the start and end date drop-down calendar for the offer eligibility period.](assets/offer_eligibility_create_002.png)

Outside of this period, the offer will not be selected. If you have also configured eligibility dates for the offer category, the most restrictive period will apply.

### Add filters on the target {#filters-on-the-target}

In the **[!UICONTROL Eligibility]** tab of the offer, apply filters to the offer target.

To do this, click the **[!UICONTROL Edit query]** link and select the filter you want to apply. 

![Select targeting filtering conditions wizard, opened from the Edit query link in the Eligibility tab.](assets/offer_eligibility_create_003.png)

If pre-defined filters have been created already, you can select them from the list of user filters. [Learn more](interaction-predefined-filters.md)

![User filters list in the targeting wizard, with the selected filter applied and a preview of matching recipients.](assets/offer_eligibility_create_004.png)

### Set the offer weight {#offer-weight}

To enable the engine to decide between several offers that the target is eligible for, you need to assign one or more weights to the offer. You can also apply filters to the target if necessary or restrict the offer space which the weight will apply to. An offer with a more significant weight will be preferred over an offer with less weight.

You can configure multiple weights for the same offer, for example to distinguish sub-periods, specific targets or even an offer space.

For example, an offer can have a weight of A for contacts aged 18 to 25 and a weight of B for contacts above that range. If an offer is eligible all summer, it can also have a weight of A in July and a weight of B in August.

>[!NOTE]
>
>The assigned weight can be temporarily modified according to the parameters of the category the offer belongs to. [Learn more](interaction-offer-catalog.md#creating-offer-categories)

To create a weight in an offer, apply the following steps:

1. In the **[!UICONTROL Eligibility]** tab of the offer, click **[!UICONTROL Add]**.

   ![Eligibility tab with the Add button opening the Weight dialog to create an offer weight.](assets/offer_weight_create_001.png)

1. Change the label and assign a weight. The default value is 1.

   ![Weight dialog with the Label field and the Weight value in the Arbitration section.](assets/offer_weight_create_006.png)

   >[!CAUTION]
   >
   >If no weight is entered (0), the target will not be considered eligible for the offer.

1. If you want the weight to apply for a given period, define eligibility dates.

   ![Weight dialog with Start date and End date set in the Eligibility dates section.](assets/offer_weight_create_002.png)

1. If necessary, restrict the weight to a specific offer space. 

   ![Weight dialog with the Offer space drop-down listing the spaces to which the weight can be restricted.](assets/offer_weight_create_003.png)

1. Apply a filter to a target.

   ![Weight dialog with the Edit query link in Filters on the target highlighted.](assets/offer_weight_create_004.png)

1. Click **[!UICONTROL OK]** to save the weight.

   ![Eligibility tab weight table listing the new Premium weight with its dates and filter.](assets/offer_weight_create_005.png)

   >[!NOTE]
   >
   >If a target is eligible for multiple weights for a selected offer, the engine keeps the best (highest) weight. When calling up the Offer engine, an offer is selected a maximum of once per contact.

### Summary of offer eligibility rules {#a-summary-of-offer-eligibility-rules}

Once configuration is complete, a summary of the eligibility rules will be available on the offer dashboard.

To view it, click the **[!UICONTROL Schedule and eligibility rules]** link.

![Offer dashboard with the Schedule and eligibility rules link highlighted.](assets/offer_eligibility_create_005.png)

## Create the offer content {#creating-the-offer-content}

Use the **[!UICONTROL Content]** tab to define the offer content.

   ![Content tab of the offer with Title, Destination URL, Image URL fields and the HTML content editor.](assets/offer_content_create_001.png)

1. Define the various parameters of the offer content.

    * **[!UICONTROL Title]**: Specify the title that you would like to make appear in your offer. Warning: this is not referring to the offer's label, which is defined in the **[!UICONTROL General]** tab.
    * **[!UICONTROL Destination URL]**: specify your offer's URL. It must start with "http://" or "https://".
    * **[!UICONTROL Image URL]**: specify a URL or an access path to the image of your offer.
    * **[!UICONTROL HTML content]** / **[!UICONTROL Text content]**: enter the body of your offer in the tab you would like. To generate tracking, the **[!UICONTROL HTML content]** must be composed of HTML elements that can be enclosed in a `<div>` type element. For example, the result of a `<table>` element in the HTML page will be as follows:

   ```xml
      <div> 
       <table>
        <tr>
         <th>Month</th>
         <th>Savings</th>   
        </tr>   
        <tr>    
         <td>January</td>
         <td>$100</td>   
        </tr> 
       </table> 
      </div>
   ```

   Learn how to define the acceptance URL in [Offer status when the proposition is accepted](interaction-offer-spaces.md#configuring-the-status-when-the-proposition-is-accepted).

   ![Content tab filled in with a title, destination URL and image URL, plus the Content definitions link.](assets/offer_content_create_002.png)

   To find the required fields as they were defined during offer space configuration, click the **[!UICONTROL Content definitions]** link to display the list. [Learn more](interaction-offer-spaces.md)

   ![Content definitions dialog listing, for each offer space, the required content fields.](assets/offer_content_create_003.png)

   In this example, the offer must include a title, an image, HTML content and a destination URL.

## Preview the offer {#previewing-the-offer}

Once the offer content is configured, you can preview the offer as it will appear for its recipient. 

To do this:

1. Click the **[!UICONTROL Preview]** tab.

   ![Preview tab of the offer, listing the representations to preview for each offer space.](assets/offer_preview_create_001.png)

1. Select the representation of the offer you want to view.

   ![Preview tab with the Email /clients representation expanded to show the rendered offer content.](assets/offer_preview_create_002.png)

1. If you have personalized the offer content, select the offer target to view personalization.

<!--
## Create a hypothesis on an offer {#creating-a-hypothesis-on-an-offer}

You can create hypotheses on your offer propositions. This lets you determine the impact of your offers on purchases carried out for the product concerned.

>[!NOTE]
>
>These hypotheses are carried out via Response Manager. Please check your license agreement.

Hypotheses carried out on an offer proposition are referenced in their **[!UICONTROL Measure]** tab.

Creating hypotheses is detailed in [this page](../../automation/response/about-response-manager.md).
-->

## Approve and activate an offer{#approve-offers}

You can now approve and activate the offer to make it available in the **Live** environment.

For more on this, refer to [Approving offer content](approving-and-activating-an-offer.md#approving-offer-content).

## Manage offer presentation{#offer-presentation}

Campaign lets you control the flow of offer propositions using presentation rules. These rules, which are specific to Campaign Interaction, are **typology rules**. They let you exclude offers based on the history of propositions already made to a recipient. They are referenced in the environment.

For more on this, refer to [Managing offer presentation](managing-offer-presentation.md).

## Offer simulation

The **Simulation** module lets you test the distribution of offers belonging to a category or an environment before sending your proposition to recipients.

Simulation takes into account the contexts and eligibility rules previously applied to offers and their presentation rules. This lets you test and refine various versions of your offer proposition without actually using an offer or over/under soliciting a target, since simulation has no impact on the targeted recipients.

For more on Offer simulation, refer to [About offers simulation](about-offers-simulation.md).
