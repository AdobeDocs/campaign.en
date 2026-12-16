---
product: campaign
title: Data extraction (file)
description: Learn more about the Data extraction (file) workflow activity
feature: Workflows, Data Management Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8510e879-2862-491f-bc52-ca8f56105932
TQID: 'https://experienceleague.adobe.com/ZTuore2mgh5eLsp9YNJJ2Gzh2Np3KAPz57E-LEMGZU4'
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
  - id: 97f7b899-98c8-5133-9446-bfaf99a51b9f
    internal-label: Data Management Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
---
# Data extraction (file){#extraction-file}

>[!BEGINSHADEBOX]

**On this page:** Learn how to name the output file, select the data and add columns with aggregate functions, and add a post-process to zip or encrypt files so that you can extract data from a workflow table in an external file.

>[!ENDSHADEBOX]

You can extract data from a workflow table in an external file using the **[!UICONTROL Data extraction (file)]** activity.

>[!CAUTION]
>
>This activity must always have an inbound transition which contains the data to be extracted.

To configure data extraction, apply the following steps:

1. Specify the name of the output file: this name can contain variables, inserted via the personalization button to the right of the field.
1. Click **[!UICONTROL Edit the file format...]** to select the data to be extracted.

   ![Data extraction (file) activity with the Extraction file format window open from the Edit the file format link.](assets/s_advuser_extract_file_param.png)

   The **[!UICONTROL Handle groupings (GROUP BY + HAVING)]** option adds an extra step to filter the final result of the aggregate, for example on a given purchase order type, customers who have ordered more than 10 times, etc.

1. If necessary, you can add new columns to the output file, such as computing or processing results for example. To do this, click the **[!UICONTROL Add]** icon.

   ![Extraction file format window with the Add icon highlighted to the right of the Output columns list.](assets/s_advuser_extract_file_add_col.png)

   In the additional line, click the **[!UICONTROL Edit expression]** icon to define the content of the new column. 

   ![Output columns list with the Edit expression icon on the Creation date column.](assets/s_advuser_extract_file_add_exp.png)

   You will then access the selection window. Click **[!UICONTROL Advanced selection]** to choose the process to be applied to the data.

   ![Field to select window listing recipient fields, with the Advanced selection button highlighted.](assets/s_advuser_extract_file_advanced_selection.png)

   Choose the desired formula from the list.

   ![Formula type window with Process on an aggregate function selected and the Maximum value option chosen.](assets/s_advuser_extract_file_agregate_values.png)

You can define a post-process to be executing during the data extraction, allowing you to zip or to encrypt the files. To do this, the desired command must be added in the **[!UICONTROL Script]** tab of the activity.

![Data extraction (file) activity with the Script tab highlighted for adding a post-process command.](assets/postprocessing_dataextraction.png)

## List of aggregate functions {#list-of-aggregate-functions}

The following is a list of available aggregate functions:

* **[!UICONTROL Count]** to count all non-null values of the field to be aggregated, including duplicate values (of the aggregated field),

  **[!UICONTROL Distinct]** to count the total number of different and non-null values of the field to aggregate (duplicate values are excluded before the calculation),

* **[!UICONTROL Sum]** to calculate the sum of values of a numerical field,
* **[!UICONTROL Minimum value]** to calculate the minimum values of a field (numerical or otherwise),
* **[!UICONTROL Maximum value]** to calculate the maximum values of a field (numerical or otherwise),
* **[!UICONTROL Average]** to calculate the average of the values of a numerical field.
