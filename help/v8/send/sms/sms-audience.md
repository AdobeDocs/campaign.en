---
title: SMS select the audience
description: Learn how to setup the audience of an SMS delivery
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: e0603a4d-cde1-4199-a164-bf0c992ba937
TQID: 'https://experienceleague.adobe.com/4cHoMu9X1jYoyfbhCdwp5ecssubi-WDpzjXUzfyIq3I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
---
# Select the audience of your SMS delivery {#sms-audience}

>[!BEGINSHADEBOX]

**On this page:** Learn how to select a target from the Adobe Campaign database and add restriction filters, or use an external file so that you can send a delivery on an audience that is not in its database.

>[!ENDSHADEBOX]

Before selecting your audience, [learn more about audience here](../../audiences/gs-audiences.md).

In most cases, the main target of a delivery is extracted from the Adobe Campaign database (default mode). However, the audience can also be stored in an external file. [Learn more in this section](#external-audience).

## Audience in Adobe Campaign

To select the audience of your delivery, follow the steps below:

1. In the delivery editor, click the **[!UICONTROL To]** link. You will have a **[!UICONTROL Select target]** window opened

1. Because the audience is stored in the Adobe Campaign database, in the **[!UICONTROL Main target]** tab, choose **[!UICONTROL Defined in the database]** option.

    ![Select target dialog with the Defined in the database option selected, opened from the To link](assets/audience_to.png){zoomable="yes"}

1. Select the **[!UICONTROL Target mapping]** in the drop-down list. Adobe Campaign default target mapping is Recipients, based on **[!UICONTROL nms:recipient]** schema.

    Other target mappings are available, and some can be related to your specific configuration. For more on target mappings, refer to [Work with target mappings](../../audiences/target-mappings.md).

1. Click the **[!UICONTROL Add]** button to define restriction filters.

    You can then select the type of filtering to apply:

    ![Select target element dialog listing the target types and user filters to choose from](assets/audience_filters.png){zoomable="yes"}

    To use a target type, select it and click **[!UICONTROL Next]** button. 

    Here are the target types offered by default:

    * **[!UICONTROL Filtering conditions]**: lets you define a query and display the result.
    * **[!UICONTROL A list of recipients]**: lets you select a list that you prepared containing your audience
    * **[!UICONTROL A recipient]**: lets you select directly a recipient in the table.
    * **[!UICONTROL Recipients included in a folder]**: lets you select a folder in the explorer navigation tree
    * **[!UICONTROL Recipients of a delivery]**: lets you select the audience of a previous delivery
    * **[!UICONTROL Recipients of deliveries belonging to a folder]**: lets you select the audience of all the deliveries in a given folder
    * **[!UICONTROL Subscribers of an information service]**: this option lets you select a newsletter to which the recipients must be subscribed to be targeted by the delivery being created.
    * **[!UICONTROL User filters]**: lets you use the predefined filters.

    The option **[!UICONTROL Exclude recipients from this segment]** lets you target on recipients who do not satisfy the defined target criteria. To use this option, select the appropriate box and then apply targeting, as defined earlier, to exclude the resulting profiles.

1. Enter the name of your audience in the label field, and click the **[!UICONTROL Finish]** button to validate your audience.

    ![Target element definition with the label mobile is not empty, a filter on Mobile, and Finish highlighted](assets/audience_finish.png){zoomable="yes"}

    You can add as many target populations as you need by clicking again on **[!UICONTROL Add]** button. You can also delete some of them by clicking on the cross located after their label.

## Audience in an external file {#external-audience}

You can use Adobe Campaign to send a delivery on an audience that is not in its database, but in an external file.

Here are the steps for this: 

1. In the delivery editor, click on **[!UICONTROL To]** link. You will have a **[!UICONTROL Select target]** window opened

1. Choose the **[!UICONTROL Defined in an external file]** option.

    ![Select target dialog with the Defined in an external file option selected and File format definition link](assets/audience_externalfile.png){zoomable="yes"}

1. By default, recipients are imported in the database. You need to select the **[!UICONTROL Target mapping]** in that case. For more on target mappings, refer to [Work with target mappings](../../audiences/target-mappings.md).

    Otherwise, you can also choose **[!UICONTROL Do not import the recipients into the database]**.

1. When importing your file, click the **[!UICONTROL File format definition…]** link to select and configure the external file.

1. Click on **[!UICONTROL Finish]** button to validate your audience.
