---
product: campaign
title: Track a campaign
description: Learn how to track a campaign with Campaign Distributed Marketing
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 9904c1c6-c233-4aa2-a237-338ebde15661
TQID: https://experienceleague.adobe.com/v-ZkfPAMBCbVOb0FheuwmYILdV4uFjbGu6cv2uoKccc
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
# Track a campaign{#tracking-a-campaign}

>[!BEGINSHADEBOX]

**On this page:** Learn how to filter packages, edit packages, cancel a package, and reinitialize a package so that you can track campaign orders in the list of campaign packages.

>[!ENDSHADEBOX]

Central entity operators can track campaign orders in the list of campaign packages.

This lets them:

* [Filter packages](#filter-packages),
* [Edit packages](#edit-packages),
* [Cancel a package](#cancel-a-package),
* [Reinitialize a package](#reinitializing-a-package).

## Filter packages {#filter-packages}

From the **[!UICONTROL Campaigns]** tab, you can display the list of **[!UICONTROL Campaign packages]** which regroups all existing Distributed Marketing campaigns. You can filter this list so that it displays only campaigns that are either published, late, pending approval, etc. To do this, click the links in the upper section of this view, or use the **[!UICONTROL Filter list]** link and select the campaign package status to display.

![Campaign packages list with the status filter open: Being edited, Pending approval, Approved, Rejected, and more.](assets/mkg_dist_catalog_filter.png)

## Edit packages {#edit-packages}

The **[!UICONTROL Campaign packages]** page lets you view the summary of each package.

This summary shows the following information: label, type of campaign, as well as the name of the campaign from which it was created, and the folder.

Click the package name to edit it. You can also view orders by their local entities and by their status.

This information is also offered in the **[!UICONTROL Campaign orders]** view which lists all orders.

![Campaign orders list showing each order with its local entity, campaign and status (Available or Canceled).](assets/mkg_dist_catalog_op_command_details.png)

The central operator can edit the order. There are two ways of doing this:

1. The operator can click the order name to edit it: this displays the order details.

   ![Clicking an order in the Campaign orders list opens its dashboard with status, package, local entity and approvals.](assets/mkg_dist_catalog_op_command_edit1.png)

   The **[!UICONTROL Edit > General]** tab lets you view information entered by the local entity when it ordered the campaign.

   ![Order Edit tab, General: label, organizational entity, assigned operator, status and comment from the local entity.](assets/mkg_dist_catalog_op_command_edit1a.png)

1. The operator can click the campaign package label to edit it and change certain settings.

   ![Opening a package from the list, then one of its campaign orders, each showing its dashboard.](assets/mkg_dist_catalog_op_command_edit2.png)

## Cancel a package {#cancel-a-package}

The central entity can cancel a campaign package at any time.

Click **[!UICONTROL Cancel]** in the campaign package **[!UICONTROL Dashboard]**.

![Cancel the package button on the package Dashboard opens the Action on package dialog with a Comment field.](assets/mkg_dist_cancel_op_from_dashboard.png)

The **[!UICONTROL Comment]** field lets you justify the cancellation.

For **local campaigns**, canceling a package removes it from the list of available marketing campaigns.

For **collaborative campaigns**, canceling a package triggers numerous actions:

1. Any orders related to this package are canceled,

   ![Canceled package dashboard listing its campaign orders, each with the Canceled status.](assets/mkg_dist_mutual_op_cancelled.png)

1. The reference campaign is canceled and all active processes (workflows, deliveries) are stopped,

   ![Canceled reference campaign dashboard with its email and SMS deliveries shown as Stopped.](assets/mkg_dist_mutual_op_cancelled1.png)

1. A notification is sent to all local entities concerned.

   ![Cancellation of package email notifying a local entity that the campaign was canceled centrally.](assets/mkg_dist_mutual_op_cancelled2.png)

Canceled packages can still be accessed and reinitialized by the central entity (see below) if necessary. They will only be offered to local entities again once they have been approved and started. The package reinitialization process is shown below.

## Reinitialize a package {#reinitializing-a-package}

Campaign packages which have already been published can be reinitialized, modified and made available to local entities.

1. Select the package concerned.
1. Click the **[!UICONTROL Reinitialize the package to reuse it]** link and click **[!UICONTROL OK]**.

   ![Reinitialize the package confirmation dialog: status becomes Being edited, with the OK button.](assets/mkg_dist_mutual_op_reinit.png)

1. Click the **[!UICONTROL Save]** button to approve package re-initialization.

   ![Canceled package dashboard with the Save button highlighted to approve the reinitialization.](assets/mkg_dist_mutual_op_reinit2.png)

1. The package status changes to **[!UICONTROL Being edited]**. Modify, approve and publish it again to restore it to the list of campaign package.

>[!NOTE]
>
>You can also reinitialize canceled campaign packages.
