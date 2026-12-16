---
product: campaign
title: Filter duplicated recipients
description: Learn how to filter duplicated recipients
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: cfa1f45c-e1ac-4055-996c-6e8d041889bb
TQID: 'https://experienceleague.adobe.com/jwnm0saAGOFD4FjCniKHBm6xDd8H2QggSy3UvrMAb-E'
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
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Filter duplicated recipients {#filtering-duplicated-recipients}

>[!BEGINSHADEBOX]

**On this page:** Learn how to build a query on the delivery log with exist such as conditions for each delivery so that you can filter recipients who appear twice or more in a delivery and recover duplicated profiles.

>[!ENDSHADEBOX]

In this example, we want to filter recipients who appear twice or more in a delivery in order to recover duplicated profiles.

To create this example, apply the following steps:

1. Drag and drop a **[!UICONTROL Query]** activity in a workflow and open the activity.
1. Click **[!UICONTROL Edit query]** and set the target and filtering dimensions to **[!UICONTROL Recipients]**.

   ![Targeting and filtering dimension step of the Query activity with Recipients selected, Filtering conditions highlighted.](assets/query_recipients_1.png)

1. Define the following filter condition to target recipient who exist in the delivery log. Choose **Recipient delivery log (broadlog)** in the **Expression** column, choose **exist such as** in the **Operator** column.

   ![Filter step with the condition Recipient delivery logs (broadLog) and the operator exist such as.](assets/query_recipients_2.png)

1. Define the following filter condition to target your delivery. Choose **[!UICONTROL Internal name]** in the Expression column and **[!UICONTROL equal to]** in the Operator column. 
1. In the value column, add the internal name of the targeted delivery.

   ![Filter condition on Internal name of the delivery, equal to the value summer_delivery_sales, under exist such as.](assets/query_recipients_3.png)

1. With an **[!UICONTROL AND]** operator, repeat the same operations to target other deliveries.

   ![Two exist such as conditions joined by And, targeting summer_delivery_sales and summer_delivery_new_collection.](assets/query_recipients_4.png)

Your outbound transition contains the duplicate recipients targeted in the deliveries.
