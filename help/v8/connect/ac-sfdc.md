---
title: Work with Campaign and SFDC
description: Learn how to work with Campaign and Salesforce.com
feature: Salesforce Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 1e20f3b9-d1fc-411c-810b-6271360286f9
TQID: 'https://experienceleague.adobe.com/N50ecfMFC641fveGfyxx4W9XvZgWPgddrdpj9KrCHBY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Work with Campaign and SFDC{#crm-sfdc}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create the Salesforce external account, select tables to synchronize, and synchronize enumerations so that you can import and export Salesforce data into Adobe Campaign.

>[!ENDSHADEBOX]

Learn how to configure Campaign CRM connector to connect Campaign v8 to **Salesforce.com**.

Once configuration is done, data synchronization between systems is carried out via a dedicated workflow activity. [Learn more](crm-data-sync.md).

>[!NOTE]
>
>Supported SFDC versions are detailed in Campaign [Compatibility matrix](../start/compatibility-matrix.md).

Follow the steps below to configure a dedicated external account to import and export Salesforce data into Adobe Campaign. 

## Create the connection{#new-sfdc-external-account}

First, you must create the Salesforce external account.

1. Browse the **[!UICONTROL Administration > Platform > External accounts]** node of the Campaign explorer and create an external account.
1. Select **[!UICONTROL Salesforce.com]** external account in the **Type** section.
1. Enter settings to enable connection.
    
    ![Salesforce CRM external account with account, password, security token and API version fields](assets/sfdc-external-account.png)

    To configure the Salesforce CRM external account to work with Adobe Campaign, you need to provide the following details:

    * Enter your Salesforce login in the **[!UICONTROL Account]** field.
    * Enter your Salesforce password.
    * You can ignore the **[!UICONTROL Client identifier]** field.
    * Copy/paste your Salesforce **[!UICONTROL Security token]**
    * Select your **[!UICONTROL API version]**. Supported SFDC API versions are listed in Campaign [Compatibility matrix](../start/compatibility-matrix.md).

1. Select the **Enable** option to activate the account in Campaign.

>[!NOTE]
>
>To approve the setup, you need to log off and back on to the Adobe Campaign Client Console.

## Select tables to synchronize{#sfdc-create-tables}

You can now configure tables to synchronize.

1. Click the **[!UICONTROL Salesforce CRM configuration wizard...]**.
1. Select the tables to synchronize and start the process.
1. Check the schema generated in Adobe Campaign in the **[!UICONTROL Administration > Configuration > Data schemas]** node.

   Example of a **Salesforce** schema imported in Campaign:

   ![Data schemas list filtered on salesforce showing the imported Salesforce CRM source schema](assets/sfdc-schemas.png)

## Synchronize enumerations{#sfdc-enum-sync}

Once the schema is created, you can synchronize enumerations automatically from Salesforce to Adobe Campaign.

1. Open the assistant from the  **[!UICONTROL Synchronizing enumerations...]** link. 
1. Select the Adobe Campaign enumeration that matches the Salesforce enumeration. 
    You can replace all values of an Adobe Campaign enumeration with those of the CRM: to do this, select **[!UICONTROL Yes]** in the **[!UICONTROL Replace]** column.

   ![Synchronizing enumerations dialog mapping CRM enumerations to Campaign enumerations with the Replace column](assets/sfdc-enum.png)

1. Click **[!UICONTROL Next]** and then **[!UICONTROL Start]** to start importing the enumerations.

1. Browse the **[!UICONTROL Administration > Platform > Enumerations]** node to check imported values. Learn more about enumerations in [Campaign interface settings](../config/ui-settings.md).

Adobe Campaign and Salesforce.com are now connected. You can set up data synchronization between the two systems. 

To synchronize data between Adobe Campaign data and SFDC, create a workflow and use the **[!UICONTROL CRM connector]** activity.

Learn more about data synchronization [in this page](crm-data-sync.md).

Learn more about enumeration management in Campaign [in this page](../config/enumerations.md).
