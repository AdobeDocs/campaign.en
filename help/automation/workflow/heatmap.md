---
product: campaign
title: Campaign Workflow HeatMap
description: Monitor your workflows with Workflow HeatMap
feature: Workflows, Heatmap
role: Admin
version: Campaign v8, Campaign Classic v7
exl-id: aeb35076-2f0d-456d-8562-be69e7e902eb
TQID: 'https://experienceleague.adobe.com/7-PYfeX9J1RnXdjB4eTOBjZT2GMaYz6t3oi8o-ABoV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ee25c34b-ea50-427b-9369-ba0a160f7d70
    internal-label: HeatMap
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
---
# Workflow HeatMap {#workflow-heatmap}

>[!BEGINSHADEBOX]

**On this page:** Learn how to customize and interpret the Workflow HeatMap as a Campaign administrator so that you can monitor the load on the instance, plan workflows accordingly, and find the longest workflows which can slow down the activity.

>[!ENDSHADEBOX]

Campaign Workflow HeatMap consists in a color-coded graphical representation of all the workflows that are currently running. It is only available to **Campaign Administrators**.

## Get started with the Workflow HeatMap {#about-the-workflow-heatmap}

By providing a quick overview on the number of concurrent workflows, the Workflow HeatMap enables the Adobe Campaign platform administrators to monitor the load on the instance and plan workflows accordingly.

More precisely, it helps the platform administrators to:

* See and understand concurrent workflows
* Filter workflows by duration to see which workflows may encounter issues
* Filter activities by duration to see which activities may encounter issues
* Easily find individual workflows and all related activities (with their duration)
* Filter by workflow type: [technical workflows](technical-workflows.md) or [campaign workflows](campaign-workflows.md)
* Look for a specific workflow to analyze

>[!NOTE]
>
>In addition to the **Workflow Heatmap**, you can create a workflow that will let you monitor the status of a set of workflows and send recurring messages to supervisors. For more on this, refer to the [dedicated section](workflow-supervision.md).

Using the Workflow HeatMap requires to have a good understanding of the following concepts: [Workflows](about-workflows.md), [Activities](activities.md) and [Workflow Best Practices](workflow-best-practices.md).

## Customize the Workflow HeatMap {#using-the-heatmap}

>[!NOTE]
>
>If no data is displayed in the Workflow HeatMap, click the **[!UICONTROL Load data]** button.

1. Go to **[!UICONTROL Monitoring]** and click the **[!UICONTROL Workflow HeatMap]** link to display the **[!UICONTROL Campaign Workflow HeatMap]** page.

   ![Monitoring tab with the Workflow HeatMap link selected, opening the Campaign Workflow HeatMap grid.](assets/wkf_monitoring_path.png)

1. Click the calendar to select a day.

   By default, the page shows the workflow activity for the current day. You can change it and select any day in the past.

   >[!NOTE]
   > 
   >By default, the Workflow HeatMap time zone is the one defined for the current administrator user. For example, you may want to change it if you are not in the same area as the marketing users you are working with.

1. Click the **[!UICONTROL Filters]** button.

   ![Campaign Workflow HeatMap page with the Filters button highlighted next to Help and Load data.](assets/wkf_monitoring_filters.png)

1. Use the slider to set the minimum duration from 0 second to 1 hour. This enables you to search only workflows running for more than a certain number of seconds or minutes.

   ![HeatMap filters panel with the minimum duration slider set to 30 minutes, above the Workflows and Workflow type fields.](assets/wkf_monitoring_filters_duration.png)

1. You can also choose a specific workflow from the **[!UICONTROL Workflows]** drop-down list.

   ![Workflows drop-down list in the HeatMap filters showing all, Database cleanup, Forecasting and other workflows.](assets/wkf_monitoring_filters_workflows.png)

   >[!NOTE]
   >
   >The **[!UICONTROL Min duration]** filter is applied. If you cannot find a specific workflow, reset the minimum duration to 0 so that all workflows are displayed in the list.

1. You can also filter on the **[!UICONTROL Workflow type]**:

    * **[!UICONTROL Technical]**: Only [built-in technical workflows](technical-workflows.md) and [data management workflows](targeting-workflows.md#data-management) are displayed.
    * **[!UICONTROL Marketing]**: Only workflows linked to a marketing campaign, known as [campaign workflows](campaign-workflows.md), are displayed.

1. To search a specific workflow by name, you can also use the **[!UICONTROL Workflow name filter]** field.

1. If you edited some workflows in the time between, click the **[!UICONTROL Reload data]** button to refresh the data that are displayed in the grid.

## Interpret the Workflow HeatMap {#reading-the-heatmap}

The Campaign Workflow HeatMap is a grid naturally readable from upper left to bottom right, allowing to find the "hot zones" with a green to red color-coded range.

* The darker red cells correspond to periods when a high number of workflows are running at the same time.
* The grey cells correspond to periods when no workflow is running.

To learn how the color code is applied and how to navigate the HeatMap, click the **[!UICONTROL Help]** button.

![HeatMap Help panel listing keyboard controls and the color legend from green for 1 workflow to red for 50.](assets/wkf_monitoring_legend.png)

Each row represents an hour of the day and each cell represents 5 minutes of that hour.

The grid shows all the workflows that are running at the same time for each of these 5-minute periods.

In the example below, between 8am and 8:05am, three workflows are running (no matter their individual duration):

![HeatMap grid with the 08h row, 00m column cell highlighted, showing three workflows running between 8am and 8:05am.](assets/wkf_monitoring_ex_8am.png)

1. Click a colored cell to display the details of all concurrent workflows running during this period.

   ![HeatMap with the 08h cell selected and a table listing the three concurrent workflows with activity and duration.](assets/wkf_monitoring_details.png)

   For each workflow, all the activities that it contains are listed, with their duration.

1. Click the workflow ID or name to directly open a workflow.
1. To go back to the **[!UICONTROL Campaign Workflow HeatMap]** view, click the **[!UICONTROL Home]** button.

## Use cases: use the HeatMap to take actions {#use-cases--using-the-heatmap-to-take-actions}

There are two main cases where the Campaign Workflow HeatMap can be useful.

### Reduce the number of concurrent workflows {#reducing-the-number-of-concurrent-workflows}

As a Campaign administrator, the Workflow HeatMap can help you to understand the load on the instance and plan existing or new workflows at appropriate times.

1. From the **[!UICONTROL Campaign Workflow HeatMap]** view, click the **[!UICONTROL Filters]** button.
1. Set duration to a few seconds or a few minutes.
1. Exclude the shortest workflows that are not significant by increasing the duration filter.

   ![HeatMap filters with the minimum duration slider set to 3 minutes (189 seconds) to exclude the shortest workflows.](assets/wkf_monitoring_short_duration.png)

1. Explore the results to understand the load on the instance and take appropriate actions:

    * If you encounter performance issues and if one or more red cells are displayed in the grid, consider changing several workflows' starting times. Ask the marketing users to move manually workflows from busy ("hot") periods to more available time slots. This should maintain a stable level of activity along the day.
    * To avoid peaks and prevent the instance from overload, look at the HeatMap before planning new workflows and choose the best time. Consider time slots corresponding to grey or green cells in the grid to start new workflows.

### Find long-running workflows that impact performances {#finding-long-running-workflows-that-impact-performance}

As a Campaign administrator, the Workflow HeatMap helps you to find the longest workflows which can slow down the activity.

1. From the **[!UICONTROL Campaign Workflow HeatMap]** view, click the **[!UICONTROL Filters]** button.
1. Set duration to 1 hour.

   ![HeatMap filters with the minimum duration slider set to the maximum of 1 hour (3600 seconds).](assets/wkf_monitoring_long_duration.png)

1. Include more results by decreasing the **[!UICONTROL Min duration]** filter.
1. Explore the results to find the longest workflows, who can potentially have more impact on the server and database resources (CPU, RAM, network, IOPS, and so on).
1. Take appropriate actions:

    * Advise marketing users to split the longest workflows to reduce processing time.
    * Start a deeper analyze on specific workflows and specific activities (such as JavaScript, import, export, and so on) to isolate the issues and solve them more easily.

## Use the HeatMap to improve workflow planning {#example--using-the-heatmap-to-improve-workflow-planning}

The example below shows how planning can be more efficient and how performance can be improved when using the Adobe Campaign Workflow HeatMap.

In this case, many users are complaining about workflow performance. You need to check what is slowing down the activity and how to solve the problem.

1. Go to **[!UICONTROL Monitoring]** and click the **[!UICONTROL Workflows]** link to display the **[!UICONTROL Campaign Workflow HeatMap]** page.
1. Set the **[!UICONTROL Min duration]** filter to 5 minutes.
1. Set the **[!UICONTROL Workflow type]** filter to **[!UICONTROL Marketing]**.
1. From the HeatMap grid, observe the following:

   ![HeatMap grid without the duration filter, with a peak of 50 workflows in the 10h row and few cells after 14h.](assets/wkf_monitoring_without.png)

    * Fifty long-lasting (more than 5 minutes) campaign workflows are running at 10am.
    * Most of them have a pending state (by default, the concurrency limit is set to 20).
    * The pending workflows need to be manually restarted every day.
    * Performance is low.

1. Instead of having fifty workflows starting at 10am, distribute the workflows' starting times evenly throughout the rest of the day.
1. Go back to the **[!UICONTROL Campaign Workflow HeatMap]** page and click the **[!UICONTROL Reload data]** button.
1. Now observe the following:

   ![HeatMap grid with the duration filter applied, showing a different distribution with the peak reduced to 18 workflows.](assets/wkf_monitoring_with.png)

    * Only eighteen long-lasting campaign workflows are still running at 10am.
    * No more workflows are in pending state (the concurrency limit is still set to 20).
    * Workflow starting times are evenly distributed throughout the day.
    * No more users are complaining about performance issues.
