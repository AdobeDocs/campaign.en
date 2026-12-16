---
product: campaign
title: Inbox rendering in Campaign
description: Learn how to capture email renderings and make them available in a dedicated report
feature: Inbox Rendering, Monitoring, Email Rendering
role: User
version: Campaign v8, Campaign Classic v7
exl-id: a3294e70-ac96-4e51-865f-b969624528ce
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: 2317b1ea-6db4-58c7-851f-717a69c0f5c0
    internal-label: Inbox Rendering
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: aef0b685-fc31-54d4-b831-a87fdb9d69de
    internal-label: Email Rendering
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Inbox rendering{#inbox-rendering}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use Inbox rendering, understand Litmus tokens, and read the Inbox rendering report so that you can check that your message displays in an optimal way on a variety of web clients, web mails and devices.

>[!ENDSHADEBOX]

## About inbox rendering {#about-inbox-rendering}

Before hitting the **Send** button, make sure that your message will be displayed to the recipients in an optimal way on a variety of web clients, web mails and devices.

To allow this, Adobe Campaign leverages the [Litmus](https://litmus.com/email-testing){target="_blank"} web-based email testing solution to capture the renderings and make them available in a dedicated report. This enables you to preview the sent message in the different contexts in which it may be received and check the compatibility in major desktops and applications.

>[!CAUTION]
>Inbox rendering is not compatible with [recurring deliveries](../../automation/workflow/recurring-delivery.md).

Litmus is a feature-rich email validation and previewing application. It allows email content creators to preview their message content in over 70 email renderers, such as the Gmail inbox or the Apple Mail client.

The mobile, messaging and webmail clients available for **Inbox rendering** in Adobe Campaign are listed on the [Litmus website](https://litmus.com/email-testing){target="_blank"} (click **View all email clients**).

>[!NOTE]
>
>Inbox rendering is not necessary to test personalization in deliveries. Personalization can be checked with Adobe Campaign tools such as **[!UICONTROL Preview]** and [Proofs](preview-and-proof.md#send-proofs).

## About Litmus tokens {#about-litmus-tokens}

As Litmus is a third-party service, it works on a credit-per-usage model. Each time a user calls on the Litmus functionality, credit is deducted.

In Adobe Campaign, the credit corresponds to the number of available renderings (known as tokens).

>[!NOTE]
>
>The number of Litmus tokens available depends on the Campaign license that you purchased. Check your license agreement.

Each time you use the **[!UICONTROL Inbox rendering]** feature in a delivery, each rendering generated decreases your available tokens by one.

>[!IMPORTANT]
>
>Tokens account for each individual rendering and not for the whole Inbox rendering report, meaning that:  
>
>* Each time the Inbox rendering report is generated, one token per messaging client is deducted: one token for the Outlook 2000 rendering, one for the Outlook 2010 rendering, one for the Apple Mail 9 rendering, and so on.
>* For the same delivery, if you generate the Inbox rendering again, the number of available tokens is again decreased by the number of generated renderings.
>

The number of remaining available tokens is displayed in the [Inbox rendering report](#inbox-rendering-report).

![Inbox Rendering Results report with the number of tokens used out of the monthly package highlighted](assets/s_tn_inbox_rendering_tokens.png)

Typically, the Inbox rendering feature is used to test the HTML framework of a newly designed email. Each rendering requires approximately up to 70 tokens (depending on the number of environments generally tested on). However, in some cases you may require multiple inbox rendering reports to fully test your delivery. It could therefore take more tokens to complete several checks.

## Accessing the inbox rendering report {#accessing-the-inbox-rendering-report}

Once you have created your email delivery and defined its content as well as the targeted population, follow the steps below.

For more on creating, designing and targeting a delivery, refer to this [page](defining-the-email-content.md).


1. On the top bar of the delivery, click the **[!UICONTROL Inbox rendering]** button.

1. Select **[!UICONTROL Analyze]** to start the capture process.

   ![Inbox rendering button in the delivery toolbar and the Analyze button of the Inbox rendering dialog](assets/s_tn_inbox_rendering_button.png)

   A proof is sent. The rendering thumbnails can be accessed in that proof a few minutes after sending the emails. For more on sending proofs, refer to [Send proofs](preview-and-proof.md#send-proofs).

1. After being sent, the proof appears in the delivery list. Double-click it.

   ![Deliveries list with the proof of the email delivery selected after it was sent](assets/s_tn_inbox_rendering_delivery_list.png)

1. Go to the **Inbox Rendering** tab of the proof.

   ![Inbox Rendering tab of the proof, highlighted, with the report summary and Mobile section](assets/s_tn_inbox_rendering_tab.png)

   The Inbox rendering report is displayed.

## Inbox rendering report {#inbox-rendering-report}

This report displays the inbox renderings as they appear to the recipient. The renderings can differ based upon how the recipient opens the email delivery: in a browser, on a mobile device, or via an email application.

The top section presents the repartition of number of messages received, unwanted (spam), not received, or pending reception through a graphical color-coded representation.

![Pie chart of Inbox, Spam, Not received and Waiting for receipt, with Not received and Waiting hidden](assets/s_tn_inbox_rendering_summary.png){width="40%"}

Hover over the chart to display the details for each color. Click on an item on the list to hide or display the corresponding category in the chart.

The body of the report is divided into three parts: **[!UICONTROL Mobile]**, **[!UICONTROL Desktop]**, and **[!UICONTROL Webmails]**. Scroll down the report to display all the renderings grouped into these three categories.

![Webmails section of the Inbox rendering report with a card for each webmail and browser combination](assets/s_tn_inbox_rendering_report.png)

To get the details for each report, click the corresponding card. The rendering is displayed for the reception method selected.

![Detailed rendering of the email in Gmail on Chrome, opened from its card in the report](assets/s_tn_inbox_rendering_example.png)
