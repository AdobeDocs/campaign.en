---
product: campaign
title: Loading (SOAP)
description: Loading (SOAP)
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 21c42a36-9a50-49b8-8a07-b041ba8b2026
TQID: 'https://experienceleague.adobe.com/CBO5ddwOwsFclqdXq-ahz6ZMg0fXVc4L8vIruKz17j4'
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
# Loading (SOAP){#loading-soap}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use an XML example or a WSDL, review the identified columns, and enter Initialization, Iteration and Finalization scripts so that you can collect data when direct collection via the FDA in an external database is not possible.

>[!ENDSHADEBOX]

>[!CAUTION]
>
>The **Loading (SOAP)** activity is only available if you have the **FDA (Federated Data Access)** module installed. Please check your license agreement.

The **Loading (SOAP)** activity is used in addition to the **data loading (RDBMS)** activity when it is not possible to collect data directly via the FDA in an external database.

Operation is as follows:

1. Select between using an XML example or a WSDL.

   The following example comes from a technical workflow of the Message Center module.

   ![Loading (SOAP) activity with Use an example XML selected, a result example and the Initialization script.](assets/load_soap_002.png)

1. For an XML example, select a sample file. The file is analyzed to establish a result example.

   For a WSDL, enter the matching access URL then generate the skeletal code. The service and call selected are automatically updated and displayed.

   ![Result format with Use a WSDL selected, an Access URL field and the Generate the skeletal code link.](assets/soap_load_003.png)

1. Select **[!UICONTROL Click here to view and edit analysis results]** to specify each identified column.

   ![File format window listing identified columns, with the label, data type and internal name of the selected column.](assets/soap_load_001.png)

   If you wish to update the example, select **[!UICONTROL Re-analyze the example]**.

1. You can use the line number as an identifier and/or specify that the SOAP call returns several elements.
1. Enter the following tab scripts according to their function:

    * **[!UICONTROL Initialization]**: establishes an SOAP connection.
    * **[!UICONTROL Iteration]**: performs the call to SOAP service. The return for this function must be an XML object that is compatible with the description of the example or the WSDL.

      The code of this tab will be called in a loop by Adobe Campaign until a null XML object is returned.
    
    * **[!UICONTROL Finalization]**: closes connection and/or frees other resources created during processing.
