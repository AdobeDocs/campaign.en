---
title: SMS Send proofs
description: Learn how to send proofs of an SMS delivery
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: d2ec4d92-7f00-47c8-98e6-0613d6387de0
TQID: 'https://experienceleague.adobe.com/mAVky406-MXlkv76bqxfmolzhemVCUYKhQF1ESceRdE'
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
# Send a proof of an SMS delivery {#sms-proof}

>[!BEGINSHADEBOX]

**On this page:** Learn how to send a proof of an SMS delivery with a specific proof target, address substitution, or seed addresses, and run the analysis to make sure your content is approved before sending it to your audience.

>[!ENDSHADEBOX]

Adobe highly recommends setting up a delivery validation cycle. Make sure your content is approved before sending it to your audience.

You can send a proof for your SMS delivery to validate it: 

1. Click on **[!UICONTROL Send a proof]** button, a window will be opened

    ![Send a proof dialog with the Targeting mode list: specific proof target, address substitution, seed addresses, or both](assets/proof_targeting.png){zoomable="yes"}

    You have multiple modes to send a proof:

    * **[!UICONTROL Definition of a specific proof target]**: lets you query with filters the addresses in the database as the proof target
    * **[!UICONTROL Substitution of the address]**: lets you enter your test addresses and use the target recipient data to validate the content. The substitution addresses can be entered manually or selected from the drop-down list. The associated [enumeration](../../config/enumerations.md) is **[!UICONTROL Substitution address (rcpAddress)]**.
    By default, substitution is performed randomly, but you can select a specific recipient from the main target, via the **[!UICONTROL Detail]** icon.
    * **[!UICONTROL Seed addresses]**: lets you access seed addresses to be proof target. These addresses can be imported from a file or entered manually.
    * **[!UICONTROL Specific target and Seed addresses]**: lets you combine seed addresses and addresses from recipient.

1. After choosing your **[!UICONTROL Targeting mode]**, add your proof addresses according to it

    In the example below, we choose **[!UICONTROL Definition of a specific proof target]**, and add a recipient: 

    ![Send a proof dialog in Definition of a specific proof target mode with one recipient added and the Analyze button](assets/proof_recipient.png){zoomable="yes"}

1. Click on the **[!UICONTROL Analyze]** button.
Adobe Campaign will perform all the control before validating the send of proof. At the end of the analysis, the **[!UICONTROL Confirm delivery]** button will be clickable.

    ![Send a proof dialog after analysis: preparation complete, 1 message to send, analysis log, and Confirm delivery button](assets/proof_analyze.png){zoomable="yes"}

1. To send the proof of your SMS delivery, click on **[!UICONTROL Confirm delivery]** button.

If all is right at this stage, you can go forward and [send your SMS delivery to the audience](sms-audience.md).
