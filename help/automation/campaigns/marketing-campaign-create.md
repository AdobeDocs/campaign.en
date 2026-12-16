---
product: campaign
title: Create marketing campaigns
description: Learn how to create and execute marketing campaigns
feature: Campaigns, Cross Channel Orchestration, Programs
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 90dd2dad-1380-490e-b958-4a28a7d930ed
TQID: 'https://experienceleague.adobe.com/MWKNwVM6bS0V5jpaXEXZMuhgEHOWwBelpRBKyAnkY1I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: 6641bfdc-d19c-56e4-9045-0f6d06e8a43b
    internal-label: Programs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
---
# Create programs and campaigns{#create-programs-and-campaigns}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create the plans and programs hierarchy, create a campaign, and use the campaign dashboard so that you can manage and orchestrate marketing actions.

>[!ENDSHADEBOX]

Campaign orchestration components are found in the **[!UICONTROL Campaigns]** tab: here you can see an overview of the marketing programs and campaigns, and their associated elements. 

A marketing program is made up of campaigns, which are made up of deliveries, resources, etc. All the information concerning deliveries, budgets, reviewers and linked documents are grouped in the campaign.

![Campaigns home page with the Marketing campaigns list, the Create button and the Campaign calendar menu](assets/campaigns-create-from-home.png)

![Play icon for the video about programs and campaigns](assets/do-not-localize/how-to-video.png) [Discover programs and campaigns in video](#video)

## Work with programs and plans{#work-with-plan-and-program}

### Create the plans and programs hierarchy {#create-plan-and-program}

Each campaign belongs to a program which belongs to a plan. All plans, programs and campaigns are available via the **[!UICONTROL Campaign calendar]** menu in the **Campaigns** tab.

Before starting building your campaigns and deliveries, configure your folder hierarchy for marketing plans and programs.

1. Click the **Explorer** icon on the home page.
1. Right-click the folder in which you want to create your plan.
1. Select **Add new folder > Campaign Management > Plan**.

   ![Add new folder menu in the Explorer, with Campaign Management > Plan selected](assets/create-new-plan-folder.png)

1. Rename the plan.
1. Right-click the newly created plan and select **Properties...**.
1. In the **General** tab, modify the **Internal name** to avoid duplicates during package exports.

   ![Folder properties dialog, General tab, with the Label and Internal name fields and the Save button](assets/plan-properties.png)

1. Click **Save**.
1. Right-click the newly created plan and select **Create a new 'Program' folder**. 

   ![Right-click menu on the plan folder with Create a new 'Program' folder selected](assets/program-folder.png)

1. Repeat the above steps to rename your new program folder and its internal name.


### Configure a program {#edit-a-program}

When editing a program, use the tabs described below to browse and configure it.

* The **Schedule** tab displays the calendar of programs for a month, week or day depending on which tab you click in the calendar header. You can create a campaign, a program, or a task from this page. [Learn more](#campaign-calendar)

* The **Edit** tab lets you personalize the program: name, start and end dates, budget, linked documents, etc.

  ![Program Edit tab with Label, Internal name, Schedule dates, Related budget and Objectives](assets/new-program-edit-tab.png)

## Work with campaigns{#work-with-campaigns}

### Create a campaign {#create-a-campaign}

You can create a campaign via the list of campaigns. To display this view, select the **[!UICONTROL Campaigns]** menu in the **[!UICONTROL Campaigns]** dashboard, and click **[!UICONTROL Create]**.

The **[!UICONTROL Program]** field lets you select the program to which the campaign will be attached. This information is mandatory.

![New marketing campaign dialog with the Template, Label and Program fields, and the Ok button](assets/new-campaign-settings.png)

Campaigns can also be created via from the campaign or program calendar. [Learn more](#campaign-calendar) 

In the campaign creation window, select the campaign template and add a name and a description of the campaign. You can also specify the campaign start and end dates.

Click **[!UICONTROL OK]** to create the campaign. It is added to the program schedule, and to the list of campaigns.

You can then edit the campaign you have just created and define its parameters. To open and configure this campaign, you can:

1. Browse the campaign calendar and select the campaign you want to display, then click the **[!UICONTROL Open]** link.
1. Browse the **[!UICONTROL Schedule]** tab of the program, select the campaign and open it.
1. Browse the list of campaigns and click the name of the campaign to edit.

All these actions take you to the campaign dashboard.

![Campaign dashboard with the Approval menu on a delivery offering Approve content and Approve targeting](assets/campaigns-dashboard-approve.png)

Access the following sections to learn how to configure your campaign:

* [Add deliveries](marketing-campaign-deliveries.md)
* [Manage assets and documents](marketing-campaign-assets.md)
* [Build the target audience](marketing-campaign-target.md)
* [Set up the approval process](marketing-campaign-approval.md)
* [Manage stocks and budgets](providers-stocks-and-budgets.md)


### Edit campaign settings {#campaign-settings}

Campaigns are created via campaign templates. You can configure reusable templates for which some options are selected and other settings are already saved. 

For each campaign, the following capabilities are available:

* Reference documents and resources: you can associate documents with the campaign (brief, report, images, etc.). All document formats are supported. [Learn more](marketing-campaign-deliveries.md). 
* Define costs: for each campaign, Adobe Campaign lets you define cost entries and cost calculation structures which can be used when creating the marketing campaign. For example: printing costs, use of an external agency, room rental, etc. [Learn more](providers-stocks-and-budgets.md#define-cost-categories).
* Define objectives: you can define quantifiable objectives for a campaign, e.g. number of subscribers, business volume, etc. This information is later used in campaign reports.
* Manage seed addresses and control groups. [Learn more](marketing-campaign-deliveries.md).
* Manage approvals: you can select the treatments to be approved and, if necessary, select the reviewing operators or groups of operators. [Learn more](marketing-campaign-approval.md#review-and-approve-deliveries).

>[!NOTE]
>
>To access and update the campaign settings, browse to the **[!UICONTROL Advanced campaign parameters...]** link in the **[!UICONTROL Edit]** tab.

### Monitor a campaign {#monitor-a-campaign}

For each campaign, jobs, resources and deliveries are centralized in a the dashboard. This interface lets you manage and orchestrate marketing actions.

With Adobe Campaign, you can set up collaborative processes for the creation and approval of the various steps of your campaigns: approval of the budget, target, content, etc. This orchestration is detailed in [Set up and manage the approval process](marketing-campaign-approval.md).

![Delivery panel of the campaign dashboard with the Approval menu, content and targeting status](assets/campaigns-dashboard-approval-tab.png)

>[!NOTE]
>
>Components available in a campaign depends on its template. Campaign template configuration is presented in [Create and configure campaign templates](marketing-campaign-templates.md#campaign-templates).

Once the campaign is achieved, use the **[!UICONTROL Reports]** link to access the campaign reports.

![Campaign dashboard Reports tab listing campaign reports such as Campaign expenses and Delivery summary](assets/campaigns-reports-dashboard.png)

## Campaign calendar {#campaign-calendar}

The campaign calendar shows all programs, plans, campaigns and deliveries.

To edit a plan, program, campaign or delivery, browse to its name in the calendar and then use the **[!UICONTROL Open]** link. It is then displayed in a new tab, as shown below:

![Campaign calendar with a pop-up for a campaign showing the Open link, schedule and status](assets/campaign-calendar.png)

You can filter the information displayed in the campaign calendar. To do this, click the **[!UICONTROL Filter]** link and select the filtering criteria.

![Campaign calendar Filter link expanding the filter options for campaigns, deliveries, tasks and programs](assets/campaign_planning_filter.png)

>[!NOTE]
>
>When you filter on a date, all campaigns with a start date that is later than the specified date and/or with an end date earlier than the specified date are displayed. Dates are selected using the calendars to the right of each field.

You can also use the **[!UICONTROL Search]** field to filter the displayed items.

The icons linked to each item let you view its status: finished, in progress, being edited, etc.

To filter the campaigns to display, click the **[!UICONTROL Filter]** link and select the status of campaigns to display.

![Campaign calendar filter with the Tasks drop-down listing statuses such as Being edited, Started and Finished](assets/calendar-filter-options.png)

As browsing the calendar, you can also create a program or a campaign.

![Program Schedule tab with the Add menu offering Add a program and Add a campaign](assets/campaign-create-from-calendar.png)

When you create a campaign via the **[!UICONTROL Schedule]** tab of a program, the campaign is automatically linked to the concerned program. The **[!UICONTROL Program]** field is hidden in this case.


## Use the web interface {#use-the-web-interface-}

You can access the Adobe Campaign Client Console screens via an internet browser to view all campaigns and deliveries as well as reports and information on the profiles in your database. This access does not enable record creation. Depending on operator rights, you may view and/or act on the data in the database. For example, you can approve campaign contents and targeting, re-start or stop a delivery, etc.

1. Log on as usual via https://`<your instance>:<port>/view/home`.
1. Use the menus to access the overviews.

   ![Marketing campaigns list in the web interface with campaign status and the Actions menu](assets/web-access-campaigns.png)

In addition to navigating across campaigns and viewing them, you can perform these types of tasks:

* Monitor activity on an instance
* Take part in validation processes, for example, approve or reject a delivery content
* Perform other quick actions, for example, pause a workflow
* Access all the reporting features
* Take part in forum discussions

This table summarizes the actions that you can take on campaigns from a browser:

| Page | Action |
| --- | --- |
| List of campaigns, deliveries, offers, etc. | Delete a list item |
| Campaign | Cancel a campaign |
| Delivery | Approve the delivery content and target<br/>Submit the delivery content<br/>Confirm a delivery<br/>Pause and stop a delivery |
| Web application | Create a web application<br/>Edit the application content and properties<br/>Save the application content as a template<br/>Publish the application |
| Offer | Approve the offer content and eligibility<br/>Disable an online offer |
| Task | Finish a task<br/>Cancel a task |
| Marketing resources | Approve a resource<br/>Lock and unlock a resource |
| Campaign package | Submit a package for approval<br/>Approve or reject a package<br/>Cancel a package |
| Campaign order | Create an order<br/>Accept or reject an order |
| Stock | Delete a stock line |
| Offer simulation | Start and stop a simulation |
| Targeting workflow | Start, pause, and stop a workflow |
| Report | Save the current data in the report history |
| Forum | Add a discussion<br/>Reply to a message in a discussion<br/>Follow a discussion and unsubscribe from it |

### Manage approvals

Approvals of a target or a delivery content can be carried out via web access.

![Action on delivery dialog in the web interface with Accept and Reject options and a Comment field](assets/web-access-approval.png)

You can also use the link contained in the notification messages. For more on this, refer to [Review and approve deliveries](marketing-campaign-approval.md#review-and-approve-deliveries).


## Tutorial video {#video}

This video shows how to create a marketing plan, programs, and campaigns.

>[!VIDEO](https://video.tv.adobe.com/v/333810?quality=12)
