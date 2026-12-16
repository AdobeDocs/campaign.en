---
product: campaign
title: Compress and encrypt files
description: Learn how to zip and encrypt exported files, and unzip and decrypt imported files in Campaign workflows
feature: Data Management, Encryption
version: Campaign v8, Campaign Classic v7
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 4596638c-d75a-4e07-a2d8-5befcaad3430
TQID: 'https://experienceleague.adobe.com/mnkVYu3ibG6yFi1Zd5q1b1-CnzdheG8xvmM8q92-8vQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: d0dbac2b-cbd2-42b3-956e-60af02966728
    internal-label: Encryption
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
---

# Compress and encrypt files {#compress-and-encrypt-files}

>[!BEGINSHADEBOX]

**On this page:** Learn how to zip or encrypt files before export and unzip or decrypt them before import, so that you can export data to an SFTP server in an encrypted file and import data encrypted in an external system.

>[!ENDSHADEBOX]

Adobe Campaign lets you export zipped or encrypted files and import zipped or encrypted files. You apply a post-processing to the file when you export it, or a pre-processing before you load it.

## Prerequisites {#prerequisites}

To zip, unzip, encrypt or decrypt files:

1. Use the [Control Panel](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html){target="_blank"} to manage your GPG keys:

    * To **encrypt** exported data, install a GPG key pair for your instance. [Learn more](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html#encrypting-data){target="_blank"}
    * To **decrypt** imported data, generate a public/private key pair. [Learn more](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html#decrypting-data){target="_blank"}

    >[!NOTE]
    >
    >Control Panel is accessible to Admin users only. The steps to grant Admin access to a user are detailed in [this page](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html#discover-control-panel){target="_blank"}. [Learn more about the Control Panel](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/key-features.html){target="_blank"}.

1. Contact [Adobe Customer Care](https://helpx.adobe.com/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html){target="_blank"} to have the necessary utilities (for example GPG or GZIP) installed on the server.

## Zip or encrypt a file before export {#zipping-or-encrypting-a-file}

Adobe Campaign lets you export zipped or encrypted files. When defining an export through a **[!UICONTROL Data extraction (file)]** activity, you can define a post-processing to zip or to encrypt the file.

You can then use commands or code in the **[!UICONTROL Script]** tab of the activity or in a **[!UICONTROL JavaScript code]** activity. An example is presented in the use case below.

**Related topics:**

* [Unzip or decrypt a file before import](#unzipping-or-decrypting-a-file-before-processing)
* [Data extraction (file) activity](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html){target="_blank"}

### Use case: Encrypt and export data using a key installed on Control Panel {#use-case-gpg-encrypt}

In this use case, we will build a workflow in order to encrypt and export data using a key installed on Control Panel.

![](assets/how-to-video.png) [Discover this feature in video](#video-encrypt)

The steps to perform this use case are as follows:

1. Generate a GPG key pair (public/private) using a GPG utility, then install the public key onto Control Panel. Detailed steps are available in [Control Panel documentation](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html#encrypting-data).

1. In Campaign, build a workflow to export the data and encrypt it using the private key that has been installed via the Control Panel. To do this, we will build a workflow as follows:

    ![](assets/gpg-workflow-encrypt.png)

    * **[!UICONTROL Query]** activity: In this example, we want to execute a query to target the data from the database that we want to export.
    * **[!UICONTROL Data extraction (file)]** activity: Extracts the data into a file.
    * **[!UICONTROL JavaScript code]** activity: Encrypts the data to extract.
    * **[!UICONTROL File transfer]** activity: Sends the data to an external source (in this example, an SFTP server).

1. Configure the **[!UICONTROL Query]** activity to target the desired data from the database. Refer to the [Campaign v8 documentation](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html){target="_blank"}.

1. Open the **[!UICONTROL Data extraction (file)]** activity then configure it according to your needs. Global concepts on how to configure the activity are available in the [Campaign v8 documentation](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file.html){target="_blank"}.

    ![](assets/gpg-data-extraction.png)

1. Open the **[!UICONTROL JavaScript code]** activity, then copy-paste the command below to encrypt the data to extract.

    >[!IMPORTANT]
    >
    >Make sure you replace the **fingerprint** value from the command with the fingerprint of the public key installed on the Control Panel.

    ```
    var cmd='gpg ';
    cmd += ' --trust-model always';
    cmd += ' --batch --yes';
    cmd += ' --recipient fingerprint';
    cmd += ' --encrypt --output ' + vars.filename + '.gpg ' + vars.filename;
    execCommand(cmd,true);
    vars.filename=vars.filename + '.gpg'
    ```
  
      ![](assets/gpg-script.png)

1. Open the **[!UICONTROL File transfer]** activity, then specify the SFTP server to which you want to send the file. Global concepts on how to configure the activity are available in the [Campaign v8 documentation](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html){target="_blank"}.

    ![](assets/gpg-file-transfer.png)

1. You can now run the workflow. Once it is executed, data target by the query will be exported to the SFTP server into an encrypted .gpg file.

### Tutorial video {#video-encrypt}

This video shows how to use a GPG key to encrypt data.

>[!VIDEO](https://video.tv.adobe.com/v/36399?quality=12)

## Unzip or decrypt a file before import {#unzipping-or-decrypting-a-file-before-processing}

Adobe Campaign lets you import zipped or encrypted files. Before they can be read in a [Data loading (file)](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html){target="_blank"}) activity, you can define a pre-processing to unzip or to decrypt the file.

>[!IMPORTANT]
>
>You cannot uncompress zipped files larger than 4Gb.

You can then use the desired pre-processing commands in your workflows:

1. Add and configure a **[!UICONTROL File transfer]** activity in your workflow.
1. Add a **[!UICONTROL Data loading (file)]** activity and define the file format.
1. Check the **[!UICONTROL Pre-process the file]** option.
1. Select the pre-processing command you want to apply.
1. Add other activities to manage data coming from the file.
1. Save and execute your workflow.

An example is presented in the use case below.

**Related topics:**

* [Data loading (file) activity](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html){target="_blank"}.
* [Zip or encrypt a file before export](#zipping-or-encrypting-a-file)

### Use case: Import data encrypted using a key generated by Control Panel {#use-case-gpg-decrypt}

In this use case, we will build a workflow in order to import data that has been encrypted in an external system, using a key generated in the Control Panel.

![](assets/how-to-video.png) [Discover this feature in video](#video-decrypt)

The steps to perform this use case are as follows:

1. Use the Control Panel to generate a key pair (public/private). Detailed steps are available in [Control Panel documentation](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html#decrypting-data).

    * The public key will be shared with the external system, which will use it to  encrypt the data to send to Campaign.
    * The private key will be used by Campaign to decrypt the incoming encrypted data.

    ![](assets/gpg_generate.png)

1. In the external system, use the public key downloaded from the Control Panel to encrypt the data to import into Campaign.

1. In Campaign, build a workflow to import the encrypted data and decrypt it using the private key that has been installed via the Control Panel. To do this, we will build a workflow as follows:

     ![](assets/gpg_import_workflow.png)

    * **[!UICONTROL File transfer]** activity: Transfers the file from an external source to Campaign. In this example, we want transfer the file from an SFTP server.
    * **[!UICONTROL Data loading (file)]** activity: Loads the data from the file into the database and decrypt it using the private key generated in the Control Panel.

1. Open the **[!UICONTROL File transfer]** activity then specify the external account from which you want to import the encrypted .gpg file.

     ![](assets/gpg_key_transfer.png)

     Global concepts on how to configure the activity are available in the [Campaign v8 documentation](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html){target="_blank"}.


1. Open the **[!UICONTROL Data loading (file)]** activity, then configure it according to your needs. Global concepts on how to configure the activity are available in the [Campaign v8 documentation](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html){target="_blank"}.

    Add a pre-processing stage to the activity, in order to decrypt the incoming data. To do this, select the **[!UICONTROL Pre-process the file]** option, then select **[!UICONTROL Decrypt]** from the **[!UICONTROL Command]** drop-down list:

     ![](assets/gpg_load.png)

    >[!NOTE]
    >
    >If changes are needed to the available commands, you can reach out to [Adobe Customer Care](https://helpx.adobe.com/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html) to adjust the preProcessCommand settings.

1. Click **[!UICONTROL OK]** to confirm the activity configuration.

1. You can now run the workflow. Once it is executed, you can check in the workflow logs that the decryption has been executed, and that data from the file have been imported.

    ![](assets/gpg_run.png)

### Tutorial video {#video-decrypt}

This video shows how to use a GPG key to decrypt data.

>[!VIDEO](https://video.tv.adobe.com/v/36482?quality=12)
