---
product: campaign
title: Publish the campaign package
description: Publish the campaign package
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 2cd1981d-f192-41dc-b2f2-4fcd60493079
TQID: https://experienceleague.adobe.com/cikc1fFIGeRzZ-mas4mqGqMsuMCSDOHhBT2g4tf8fZw
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Publish the campaign package{#publishing-the-campaign-package}

>[!BEGINSHADEBOX]

**On this page:** Learn how to assign a reviewer, add other reviewers, set the approval timeline with reminders, and approve via the Client Console so that you can publish campaigns you wish to offer to local entities.

>[!ENDSHADEBOX]

Central entity operators publish campaigns they wish to offer to local entities in the **[!UICONTROL list of campaign packages]**.

Before they can be published in the campaign package list, the campaign packages have to be approved by the central entity. To do this, you can specify a reviewer or group of reviewers via the **[!UICONTROL Approval parameters]** link in the campaign package.

## Assign a reviewer {#assigning-a-reviewer}

To select the reviewer, click the **[!UICONTROL Approval parameters]** link from the campaign package and choose the relevant reviewer from the drop-down list.

![Approval parameters dialog of a campaign package with the Reviewer field set to a central management group.](assets/s_advuser_mkg_dist_define_valid.png)

You may then begin the approval process by clicking **[!UICONTROL Submit for approval]**. 

![Campaign package dashboard showing the submitted-for-approval message and the Approve the package button.](assets/s_advuser_mkg_dist_valid_process.png)

A notification message is then sent to the reviewer to confirm the availability of this campaign package. The message contains a link to accept or reject the approval via web access.

![Approval email with the Accept or reject link opening the Action on package page with Accept and Reject options.](assets/s_advuser_mkg_dist_valid_process1.png)

>[!NOTE]
>
>At the organizational entity level, you may also specify reviewers to approve orders. For more on this, refer to [Organizational entities](about-distributed-marketing.md#organizational-entities).

## Add other reviewers {#adding-other-reviewers}

You can add other reviewers from the **[!UICONTROL Edit...]** link, found in the campaign package's **[!UICONTROL Approval parameters...]** tab. 

![Edit link in Approval parameters opening the Edit reviewers window with Additional reviewers and Approval schedule.](assets/s_advuser_mkg_dist_select_op_valid.png)

## Approval timeline {#approval-periods}

By default, reviewers are given three days from the submission date to process the approval.

Within the edit reviewers window, you can also set reminders to send one or multiple messages if a campaign package has not been approved. To do this, click the **[!UICONTROL Add reminder]** link, then the **[!UICONTROL Add]** button.

Reminders can be sent out either on a given date and/or **x** days after the submission date. The type of reminder can be configured in the first column of the table of reminders. In the example below, the reviewers will receive a reminder message on the on the 01/11/2023, i.e. two days before the date selected in the **[!UICONTROL Date]** column, and a second reminder one day before the end of the approval period, i.e. two days after the submission for approval date.

![Edit reviewers window with a 3d approval delay and two reminders: Delay from approval deadline and Given date.](assets/s_advuser_mkg_dist_reminder_planning.png)

Once it is defined and the package has been submitted for approval, the execution schedule is displayed in the **[!UICONTROL Audit]** tab. It shows the processing deadline calculated based on previous configuration, as well as the dates of all configured reminders.

## Approve via the Client Console {#approving-via-the-adobe-campaign-console}

If no reviewer has been specified or if none of the notified operators have approved the package, the **[!UICONTROL Approve the package]** button lets you proceed directly to the approval from the campaign package **[!UICONTROL Dashboard]** or from the packages overview.

![Approve the package button opening the Action on package dialog with Accept or Reject options and a Comment field.](assets/s_advuser_mkg_dist_valid_button.png)

After approval, the campaign is published, added to the list and, as soon as its availability date is reached, local entities may use it. If the local entities were specified when creating the campaign, a message is sent to the operators in the notification group to let them know that the campaign is available. If no entity was specified beforehand, the campaign is available to all local entities, by default. For more on this, refer to [Organizational entities](about-distributed-marketing.md#organizational-entities).
