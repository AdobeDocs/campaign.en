---
product: campaign
title: SpamAssassin
description: Learn how to set up email spam detection with SpamAssassin
feature: Email, Deliverability
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8be6836d-f7dc-4199-b2b2-b6a9cac9d162
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# SpamAssassin{#spamassassin}

>[!BEGINSHADEBOX]

**On this page:** Learn how to select a recipient in the Preview tab and read the Points / Rule / Description section so that you can score emails and see whether a message runs the risk of being considered as spam.

>[!ENDSHADEBOX]

Adobe Campaign can be configured to work with [SpamAssassin](https://spamassassin.apache.org){target="_blank"}, a third-party service used for email spam filtering. This allows you to score emails to determine whether a message runs the risk of being considered as spam by the anti-spam tools used upon receipt.

SpamAssassin leverages a variety of spam-detection techniques, including:

* DNS-based and fuzzy-checksum-based spam detection
* Bayesian filtering
* External programs
* Denylists
* Online databases

>[!NOTE]
>
>SpamAssassin must be installed and configured on the Adobe Campaign application server. For more on this, contact your Adobe representative.
>
>The rules that govern whether an element is spam or not are managed via SpamAssassin and can be edited by an administrator with privileges.

## Use SpamAssassin in Campaign {#using-spamassassin}

Once you have created your email delivery and defined its content, follow the steps below to evaluate the risks.

For more on creating and designing a delivery, refer to this [page](defining-the-email-content.md).


1. Go to the **[!UICONTROL Preview]** tab.
1. Select a recipient to preview your delivery.

   ![Delivery Preview tab with the recipient list open to choose a recipient for the anti-spam check](assets/s_tn_del_preview_spamassassin_recipient.png)

   >[!NOTE]
   >
   >If you do not select a recipient, the anti-spam checking cannot be performed.

1. A warning message gives the result of the test. If a high level of risk is detected, the following warning message is displayed:

   ![Preview tab warning: Anti-spam checking has detected a high risk for this email, with the More link](assets/s_tn_del_preview_spamassassin_ko.png)

1. Click the **[!UICONTROL More...]** link next to the warning.
1. Select the **[!UICONTROL Anti-spam checking]** tab.
1. Go to the **[!UICONTROL Points / Rule / Description]** section to view the reasons for this risk.

   ![Anti-spam checking tab with spam score, maximum authorized score and the Points / Rule / Description list](assets/s_tn_del_msg_spamassassin_ko.png)

>[!NOTE]
>
>Each time you click the **[!UICONTROL Anti-spam checking]**, the SpamAssassin service is called and the message is analyzed again for anti-spam detection. Make sure you changed your content before running the anti-spam analysis again.
