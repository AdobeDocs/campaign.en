---
title: Manage enumerations
description: Learn how to work with enumerations
feature: Configuration, Application Settings
role: Developer
version: Campaign v8, Campaign Classic v7
level: Intermediate, Experienced
exl-id: 799978e7-025d-4ab0-b198-0e568e4f8ea9
TQID: 'https://experienceleague.adobe.com/xXZIcDJ92-bWCjCvM0LuPPTxFWEwjG9eD6VS8wqv4Ms'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Work with enumerations {#enumerations}

>[!BEGINSHADEBOX]

**On this page:** Learn how to work with the types of enumerations and set up alias cleansing so that you can standardize field values, making data entry more consistent and simplifying queries.

>[!ENDSHADEBOX]

An enumeration (also called an itemized list) is a predefined list of values you can use to fill in certain fields. Enumerations help standardize field values, making data entry more consistent and simplifying queries. 

When defined, values are displayed in a drop-down list. A value can be selected directly or entered using predictive input, which suggests and completes matching entries. Some fields include predefined enumerations, and additional enumerations can be created if required.

![Recipient form with the Language drop-down open, listing the enumeration values English, French, Italian, Russian and Spanish](assets/enum_values.png)


## Types of enumerations {#types-of-enum}

Enumerations are stored in the **[!UICONTROL Administration > Platform > Enumerations]** folder of the explorer. 

![Access enumerations](../config/assets/enumerations-menu.png)


An enumeration can be: **Open**, **System**, **Emoticon** or **Closed**.

* An **Open** enumeration allows users to add new values directly in the fields based on this enumeration.
* A **Closed** enumeration has a fixed list of values which can only be modified from the **[!UICONTROL Administration > Platform > Enumerations]** folder of the explorer. 
* An **Emoticon** enumeration is used to update the emoticon list. Learn more
* A **System** enumeration is associated with system fields and comes with an internal name.

For **Open** and **Closed** enumerations, specific options are available:

* **Simple enumeration** is the default standard type.
* **Alias cleansing** enumeration is used to harmonize the enumeration values stored in the database. [Learn more](#alias-cleansing)
* **Reserved for binning** is an option which allows you to link cube values to this enumeration. [Learn more](../reporting/gs-cubes.md)


## Alias cleansing {#alias-cleansing}

In enumeration fields, a value can be selected from the drop-down list or entered manually if not available in the list. Custom values can be added to the enumeration when the **[!UICONTROL Open]** option is enabled. These values can later be standardized through alias cleansing, which automatically replaces variations with the correct term (for example, converting `Adob` to `Adobe`).


>[!CAUTION]
>
>Data cleansing is a critical operation that affects database values. Adobe Campaign performs mass data updates, which may result in the deletion of certain values. This operation is intended for expert users only.

Enable the **[!UICONTROL Alias cleansing]** option to use data cleansing capabilities for an enumeration. When this option is selected, the **[!UICONTROL Alias]** tab is displayed at the bottom of the window. 

When a user enters a value which does not exist in an Alias cleansing enumeration, it is added to the **Values** list. You can [create aliases from these values](#convert-to-alias), or [create new aliases from scratch](#create-alias).

### Create an alias{#create-alias}

To create an alias, follow these steps:

1. Click the **[!UICONTROL Add]** button of the **[!UICONTROL Alias]** tab.
1. Enter the alias you want to convert and select the value to be applied in the drop-down list. 

    ![Create a new alias](assets/new-alias.png)

1. Click **[!UICONTROL Ok]** and confirm.
    
1. Save your changes. The replacement of values is performed by the **Alias cleansing** workflow which is executed every night. Refer to [Run data cleansing](#running-data-cleansing).

For all fields based on this enumeration, when a user enters the value **Adob** in a "company" field (in the Adobe Campaign Client Console, in a web form), it will automatically be replaced by the value **Adobe**.

### Convert a wrong value to an alias{#convert-to-alias}

You can also convert an existing enumeration value into an alias. To perform this:

1. In the list of values of an enumeration, right-click and browse to **[!UICONTROL Actions... > Convert values into aliases...]**. 

    ![Convert a value to an alias](assets/convert-into-aliases.png)

1. Select the values to be converted in aliases and click **[!UICONTROL Next]**.
1. Click **[!UICONTROL Start]** to run the conversion.

    Once execution is complete, aliases are added to the list, in the **Alias** tab. You can associate a correct value to replace wrong entries. To perform this: 

1. Select a value to clean.
1. Click the **Detail...** button.
1. Select the new value in the drop-down list.

    ![Create a new alias](assets/define-new-alias.png)


>[!NOTE]
>
>You can track the occurrences of an alias in the **[!UICONTROL Hits]** column in the **[!UICONTROL Alias]** sub-tab. It can display the number of times this value was entered.  [Learn more](#calculate-entry-occurrences).

### Run data cleansing {#running-data-cleansing}

Data cleansing is performed by the **[!UICONTROL Alias cleansing]** technical workflow. By default, it is executed on a daily basis.

Cleansing can also be triggered via the **[!UICONTROL Cleanse values...]** link.

The **[!UICONTROL Advanced parameters...]** link lets you set the date starting from which collected values are taken into account.

Click the **[!UICONTROL Start]** button to run data cleansing.

### Monitor occurrences {#calculate-entry-occurrences}

The **[!UICONTROL Alias]** sub-tab of an enumeration can display the number of occurrences of an alias among all the values entered. This information is an estimate and will be displayed in the **[!UICONTROL Hits]** column.

>[!CAUTION]
>
>Calculating alias entry occurrences can take a long time.
>

You can run hit calculation manually via the **[!UICONTROL Cleanse values...]** link. To do this, click the **[!UICONTROL Advanced parameters...]** link and select option(s).

* **[!UICONTROL Update the number of alias hits]**: this lets you update hits which have already been calculated, based on the entered date.
* **[!UICONTROL Recalculate the number of alias hits from the start]**: lets you run calculation on the entire Adobe Campaign platform.

You can also create a dedicated workflow in order for the calculation to run automatically for a given period, once a week for example.

To do this, create a copy of the **[!UICONTROL Alias cleansing]** workflow, change the scheduler and use the following settings in the **[!UICONTROL Enumeration value cleansing]** activity:

* **-updateHits** to update the number of alias hits,
* **-updateHits:full** to recalculate all alias hits.
