---
product: campaign
title: Workflow properties
description: Learn more about Campaign Workflow properties
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 7fef434e-f6bd-46a4-9ec2-0182f081c928
TQID: 'https://experienceleague.adobe.com/4OJbl-jgYuYYZAqTmx68o2YNP3VMPphMRhkFwIwL2qo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Workflow properties{#workflow-properties}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set Priority and low-activity scheduling in campaign workflows, log SQL queries in the journal, and configure error management so that you can notify supervisors with an email address in their profile when the status changes to Failed.

>[!ENDSHADEBOX]

## Execution tab {#execution-tab}

The **[!UICONTROL Execution]** tab of the **[!UICONTROL Properties]** window in a workflow is broken down into 3 sections:

![Execution tab with the Scheduler, Execution and Error management sections of the workflow properties.](assets/wf_execution_tab.png)

### Scheduler {#scheduler}

This section is only displayed in campaign workflows.

* **[!UICONTROL Priority]**

  The workflow engine processes the workflows to be executed based on the priority criterion defined in this field. For instance, all workflows with an **[!UICONTROL Average]** priority will be executed before those with a **[!UICONTROL Low]** priority. 

* **[!UICONTROL Schedule execution for a time of low activity]**

  This option postpones workflow start to a less busy period. Some workflows can be costly in terms of resources for the database engine. We recommend scheduling execution for a time of low activity (at night for instance). Low activity periods are defined in the **[!UICONTROL Processes on campaigns]** technical workflow.

### Execution {#execution}

* **[!UICONTROL Default affinity]**

  If your installation includes several workflow servers, use this field to choose the machine which the workflow will be executed on. If the value defined in this field doesn't exist on any server, the workflow will remain pending.

* **[!UICONTROL History in days]**

  The work tables of the database keep a history of executions (tasks, events, log). Here you can define the number of days to be archived for this workflow: the cleanup process will delete the oldest archives once a day. If the value in this field is zero, the archive will never be deleted.

* **[!UICONTROL Log SQL queries in the journal]**

  This functionality is reserved for advanced users. It concerns workflows that contain targeting activities (query, union, intersection, etc.). When this option is checked, the SQL queries sent to the database during workflow execution are displayed in Adobe Campaign: this means you can analyze them to optimize queries or diagnose issues.

  Queries are displayed in an **[!UICONTROL SQL logs]** tab which is added to the workflow (except campaign workflows) and to the **[!UICONTROL Properties]** activity when the option is enabled. The **[!UICONTROL Audit]** tab also includes SQL queries. 

  ![Workflow window with the SQL logs tab highlighted next to the Diagram and Audit tabs.](assets/wf_tab_log_sql.png)

* **[!UICONTROL Execute in the engine]**

  This option may only be used for de-bugging and never in production. When it is enabled, the workflow takes priority and all other workflows are stopped until this one is finished.

* **[!UICONTROL Enable watchdog supervisor to keep workflow running permanently]**

  This option forces workflows to automatically restart after an error occurs. When enabled, the restart will check every 30 seconds the status of the workflow and restart it when needed. To adjust the 30 seconds interval, you can create the `XtkWorkflow_WatchdogRestartTimerTimeout` technical option and use an integer data type to specify the desired delay.

  >[!NOTE]
  >
  >* This option is available starting v8.6.4.
  >
  >* This option is aimed at advanced users and should be enabled for **technical workflows** only.
  >
  >* This option is enabled by default for the centralized replication workflows available context of an [Enterprise (FFDA) deployment](../../v8/architecture/enterprise-deployment.md). [Learn more](../../v8/architecture/replication.md)

### Error management {#error-management}

* **[!UICONTROL Troubleshooting]**

  This field lets you define the actions to be taken if a workflow task has errors. There are two possible options:

    * **[!UICONTROL Stop the process]**: the workflow is automatically paused. the workflow status changes to **[!UICONTROL Failed]**. Once the issue is solved, restart the workflow using the **[!UICONTROL Start]** or **[!UICONTROL Restart]** buttons.
    * **[!UICONTROL Ignore]**: the status of the task that triggered the error changes to **[!UICONTROL Failed]**, but the workflow keeps the **[!UICONTROL Started]** status. This configuration is relevant for recurring tasks: if the branch includes a scheduler, it will start normally next time the workflow is executed.

* **[!UICONTROL Consecutive errors]**

  This field becomes available when the **[!UICONTROL Ignore]** value is selected in the **[!UICONTROL In case of errors]** field. You can specify the number of errors that can be ignored before the process is stopped. Once this number is reached, the workflow status changes to **[!UICONTROL Failed]**. If the value of this field is 0, the workflow will never be stopped regardless of the number of errors.

* **[!UICONTROL Template]**

  This field lets you select the notification template to be sent to the workflow supervisors when its status changes to **[!UICONTROL Failed]**.

  The concerned operators will be notified by email, if there is an email address in their profile. To define workflow supervisors, go to the **[!UICONTROL Supervisor(s)]** field of the properties (**[!UICONTROL General]** tab).

  ![General tab with the Supervisor(s) drop-down list open and Workflow supervisors highlighted.](assets/wf-properties_select-supervisors.png)

  The **[!UICONTROL Notification to a workflow supervisor]** default template includes a link for accessing the Adobe Campaign Client Console via the Web so that the recipient can work on the issue once they are logged on.

  To create a personalized template, go to **[!UICONTROL Administration>Campaign management>Technical deliveries and templates]**.
