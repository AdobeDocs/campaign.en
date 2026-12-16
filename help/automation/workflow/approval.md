---
product: campaign
title: Approval
description: Approval
feature: Workflows, Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9e57d21c-ce16-448d-97f1-8c6844acb37b
TQID: 'https://experienceleague.adobe.com/wmqV-ZCTwYaGQHTxIZ3iZpv9cTR4TrGDtXuV-YfF1Io'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Approval{#approval}

>[!BEGINSHADEBOX]

**On this page:** Learn how to assign an Approval task to operators, customize the message they receive, and define the possible answers so that you can let the workflow perform other tasks while waiting for a reply.

>[!ENDSHADEBOX]

An **Approval** task requires the participation of an operator. The operator is assigned a task and can respond by email, using the Web page linked in the email message, or via the console.

## Task assignment {#task-assignment}

By default, approval is assigned to a group of operators. This group represents a role, e.g. 'Newsletter content group' or 'Newsletter targeting group'. Each operator in the group can answer, but only the first reply is taken into account (except in the event of multiple approvals).

If necessary, you can assign the approval task to a single operator or a set of operators defined by a filter.

* To select a single operator, select the **[!UICONTROL Operator]** value in the **[!UICONTROL Assignment type]** field and select the relevant operator in the drop-down list of the **[!UICONTROL Assignee]** field.

  ![Approval activity with the Assignment type list open and Operator highlighted](assets/s_advuser_validation_box_assign.png)

  >[!CAUTION]
  >
  >Only the chosen operator will be authorized to approve the task.

* You can define a query for filtering approving operators. To do this, select the **[!UICONTROL Filter]** value in the **[!UICONTROL Assignment type]** field and click the **[!UICONTROL Advanced parameters...]** link to define filtering conditions, as shown in the following example:

  ![Approval activity set to Filter, with Advanced parameters filtering conditions where Department equals a value](assets/s_advuser_validation_box_filter.png)

In the event of single approval, the transition corresponding to the choice of operator is activated and the task is finished: the other operators cannot reply.

In the event of multiple approvals, transitions corresponding to the choice of each operator are enabled. The task is finished when all operators of the group have replied, or when the task has expired.

This activity does not block processing, and the workflow can perform other tasks while waiting for a reply.

An operator can approve the tasks assigned to that operator from the Client Console. An operator with administrator rights can view and delete the tasks assigned to any operator, but cannot reply to them.

Modifying the title or message body of the activity does not affect the current tasks, but, on the other hand, modifying the possible choices directly affects the current tasks, which automatically inherit the new list of choices.

**Approval** type tasks are accessible from the **[!UICONTROL Administration > Production > Objects created automatically > Approvals pending]** node: operators can access the approval form directly via this view.

![Approvals pending list with the Task approval window showing the message, Choice Yes or No and Approve button](assets/s_advuser_validation_from_console.png)

## Properties {#properties}

Customization variables can be used in the message sent to reviewers. They can be inserted into the message title or body.

![Approval activity with a personalization menu used to insert activity and event variables into the Title field](assets/edit_validation.png)

This **[!UICONTROL Title]** field contains the title of the message: This is the subject of the email message sent. The title, as well as the message body, are JavaScript templates and can therefore contain values calculated according to the context of the workflow.

The lower section of the editor lets you define the list of possible answers. There is a transition corresponding to each answer. The name is the internal identifier, and the label is the text that will be displayed in the list of choices.

Click the **[!UICONTROL Advanced parameters...]** link to select the delivery template to be used to notify operators. The default template (internal name 'notifyAssignee') takes the title and message, and adds a link to the web page used to answer.

This template can be modified to personalize message layout, but it is preferable to make a copy. The targeting mechanism (external file, target mapping) must not be modified because it is required for notifications to operate correctly.

An approval example is shown in [Defining approvals](define-approvals.md).

## Output parameters {#output-parameters}

* **[!UICONTROL response]**

  Comment related to the response

* **[!UICONTROL responseOperator]**

  Identifier of the operator who responded. This field is a numerical value, but a **[!UICONTROL String]** field.
