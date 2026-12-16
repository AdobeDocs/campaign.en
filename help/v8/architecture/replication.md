---
title: Data replication
description: Technical workflows and data replication
feature: Workflows, FFDA
role: Developer
level: Intermediate
exl-id: 7b145193-d4ae-47d0-b694-398c1e35eee4
TQID: 'https://experienceleague.adobe.com/2twe2j5Hff6hTUPBos45bAKXOYP2YSVFGWyTJlvFuvI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Data replication {#wf-data-replication}

>[!BEGINSHADEBOX]

**On this page:** Learn how replication modes, policies, and technical workflows work to keep the Campaign local database and Cloud database synchronized in an Enterprise (FFDA) deployment, how to force data replication in your workflows, and how replication queues mitigate performance issues.

>[!ENDSHADEBOX]

## Principle

In the context of an [Enterprise (FFDA) deployment](enterprise-deployment.md), data replication ensures that the two databases, Campaign local database (PostgreSQL) and Cloud database ([!DNL Snowflake]), are operational in parallel and remain synchronized in real-time.

The Cloud database ([!DNL Snowflake]) is optimized for handling large data batches, such as updating 1 million addresses. Meanwhile, the Campaign local database (PostgreSQL) is better suited for individual or small-volume operations, like updating a single seed address. Synchronization occurs automatically and transparently in the background, ensuring data in Campaign local database (PostgreSQL) is duplicated in the Cloud database ([!DNL Snowflake]) in real-time, keeping both databases synchronized. Data synchronization involves schemas and tables, and data.

➡️ [Discover how data replication works in video](#video) 

## Replication modes {#modes}

Data replication can occur in different modes depending on the use case. 

* **On-the-fly replication** handles cases where real-time duplication is essential. It relies on specific technical threads to replicate data immediately for use cases like creating a diffusion or updating a seed address.
* **Scheduled replication** is used when immediate synchronization is not required. Scheduled replication uses specific [technical workflows](#workflows) that run every hour to synchronize data, such as typology rules. 

## Replication Policies

Replication policies define how much data is replicated from a Campaign local database (PostgreSQL) table. These policies depend on the size of the table and the specific use case. Some tables will have incremental updates when others will be entirely replicated. There are three main types of replication policies:

* **XS**: This policy is used for tables with relatively small sizes. The entire table is replicated in one shot. Incremental replication avoids repeatedly replicating the same data by using a timestamp pointer to replicate only recent changes.
* **SingleRow**: This policy replicates only one row at a time. It is typically used for on-the-fly replication involving current Campaign objects and related objects.
* **SomeRows**: This policy is designed for replicating a limited subset of data using query definitions or filters. It is used for larger tables where selective replication is necessary.

## Replication Workflows {#workflows}

Campaign v8 relies on specific technical workflows to manage scheduled data replication. These technical workflows are available from the **[!UICONTROL Administration > Production > Technical workflows > Full FFDA Replication]** node of Campaign Explorer. **They must not be modified.**

Technical workflows execute processes or jobs, scheduled on a regular basis on the server. The full list of technical workflows is detailed in [this page](https://experienceleague.adobe.com/docs/campaign/automation/workflows/introduction/wf-type/technical-workflows.html){target="_blank"}.

Technical workflows ensuring data replication are as follows:

|Technical workflow|Description|
|------|-----------|
|**[!UICONTROL Replicate Reference tables]** (ffdaReplicateReferenceTables)|Performs automatic replication of built-in tables that need to be present on Campaign local database (PostgreSQL) and Cloud database ([!DNL Snowflake]). It is scheduled to execute every hour, daily. If **lastModified** field exists, replication happens incrementally, otherwise the whole table is replicated.|
|**[!UICONTROL Replicate Staging data]** (ffdaReplicateStagingData)|Replicates staging data for unitary calls. It is scheduled to execute every hour, daily.|
|**[!UICONTROL Deploy FFDA immediately]** (ffdaDeploy)|Performs an immediate deployment to the Cloud database.|
|**[!UICONTROL Replicate FFDA data immediately]** (ffdaReplicate)|Replicates the XS data for a given external account.|

If needed, you can launch data synchronization manually. To do this, right-click on the **Scheduler** activity and select **Execute pending task(s) now**.

In addition to the built-in **Replicate Reference tables** technical workflow, you can force data replication in your workflows using one of these methods:

+++How to force data replication

* Add a specific **Javascript code** activity with the following code:

    ```javascript
    nms.replicationStrategy.StartReplicateStagingData("dem:sampleTable")
    ```

    ![JavaScript code activity with the script nms.replicationStrategy.StartReplicateStagingData for dem:sampleTable](assets/jscode.png)

* Add a specific **nlmodule** activity with the following command:

    ```bash
    nlserver ffdaReplicateStaging -stagingSchema -instance:acc1
    ```

    ![nlserver module activity with the parameter ffdaReplicateStaging -stagingSchema -instance:acc1](assets/nlmodule.png)

+++

<br/>

>[!NOTE]
>
>On-the-fly replication is handled by specific technical threads rather than workflows. Configuration for this mode is managed in the serverConf.xml file. You can configure the serverConf.xml to match specific use cases, such as requesting that XS tables are incrementally replicated rather than entirely. For more information, contact your Adobe representative.

## APIs

APIs enable replication of both custom and out-of-the-box data from Campaign local database (PostgreSQL) to Cloud database ([!DNL Snowflake]). These APIs allow you to bypass predefined workflows and customize replication for specific requirements, such as replicating custom tables.

Example:

```javascript
var dataSource = "nms:extAccount:ffda";
var xml = xtk.builder.CopyXxlData(
    <params dataSource={dataSource} policy="xs">
        <srcSchema name="cus:recipient"/>
    </params>
);
```

## Replication queues

When high volumes of replication requests occur simultaneously, performance issues may arise in the Cloud database ([!DNL Snowflake]) due to table-level locks during MERGE operations. To mitigate this, centralized replication workflows group requests into queues.

Each queue is handled by a technical workflow, which manages replication for a specific table, executing pending requests as a single MERGE operation. These workflows are triggered every 20 seconds to process new replication requests:

|Technical workflow|Description|
|------|-----------|
|**Replicate nmsDelivery queue** (ffdaReplicateQueueDelivery)|Queue for the `nms:delivery` table.|
|**Replicate nmsDlvExclusion queue** (ffdaReplicateQueueDlvExclusion)|Queue for the `nms:dlvExclusion` table.|
|**Replicate nmsDlvMidRemoteIdRel queue** (ffdaReplicateQueueDlvMidRemoteIdRel)|Queue for the `nms:dlvRemoteIdRel` table.|
|**Replicate nmsTrackingUrl queue** (ffdaReplicateQueueTrackingUrl)<br/>**Replicate nmsTrackingUrl queue in concurrency** (ffdaReplicateQueueTrackingUrl_2)|Queues in concurrency for the `nms:trackingUrl` table, utilizing two workflows to improve efficiency by processing requests based on different priorities.|

## Tutorial {#video}

This video presents the key concepts of which databases Adobe Campaign v8 uses, why data is being replicated, which data is being replicated and how the replication process works.

>[!VIDEO](https://video.tv.adobe.com/v/334460?quality=12)

Additional Campaign v8 Client Console tutorials are available [here](https://experienceleague.adobe.com/en/docs/campaign-learn/tutorials/overview).
