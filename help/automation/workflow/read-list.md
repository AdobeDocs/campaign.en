---
product: campaign
title: Read list
description: Learn more about the Read list workflow activity
feature: Workflows, Targeting Activity
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 91c87f8f-bdd2-4ca1-94c2-ec9e7affc1a0
TQID: 'https://experienceleague.adobe.com/J-3G1xfCNkBVkmO0WqjHtstOGq5LE8ymd2oa8f-VSSE'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# Read list{#read-list}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use the Read list activity to copy the data from a list into the workflow worktable, filter it and exclude email addresses from a delivery target so that you can use the data throughout the workflow.

>[!ENDSHADEBOX]

Data processed in a workflow can come from lists whereby the data has been prepared or structured beforehand (after a previous segmentation or file upload).

The **[!UICONTROL Read list]** activity lets you copy the data from a list in the workflow worktable, like data from a query. It is then accessible throughout the workflow.

The list to be processed can be specified explicitly, computed by a script or localized dynamically, according to options selected and parameters defined in a **[!UICONTROL Read list]** activity.

![Read list activity with Specified explicitly selected, a list chosen and the Edit query link under Source filtering](assets/list_edit_select_option_01.png)

If the list is not explicitly specified, you must provide a list to be used as a template to find out its structure.

![Read list activity with Name computed by a script selected and the List drop-down open](assets/s_advuser_list_template_select.png)

Once the list selection has been configured, you can add a filter using the **[!UICONTROL Edit query]** option to keep one part of the population for the next workflow.

![Read list activity with an Edit query filter on Price is not empty applied to the selected list](assets/wf_readlist_1.png)

>[!CAUTION]
>
>To be able to create a filter in a read list activity, the relevant list must be a "file" type.

The lists can be created directly in Adobe Campaign via the **[!UICONTROL Profiles and Targets > Lists]** link of the home page. They can also be created in a workflow using the **[!UICONTROL List update]** activity.

**Example: Exclude a list of send addresses**

The following example lets you use a list of email addresses to exclude from the email delivery target. 

![Workflow with a Read list and a New contacts file query joined in an Exclusion, then a delivery and a Wait 3 days](assets/s_advuser_list_read_sample_1.png)

The profiles contained in the **New Contacts** folder must be targeted by a delivery action. The email addresses to be excluded from the target are stored in an external list. In our example, only the information on email addresses is required for exclusion.

1. The **New Contacts** folder selection query must enable you to load the selected profiles' email addresses, in order to enable alignment with the information in the list.

   ![New contacts query activity with the Email field added under Complementary information](assets/s_advuser_list_read_sample_0.png)

1. Here, the list is stored in the **Lists** folder and its label is calculated.

   ![Read list activity with the Lists folder and a computed label for the blacklist file](assets/s_advuser_list_read_sample_2.png)

1. In order to exclude the email addresses of the external list from the main target, you must configure the exclusion activity and specify that the **New Contacts** folder contains the data to be kept. The joint data between this set and any other inbound set from the exclusion activity will be deleted from the target.

   ![Exclusion activity with the New contacts file set as Primary set and the exclusion rules table](assets/s_advuser_list_read_sample_3.png)

   Exclusion rules are configured in the central section of the editing tool. Click the **[!UICONTROL Add]** button to define the type of exclusion to be applied.

   You can define several exclusions depending on the number of incoming transitions of the activity.

1. In the **[!UICONTROL Exclusion set]** field, select the **[!UICONTROL Read list]** activity: the data in this activity is to be excluded from the main set.

   In our example, we have an exclusion on joins: the data contained in the list will be reconciled with the data of the main set via the field containing the email address. To configure the join, select **[!UICONTROL Joins]** in the **[!UICONTROL Change dimension]** field.

   ![Exception definition with Read list as exclusion set and the Joins option in Change dimension](assets/s_advuser_list_read_sample_4.png)

1. Then select the field corresponding to the email address in the two sets (Source and Destination). The columns will then be linked and the recipients whose email address is in the list of imported addresses will be excluded from the target.
