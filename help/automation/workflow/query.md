---
product: campaign
title: Query
description: Learn more about the Query workflow activity
feature: Workflows, Targeting Activity, Query Editor
role: User, Developer
exl-id: 717e4f7c-3a8e-4930-9a06-b7412d6e1675
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/52OZPf93IeD62Vo1-G68JRoM9aeIK1Qgbw885s9eHnI'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# Query{#query}

>[!BEGINSHADEBOX]

**On this page:** Learn how to build a query that selects a target, add data to it, and apply best practices for joins and indexes so that you can limit the workload on the database and improve user experience.

>[!ENDSHADEBOX]

## Create a query {#creating-a-query}

A query lets you select a target according to criteria. You can associate a segment code to the query result and insert additional data into it.
Learn how to build queries through use cases in [Query the recipient table](querying-recipient-table.md). See also the section about the [Query editor](../../v8/start/query-editor.md).

![Query activity dialog with Edit query, Add data, Edit additional data and Results label and Segment code fields.](assets/query-activity.png){width="70%" align="center" zoomable="yes"}

>[!NOTE]
>
>Adobe Campaign Web user interface features a powerful query modeler that simplifies the process of filtering databases to select specific targets based on various criteria, allowing you to create and manage your query more easily. To learn more about the Query modeler for Web UI, please refer to the [Adobe Campaign Web UI documentation](https://experienceleague.adobe.com/en/docs/campaign-web/v8/query-database/query-modeler-overview){target=_blank}.

The **[!UICONTROL Edit query...]** link lets you define the targeting type, the restrictions, and the selection criteria for the population in the following way:

1. Select the targeting and filtering dimension. By default, the target is selected from the recipients. The list of restriction filters is the same as those used for delivery targeting.

   The targeting dimension coincides with the type of element we will be working on, e.g. the population targeted by the operation.

   The filtering dimension enables to collect these elements, e.g. information related to the targeted person (contracts, full and final settlements, etc.).

   For more on this, refer to [Targeting and filtering dimensions](targeting-workflows.md#targeting-and-filtering-dimensions).

   ![Targeting and filtering dimension step with Recipients as targeting dimension and Recipient as filtering dimension.](assets/targeting-filtering-dimensions.png){width="70%" align="center" zoomable="yes"}

   A query can be based on data from the inbound transition, if necessary, by selecting **[!UICONTROL Temporary schema]** when choosing targeting and filtering dimensions.

   ![Targeting and filtering dimension step with the Temporary schema option selected and the schema Query A chosen.](assets/query_temporary_table.png){width="70%" align="center" zoomable="yes"}

1. Define the populations using the wizard. The fields to be entered can differ according to the type of target. You can preview the targeted population with your current criteria using the **[!UICONTROL Preview]** tab.

   ![Query Filter step with a folder, a delivery and an information service selected as criteria, plus a Preview tab.](assets/query-sample.png){width="70%" align="center" zoomable="yes"}

1. If you have selected **[!UICONTROL Filtering conditions]** at step 1 or using the **[!UICONTROL Filters]** > **[!UICONTROL Advanced filter...]** option, then you will have to manually add filtering criteria later on.

   You can also add data grouping conditions by checking the corresponding box. To do this, the filtering dimension must be different to the query's targeting dimension. For more information on grouping, refer to this [section](query-grouping-management.md).

   You can also add more criteria by using the [Expression builder](../../v8/start/filter-conditions.md#using-and--or--except) and combining it with the logical options AND, OR, and EXCEPT.

   Save your filter if you wish to re-use it later.

## Add data {#adding-data}

The additional columns let you collect additional information on the targeted population, e.g. contract numbers, subscriptions to newsletters or origin. This data can be stored in the Adobe Campaign database or in an external database.

The **[!UICONTROL Add data...]** link lets you select the additional data to collect.

![Query activity dialog with the Add data link in the Complementary information section highlighted.](assets/wf_add_data_link.png){width="70%" align="center" zoomable="yes"}

Start by selecting the type of data to add:

![Additional data wizard with the options Data linked to the filtering dimension, External data and An offer proposition.](assets/wf_add_data_1st_option.png){width="70%" align="center" zoomable="yes"}

* Select **[!UICONTROL Data linked to the filtering dimension]** to select the data in the Adobe Campaign database.
* Select **[!UICONTROL External data]** to add data from an external database. This option is only available if you have purchased the **Federated Data Access** option. For more on this, refer to [Access an external database (FDA)](accessing-an-external-database-fda.md).
* Select the **[!UICONTROL An offer proposition]** option to add a set of columns which let you store the best proposition generated by the offer engine. This option is only available if you have purchased the **Interaction** module.

If no optional module is installed on the platform, this stage is not displayed. You will be taken straight to the next stage.

To add data from the Adobe Campaign database:

1. Select the type of data you want to add. This can be data belonging to the filtering dimension or data stored in linked tables.

   ![Select fields to add step with Data of the filtering dimension selected and Data linked to the filtering dimension.](assets/query_add_columns.png){width="70%" align="center" zoomable="yes"}

1. If the data belongs to the query's filtering dimension, simply select it in the list of available fields to display it in the output columns.

   ![Data to add step listing recipient fields as available fields and the chosen output columns, including Company.](assets/wf_add_data_field_selection.png){width="70%" align="center" zoomable="yes"}

   You can add:

    * A field computed based on data taken from the targeted population or an aggregate (number of pending purchases within the last month, average amount of a receipt, etc.). For an example, go to [Select data](targeting-workflows.md).
    * A new field, created using the **[!UICONTROL Add]** button to the right of the list of output columns.

      You can also add a collection of information, for example a list of contracts, the last 5 deliveries, etc. Collections coincide with fields that can have multiple values for the same profile (1-N relationship). For more on this, refer to [Edit additional data](targeting-workflows.md#edit-additional-data).

To add a collection of information linked to a targeted population:

1. At the first step of the wizard, select the **[!UICONTROL Data linked to the filtering dimension]** option:
1. Select the table which contains the information you want to collect and click **[!UICONTROL Next]**.

   ![Select fields to add step with Data linked to the filtering dimension selected and a tree of linked tables.](assets/wf_add_data_linked_table.png){width="70%" align="center" zoomable="yes"}

1. If necessary, specify the number of elements of the collection that you want to keep by selecting one of the values in the **[!UICONTROL Data collected]** field. By default, all the lines of the collection are recovered then filtered according to the conditions specified at the following step.

    * If a single element of the collection coincides with the filtering conditions for this collection, select **[!UICONTROL Single row]** in the **[!UICONTROL Data collected]** field.

      >[!IMPORTANT]
      >
      >This mode optimizes the SQL query generated thanks to a direct juncture on the collection elements.  
      >
      >If the initial condition is not respected, the result may be flawed (missing or overlapping lines).

    * If you choose to recover several lines (**[!UICONTROL Limit the line count]**) you can specify the number of lines to collect. 
    * If the collected columns contain aggregates, for example the number of failures declared, average expenditure on a site, etc. you can use the **[!UICONTROL Aggregates]** value.

   ![General parameters step with the Data collected list open: All rows, Limit the line count, Aggregates, Merge.](assets/query_add_collection_param.png){width="70%" align="center" zoomable="yes"}

1. Specify the sub-selection of the collection.

   ![Filter step for the collection with the conditions Label contains offers and Creation date after a given date.](assets/query_add_columns_collection_filter.png){width="70%" align="center" zoomable="yes"}

1. If you have selected the **[!UICONTROL Limit the line count]** option, define the order in which the collected data is to be filtered. Once the number of lines collected is more than the number of lines that you specified to keep, the filtering order allows you to specify which lines to keep.

## Example: Targeting on simple recipient attributes {#example--targeting-on-simple-recipient-attributes}

In the following example, the query seeks to identify men aged between 18 and 30 and living in France. This query will be used in a workflow that aims to make them an exclusive offer for example.

>[!NOTE]
>
>Additional query samples are presented in [Query the recipient table](querying-recipient-table.md).

1. Name your query then select the **[!UICONTROL Edit query...]** link.
1. Select **[!UICONTROL Filtering conditions]** in the list of types of filter available.
1. Enter the different criteria for the proposed target. Here criteria are combined using the AND option. To be included in the selection, the recipients will have to fulfill following four conditions:

    * Recipients whose title is "Mr" (can also be found using the **Gender** field and selecting **Male** as a value).
    * Recipients aged under 30.
    * Recipients aged over 18.
    * Recipients living in France.

   ![Query filter with gender equal to Male, age from 18 to 30 and US region equal to West.](assets/query_example.png){width="70%" align="center" zoomable="yes"}

   You can view the SQL matching your criteria combination:

   ![Native SQL query generated from the filter criteria on gender, age and region.](assets/query_example_sql.png){width="70%" align="center" zoomable="yes"}

1. You can check your criteria is correct by previewing the recipients that match your query in the relevant tab:

   ![Preview tab of the query listing three matching recipients, with a count of 3.](assets/query_example_preview.png){width="70%" align="center" zoomable="yes"}

1. Save your filters so that you can use them again at a later date by clicking **[!UICONTROL Finish]** > **[!UICONTROL OK]**.
1. Continue editing your workflow by adding other activities to it. Once it has been launched and the previous query step finished, the number of recipients found will be displayed. You can display further details using the mouse pop-up menu (right click the transition > **[!UICONTROL Display the target...]**).

   ![Workflow Query activity with an outbound transition labeled 3 - Result showing the number of recipients found.](assets/query_example_result.png){width="70%" align="center" zoomable="yes"}

## Output parameters {#output-parameters}

* tableName
* schema
* recCount

This set of three values identifies the population targeted by the query. **[!UICONTROL tableName]** is the name of the table that records the target identifiers, **[!UICONTROL schema]** is the schema of the population (usually nms:recipient) and **[!UICONTROL recCount]** is the number of elements in the table.

This value is the schema of the work table. This parameter is valid for all transitions with **[!UICONTROL tableName]** and **[!UICONTROL schema]**.

## Optimizing your queries {#optimizing-queries}

The section below provides best practices to optimize the queries running on Adobe Campaign to limit the workload on the database and improve user experience.

### Joins and indexes {#joins-and-indexes}

* Efficient queries rely on indexes.
* Use an index for all joins.
* Defining links on the schema will determine the join conditions. The linked table should have an unique index on the primary key and the join should be on this field.
* Perform joins by defining keys on numeric fields instead of string fields.
* Avoid performing outer joins. Whenever possible, use the Zero ID record to achieve outer join functionality.
* Use the correct data type for joins.

  Ensure that the `where` clause is the same type as the field.

  A common mistake is: `iBlacklist='3'` where `iBlacklist` is a numeric field, and `3` signifies a text value.
  
  Make sure you know what the execution plan of your query will be. Avoid full table scans, especially for real-time queries or near real-time queries running every minute.

### Functions {#functions}

* Beware of functions like `Lower(...)`. When the Lower function is used, the Index is not used.
* Check queries using the "like" instruction or the "upper" or "lower" instructions carefully. Apply "Upper" on the user input, not on the database field.

### Filtering dimensions {#filtering-dimensions}

Use the query's filtering dimension instead of using the "exists such as" operator.

![Filter conditions using Recipient delivery logs (broadLog) exist such as, with Internal name equal to a delivery.](assets/optimize-queries-filtering.png){width="70%" align="center" zoomable="yes"}

In queries, "exists such as" conditions in filters are not efficient. They are the equivalent of a sub-query in SQL:

`select iRecipientId from nmsRecipient where iRecipientId IN (select iRecipientId from nmsBroadLog where (...))`

The best practice is to use the query's filtering dimension instead:

![Targeting dimension Recipients with the filtering dimension set to Recipient delivery logs.](assets/optimize-queries-filtering2.png){width="70%" align="center" zoomable="yes"}

The equivalent of the filtering dimension in SQL is the inner join:

`select iRecipientId from nmsRecipient INNER JOIN nmsBroadLog ON (...)`

For more on filtering dimensions, refer to [Build a workflow](build-a-workflow.md).

### Architecture {#architecture}

* Build a development platform with similar volumes, parameters, and architecture as the production platform.
* Use the same values for the development and production environments. As much as possible, use the same:

  * Operating System,
  * Version,
  * Data,
  * Application,
  * Volumes.

  >[!NOTE]
  >
  >A feature that works in a development environment may not work in a production environment where the data may be different. Try to identify the main differences in order to anticipate risks and to prepare solutions.

* Make configurations that match the target volumes. Large volumes require specific configurations. A configuration that worked for 100,000 recipients may not work for 10,000,000 recipients.

  Consider how the system will scale when it goes live. Just because something works on a small scale does not mean that it will be suitable with greater volumes. Testing should be done with similar volumes to the volume in production. You should also evaluate the effect of changes in volumes (number of calls, size of the database) at peak hours, peak days, and across the life of the project.
