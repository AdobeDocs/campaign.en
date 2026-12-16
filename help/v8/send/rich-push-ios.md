---
audience: end-user
title: Design an iOS rich push delivery
description: Learn how to design an iOS rich push notification delivery with Adobe Campaign Web
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 75a57ddb-558e-4dd2-a684-e63e51545554
TQID: 'https://experienceleague.adobe.com/dsY9ca4rRoixG-P-u6SG4gjfRCcT4xtjST7H7ZEiS70'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
---
# Design an iOS rich push delivery {#rich-push}

>[!BEGINSHADEBOX]

**On this page:** Learn how to define iOS rich push content with the Default, Basic, Carousel, and Timer templates, and set sound, badge, and advanced options so that you can use test subscribers to preview and test the message.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Before designing a Rich Push Notification, you first need to configure your V2 connector. Refer to [this page](https://experienceleague.adobe.com/en/docs/campaign-classic/using/sending-messages/sending-push-notifications/configure-the-mobile-app/configuring-the-mobile-application) for the detailed procedure.

## Define the content of an iOS notification {#push-message}

Once your push delivery is created, you can define its content using one of the following templates:

* **Default** allows you to send notifications with a simple icon and an accompanying image.

* **Basic** can include text, images, and buttons in your notifications.

* **Carousel** enables you to send notifications with text and multiple images that users can swipe through.

Navigate through the tabs below to learn more on how to personalize these templates.

>[!BEGINTABS]

>[!TAB Default]

1. Choose **[!UICONTROL General notification (Alert, Sound, Badge)]** as your **[!UICONTROL Notification type]**.

1. From the **[!UICONTROL Notification Type]** drop-down, select **[!UICONTROL Default]**.

   ![General tab with the Notification Type drop-down listing Default, Basic, Carousel and Timer](assets/rich_push_ios_default_1.png)

1. In the **[!UICONTROL Title]** field, enter the label of the title that you want to appear in the list of notifications available from the notification center. 

   This field allows you to define the value of the **title** parameter of the iOS notification payload.

1. Optionally, add a **[!UICONTROL Subtitle]**, which corresponds to the **subtitle** parameter of the iOS notification payload.

1. Enter the content of the message in the **[!UICONTROL Message content]** section of the wizard.

   ![General tab with Default notification type, title and message content filled in](assets/rich_push_ios_default_2.png)

1. Navigate to the **[!UICONTROL Sound and Badge]** tab to customize additional settings such as sound and badge options for your notifications. [Learn more](#sound-badge)

   ![Sound and Badge tab with Clean Badge checked, Critical Alert Mode and sound Name settings](assets/rich_push_ios_default_3.png)

1. From the **[!UICONTROL Application variables]** tab, your **[!UICONTROL Application variables]** are automatically added. They let you define notification behavior, for instance, you can configure a specific application screen to be displayed when the user activates the notification.

1. For further customization, explore the **[!UICONTROL Advanced options]** available for your push notifications. [Learn more](#push-advanced)

   ![Advanced tab with Thread-id, Category, Target Content id, Launch image and Relevance score fields](assets/rich_push_ios_default_4.png)

1. Once the notification is configured, click the **[!UICONTROL Preview]** tab to preview the notification.

>[!TAB Basic]

1. Choose **[!UICONTROL General notification (Alert, Sound, Badge)]** as your **[!UICONTROL Notification type]**.

1. From the **[!UICONTROL Notification Type]** drop-down, select **[!UICONTROL Basic]**.

    ![Notification Type drop-down with Basic selected, adding Expanded Title and Expanded Message fields](assets/rich_push_ios_basic_1.png)

1. To compose your message, enter your text in the **[!UICONTROL Title]**,**[!UICONTROL Expanded message]**, **[!UICONTROL Message]** and **[!UICONTROL Expanded message]** fields. 

    The **[!UICONTROL Message]** text appears in the collapsed view while the **[!UICONTROL Expanded message]** is displayed when the notification is expanded.

    ![Basic notification with Title, Expanded Title, Message and Expanded Message fields filled in](assets/rich_push_ios_basic_2.png)

1. Optionally, add a **[!UICONTROL Subtitle]**, which corresponds to the **subtitle** parameter of the iOS notification payload.

1. Navigate to the **[!UICONTROL Sound and Badge]** tab to customize additional settings such as sound and badge options for your notifications. [Learn more](#sound-badge)

1. From the **[!UICONTROL Application variables]** tab, your **[!UICONTROL Application variables]** are automatically added. They let you define notification behavior, for instance, you can configure a specific application screen to be displayed when the user activates the notification.

1. For further customization, explore the **[!UICONTROL Advanced options]** available for your push notifications. [Learn more](#push-advanced)

   ![Advanced tab with Thread-id, Category, Target Content id, Launch image and Relevance score fields](assets/rich_push_ios_default_4.png)

1. In the **[!UICONTROL Color options]** menu, enter hexadecimal color codes for the **[!UICONTROL Title]**, **[!UICONTROL Message]** and **[!UICONTROL Background]**.

    ![Color Options tab with Title Color, Message Color and Background Color fields](assets/rich_push_ios_basic_3.png)

Once you have defined your message content, you can use test subscribers to preview and test the message.

>[!TAB Carousel]

1. Choose **[!UICONTROL General notification (Alert, Sound, Badge)]** as your **[!UICONTROL Notification type]**.

1. From the **[!UICONTROL Notification Type]** drop-down, select **[!UICONTROL Carousel]**.

    ![Notification Type drop-down with Carousel selected, adding Color Options and Carousel Options tabs](assets/rich_push_ios_carousel_1.png)

1. To compose your message, enter your text in the **[!UICONTROL Title]**, **[!UICONTROL Expanded Title]** and **[!UICONTROL Message]** fields.

    ![Carousel notification with Title, Expanded Title and Message fields filled in](assets/rich_push_ios_carousel_2.png)

1. Navigate to the **[!UICONTROL Sound and Badge]** tab to customize additional settings such as sound and badge options for your notifications. [Learn more](#sound-badge)

1. From the **[!UICONTROL Application variables]** tab, your **[!UICONTROL Application variables]** are automatically added. They let you define notification behavior, for instance, you can configure a specific application screen to be displayed when the user activates the notification.

    ![Advanced tab of a Carousel notification with Thread-id, Target Content id and Click Action fields](assets/rich_push_ios_carousel_4.png)

1. For further customization, explore the **[!UICONTROL Advanced options]** available for your push notifications. [Learn more](#push-advanced)

1. In the **[!UICONTROL Color options]** menu, enter hexadecimal color codes for the **[!UICONTROL Title]**, **[!UICONTROL Message]** and **[!UICONTROL Background]**.

1. Choose how the **[!UICONTROL Carousel]** operates in the **[!UICONTROL Carousel options]** tab: 

    * **[!UICONTROL Auto]**: automatically cycles through images as slides, transitioning at predefined intervals.
    * **[!UICONTROL Manual]**: allows users to manually swipe between slides to navigate through the images.

1. Click **[!UICONTROL Add image]** and enter your **[!UICONTROL Image URL]**, **[!UICONTROL Text]** and **[!UICONTROL Action URL]**.

    Ensure that you include a minimum of three images and a maximum of five images.

    ![Carousel Options tab with Manual operation mode and a list of images with Action URIs](assets/rich_push_ios_carousel_3.png)

Once you have defined your message content, you can use test subscribers to preview and test the message.

>[!TAB Timer]

1. Choose **[!UICONTROL General notification (Alert, Sound, Badge)]** as your **[!UICONTROL Notification type]**.

1. From the **[!UICONTROL Notification Type]** drop-down, select **[!UICONTROL Timer]**.

   ![Notification Type drop-down with Timer selected, adding Color Options and Timer Options tabs](assets/rich_push_ios_timer_1.png)

1. To compose your message, enter your text in the **[!UICONTROL Title]**, **[!UICONTROL Expanded title]**, **[!UICONTROL Message]** and **[!UICONTROL Expanded message]** fields. 

    The **[!UICONTROL Message]** text appears in the collapsed view while the **[!UICONTROL Expanded message]** is displayed when the notification is expanded.

   ![Timer notification with Title, Expanded Title and Message fields filled in](assets/rich_push_ios_timer_2.png)

1. Optionally, add a **[!UICONTROL Subtitle]**, which corresponds to the **subtitle** parameter of the iOS notification payload.

1. Navigate to the **[!UICONTROL Sound and Badge]** tab to customize additional settings such as sound and badge options for your notifications. [Learn more](#sound-badge)

1. From the **[!UICONTROL Application variables]** tab, your **[!UICONTROL Application variables]** are automatically added. They let you define notification behavior, for instance, you can configure a specific application screen to be displayed when the user activates the notification.

1. For further customization, explore the **[!UICONTROL Advanced options]** available for your push notifications. [Learn more](#push-advanced)

1. In the **[!UICONTROL Color options]** menu, enter hexadecimal color codes for the **[!UICONTROL Title]**, **[!UICONTROL Message]** and **[!UICONTROL Background]**.

    ![Color Options tab with Title Color, Message Color, Background Color and Timer Color fields](assets/rich_push_ios_timer_4.png)

1. From the **[!UICONTROL Timer]** tab, set your **[!UICONTROL Timer duration]** in seconds or the **[!UICONTROL Timer end timestamp]** to a specific epoch timestamp.

1. Enter the text and image that will be displayed after the timer has expired in the **[!UICONTROL Alternate title]**, **[!UICONTROL Alternate message]** and **[!UICONTROL Alternate image]** fields.

   ![Timer Options tab with Alternate Title, Timer Duration, Alternate Image and Alternate Message fields](assets/rich_push_ios_timer_3.png)

Once you have defined your message content, you can use test subscribers to preview and test the message.

>[!ENDTABS]

## Push notification advanced settings {#push-advanced}

### Sound and badge options {#sound-badge}

|Parameter | Description |
|---------|---------|
|**[!UICONTROL Clean Badge]** |Enable this option to refresh the badge value.|
|**[!UICONTROL Value]** | Set a number which will be used to display directly on the application icon the number of new unread information. |
|**[!UICONTROL Critical alert mode]**| Enable this option to add sound to your notification even if the user's phone is set on focus mode or if the iPhone is muted.|
|**[!UICONTROL Name]**| Select the sound to be played by the mobile terminal when the notification is received.|
|**[!UICONTROL Volume]**|Set volume of your sound from 0 to 100. Sounds must be included in the application and defined when the service is created.|
    
### Advanced options {#notification-options}

|Parameter | Description |
|---------|---------|
|**[!UICONTROL Mutable content]** |Enable this option to allow the mobile application to download media content.|
|**[!UICONTROL Thread-id]** | Set the identifier used to group related notifications together. |
|**[!UICONTROL Category]**| Set the name of your category ID which will display action buttons. These notifications give the user a faster way to perform different tasks in response to a notification without opening or navigating in the application.|
|**[!UICONTROL Target content ID]**| Set an identifier used to target which application window to bring forward when the notification is opened.|
|**[!UICONTROL Launch image]**|Set the name of the launch image file to display. If the user chooses to launch your application, the selected image will be displayed instead of your application's launch screen.|
|**[!UICONTROL Click action]** | Set the action associated with a user click on your notification.|
|**[!UICONTROL Interruption level]** |<ul><li>Active: Set by default, the system presents the notification immediately, lights up the screen, and can play a sound. Notifications do not break through Focus modes.</li><li>Passive: The system adds the notification to the notification list without lighting up the screen or playing a sound. Notifications do not break through Focus modes.</li><li> Time sensitive: The system presents the notification immediately, lights up the screen, can play a sound and break through Focus modes. This level does not require a special permission from Apple.</li><li>Critical: The system presents the notification immediately, lights up the screen, and bypasses the mute switch or focus modes. Note that this level requires a special permission from Apple.</li></ul>|
|**[!UICONTROL Relevance score]**| Set a relevance score from 0 to 100. The system uses this to sort the notifications in the notification summary.|
