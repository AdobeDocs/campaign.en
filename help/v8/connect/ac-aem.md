---
title: Work with Campaign and Adobe Experience Manager
description: Learn how to work with Campaign and Adobe Experience Manager
feature: Experience Manager Integration
role: Admin, User
level: Beginner
exl-id: e83893f7-a8be-48a3-a7a6-aced7b4d4f69
TQID: 'https://experienceleague.adobe.com/LM635Kjl7bucy1SMcEPuhCElUI7MNrO4B3fwo9fpyFQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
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
# Work with Campaign and Adobe Experience Manager {#ac-aem}

>[!BEGINSHADEBOX]

**On this page:** Learn how to connect Adobe Experience Manager as a Cloud Service, import email content, and import assets so that you can manage the content of your email deliveries directly in Adobe Experience Manager.

>[!ENDSHADEBOX]

Integration between Adobe Campaign and Adobe Experience Manager allows you to manage the content of your email deliveries as well as your forms directly in Adobe Experience Manager.

## Use Adobe Experience Manager as a Cloud Service with the Campaign Web user interface {#aem-cs-web-ui}

With the Campaign Web user interface, you can connect your Adobe Experience Manager as a Cloud Service environment to centralize your content. A single source of truth for assets and templates keeps your emails consistent across channels and avoids duplicating content between the two solutions.

* **Assets**: manage your assets in Adobe Experience Manager Assets and reuse them directly in your email content. [Learn more](https://experienceleague.adobe.com/en/docs/campaign-web/v8/integrations/aem-assets){target="_blank"}
* **Templates**: create and approve email templates in Adobe Experience Manager as a Cloud Service, then use them as content templates in your deliveries. [Learn more](https://experienceleague.adobe.com/en/docs/campaign-web/v8/integrations/aem-content){target="_blank"}

The connection relies on an **[!UICONTROL AEM]** external account configured in the client console. See [External accounts](../config/external-accounts.md).

## Use Adobe Experience Manager with the client console {#aem-console}

The sections below describe the integration in the Campaign client console.

[Learn more about Adobe Experience Manager in this document](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/campaignonpremise.html#aem-and-adobe-campaign-integration-workflow){target="_blank"}.


>[!NOTE]
>
>As a Managed Cloud Services user, [contact Adobe](../start/campaign-faq-comprehensive.md#support) to integrate Adobe Experience Manager with Campaign.

## Import content from Adobe Experience Manager {#integrating-with-aem}

This integration can be used for example to create a newsletter in Adobe Experience Manager which will then be used in Adobe Campaign as part of an email campaign.

**From Adobe Experience Manager:**

1. Navigate to your [!DNL Adobe Experience Manager] author instance and click Adobe Experience at the upper left corner of the page. Choose **[!UICONTROL Sites]** from the menu.

   ![Adobe Experience Manager Navigation menu with the Sites option highlighted](assets/aem_authoring_1.png)

1. Access **[!UICONTROL Campaigns > Name of your brand (here we.Shopping) > Main Area > Email]**.

1. Click **[!UICONTROL Create]** and select **[!UICONTROL Page]** from the dropdown menu.

   ![AEM Sites Email folder with the Create menu open and Page selected](assets/aem_authoring_2.png)

1. Select the **[!UICONTROL Adobe Campaign Email]** template and name your newsletter.

1. After creating your page, access the **[!UICONTROL Page information]** menu and click **[!UICONTROL Open Properties]**.

   ![Newsletter page editor with Page information menu open and Open Properties highlighted](assets/aem_authoring_3.png)

1. Customize your email content by adding components, such as personalization fields from Adobe Campaign. Learn more in [Adobe Experience Manager documentation](https://experienceleague.adobe.com/docs/experience-manager-65/content/sites/authoring/aem-adobe-campaign/campaign.html#editing-email-content){target="_blank"}.

1. Once your email is ready, navigate to the **[!UICONTROL Page information]** menu and click **[!UICONTROL Start workflow]**.

   ![Newsletter page editor with Page information menu open and Start Workflow highlighted](assets/aem_authoring_4.png)

1. From the first drop-down, select **[!UICONTROL Approve Adobe Campaign]** as workflow model and click **[!UICONTROL Start workflow]**.

   ![Start Workflow dialog with Approve for Adobe Campaign selected as the workflow model](assets/aem_authoring_5.png)

1. A disclaimer will appear at the top of your page stating, `This page is subject to the workflow Approve for Adobe Campaign`. Click **[!UICONTROL Complete]** next to the disclaimer to confirm the review and click **[!UICONTROL Ok]**.

1. Click **[!UICONTROL Complete]** again and select **[!UICONTROL Newsletter approval]** in the **[!UICONTROL Next Step]** drop-down.

   ![Complete Work Item dialog with Newsletter Approval selected in the Next Step list and Ok button](assets/aem_authoring_6.png)

Your newsletter is now ready and synchronized in Adobe Campaign.

**From Adobe Campaign:**

1. From the **[!UICONTROL Campaigns]** tab, click **[!UICONTROL Deliveries]** then **[!UICONTROL Create]**.

1. Choose the **[!UICONTROL Email delivery with AEM content (mailAEMContent)]** template from the **[!UICONTROL Delivery template]** drop-down menu.

   ![Campaign delivery template list with Email delivery with AEM content (mailAEMContent) selected](assets/aem_authoring_7.png)

1. Add a **[!UICONTROL Label]** to your delivery and click **[!UICONTROL Continue]**.

1. Click **[!UICONTROL Synchronize]** to access your AEM deliveries.

   If the button is not visible in your interface, navigate to the **[!UICONTROL Properties]** button and access the **[!UICONTROL Advanced]** tab. Ensure that the **[!UICONTROL Content editing mode]** field is configured to **[!UICONTROL AEM]**, and input your AEM instance details in the **[!UICONTROL AEM account]** field.

   ![Campaign email delivery toolbar with the Synchronize button highlighted](assets/aem_authoring_8.png)

1. Select the AEM delivery previously created in [!DNL Adobe Experience Manager] and confirm by clicking **[!UICONTROL Ok]**.

   ![Synchronize with AEM content dialog listing approved AEM emails with the Newsletter row selected](assets/aem_authoring_11.png)

1. Ensure to click the **[!UICONTROL Refresh content]** button whenever modifications are made to your AEM delivery.

   ![Synchronized email delivery with the Refresh content button highlighted and the Desynchronize button](assets/aem_authoring_12.png)

1. To remove linkage between Experience Manager and Campaign, click **[!UICONTROL Desynchronize]**.

Your email is now ready to be sent to your audience.

## Import assets from Adobe Experience Manager Assets library {#assets-library}

You can also directly insert assets from your [!DNL Adobe Experience Manager Assets Library] while editing an email or a landing page in Adobe Campaign. This functionality is detailed in [Adobe Experience Manager Assets documentation](https://experienceleague.adobe.com/docs/experience-manager-65/content/assets/managing/manage-assets.html){target="_blank"}.

**From Adobe Experience Manager:**

1. Navigate to your [!DNL Adobe Experience Manager] author instance and click Adobe Experience at the upper left corner of the page. Choose **[!UICONTROL Assets]** `>` **[!UICONTROL Files]** from the menu.

   ![AEM Assets navigation menu with the Files option highlighted](assets/aem_assets_1.png)

1. Click **Create** then **Files** to import your asset to your **Adobe Experience Manager Assets Library**. Learn more in [Adobe Experience Manager documentation](https://experienceleague.adobe.com/docs/experience-manager-65/content/assets/managing/manage-assets.html#uploading-assets){target="_blank"}.

   ![AEM Assets Files view with the Create menu open and Files selected to upload an asset](assets/aem_assets_2.png)

1. Rename your asset if needed and select **Upload**.

Your asset is now uploaded to your **Adobe Experience Manager Assets Library**.

**From Adobe Campaign:**

1. In Adobe Campaign, create a new delivery by browsing to the **Campaigns** tab, click **Deliveries** and click the **Create** button above the list of existing deliveries.

   ![Campaign Deliveries list on the Campaigns tab with the Create button highlighted](assets/aem_assets_3.png)

1. Select a **Delivery template**, then name your delivery.

1. Define and personalize the message content. [Learn more](../send/email.md)

1. To use your **Adobe Experience Manager Assets library**, access the **[!UICONTROL Properties]** of your AEM delivery and select the **[!UICONTROL Advanced]** tab. 

   Choose your **AEM account** and enable the **[!UICONTROL Use above AEM instance as shared asset library]** option.

   ![Delivery properties Advanced tab with AEM account set and shared asset library option enabled](assets/aem_authoring_9.png)

1. From the **Image** icon, access the **[!UICONTROL Select a shared asset]** menu.

   ![Campaign email editor image menu with Select a shared asset highlighted](assets/aem_assets_4.png)

1. From the selection window, select an image from your **Adobe Experience Manager Assets library**, then **Select**.

   ![Select a shared asset window listing AEM Assets library files with jogging-newsletter.jpg selected](assets/aem_assets_5.png)

Your asset is now uploaded to your email delivery. You can now specify the target audience, confirm the delivery, and proceed with sending it. 
