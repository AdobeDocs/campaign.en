---
title: Get started with Campaign data model
description: Get started with the Campaign data model and leverage data from your sources to benefit your communications and marketing outputs.
feature: Data Model
role: Developer
level: Beginner
exl-id: 200b60f1-04ae-4c3e-892f-3dd2bd22b896
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/pUzg-KbbYOXppAjG0nQe9T16Co61ipNXywTjNaV76bU'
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
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: a1681cd8-6b2e-4955-9113-33b5f7a22b8c
    internal-label: Data model architecture
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Get started with Campaign data model {#gs-ac-datamodel}

Adobe Campaign comes with a pre-defined data model. This section gives some details on the built-in tables of the Adobe Campaign data model and their interaction. Adobe Campaign relies on a Cloud database containing tables that are linked together.

The basic structure of the Adobe Campaign data model can be described as follows:

* **Recipient table**: The data model relies on a main table which is by default the Recipient table (**nmsRecipient**). This table stores all the marketing profiles. Learn more about the recipient table in [Built-in profile table](#ootb-profiles).

* **Delivery table**: This table stores one record per delivery action. Usually it is the Delivery table (**NmsDelivery**). A record in this table represents a delivery action or a delivery template. It contains all the necessary parameters for performing deliveries such as target, content, etc. Each record is updated several times to reflect delivery progress.

* **Logs tables**: These tables store all the logs associated with the execution of the campaigns.

    * Delivery logs are all messages sent to recipients or devices across all channels. The main Delivery logs table (**NmsBroadLogRcp**) contains the delivery logs for all recipients.
    * The **nmsBroadlog** table is the largest table in the system. It stores one record per message sent, and these records are inserted, updated to track the delivery status, and deleted when the history is purged.
    * The main Tracking logs table (**NmsTrackingLogRcp**) stores the tracking logs for all recipients. The tracking logs refer to reactions of recipients, such as email openings and clicks. Each reaction corresponds to a tracking log.
    
    Delivery logs and tracking logs are deleted after a certain period, which is specified in Adobe Campaign and can be modified. Therefore, it is highly recommended to export the logs on a regular basis.

* **Technical tables**: Gather technical data used for the applicative process, including operators and user rights (**xtkGroup**), user sessions (**xtkSessionInfo**), folders in the explorer tree (**XtkFolder**), workflows (**xtkWorkflow**), and more.

>[!NOTE]
>
>To access the description of each table, browse to **Administration > Configuration > Data schemas**, select a resource from the list, and click the **Documentation** tab.

When starting with Adobe Campaign, you need to assess the default data model to check which table is the best suited to store your marketing data.

You can use the default Recipient table with the out-of-the-box fields, such as described in [Built-in profile table](#ootb-profiles). If needed, you can extend it with two mechanisms:

* [Extend an existing table](extend-schema.md) with new fields. For example, you can add a new "Loyalty" field to the Recipient table.
* [Create a new table](create-schema.md), for example a "Purchase" table listing all the purchases made by each profile of the database, and link it to the Recipient table.

Discover best practices when working with Campaign data model in [Data model best practices](datamodel-best-practices.md).

## Built-in profile table {#ootb-profiles}

The built-in recipient table (nmsrecipient) in Adobe Campaign provides a good starting point for building your data model. It has a number of pre-defined fields and table links that can be easily extended. This is particularly useful when you are mainly targeting recipients, because it fits a simple recipient-centric data model.

The benefits of using the standard recipient table are:

* Working out-of-the-box with key functionalities such as subscriptions, seed lists, and more
* Providing a marketing database with a recipient-centric data model
* Faster implementation
* Easy maintenance by support and partners

It is possible to extend the recipient table, but not to reduce the number of fields or links in the table.

Learn how to extend an existing schema in [Extend Campaign schemas](extend-schema.md).

Discover examples of built-in recipient table extensions in [Campaign Classic v7 documentation](https://experienceleague.adobe.com/docs/campaign-classic/using/configuring-campaign-classic/editing-schemas/examples-of-schemas-edition.html#extending-a-table){target="_blank"}

You can also use a different recipient table to better fit with your business or functional requirements. This method comes with limitations and is described in [Change your default recipient table](custom-recipient.md).

## Campaign tables and Cloud database

For a better understanding of table management in Campaign v8, note that, in the context of an [Enterprise (FFDA) deployment](../architecture/enterprise-deployment.md), tables are replicated between Campaign and its Snowflake Cloud database.

Learn more about replication strategy and mechanisms in [Data replication](../architecture/replication.md).

**Related topics**

Discover how to import profiles in [Get started with profiles](../start/import.md)
Learn more about Campaign audiences in [Work with audiences in Campaign](../start/audiences.md)
