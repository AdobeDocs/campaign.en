---
title: Campaign Interaction Offer pre-defined filters
description: Learn how to create pre-defined filters
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 092262c7-768c-4e86-9b2b-c52516f6a030
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/XWkWbgrMASz-9FfrXC23tTwiw54oQH5U4iWM9fa2FDQ'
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Create pre-defined filters{#creating-pre-defined-filters}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create pre-defined filters by choosing a field, an operator and a value, and previewing the result, so that you can define eligibility rules that are easily re-used during offer creation.

>[!ENDSHADEBOX]

 Create pre-defined filters to define eligibility rules for the target population that can easily be re-used during offer creation. They are specific to each environment and take the offer parameters into account.

>[!NOTE]
>
>Adobe Campaign Web UI offers you a user-friendly interface to effortlessly manage and customize predefined filters to meet your specific needs. Create once and save for future use. To learn more about Pre-defined filters for Web UI, please refer to the [Adobe Campaign Web UI documentation](https://experienceleague.adobe.com/en/docs/campaign-web/v8/start/predefined-filters){target=_blank}.


To create a pre-defined filter, apply the following process:

1. Browse to the **[!UICONTROL Administration]** folder and select **[!UICONTROL Pre-defined offer filters]**.

   ![Offers - design tree with the Predefined offer filters node selected under Administration](assets/offer_filter_create_005.png)

1. Click **[!UICONTROL New]**.

   ![Predefined offer filters list with the New button highlighted and an Age filter listed](assets/offer_filter_create_001.png)

1. Change the label to be able to identify the filter later.

   ![Application filter dialog with the Label field set to Email channel](assets/offer_filter_create_002.png)

1. Select the field that the filtering condition will concern.

   ![Select an expression dialog with the Email field chosen from the Recipient fields](assets/offer_filter_create_003.png)

1. Select an operator and a value if necessary, then save the query.

   ![Filter condition on the Email expression with the operator set to is not empty](assets/offer_filter_create_004.png)

1. Click **[!UICONTROL Preview]** to view the result of the filter.

   ![Preview tab of the Email channel filter listing the recipients that match the filter](assets/offer_filter_create_006.png)
