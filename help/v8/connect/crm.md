---
title: Work with Campaign and your CRM
description: Learn how to work with Campaign and your CRM
feature: Salesforce Integration, Microsoft CRM Integration
role: Admin, User
level: Beginner
exl-id: c2d34ee9-4427-48e7-a8cf-0ae02a801d50
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/gYGdySWZC1j2VkvAkL9rVBes7iQvRkRjNjm-dvFsHBM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
---
# Connect your CRM with Campaign {#gs-crm}

>[!BEGINSHADEBOX]

**On this page:** Learn how to connect Adobe Campaign to your CRM with connectors, and synchronize data with a dedicated workflow activity, so that you can activate your CRM data on any channel.

>[!ENDSHADEBOX]

Adobe Campaign provides various CRM connectors for linking your Adobe Campaign platform to your third-party systems. These CRM connectors enable you to synchronize contacts, accounts, purchases, etc. They make for easy integration of your application with various third-party and business applications.

These connectors enable quick and easy data integration: Adobe Campaign provides a dedicated assistant for collecting and selecting from the tables available in the CRM. This guarantees two-directional synchronization to make sure data is up-to-date at all times throughout the systems.

Key benefits are:

* Consistent messaging between sales & marketing: the Adobe Campaign integration with your CRM gives both systems access to customer insight and email marketing history allowing all messages to the customer to share the same consistent messaging.

* Holistic view of all prospect and customer data: by integrating Adobe Campaign with your CRM, it is possible to share and access email marketing history on each contact from within the CRM system.

* Activate your CRM data on any channel: with contact data synchronized to Adobe Campaign, communications can be sent on any online or offline channel with Campaign including mobile push, in-app, email, or direct mail.


>[!NOTE]
>
>This feature is available in Adobe Campaign through the **CRM connectors** dedicated package.

## Compatible systems {#compatible-crm-systems-and-limitations}

Supported CRMs and versions are detailed in Campaign [Compatibility matrix](../start/compatibility-matrix.md).

>[!CAUTION]
>
> Campaign CRM connectors only work with a secure URL (https).

## Implementation steps {#crm-implementation-steps}

Learn the step-by-step procedure to connect Campaign and Microsoft Dynamics in [Work with Campaign and Microsoft Dynamics](ac-ms-dyn.md).

Learn the step-by-step procedure to connect Campaign and Salesforce.com in [Work with Campaign and SFDC](ac-sfdc.md).

Data synchronization between Adobe Campaign and the CRM is carried out via a dedicated workflow activity. Build your workflows to automate synchronization between Campaign and your CRM. You can create a workflow which imports the contacts via Microsoft Dynamics, synchronizes them with the existing Adobe Campaign data, deletes duplicate contacts, and then updates the Adobe Campaign database. Learn more in [CRM Connectors data synchronization](crm-data-sync.md).
