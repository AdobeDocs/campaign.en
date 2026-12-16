---
product: campaign
title: Personalized coupons
description: Learn how to create and insert personalized coupons
feature: Personalization
role: User
version: Campaign v8, Campaign Classic v7
exl-id: d5af1f98-42e8-4909-b2e6-be65c50c9874
TQID: 'https://experienceleague.adobe.com/RTn-nTK3YjtekmBU9BcSIK05n0eJX2EImRsJlHAUG48'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Personalized coupons{#personalized-coupons}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create anonymous and individual coupons, insert a coupon into an email delivery, and manage insufficient coupons so that you can give your recipients enhanced value for products and services.

>[!ENDSHADEBOX]

Adding coupons to your deliveries can give your recipients enhanced value for products and services. You can use the Campaign coupon module to create a set of coupons that you expect to add to upcoming marketing offers. When you are ready to create a delivery, assign the applicable coupons. Since coupons are valid for a select period, an assigned coupon is uniquely linked to its delivery message. Also, Campaign confirms that there are enough coupons for the number of messages before the delivery is sent.

>[!AVAILABILITY]
>
>Coupon management is not available in Campaign v8 in the context of an Enterprise (FFDA) deployment. Learn more in [Campaign v8 documentation](../architecture/enterprise-deployment.md).

Coupon management relies on a package which must be installed. To confirm that you have Coupon management, check **[!UICONTROL Administration > Configuration > Package management > Installed packages.]**

Coupon data can be imported and exported using CSV and XML formats. [Learn more](../start/import.md).

## Create a coupon {#creating-a-coupon}

The Coupon Management module gives you two options when creating coupons:

* **Anonymous**: A generic coupon for select recipients or lists of recipients.
* **Individual**: A personalized coupon for select recipients.

Before following the steps below, make sure that you know the type of coupon you want to create.

1. In the Campaign tree, go to **[!UICONTROL Resources > Campaign management > Coupons]**.

   ![Campaign tree with Resources, Campaign Management expanded and the Coupons node selected](assets/deliv_coup_01.png)

1. Click the **[!UICONTROL New]** button.
1. Enter the name of the coupon in the **[!UICONTROL Label]** field. A unique code has been automatically entered in **[!UICONTROL Coupon code]**. You can keep the code or enter a new one.

   ![Coupons list and General tab of a coupon with Label, Coupon code, Coupon type, Start date and End date fields](assets/deliv_coup_02.png)

1. Choose **[!UICONTROL Start date]** and **[!UICONTROL End date]** to set the period in which the coupon is valid.
1. In **[!UICONTROL Coupon type]**, choose Anonymous or Individual.

   **[!UICONTROL Anonymous coupons]** : An anonymous coupon is identical for all recipients. Confirm that Anonymous is selected in the **Coupon type** menu and click **Save** to generate the coupon.

   **[!UICONTROL Individual coupons]** : An individual coupon can be further personalized with additional coupon codes. For example, an individual coupon is created for a sale at a sports equipment store. However, the list of recipients is long and they do not share the same enthusiasm for a single sport. You can add code names for the individual coupon based upon a sport (e.g. soccer, football, baseball etc.) and send each code to the applicable recipients.

    1. When choosing Individual, a new tab, Coupons, appears on the lower left. Go to the **[!UICONTROL Coupons]** tab and click **[!UICONTROL Add]**.
    1. Enter a unique code for the individual coupon when prompted by the pop-up window.
    1. Click **[!UICONTROL Save]** to generate the coupon.

   For more details about the Coupons tab, see [Configure individual coupons](#configuring-individual-coupons).

   >[!NOTE]
   >
   >Individual coupons can be imported in bulk. For details regarding importing and exporting, refer to [Get started with profiles](../start/import.md).

### Configure individual coupons {#configuring-individual-coupons}

![Coupons tab of a coupon listing individual coupon codes, each with an Available status](assets/deliv_coup_03.png)

The Coupons tab is only available with Individual coupons. After a coupon is associated with a delivery, the Coupons tab provides the following details:

* **[!UICONTROL Status]** : Coupon availability.
* **[!UICONTROL Redeemed on]** : The date the coupon is redeemed.
* **[!UICONTROL Channel]** : The channel used to send the coupon.
* **[!UICONTROL Address]** : The recipients' email addresses.

Values for **[!UICONTROL status]**, **[!UICONTROL channel]**, and **[!UICONTROL address]** are automatically completed. However, the values for **[!UICONTROL redeemed on]** are not recovered by Campaign. They can be completed by importing a file that has the details for coupon redemption.

## Insert a coupon into an email delivery {#inserting-a-coupon-into-an-email-delivery}

In the example below, the delivery is created from the Home page. For detailed instructions on how to create a delivery, refer to [Send emails with Adobe Campaign](email.md).
1. Go to **[!UICONTROL Campaigns]** and choose **[!UICONTROL Deliveries]**.
1. Click **[!UICONTROL Create]**.

   ![Deliveries list on the Campaigns tab with the Create button highlighted](assets/deliv_coup_04.png)

1. Enter a name in **[!UICONTROL Label]** and click **[!UICONTROL Continue]**.
1. Click **[!UICONTROL To]** to add recipients.
1. Click **[!UICONTROL Add]** to choose recipients for the delivery. Once you have selected your recipients, click **[!UICONTROL Ok]** to return to the delivery.

   ![Select target dialog on the Main target tab with the Add button highlighted](assets/deliv_coup_05.png)

1. Enter a subject and add content to the message.

   ![Delivery editor with a subject and HTML content for the coupon email](assets/deliv_coup_06.png)

1. In the toolbar, click **[!UICONTROL Properties]** and choose the **[!UICONTROL Advanced]** tab.
1. Click the folder icon for **[!UICONTROL Coupon management]**.

   ![Delivery properties Advanced tab with the folder icon next to the Coupon field in Coupon management highlighted](assets/deliv_coup_07.png)

1. Choose the coupon and click **[!UICONTROL Ok]**. Click **[!UICONTROL Ok]** again.

   ![Coupon selection dialog listing coupon documents with Soccer coupons selected](assets/deliv_coup_08.png)

1. Click on the message to choose where you want to place the coupon.

   ![HTML content editor with the cursor placed where the coupon code is to be inserted](assets/deliv_coup_09.png)

1. Click the personalization icon to choose one of the following based upon the type of coupon:

    * Anonymous coupon: **[!UICONTROL Coupon > Coupon code]** 

      ![Personalization menu with Coupon then Coupon code selected, for an anonymous coupon](assets/deliv_coup_10.png)

    * Individual coupon: **[!UICONTROL Coupon value > Coupon code]** 

      ![Personalization menu with Coupon value then Coupon code selected, for an individual coupon](assets/deliv_coup_11.png)

      The coupon is inserted into the message as code rather than the name you assigned. The code is used within the Campaign ootb data model.

   ![Email content with the inserted coupon code script, couponValue.couponCode, highlighted](assets/deliv_coup_12.png)

1. Run a test to confirm the name you assigned to the coupon. Go to the **[!UICONTROL Preview]** tab and click **[!UICONTROL Test personalization]**. Choose a recipient for the test.

   ![Preview tab with the Test personalization menu open and the Recipient option highlighted](assets/deliv_coup_13.png)

   Following the test, the coupon should appear as the assigned name rather than the code.

   ![Preview of the email with the coupon code Trynow displayed in the message body](assets/deliv_coup_14.png)

1. In the toolbar, click **[!UICONTROL Send]** (upper left) and choose how you want to send the delivery.

   ![Send to the main delivery target dialog with the Deliver as soon as possible option and the Analyze button](assets/deliv_coup_15.png)

1. Click **[!UICONTROL Analyze]**. If the analysis log confirms that there are enough coupons for all recipients, click **[!UICONTROL Confirm delivery]** to send it.

   ![Delivery analysis log showing 2 coupons recycled and the Confirm delivery button available](assets/deliv_coup_16.png)

>[!NOTE]
>
>For instructions on how to manage insufficient coupons for a delivery, see [Manage insufficient coupons](#managing-insufficient-coupons).

To confirm that the delivery was successful:

1. Go to **[!UICONTROL Explorer > Resources > Campaign management > Coupons]**.
1. Click the **[!UICONTROL Deliveries]** tab.

   ![Deliveries tab of a coupon listing the deliveries that use it with their status and message counts](assets/deliv_coup_17.png)

   The status reads as **[!UICONTROL Finished]** for a successful delivery.

>[!NOTE]
>
>By default, the coupon management module uses an **nms:recipient** table. [Learn more](../dev/datamodel.md#ootb-profiles).
>
>Learn how to use a custom recipient table [in this page](../dev/custom-recipient.md).

## Manage insufficient coupons {#managing-insufficient-coupons}

The delivery analysis stops if there are fewer coupons than messages. In such a case, you can import more coupons or restrict the number of messages. Follow the instructions below if you want to limit the number of messages.

1. Go to the email delivery window.
1. Click **[!UICONTROL To]**.
1. In **[!UICONTROL Select target]**, go to the **[!UICONTROL Exclusions]** tab.

   ![Select target dialog with the Exclusions tab highlighted and the Edit link for exclusion settings](assets/deliv_coup_18.png)

1. In the exclusion settings section, click **[!UICONTROL Edit]**.
1. Enter the number of messages you want to send in **[!UICONTROL Limit delivery to...messages]** and click **[!UICONTROL Ok]**. You can send the delivery.

   ![Exclusion settings dialog with the Limit delivery to field set to 20 messages highlighted](assets/deliv_coup_19.png)

>[!NOTE]
>
>When managing a limited number of coupons, a delivery workflow lets you split the delivery based upon your criteria. It is a good option if you want to send coupons to a select population without restricting the target.
