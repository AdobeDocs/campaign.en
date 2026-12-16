---
product: campaign
title: Control costs
description: Learn how to control costs
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 51f3add9-a083-4db1-84a6-3aaaeec0465c
TQID: 'https://experienceleague.adobe.com/OQtmoiTmvFeWbYfLNpjuk5FZLb2Si-mPBbMNMWnDGoo'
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
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Control costs{#controlling-costs}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create a budget, add expense categories, and follow how costs are committed, calculated, and charged so that you can monitor the amounts allocated, reserved, committed, and spent from the same view.

>[!ENDSHADEBOX]

Adobe Campaign lets you control scheduled, committed and invoiced marketing costs, and break them down by category using the Marketing Resource Management module.

The costs committed for the various processes of a campaign are charged to a budget defined in advance by the marketing department. The amounts can be broken down into several categories to make the information more readable and to provide more detailed reporting of marketing investments.

The management and tracking of budgets is centralized in a dedicated node of the Adobe Campaign tree. This lets you monitor the amounts allocated, reserved, committed, and spent from the same view and for all budgets.

![Budgets node of the Campaign Management tree with the eMarketing budget showing amounts and expense categories.](assets/s_ncs_user_budget_node_02.png)

The following steps must be applied to implement budget management using MRM:

1. Define the budget. [Learn more](#creating-a-budget).

1. Define the cost calculation method: cost structures are defined for the service providers. [Learn more](../campaigns/providers-stocks-and-budgets.md).

1. Define campaign costs (deliveries/tasks): the costs incurred by the deliveries and tasks are input individually or globally for the campaign template. [Learn more](../campaigns/marketing-campaign-deliveries.md#compute-costs-and-stocks).

1. Consolidate: according to the progress status of the tasks, deliveries and campaign, the costs will be calculated and passed on to the corresponding budget. When the creation of the campaign is sufficiently advanced, the progress status of the campaign budget can be changed to **[!UICONTROL Specified]**. The calculated cost of the program is then entered automatically with the costs calculated on the campaign. [Learn more](#cost-commitment--calculation-and-charging).

## Create a budget {#creating-a-budget}

To create a budget, follow the steps below:

1. Browse to the **[!UICONTROL Campaign management > Budgets]** folder of Campaign explorer.
1. Click the **[!UICONTROL New]** icon, name and save the budget.
1. Enter the initial amount: indicate the allocated amount in the relevant field. The other amounts are entered automatically. [Learn more](#calculating-amounts).
1. Define the validity period by entering the start and end dates. This information is indicative only.
1. Create the expense categories to which the costs assigned to this budget for campaigns, tasks etc. can be linked. [Learn more](#expense-categories).

  ![New budget form with label, schedule, Allocated amount and the Design, Resources and Data expense categories.](assets/s_ncs_user_budget_create_and_save.png)

>[!NOTE]
>
>You can select a related budget. For more on this, refer to [Link a budget to another](#linking-a-budget-to-another).
>

### Calculate amounts {#calculating-amounts}

Each budget is defined by an initial amount which will be decremented from the costs of the various campaigns, deliveries or tasks related to them after they have been scheduled or performed. The status of the amounts (planned, reserved, committed, spent, or invoiced) depends on the type of cost and the level of commitment defined in the campaign, delivery, or task.

>[!NOTE]
>
>The amounts entered for the categories must match the budget envelope defined in the **[!UICONTROL Allocated]** field.

For campaigns, according to the level of commitment, a cost can be planned, committed or reserved for a future action. 

![Campaign Budget section with the Commitment level list open showing Planned, Reserved and Committed.](assets/s_user_cost_op_engaged.png)

>[!CAUTION]
>
>When a campaign is created, the progress status in **[!UICONTROL Budget]** must be set to **[!UICONTROL Defined]** for the costs to be taken into account on execution. If the status is **[!UICONTROL Being edited]**, the costs will not be consolidated.
>   
>The option **[!UICONTROL Commitment level]** represents a projection of costs into the future before they are charged to the budget. According to the progress of a campaign, task, or delivery, you can decide to assign a higher or lower commitment level (1. Planned, 2. Reserved, 3. Committed) using the combo box.

For example, the estimated planned cost of a web campaign is 45,000 Euro.

![Campaign Budget section with an estimated provisional cost of 45,000, charged to the Web budget at Planned level.](assets/s_user_edit_budget_node_impact_0.png)

For the campaign, when the budget creation status is set to **[!UICONTROL Defined]**, the real cost of the campaign (or, if none, the computed cost) will be carried over into the budget totals.

![Campaign Budget section with the Process status field set to Defined so costs are consolidated on execution.](assets/s_user_budget_in_op_a.png)

According to the level of commitment of the campaign budget, the amount will be entered in the **[!UICONTROL Planned]**, **[!UICONTROL Reserved]** or **[!UICONTROL Committed]** field.

The level of commitment can be modified:

* in the **campaign** level, in the **[!UICONTROL Budget]** window, found in the **[!UICONTROL Edit]** tab. This is where budgets, costs and expenses are configured.
* in the **tasks** level, in the **[!UICONTROL Expenses and revenues]** window.

![Campaign Budget section with the Commitment level list open, above the Expenses tab listing an expense line.](assets/s_user_op_engagement_level_costs.png)

When the budget is **[!UICONTROL Reserved]**, the update is performed automatically for the charged budget.

![Budget form where the Reserved amount shows 45,000 after the campaign commitment level was set to Reserved.](assets/s_user_edit_budget_node_impact_2.png)

The procedure is the same at task level.

![Task Expenses and revenue window with the Commitment level list open showing Planned, Reserved and Committed.](assets/s_user_edit_budget_node_impact_task.png)

When an expenditure gives rise to an invoice and the invoice is paid, its amount is then entered in the **[!UICONTROL Invoiced]** field.

### Expense categories {#expense-categories}

The amounts can be distributed in several expense categories for better readability of the data and for more detailed reporting of marketing investments. The expense categories are defined during budget creation, via the **[!UICONTROL Budgets]** node of the tree.

To add a category, click the **[!UICONTROL Add]** button in the lower section of the window.

![Budget form with the Add button of the Expense categories list for the Design, Printing and Web categories.](assets/s_user_budget_category.png)

You can select a category from the existing ones or define a new category by entering it directly in the field. When you confirm your input, a confirmation message lets you add this category to the list of existing categories, and associate it with a Nature if necessary. This information will be used in the budget reports.

### Link a budget to another {#linking-a-budget-to-another}

You can link a budget to a main budget. To do this, select the main budget in the **[!UICONTROL related budget]** field of the secondary budgets. 

![Secondary budget form with the Related budget field set to the main eMarketing budget.](assets/budget_link.png)

An additional tab will be added to the main budget in order to display the list of related budgets.

![Main budget with the added Budgets tab listing its linked budgets.](assets/budget_link_new_tab.png)

This information is carried over to the budget reports.

## Add expense lines {#adding-expense-lines}

Expense lines are automatically added to the budget. They are created during delivery analysis and when a task is finished.

![Budget Expenses tab with the Detail button opening an expense line with its campaign, delivery and cost category split.](assets/s_ncs_user_budget_line_edit.png)

For each campaign, delivery, or task, the costs generated are grouped in the expense lines of the budget to which they are charged. These expense lines are created according to the cost lines of the service provider concerned and calculated via the associated cost structures.

Each expense line therefore contains the following information:

* The campaign and the delivery or task to which it is related
* The amount calculated from the cost structures or the estimated provisional cost
* Real cost of the delivery or task concerned
* The corresponding invoice line (MRM only)
* List of costs calculated by cost category (if a cost structure exists)

In the example above, the expense line edited contains the costs calculated for the **New cards** delivery for the **Loyalty Spring Pack** campaign. When the delivery is edited, the **[!UICONTROL Direct Mail]** tab lets you see how the expense line is calculated.

The cost calculation for this delivery is based on the cost categories selected for the service provider concerned:

![Expense line linked to a delivery whose Direct Mail tab lists the service provider cost categories.](assets/s_user_edit_del_supplier_costs.png)

According to the cost categories selected, the corresponding cost structures are applied in order to calculate the cost lines. In this example, for the service provider concerned, the cost structures are as follows: 

![Service Cost structure tab with the Graphics - 01 cost structure detail: Direct Mail channel, per message, linear.](assets/s_user_edit_node_supplier_costs.png)

>[!NOTE]
>
>Cost categories and structures are presented in [Create a service provider and its cost categories](../campaigns/providers-stocks-and-budgets.md#create-a-service-provider-and-its-cost-categories)

## Cost commitment, calculation and charging {#cost-commitment--calculation-and-charging}

Costs can be committed for deliveries and tasks. According to the progress of the process to which it is related, the status of a cost is updated.

### Cost calculation process {#cost-calculation-process}

Costs are divided into three categories:

1. Estimated provisional cost

   The estimated provisional cost is an estimate of the costs for the processes of the campaign. As long as it is being edited, the amounts input are not consolidated. It must have **[!UICONTROL Specified]** status for the amounts input to be taken into account in the calculations.

   This amount is input manually and can be broken down into several expense categories. To bread down a cost, click the **[!UICONTROL Breakdown...]** link, and then the **[!UICONTROL Add]** button to define a new amount. 

   ![Edit cost breakdown window from the estimated provisional cost Breakdown link, splitting the cost by category.](assets/s_user_edit_budget_tab_ventil.png)

   You can associate each cost with a category so that the cost breakdown by expense category can later be viewed in the related budget and the budget reports.

1. Calculated cost

   The calculated cost depends on the element concerned (campaign, delivery, task, etc.) and its status (being edited, in progress, finished). In any case, if the real cost is specified, the calculated cost will use this amount.

   If the real cost is not provided, the following rules apply:

    * For a campaign being edited, the calculated cost is the estimated provisional cost of the campaign or, if this cost is not defined, the calculated cost will be the sum of all provisional costs of the deliveries and tasks of the campaign. If the campaign is finished, the campaign's calculated cost will be the sum of all calculated costs.
    * For a delivery that has not yet been analyzed, the calculated cost is the estimated provisional cost. If the analysis has already been performed, the calculated cost will be the sum of all the costs calculated from the service provide cost structures and the number of recipients targeted.
    * For a task in progress, the calculated cost uses the estimated provisional cost. If the task is finished, the calculated cost will be the sum of all the costs calculated from the service provider cost structures and the number of days completed. 
    * For the marketing plan, as for the program, the calculated cost is the sum of the costs calculated for the campaigns. If these costs are not specified, the calculated cost will use the estimated provisional costs.

   >[!NOTE]
   >
   >The **[!UICONTROL Breakdown]** link lets you view the details of the calculation and the last cost calculation date.

1. Real cost

   The real cost is input manually, and if necessary is broken down into different expense categories.

### Calculation and charging {#calculation-and-charging}

Costs are calculated via cost structures and charged to the budgets selected in the campaigns, deliveries or tasks concerned.

A check can be performed on the amounts committed to campaigns via the budget approval. Additional checkpoint-style tasks can be created in a campaign in order to set up other approvals. See [Types of task](creating-and-managing-tasks.md#types-of-task).

### Example {#example}

We are going to create a campaign with:

* A direct mail delivery using a service provider's cost structures
* A task with a fixed cost
* A task with a daily cost

#### Step 1 - Create the budget {#step-1---creating-the-budget}

1. Create a new budget via the **[!UICONTROL Campaign management > Budgets]** node.

1. Define a budget of 10,000 Euros in the **[!UICONTROL Allocated]** field of the **[!UICONTROL Amounts]** section. Add two expense categories in the lower section of the window:

![Budget form with 10,000 allocated and two expense categories, 1st category and 2nd category.](assets/s_user_cost_mgmt_sample_1.png)

#### Step 2 - Configure the service provider and define the cost structures {#step-2---configuring-the-service-provider-and-defining-the-cost-structures}

1. Create a service provider and a service template with its cost structure from the **[!UICONTROL Administration > Campaigns]** node. For more on this, refer to [Create a service provider and its cost categories](../campaigns/providers-stocks-and-budgets.md#create-a-service-provider-and-its-cost-categories).

   For direct mail deliveries, create cost categories **[!UICONTROL Envelopes]** (types 114x229 and 162x229), **[!UICONTROL Postage]** and **[!UICONTROL Print]** (types A3 and A4). And then create the following cost structures:

   ![Cost structures Envelopes - 114x229, Postage - Standard and Print - A4: Direct Mail, per message, linear amounts.](assets/s_user_cost_mgmt_sample_2.png)

1. Add a fixed cost (in the cost categories) whose calculation is fixed and whose amount is blank (in the corresponding cost structure) and which will be specified individually for each delivery.

   ![Cost structure Fixed Cost - Design with the Direct Mail channel, Fixed calculation and a blank amount.](assets/s_user_cost_mgmt_sample_5.png)

   For tasks, create the following two cost categories:

    * **[!UICONTROL Room reservation]** (Small Room and Large Room), with a **fixed** cost structure in the amount of 300 and 500 Euros:

   ![Cost structure Room booking - Large for the Task channel with a Fixed calculation and an amount of 500.](assets/s_user_cost_mgmt_sample_6.png)

    * **[!UICONTROL Creation]** (**Content template** type), with a **daily** cost structure of 300 Euros:

    ![Cost structure Design - Content template for the Task channel with a Daily calculation and an amount of 300.](assets/s_user_cost_mgmt_sample_7.png)

#### Step 3 - Charge the budget in the campaign {#step-3---charging-the-budget-in-the-campaign}

1. Create a campaign and select the budget created in Step 1.

   >[!NOTE]
   >
   >By default, the budget selected for the program is applied to all campaigns in the program.

   ![Campaign Budget section with the Charge list open showing Special Operations, eMarketing and Nurturing Program.](assets/s_user_cost_mgmt_sample_4.png)

1. Specify the estimated provisional cost, with breakdown:

   ![Estimated provisional cost of 3,000 broken down by 1st category and 2nd category in the Edit cost window.](assets/s_user_cost_mgmt_sample_9.png)

1. Click **[!UICONTROL Ok]** and then **[!UICONTROL Save]** to confirm this information. The calculated cost of the campaign is then updated with the estimated provisional cost.

#### Step 4 - Create the direct mail delivery {#step-4---creating-the-direct-mail-delivery}

1. Create a workflow for the campaign and position the query activities to select the target (warning, the recipient postal addresses must be specified).

1. Create a direct mail delivery and select the service provider created in Step 2: the cost categories are displayed automatically.

1. Override the cost of the envelopes and add a fixed cost. Also select the categories, concerned by these costs.

   ![Catalog delivery in the workflow with the service provider cost categories, including the Fixed Cost of 560.](assets/s_user_cost_mgmt_sample_3.png)

   >[!NOTE]
   >
   >If one of the cost categories is not used, it will not generate any expenses.

1. Start the workflow that you have just created to launch the analysis and calculate the costs.

   ![Targeting workflow toolbar with the Start button selected to run the analysis and calculate the costs.](assets/s_user_cost_mgmt_sample_10.png)

1. If budget approval is enabled for this campaign, approve the budget from the dashboard. You can check the approval of cost categories.

   ![Delivery Approval menu with Approve budget opening the Action on delivery dialog with cost split and Budget approval.](assets/s_user_cost_mgmt_sample_10b.png)

The expense line concerning the delivery is added in the **[!UICONTROL Edit > Budget]** tab of the campaign. Edit it to view the details of the calculation.

![Campaign Budget Expenses tab with the Detail button opening the delivery expense line and its cost split.](assets/s_user_cost_mgmt_sample_11.png)

The cost calculated for the delivery is updated with this information:

![Delivery Expenses and revenue window with the calculated cost of 22,844 from the cost structures.](assets/s_user_cost_mgmt_sample_12.png)

When you edit the calculated cost, you can check the cost breakdown and the status and date of the cost calculation.

#### Step 5 - Create tasks {#step-5---creating-tasks}

To this campaign, we will add the two tasks for which the cost structures were [created earlier](#step-2---configuring-the-service-provider-and-defining-the-cost-structures). 

To do this, in the campaign dashboard, click the **[!UICONTROL Add a task]** button. Name the task and click **[!UICONTROL Save]**.

1. The task is then added to the task list. You must edit it to configure it.

1. In the **[!UICONTROL Properties]** tab, select the service and the corresponding cost category:

   ![Task properties window with the Room booking cost category type list open showing Large, Medium and Small.](assets/s_user_cost_mgmt_sample_14.png)

1. Next, click the **[!UICONTROL Expenses and revenue]** icon of the task and specify the estimated provisional cost. 

   ![Task Expenses and revenue window with an estimated provisional cost of 5,500 charged to Special Operations.](assets/s_user_cost_mgmt_sample_15.png)

   When the task has been saved, the calculated cost is specified with the value entered for the estimated provisional cost.

   When the task is completed (status **[!UICONTROL Finished]** ), the calculated cost is automatically updated with the cost of the Large Room as entered in its cost structure. This cost also appears in this category in the breakdown.

1. Next, create a second task according to the same procedure; scheduled over five days and related to the cost structure created earlier.

   ![Second task Content Creation, whose Task properties window shows a cost category type list open.](assets/s_user_cost_mgmt_sample_16.png)

   When the task is finished, the calculated cost is specified with the value from the related cost structure, i.e. 1500 Euros in our example (5 days x 300 Euros): 

   ![Finished Content Creation task with a calculated cost of 1,500 in the Expenses and revenue window.](assets/s_user_cost_mgmt_sample_17.png)

#### Step 6 - Update the campaign budget status {#step-6---update-the-campaign-budget-status}

When the campaign is configured, its status can be updated by setting it to **[!UICONTROL Specified]**. The calculated cost of the campaign will then indicate the sum of the calculated costs of the delivery and the tasks of the campaign:

![Campaign Budget section with the Process status list open: Being edited, Defined and Carried out, above cost lines.](assets/s_user_cost_mgmt_sample_18.png)

#### Budget approval {#budget-approval}

When approval is activated, a special link lets you approve the budget from the campaign dashboard. This link is displayed when the targeting workflow has been launched and a direct mail delivery needs to be approved.

![Approve budget option in the delivery Approval menu opening Action on delivery with Accept, Reject and Budget approval.](assets/s_user_cost_mgmt_sample_19.png)

You can then click the link to grant or reject approval, or use the link in the notification email if notification has been activated for this campaign.

When the budget has been approved and the delivery finished, the costs are automatically uploaded via a special technical workflow.

## Orders and invoices {#orders-and-invoices}

In the context of MRM, you can save orders with a service provider and issue invoices. The entire life cycle of these orders and invoices can be managed via the Adobe Campaign interface.

### Order creation {#order-creation}

To save a new order with a service provider, click the **[!UICONTROL MRM > Orders]** node of the tree, and then click the **[!UICONTROL New]** button.

Specify the order number, the service provider concerned, and the total amount of the order. 

![Orders node under MRM with the list of orders and an order form showing number, service provider and amount.](assets/s_user_cost_create_order.png)

### Issue and track invoices {#issuing-and-tracking-invoices}

For each service provider, you can save invoices and define their status and the budget charged.

Invoices are created and stored in the **[!UICONTROL MRM > Invoices]** node of the Adobe Campaign tree.

![Invoices node under MRM with an invoice form showing number, service provider, budget, amount and status.](assets/s_user_cost_create_invoice.png)

An invoice consists of invoice lines whose total allows the amount to be calculated automatically. These lines are created manually from the **[!UICONTROL Invoice lines]** tab. They can be associated with an order to upload the information to the orders.

![Invoice lines tab with the Add button opening an invoice line form with order, amount and Settled option.](assets/s_user_cost_invoice_add_line.png)

The invoices of each service provider are displayed in the **[!UICONTROL Invoices]** tab of the profile:

![Service providers node with the Invoices tab listing the invoices of the selected service provider.](assets/s_ncs_user_invoice_from_supplier.png)

The **[!UICONTROL Details]** tab lets you display the content of the invoice.

Click **[!UICONTROL Add]** to create a new invoice.
