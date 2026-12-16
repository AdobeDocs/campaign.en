---
product: campaign
title: Inbound Emails
description: Learn more about the Inbound Emails workflow activity
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 6cc2c415-1886-4f31-8020-dbaf97a3cc43
TQID: 'https://experienceleague.adobe.com/5Kmhzi-ZkvEhkzJr6LGk-wPo8EPWsbUOjHwPymcNGtA'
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
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Inbound Emails{#inbound-emails}

>[!BEGINSHADEBOX]

**On this page:** Learn how to enter the POP3 server parameters, script the processing of each message, and set a schedule and expiration so that you can download and process email messages from a POP3 mail server.

>[!ENDSHADEBOX]

The **Inbound emails** activity lets you download and process email messages from a POP3 mail server.

![Inbound Emails activity dialog with the POP3 server, External account and Script fields](assets/email_rec_edit_1.png)

The first tab of the **Inbound Emails** activity lets you enter the parameters of the POP3 server and enter the script to be executed upon receipt of each message. The second tab lets you assign a schedule to the activity, and the third tab defines the activity expiration conditions.

1. **[!UICONTROL Inbound Emails]**

    * **[!UICONTROL Use an external account]**

      When this option is activated, you can select an external POP3 account instead of entering the connection parameters. The **[!UICONTROL External account]** field specifies the external POP3 account to be used to connect to the email service. This field is visible only if the 'Use an external account' option is enabled.

      If this option is not selected, you must specify the following parameters:
    
      ![POP3 server section with the POP3 server, POP3 account, Password and Port fields](assets/email_rec_edit_1b.png)

        * **[!UICONTROL POP3 server]**

          Name of the POP3 server.
        
        * **[!UICONTROL POP3 account]**

          Name of the user.
        
        * **[!UICONTROL Password]**

          User account password.
        
        * **[!UICONTROL Port]**

          POP3 connection port number. The default port is 110.

    * **[!UICONTROL Stop as soon as email is processed]**

      This option lets you process emails one by one. The activity activates its transition once only and then finishes processing, leaving unprocessed messages on the server.

1. **[!UICONTROL Script]**

   The script lets you process the message and perform various operations that depend on the content of the message. The script is executed for each message and can determine the operation to be performed on messages (leave or delete the message) and activation of the outbound transition.

   The return code must be one of the following values:

    * 1 - Deletes the message from the server and activates the outbound transition.
    * 2 - Leaves the message on the server and activates the outbound transition.
    * 3 - Deletes the message from the server.
    * 4 - Leaves the message on the server.

   The content of the message is accessible from the global **[!UICONTROL mailMessage]** variable.

1. **[!UICONTROL Schedule]**

   To define a schedule for the activity, click the **[!UICONTROL Scheduling]** tab and check **[!UICONTROL Plan execution]**. Click the **[!UICONTROL Change]** button to configure the schedule.

   Schedule configuration is the same as for the scheduling activity. Refer to [Scheduler](scheduler.md).

1. **[!UICONTROL Expiration]**

   You can define expiration delays via the **[!UICONTROL Expiration]** tab.

   ![Inbound Emails Expiration tab with the Expiration type list showing delay and expiration options](assets/email_rec_edit_3.png)

   Configuration is the same as for the scheduling activity. Refer to [Expirations](define-approvals.md).
