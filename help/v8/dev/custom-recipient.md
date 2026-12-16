---
title: Change your default recipient table
description: Learn how to use a custom recipient table
feature: Custom Resources, Profiles, Configuration
version: Campaign v8, Campaign Classic v7
role: User, Developer
level: Intermediate, Experienced
exl-id: 0b71c76b-03d9-4023-84fc-3ecc0df9261b
TQID: 'https://experienceleague.adobe.com/W67Z2xVEBDpju5xlL2WiE5ZTzvrFmhuByMvfPb4x6nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
---
# Use a custom recipient table{#gs-ac-custom-recipient}

>[!BEGINSHADEBOX]

**On this page:** Learn when to use a custom recipient table so that you can avoid any update stream to and from the Campaign database, how to configure your instance, and which recommendations and limitations apply.

>[!ENDSHADEBOX]

Adobe Campaign comes with a built-in profile table: **nmsRecipient**. This table has a number of pre-defined fields and tables that can be easily extended. Learn more about this table in [Built-in profile table](datamodel.md#ootb-profiles).

Built-in table extension offers flexibility, but it does not allow removing some unused fields or links. As a consequence, using a custom recipient table can be a good option when your data model differs drastically from the Campaign built-in recipient table structure, or if you have a large number of profiles.  However, this method requires certain precautions when implementing it.

Using a custom (or external) recipient table lets Campaign process data from an external database as a set of profiles for deliveries. It allows you to:

* Avoid any update stream to and from the Campaign database: the data of this table can be updated directly through the database engine that hosts it.
* Leave the processes that operate on the existing database unchanged.
* Use a profile database with a non-standard structure, and deliver to profiles saved in various tables with various structures, using a single instance.
* Avoid any change or maintenance when the Campaign database is updated.
* Avoid the built-in recipient table when you do not need most of its fields, or when your database model is not centered on the recipients. With a large number of profiles, a table with few fields is also more efficient.

To understand the material presented in this section, good knowledge of the principles of screen and schema design is required.

## Configure your instance {#configure-custom-recipient}

The following pages describe the key points to map your tables in Campaign, the configuration to apply to run deliveries based on any table, and how to give users querying interfaces as practical as those available with the built-in recipient table:

* [Schema characteristics](../configuration/schema-characteristics.md)
* [Target mapping](../configuration/target-mapping.md)
* [Configuring the interface](../configuration/configuring-the-interface.md)
* [Seed addresses](../configuration/seed-addresses.md)
* [Create filters](../configuration/creating-filters.md)
* [Create a profile list with a workflow](../configuration/creating-a-profile-list-with-a-workflow.md)
* [Manage workflows](../configuration/managing-workflows.md)
* [Manage reports](../configuration/managing-reports.md)

## Recommendations and limitations {#recommendations-and-limitations}

Using a custom recipient table has the following limitations:

* Campaign does not support multiple recipient schemas, known as targeting schemas, linked to the same broadlog and/or trackinglog schemas. This can otherwise lead to anomalies in data reconciliation afterwards.

  The graphic below details the required relational structure for each custom recipient schema:

  ![](assets/custom_recipient_limitation.png)

  We recommend:

  * Dedicating the **[!UICONTROL nms:BroadLogRcp]** and **[!UICONTROL nms:TrackingLogRcp]** schemas to the out-of-the-box **[!UICONTROL nms:Recipientschema]**. Those two log tables should not be linked to any additional custom recipient table.
  * Defining dedicated custom broadlog and trackinglog schemas for each new custom recipient schema. This can be done automatically when you set up the target mapping. See [Target mapping](../configuration/target-mapping.md).

* You cannot use the standard **[!UICONTROL Services and Subscriptions]** offered in the product. The overall operation detailed in [this section](../start/subscriptions.md) is therefore not applicable.

* The link with the **[!UICONTROL visitor]** table does not work. To use the **[!UICONTROL Social Marketing]** module, you must configure the storage step to reference the correct table. Similarly, when you use referral functions, you must adapt the standard initial message transfer template.

* You cannot manually add profiles in a list. The procedure detailed in [this section](../audiences/create-audiences.md) is therefore not applicable without an additional configuration.

  >[!NOTE]
  >
  >You can still create recipient lists using workflows. See [Create a profile list with a workflow](../configuration/creating-a-profile-list-with-a-workflow.md).

Also check the default values used in the different out-of-the-box configurations: depending on the functionalities you use, several adaptations must be carried out. For example:

* Certain standard reports, particularly those offered by **Interaction** and the **Mobile Applications**, must be redeveloped. See [Manage reports](../configuration/managing-reports.md).
* The default configurations of certain workflow activities reference the standard recipients table (**[!UICONTROL nms:recipient]**). Change these configurations when you use an external recipients table. See [Manage workflows](../configuration/managing-workflows.md).
* The standard **[!UICONTROL Unsubscription link]** personalization block must be adapted.
* The target mapping of the standard delivery templates must be modified.
* V4 forms are not compatible with an external recipients table: you must use web applications.