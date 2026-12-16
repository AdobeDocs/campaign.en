---
title: Share and sync audiences and profile attributes with Adobe Experience Platform
description: Learn how to sync Adobe Experience Platform audiences and profile attributes with Campaign
feature: Experience Platform Integration
role: Developer
level: Beginner
exl-id: 21cf5611-ccaa-4e83-8891-a1a2353515aa
TQID: 'https://experienceleague.adobe.com/sQgS-ig3-OfCLseGyqsbismNI-qqy1E2io6P17HZsUU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
---
# Share and sync audiences with Adobe Experience Platform {#gs-ac-aep}

>[!BEGINSHADEBOX]

**On this page:** Learn how to send Adobe Experience Platform audiences to Campaign, send delivery and tracking logs back to Adobe Experience Platform for analysis, and sync profile attributes so that they can be updated on a regular basis.

>[!ENDSHADEBOX]

The Adobe Campaign Managed Cloud Service Destination and Source connectors allow seamless integration between Adobe Campaign and Adobe Experience Platform. With this integration, you can:

* Send Adobe Experience Platform audiences over to Adobe Campaign, and send back delivery and tracking logs into Adobe Experience Platform for analysis purposes,
* Bring Adobe Experience Platform profile attributes into Adobe Campaign and have a sync process in place so that they can be updated on a regular basis.

## Send Adobe Experience Platform audiences to Campaign {#audiences}

The main steps to send Adobe Experience Platform audiences to Adobe Campaign and send back delivery and tracking logs are as follows:

* Use an Adobe Campaign Managed Cloud Services **Destination connection** to send Experience Platform segments over to Adobe Campaign:

    1. Access the Adobe Experience Platform Destinations catalog and create a new **[!UICONTROL Adobe Campaign Managed Cloud Services]** connection.
    1. Provide details on the Campaign instance to use and choose **[!UICONTROL Audience sync]** as the sync type.

        ![Configure new destination page in Experience Platform with Select sync type set to Audience sync](assets/aep-audience-sync.png){width="800" align="center"}

    1. Select the segments to send over to Adobe Campaign.
    1. Configure the attributes that you want to export in the audience. 
    1. Once the flow has been configured, the selected audiences will be available for activation into Adobe Campaign.

        ![Adobe Campaign console list of AEP Audiences folder showing synced segments and audience details](assets/aep-destination.png){width="800" align="center"}

    Detailed information on how to configure the destination is available in [Adobe Campaign Managed Cloud Services connection documentation](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}

* Use an Adobe Campaign Managed Cloud Services **Source connection** to send Adobe Campaign delivery and tracking logs over to Adobe Experience Platform:

    To do this, configure a new Adobe Campaign Managed Cloud Services **Source connection** to ingest Campaign events into Adobe Experience Platform. Provide details on the Campaign instance and the schema to use, select a dataset where data should be ingested, then configure the fields to retrieve. [Learn how to create an Adobe Campaign Managed Cloud Services source connection](https://www.adobe.com/go/sources-campaign-ui-en)

    ![Adobe Campaign Tracking Logs dataset activity page with ingested records, batches and Success status](assets/aep-logs.png){width="800" align="center"}

## Sync profile attributes between Adobe Experience Platform and Adobe Campaign {#profile}

By connecting Adobe Campaign with Adobe Experience Platform, you can bring in additional profile attributes which are tied to a profile on Adobe Experience Platform and have a sync process in place so that they are updated in the Adobe Campaign database. 

For example, let's say you are capturing opt-in and opt-out values in Adobe Experience Platform. With this connection, you can bring over these values into Adobe Campaign and have a sync process in place so that they are updated on a regular basis.

>[!NOTE]
>
>Profile attributes sync is available for profiles that are already present in Adobe Campaign database.

The main steps to sync Adobe Experience Platform profile attributes with Adobe Campaign are as follows:

1. Access the Adobe Experience Platform Destinations catalog and create a new **[!UICONTROL Adobe Campaign Managed Cloud Services]** connection.
1. Provide details on the Campaign instance to use and choose **[!UICONTROL Profile sync (Update only)]** as the sync type.

    ![Configure new destination page in Experience Platform with Select sync type set to Profile sync (Update only)](assets/aep-profile-sync.png){width="800" align="center"}

1. Select the segments targeting the profiles to update into Adobe Campaign database.
1. Configure the profile attributes that you want to update into Adobe Campaign. 
1. Once the flow has been configured, the selected profile attributes will be synced with Adobe Campaign and updated for all the profiles targeted by the segments configured in the destination.

Detailed information on how to configure the destination is available in [Adobe Campaign Managed Cloud Services connection documentation](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}