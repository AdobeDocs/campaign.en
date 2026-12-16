---
product: campaign
title: Query using a many-to-many relationship
description: Learn how to perform queries using a many-to-many relationship
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: c320054d-7f67-4b12-aaa7-785945bf0c18
TQID: 'https://experienceleague.adobe.com/BnWR5Pz41h-CeMuyGKXKBmhRHGcuSShWerJpOWAN7W0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# Query using a many-to-many relationship {#querying-using-a-many-to-many-relationship}

>[!BEGINSHADEBOX]

**On this page:** Learn how to filter on a collection element with the do not exist as operator, switch last names to upper case, and add a calculated field so that you can recover recipients not contacted during the last 7 days.

>[!ENDSHADEBOX]

In this example, we want to recover recipients not contacted during the last 7 days. This query concerns all deliveries.

This example also shows how to configure a filter related to the choice of a collection element (or orange node). Collection elements are available in the **[!UICONTROL Field to select]** window.

* Which table needs to be selected?

  The recipient table (**nms:recipient**)

* Fields to be selected for the output column

  Primary key, Last name, First name and Email

* Based on which criteria is the information filtered

  Based on the delivery logs of recipients going back 7 days before today

Apply the following steps:

1. Open the Generic query editor and select the Recipient table **[!UICONTROL (nms:recipient)]**.
1. In the **[!UICONTROL Data to extract]** window, select **[!UICONTROL Primary key]**, **[!UICONTROL First name]**, **[!UICONTROL Last name]** and **[!UICONTROL Email]**.

   ![Data to extract window with Primary key, First name, Last name and Email listed as output columns](assets/query_editor_nveau_33.png)

1. In the sorting window, sort the names alphabetically.

   ![Sorting window with the Sort option set to Yes for the Last name column](assets/query_editor_nveau_34.png)

1. In the **[!UICONTROL Data filtering]** window, select **[!UICONTROL Filtering conditions]**.
1. In the **[!UICONTROL Target element]** window, the filtering condition for extracting profiles with no tracking log for the last 7 days involves two steps. The element you need to select is a many-to-many link.

    * Start by selecting the **[!UICONTROL Recipient delivery logs (broadlog)]** collection element (orange node) for the first **[!UICONTROL Value]** column.
    
      ![Field to select window with the Recipient delivery logs (broadLog) collection element selected](assets/query_editor_nveau_67.png)

      Choose the **[!UICONTROL do not exist as]** operator. There is no need to select a second value in this line.
    
    * The content of the second filtering condition depends on the first. Here, the **[!UICONTROL Event date]** field is offered directly in the **[!UICONTROL Recipient delivery logs]** table since there is a link to this table.
    
      ![Field to select window listing the Recipient delivery logs fields, with Event date (@eventDate) highlighted](assets/query_editor_nveau_36.png)

      Select **[!UICONTROL Event date]** with the **[!UICONTROL greater than or equal to]** operator. Select the **[!UICONTROL DaysAgo (7)]** value. To do this, click **[!UICONTROL Edit expression]** in the **[!UICONTROL Value]** field. In the **[!UICONTROL Formula type]** window, select **[!UICONTROL Process on dates]** and **[!UICONTROL Current date minus n days]**, giving "7" as a value.
    
      ![Formula type window with Process on dates and Current date minus n days set to 7](assets/query_editor_nveau_37.png)

      The filter condition is configured.
    
      ![Target element window with the filter: delivery logs do not exist such as event date on or after 7 days before](assets/query_editor_nveau_38.png)

1. In the **[!UICONTROL Data formatting]** window, switch the last names to upper-case. Click the **[!UICONTROL Last name]** line in the **[!UICONTROL Transformation]** column and select **[!UICONTROL Switch to upper case]** in the drop-down menu.

   ![Data formatting window with the Transformation list for Last name, Switch to upper case option highlighted](assets/query_editor_nveau_39.png)

1. Use the **[!UICONTROL Add a calculated field]** function to insert a column into the data preview window.

   In this example, add a calculated field with the first and last names of the recipients in a single column. Click the **[!UICONTROL Add a calculated field]** function. In the **[!UICONTROL Export calculated field definition]** window, enter a label and an internal name and choose the **[!UICONTROL JavaScript Expression]** type. Then enter the following expression:

   ```
   var rep = source._firstName+" - "+source._lastName
   return rep
   ```

   ![JavaScript expression editor for the First name - Last name column with the script that concatenates both fields](assets/query_editor_nveau_40.png)

   Click **[!UICONTROL OK]**. The **[!UICONTROL Data formatting]** window is configured.

   For more on adding calculated fields, refer to this section.

1. The result is shown in the **[!UICONTROL Data preview]** window. Recipients which not have been contacted in the last 7 days are displayed in alphabetical order. Names are displayed in upper case and the column with first and last names has been created.

   ![Data preview window listing recipients with the added First name - Last name column](assets/query_editor_nveau_41.png)
