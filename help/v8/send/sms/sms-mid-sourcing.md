---
title: SMS in a mid-sourcing infrastructure
description: Learn how to configure a SMS delivery in a mid-sourcing infrastructure
feature: SMS
role: User
level: Beginner, Intermediate
exl-id: b5eb9eaa-0ca8-478c-9ed5-e5006e9b5609
TQID: 'https://experienceleague.adobe.com/JMj3tFG6i-bWXlEGyvFzlNpAj4fZoqZC4mdej5N3Qcw'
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# SMS in a mid-sourcing infrastructure {#sms-mid}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create the SMS operator, the SMS external account, and the SMPP external account, and configure a delivery template that references the external account to streamline the sending process in a mid-sourcing infrastructure.

>[!ENDSHADEBOX]

Sending SMS deliveries with a mid-sourcing infrastructure requires: 

1. An SMS Operator on the Mid-server. [Learn how to create it here](#sms-operator-mid)
1. An SMS external account on the Marketing server that will use the operator created before. [Learn how to create it here](#sms-external-account)
1. An SMPP external account on the Mid server, specifying the Channel and Mid-sourcing Delivery mode. [Learn how to create it here](#smpp-external-account-mid)
1. A delivery template that references the external account to streamline the sending process. [Learn how to create it here](#sms-delivery-template)

## Create the SMS operator on the Mid-server {#sms-operator-mid}

First, you need to create an SMS operator on the Mid-server, that will be used by the SMS external account on the Marketing server.

To create your SMS operator, follow the steps below: 

1. In **[!UICONTROL Administration]** > **[!UICONTROL Access management]** > **[!UICONTROL Operators]**, click on the **[!UICONTROL New]** and fill in the form in the new window opened. 

    * **[!UICONTROL Name (login)]** and **[!UICONTROL Label]** are mandatory.
    * Password is not mandatory but highly recommended for security.

    Note that the Name (login) is to be later used to name your SMPP external account in the Mid-server.

    ![New SMS operator form on the mid-server with Name (login), Password and Label, and the Add button for rights](assets/smsoperator_mid.png){zoomable="yes"}

1. In **[!UICONTROL Groups and named rights]** part, click on **[!UICONTROL Add]** button.
On the new window opened, choose **[!UICONTROL Named rights]** in the **[!UICONTROL Folder]** list, and select **[!UICONTROL ADMINISTRATION]** in the right list.

1. Click on **[!UICONTROL Ok]** button.

    ![Add groups or named rights dialog with the ADMINISTRATION named right selected](assets/smsoperator_rights.png){zoomable="yes"}

1. Click on **[!UICONTROL Save]** button to finalize the creation of your SMS operator. 

    ![SMS operator form with the ADMINISTRATION right added and the Save button highlighted](assets/smsoperator_save.png){zoomable="yes"}

You can see it in the operators list now.

![Operators list showing the new Mid sms operator (smsOperator)](assets/smsoperator_list.png){zoomable="yes"}

## Create an SMS external account on the Marketing server {#sms-external-account}

In a mid infrastructure, you need to create an SMS external account on the Marketing server as below

>[!IMPORTANT]
>
>Using the same account and password for multiple external SMS accounts can result in conflicts and overlap between the accounts. Learn more on [SMS troubleshooting page](smpp-connection.md#sms-troubleshooting). 

1. In **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**, click the **[!UICONTROL New]** icon

    ![External Accounts list in Administration > Platform with the New icon highlighted](assets/sms_extaccount.png){zoomable="yes"}

1. Set up the **[!UICONTROL Label]** and the **[!UICONTROL Internal name]** of your external account. Define the account type as **[!UICONTROL Routing]**, check the **[!UICONTROL Enabled]** box, select **[!UICONTROL Mobile (SMS)]** for the channel, and **[!UICONTROL Mid-sourcing]** for the delivery mode.

    ![External account General tab: Routing type, Enabled, Mobile (SMS) channel and Mid-sourcing delivery mode](assets/mid_smsextaccount.png){zoomable="yes"}

1. In the **[!UICONTROL Mid-sourcing]** tab, fill in the form with the mid-sourcing server URL and the SMS operator created previously on the mid server.

    Confirm the connection by clicking on **[!UICONTROL Test the connection]** button.

    ![Mid-sourcing tab with server URL, SMS operator account, password and Test the connection button](assets/midtab_smsextaccount.png){zoomable="yes"}

1. Click **[!UICONTROL Save]**.

## Create an SMPP external account on the Mid-server {#smpp-external-account-mid}

>[!IMPORTANT]
>
>Using the same account and password for multiple external SMS accounts can result in conflicts and overlap between the accounts. Refer to the [SMS troubleshooting page](smpp-connection.md#sms-troubleshooting).

The goal is now to establish your SMPP external account on the Mid-server.

To do this, follow the steps below: 

1. In **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]** of the Mid-server, click the **[!UICONTROL New]** icon

1. Set up the **[!UICONTROL Label]** and the **[!UICONTROL Internal name]** of your external account. 

    >[!WARNING]
    >
    >When assigning an Internal name, make sure to follow the specified naming convention: `SMS Operator Name_Internal Name of the Marketing SMS external account`.
    >

    Define the account type as **[!UICONTROL Routing]**, check the **[!UICONTROL Enabled]** box, select **[!UICONTROL Mobile (SMS)]** for the channel, and **[!UICONTROL Bulk delivery]** for the delivery mode.
    ![Mid-server external account General tab: Routing type, Enabled, Mobile (SMS) channel and Bulk delivery mode](assets/mid_extaccount.png){zoomable="yes"}

1. In the **[!UICONTROL Mobile]** tab, keep **[!UICONTROL Extended generic SMPP]** in the **[!UICONTROL Connector]** drop-down list.
    
    The **[!UICONTROL Send messages through a dedicated process]** box is checked by default.

    ![Mobile tab with the Extended generic SMPP connector and Send messages through a dedicated process checked](assets/sms_extaccount_connector.png){zoomable="yes"}

    To set up the connection, you need to fill the tabs of this form. For details, [learn more about SMPP external account](smpp-external-account.md#smpp-connection-settings).

## Configure the delivery template {#sms-delivery-template}

To facilitate the creation of your SMS delivery, create an SMS delivery template where all your settings are referenced.

In **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]** on the Marketing server, right click on the existing Mobile delivery template, and choose **[!UICONTROL Duplicate]**.

![Delivery templates list with Duplicate selected in the context menu for the Mobile (SMS) template](assets/sms_template_duplicate.png){zoomable="yes"}

Change the **[!UICONTROL Label]** and the **[!UICONTROL Internal name]** of your template to easily recognize it, and click on **[!UICONTROL Properties]** button.

![Duplicated delivery template with Label and Internal name fields and the Properties button highlighted](assets/sms_template_name.png){zoomable="yes"}

In the **[!UICONTROL General]** tab, in **[!UICONTROL Routing]**, select your SMPP external account. 

![Delivery properties General tab with the Routing field set to the SMPP external account](assets/mid_template.png){zoomable="yes"}

In the **[!UICONTROL SMS]** tab, you can add optional parameters to your template.

![Delivery properties SMS tab with general parameters and optional SMPP parameters (TLV)](assets/sms_template_properties.png){zoomable="yes"}

[Learn more about this SMS tab configuration](sms-delivery-settings.md).
