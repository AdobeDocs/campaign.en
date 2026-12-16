---
title: Campaign external accounts
description: Configure external accounts to connect Campaign to external systems such as POP3, FDA databases, CRM, storage, and Adobe solutions.
feature: Application Settings, External Account
role: Admin
level: Beginner, Intermediate, Experienced
exl-id: 9634b576-2854-4ea9-ba0d-8efaab2c4aee
TQID: 'https://experienceleague.adobe.com/15Nn-l031JWcYJAEooiP6ZN4btvuwd9r1soU3a77Jqk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
  - id: ebf2bfe1-e099-5c32-ac1e-1865f8050ffc
    internal-label: External Account
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Configure your external accounts {#config-external-accounts}

>[!BEGINSHADEBOX]

**On this page:** Learn how to configure Campaign-specific external accounts, accounts for external databases, and accounts that transfer data so that you can set up connections with external systems.

>[!ENDSHADEBOX]

Adobe Campaign comes with a set of predefined external accounts. To set up connections with external systems, you can create new external accounts.

External accounts are used by technical processes such as technical workflows or campaign workflows. For example, when setting up a file transfer in a workflow or a data exchange with any other application (Adobe Target, Experience Manager, etc.), you need to select an external account.

You can access external accounts from Adobe Campaign **[!UICONTROL Explorer]**: browse to **[!UICONTROL Administration]** `>` **[!UICONTROL Platform]** `>` **[!UICONTROL External accounts]**.

![External Accounts list under Administration > Platform, with the Android routing account open on the General tab](assets/external-accounts.png)


>[!CAUTION]
>
>* As a Managed Cloud Services user, external accounts are configured for your instance by Adobe and must not be modified.
>
>* In the context of an [Enterprise (FFDA) deployment](../architecture/enterprise-deployment.md), a specific **[!UICONTROL Full FDA]** (ffda) external account manages the connection between the Campaign local database and the Cloud database ([!DNL Snowflake]).
>

## Campaign-specific external accounts {#ac-external-accounts}

The following technical accounts are used by Adobe Campaign to enable and execute specific processes.

### Bounce mails {#bounce-mails-external-account}

>[!NOTE]
>
>The Microsoft Exchange Online OAuth 2.0 authentication for POP3 capability is available starting Campaign v8.3. To check your version, refer to [Campaign v8 compatibility matrix](../start/compatibility-matrix.md).
>

The **Bounce mails** external account specifies the external POP3 account to be used to connect to the email service. All servers configured for POP3 access can be used to receive return mail.

Learn more about inbound emails in [this page](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/inbound-emails.html){target="_blank"}.

![Bounce mails (POP3) external account with Server, Port, Account, Password, Encryption and Function fields](assets/bounce_external_1.png)

To configure the **[!UICONTROL Bounce mails (defaultPopAccount)]** external account:

* **[!UICONTROL Server]** - URL of the POP3 server.

* **[!UICONTROL Port]** - POP3 connection port number. The default port is 110.

* **[!UICONTROL Account]** - Name of the user.

* **[!UICONTROL Password]** - User account password.

* **[!UICONTROL Encryption]** - Type of chosen encryption between **[!UICONTROL By default]**, **[!UICONTROL POP3 + STARTTLS]**, **[!UICONTROL POP3]** or **[!UICONTROL POP3S]**.

* **[!UICONTROL Function]** - Inbound email or SOAP router.

![Bounce mails external account with Microsoft OAuth 2.0 checked, showing the Azure tenant, client id, secret and URL fields](assets/bounce_external_2.png)

>[!CAUTION]
>
>Before configuring your POP3 external account using Microsoft OAuth 2.0, you first need to register your application in the Azure portal. For more on this, refer to this [page](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app){target="_blank"}.
>

To configure a POP3 external account using Microsoft OAuth 2.0, check the **[!UICONTROL Microsoft OAuth 2.0]** option and fill in the following fields:

* **[!UICONTROL Azure tenant]** - Azure ID (or Directory (tenant) ID) can be found in the **Essentials** drop-down of your application overview in the Azure portal.

* **[!UICONTROL Azure Client ID]** - Client ID (or Application (client) ID) can be found in the **Essentials** drop-down of your application overview in the Azure portal.

* **[!UICONTROL Azure Client secret]** - Client secret ID can be found in the **Client secrets** column from the **Certificates & secrets** menu of your application in the Azure portal.

* **[!UICONTROL Azure Redirect URL]** - Redirect URL can be found in the **Authentication** menu of your application in the Azure portal. It should end with the following syntax `nl/jsp/oauth.jsp`, e.g. `https://redirect.adobe.net/nl/jsp/oauth.jsp`.

After entering your credentials, click **[!UICONTROL Setup the connection]** to finish your external account configuration.

### Routing {#routing}

The **[!UICONTROL Routing]** external account allows you to configure each channel available in Adobe Campaign depending on the packages installed.

Learn more about external account management and delivery execution in [Split delivery execution](../architecture/architecture.md#split).

### Execution instance {#execution-instance}

In the context of transactional messaging, the execution instance is linked to the control instance and connects them. Transactional message templates are deployed to the execution instance. Learn more about Message Center architecture in [Message Center architecture](../architecture/architecture.md#transac-msg-archi).

## Access to External Systems external accounts {#external-syst-external-accounts}

### Federated Data Access (FDA) {#fda-external-accounts}

The **External database** type external account is used to connect to an external database via Federated Data Access (FDA). Learn more about Federated Data Access (FDA) option in [Work with Campaign and External databases (FDA)](../connect/fda.md).

>[!NOTE]
>
>External databases compatible with Adobe Campaign v8 are listed in the [Compatibility matrix](../start/compatibility-matrix.md). FDA connections use ODBC drivers; with Adobe Campaign Managed Cloud Services, the ODBC driver and external account configuration are set up by Adobe.

External account configuration settings depend on the database engine. With Adobe Campaign Managed Cloud Services, external account configuration is performed by Adobe.

For Campaign Web user interface (v8), refer to:

* [Create an external account](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/create-external-account){target="_blank"}
* [External database accounts](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database){target="_blank"}

The Campaign Web UI page provides a more comprehensive list of **External database** provider types, including:

* **[Amazon Redshift](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift){target="_blank"}** / **[Amazon Redshift (legacy)](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift-legacy){target="_blank"}** - Connect Campaign to AWS Redshift cloud data warehouse environments.
* **[Azure Synapse Analytics](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#azure-synapse-analytics){target="_blank"}** - Connect Campaign to Microsoft Azure Synapse dedicated SQL pools.
* **[Databricks](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#databricks){target="_blank"}** - Connect Campaign to Databricks SQL and lakehouse workloads.
* **[Google BigQuery](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#google-bigquery){target="_blank"}** - Connect Campaign to Google Cloud BigQuery analytics datasets.
* **[Microsoft SQL Server](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#microsoft-sql-server){target="_blank"}** - Connect Campaign to on-premise or hosted SQL Server databases.
* **[MySQL](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#mysql){target="_blank"}** - Connect Campaign to MySQL databases for federated queries and workflows.
* **[Netezza](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#netezza){target="_blank"}** - Connect Campaign to IBM Netezza / Performance Server systems.
* **[ODBC (Sybase ASE, Sybase IQ)](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#odbc-sybase-ase-sybase-iq){target="_blank"}** - Connect Campaign through ODBC to Sybase database engines.
* **[HTTP relay to remote database](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#http-relay-to-remote-database){target="_blank"}** - Connect through an HTTP relay endpoint to a remote database.
* **[Oracle](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#oracle){target="_blank"}** - Connect Campaign to Oracle databases for federated access use cases.
* **[PostgreSQL](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#postgresql){target="_blank"}** - Connect Campaign to PostgreSQL databases using FDA external accounts.
* **[SAP HANA](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#sap-hana){target="_blank"}** - Connect Campaign to SAP HANA in-memory database environments.
* **[Snowflake](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#snowflake){target="_blank"}** - Connect Campaign to Snowflake cloud data platform environments.
* **[Teradata](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#teradata){target="_blank"}** - Connect Campaign to Teradata enterprise data warehouse systems.
* **[Vertica Analytics](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#vertica-analytics){target="_blank"}** - Connect Campaign to OpenText Vertica analytics databases.
* **[Microsoft Fabric](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#fabric){target="_blank"}** - Connect Campaign to Microsoft Fabric SQL and storage services.

For legacy client-console details and additional references, see [Adobe Campaign Classic v7 documentation](https://experienceleague.adobe.com/en/docs/campaign-classic/using/installing-campaign-classic/accessing-external-database/external-accounts){target="_blank"}.

#### Databricks external account {#databricks-external-accounts}

The Databricks FDA connection uses the Databricks ODBC driver. Starting with Campaign v8.9.1, Databricks external accounts support OAuth2 authentication via service principal (non-interactive client credentials flow), providing secure authentication for federated data access.

Learn more about service principals in [Microsoft documentation](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals){target="_blank"}.

To configure OAuth2 authentication via service principal in Campaign:

1. The Databricks workspace administrator enables service principals on the Databricks workspace and generates credentials. To authorize access to your Azure Databricks resources with OAuth, create an OAuth secret (used to generate OAuth access tokens for authentication).
2. In Adobe Campaign, create or edit a Databricks external account and open the **OAuth** tab.
3. Paste the credentials into the fields of the OAuth tab of the Databricks external account.
4. Use **[!UICONTROL Test the connection]** to validate the configuration.

#### Snowflake external account {#snowflake-external-accounts}

The Snowflake FDA connection uses the Snowflake ODBC driver. Starting Campaign v8.9.1, Snowflake external accounts support OAuth2 authentication, providing secure authentication for federated data access.

Learn more about OAuth in Snowflake in the [Snowflake documentation](https://docs.snowflake.com/en/user-guide/oauth-intro){target="_blank"}.

First, you need to perform the following steps on Snowflake:

1. Before configuring your Snowflake external account using OAuth 2.0, you first need to create an OAuth Security Integration in Snowflake. The **ACCOUNTADMIN** role is required to create the security integration.

   Learn more about creating OAuth Security Integration in the [Snowflake documentation](https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-oauth-snowflake){target="_blank"}.

1. You can then query the Client ID and Client Secret using:

   ```sql
   select system$show_oauth_client_secrets('OAUTH_INTEGRATION_ABC'); // use uppercase letters
   ```

To configure OAuth2 authentication in Campaign, follow these steps:

1. In Adobe Campaign, create or edit a Snowflake external account and check the **[!UICONTROL Use OAuth 2.0]** option.

1. Set the server, database and schema and open the **[!UICONTROL OAuth]** tab.

1. Set the **[!UICONTROL Client ID]**, **[!UICONTROL Client Secret]** and **[!UICONTROL Redirect URL]** security integration parameters. These parameters are obtained from your Snowflake OAuth Security Integration. Refer to the [Snowflake documentation](https://docs.snowflake.com/en/user-guide/oauth-custom){target="_blank"}.

1. Click **[!UICONTROL Proceed to Sign in]** to perform manual login. A new browser window will open where you will be prompted to enter your Snowflake user credentials.

1. After completing the authentication process, the account is authenticated for the number of days defined in your Snowflake OAuth Security Integration (using the `OAUTH_REFRESH_TOKEN_VALIDITY` parameter). The refresh token is stored in the external account.

>[!CAUTION]
>
>Note that the redirect URL should always target `oauth.jsp` on your Campaign application server machine over HTTPS (port 443). Also, server domains with underscores are not supported when using OAuth. Use server domains without underscores if you intend to use OAuth.

### X (formerly known as Twitter) {#twitter-external-account}

The **Twitter** type external account is used to connect Campaign to your X account, to post messages on your behalf. Learn more about X integration in [Work with Campaign and X (Twitter)](../connect/ac-tw.md).

## Adobe solution integration external accounts {#adobe-integration-external-accounts}

* **Adobe Experience Cloud** - The **[!UICONTROL Adobe Experience Cloud]** external account is used to implement Adobe Identity Management Service (IMS) to connect to Adobe Campaign. Learn more about Adobe Identity Management Service (IMS) in [Log on to Adobe Campaign](../start/connect.md#logon-to-ac).

* **Web Analytics** - The **[!UICONTROL Web Analytics (Adobe Analytics)]** external account is used to configure data transfer from Adobe Analytics to Adobe Campaign. Learn more about Adobe Campaign - Adobe Analytics integration in [Work with Campaign and Adobe Analytics](../connect/ac-aa.md).

* **Adobe Experience Manager** - The **[!UICONTROL AEM]** external account allows you to manage the content of your email deliveries as well as your forms directly in Adobe Experience Manager. Learn more about Adobe Campaign - Adobe Experience Manager integration in [Work with Campaign and Adobe Experience Manager](../connect/ac-aem.md).


## CRM Connector external accounts {#crm-external-accounts}

* **Microsoft Dynamics CRM** -  The **[!UICONTROL Microsoft Dynamics CRM]** external account allows you to import and export Microsoft Dynamics data into Adobe Campaign. Learn more about Adobe Campaign - Microsoft Dynamics CRM integration in [Work with Campaign and Microsoft Dynamics](../connect/ac-ms-dyn.md).

* **Salesforce.com** - The **[!UICONTROL Salesforce CRM]** external account allows you to import and export Salesforce data into Adobe Campaign. Learn more about Adobe Campaign - Salesforce.com CRM integration in [Work with Campaign and SFDC](../connect/ac-sfdc.md).

## Transfer data external accounts {#transfer-data-external-accounts}

These external accounts can be used to import or export data to Adobe Campaign using a **[!UICONTROL Transfer file]** workflow activity. Learn more about **File transfer** in workflows in [this page](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html){target="_blank"}.

* **FTP and SFTP** - The **FTP** external account lets you configure and test access to a server outside of Adobe Campaign. To set up connections with external systems such as SFTP or FTP servers used for file transfers, you can create your own external accounts.

    To do so, specify in this external account the address and credentials used to establish the connection to the SFTP or FTP server.

    >[!NOTE]
    >
    >Starting from release 8.5, you can now securely authenticate using a private key when configuring your SFTP external account. [Learn more on key management](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/key-management.html){target="_blank"}.

* **Amazon Simple Storage Service (S3)** - The **AWS S3** connector can be used to import or export data to Adobe Campaign using a **[!UICONTROL Transfer file]** workflow activity. When setting up this external account, you need to provide the following details:

    * **[!UICONTROL AWS S3 Account Server]**: URL of your server, in the form `<S3bucket name>.s3.amazonaws.com/<s3object path>`.

    * **[!UICONTROL AWS access key ID]**: Learn how to find your AWS access key ID in [Amazon documentation](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}.

    * **[!UICONTROL Secret access key to AWS]**: Learn how to find your secret access key to AWS in [Amazon documentation](https://aws.amazon.com/fr/blogs/security/wheres-my-secret-access-key/){target="_blank"}.

    * **[!UICONTROL AWS Region]**: Learn more on AWS regions in [Amazon documentation](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/){target="_blank"}.

    * The **[!UICONTROL Use server-side encryption]** checkbox allows you to store your file in S3 encrypted mode. Learn how to find the access key ID and secret access key in [Amazon documentation](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}.

* **Azure Blob Storage** - The **Azure** external account can be used to import or export data to Adobe Campaign using a **[!UICONTROL Transfer file]** workflow activity. To configure the **Azure** external account to work with Adobe Campaign, you need to provide the following details:

    * **[!UICONTROL Server]**: URL of your Azure Blob storage server.

    * **[!UICONTROL Encryption]**: Type of encryption: **[!UICONTROL None]** or **[!UICONTROL SSL]**.

    * **[!UICONTROL Access key]**: Learn how to find your **[!UICONTROL Access key]** in [Microsoft documentation](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage?tabs=azure-portal){target="_blank"}.

    >[!NOTE]
    >
    >Azure Blob Storage filters files by name prefix, not by pattern. A trailing asterisk (`*`) in a file mask is removed, so `TEST_EXPORT_AZURE_*` matches all files that start with `TEST_EXPORT_AZURE_`. Characters after the asterisk, such as in `TEST_EXPORT_AZURE_*.csv`, are not supported. [Learn more in Microsoft documentation](https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs){target="_blank"}.

* **Microsoft Fabric** - The **Microsoft Fabric** external account allows you to import and export data between Microsoft Fabric and Adobe Campaign using the **[!UICONTROL Transfer file]** workflow activity. To configure this integration, provide the following details:

    * **[!UICONTROL Server]**: URL of your Microsoft Fabric storage server.

    * **[!UICONTROL Application ID]**: The unique identifier of the application used to authenticate and access Microsoft Fabric resources.

    * **[!UICONTROL Client secret]**: The authentication key or password associated with the application, required to securely connect to Microsoft Fabric.
