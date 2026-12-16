---
title: New Campaign v8 APIs
description: New Campaign v8 APIs
feature: Architecture, API, FFDA
role: Developer
level: Intermediate
exl-id: dd822f88-b27d-4944-879c-087f68e79825
TQID: 'https://experienceleague.adobe.com/QH0Vnh9hi9bHuaY16UTn26NkuIIsb04dyNMhzkrpVdQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
---
# Specific FFDA Campaign APIs{#gs-new-api}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use the xtk.session.ingest and xtk.session.ingestExt APIs in a workflow or SOAP call to insert, update, or delete data so that you can manage data between the Campaign local database and Cloud database in an Enterprise (FFDA) deployment.

>[!ENDSHADEBOX]

In the context of an [Enterprise (FFDA) deployment](enterprise-deployment.md), Campaign v8 comes with two specific APIs to manage data between Campaign local database and Cloud database. Prerequisites to use them are to enable the staging mechanism on the schema. [Learn more](staging.md)

* Ingestion API: **xtk.session.ingest**

    This API is dedicated to Data Insert only. [Learn more](#data-insert-api)
    
* Data update/delete API: **xtk.session.ingestExt**

    This API is used to update or delete data. [Learn more](#data-update-api)

A dedicated built-in workflow will synchronize the data in the Cloud Database.

## Insert data{#data-insert-api}

The **xtk.session.ingest** API is dedicated to Data Insert only. No update/delete.

### Insert with no reconciliation{#insert-no-reconciliation}

**In a workflow**

Use the following code in a **Javascript code** activity to insert data in the Cloud database without reconciliation:

```javascript
var xmlStagingSampleTable = <sampleTableStg
                                testcol1="testValue1"
                                testcol2="testValue2"
                                xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Once the workflow is executed, the staging table is fed as expected.

**From a SOAP call**

1. Get the authentication token. 
1. Trigger the API. The payload is:
    
    ```xml
    <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
    <soapenv:Header/>
    <soapenv:Body>
        <urn:Ingest>
            <urn:sessiontoken>___xxxxxxx-xxxx-xxx-xxx-xxxxxxxxxxx</urn:sessiontoken>
            <urn:domDoc>
                <sampleTableStg
                    testcol1="Test Value 1 (from SOAP)"
                    testcol2="Test Value 2 (from SOAP)"
                    xtkschema="dem:sampleTableStg">
                </sampleTableStg>
            </urn:domDoc>
        </urn:Ingest>
    </soapenv:Body>
    </soapenv:Envelope>
    ```

1. The UUID is sent back in the SOAP response:

    ```xml
    <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
    <SOAP-ENV:Body>
        <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
            <pstrSUuids xsi:type="xsd:string">e1e7c8b3-6f79-44da-a72d-49ed0f73db2c</pstrSUuids>
        </IngestResponse>
    </SOAP-ENV:Body>
    </SOAP-ENV:Envelope>
    ```

As a result, the staging table is fed as expected.

![Staging schema Sample Table (Staging) content listing four records with Test Col 1 and Test Col 2 values](assets/no-reconciliation.png)

### Insert with reconciliation

**In a workflow**

Use the following code in a **Javascript code** activity to insert data in the Cloud database with reconciliation:

```javascript
var xmlStagingSampleTable = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue1"
                              testcol2="testValue2"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;         
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Once the workflow is executed, the staging table is fed as expected.

![Staging schema Sample Table (Staging) content now listing six records, including ABC12345 and ABDCD321](assets/with-reconciliation.png)


**From a SOAP call**

1. Get the authentication token. 
1. Trigger the API. The payload is:
    
    ```xml
    <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
    <soapenv:Header/>
    <soapenv:Body>
      <urn:Ingest>
         <urn:sessiontoken>___5e71f4bf-d38a-4ba8-ac15-35a958f7f138</urn:sessiontoken>
         <urn:domDoc>
            <sampleTableStg  _key="@id" id="ABDCD321"
                 testcol1="Test Value 1 (from SOAP)"
                 testcol2="Test Value 2 (from SOAP)"
                 xtkschema="dem:sampleTableStg">
             </sampleTableStg>
         </urn:domDoc>
      </urn:Ingest>
     </soapenv:Body>
    </soapenv:Envelope>
    ```

1. In this case the UUID is not provided back to the response because it has been provided in the payload. The response is:

    ```xml
    <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
    <SOAP-ENV:Body>
        <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
            <pstrSUuids xsi:type="xsd:string"/>
        </IngestResponse>
    </SOAP-ENV:Body>
    </SOAP-ENV:Envelope>
    ```

As a result, the staging table is fed as expected.

## Update or delete data{#data-update-api}

The **xtk.session.IngestExt** API is optimized for data update/delete. For insert only, prefer **xtk.session.ingest**. Insert works when the record key is not in the staging table.

### Insert / update

**In a workflow**

Use the following code in a **Javascript code** activity to update data in the Cloud database:

```javascript
var xmlStagingRecipient = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue A (updated)"
                              testcol2="testValue B (updated)"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
xtk.session.IngestExt(xmlStagingRecipient);
```

Once the workflow is executed, the staging table is updated as expected.

![Staging table content where record ABC12345 now shows testValue A (updated) and testValue B (updated)](assets/updated-data.png)

**From a SOAP call**

1. Get the authentication token. 
1. Trigger the API. The payload is:
    
    ```xml
    <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
    <soapenv:Header/>
    <soapenv:Body>
        <urn:IngestExt>
            <urn:sessiontoken>___444cd168-a1e2-4fb6-a2a8-73be9f133489</urn:sessiontoken>
            <urn:domDoc>
            <sampleTableStg  _key="@id" id="ABDCD321"
                    testcol1="Test Value E (from SOAP)"
                    testcol2="Test Value F (from SOAP)"
                    xtkschema="dem:sampleTableStg">
                </sampleTableStg>
            </urn:domDoc>
        </urn:IngestExt>
    </soapenv:Body>
    </soapenv:Envelope>
    ```

1. The SOAP response is:

    ```xml
    <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
    <SOAP-ENV:Body>
        <IngestExtResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default"/>
    </SOAP-ENV:Body>
    </SOAP-ENV:Envelope>
    ```

As a result, the staging table is updated as expected.

## Subscription management {#sub-apis}

Subscription management in Campaign is described in [Manage subscriptions and unsubscriptions in Campaign](../start/subscriptions.md).

Insertion of subscription and unsubscription data relies on the [Staging mechanism](staging.md) in Campaign local database. Subscriber information is temporarily stored in staging tables in the local database, and the synchronization workflow sends this data from the local database to the Cloud database. As a consequence, subscription and unsubscription processes are **asynchronous**. Opt-in and opt-out requests are processed each hour through a specific technical workflow. [Learn more](replication.md#workflows)


**Related topics**

* [Campaign JSAPI](https://experienceleague.adobe.com/en/tools/campaign-api){target="_blank"}
