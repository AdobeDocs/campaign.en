---
product: campaign
title: Work with delivery templates
description: Learn how to create and use delivery templates in Campaign
feature: Email, Push, SMS, Direct Mail, Cross Channel Orchestration
role: User
level: Beginner
exl-id: 3a4de36e-ba24-49ec-8113-f32f12c8ecdd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/bgnDExQAdWAsulXRjLGA46VthqPYWfNZRJ66C4ppF9M'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Work with delivery templates {#work-with-delivery-template}

>[!BEGINSHADEBOX]

**On this page:** Learn how to duplicate a built-in template, convert a delivery, create a template from scratch, and use templates so that you can reuse a configuration to facilitate and standardize your implementation.

>[!ENDSHADEBOX]

## Get started with delivery templates

Each delivery is created based on a template. A template is a configuration which can be reused to facilitate and standardize your implementation. You can use a built-in or a custom template. 

A template can include partial or full configuration settings, such as:

* [Typology rules](../../automation/campaign-opt/campaign-typologies.md)
* Sender and reply-to addresses
* Basic [personalization blocks](../send/personalization-blocks.md)
* Links to [mirror pages](../send/mirror-page.md) and unsubscription links
* Content, company logo, or signature
* Other delivery properties, such as resource validity, retry parameters, or quarantine settings.

![Play icon for the video link](assets/do-not-localize/how-to-video.png) [Discover this feature in video](#delivery-template-video)

Delivery templates are stored in the **[!UICONTROL Resources > Templates > Delivery templates]** folder of the Explorer. In Adobe Campaign, you can work with two types of templates:

1. Adobe Campaign **built-in** delivery templates - Built-in templates are available for each channel. They MUST NOT be modified nor deleted. They include a basic configuration for each delivery channel. As an Administrator, you can set default values, or restrict certain functions to end users, such as modifying the tracking parameters, sender email addresses, and more. Built-in templates appear in bold in the list of templates.

1. **Custom** delivery templates - As an Adobe Campaign Administrator, you can create new delivery templates. Best practice is to duplicate and update a built-in template rather than creating a template from scratch. For example, you can configure an email delivery template, and when users create a delivery from this template, they only need to enter the text or HTML content. All other settings are already defined. 

>[!NOTE]
>
>The available templates depend on your access rights, on your instance configuration, and on the context. For instance, when you create an information service, you can link a delivery template for confirmation messages: you may then only access the templates whose target mapping is the subscription mapping. Other templates are not visible in this context. For more on this, refer to [Work with target mappings](../audiences/target-mappings.md) and [Manage subscriptions and unsubscriptions](../start/subscriptions.md).


## Create a template {#create-a-delivery-template}

To create a delivery template, you can duplicate a built-in template or convert an existing delivery into a template. You can also create a delivery template from scratch, but this is not recommended. These methods are detailed below.

### Duplicate an existing template{#copy-an-existing-template}

Campaign comes with a set of built-in templates for each channel: email, push, SMS, direct mail, and more.

The easiest way to create a delivery template is to duplicate and customize a built-in template.

To duplicate a delivery template, follow the steps below:

1. Browse to **[!UICONTROL Resources > Templates > Delivery templates]** in Adobe Campaign explorer.
1. Select a built-in delivery template. Built-in templates are bolded in the list.
1. Right-click and select **[!UICONTROL Duplicate]**.

    ![Delivery templates list with the right-click menu open and Duplicate selected on a built-in template](assets/duplicate-built-in-template.png)

1. Define the template settings and save the new template.

    ![Properties of a duplicated email template with its label, From address, subject and HTML content](assets/delivery-template-new.png)

The template is added to the list of delivery templates. You can now select it when creating a new delivery.

![Delivery template drop-down listing built-in templates and the new custom template Announcement Email Delivery](assets/select-the-new-template.png)

### Convert an existing delivery to a template {#convert-an-existing-delivery}

A delivery can be converted to a template for new repeated delivery actions. 

To convert a delivery to a template, follow the steps below:

1. Select the delivery from the delivery list, accessible via the **[!UICONTROL Campaign management]** node of Campaign explorer.

1. Right-click and select **[!UICONTROL Actions > Save as template...]**.

   ![Delivery list right-click menu with Actions and Save as template selected](assets/save-as-template.png)

1. Edit the delivery properties and select the folder where the new template must be saved (in the **[!UICONTROL Folder]** field), and the folder where the deliveries created based on this template must be created (in the **[!UICONTROL Execution folder]** field).

   ![Delivery properties with the Execution folder, Folder and Routing fields for the new template](assets/template-select-folders.png)

### Create a new template {#create-a-new-template}

>[!NOTE]
>
>To avoid configuration errors, Adobe recommends that you [duplicate a built-in template](#copy-an-existing-template) and customize its properties rather than create a new template.

To configure a delivery template from scratch, follow the steps below:

1. Browse to the **Resources** folder in Campaign explorer, and select **Templates** then **Delivery templates**.
1. Click **New** in the toolbar to create a new delivery template.
1. Set the **Label** and the **Internal name** of the folder.
1. Save your template and reopen it.
1. From the **Properties** button, adapt the settings.
1. In the **General** tab, confirm or change the locations selected in the **Execution folder**, **Folder**, and **Routing** drop-down menus.
1. Complete the **Email parameters** category with your email subject and targeted population.
1. Add your **HTML content** to personalize your template, you can display a [mirror page link](../send/mirror-page.md) and an unsubscription link.
1. Select the **Preview** tab. In the **Test personalization** drop-down menu, select **Recipient** to preview your template as the chosen profile.
1. Click **Save**. Your template is now ready to be used in a delivery.


## Use templates {#use-a-delivery-template}

### Create a delivery from a template {#create-a-delivery-from-a-template}

To create a delivery based on an existing template, select the template from the list of available delivery templates.

![Delivery template drop-down listing built-in templates and the new custom template Announcement Email Delivery](assets/select-the-new-template.png)

If you cannot see your template, click the **[!UICONTROL Select link]** folder to the right of the field to browse Campaign folders.

![Folder selection dialog showing delivery templates, opened from the Delivery template field](assets/browse-templates.png)

Select the desired directory from the **[!UICONTROL Folder]** field, or click the **[!UICONTROL Display sub-levels]** icon to display the contents of the directories in the sub-trees of the current directory.

Select the delivery template to be used, and click **[!UICONTROL Ok]**.

### Execute a template {#execute-a-template}

You can launch the execution of a template directly from the template list without creating a delivery first. The delivery template may be executed manually, as detailed below, or triggered by an event (executed at a set time, when a file is available in the server, etc.), as explained in [this section](https://experienceleague.adobe.com/en/docs/campaign/automation/workflows/wf-activities/action-activities/delivery). 

To execute a template manually, follow these steps:

1. Select the template to be executed and right-click. Select **[!UICONTROL Actions>Execute the delivery template...]**.

    You can also use **[!UICONTROL File>Actions>Execute the delivery template...]**.

    ![Delivery templates list with the Execute the delivery template menu option selected](assets/execute-delivery-template.png)

1. Enter the delivery parameters and click **[!UICONTROL Send]**.

This action generates a delivery in the folder associated to the template. The name of this delivery is the name of the delivery template from which it was created.

## Tutorial videos {#delivery-template-video}

### How to configure a delivery template 

The following video demonstrates how to configure a template for an ad hoc delivery.

>[!VIDEO](https://video.tv.adobe.com/v/342082?quality=12)

### How to set up delivery templates properties

The following video shows how to set the delivery template properties and explains each property in detail.

>[!VIDEO](https://video.tv.adobe.com/v/338969?quality=12)

### How to deploy an ad-hoc delivery template

This video explains how to deploy an ad-hoc email delivery template and it explains the difference between an email delivery and a delivery workflow.

>[!VIDEO](https://video.tv.adobe.com/v/338965?quality=12)

Additional Campaign how-to videos are available [here](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html){target="_blank"}.
