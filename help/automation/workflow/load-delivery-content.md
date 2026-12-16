---
product: campaign
title: Load delivery content
description: Loading delivery content
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 08febcbc-1703-4d36-89e1-32c903618084
TQID: 'https://experienceleague.adobe.com/iTopl-qZwqJdSMV-ZiJ3ymveNdCsAb8IR-SXQmt9VhI'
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Load delivery content{#loading-delivery-content}

>[!BEGINSHADEBOX]

**On this page:** Learn how to define an external account, download an HTML file from an S3, FTP or SFTP server, and load it with a Delivery activity script so that you can easily load this content into Adobe Campaign deliveries.

>[!ENDSHADEBOX]

If your delivery content is available in an HTML file located on Amazon S3, FTP or SFTP servers, you can easily load this content into Adobe Campaign deliveries.

To do this:

1. If you haven't already defined a connection between Adobe Campaign and the (S)FTP server hosting the content files, create a new S3, FTP or SFTP external account in **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External Accounts]**. Specify in this external account the address and credentials used to establish the connection to the S3 or (S)FTP server.

   Here is an example of an S3 external account:

   ![External account creation form with type AWS S3, server, AWS access key ID and secret access key fields filled in](assets/delivery_loadcontent_filetransfertexamples3.png)

1. Create a new workflow, for example from **[!UICONTROL Profiles and Targets]** > **[!UICONTROL Jobs]** > **[!UICONTROL Targeting workflows]**.
1. Add a **[!UICONTROL File transfer]** activity into your workflow, and configure it by specifying

    * The external account to use to connect to the S3 or (S)FTP server.
    * The path of the file on the S3 or (S)FTP server.

   ![File transfer activity set to File download, using an external account and a server folder path to an HTML file](assets/delivery_loadcontent_filetransfertexample.png)

1. Add a **[!UICONTROL Delivery]** activity and connect it to the outbound transition of the **[!UICONTROL File transfer]** activity. Configure it as follows:

    * Delivery: According to your needs, it can be a specific delivery that is already created in the system, or a new delivery based on an existing template.
    * Recipients: In this example, it is considered that the target is specified in the delivery itself.
    * Content: Even if the content is imported in the previous activity, select **[!UICONTROL Specified in the delivery]**. As the content is imported directly from a file located on a remote server, it has no identifier when processed by the workflow and cannot be identified as coming from the inbound event.
    * Action to perform: Select **[!UICONTROL Save]** to save the delivery and be able to access it from **[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]** once the workflow is executed.

   ![Delivery activity with a new delivery from a template, content Specified in the delivery and action Save](assets/delivery_loadcontent_activityexample.png)

1. In the **[!UICONTROL Script]** tab of the **[!UICONTROL Delivery]** activity, add the following command to load the content of the imported file in the delivery:

   ```
   delivery.content.html.source=loadFile(vars.filename)
   ```

   ![Script tab of the Delivery activity with the command delivery.content.html.source=loadFile(vars.filename)](assets/delivery_loadcontent_script.png)

1. Save and execute the workflow. A new delivery with the loaded content is created under **[!UICONTROL Campaign management]** > **[!UICONTROL Deliveries]**.

