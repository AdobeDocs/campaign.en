---
title: Campaign Interaction Offer catalog
description: Learn how to create an offer catalog
feature: Interaction, Offers
role: Developer
level: Beginner
exl-id: 911096e2-0307-46a8-873c-ee2248b8e3e8
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/mEif2EAPpb8XtjHY-eWxEfnRS-zdx5ezYI1Td9JPbG0'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
---
# Create an offer catalog

>[!BEGINSHADEBOX]

**On this page:** Learn how to create offer categories with eligibility dates and add a fallback category so that the recipient will receive at least one offer from this category if no higher weight offer is available.

>[!ENDSHADEBOX]

As an **Offer manager**, you are responsible for creating the offer catalog.

An offer catalog is associated to a single pre-existing environment. Offers in this catalog can only be associated with the spaces specified in this same environment.

Before creating your offers, you must first specify an [environment](interaction-env.md) which contains all the characteristics (eligibility, constraints on the target, presentation rules) of a set of offers, sorted into categories, as well as the list of their spaces.

## Create offer categories{#creating-offer-categories}

Offers are organized into categories/sub-categories. Categories are created in the **[!UICONTROL Design]** environment, and deployed automatically in the **[!UICONTROL Live]** environment (i.e. made available) when the offers they contain are approved. The **[!UICONTROL Design]** environment contains a default category to receive all offers. Sub-categories can be created to add hierarchy to the catalog offers.

For each category, you can define **eligibility dates**, which is the period during which the offers contained in the category can be presented to their target. You can also adjust the weight of a category to prioritize the offer presentation.

To create a new category, follow the steps below:

1. Browse to the **[!UICONTROL Offer catalog]** folder.

   ![Explorer tree with the Offer catalog folder selected under Offers - design and Environment - Recipient](assets/offer_cat_create_001.png)

1. Right click and select **[!UICONTROL Create a new "Offer category" folder]** from the drop-down list.

   ![Context menu on Offer catalog with the Create a new Offer category folder option highlighted](assets/offer_cat_create_002.png)

1. Re-name the category. You can edit the label later using the **[!UICONTROL General]** tab.

   ![New category folder named Neobank - Personal banking in the Offer catalog tree, ready to rename](assets/offer_cat_create_003.png)

   >[!NOTE]
   >
   >Repeat these steps to create as many categories as necessary.

   Thereafter, as needed you can:

    * Assign eligibility dates from the **[!UICONTROL Eligibility]** tab.
    
      ![Eligibility tab with Start date and End date fields, a calendar open and the Edit query link for target filters](assets/offer_cat_create_004.png)

    * **[!UICONTROL Edit query]** to apply filters to the offer target.

    * A recap of the eligibility rules. To view them, click the **[!UICONTROL Schedule and eligibility rules of the offer]** link.

## Add a fallback category

In order to ensure that all recipients receive an offer proposition, it is possible to systematically add one or various offer categories in the recommendations. 

These fallback offers must have a low (but non-null) weight, so that they are only taken into account if no higher weight offer is eligible. 

In addition, there must be no presentation rule applied to these offers to ensure that they are always included in the recommendations. This means that, during a proposition, if no higher weight offer is available, the recipient will receive at least one offer from this category.

To include a fallback category in the recommendations, follow the steps below:

1. Browse to your offer catalog.
1. Click the **[!UICONTROL Eligibility]** tab and select the **[!UICONTROL Always include this category in the recommendations]** option.
1. Click **[!UICONTROL Save]**.

   ![Category Eligibility tab with Always include this category in the recommendations selected](assets/offer_cat_default_001.png)
