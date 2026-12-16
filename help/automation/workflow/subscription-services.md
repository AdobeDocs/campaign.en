---
product: campaign
title: Subscription Services
description: Learn more about the Subscription Services workflow activity
feature: Workflows, Targeting Activity, Subscription Services Activity
version: Campaign v8, Campaign Classic v7
exl-id: 919630ed-b39f-40e5-b893-f3a203713b15
TQID: 'https://experienceleague.adobe.com/JT5ZcURy2sxP9UclzGhhwJgaSpcv3Exi2X6FRUmCNc0'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
  - id: 2454f09c-f028-5647-8fef-1e986ec2d4e5
    internal-label: Subscription Services Activity
---
# Subscription Services{#subscription-services}

>[!BEGINSHADEBOX]

**On this page:** Learn how to configure the Subscription Services activity, select the Subscription or Unsubscription action, and send a confirmation message so that you can notify recipients that they are subscribed to or unsubscribed from a service.

>[!ENDSHADEBOX]

A **Subscription services**-type activity lets you create or delete a subscription to an information service for the population specified in the transition.

To configure it, edit the activity and enter its label, then select the action to be executed (Subscription or Unsubscription) and the service concerned, as in the following example:

![Subscription Services activity with Registration or Unsubscription, confirmation message option and service list](assets/edit_service_inscription.png)

1. Enter the activity's label.
1. Select **[!UICONTROL Generate an outbound transition]** if you wish to create a transition at the end of the execution.

   Generally, a target's subscription to an information service marks the end of the targeting workflow, which is why the option is not activated by default.

1. Click **[!UICONTROL Subscription]** or **[!UICONTROL Unsubscription]** if you wish to subscribe or unsubscribe the specified population to or from the selected information service.
1. Select **[!UICONTROL Send a confirmation message]** to notify recipients that they are subscribed to or unsubscribed from a service.

   The content of this message is specified in a delivery template related to the information service.

## Example: Subscribe a list of recipients to a newsletter {#example--subscribe-a-list-of-recipients-to-a-newsletter}

In a single operation the following workflow aims to make a list of recipients eligible for a newsletter, aimed at working people living in Paris, in order to get them to subscribe.

To do this, you must also exclude recipients that have already subscribed.

>[!CAUTION]
>
>Before manually subscribing recipients to a service, verify that these recipients accept to receive communications from you.

![Three queries feed an Intersection, then a List update and a Subscription Services activity](assets/subscription_services_example.png)

1. Add the following three queries:

    * One targeting recipients aged 18 to 60 years old.
    * A second targeting recipients living in Paris.
    * A third targeting recipients that are not currently subscribed to the newsletter.

1. Add an intersection activity to cross reference the different results.
1. If you like, insert a list update to keep the list of latest subscribers up-to-date.
1. Insert a subscription services activity, then double click this to configure it.
1. Enter the activity label and select **[!UICONTROL Subscription]**.

   If you like, you can inform recipients of their newsletter subscription by checking the **[!UICONTROL Send a confirmation message]** box.

1. Select the folder the newsletter is in then select the newsletter from the list that appears.
1. Leave the **[!UICONTROL Generate outbound transition]** unchecked so that this activity will mark the end of the workflow, then click **[!UICONTROL Ok]**.

During workflow execution, the recipients that correspond to all three queries are added to the list and subscribed to the newsletter.

You can check that the subscription was successful by going to the **[!UICONTROL Subscription]** tab for your recipients.

## Input parameters {#input-parameters}

* tableName
* schema

Each inbound event must specify a target defined by these parameters.
