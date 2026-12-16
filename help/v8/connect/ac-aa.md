---
title: Work with Campaign and Adobe Analytics
description: Learn how to integrate Campaign and Analytics
feature: Analytics Integration, Reporting
role: Admin, User
level: Beginner
exl-id: 11370fb6-e192-4626-944e-b80a7496e50d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/AdMAot4jNWYNIbQVxEYvvodsffQ-kc405Dk8D5FwHFk'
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
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Work with Campaign and Adobe Analytics {#ac-aa}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create a report suite, conversion variables, success events and a classification set in Adobe Analytics, then configure your Campaign external account so that you can send email campaign indicators and attributes to Adobe Analytics.

>[!ENDSHADEBOX]

You can configure Adobe Analytics to integrate Campaign and Analytics.

This integration allows Adobe Campaign and Adobe Analytics to interact through the **Web Analytics connectors** add-on. This integration sends indicators and attributes of email campaigns delivered by Adobe Campaign to Adobe Analytics.
 
>[!NOTE]
>
>As a Managed Cloud Services user, [contact Adobe](../start/campaign-faq-comprehensive.md#support) to connect Campaign with [!DNL Adobe CX Enterprise] services and solutions. The Web Analytics connector add-on must be installed on your environment, through the dedicated package.

Using Adobe Analytics Connector, Adobe Campaign has a way of measuring internet audience (Web Analytics). The Web analytics tools enable Adobe Campaign to forward indicators and campaign attributes to Analytics.

The action perimeter of each tool is as follows:

* **Adobe Analytics** marks the email campaigns launched with Adobe Campaign

* **Adobe Campaign** sends the indicators and campaign attributes to the connector, which in turn forwards them to the Web analytics tool


>[!CAUTION]
>
>Adobe Analytics Connector is not compatible with Transactional messaging (Message Center).

To set up Campaign-Analytics connection, you must perform the following operations:

1. [Create your Report suite in Adobe Analytics](#report-suite-analytics)
1. [Configure your Conversion variables and Success events](#configure-conversion-success)
1. [Create a classification set](#create-classification-set)
1. [Configure your external account in Adobe Campaign](#external-account-ac)

## Create your Analytics Report suite {#report-suite-analytics}

To create your **[!UICONTROL Report suite]** in [!DNL Adobe Analytics], follow the steps below:

1. From [!DNL Adobe Analytics], select the **[!UICONTROL Admin tab]** then click **[!UICONTROL All admin]**.

   ![Adobe Analytics Admin menu with All admin highlighted](assets/analytics_connnector_1.png)

1. Click **[!UICONTROL Report suites]**.

   ![Admin page in Adobe Analytics with the Report suites link highlighted](assets/analytics_connnector_2.png)

1. From the **[!UICONTROL Report suite manager]** page, click **[!UICONTROL Create new]** then **[!UICONTROL Report suite]**.

   For the detailed procedure on **[!UICONTROL Report suite]** creation, refer to [Adobe Analytics Documentation](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/c-new-report-suite/t-create-a-report-suite#prerequisites){target="_blank"}.

   ![Report Suite Manager with Create New menu open and Report Suite option](assets/analytics_connnector_3.png)

1. Select a template. 

1. Configure your new report suite with the following information:

   * **[!UICONTROL Report Suite ID]**
   * **[!UICONTROL Site Title]**
   * **[!UICONTROL Time Zone]**
   * **[!UICONTROL Go Live Date]**
   * **[!UICONTROL Estimated Page Views Per Day]**

   ![Configure Your New Report Suite form with ID, site title, time zone, go live date and page views](assets/analytics_connnector_4.png)

1. When configured, click **[!UICONTROL Create report suite]**.

## Configure your Conversion variables and Success events {#configure-conversion-success}

After creating your **[!UICONTROL Report suite]**, you need to configure your **[!UICONTROL Conversion variables]** and **[!UICONTROL Success events]** as follows:

1. Select your previously configured **[!UICONTROL Report suite]**. 

1. From the **[!UICONTROL Edit settings]** button, select  **[!UICONTROL Conversion]** >  **[!UICONTROL Conversion variables]**.

   ![Edit Settings menu with Conversion > Conversion Variables highlighted](assets/analytics_connnector_5.png)

1. Click **[!UICONTROL Add new]** to create the identifiers required for measuring the impact of the email campaign, i.e. the internal campaign name (cid) and the iNmsBroadlog (bid) table ID.

   To learn how to edit **[!UICONTROL Conversion variables]**, refer to this [Adobe Analytics Documentation](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/t-conversion-variables-admin.html#admin-tools){target="_blank"}.
   
   ![Conversion variables list with eVar 5 named Campaign ID and eVar 6 named Broadlog ID](assets/analytics_connnector_6.png)

1. Click **[!UICONTROL Save]** when done.

1. Then, to create your **[!UICONTROL Success events]**, select **[!UICONTROL Conversion]** >  **[!UICONTROL Success events]** from the  **[!UICONTROL Edit settings]** button.

   ![Edit Settings menu with Conversion > Success Events highlighted](assets/analytics_connnector_7.png)

1. Click **[!UICONTROL Add new]** to configure the following **[!UICONTROL Success events]**:

   * **[!UICONTROL Clicked]**
   * **[!UICONTROL Opened]**
   * **[!UICONTROL Person clicks]**
   * **[!UICONTROL Processed]**
   * **[!UICONTROL Scheduled]**
   * **[!UICONTROL Sent]**
   * **[!UICONTROL Total bounces]**
   * **[!UICONTROL Unique Clicks]**
   * **[!UICONTROL Unique Opens]**
   * **[!UICONTROL Unsubscribed]**

   To learn how to configure **[!UICONTROL Success events]**, refer to this [Adobe Analytics Documentation](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/conversion-variables/success-event.html)

   ![Custom Success Events list with events 7 to 16 enabled: Clicked, Opened, Sent, Unsubscribed](assets/analytics_connnector_8.png)

1. Click **[!UICONTROL Save]** when done.

## Create a classification set {#create-classification-set}

Since the migration to the Adobe Analytics 2.0 API, you also need to create a **[!UICONTROL Classification set]** in Adobe Analytics before you configure your external account in Campaign. This classification set links the conversion variable you just created (your internal campaign name) to the report suite, so Campaign can automatically discover and use it when you configure the external account in the next step.

To create your classification set:

1. From the [!DNL Adobe Analytics] top menu bar, select **[!UICONTROL Components]** > **[!UICONTROL Classification sets]**, then click **[!UICONTROL New]**.

   ![Adobe Analytics Components menu with Classification sets highlighted](assets/analytics_connnector_16.png)

1. In the **[!UICONTROL Add New Classification Set]** dialog:

   ![Add New Classification Set dialog with name, Primary type, notifications and report suite subscription](assets/analytics_connnector_17.png)

   * Enter a **[!UICONTROL Name]** for the classification set.
   * Set the **[!UICONTROL Type]** to **[!UICONTROL Primary]**.
   * In **[!UICONTROL Job notifications]**, choose who should be notified on success or failure of the classification set jobs, and provide the corresponding email addresses.
   * In **[!UICONTROL Subscriptions]**, select your report suite and the conversion variable you created for the internal campaign name in the previous step.

1. Click **[!UICONTROL Save]**.

For more information on classification sets, refer to the [Adobe Analytics documentation](https://experienceleague.adobe.com/en/docs/analytics/components/classifications/sets/create-set){target="_blank"}.

When your report suite, conversion variables, success events, and classification set are configured, you will need to configure the **[!UICONTROL External accounts]** in Adobe Campaign.

## Configure your Campaign external account {#external-account-ac}

You now need to configure your **[!UICONTROL Web Analytics]** external account in Adobe Campaign to enable the sync between the two solutions.

Note that if one of your **[!UICONTROL Report suite]**, **[!UICONTROL Conversion variables]** or **[!UICONTROL Success events]** is not visible when configuring your external account, this means that you are missing a permission for this newly created component in the **[!UICONTROL Product profile]** associated to the user. 

For more information on this, refer to the [Product profiles for Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-console/permissions/product-profile.html#product-profile-admins){target="_blank"} page.

1. Browse to the **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External accounts]** folder of the Adobe Campaign explorer tree and click **[!UICONTROL New]**.

   ![External Accounts list in Campaign Explorer with the New button indicated](assets/analytics_connnector_9.png)

1. Use the drop-down list to select the **[!UICONTROL Web Analytics]** type and **[!UICONTROL Adobe Analytics]** from the **[!UICONTROL Integration]** drop-down.

   ![New external account with Web Analytics type and Adobe Analytics integration, Configure link](assets/analytics_connnector_10.png)

1. Click **[!UICONTROL Configure]** next to the **[!UICONTROL Integration]** drop-down.

1. From the **[!UICONTROL Configure Analytics integration]** window, map your external account with your previously created Report suite providing the following information: 

   * **[!UICONTROL E-Mail]**
   * **[!UICONTROL IMS Org]**
   * **[!UICONTROL Analytics Company]**
   * **[!UICONTROL Report Suite]**


1. From the **[!UICONTROL eVars]** category, map the two **[!UICONTROL Conversion variables]** configured in [!DNL Adobe Analytics].

   >[!NOTE]
   >
   >The Campaign ID and Broadlog ID fields are collected via JavaScript on the landing page or through processing rules. [Learn more on processing rules](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules)

   ![Configure Integration with Adobe Analytics tab mapping report suite, eVars and success events](assets/analytics_connnector_11.png)

1. From the **[!UICONTROL Events]** category, map the ten **[!UICONTROL Success events]** configured in [!DNL Adobe Analytics].

1. Click **[!UICONTROL Submit]** when done. Adobe Campaign will create a **[!UICONTROL Data source]**, **[!UICONTROL Calculated metrics]**, **[!UICONTROL Remarketing segments]** and **[!UICONTROL Classifications]** in the mapped Analytics **[!UICONTROL Report Suite]**.

   Once this sync between [!DNL Adobe Analytics] and Adobe Campaign is done, you can close the window.

1. Settings can be viewed from the **[!UICONTROL Data Settings]** tab from the **[!UICONTROL Configure Analytics integration]** window. 

   Using the **[!UICONTROL Sync]** button, [!DNL Adobe Campaign] will sync the name changes done in [!DNL Adobe Analytics]. If the component is deleted in [!DNL Adobe Analytics], the component will be strikethrough in [!DNL Adobe Campaign] or displayed with a **not found** message.

   ![Data Settings tab listing integration eVars, events and classifications, with Sync button](assets/analytics_connnector_12.png)

   >[!NOTE]
   >
   > You cannot add or remove segments in this version of Campaign v8.
   
1. From your **[!UICONTROL External account]**, click the **[!UICONTROL Enrich the formula...]** link to change the URL calculation formula to specify the Web analytics tool integration information (campaign IDs) and the domains of the sites whose activity must be tracked.

   ![External account with the Enrich the formula link highlighted](assets/analytics_connnector_13.png)

1. Specify the domain name(s) of the sites.

   ![Enrichment of calculation formula for tracked URLs dialog with the Domain(s) field](assets/analytics_connnector_14.png)

1. Click **[!UICONTROL Next]** and make sure the domain names have been saved.

   ![Calculation formula editor with the Overload the formula option and tracking script](assets/analytics_connnector_15.png)

1. If necessary, you can overload the calculation formula. To do this, check the box and edit the formula directly in the window.

   >[!IMPORTANT]
   >
   >This configuration mode is reserved for expert users: any error in this formula may result in stopped email deliveries.

1. The **[!UICONTROL Advanced]** tab lets you configure or modify more technical settings.

    * **[!UICONTROL Lifespan]**: lets you specify the delay (in days) after which the web events are recovered in Adobe Campaign by technical workflows. Default: 180 days.
    * **[!UICONTROL Persistence]**: lets you specify the period during which all web events (a purchase for example) can be attributed to a re-marketing campaign. Default: 7 days.

>[!NOTE]
>
>If you are using several audience measuring tools, you can select **[!UICONTROL Other]** in the **[!UICONTROL Partners]** drop-down list when creating the external account. You may only reference one external account in the delivery properties: you will therefore need to adapt the formula of tracked URLs by adding the parameters expected by the Adobe and all other measuring tools used.

## Technical workflow of web analytics processes {#technical-workflows-of-web-analytics-processes}

Data exchange between Adobe Campaign and Adobe Analytics is handled by a technical workflow which runs as a background task.

This workflow is available from Campaign Explorer tree, under the **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** > **[!UICONTROL Web analytics process]** folder.

![Web Analytics process technical workflow with signal, delta calculation and indicator sending steps](assets/webanalytics_workflows.png)

The **[!UICONTROL Sending of indicators and campaign attributes]** workflow lets you send email campaign indicators via Adobe Campaign to the [!DNL CX Enterprise] using Adobe Analytics Connector. This workflow is triggered at 4am every day and it can take 24 hours for the data to be sent to Analytics.

Please note that this workflow should not be restarted or else it will resend all the prior data which can skew Analytics results.

The indicators involved are:
      
* **[!UICONTROL Messages to deliver]** (@toDeliver)
* **[!UICONTROL Processed]** (@processed)
* **[!UICONTROL Success]** (@success)
* **[!UICONTROL Total count of opens]** (@totalRecipientOpen)
* **[!UICONTROL Recipients who have opened]** (@recipientOpen)
* **[!UICONTROL Total number of recipients who clicked]** (@totalRecipientClick)
* **[!UICONTROL People who clicked]** (@personClick)
* **[!UICONTROL Number of distinct clicks]** (@recipientClick)
* **[!UICONTROL Opt-Out]** (@optOut)
* **[!UICONTROL Errors]** (@error)

>[!NOTE]
>
>Data sent is the delta based on the last snapshot which may lead to negative values in the metric data.

The attributes sent are as follows:

* **[!UICONTROL Internal name]** (@internalName)
* **[!UICONTROL Label]** (@label)
* **[!UICONTROL Label]** (operation/@label): only if the **Campaign** package is installed
* **[!UICONTROL Nature]** (operation/@nature): only if the **Campaign** package is installed
* **[!UICONTROL Tag 1]** (webAnalytics/@tag1)
* **[!UICONTROL Tag 2]** (webAnalytics/@tag2)
* **[!UICONTROL Tag 3]** (webAnalytics/@tag3)
* **[!UICONTROL Contact date]** (scheduling/@contactDate)

## Track deliveries {#tracking-deliveries-in-adobe-campaign}

In order for the [!DNL CX Enterprise] to be able to track activity on the sites once the delivery is sent by Adobe Campaign, you need to reference the matching connector in the delivery properties. To do this, apply the following steps:

1. Open the delivery of the campaign to be tracked.

   ![Email delivery in a campaign workflow with an arrow to the delivery Properties button](assets/webanalytics_delivery_properties_003.png)

1. Open the delivery properties.
1. Go to the **[!UICONTROL Web Analytics]** tab and select the previously created external account. Refer to [Configure your external account in Adobe Campaign](#external-account-ac).

   ![Delivery properties Web Analytics tab with the Web Analytics account list showing Adobe Analytics integration](assets/webanalytics_delivery_properties_002.png)

1. You can now send your delivery and access your report for it in Adobe Analytics.


## Create a re-marketing campaign {#create-a-re-marketing-campaign}

To prepare your re-marketing campaign, simply create delivery templates to be used for re-marketing type campaigns. Then configure your re-marketing campaign and link it to a segment. Each segment must have a different re-marketing campaign.

Re-marketing campaigns are started automatically once Adobe Campaign has finished recovering the segments analyzing the behavior of people targeted by the initial campaign. In case of cart abandonment or product viewing without a purchase, a delivery is sent to the concerned recipients in order for their site browsing to finalize their purchase.

Adobe Campaign provides personalized delivery templates which you can use or base yourselves on to prepare campaigns.

1. From the **[!UICONTROL Explorer]**, go to the **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]** folder of the Adobe Campaign tree.
1. Duplicate the **[!UICONTROL Email delivery (re-marketing)]** template or the re-marketing template examples offered by Adobe Campaign.
1. Personalize the template to suit your needs and save it.
1. Create a new campaign and select the **[!UICONTROL Re-marketing campaign]** template from the drop-down list.
1. Click the **[!UICONTROL Configure...]** link to specify the segment and delivery template linked to the campaign.
1. Select the Analytics e[xternal account](#external-account-ac), and the concerned segment.
1. Select the delivery template to be used for this re-marketing campaign, then click **[!UICONTROL Finish]** to close the window.
1. Click **[!UICONTROL OK]** to close the campaign window.

The **[!UICONTROL Re-marketing efficiency]** report is accessed via the global reports page. It lets you view the number of contacts converted (i.e. having purchased something) in relation to the number of cart abandonments following the Adobe Campaign re-marketing campaign. The conversion rate is calculated per week, month or since the start of synchronization between Adobe Campaign and Adobe Analytics.

**Related topics**

* [Campaign - Experience Cloud Triggers integration](ac-triggers.md)
