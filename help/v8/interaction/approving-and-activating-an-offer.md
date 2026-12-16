---
product: campaign
title: Approving and activating an offer
description: Approving and activating an offer
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: managing-an-offer-catalog
exl-id: cf7649fe-f62a-4dfa-a19e-9c1ca545e3e3
TQID: 'https://experienceleague.adobe.com/f0zYxpc5-71Ci-4Q485v4rRdD1xHs6tKLkl7vrITMP0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
---
# Approving and activating an offer{#approving-and-activating-an-offer}

>[!BEGINSHADEBOX]

**On this page:** Learn how to approve offer content and eligibility, track approvals, and publish an offer so that you can have it duplicated into the live environment and delivered.

>[!ENDSHADEBOX]

Once the offer content is complete, you need to approve it for it to be duplicated into the live environment and delivered. Approval concerns the offer content and its eligibility.

The banner on the offer dashboard tells you whether the offer needs to go through the approval cycle or not. 

![Offer dashboard banner stating that the offer is pending approval, with the Approval button.](assets/offer_validate_001.png)

## Approving offer content {#approving-offer-content}

Approving offer content means selecting the representation(s) that you want to make available in the live environment.

The content of an offer has one representation per space. As each offer space has its own structure and its own rendering functions, the offer representation can vary.

You can choose to approve the offer content on certain available spaces and reject it on others.

>[!IMPORTANT]
>
>Once the content and eligibility of an offer are approved, the publication workflow (Offer notification) runs automatically and the offer is made live and available on all activated spaces.

To approve the offer content, apply the following steps:

1. Click the **[!UICONTROL Approval]** button and select **[!UICONTROL Approve content]** in the popup.

   ![Approval menu with Approve content selected, opening the Action on the offer dialog.](assets/offer_validate_002.png)

1. Using the drop-down list, select the representations you want to keep editing or those you want to publish to the live environment, then click **[!UICONTROL Content approval]**.

   ![Action on the offer dialog: choose Continue editing or Enable, add a comment, click Content approval.](assets/offer_validate_003.png)

   Once the offer content is approved, the information is updated on the offer dashboard table.

   ![Offer dashboard after approval: representation shows Enabled and the Approvals section shows Content approved.](assets/offer_validate_004.png)

   >[!NOTE]
   >
   >The **[!UICONTROL Content approved]** mention does not mean that all the offer representations have been enabled and approved. It indicates that the content approval process has been achieved, whether all offers have been enabled/approved or not.

## Approving offer eligibility {#approving-offer-eligibility}

Approving offer eligibility means accepting or rejecting offer weights and the eligibility rules also configured in the offer or inherited from the rules created in the parent category.

>[!IMPORTANT]
>
>Once the content and eligibility of an offer are approved, the publication workflow (Offer notification) runs automatically and the offer is made live and available on all activated spaces.

* The full list of rules can be viewed by clicking **[!UICONTROL Schedule and eligibility rules]**.

  ![Schedule and eligibility rules list with weights and date ranges, opened from the approval dialog.](assets/offer_validate_005.png)

* To change the eligibility rules, click **[!UICONTROL Reject]**, then click **[!UICONTROL Eligibility approval]**.

  ![Eligibility approval dialog with Reject selected, a comment, and the Eligibility approval button.](assets/offer_validate_007.png)

  The various statuses are updated on the offer dashboard.

  ![Dashboard after rejection: Eligibility approval was rejected banner, Submit eligibility button, Eligibility rejected.](assets/offer_validate_006.png)

* To accept the offer eligibility, click **[!UICONTROL Approve eligibility]**.

  ![Submit eligibility button opening the Action on the offer dialog with Approve and Reject options.](assets/offer_validate_008.png)

  Approve eligibility, add a comment if necessary, then click **[!UICONTROL Eligibility approval]**.

  ![Eligibility approval dialog with Approve selected, a comment entered, and the Eligibility approval button.](assets/offer_validate_009.png)

  The various statuses are updated on the offer dashboard.

  ![Dashboard showing the offer pending deployment to the live environment, with Eligibility approved and Content approved.](assets/offer_validate_010.png)

## Approval tracking {#approval-tracking}

Approval tracking is available on the offer dashboard. Click **[!UICONTROL Hide/display logs]** to access it.

![Offer dashboard with the approval logs displayed after clicking Hide/display logs, listing action, type and approver.](assets/offer_validate_012.png)

>[!NOTE]
>
>Tracking is also available in the **[!UICONTROL Audit]** tab of the offer, with details of reviewers' comments.

## Restart the approval {#restart-the-approval}

Once the approval has been launched, it can be re-launched. To do this, follow these instructions:

1. Click **[!UICONTROL Content approved]** on the offer dashboard.
1. In the **[!UICONTROL Edit]** window that appears, select the approval to restart, then click **[!UICONTROL Re-initialize approval to submit it again]**.
1. Confirm by clicking **[!UICONTROL Ok]**.

![Approvals journal in the Edit window with the Re-initialize approval to submit it again link.](assets/offer_validate_013.png)

## Publishing the offer {#publishing-the-offer}

Once the content and eligibility of an offer have both been approved, the offer is published by a workflow that automatically runs for each offer whose approval cycle has finished. The **[!UICONTROL Offer notification]** workflow also runs every hour in order to synchronize (if necessary) the spaces and categories contained in the offer catalog from the design environment to the live environment.

The dashboard of the offer available in the design environment contains information regarding publishing, including the name of the matching offer in the live environment.

![Design offer dashboard: deployment date banner, Offers online link with Published status, live representation Online.](assets/offer_golive_001.png)

To display the offer that is available in the live environment, click the offer label: the live offer has a dashboard that contains all its relevant information.

![Link to the live offer dashboard, which shows Online status, its environment and its schedule and eligibility rules.](assets/offer_golive_002.png)

## Disabling an offer {#disabling-an-offer}

Once the offer is approved, you can disable it.

To do this, go to the dashboard for an online offer or an offer waiting to go online, then click **[!UICONTROL Disable offer]**.

You can also directly disable a category by going to the **[!UICONTROL Eligibility]** tab and checking the **[!UICONTROL Enabled]** box.

>[!NOTE]
>
>When an offer is deleted in a design environment, it is automatically deactivated in the linked online environment. After a proposition retention period, the deactivated offers are deleted from the online environment.

![Offer dashboard pending deployment, with the Disable offer button used to deactivate the offer.](assets/offer_preview_deactivate.png)
