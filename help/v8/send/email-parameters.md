---
title: Email parameters in Adobe Campaign
description: Learn about options and settings that are specific to email delivery in Adobe Campaign.
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: ad75f01e-2c6c-4607-b15a-8870d399002a
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
---
# Email parameters {#email-parameters}

>[!BEGINSHADEBOX]

**On this page:** Learn how to select message formats, set character encoding, and enable One-click List-unsubscribe so that you can display special characters properly and lower complaint rates while helping to protect your reputation.

>[!ENDSHADEBOX]

This section presents the options and parameters available from the delivery properties that are specific to email delivery.

## Use Email BCC {#email-bcc}

You can configure Adobe Campaign to keep a copy of emails sent from your platform. This option is detailed in [Send a copy of your messages to a BCC address](email-bcc.md).

## Select message formats {#selecting-message-formats}

You can change the format of email messages sent. To do this, edit the delivery properties and click the **[!UICONTROL Delivery]** tab.

![Delivery tab of the delivery properties with the Mail formats section highlighted and three format options](assets/email-message-format.png)

Select the format of the email in the lower section of the window:

* **[!UICONTROL Use recipient preferences]** (default mode)

  The message format is defined according to the data stored in the recipient profile and stored by default in the **[!UICONTROL email format]** field (@emailFormat). If a recipient wishes to receive messages in a certain format, this is the format sent. If the field is not filled in, a multipart-alternative message is sent (see below).

* **[!UICONTROL Let recipient mail client choose the most appropriate format]**

  The message contains both formats: text and HTML. The format displayed on reception depends on the configuration of the recipient's mail software (multipart-alternative).

  >[!IMPORTANT]
  >
  >This option includes both versions of the document. It therefore reduces the delivery throughput, because the message size is greater.

* **[!UICONTROL Send all messages in text format]**

  The message is sent in text format. HTML format will not be sent, but used for the mirror page only when the recipient clicks on the message.

<!--
>[!NOTE]
>
>For more on defining the email content, see [this section]().
-->

## Set character encoding {#character-encoding}

In the **[!UICONTROL SMTP]** tab of the delivery parameters, the **[!UICONTROL Character encoding]** section allows you to set a specific encoding.

The default encoding is UTF-8. If some of your recipients' email providers do not support the UTF-8 standard encoding, you may want to set a specific encoding to properly display the special characters to your emails' recipients.

For example, you want to send an email containing Japanese characters. To make sure that all characters will be correctly displayed to your recipients in Japan, you may want to use an encoding that will support the Japanese characters rather than the standard UTF-8.

To do this, select the **[!UICONTROL Force the encoding used for messages]** option in the **[!UICONTROL Character encoding]** section and choose an encoding from the drop-down list that is displayed.

![SMTP tab with Force the encoding used for messages selected and the Encoding drop-down list open](assets/email-smtp-encoding.png)

## Manage bounce emails {#managing-bounce-emails}

The **[!UICONTROL SMTP]** tab of the delivery properties lets you also configure the management of bounce mails.

* **[!UICONTROL Errors-to-address]**: By default, bounced emails are received in the default error box of the platform, but you can define a specific error address for a delivery.

* **[!UICONTROL Bounce address]**: You can also define another address to which the unprocessed bounced emails are forwarded. This address allows you to investigate the reasons for bouncing when emails could not be automatically qualified by the application.

Each of these fields can be personalized using the dedicated icon. Learn more on personalization fields in [Add personalization fields](personalization-fields.md).

![SMTP tab with the Bounce mails section highlighted: Errors-to address and Bounce address fields](assets/email-smtp-bounce.png)

For more on bounce mail management, see [Bounce mail qualification](delivery-failures.md#bounce-mail-qualification).

## Enable One-click List-unsubscribe {#one-click-list-unsubscribe}

The one-click list-unsubscribe URL is a link or button displayed next to the email sender information which lets recipients instantly opt out of your mailing lists with a single click. <!--[Learn more](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations.html#list-unsubscribe){target="_blank"}-->

It displays as an **Unsubscribe** link in the ISPs' email interfaces. For example:

![Email client sender line with the Unsubscribe link displayed next to the sender address](assets/email-list-unsubscribe-example.png)

Adding an SMTP header called List-Unsubscribe is mandatory to ensure optimal deliverability management, and can be used as an alternative to the "Report as SPAM" icon. Indeed, using this functionality lowers complaint rates and helps to protect your reputation.

>[!IMPORTANT]
>
>To display the one-click unsubscribe URL in the email header, the recipients' email client must support this feature.

To enable this functionality, select the **[!UICONTROL Addition of One-click List-Unsubscription Header]** option in the **[!UICONTROL SMTP]** tab of the delivery properties.

>[!NOTE]
>
>This option is enabled by default.

![SMTP tab with the One-Click List-Unsubscribe section and the header option selected by default](assets/email-smtp-list-unsubscribe.png)

<!--
>[!WARNING]
>
>If you uncheck this option in the delivery template, it will still be enabled by default in the deliveries created from this template. You need to enable the option again at the delivery level.
-->

Depending on the email client and the method they are using to perform opt-out, clicking the **Unsubscribe** link in the email header can have the following impacts:

* If the email client is using the **One-Click** List-Unsubscribe method, the recipient is directly opted out.

  >[!NOTE]
  >
  >Major ISPs such as Google and Yahoo! are requiring senders to comply with **One-Click List-Unsubscribe**.

* If the email client does not support One-Click List-Unsubscribe, they can still use the **"mailto"** List-Unsubscribe method, which sends a pre-filled email to the unsubscribe address specified in the email header.

  You can set the address explicitly in the header or use a dynamic address (e.g. using <%=errorAddress%> or the option 'NmsEmail_DefaultErrorAddr') which can be set via the deployment wizard.

>[!NOTE]
>
>You can also set the [One-Click List-Unsubscribe](https://experienceleague.adobe.com/en/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations?lang=en#one-click-list-unsubscribe){target="_blank"} and ["mailto" List-Unsubscribe](https://experienceleague.adobe.com/en/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations?lang=en#mailto-list-unsubscribe){target="_blank"} methods manually. The detailed steps are described in the Experience Cloud [Deliverability Best Practice Guide](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations.html#list-unsubscribe){target="_blank"}.


## Add SMTP headers {#adding-smtp-headers}

It is possible to add SMTP headers to your deliveries. To do this, use the relevant section of the **[!UICONTROL SMTP]** tab in the delivery.

The script entered in this window must reference one header per line in the following form: **name:value**.

Values are encoded automatically if necessary.

>[!IMPORTANT]
>
>Adding a script for inserting additional SMTP headers is reserved for advanced users.
>
>The syntax of this script must comply with the requirements of this content type: no unused space, no empty line, etc.

![SMTP tab with the Additional SMTP headers script area highlighted, using the name:value format](assets/email-smtp-headers.png)


## Generate mirror page {#generating-mirror-page}

The mirror page is an HTML page accessible online via a web browser. Its content is identical to the email. It can be useful if your recipients are experiencing rendering issues or broken images when trying to view your email in their inbox.

Learn how to insert a link to the mirror page in [Add a link to the mirror page](mirror-page.md)
