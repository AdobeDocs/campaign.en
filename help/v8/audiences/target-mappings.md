---
title: Work with target mappings
description: Learn how to use and create target mappings
feature: Audiences, Profiles
role: User, Developer
level: Beginner, Intermediate
exl-id: 5256fc15-1878-4064-9c75-7876a3826b83
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ArJJi775HkzlpPOu-SoKg8UTcYTperTC1ySmXrHHpJg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Work with target mappings{#gs-target-mappings}

>[!BEGINSHADEBOX]

**On this page:** Learn how to review the built-in target mappings and create a custom target mapping so that you can target deliveries on a custom recipient table or on a different filtering dimension.

>[!ENDSHADEBOX]

By default, email and SMS delivery templates target **[!UICONTROL Recipients]**. Their target mapping therefore uses the fields of the **nms:recipient** table. 

For Push notifications, the default target mapping is **Subscriber applications (nms:appSubscriptionRcp)**, which is linked to the recipients table.

You can use other target mappings for your deliveries, or create a new target mapping.

## Built-in target mappings {#ootb-mappings}

Adobe Campaign comes with the following built-in target mappings:

|  Name  | Use to | Schema  |
|---|---|---|
|  Recipients  | Deliver to recipients (built-in recipient table)  | nms:recipient  |
|  Visitors  | Deliver to visitors whose profiles have been collected via referral (viral marketing) for ex.  | nms:visitor  |
|  Subscriptions  | Deliver to recipients who are subscribed to an information service such as a newsletter | nms:subscription  |
|  Visitor subscriptions  | Deliver to visitors who are subscribed to an information service  | nms:visitorSub  |
|  Operators  | Deliver to Adobe Campaign operators  | nms:operator  |
|  External file  | Deliver via a file that contains all information needed for delivery  | No linked schema, no target entered  |
|  Subscriber applications  | Deliver to recipients who are subscribed to an application | nms:appSubscriptionRcp  |


## Create a target mapping {#new-mapping}

You can also create a target mapping. You may need to add a custom target mapping for example if:

* you use a custom recipient table,
* you configure a filtering dimension which is different from the built-in targeting dimension on the target mapping screen.

Learn more about custom recipient tables in [Change your default recipient table](../dev/custom-recipient.md).

Adobe Campaign target mapping creation wizard helps you create all schemas required to use your custom target mapping.

1. Browse to **[!UICONTROL Administration]** `>` **[!UICONTROL Campaign Management]** `>` **[!UICONTROL Target mappings]** from Adobe Campaign explorer.

1. Create a new target mapping and select your custom schema as the targeting dimension.

   ![Select targeting dimension step of the new target mapping wizard, with Label Clients and Targeting dimension Contracts.](assets/new-target-mapping.png)


1. Indicate the fields where the profile information is stored: last name, first name, email, address, etc.

   ![Edit address forms step, where each delivery address field, such as Email, is linked to a field of the new dimension.](assets/wf_new_mapping_define_join.png)

1. Specify the parameters for information storage, including the suffix of the extension schemas for them to be easily identifiable.

   ![Storage step with Namespace, Suffix of the extension schemas, and Exclusions options for storing exclusions and messages.](assets/wf_new_mapping_define_names.png)

   You can choose whether to store exclusions (**excludelog**), with messages (**broadlog**) or in a separate table.

   You can also choose whether to manage tracking for this delivery mapping (**trackinglog**).

1. Then select the extensions to be taken into account. The extension type depends on your Campaign settings and add-ons.

   ![Extensions step with the Generate a storage schema for propositions option selected under Offer engine.](assets/wf_new_mapping_define_extensions.png)

   Click the **[!UICONTROL Save]** button to launch delivery mapping creation: all linked tables are created automatically based on the selected parameters.
