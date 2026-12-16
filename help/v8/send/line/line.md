---
title: Send direct LINE messages with Adobe Campaign
description: Get started with LINE messaging
feature: Line App
role: Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 4de3b2c2-7eb7-4fd9-9350-64a6e9e2b7f8
TQID: 'https://experienceleague.adobe.com/urm8-2koO46hRe8XeCDoKYVU-WDqxM7tq0TwqDC8Sc0'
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
  - id: d9d413df-4e9e-4906-bbbc-28c06c2ccf59
    internal-label: LINE App
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
---
# Create LINE deliveries

>[!BEGINSHADEBOX]

**On this page:** Learn how to set up the LINE channel, create a delivery, define the content type, and access reports so that you can send LINE messages and measure the effectiveness of your delivery.

>[!ENDSHADEBOX]

LINE is an application for free instant messaging, voice and video calls, available on all mobile devices and on PC. You can use Adobe Campaign to send LINE messages.

[!DNL LINE] can also be combined with the transactional message module to send real time messages on the [!DNL LINE] app installed in consumer mobile devices. For more on this, refer to this [page](https://experienceleague.adobe.com/en/docs/campaign-classic/using/transactional-messaging/configure-transactional-messaging/transactional-messaging-architecture#transactional-messaging-and-line) in the Campaign Classic v7 documentation.

![LINE app conversation showing a text message received from a shop account](assets/line_message.png)

The steps for using the [!DNL LINE] channel are:

1. [Set up LINE channel](#setting-up-line-channel)
1. [Create a delivery](#creating-the-delivery)
1. [Configure the content type](#defining-the-content)
1. [Monitoring the delivery (tracking, quarantining, reports, etc.)](#accessing-reports)

## Set up LINE channel {#setting-up-line-channel}

Before creating a [!DNL LINE] account and external account, the LINE package needs to be installed on your instance. Contact your Adobe representative.

You must first create a [!DNL LINE] account, so that you can then link it to Adobe Campaign. Then, you can send [!DNL LINE] messages to the users that have added your [!DNL LINE] account in their mobile application. External accounts and [!DNL LINE] account can only be managed by the functional administrator of the platform.

To create and configure a [!DNL LINE] account, see [LINE developers documentation](https://developers.line.me/).

### Create and configure LINE service {#configure-line-service}

To create your [!DNL LINE] service: 

1. From the Adobe Campaign Classic homepage, select the **[!UICONTROL Profiles and Targets]** tab.

1. In the left-hand menu, select **[!UICONTROL Services and Subscriptions]** and click **[!UICONTROL Create]**.

   ![Services and Subscriptions list with the Create button highlighted](assets/line_service_1.png)

1. Add a **[!UICONTROL Label]** and **[!UICONTROL Internal name]** to your new service.

1. Select **[!UICONTROL LINE]** from the **[!UICONTROL Type]** drop-down.

   ![Service creation dialog with LINE selected in the Type drop-down](assets/line_service_2.png)

1. Click **[!UICONTROL Save]**.

For more information on subscriptions and services, see [Managing subscriptions](../../start/subscriptions.md).

### Configure LINE external account {#configure-line-external}

After creating your [!DNL LINE] service, you need to configure the [!DNL LINE] external account on Adobe Campaign:

1. In the **[!UICONTROL Administration]** > **[!UICONTROL Platform]** tree structure, click the **[!UICONTROL External Accounts]** tab.

1. Select the built-in **[!UICONTROL LINE V2 routing]** external account.

   ![External Accounts list with the built-in LINE V2 routing account selected](assets/line_config.png)

1. Click the **[!UICONTROL LINE]** tab from your external account to start configuring your external account. Fill the following fields:

   ![LINE tab of the external account with channel ID, secret key, access token and LINE subscription service fields](assets/line_config_2.png)

    * **[!UICONTROL Channel Alias]**: is provided via your [!DNL LINE] account in the **[!UICONTROL Channels]** > **[!UICONTROL Technical configuration]** tab.
    * **[!UICONTROL Channel ID]**: is provided via your [!DNL LINE] account in the **[!UICONTROL Channels]** > **[!UICONTROL Basic Information panel]** tab.
    * **[!UICONTROL Channel secret key]**: is provided via your [!DNL LINE] account in the **[!UICONTROL Channels]** > **[!UICONTROL Basic Information panel]** tab.
    * **[!UICONTROL Access token]**: is provided via your [!DNL LINE] account in the developer portal or by clicking the **[!UICONTROL Get access token]** button.
    * **[!UICONTROL Access token expiration date]**: allows you to specify the expiration date of the Access token.
    * **[!UICONTROL LINE subscription service]**: allows you to specify the services to which the users will be subscribed.

1. Once your configuration is done, click **[!UICONTROL Save]**.

1. From the **[!UICONTROL Explorer]**, select **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** > **[!UICONTROL LINE workflows]** to check if the **[!UICONTROL LINE V2 access token update (updateLineAccessToken)]** and **[!UICONTROL Delete blocked LINE users (deleteBlockedLineUsers)]** workflows have started.

The [!DNL LINE] is now configured in Adobe Campaign, you can start creating and sending LINE deliveries to subscribers.

## Create LINE delivery {#creating-the-delivery}

>[!NOTE]
>
>When sending a [!DNL LINE] delivery to a new recipient for the first time, you must add the official LINE message regarding the terms of use and consent into the delivery. The official message is available at the [following link](https://terms.line.me/OA_privacy/).

To create a [!DNL LINE] delivery you have to follow these steps:

1. From the **[!UICONTROL Campaigns]** tab, select **[!UICONTROL Deliveries]** then click the **[!UICONTROL Create]** button. 

   ![Deliveries list in the Campaigns tab with the Create button highlighted](assets/line_message_07.png)

1. Select **[!UICONTROL LINE V2 delivery]** delivery template.

   ![New delivery dialog with the LINE V2 delivery template selected](assets/line_message_01.png)

1. Identify your delivery with a **[!UICONTROL Label]**, **[!UICONTROL Delivery code]**, and  **[!UICONTROL Description]**. For more on this, refer to [Create the delivery](../../start/create-message.md#create-the-delivery). 
   
1. Click **[!UICONTROL Continue]** to create your delivery.

1. In the delivery editor, select **[!UICONTROL To]** to target the recipients of your [!DNL LINE] delivery. Targeting is carried out on **[!UICONTROL Visitor subscriptions (nms:visitorSub)]**.
   
   For more information, refer to [Work with target mappings](../../audiences/target-mappings.md). 

   ![LINE V2 delivery with the To link highlighted and an empty LINE Message list](assets/line_message_08.png)

1. Click **[!UICONTROL Add]** to select your **[!UICONTROL Delivery target population]**.

   ![Select target dialog, Main target tab, with the Add button for the delivery target population](assets/line_message_09.png)

1. Choose if you want to target [!DNL LINE] subscribers directly or if you want to target users depending on their [!DNL LINE] subscription and click **[!UICONTROL Next]**. In this example, we selected **[!UICONTROL By LINE V2 subscription]**.

1. Select **[!UICONTROL Line-V2]** in the **[!UICONTROL Folder]** drop-down then your [!DNL LINE] service. Click **[!UICONTROL Finish]** then **[!UICONTROL Ok]** to start personalizing your delivery.

   ![Target element dialog with the LINE-V2 folder and the LINESVC service selected](assets/line_message_10.png)

1. From your delivery editor, click **[!UICONTROL Add]** to add one or multiple messages and select the **[!UICONTROL Content type]**. 

   For more information on the different **[!UICONTROL Content type]** available, refer to [Define the content type](#defining-the-content).

   ![LINE V2 delivery targeting the service subscribers with the Add button highlighted in the LINE Message section](assets/line_message_11.png)

1. When your delivery is created and configured correctly, you can send it to the target defined earlier. 
   
   For more information on sending a delivery, refer to [Send messages](../configure-and-send.md).

1. After sending your message, access your report to measure the effectiveness of your delivery. 
   
   For more information on [!DNL LINE] reports, refer to [Access reports](#accessing-reports).

## Define the content type {#defining-the-content}

To define the content of a [!DNL LINE] delivery, you first have to add a message type to your delivery. Each [!DNL LINE] delivery can contain up to 5 messages.

You can choose between three message types:

* [Text message](#configuring-a-text-message-delivery)
* [Image and link](#configuring-an-image-and-link-delivery)
* [Video message](#configuring-a-video-message-delivery)

### Configuring a Text message delivery {#configuring-a-text-message-delivery}

>[!NOTE]
>
>The `<%@ include option='NmsServer_URL' %>/webApp/APP3?id=<%=escapeUrl(cryptString(visitor.id))%>` syntax allows you to include a link to a web app in a LINE message.

A **[!UICONTROL Text message]** [!DNL LINE] delivery is a message sent to recipients in text form. 

![LINE message editor with Text message type and a three-paragraph promotional text in the Content tab](assets/line_message_02.png)

The configuration for this type of message is similar to the configuration of the **[!UICONTROL Text]** in an email. For more information, refer to this [page](../defining-the-email-content.md#message-content).

### Configuring an Image and link delivery {#configuring-an-image-and-link-delivery}

An **[!UICONTROL Image and link]** [!DNL LINE] delivery is a message sent to recipients in the form of an image that may contain one or multiple URLs.

You can use:

* a **[!UICONTROL Personalized image]**,

  >[!NOTE]
  >
  >You can use the **%SIZE%** variable to optimize the image display according to the screen size of the recipient's mobile device.

  ![Image and link message with Personalized image selected, Image URL and Alternative text fields highlighted](assets/line_message_04.png)

* an **[!UICONTROL Image URL]** per device screen size,

  ![Image and link message with Define images per device screen size selected and four Image URL fields by resolution](assets/line_message_03.png)

  The **[!UICONTROL Define images per device screen size]** option allows you to use different image resolutions to optimize delivery visibility on mobile devices. Only images with the same height and width are supported.

  Images can be defined according to the screen size:

  * 1040px
  * 700px
  * 460px
  * 300px
  * 240px

  >[!CAUTION]
  >
  >The 1040x1040 px size is mandatory for every LINE image with link.

  You then have to add alternative text that will pop up on the recipient's mobile device.

* and **[!UICONTROL Links]**.

  The **[!UICONTROL Links]** section allows you to choose between different layouts that will divide your image in multiple clickable regions. You can then assign each of them a dedicated **[!UICONTROL Link URL]**.

  ![Links section with a three-region layout selected and a Link URL field for each of regions A, B and C](assets/line_message_05.png)

### Configuring a Video message delivery {#configuring-a-video-message-delivery}

A **[!UICONTROL Video message]** [!DNL LINE] delivery is a message sent to recipients in the form of a video that can contain a URL.

The **[!UICONTROL Preview Image URL]** field allows you to add the URL of a preview image with a character limit of 1000. JPEG and PNG are supported with a file size limit of 1 MB.

The **[!UICONTROL Video Image URL]** field allows you to add the URL of your video file with a character limit of 1000. Only mp4 format is supported with a file size limit of 200 MB.

Note that wide or tall videos may be cropped when played on some devices.

  ![Video message content with Preview Image URL and Video Image URL fields](assets/line_message_06.png)

## Accessing reports {#accessing-reports}

After sending your delivery, you can view your [!DNL LINE] reports via the menu **[!UICONTROL Campaign Management]** > **[!UICONTROL Deliveries]** from the **[!UICONTROL Explorer]**.

>[!NOTE]
>
>The tracking reports indicate the click-through rate. [!DNL LINE] does not take the open rate into account.

![LINE delivery summary with the Reports tab highlighted next to General](assets/line_reports_01.png)
 
For [!DNL LINE] service reports, access the menu **[!UICONTROL Profiles and Targets]** > **[!UICONTROL Services and Subscriptions]** > **[!UICONTROL LINE-V2]** from the **[!UICONTROL Explorer]** tab. Then click the **[!UICONTROL Reports]** icon in the [!DNL LINE] service.

![LINESVC service dashboard with the Reports tab highlighted next to General](assets/line_reports.png)

## Example: create and send a personalized LINE message {#example--create-and-send-a-personalized-line-message}

In this example, we are going to create and configure a text message and an image containing data that will be personalized according to the recipient.

1. Create your [!DNL LINE] delivery by clicking the **[!UICONTROL Create]** button from the **[!UICONTROL Campaign]** tab.

   ![Deliveries list in the Campaigns tab with the Create button highlighted](assets/line_usecase.png)

1. Select the **[!UICONTROL LINE V2 delivery]** delivery template and name your delivery.

   ![New delivery dialog with the LINE V2 delivery template selected in the drop-down](assets/line_usecase_01.png)

1. In the configuration window of your delivery, select your target population.

   For more information, refer to [Identifying target populations](../../start/create-message.md#target-population).

   ![Delivery with the To link and the Select target dialog showing the Add button to define the target population](assets/line_usecase_02.png)

1. Click **[!UICONTROL Add]** to create your message and select the **[!UICONTROL Content type]**.

   Here, we first want to create a **[!UICONTROL Text message]**.

   ![LINE message editor with the Message type set to Text message and a welcome text with a promo code](assets/line_usecase_03.png)

1. Place your cursor where you want to insert the personalized text and click the drop-down icon then select **[!UICONTROL Visitor]** > **[!UICONTROL First name]**.

   ![Personalization menu with Visitor then First name selected to insert the first name in the text](assets/line_usecase_05.png)

1. Follow the same procedure to add an image, selecting **[!UICONTROL Image and links]** in the **[!UICONTROL Message type]** drop-down.

   Add your **[!UICONTROL Image URL]**.

   ![Image and link message with the message type, Image URL and Alternative text 20% OFF filled in](assets/line_usecase_07.png)

1. In the **[!UICONTROL Links]** section, select the layout that will divide your image in multiple clickable regions.

1. Assign a URL to each region of your image.

   ![Image and link message with two regions, A and B, each with its own Link URL highlighted](assets/line_usecase_08.png)

1. Save your delivery then click **[!UICONTROL Send]** to analyze and send it to the target.

   The delivery is sent to the target.

   ![Received LINE message with a personalized greeting, promo code text and a 20% off shoes image](assets/line_usecase_06.png)

