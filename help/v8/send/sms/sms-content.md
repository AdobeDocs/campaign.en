---
title: Define and personalize the SMS content
description: Learn how to define and personalize the content of an SMS delivery
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: 71d9376c-86e8-41ec-92dc-863455d40c7a
TQID: 'https://experienceleague.adobe.com/N4C8Rkg-Kl-82FCZAvJ12KofuRObW170ySJaCHgW5wM'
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
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Define the SMS content {#sms-content}

>[!BEGINSHADEBOX]

**On this page:** Learn how to enter SMS text, insert personalization fields, and preview the message by selecting a recipient so that you can check your personalization settings.

>[!ENDSHADEBOX]

To configure the content of your SMS delivery:

1. Enter the content of your message in the **[!UICONTROL Text content]** tab.
    
    ![Text content tab of the SMS delivery with the message text entered](assets/sms_content.png){zoomable="yes"}

1. You can personalize your message by inserting personalization fields (for example adding the first name), or inserting predefined personalization blocks (for example adding the greetings). Click on the personalization button to add these:

    ![Personalization menu open in the SMS text content with Recipient submenu showing First name and other fields](assets/sms_perso.png){zoomable="yes"}

    For example, after clicking on **[!UICONTROL Recipient]** > **[!UICONTROL First name]**, the SMS content is updated with the personalization field, as below:

    ![SMS text content with the first name personalization field inserted in the message](assets/sms_perso_recipient.png){zoomable="yes"}

    Learn more about personalization in Adobe Campaign in [Get started with personalization](../personalize.md).

1. You can preview your delivery content from the **[!UICONTROL Preview]** tab. To check your personalization settings, click on the **[!UICONTROL Test personalization]** drop-down list, and select a recipient.

    ![Preview tab of the SMS with the Test personalization drop-down open to select a recipient](assets/sms_preview.png){zoomable="yes"}

    You can check the preview of your SMS with the personalization:

    ![SMS preview with the first name replaced by the recipient value, shown as text and on a phone mock-up](assets/sms_preview_phone.png){zoomable="yes"}

>[!NOTE]
>
>* SMS messages are limited to a length of 160 characters if the Latin-1 (ISO-8859-1) code page is used. If the message is written in Unicode, it must not exceed 70 characters. Certain special characters can affect message length. For more information on message length, refer to [SMS character transliteration ](smpp-external-account.md#smpp-channel-settings) section.
>
>* When personalization fields or conditional content fields are present, the size of the message varies from one recipient to the other. The length of the message must be evaluated when personalization has been carried out.
>
>*When you launch the analysis, the length of messages is checked and a warning is displayed in the event of overflow.

After creating the content of your delivery, you can [select your audience](sms-audience.md).
