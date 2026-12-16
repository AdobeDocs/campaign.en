---
title: Use the Deduplication activity's Merge functionality
description: Learn how to use the Deduplication activity's Merge functionality
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ee201cfd-a351-41d8-a5ad-2f2e538dc643
TQID: 'https://experienceleague.adobe.com/kGX1fF3yFVneX-HV67BJtS-h2v-HNhG9cXHH7wRw2Tw'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
---
# Use the Deduplication activity's Merge functionality {#deduplication-merge}

>[!BEGINSHADEBOX]

**On this page:** Learn how to activate the Merge functionality, configure the rules for the fields to merge, and review the merged record so that you can define a group of fields to merge into a single resulting data record.

>[!ENDSHADEBOX]

## About this use case {#about-this-use-case}

This use case describes how to use of the **[!UICONTROL Merge]** functionality in the **[!UICONTROL Deduplication]** activity.

For more information on this functionality, refer to [Merging fields into a single data record](deduplication.md#merging-fields-into-single-record).

The **[!UICONTROL Deduplication]** activity is used for removing duplicate rows from a data set. In this use case, the data shown below is duplicated based on the Email field. 

|Last modification date | First Name | Last Name | Email | Mobile Phone | Phone|
|-----|------------|-----------|-------|--------------|------|
|5/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-444 | 777-777-7777|
|7/22/2020 | Bobby | Tisner | bob@mycompany.com | | 777-777-7777|
|10/03/2020 | Bob |  | bob@mycompany.com | | 888-888-8888|

With the Deduplication activity's **[!UICONTROL Merge]** fonctionality, you can configure a set of rules for the deduplication to define a group of fields to merge into a single resulting data record. For example, with a set of duplicate records, you can choose to keep the oldest phone number or most recent name.

## Activating the Merge functionality {#activating-merge}


To enable the merge functionality, you first need to configure the **[!UICONTROL Deduplication]** activity. To do this, follow these steps:

1. Open the activity, then click the **[Edit configuration]** link.

1. Select the reconciliation field to use for the deduplication, then click **[!UICONTROL Next]**. In this example, we want to deduplicate based on the email field.

    ![Deduplication targeting dimension window with Recipients selected and the Email reconciliation field chosen.](assets/uc_merge_edit.png)

1. Click the **[!UICONTROL Advanced parameters]** link, then activate the **[!UICONTROL Merge records]** and **[!UICONTROL Use several record merging criteria]** options.

    ![Deduplication parameter dialog with Merge records and Use several record merging criteria options checked.](assets/uc_merge_advanced_parameters.png)

1. The **[!UICONTROL Merge]** tab is added to the **[!UICONTROL Deduplication]** configuration screen. We will use this tab to specify the data to merge when performing deduplication.

## Configuring the fields to merge {#configuring-rules}

Here are the rules we want to use to merge the data into a single record:

* Keep the most recent name (first name and last name fields),
* Keep the most recent mobile phone,
* Keep the oldest phone number,
* All fields in a group must be non-null to be eligible for the final record.

To configure these rules, follow these steps:

1. Open the **[!UICONTROL Merge]** tab, then click the **[!UICONTROL Add]** button.

    ![Merge tab of the Deduplication activity with the Add button above an empty list of merged data.](assets/uc_merge_add.png)

1. Specify the identifier and label of the group of fields to be merged.

    ![Identifier and label step of the Select data to be merged wizard, with the identifier name and the label Name entered.](assets/uc_merge_identifier.png)

1. Indicate the conditions for selecting the records to be taken into account.

    ![Filter step with conditions First Name is not empty and Last Name is not empty for selecting the records to merge.](assets/uc_merge_filter.png)

1. Sort on the last modification date in order to select the most recent name.

    ![Sort step with Modification date sorted in descending order to select the most recent record.](assets/uc_merge_sort.png)

1. Select the fields to merge. In this example, we want to keep the first name and last name fields.

    ![Fields to be kept step with First name and Last name selected as output columns.](assets/uc_merge_keep.png)

1. The fields are added to the set of data to merge and a new element is added to the workflow schema.

    Repeat these steps to configure the mobile phone and phone fields.

    ![Merge tab listing the merged groups Name, mobile and phone with their aliases and enabled-if conditions.](assets/dedup8.png)
  
    ![Schema tab showing the generated data structure of the deduplication with the mobile, Name and phone nodes.](assets/dedup9.png)

## Results {#results}

After configuring these rules, the following data is received at the end of the **[!UICONTROL Deduplication]** activity.

| Modification date | First Name | Last Name | Email | Mobile Phone | Phone |
|-----|------------|-----------|-------|--------------|------|
|5/19/2020 | Robert | Tisner | bob@mycompany.com | 444-444-444 | 777-777-7777|
|7/22/2020 | Bobby | Tisner | bob@mycompany.com | | 777-777-7777|
|10/03/2020 | Bob |  | bob@mycompany.com | | 888-888-8888|

The result is merged from the three records according to the rules configured earlier. After comparison, it is concluded that the most recent name and mobile phone are used, along with the original phone number.

| First Name | Last Name | Email | Mobile Phone | Phone|
|------------|-----------|-------|--------------|------|
| Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888|

>[!NOTE]
>
> Note that the first name that has been merged is "Bobby", because we configured a "Name" rule made of both the first name and last fields.
>
>As a result, "Bob" (the most recent first name) could not be taken into account because its associated last name field was empty. The most recent combination of first and last names was merged in the final record.
