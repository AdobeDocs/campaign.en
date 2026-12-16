---
product: campaign
title: Send personalized alerts to operators
description: Learn how to send personalized alerts to operators
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 41a009f6-d1e9-40c9-8494-3bbb4bd3d134
TQID: 'https://experienceleague.adobe.com/dNaZR5YIugp9CIju-jKPHqztQu75IurMvxJtbTILOTY'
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
---
# Send personalized alerts to operators{#sending-personalized-alerts-to-operators}

>[!BEGINSHADEBOX]

**On this page:** Learn how to save the query population to an instance variable, test the population count, and set up the Alert activity so that you can send an operator the names of profiles who opened a newsletter but did not click.

>[!ENDSHADEBOX]

In this example, we want to send an alert to an operator that will contain the name of profiles who opened a newsletter but did not click the link it contains.

The profiles' first and last name fields are linked to the **[!UICONTROL Recipients]** targeting dimension, whereas the **[!UICONTROL Alert]** activity is linked to the **[!UICONTROL Operator]** targeting dimension. As a result, there is no field available between the two targeting dimensions to perform a reconciliation and retrieve the first and last name fields, and display them in the Alert activity.

The process is to build a workflow as below:

1. Use a **[!UICONTROL Query]** activity to target data.
1. Add a **[!UICONTROL JavaScript code]** activity into the workflow to save the population form the query to the instance variable.
1. Use a **[!UICONTROL Test]** activity to check the population count.
1. Use an **[!UICONTROL Alert]** activity to send an alert to an operator, depending on the **[!UICONTROL Test]** activity result.

![Workflow with a query, JavaScript code and Test activity; the True branch leads to an Alert activity, False to End 2.](assets/uc_operator_1.png)

## Saving the population to the instance variable {#saving-the-population-to-the-instance-variable}

Add the code below into the **[!UICONTROL JavaScript code]** activity.

```
var query = xtk.queryDef.create(  
    <queryDef schema="temp:query" operation="select">  
      <select>  
       <node expr="[target/recipient.@firstName]"/>  
       <node expr="[target/recipient.@lastName]"/>  
      </select>  
     </queryDef>  
  );  
  var items = query.ExecuteQuery();
```

Make sure that the Javascript code corresponds to your workflow information:

* The **[!UICONTROL queryDef schema]** tag should corresponds to the name of the targeting dimension used in the query activity.
* The **[!UICONTROL node expr]** tag should correspond to the name of the fields you want to retrieve.

![JavaScript code script with the queryDef schema temp:query and the target firstName and lastName nodes highlighted.](assets/uc_operator_3.png)

To retrieve these information, follow the steps below:

1. Right-click the outbound transition from the **[!UICONTROL Query]** activity, then select **[!UICONTROL Display the target]**.

   ![Right-click menu on the outbound transition of the Query activity with Display the target selected.](assets/uc_operator_4.png)

1. Right-click the list, then select **[!UICONTROL Configure list]**.

   ![Records of the target list with the right-click menu open and Configure list selected.](assets/uc_operator_5.png)

1. The query targeting dimension and fields names display in the list.

   ![Configure list Columns tab showing the query temp:query root element highlighted and its targeting dimension fields.](assets/uc_operator_6.png)

## Testing the population count {#testing-the-population-count}

Add the code below into the **[!UICONTROL Test]** activity to check if the targeted population contains at least 1 profile.

```
var.recCount>0
```

![Test activity with a True conditional fork using the condition vars.recCount>0 and a default False branch.](assets/uc_operator_7.png)

## Setting up the alert {#setting-up-the-alert}

Now that the population has been added into the instance variable with the desired fields, you can add these information into the **[!UICONTROL Alert]** activity.

To do this, add into the **[!UICONTROL Source]** tab the code below:

```
<ul>
<%
var items = new XML(instance.vars.items)
for each (var item in items){
%>
<li><%= item.target.@firstName %> <%= item.target.@lastName %></li>
<%
} %></ul>
```

>[!NOTE]
>
>The **[!UICONTROL <%= item.target.recipient.@fieldName %>]** command lets you add one of the fields that have been saved to the instance variable through the **[!UICONTROL JavaScript code]** activity.  
>You can add as many fields as desired, as long as they have been inserted into the JavaScript code.

![Alert activity assigned to an operator, with a message that loops over saved items to list first and last names.](assets/uc_operator_8.png)
