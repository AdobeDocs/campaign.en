---
title: Work with Campaign and Adobe Experience Cloud triggers
description: Learn how to work with Campaign and Adobe Experience Cloud triggers
feature: Triggers
role: Admin, User
level: Beginner, Intermediate
exl-id: a2ab85c3-ef5f-49fd-a6c4-2fd397c8d21b
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ngfwa9MAOa50OLoM-fqHX890vu4ef2D9P9P8LqsQAL8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
---
# Work with Campaign and Experience Cloud Triggers

>[!BEGINSHADEBOX]

**On this page:** Learn how to review the triggers architecture, check the prerequisites, and create an OAuth project, add its credentials in Adobe Campaign, and configure the pipeline so that you can send emails in near real time after a user action.

>[!ENDSHADEBOX]

>[!NOTE]
>
>As a Managed Cloud Services user, [contact Adobe](../start/campaign-faq-comprehensive.md#support) to implement Experience Cloud triggers with Campaign. This capability is not available out of the box as part of the product.

You can use Experience Cloud Triggers to connect data between Adobe Campaign and Adobe Analytics using the pipeline. The pipeline retrieves users' actions or triggers from your website. A cart abandonment is an example of a trigger. Triggers are processed in Adobe Campaign to send emails in near real time.

Triggers run marketing actions within a short range of time following a user's action. The typical response time is less than one hour. Triggers allow for more agile integrations, since the configuration is minimal and a third party is not involved. They also support high volumes of traffic without impacting the performance of marketing activities: as an example, the integration can process a million triggers per hour.

Discover how to [create an Experience Cloud trigger](https://experienceleague.adobe.com/docs/experience-cloud/triggers/create.html){target="_blank"} and identify, define, and monitor critical consumer behaviors.

## Triggers architecture {#triggers-architecture}

The pipelined process is always running on the Adobe Campaign marketing server. It connects to the pipeline, retrieves the events, and processes them immediately.

![](assets/triggers_2.png)

The pipelined process logs in to the Adobe CX Enterprise using an authentication service and sends a private key. The authentication service returns a token. The token is used to authenticate when retrieving the events.

## Prerequisites {#adobe-io-prerequisites}

Before starting this implementation, check that you have:

* A valid **Organization identifier**: the Organization ID is the unique identifier within the Adobe CX Enterprise, used for example for the Visitor ID service and the IMS Single Sign-On (SSO). [Learn more](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html){target="_blank"}
* A **Developer access** to your Organization. The System administrator of the organization needs to follow the **Add developers to a single product profile** procedure detailed [in this page](https://helpx.adobe.com/enterprise/using/manage-developers.html){target="_blank"} to provide developer access for the `Analytics - {tenantID}` Product Profile of the Adobe Analytics Product associated with Triggers.

## Implementation steps {#implement}

To implement Campaign and Experience Cloud Triggers, create an OAuth project, add its credentials in Adobe Campaign, and configure the pipeline. The configuration steps are detailed in [Configure pipeline](../integrations/configuring-pipeline.md).
