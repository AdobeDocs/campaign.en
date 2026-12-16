---
title: Send emails with Adobe Campaign
description: Get started with emails in Adobe Campaign. Send personalized emails to a target population.
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 97dcd0e0-db5b-45a4-96af-817e49f6cb64
TQID: 'https://experienceleague.adobe.com/4G6e5TId0jxkIt2p6uFpMVBNpz3WnIQSptcnvAarpDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Design and send emails

>[!BEGINSHADEBOX]

**On this page:** Learn how to create an email delivery with personalized data, a tracked link, and a mirror page, then test and validate it so that you can send personalized emails to the target population.

>[!ENDSHADEBOX]

With Adobe Campaign, create email deliveries to send personalized emails to the target population. [Learn more](../send/send.md)

>[!NOTE]
>
>To create captivating and individually tailored emails, browse to the [web user interface](../start/campaign-ui.md#ac-web-ui). Adobe Campaign comes with the Email Designer, an intuitive drag and drop interface, allowing you to design and refine all content for every email.


Learn key steps to create and configure a delivery in [Create your first delivery](../start/create-message.md).

## Create an email delivery

Create personalized and contextually relevant emails that are consistent with the rest of the customer experience.

![Email delivery editor with a subject, HTML content, and the tracked URLs list displayed below](assets/new-email-content.png)


In the following sample, you will learn steps to design an email delivery in Adobe Campaign which contains personalized data, links to an external URL, and a link to the mirror page.

1. **Create the delivery**

   To create a new delivery, browse to the **Campaigns** tab, click **Deliveries** and click the **Create** button above the list of existing deliveries.
   
   ![Deliveries list in the Campaigns tab with the Deliveries node and the Create button highlighted](assets/delivery_step_1.png)

1. **Select the template**

   Select a delivery template, then name your delivery. This name will only be visible to users of the Adobe Campaign console and not by your recipients, however this heading will be displayed in your list of deliveries. Click **[!UICONTROL Continue]**.

   ![New delivery dialog with the Email delivery template selected and a label entered, then Continue](assets/dce_delivery_model.png)

1. **Import your content**

   Click the **Source** tab to paste your HTML content.
   
   ![Email delivery editor with the Source tab open showing HTML code to paste](assets/paste-content.png)

   >[!NOTE]
   >
   >To avoid performance issues, images included in emails cannot exceed 100 KB.

1. **Personalize your message**

   * Add the first and last names of your recipients

      To insert the first and last names of the targeted profiles in the content of the message, place the cursor where you want to insert them, and click the last icon in the toolbar, then click **[!UICONTROL Include]** and select **[!UICONTROL Greetings]**.

      ![Personalization menu with Include then Greetings selected in the email HTML content](assets/include-greetings.png)

      Browse to the preview tab to check personalization by selecting a recipient.
   
      ![Preview tab with a recipient selected and the personalized greeting highlighted in the email text](assets/perso-check.png)

      Learn more about personalization options in [Get started with personalization](personalize.md).

   * Insert a tracked link

      To take delivery recipients to an external address via an image or a text, select it and click the **[!UICONTROL Add a link]** icon in the toolbar.

      Enter the URL for the link in the **URL** field using the following format **https://www.myURL.com**, then confirm.

      ![Add hypertext link dialog with a URL entered and the Add button, over the selected text](assets/add-a-link.png)

   * Add a mirror page

      To allow your recipients to view your delivery content in a web browser, add a link to the [mirror page](mirror-page.md) of your message.

      Place the cursor where you want to insert this link, and click the last icon in the toolbar, then click **[!UICONTROL Include]** and select **[!UICONTROL link to mirror page]**.
      
      Learn more about managing the mirror page in [Add a link to the mirror page](mirror-page.md#link-to-mirror-page).

1. You can define additional parameters for your email such as sending a copy of your messages to a BCC address, changing the message format, setting a specific encoding, etc. Learn more in [Email parameters in Adobe Campaign](email-parameters.md).

1. Once the content is ready, click **Save**: it will now be displayed in your list of deliveries, in the **[!UICONTROL Campaigns > Deliveries]** tab.

Your first email delivery is ready. You now need to define the audience, validate the delivery and send it.

Learn how to create a workflow to import an email content in this [use case](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/load-delivery-content.html){target="_blank"}.

>[!MORELIKETHIS]
>
>* [Create a delivery](../start/create-message.md)
>* [Create and use an email template](create-templates.md)
>* [Select the audience of your email](../audiences/gs-audiences.md)
>* [Validate a delivery and send proofs](preview-and-proof.md)
>* [Configure and send the delivery](configure-and-send.md)
>* [Delivery best practices](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/delivery-best-practices.html){target="_blank"}

## Test and validate your emails

Campaign offers several ways to test and validate your emails before sending them to your audiences. Learn how to preview and test your email content in [Preview and test your email](../send/preview-and-proof.md).

You can:

* [Send proofs](preview-and-proof.md)
* [Add seed addresses](../audiences/test-profiles.md)
* [Check delivery analysis logs](delivery-analysis.md)

