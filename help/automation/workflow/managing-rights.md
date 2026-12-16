---
product: campaign
title: Manage workflow permissions
description: Learn how to manage workflow permissions
feature: Workflows, Permissions
role: Admin
version: Campaign v8, Campaign Classic v7
exl-id: 3cb8aeec-e758-4b71-adef-67942cf9ded7
TQID: 'https://experienceleague.adobe.com/xZwqhzyDbDM309Q-WNpYoD-BvWiJmaTVHsmf50ywAJk'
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
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Manage workflow permissions{#managing-rights}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use the workflow operator groups and the WORKFLOW named right to create, start and stop workflows, and set an execution account so that you can map authorizations irrespective of the operator starting the execution.

>[!ENDSHADEBOX]

If they are not Administrators, Adobe Campaign operators need access rights for creating, executing or modifying workflows.

Generally speaking, operators acting on workflows need to access the files containing the data used during the various activities (recipients, recipient list, subscriptions, deliveries, etc.), and possibly their sub-files.

They must also be mapped to the named rights that coincide with the actions performed by workflows which they will affect (recipient import, file access, fusion, SQL script execution, etc.).

For more on managing operators and permissions, refer to [Get started with permissions in Campaign v8](../../v8/start/gs-permissions.md).

## Operator groups {#operator-groups-wf}

The following operator groups are associated to the workflow:

* The **[!UICONTROL Workflow execution]** group lets you control the execution and approval of targeting workflows: the WORKFLOW named right is mapped to this group's operators. It is required for all actions on workflows, in addition to access rights to the data files. By default, the **[!UICONTROL Workflow execution]** group has read-only access to standard targeting workflow files and workflow templates. Operators in this group also have read and write access to the pending approvals file.
* The **[!UICONTROL Workflow supervisors]** group lets operators manage workflow approvals.
* The **[!UICONTROL Operation Managers]** group to access campaign workflows.

## Named rights {#named-rights}

Only the WORKFLOW named right is specific to workflows: it lets you create, start and stop workflows. Reading rights on the workflow file are required for the named right to be applicable. For targeting workflows, the reading right on the **[!UICONTROL Profiles and Targets]** file is necessary.

## Workflow execution account {#workflow-execution-account}

You can configure the execution account to be used at the workflow template level. The execution account lets you map authorizations to the workflow directly, irrespective of the Adobe Campaign operator starting the execution. By default, every workflow is executed with the rights of the operator who started it.

To map an execution account to a workflow, go to the list of workflow templates and right-click on the template linked to the workflow. Choose **[!UICONTROL Action > Change execution account...]** then select the account to be used.
