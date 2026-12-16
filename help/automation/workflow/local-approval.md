---
product: campaign
title: Local approval
description: Local approval
feature: Workflows, Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 172b6827-ddfc-4c6e-87c9-eb49e73ab3ab
TQID: 'https://experienceleague.adobe.com/wVcQzhDcvinh3rooWklkMsf-KQvWepqYcgcgrHlbdXg'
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
# Local approval{#local-approval}

>[!BEGINSHADEBOX]

**On this page:** Learn how to configure the Local approval activity for target approval notifications and delivery feedback reports, and approve a workflow delivery, so that you can set up a recipient approval process before the delivery is sent.

>[!ENDSHADEBOX]

When integrated into a targeting workflow, the **[!UICONTROL Local approval]** activity lets you set up a recipient approval process before the delivery is sent. 

![Local approval activity with Target approval notification action, approval management and Generate complement option.](assets/local_validation_0.png)

>[!CAUTION]
>
>To use this activity, you need to have purchased the Distributed Marketing module, which is a Campaign option. Please check your license agreement.

For an example of the **[!UICONTROL Local approval]** activity with a distribution template, refer to [Using the local approval activity](local-approval-activity.md).

Start by entering a label for the activity and the **[!UICONTROL Action to execute]** field:

![Local approval activity label and Action to perform: Target approval notification or Delivery feedback report.](assets/local_validation_1.png)

* Select the **[!UICONTROL Target approval notification]** option to send a notification email to local supervisors before the delivery, asking them to approve the recipients assigned to them.

* **Incremental query**: lets you perform a query and plan its execution. Refer to the [Incremental query](incremental-query.md) section. 

  ![Local validation web page with a Delivery feedback list of recipients by gender and their status: sent, opened, clicked](assets/local_validation_intro_3.png)

## Target approval notification {#target-approval-notification}

In this case, the **[!UICONTROL Local approval]** activity is placed between upstream targeting and the delivery: 

![Workflow with the Local validation activity placed between Query 1 and Delivery.](assets/local_validation_2.png)

The fields to be entered in case of a notification for target approval are:

![Local approval fields for a target approval notification: distribution context, approval type, template, reminder.](assets/local_validation_3.png)

* **[!UICONTROL Distribution context]**: select the **[!UICONTROL Specified in the transition]** option if you are using a **[!UICONTROL Split]** type activity to limit the targeted population. In this case, the distribution template is entered in the split activity. If you are not limiting the targeted population, select the **[!UICONTROL Explicit]** option here and enter the distribution template in the **[!UICONTROL Data distribution]** field.

  For more on creating a data distribution template, refer to [Limiting the number of subset records per data distribution](split.md#limit-the-number-of-subset-records-per-data-distribution).

* **[!UICONTROL Approval management]**

    * Select the delivery template and the subject that will be used for the email notification. A default template is available: **[!UICONTROL Local approval notification]**. You can also add a description that will appear above the recipient lists in the approval and feedback notifications.
    * Specify the **[!UICONTROL Approval type]** that corresponds to the approval deadline (date or deadline from the start of the approval). On this date, the workflow starts again and the recipients who have not been approved are not taken into account in the targeting. Once the notifications have been sent, the activity is queued so that the local supervisors can approve their contacts.

      >[!NOTE]
      >
      >By default, when the approval process is started, the activity is pended for three days.

      You can also add one or more reminders to inform local supervisors that the deadline is approaching. To do this, click the **[!UICONTROL Add a reminder]** link.

* **[!UICONTROL Complementary set]**: the **[!UICONTROL Generate complement]** option lets you generate a second set that includes all non-approved targets.

  >[!NOTE]
  >
  >This option is disabled by default.

## Delivery feedback report {#delivery-feedback-report}

In this case, the **[!UICONTROL Local approval]** activity is placed after the delivery: 

![Workflow with a Wait and a Local validation 2 activity placed after the Delivery activity.](assets/local_validation_4.png)

In case of a delivery feedback report, the following fields must be entered:

![Local approval set to Delivery feedback report, with the Specified in the transition delivery option and the template.](assets/local_validation_workflow_4.png)

* Select the **[!UICONTROL Specified in the transition]** option if the delivery was entered during a previous activity. Select **[!UICONTROL Explicit]** to specify the delivery in the local approval activity.
* Select the delivery template and the object of the notification email. There is a default template: **[!UICONTROL Local approval notification]**.

## Example: Approving a workflow delivery {#example--approving-a-workflow-delivery}

This example shows how to set up an approval process for a workflow delivery. For more information about creating delivery workflows, refer to the [Example: delivery workflow](delivery.md#example--delivery-workflow) section.

An operator can approve a delivery in one of two ways: using the Web page linked in the email message, or via the Client Console.

* Web approval

  The email sent to operators of the Administrator group lets you approve the delivery target. The message uses the defined text and the JavaScript expression is replaced by the calculated value (in this case, '574')

  To approve the delivery, click the relevant link and log on to the Adobe Campaign Client Console.

  ![Approval request email asking whether to approve the 574 recipients, with a Click here to reply link.](assets/new-workflow-valid-webaccess.png)

  Make a choice and click the **[!UICONTROL Submit]** button.

  ![Approval web page with a Remarks field, the Yes and No choice and the Submit button.](assets/new-workflow-valid-webaccess-confirm.png)

* Approval via the Client Console

  In the tree structure, the **[!UICONTROL Administration > Production > Objects created automatically > Approvals pending]** node contains the list of tasks to be approved by the operator currently connected. The list should display one line. Double-click this line to respond. The following window is displayed:

![Approvals pending node in the Client Console and the Task approval window with Yes selected and the Approve button.](assets/new-workflow-7.png)

Select **Yes**, then click **[!UICONTROL Approve]**. A message will inform you that the response has been recorded.

Go back to the workflow screen: After ten seconds or so, the diagram is displayed as follows:

![Workflow diagram after approval: Delivery, Approval, Delivery control and End, with the Yes branch followed.](assets/new-workflow-8.png)

The workflow has executed the **[!UICONTROL Delivery control]** task, which in this case means starting the delivery previously created. The workflow has finished without errors.
