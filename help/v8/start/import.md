---
title: Use the import and export assistants
description: Learn how to configure and run imports and exports of data in Campaign with the import and export assistants
feature: Profiles, Data Management
role: User
level: Beginner
exl-id: b0f8c057-dd4e-4284-b5a4-157986a1d95a
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/lOHi9m2uufIl3Qk5z-vJUVMkBJE3hHOmGjiebKKiZqo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
---
# Use the import and export assistants {#ootb-profiles}

This page is part of [Import and export data](../platform/import-and-export-data.md).

Campaign helps you add contacts to the database. You can load a file, schedule and automate multiple contact updates, collect data on the Web, or enter profile information directly into the recipient table. 

Profile imports are configured in dedicated templates executed through workflows via the **Import** activity. They can be repeated automatically according to a schedule, for example to automate data exchange between several information systems. Learn more in [Set up a recurring import](../../automation/workflow/recurring-import-workflow.md).

![Update profiles workflow: Updated Contacts and Read list feed Exclusion, then Deduplication, then Update data.](assets/import-wf.png) 

## Run an import 

Adobe Campaign lets you import data into the database from one or more files in text, CSV, TAB, or XML format. These files are associated with a table (main or linked), and each field of the source file(s) is associated with a field of the database.

>[!NOTE]
>
>You can import data without mapping it with the database data using the **[!UICONTROL Import a list]** function. The data can then be used exclusively in workflows via the **[!UICONTROL Read list]** object. For more on this, refer to [Read list](../../automation/workflow/read-list.md).


## Use the import assistant

The import assistant lets you configure an import, define its options (such as data transformation), and launch execution. It is a series of screens whose content depends on the type of import (simple or multiple) and the operator's rights.

The import assistant displays after creating a new import job. For worked examples, see [Import examples](../platform/import-operations-samples.md).

![Jobs list with the Create menu showing New import and New export, and the File to import dialog of the import assistant.](assets/new-import.png) 

In the source file, each line coincides with a record. The data in records is separated by delimiters (space, tab, character, etc.). This means that data is retrieved in the form of columns, and each column is associated with a field of the database.

### Step 1 - Choose the import template {#step-1---choosing-the-import-template}

When launching the import assistant, you first have to select a template. As an example, to configure the import of recipients who received a newsletter, follow the steps below:

1. Select the **[!UICONTROL Profiles and Targets > Job > Generic imports and exports]** folder.
1. Click **New** and then click **Import** to create the import template.

   ![Template selection screen: New text import template, label, description, Simple import type and destination folder.](assets/s_ncs_user_import_wizard01_1.png)

1. Click the arrow to the right of the **[!UICONTROL Import template]** field to select your template, or click **[!UICONTROL Select link]** to browse the tree.

   The native template is **[!UICONTROL New text import]**. This template must not be modified, but you can duplicate it to configure a new template depending on your requirements. By default, import templates are saved in the **[!UICONTROL Profiles and targets > Templates > Job templates]** node.

1. Enter a name for this import in the **[!UICONTROL Label]** field. You can add a description.
1. Select the import type in the appropriate field. There are two possible types of import: **[!UICONTROL Simple import]** to import only one file, and **[!UICONTROL Multiple import]** to import several files in a single execution.

   For a multiple import, select **[!UICONTROL Multiple import]** from the **[!UICONTROL Import type]** drop-down list in the first screen of the import assistant.

   ![Template selection screen with the Import type drop-down listing Simple import and Multiple import.](assets/s_ncs_user_import_wizard01_2.png)

1. Specify the fields you want to import by clicking **[!UICONTROL Add]**.

   ![Import steps list of a multiple import with two source files and the Add button to add another file.](assets/s_ncs_user_import_wizard01_3.png)

   Each time a file is added, the screen of the **[!UICONTROL File to import]** assistant is displayed. See section [Step 2 - Source file selection](#step-2---source-file-selection) and follow the steps in the assistant to define the import options as for a simple import.

   >[!NOTE]
   >
   >Multiple imports should only address specific needs and are not recommended.

#### Step 2 - Source file selection {#step-2---source-file-selection}

The source file can be in text format (txt, csv, tab, fixed columns) or xml.

By default, **[!UICONTROL Upload file on the server]** is selected. Click the folder to the right of the **[!UICONTROL Local file]** field to browse the local disk and select the file to import. You can deselect this option to enter the access path and the name of the file to import if it is on the server.

![File to import screen with an empty Local file field and the Upload file on the server option selected.](assets/s_ncs_user_import_wizard02_1.png)

When the file has been specified, you can view its data in the lower section of the window by clicking **[!UICONTROL Auto-detect format]**. This preview displays the first 200 lines of the source file. 

![File to import screen with a source file selected and its first lines previewed after clicking Auto-Detect format.](assets/s_ncs_user_import_wizard02_2.png)

Use the options offered above this view to configure the import. The parameters defined via these options are transferred into the preview. The following options are available:

* **[!UICONTROL Click here to change the file format...]** lets you check the file format and fine-tune the configuration.
* **[!UICONTROL Update on server...]** lets you transfer the local file to the server. This option is available only if **[!UICONTROL Upload file on the server]** is selected.
* **[!UICONTROL Download]** is available only if the file has been uploaded on the server.
* **[!UICONTROL Auto-detect format]** is used to reinitialize the format of the data source. This option lets you reapply the original formats to data that has been formatted via the **[!UICONTROL Click here to change the file format...]** option.
* The **[!UICONTROL Advanced parameters]** link lets you filter the source data and access advanced options. From this screen, you can choose to import only part of the file. You can also define a filter, for example to import only 'Prospect' or 'Customer' type users, according to the value of the corresponding line. These options should be used by expert JavaScript users only.

### Change the file format {#changing-the-file-format}

The **[!UICONTROL Click here to change the file format...]** option lets you format the data of the source file, and in particular to specify the column separator and the type of data for each field. This configuration is performed via the following window:

![File format dialog: file type, encoding, column separators, per-column label and data type, and a preview.](assets/s_ncs_user_import_wizard02_3.png)

This step lets you describe how the values of the file fields should be read. For example, in the case of a date, the Date or Date + Time data can be associated with a format (dd/mm/yyyy, mm/dd/yy, etc.). If the input data does not match the expected format, rejects will occur during import.

You can view the result of the configuration in the preview zone in the lower part of the window.

Click **[!UICONTROL OK]** to save the formatting, then click **[!UICONTROL Next]** to display the next step.

### Step 3 - Field mapping {#step-3---field-mapping}

You must then select the destination schema and map the data of each column onto fields in the database. 

![Field mapping screen with the Recipient destination schema and source columns mapped to destination fields.](assets/s_ncs_user_import_wizard03_1.png)

* The **[!UICONTROL Destination schema]** field lets you select the schema in which the data will be imported. This information is mandatory. Click the **[!UICONTROL Select link]** icon to select one of the existing schemas. Click **[!UICONTROL Edit link]** to display the content of the selected table. 
* The central table shows all the fields defined in the source file. Select the fields to be imported in order to associate a destination file with them. These fields can be mapped manually or automatically.

  To map a field manually, click the checkbox to select the source field, and click the second column to activate the cell corresponding to the selected field. Next, click the **[!UICONTROL Edit expression]** icon to display all the fields of the current table. Select the destination field and click **[!UICONTROL OK]** to validate the mapping.

  To associate the source fields and destination fields automatically, click the **[!UICONTROL Guess the destination fields]** icon to the right of the list of fields. The proposed fields can be modified if required.

  >[!IMPORTANT]
  >
  >The result of this operation must always be validated before you proceed to the next step.

* You can apply a transformation to the imported fields. To do this, click in the cell of the **[!UICONTROL Transformation]** column that relates to the field concerned, and select the transformation to be applied.

  ![Field mapping screen with the Transformation drop-down: None, lower case, upper case, first letter in upper case.](assets/s_ncs_user_import_wizard03_2.png)

  >[!IMPORTANT]
  >
  >The transformation is applied at the time of the import. If constraints on the destination field have been defined, however (in the above example, on the @lastname field), these constraints take priority.

* You can add calculated fields using the appropriate icon, located to the right of the central table. Calculated fields let you perform complex transformations, add virtual columns, or merge the data of several columns. Refer to the following sections for details of the various possibilities.

#### Calculated fields {#calculated-fields}

Calculated fields are new columns added to the source file and calculated from other columns. Calculated fields can then be associated with fields of the Adobe Campaign database. Reconciliation operations, however, are not possible on calculated fields.

There are four types of calculated fields:

* **[!UICONTROL Fixed string]**: the value of the calculated field is the same for all the lines of the source file. Lets you set the value of a field of the records inserted or updated. For example, you can set a marker to "yes" for all imported records.
* **[!UICONTROL String with JavaScript tags]**: the value of the calculated field is a character string containing JavaScript commands.
* **[!UICONTROL JavaScript expression]**: the value of the calculated field is the result of the evaluation of a JavaScript function. The value returned can be a number, a date, etc.
* **[!UICONTROL Enumeration]**: the value of the field is attributed according to a value contained in the source file. The editor lets you specify the source column and enter the list of enumeration values, as in the following example:

  ![Import calculated field definition of type Enumerations mapping source values 0 and 1 to not registered and registered.](assets/s_ncs_user_import_wizard03_3.png)

  The **[!UICONTROL Preview]** tab lets you view the result of the defined configuration. Here, the **[!UICONTROL Subscription]** column has been added. The value is calculated from the **Status** field.

  ![Preview tab of the calculated field definition showing the new Service column calculated from the source data.](assets/s_ncs_user_import_wizard03_4.png)

### Step 4 - Reconciliation {#step-4---reconciliation}

The reconciliation step of the import assistant lets you define how the data from the file is reconciled with the existing data in the database. It also lets you set the priority rules between the file data and the database data. The configuration window looks like this:

![Reconciliation screen with the field tree, where First name is set as part of reconciliation key 1.](assets/s_ncs_user_import_wizard04_1.png)

The central section of the screen contains a tree with the fields and the tables of the Adobe Campaign database to which the data will be imported.

Special options are available for each node (table or field). When you click the node concerned in the list, its parameters and a brief description appear below. The behavior defined for each element is displayed in the corresponding **[!UICONTROL Behavior]** column.

![Reconciliation screen with the Operation setting and the Management of doubles drop-down: Update, Reject entity, Ignore.](assets/s_ncs_user_import_wizard04_2.png)

#### Types of operation {#types-of-operation}

For each table concerned by the import, you must define the type of operation. The following operations are available for the main element of the database:

* **[!UICONTROL Update or insertion]**: updates the record if it exists in the database, and creates it if not.
* **[!UICONTROL Insertion]**: inserts records into the database.
* **[!UICONTROL Update]**: updates existing records only (ignores other records).
* **[!UICONTROL Reconciliation only]**: looks for the record in the database, but does not perform an update. For example, lets you associate the folder of recipients to import according to a column of the file without updating the data in the folders.
* **[!UICONTROL Deletion]**: lets you destroy records in the database.

The following options are available for each field in the table concerned by the import:

* **[!UICONTROL Update (empty) if source value is empty]**: in the event of an update, the value in the field will remove the database value if the field is empty in the source file. Otherwise, the database field is kept.
* **[!UICONTROL Update only if destination is empty]**: the value from the source file does not overwrite the value in the database field unless the database field is empty. In that case, it takes the value of the source file. 
* **[!UICONTROL Update the field only when the record is inserted]**: during an update or insertion operation, only source file records that are new will be imported.

>[!NOTE]
>
>The definition of a reconciliation key is always **mandatory**, except in the case of insertion without deduplication.

#### Reconciliation keys {#reconciliation-keys}

At least one reconciliation key must be filled in to manage deduplication.

A reconciliation key is a set of fields used to identify a record. For example, to import recipients, the reconciliation key can be the account number, the "email" field, or the "Last name, First name, Company" fields, etc.

In this case, the import engine compares the values of the file with those of the database for all fields of the key. This is how it finds out whether a line of the file matches an existing recipient in the database. When fields are specific to a record, a fine comparison between the source and destination data can be performed, guaranteeing the integrity of data after import. A second reconciliation key can be filled in for the same table; it is used for the lines whose first key is empty.

Avoid choosing a field which might be modified during import; if this occurs, the engine could create additional records.

![Reconciliation screen with the Email field selected and set as part of reconciliation key 2.](assets/s_ncs_user_import_wizard04_3.png)

>[!NOTE]
>
>For a recipient import, the identifier of the selected folder is implicitly added to the key. 
>
>Reconciliation is therefore performed on this folder only (unless no folder is selected).

#### Deduplication {#deduplication}

>[!NOTE]
>
>A 'double' is an item that exists two or more times in the file to be imported.  
>
>A 'duplicate' is an item that exists both in the file to be imported and in the database.

The **[!UICONTROL Management of doubles]** field lets you configure the deduplication of data. Deduplication concerns records that appear several times **in the source file** (or source files in the event of a multiple-file import), i.e. lines for which the fields of the reconciliation key are identical.

* Duplicate management in **[!UICONTROL Update]** mode (the default mode) does not perform deduplication. The last record therefore has priority (because it updates the data of the preceding records). Counting of duplicates is not performed in this mode.
* Duplicate management in **[!UICONTROL Ignore]** mode or **[!UICONTROL Reject entity]** excludes duplicates from the import. In this case, no record is imported.
* In **[!UICONTROL Reject entity]** mode, the element is not imported, and an error is generated in the import logs.
* In **[!UICONTROL Ignore]** mode, the element is not imported, but no trace of the error is kept. This mode lets you optimize performance.

>[!IMPORTANT]
>
>Deduplication is performed in memory only. The size of an import with deduplication is therefore limited. The limit depends on several parameters (capacity of the application server, activity, number of fields in the key, etc.). The maximum size for a deduplication is of the order of 1,000,000 lines.

Deduplication concerns a record that is present both in the source file and the database. It concerns operations with update only (i.e. **[!UICONTROL Update and insertion]** or **[!UICONTROL Update]**). The **[!UICONTROL Duplicate management]** option lets you update or ignore the record if it is in both the source file and the database. The **[!UICONTROL Update or insert based on origin]** option belongs to the optional module and cannot be used in a standard context.

The options **[!UICONTROL Reject]** and **[!UICONTROL Ignore]** operate as presented above.

### In case of error {#behavior-in-the-event-of-an-error}

Most data transfer operations generate various types of errors (incoherent line format, invalid email address, etc.). All errors and all warnings generated by the import engine are stored and linked to the import instance.

![Import job General tab with counters for Errors, Warnings, Rejects, Doubles and Duplicates highlighted.](assets/s_ncs_user_import_general_tab.png)

Details of these rejects can be viewed via the **[!UICONTROL Rejects]** tab. 

![Rejects tab of an import job listing rejected records by Connector and the rejection message for the selected record.](assets/s_ncs_user_import_rejets_tab.png)

There are two types of rejects (the type is displayed in the **[!UICONTROL Connector]** column):

* Rejections of the text connector concern errors which occur while the file line is being processed (calculated field, data analysis, etc.). In this case, in the event of an error, the entire line is always rejected.
* Database connector rejections concern errors occurring during data reconciliation or writing to the database. In the case of an import to several tables, the rejection can concern only a part of the record. For example, for an import of recipients and associated events, an error can prevent the updating of an event without rejecting the recipient.

In the data reconciliation page, you can define the desired error management type field by field and table by table.

* **[!UICONTROL Ignore and log a warning]**: all of the fields are imported into the database except the one that generated an error.
* **[!UICONTROL Reject parent element]**: the entire line of the record is rejected, not only the field that caused an error.
* **[!UICONTROL Reject all elements]**: the import stops and all elements of the record are rejected.

  ![Reconciliation In case of error drop-down: Ignore and log a warning, Reject parent element, Reject all elements.](assets/s_ncs_user_import_wizard04_4.png)

The tree in the rejection screen of an import instance indicates which fields were rejected and where the errors occurred.

You can generate a file containing these records via the **[!UICONTROL Export rejects]** icon:

![Generic imports and exports list with an import that finished with errors selected and the Export rejects icon.](assets/s_ncs_user_import_errors_export.png)

### Step 5 - Additional step when importing recipients {#step-5---additional-step-when-importing-recipients}

The next step of the import assistant lets you select or create the folder in which data will be imported. You can also automatically map imported recipients with a (new or existing) list and subscribe recipients to a service.

![Import recipients screen with Edit links for folder, list and service, plus the Origin field.](assets/s_ncs_user_import_wizard05_1.png)

>[!NOTE]
>
>This step appears when importing recipients only and when using the default Adobe Campaign recipients table (**nms:recipient**).

* Click the **[!UICONTROL Edit]** links to select the folder, the list, or the service to which you want to associate or subscribe the recipients.

    1. Importing into a folder

       The **[!UICONTROL Edit...]** link of the **[!UICONTROL Import into a folder]** section lets you select or create the folder into which the recipients will be imported. By default, if no partition is defined, the data is imported into the operator's default folder.

       >[!NOTE]
       >
       >The default folder for an operator is the first folder for which the operator has write access. Learn more in [Manage folders and views](../audiences/folders-and-views.md).

       To select the import folder, click the arrow to the right of the **[!UICONTROL Folder]** field and select the folder concerned. You can also use the **[!UICONTROL Select link]** icon to display the tree in a new window or create a new folder. 
    
       ![Import into a folder dialog with the Add to an existing folder option and a Folder field.](assets/s_ncs_user_import_wizard05_2.png)

       To create a new folder, select the node from which you want to add a folder, and right-click. Select **[!UICONTROL Create a new 'Recipients' folder]**.
    
       ![Folder tree with the right-click menu showing Create a new Recipients folder.](assets/s_ncs_user_import_wizard05_3.png)

       The folder is added below the current node. Enter the name of the new folder, hit Enter to confirm, and then click **[!UICONTROL OK]**.
    
       ![Folder tree with a new Newsletter folder added below the selected node, ready to confirm with Ok.](assets/s_ncs_user_import_wizard05_4.png)

    1. Associating with a list

       The **[!UICONTROL Edit...]** link in the **[!UICONTROL Add recipients to a list]** section lets you select or create a list into which the recipients will be imported.
    
       ![Add recipients to a list dialog with the Add to an existing list option and a list drop-down.](assets/s_ncs_user_import_wizard05_5.png)

       You can create a new list for these recipients by clicking **[!UICONTROL Select link]**, then **[!UICONTROL Create]**.
    
       ![List selection dialog with the Create icon used to add a new recipient list.](assets/s_ncs_user_import_wizard05_6.png)

       You can decide to add the recipients to those already present in a list, or to recreate the list with the new recipients. In this case, if the list already contained recipients, they will be deleted and replaced by the imported recipients.
    
    1. Subscribing to a service

       To subscribe all imported recipients to an information service, click the **[!UICONTROL Edit...]** link of the **[!UICONTROL Subscribe recipients to a service]** section. Then select or create the information service to which the recipients will be subscribed. You can select the **[!UICONTROL Send a confirmation message]** option: The content of this message is defined in the delivery template associated with the subscription service.
    
       ![Subscribe recipients to a service dialog with an existing service selected and Send a confirmation message checked.](assets/s_ncs_user_import_wizard05_7.png)

       You can create a new service for these recipients by clicking **[!UICONTROL Select link]** and then the **[!UICONTROL Create]** icon. The management of information services is presented in [Manage subscriptions and unsubscriptions in Campaign](../start/subscriptions.md).

* Use the **[!UICONTROL Origin]** field to add information about the origin of recipients to their profiles. This information is particularly useful within the framework of a multiple import.

Click **[!UICONTROL Next]** to validate this step and display the following step.

### Step 6 - Launch the import {#step-6---launching-the-import}

The last step of the assistant lets you launch data import. To do this, click the **[!UICONTROL Start]** button.

![Data import execution screen with the Start button, execution logs, processed count and a 100 percent progress bar.](assets/s_ncs_user_import_wizard06_1.png)

You can then monitor the execution of the import job (see [Monitor jobs execution](../platform/monitoring-jobs-execution.md) and [Monitor workflow execution](../../automation/workflow/monitor-workflow-execution.md)).

## Export data

The export jobs allow you to access and extract data from the database: contacts, clients, lists, segments, etc.

For example, it can be useful to use campaign tracking data (tracking history, etc.) in a spreadsheet. The output data can be in txt, CSV, TAB, or XML format.

The export assistant lets you configure an export, define its options and launch execution. It is a series of screens whose content depends on the type of export (simple or multiple) and the operator's rights.

The export assistant displays after creating a new export job.

### Step 1 - Choose the export template {#step-1---choosing-the-export-template}

When launching the export assistant, you first have to select a template. As an example, to configure the export of recipients who recently registered, follow the steps below:

1. Select the **[!UICONTROL Profiles and Targets > Job > Generic imports and exports]** folder.
1. Click **New** and then click **Export** to create the export template.

   ![Export template selection screen with New text export template, label, description, Simple export type and folder.](assets/s_ncs_user_export_wizard01.png)

1. Click the arrow to the right of the **[!UICONTROL Export template]** field to select your template, or click **[!UICONTROL Select link]** to browse the tree.

   The native template is **[!UICONTROL New text export]**. This template must not be modified, but you can duplicate it to configure a new template. By default, export templates are saved in the **[!UICONTROL Resources > Templates > Job templates]** node.

1. Enter a name for export in the **[!UICONTROL Label]** field. You can add a description.
1. Select the export type. There are two possible types of export: **[!UICONTROL Simple export]** to export only one file, and **[!UICONTROL Multiple export]** to export several files in a single execution, from one or more types of source document.

### Step 2 - Type of file to export {#step-2---type-of-file-to-export}

Select the type of document to be exported, i.e. the schema of the data to export.

By default, when the export is launched from the **[!UICONTROL Jobs]** node the data comes from the recipient table. When the export is launched from a list of data (from the **[!UICONTROL right click > Export]** menu), the table to which the data belongs is automatically filled in in the **[!UICONTROL Document type]** field.

![File to export screen with Recipient document type, download option, local file path and name.](assets/s_ncs_user_export_wizard02.png)

* By default, the **[!UICONTROL Download the file generated on the server after the export]** option is selected. In the **[!UICONTROL Local file]** field, fill in the name and path of the file to be created, or browse your local disk by clicking the folder to the right of the field. You can deselect this option to enter the access path and name of the server output file.

  >[!NOTE]
  >
  >Automatic import and export jobs are always performed on the server.  
  >
  >To export only some of the data, click **[!UICONTROL Advanced parameters]** and enter the number of lines to be exported in the appropriate field.

* You can create a differential export to export only records that have been modified since the last execution. To do this, click the **[!UICONTROL Advanced parameters]** link, then click the **[!UICONTROL Differential export]** tab, then select **[!UICONTROL Activate differential export]**.

  ![Advanced parameters, Differential export tab: Activate differential export checked and a Modification date field.](assets/s_ncs_user_export_wizard02_b.png)

  You must enter the date of the last modification. It can be retrieved from a field or calculated.

### Step 3 - Define the output format {#step-3---defining-the-output-format}

Select an output format for the export file. The following formats can be used: text, fixed-column text, CSV, and XML.

![Destination format screen with Text output format, column separator, string delimiter, encoding and formats.](assets/s_ncs_user_export_wizard03.png)

* For **[!UICONTROL Text]** format, select the delimiters to separate the columns (tabs, commas, semi-colons, or custom) and the strings (single or double quotes, or none).
* For **[!UICONTROL text]** and **[!UICONTROL CSV]**, you can select the option **[!UICONTROL Use first lines as column titles]**.
* Indicate the date format and number format. To do this, click the **[!UICONTROL Edit]** button for the field concerned and use the editor.
* For fields containing enumerated values, you can select **[!UICONTROL Export labels instead of internal values of enumerations]**. For example, the title can be stored in the form **1=Mr.**, **2=Miss**, **3=Mrs.**. If this option is selected, **Mr.**, **Miss** and **Mrs.** will be exported.

### Step 4 - Data selection {#step-4---data-selection}

Select the fields to export. To do this:

1. Double-click the desired fields in the **[!UICONTROL Available fields]** list in order to add them to the **[!UICONTROL Output columns]** section. 
1. Use the arrows to the right of the list to define the order of the fields in the output file.

   ![Data to extract screen with the Available fields list and the selected Output columns.](assets/s_ncs_user_export_wizard04.png)

1. Click the **[!UICONTROL Add]** button to call on functions.

### Step 5 - Sort columns {#step-5---sorting-columns}

Select the sorting order of the columns.

![Sorting screen listing output columns with Sort and Descending sort options.](assets/s_ncs_user_export_wizard05.png)

### Step 6 - Filter conditions {#step-6---filter-conditions-}

You can add filter conditions to avoid exporting all the data. The configuration of this filtering is the same as recipient targeting in the delivery assistant.

![Data filtering list of restriction filters, with the Subscribers of an information service target element dialog open.](assets/s_ncs_user_export_wizard05_b.png)

### Step 7 - Data formatting {#step-7---data-formatting}

You can modify the order and label of the fields for the output file and apply transformations to the source data.

* To change the order of columns to be exported, select the column concerned and use the blue arrows to the right of the table.
* To change the label of a field, click in the cell of the **[!UICONTROL Label]** column that matches the field to be modified, and enter the new label. Press Enter on the keyboard to confirm.
* To apply a case transformation to the content of a field, select it from the **[!UICONTROL Transformation]** column. You can select:

    * Switch to lower case
    * Switch to upper case
    * First letter in upper case

  ![Data formatting screen with the Transformation drop-down for the Company column: None, lower, upper, first letter.](assets/s_ncs_user_export_wizard06.png)

* Click **[!UICONTROL Add a calculated field]** if you want to create a new calculated field (for example, a column containing last name + first name). For more on this, refer to the Import data section.

If you are exporting a collection of elements (e.g. recipients' subscriptions, the lists to which they belong, etc.), you must specify the number of elements in the collection you want to export. 

![Collection personalization dialogs to limit lines to retrieve and filter elements for the Subscriptions collection.](assets/s_ncs_user_export_wizard06_c.png)

### Step 8 - Data preview {#step-8---data-preview}

Click **[!UICONTROL Start the preview of the data]** for a preview of the export result. 

![Data preview screen with Start the preview of the data, Lines to display field and preview result columns.](assets/s_ncs_user_export_wizard07.png)

>[!NOTE]
>
>As for all lists available in the console, by default, only the first 200 lines are displayed in the **[!UICONTROL Data preview]** window. To change this, enter a number in the **[!UICONTROL Lines to display]** box and click **[!UICONTROL Start the preview of the data]**. [Learn more](../config/ui-settings.md#customize-lists)

Click the tabs at the bottom of the assistant to switch from the preview of results in columns to the results in XML. You can also view the generated SQL queries.

### Step 9 - Launch the export {#step-9---launching-the-export}

Click **[!UICONTROL Start]** to launch data export.

![Data export execution screen with the Start button, execution logs and a 100 percent progress bar.](assets/s_ncs_user_export_wizard08.png)

You can then monitor the execution of the export job (see [Monitor jobs execution](../platform/monitoring-jobs-execution.md)).


## Collect profiles through web apps

Use Campaign to create web forms and collect and manage profile information easily and efficiently. You can share these forms into your website, which makes it easy for your contacts to provide their information. Their information is sent to Campaign to create their profile or update their information if they are already present in the database.

![Web application workflow with Start, Preloading, Page, Storage and End, and the Page editor with an email sign-up form.](assets/web-form-page.png) 

Learn how to create web forms in [Get started with web forms](../dev/web/about-web-forms.md).

**Related topics**

* [Import and export best practices](../platform/import-export-best-practices.md)
* [Compress and encrypt files](../platform/compress-encrypt-files.md)
* [Create audiences](audiences.md)
* [Deduplicate profiles](../../automation/workflow/deduplication-merge.md)
* [Enrich profile data](../../automation/workflow/enrich-data.md)
* Understand Campaign [data model](../dev/datamodel.md)