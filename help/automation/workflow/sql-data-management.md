---
product: campaign
title: SQL Data Management
description: Learn more about SQL Data Management workflow activity
feature: Workflows
Role: User
level: Experienced
version: Campaign v8, Campaign Classic v7
exl-id: a1e08d57-0387-4802-b447-f6d9ad87072a
TQID: 'https://experienceleague.adobe.com/aQKYDkFnBDT-N-fFTRg8ggvxfjKOKBgE9dcuuh7L28k'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# SQL Data Management{#sql-data-management}

>[!BEGINSHADEBOX]

**On this page:** Learn how to check the prerequisites, configure the SQL Data Management activity and use the script samples so that you can write your own SQL scripts to create and populate work tables.

>[!ENDSHADEBOX]

The **SQL Data Management** activity lets you write your own SQL scripts to create and populate work tables.

## Prerequisites {#prerequisites}

Before configuring the activity, make sure the following prerequisites are fulfilled:

* The activity is available for remote data sources only. 
* The Outbound schema must exist in the database and be linked to an FDA database.

## Important notes {#important-notes}

From 8.9.1, the **[!UICONTROL SQL code]** and **[!UICONTROL SQL Data Management]** workflow activities have been improved to better protect PostgreSQL databases and keep your workflows running smoothly when custom SQL is executed from Campaign.

In case of errors, two solutions are available:

* Solution 1 — `XtkSecurity_FeatureFlag_SqlSensitive`
* Solution 2 — `XtkSecurity_SqlSensitive_Methods`

Refer to [SQL code](sql-code-and-javascript-code.md#important-notes) for more details and best practices.

## Configuring the SQL Data Management activity {#configuring-the-sql-data-management-activity}

1. Specify the activity **[!UICONTROL Label]**.
1. Select the **[!UICONTROL External account]** to use, then select the **[!UICONTROL Outbound schema]** linked to this external account.

   >[!CAUTION]
   >
   >The Outbound schema is fixed and cannot be edited.

1. Add the SQL script.

   >[!CAUTION]
   >
   >It is the SQL script writer's responsibility to make sure that the SQL script is functional, and that its references (fields names, etc.) are in accordance with the Outbound schema.

   If you want to load an existing SQL code, select the **[!UICONTROL The SQL script is contained in an entity stored in the database]** option. SQL scripts must be created and stored in the **[!UICONTROL Administration]** / **[!UICONTROL Configuration]** / **[!UICONTROL SQL scripts]** menu.

   Otherwise, type or copy-paste your SQL script in the dedicated area.

   ![SQL Data Management activity with Outbound schema Recipients and an SQL script using the incoming transition table names](assets/sql_datamanagement.png)

   The activity lets you use the following variables in the script:

    * **activity.tableName**: SQL name of the outbound work table.
    * **task.incomingTransitionByName('name').tableName**: SQL name of the work table carried by the incoming transition to use (the transition is identified by its name).

      >[!NOTE]
      >
      >The ('name') value corresponds to the **[!UICONTROL Name]** field from the transition properties.

1. If the SQL script already contains commands to create an outbound work table, unselect the **[!UICONTROL Automatically create work table]** option. Otherwise, a work table is automatically created once the workflow executes.
1. Click **[!UICONTROL Ok]** to confirm the activity configuration.

The activity is now configured. It is ready to be executed in the workflow.

>[!CAUTION]
>
>Once the activity executed, the outbound transition records count is indicative only. It may vary according to the level of complexity of the SQL script. 
>  
>If the activity is restarted, the whole script is executed from its beginning, regardless of it execution status.

## SQL script samples {#sql-script-samples}

>[!NOTE]
>
>The script samples in this section are meant to be executed under PostgreSQL.

Below script lets you create a work table and insert data into this same work table:

```
CREATE UNLOGGED TABLE <%= activity.tableName %> (
  iRecipientId INTEGER DEFAULT 0,
  sFirstName VARCHAR(100),
  sMiddleName VARCHAR(100),
  sLastName VARCHAR(100),
  sEmail VARCHAR(100)
);

INSERT INTO <%= activity.tableName %>
SELECT iRecipientId, sFirstName, sMiddleName, sLastName, sEmail
FROM nmsRecipient
GROUP BY iRecipientId, sFirstName, sMiddleName, sLastName, sEmail;
```

Below script lets you perform a CTAS operation (CREATE TABLE AS SELECT) and create a work table index:

```
CREATE TABLE <%= activity.tableName %>
AS SELECT iRecipientId, sEmail, sFirstName, sLastName, sMiddleName
FROM nmsRecipient
WHERE sEmail IS NOT NULL
GROUP BY iRecipientId, sEmail, sFirstName, sLastName, sMiddleName;

CREATE INDEX ON <%= activity.tableName %> (sEmail);

ANALYZE <%= activity.tableName %> (sEmail);
```

Below script lets you merge two working tables:

```
CREATE TABLE <%= activity.tableName %>
AS SELECT i1.sFirstName, i1.sLastName, i2.sEmail
FROM <%= task.incomingTransitionByName('input1').tableName %> i1
JOIN <%= task.incomingTransitionByName('input2').tableName %> i2 ON (i1.id = i2.id)
```
