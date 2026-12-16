---
product: campaign
title: 'Use case: displaying report on answers to an online survey'
description: 'Use case: displaying report on answers to an online survey'
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 6be12518-86d1-4a13-bbc2-b2ec5141b505
TQID: 'https://experienceleague.adobe.com/8JCloZIvg2WQsoFoEq6zYnDcrUOSBXCXlrkF2hY0xhc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
---
# Use case: display a report on answers to an online survey{#use-case-displaying-report-on-answers-to-an-online-survey}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create a workflow that collects survey answers in a list, build a cube from the list, and create a report with a pivot table so that you can view the breakdown of answers.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Surveys are not available for [Campaign FFDA deployments](../../architecture/enterprise-deployment.md).

 

Answers to Adobe Campaign surveys can be collected and analyzed using dedicated reports.

In the following example, we want to collect answers to an online survey and display them in a pivot table.

Apply the following steps:

1. Creating a workflow to recover answers to the survey and store them in a list.
1. Creating a cube using the data in the list.
1. Creating a report with the pivot table and viewing the breakdown of answers.

Before starting on this use case, you need to have access to a survey and a set of answers that you can analyze.

>[!NOTE]
>
>This use case may only be implemented if you have acquired the **Survey Manager** option. Please check your license agreement.

## Step 1 - Creating the data collection and storage workflow {#step-1---creating-the-data-collection-and-storage-workflow}

To collect the answers to the survey, apply the following steps:

1. Create a workflow and place an **[!UICONTROL Answers to a survey]** activity. For more on using this activity, refer to [Using the collected data](publish-track-and-use-collected-data.md#using-the-collected-data).
1. Edit the activity and select the survey whose answers you want to analyze.
1. Enable the **[!UICONTROL Select all the answer data]** option to collect all the information.

   ![Survey responses activity in the Online Survey workflow with a survey selected and Select all answer data enabled.](assets/reporting_usecase_1_01.png)

1. Select the columns to extract (in this case, select all archived fields). These are the fields that contain the answers.

   ![Select extra columns dialog for choosing the archived fields to add to the output columns.](assets/reporting_usecase_1_02.png)

1. Once the answer collection box is configured, position a **[!UICONTROL List update]** type activity to save the data.

   ![Workflow with a Survey responses activity linked by a Result transition to a List update activity.](assets/reporting_usecase_1_04.png)

   In this activity, specify the list to be updated and un-check the **[!UICONTROL Purge and re-use the list if it exists (otherwise add to the list)]** option: answers are added to the existing table. This option will enable you to reference the list in a cube. The schema linked to the list will not be re-generated for each update, which guarantees the integrity of the cube that uses this list.

   ![List update dialog with the Purge and re-use the list if it exists option cleared so answers are added to the list.](assets/reporting_usecase_1_03.png)

1. Start the workflow to confirm its configuration.

   ![Online Survey workflow diagram with Survey responses connected to List update, ready to start.](assets/reporting_usecase_1_05.png)

   The specified list is created and includes the schema of the answers to the survey.

1. Add a scheduler to automate the daily collection of answers and the list update.

   The **[!UICONTROL List update]** and **[!UICONTROL Scheduler]** activities are detailed in .

## Step 2 - Creating the cube, its measures and its indicators {#step-2---creating-the-cube--its-measures-and-its-indicators}

You may then create the cube and configure its measures: they will be used to create the indicators that will be shown in the report. For more on creating and configuring cubes, refer to [Get started with cubes](../../reporting/gs-cubes.md).

In this example, the cube is based on the data in the list fed by the workflow created previously.

![Cube dialog Answers Online Survey with Use a list selected and the WEB REP list as fact list.](assets/reporting_usecase_2_01.png)

Define the dimensions and the measures to be displayed in the report. Here, we want to display the contract date and the country of the respondent.

![Cube Dimensions tab with Country and Dept, and Measures tab with Answered, 2016 contract and 2017 contract.](assets/reporting_usecase_2_02.png)

The **[!UICONTROL Preview]** tab lets you control the rendering of the report.

## Step 3 - Creating the report and configuring the data layout within the table {#step-3---creating-the-report-and-configuring-the-data-layout-within-the-table}

You may then create a report based on this cube and process the data and information.

![Creating a new report page with the Answers Online Survey cube template selected and the Create button.](assets/reporting_usecase_3_01.png)

Adapt the information to display based on your needs.

![Online Survey report table of 2016 and 2017 contract counts by country, with the Country dimension in the rows.](assets/reporting_usecase_3_02.png)
