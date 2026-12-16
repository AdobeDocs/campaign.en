---
product: campaign
title: Change dimension in a workflow
description: Learn how to use the Change dimension activity
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 71f36413-377a-4be6-921c-9e794fe882fd
TQID: 'https://experienceleague.adobe.com/BkGTNKy7N35h3jO5-Ao2x2-nClcv96wqT2AqIsAXlSA'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Change dimension{#change-dimension}

>[!BEGINSHADEBOX]

**On this page:** Learn how to select a new targeting dimension, configure how duplicates are handled, and add data in the Result tab so that you can shift the axis of the target as you build an audience.

>[!ENDSHADEBOX]

Use the **[!UICONTROL Change dimension]** activity to change the targeting dimension as you are building an audience. This activity shifts the axis depending on the data template and the input dimension. For example you switch from the "contracts" dimension to the "clients" dimension.

You can also use this activity to define the additional columns of the new target, and define data deduplication criteria.

>[!IMPORTANT]
>
>Please note that the **[!UICONTROL Change Dimension]** and **[!UICONTROL Change Data source]** activities should not be added in one row. If you need to use both activities consecutively, make sure you include an **[!UICONTROL Enrichement]** activity in between them. This ensures proper execution and prevents potential conflicts or errors.

To configure the **[!UICONTROL Change dimension]** activity, apply the following steps:

1. Select the new targeting dimension via the **[!UICONTROL Change dimension]** field.

   ![Change dimension field of the activity with the field selector open and Subscriptions selected as the new dimension](assets/s_user_change_dimension_param1.png)

1. During dimension change, you can keep all elements or select those to be kept in output. In the following example, the max. number of duplicates is set to 2.

   ![Option Limit the number of items in the new targeting document selected with the Limit field set to 2](assets/s_user_change_dimension_limit.png)

   When you choose to keep only one record, a collection is displayed in the work schema: This collection represents all records that will not be targeted in the final result (since only one record is kept). Like all other collections, this one lets you calculate aggregates or recover information in columns.

   For example, if you change the **[!UICONTROL Customers]** dimension to the **[!UICONTROL Recipients]** dimension, it will be possible to target customers of a specific store, while adding the number of purchases made.

1. If you choose not to keep all this information, you can configure the duplicate management mode.

   ![Deduplication dialog listing the email and account number fields with the arrows that set their priority](assets/s_user_change_dimension_param2.png)

   The blue arrows enable you to define the duplicate processing priority.

   In the example above, recipients will be deduplicated on their email address first, then on their account number if necessary.

1. The **[!UICONTROL Result]** tab lets you add additional information.

   For example, you can recover the county based on the zip code by using a **Substring** type function. To do this:

    * Click the **[!UICONTROL Add data...]** link and select **[!UICONTROL Data linked to the filtering dimension]**.
    
      ![Result tab Add data link opening the Additional data wizard with Data linked to the filtering dimension selected](assets/wf_change-dimension_sample_01.png)

      >[!NOTE]
      >
      >For information on creating and managing additional columns, refer to [Add data](query.md#adding-data).

    * Select the previous targeting dimension (before axis switch) and select the **[!UICONTROL Zip Code]** in the recipient's **[!UICONTROL Location]** sub-tree, then click **[!UICONTROL Edit expression]**.
    
      ![Additional data wizard with Zip/Postcode from the Location sub-tree added as an output column and Edit expression](assets/wf_change-dimension_sample_02.png)

    * Click **[!UICONTROL Advanced selection]** and choose **[!UICONTROL Edit the formula using an expression]**.
    
      ![Advanced selection button opening Formula type with Edit the formula using an expression selected](assets/wf_change-dimension_sample_03.png)

    * Use the functions offered in the list and specify the calculation to be performed.
    
      ![Expression editor with the formula Substring of the zip code from character 1 with length 2 and the list of functions](assets/wf_change-dimension_sample_04.png)

    * Finally, enter the label of the column you have just created.
    
      ![Output columns with the label County and the expression Substring(zip/Postcode, 1, 2)](assets/wf_change-dimension_sample_05.png)

1. Execute the workflow to view the result of this configuration. Compare the data in the tables before and after the change dimension activity, and compare the structure of the workflow tables, as shown in the following examples:

   ![Display the target option on the transition before Change dimension, with its data and schema in View population](assets/wf_change-dimension_sample_06.png)

   ![Display the target option after Change dimension, showing the data with the County column and the new schema](assets/wf_change-dimension_sample_07.png)
