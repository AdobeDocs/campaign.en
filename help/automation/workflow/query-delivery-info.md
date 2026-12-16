---
product: campaign
title: Querying delivery information
description: Learn how to query delivery information
feature: Query Editor
role: User
version: Campaign v8, Campaign Classic v7
exl-id: d11a1992-c07b-4133-8f0a-65f1b7552a99
TQID: 'https://experienceleague.adobe.com/HVv9XhJv9325WD39-3TmmTB9AyVh0k2aIlEcMFAccgo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Query delivery information {#querying-delivery-information}

>[!BEGINSHADEBOX]

**On this page:** Learn how to count clicks for a specific delivery, find recipients who did or did not open a delivery, and split recipients by behavior so that you can follow up a first delivery according to recipient behavior.

>[!ENDSHADEBOX]

## Number of clicks for a specific delivery {#number-of-clicks-for-a-specific-delivery}

In this example, we are looking to recover the number of clicks for a specific delivery. These clicks are recorded thanks to recipient tracking logs taken over a given period. The recipient is identified via their email address. This query uses the **[!UICONTROL Recipient tracking logs]** table.

* Which table needs to be selected?

  The recipient log tracking table (**[!UICONTROL nms:trackingLogRcp]**)

* Fields to be selected for output columns?

  Primary key (with count) and Email

* What criteria will information be filtered based on?

  A specific period and an element of the delivery label

To carry out this example, apply the following steps:

1. Open the **[!UICONTROL Generic query editor]** and select the **[!UICONTROL Recipient tracking logs]** schema.

   ![Document type window filtered on tracking with Recipient tracking logs (nms) selected.](assets/query_editor_tracklog_05.png)

1. In the **[!UICONTROL Data to extract]** window, we want to create an aggregate to collect information. To do this, add the primary key (located above the main **[!UICONTROL Recipient tracking logs]** element): Tracking log count is carried out on this **[!UICONTROL Primary key]** field. The edited expression will be **[!UICONTROL x=count(primary key)]**. It links the sum of various tracking logs to a single email address.

   To do this:

    * Click the **[!UICONTROL Add]** icon to the right of the **[!UICONTROL Output columns]** field. In the **[!UICONTROL Formula type]** window, select the **[!UICONTROL Edit the formula using an expression]** option and click **[!UICONTROL Next]**. In the **[!UICONTROL Field to select]** window, click **[!UICONTROL Advanced selection]**.
    
      ![Field to select window for the Recipient tracking log schema with the Advanced selection button highlighted.](assets/query_editor_tracklog_06.png)

    * In the **[!UICONTROL Formula type]** window, run a process on the aggregate function. This process will be a primary key count.

      Select **[!UICONTROL Process on an aggregate function]** in the **[!UICONTROL Aggregate]** section and click **[!UICONTROL Count]**.
    
      ![Formula type window with Process on an aggregate function and Count selected.](assets/query_editor_nveau_18.png)

      Click **[!UICONTROL Next]**.
    
    * Select the **[!UICONTROL Primary key (@id)]** field. The **[!UICONTROL count (primary key)]** output column is configured.
    
      ![Data to extract window with the count(primary key) output column configured.](assets/query_editor_nveau_19.png)

1. Select the other field to be displayed in the output column. In the **[!UICONTROL Available fields]** column, open the **[!UICONTROL Recipient]** node and choose **[!UICONTROL Email]**. Check the **[!UICONTROL Group]** box to **[!UICONTROL Yes]** to group the tracking logs by email address: this group links each log to its recipient.

   ![Data to extract window with Email (Recipient) added as a second output column and Group set to Yes.](assets/query_editor_nveau_20.png)

1. Configure column sorting so that the most active recipients (with the most tracking logs) are displayed first. Check **[!UICONTROL Yes]** in the **[!UICONTROL Descending sort]** column.

   ![Sorting window with Descending sort set to Yes on the count(primary key) column.](assets/query_editor_nveau_64.png)

1. You must then filter the logs which interest you, i.e. those which are under 2 weeks old and which concern sales-related deliveries.

   To do this:

    * Configure data filtering. To do this, select **[!UICONTROL Filter conditions]** then click **[!UICONTROL Next]**.
    
      ![Data filtering window with Filtering conditions selected in the list of restriction filters.](assets/query_editor_nveau_22.png)

    * Recover tracking logs over a given period for a specific delivery. Three filtering conditions are necessary: two date conditions to set the search period between 2 weeks before the current date and the day before the current date; and another condition to restrict the search to a specific delivery.

      In the **[!UICONTROL Target element]** window, configure the date starting from which tracking logs will be taken into account. Click **[!UICONTROL Add]**. A condition line is displayed. Edit the **[!UICONTROL Expression]** column by clicking the **[!UICONTROL Edit expression]** function. In the **[!UICONTROL Field to select]** window, choose **[!UICONTROL Date (@logDate)]**.
    
      ![Field to select window for the Recipient tracking log schema listing Date, External Id and Primary key.](assets/query_editor_nveau_23.png)

      Select the **[!UICONTROL greater than]** operator. In the **[!UICONTROL Value]** column, click **[!UICONTROL Edit expression]**, and in the **[!UICONTROL Formula type]** window, select **[!UICONTROL Process on dates]**. Finally, in **[!UICONTROL Current date minus n days]**, enter "15".

      Click **[!UICONTROL Finish]**.
    
      ![Formula type window with Process on dates and Current date minus n days set to 15, and Finish highlighted.](assets/query_editor_nveau_24.png)

    * To select the tracking log search end date, create a second condition by clicking **[!UICONTROL Add]**. In the **[!UICONTROL Expression]** column, choose **[!UICONTROL Date (@logDate)]** again.

      Select the **[!UICONTROL less than]** operator. In the **[!UICONTROL Value]** column, click **[!UICONTROL Edit expression]**. For date processing, go to the **[!UICONTROL Formula type]** window, enter "1" in **[!UICONTROL Current date minus n days]**.

      Click **[!UICONTROL Finish]**.
    
      ![Formula type window with Process on dates and Current date minus n days set to 1, and Finish highlighted.](assets/query_editor_nveau_65.png)

      Now we want to configure the third filter condition, i.e. the delivery label which our query concerns.
    
    * Click the **[!UICONTROL Add]** function to create another filtering condition. In the **[!UICONTROL Expression]** column, click **[!UICONTROL Edit expression]**. In the **[!UICONTROL Field to select]** window, choose **[!UICONTROL Label]** in the **[!UICONTROL Delivery]** node.

      Click **[!UICONTROL Finish]**.
    
      ![Field to select window with the Label (@label) field highlighted and Finish highlighted.](assets/query_editor_nveau_66.png)

      Look for a delivery containing the word "sales". Since you don't remember its exact label, you can choose the **[!UICONTROL contains]** operator and enter "sales" in the **[!UICONTROL Value]** column.
    
      ![Target element window with date after 15 days before, date before 1 days before and label contains sales.](assets/query_editor_nveau_25.png)

1. Click **[!UICONTROL Next]** until you get to the **[!UICONTROL Data preview]** window: no formatting is necessary here.
1. In the **[!UICONTROL Data preview]** window, click **[!UICONTROL Start the preview of the data]** to see the number of tracking logs for each delivery recipient.

   The result is displayed in descending order.

   ![Data preview window listing tracking log counts per recipient email in descending order, from 6 down to 2.](assets/query_editor_tracklog_04.png)

   The highest number of logs for a user is 6 for this delivery. 5 different users opened the delivery email or clicked one of the links in the email.

## Recipients who did not open any delivery {#recipients-who-did-not-open-any-delivery}

In this example, we want to filter recipients who didn't open an email in the last 7 days.

To create this example, apply the following steps:

1. Drag and drop a **[!UICONTROL Query]** activity in a workflow and open the activity.
1. Click **[!UICONTROL Edit query]** and set the target and filtering dimensions to **[!UICONTROL Recipients]**.

   ![Targeting and filtering dimension window with both dimensions set to Recipients and Filtering conditions selected.](assets/query_recipients_1.png)

1. Select **[!UICONTROL Filtering conditions]** then click **[!UICONTROL Next]**.
1. Click the **[!UICONTROL Add]** button and select **[!UICONTROL Tracking logs]**.
1. Set the **[!UICONTROL Operator]** of the **[!UICONTROL Tracking logs]** expression to **[!UICONTROL Do not exist such as]**.

   ![Filter window with the Tracking logs (trackingLog) expression and the do not exist such as operator.](assets/query_open_1.png)

1. Add another expression. Select **[!UICONTROL Type]** in the **[!UICONTROL URL]** category.
1. Then, set its **[!UICONTROL Operator]** to **[!UICONTROL equal to]** and its **[!UICONTROL Value]** to **[!UICONTROL Open]**.

   ![Filter window with a Type (url/@type) condition set to equal to Open under the Tracking logs expression.](assets/query_open_2.png)

1. Add another expression and select **[!UICONTROL Date]**. **[!UICONTROL Operator]** should be set to **[!UICONTROL on or after]**.

   ![Filter window with a Date of Tracking logs (@logDate) condition using the on or after operator, value still empty.](assets/query_open_3.png)

1. To set the value last 7 days, click the **[!UICONTROL Edit expression]** button in the **[!UICONTROL Value]** field.
1. In the **[!UICONTROL Function]** category, select **[!UICONTROL Current date minus n days]** and add the number of days you want to target. Here, we want to target the last 7 days.

   ![Formula type window with Process on dates and Current date minus n days set to 7.](assets/query_open_4.png)

Your outbound transition will contain recipients who didn't open an email in the last 7 days.

If, on the opposite, you want to filter recipients who opened at least one email your query should be as follows. Please note that, in this case, the **[!UICONTROL Filtering dimension]** should be set to **[!UICONTROL Tracking logs (Recipients)]**.

![Filter window with the condition Primary key (@id) not equal to 0 and the query summary below it.](assets/query_open_5.png)

## Recipients who have opened a delivery {#recipients-who-have-opened-a-delivery}

The following example shows how to target profiles who have opened a delivery within the last 2 weeks:

1. To target profiles having opened a delivery, you need to use tracking logs. they are stored in a linked table: start by selecting this table in the drop-down list of the **[!UICONTROL Filtering dimension]** field, as shown below:

   ![Filtering dimension drop-down list with Recipient tracking log among the available tables.](assets/s_advuser_query_sample1.0.png)

1. Concerning filtering conditions, click the **[!UICONTROL Edit expression]** icon of the criteria shown in the sub-tree structure of the tracking logs. Select the **[!UICONTROL Date]** field.

   ![Filtering dimension set to Recipient tracking log, with the Date field selected in the Field to select window.](assets/s_advuser_query_sample1.1.png)

   Click **[!UICONTROL Finish]** to confirm selection.

   In order to recover only the tracking logs less than two weeks old, select the **[!UICONTROL Greater than]** operator.

   ![Filter window on Date (@logDate) with the operator drop-down open and the after operator highlighted.](assets/s_advuser_query_sample1.4.png)

   Then click the **[!UICONTROL Edit expression]** icon in the **[!UICONTROL Value]** column to define the calculation formula to be applied. Select the **[!UICONTROL Current date minus n days]** formula and enter 15 in the related field.

   ![Formula type window opened from Edit expression, with Current date minus n days set to 15.](assets/s_advuser_query_sample1.5.png)

   Click the **[!UICONTROL Finish]** button of the formula window. In the filtering window, click the **[!UICONTROL Preview]** tab to check targeting criteria.

   ![Filter window on the Preview tab listing the 53 recipients that match the targeting criteria.](assets/s_advuser_query_sample1.6.png)

## Filtering recipients' behavior following a delivery {#filtering-recipients--behavior-folllowing-a-delivery}

In a workflow, the **[!UICONTROL Query]** and **[!UICONTROL Split]** boxes let you select a behavior following a previous delivery. This selection is carried out via the **[!UICONTROL Delivery recipient]** filter.

* Aim of the example

  In a delivery workflow, there are several ways of following up a first email communication. This type of operation involves using the **[!UICONTROL Split]** box.

* Context

  A "Summer sports offer" delivery is sent. Four days after the delivery, two other deliveries are sent. One of them is "watersports offer", the other is a follow-up to the first "Summer sports offer" delivery.

  The "Watersports offer" delivery is sent to recipients who clicked the "watersports" link in the first delivery. These clicks show that the recipient is interested in the topic. It makes sense to steer them towards similar offers. However, recipients who did not click in the "Summer sports offer" will receive the same content again.

The following steps show you how to configure the **[!UICONTROL Split]** box by integrating two different behaviors:

1. Insert the **[!UICONTROL Split]** box into the workflow. This box will break down the recipients of the first delivery into the next two deliveries. Breakdown occurs based on the filtering conditions linked to recipient behavior during the first delivery.

   ![Workflow with Query, Summer sport offer delivery, Wait 4 days and a Split based on behavior activity.](assets/query_editor_ex_09.png)

1. Open the **[!UICONTROL Split]** box. In the **[!UICONTROL General]** tab, enter a label: **Split based on behavior** for instance.

   ![Split activity General tab with the Label field set to Split based on behavior.](assets/query_editor_ex_04.png)

1. In the **[!UICONTROL Subsets]** tab, define the first split branch. For example, enter the **Clicked** label for this branch.
1. Select the **[!UICONTROL Add a filtering condition on the incoming population]** option. Click **[!UICONTROL Edit]**.
1. In the **[!UICONTROL Targeting and filtering dimension]** window, double-click the **[!UICONTROL Recipients of a delivery]** filter.

   ![Split Subsets tab with Add a filtering condition selected and Recipients of a delivery highlighted.](assets/query_editor_ex_05.png)

1. In the **[!UICONTROL Target element]** window, select the behavior you want to apply to this branch: **[!UICONTROL Recipients having clicked (email)]**.

   Below, select the **[!UICONTROL Delivery specified by the transition]** option. This functionality will automatically recover the people targeted during the first delivery.

   This is the "Watersports offer" delivery.

   ![Target element window with Behavior set to Recipients who have clicked (email) and Delivery specified by the transition.](assets/query_editor_ex_08.png)

1. Define the second branch. This branch will include the follow-up email with the same content as for the first delivery. Go to the **[!UICONTROL Subsets]** tab and click **[!UICONTROL Add]** to create it.

   ![Split Subsets tab with the Clicked subset and the Add button highlighted to create a second subset.](assets/query_editor_ex_06.png)

1. Another sub-tab is displayed. Name it "**Did not click**".
1. Click **[!UICONTROL Add a filtering condition for the incoming population]**. Then click **[!UICONTROL Edit...]**.

   ![Split Subsets tab for the Did not click subset with the Edit link highlighted for the filtering condition.](assets/query_editor_ex_07.png)

1. Click **[!UICONTROL Delivery recipients]** in the **[!UICONTROL Targeting and filtering dimension]** window. 
1. In the **[!UICONTROL Target element]** window, select the **[!UICONTROL Recipients who did not click (email)]** behavior. Select the **[!UICONTROL Delivery specified by the transition]** option as shown for the last branch.

   The **[!UICONTROL Split]** box is now fully configured.

   ![Workflow where the Split sends Clicked recipients to Watersport offer and Did not click ones to the reminder.](assets/query_editor_ex_03.png)

Below is the list of the various components configured by default:

* **[!UICONTROL All recipients]** 
* **[!UICONTROL Recipients of successfully sent messages,]** 
* **[!UICONTROL Recipients who opened or clicked (email),]** 
* **[!UICONTROL Recipients who clicked (email),]** 
* **[!UICONTROL Recipients of a failed message,]** 
* **[!UICONTROL Recipients who didn't open or click (email),]** 
* **[!UICONTROL Recipients who didn't click (email).]** 

  ![Target element Behavior list with All recipients, opened or clicked, clicked, failed and did not click options.](assets/query_editor_ex_02.png)
