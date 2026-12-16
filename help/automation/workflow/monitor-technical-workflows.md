---
product: campaign
title: Monitor technical workflows
description: Monitor technical workflows
feature: Workflows
role: Admin
version: Campaign v8, Campaign Classic v7
exl-id: 8524d916-8af7-4641-b047-9c348f1017fd
TQID: 'https://experienceleague.adobe.com/xGSqzmm1kxKvSViuqdN0a-AwIuDxnNjWBHwH1bwAXtU'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Monitor technical workflows {#monitoring-technical-workflows}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use the instance monitoring dashboard, check technical workflows, set up workflow supervision, and plan and automate monitoring so that you can improve efficiency and reduce resources overhead.

>[!ENDSHADEBOX]

Technical workflows need to be monitored, and actions need to be taken when they fail.

## Instance monitoring dashboard {#instance-monitoring-dashboard}

The instance monitoring dashboard can be accessed via the **[!UICONTROL Monitoring]** tab.

![Instance monitoring dashboard with the processes list, failed workflows and deliveries, and system indicators links](assets/monitoring_technical_workflows1.png)

Under System Indicators and core files, check that no indicators are highlighted in red. If this is the case and some are, you should:

* Check that the necessary processes are always running,
* Check that none of the process are too old,
* Check that the different processes' log files do not contain alarming and recurring errors.

## Technical workflows {#technical-workflows}

Technical workflows are available from **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]**.

Depending on the technical workflow, follow the steps detailed below to ensure that everything is working as expected.

To better understand what each technical workflow is supposed to do, refer to this [section](technical-workflows.md).

For **[!UICONTROL Database Cleanup workflow ('cleanup')]**:

Check the journal to verify that the elapsed time is relatively constant over time and does not interfere with other workflows.

For **[!UICONTROL Tracking workflow ('tracking')]**:

Check that the Tracking workflow runs as scheduled (every hour by default), and that the journal does not highlight recurrent errors. For more on this, refer to this [section](delivery.md).

For **[!UICONTROL Deliverability update ('deliverabilityUpdate')]**:

1. Check that the **[!UICONTROL Deliverability update]** workflow runs and finishes successfully every day.
1. Verify in the journal that rules are being updated regularly.

For **[!UICONTROL Campaign process ('operationMgt', 'deliveryMgt', ...)]**:

1. Look at all the workflows located under the **[!UICONTROL Campaign process]** folder. For more on this, refer to this [page](technical-workflows.md).
1. Check that the workflows runs as scheduled and that the journal does not highlight recurrent errors.

## Workflow supervision {#workflow-supervision}

The **[!UICONTROL Workflow supervisors]** group should contain operators that need to be kept informed of failures and who can take action in time.

![Workflow properties General tab with Workflow supervisors selected in the Supervisor(s) field](assets/monitoring_technical_workflows3.png)

An alert should be generated and sent to the correct group in case of problem.

Make sure that each operator has a valid email address.

Any workflow that should be running in order to keep the platform working, such as daily data imports, should be declared as "Production" (checkbox) and appear in bold.

## Workflow maintenance list {#workflow-maintenance-list}

All custom technical workflows should be documented in a worksheet that contains:

* Workflow's name and location.
* Purpose.
* Scheduling and dependencies.
* Operator in charge of monitoring.
* Instructions about what to do in case of error.

![Maintenance worksheet listing each workflow frequency, start, duration, folder, name, criticity and dependencies](assets/monitoring_technical_workflows4.png)

## Planning and automation of monitoring {#planning-and-automation-of-monitoring}

Planning workflow monitoring improves its efficiency. Some tasks need to happen daily while other tasks can be done weekly or monthly.

Setting workflows in folders named by recurrence and sorted by execution schedule improves efficiency of monitoring.

Automation of monitoring reduces resources overhead and ensures that tasks are scheduled at the appropriate frequency.

You can build a monitoring workflow to send an email whenever certain tasks fail or when a critical table becomes too large.

You can create a view so that all workflows across a functional area or system wide can be monitored.

You can also use the Adobe Campaign job or report functionality to build documentation on demand, which is always up to date.
