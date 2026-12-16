---
title: Work with Campaign Interaction environments
description: Learn how to create environments for Campaign Interaction
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 31f38870-1781-4185-9022-d4fd6a31c94a
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/SQgbIgxLE5Ef10i6wI07XBeEgBsTpxpMrFIMjgv5Lwo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Work with environments{#work-with-environments}

>[!BEGINSHADEBOX]

**On this page:** Learn how Design and Live environments work and how to create an environment for anonymous interactions so that different offers are made available to the contact depending on whether this contact is identified or not.

>[!ENDSHADEBOX]

## Live and Design environments{#live-design-environments}

Interaction operates with two types of offer environments:

* **[!UICONTROL Design]** offer environments that include offers that are being edited and can be altered. These offers haven't been through the approval cycle and aren't delivered to contacts.
* **[!UICONTROL Live]** offer environments that include approved offers as they are presented to contacts. The offers in this environment are read-only.

![Explorer tree with design and live offer environments, each with offer spaces and administration folders.](assets/offer_environments_overview_001.png)

Each **[!UICONTROL Design]** environment is linked to a **[!UICONTROL Live]** environment. When an offer is complete, its content and eligibility rules are subjected to an approval cycle. Once this cycle is complete, the concerned offer is automatically deployed to the **[!UICONTROL Live]** environment. From this moment on, it will be available for delivery.

By default, Campaign comes with a **[!UICONTROL Design]** environment and a **[!UICONTROL Live]** environment linked to it. Both environments are pre-configured to target the [built-in recipient table](../dev/datamodel.md#ootb-profiles).

>[!NOTE]
>
>To target the recipient table, you need to use the target mapping assistant to create the environments. [Learn more](#creating-an-offer-environment).

![Design environment General tab with the Design type and its Linked live environment field highlighted.](assets/offer_environments_overview_002.png)

Delivery managers can only view the **[!UICONTROL Live]** environment and leverage offers to deliver them. Offer managers can view and use the **[!UICONTROL Design]** environment, and view the **[!UICONTROL Live]** environment. [Learn more](interaction-operators.md)

## Create an environment for anonymous interactions{#create-an-offer-environment}

By default, Campaign comes with a built-in environment to target the recipient table (identified offers). To target another table, such as anonymous profiles visiting your website for inbound interactions, you need to update your configuration.

Follow the steps below:

1. Browse to **[!UICONTROL Administration]** > **[!UICONTROL Campaign management]** > **[!UICONTROL Target mappings]**, right-click the target mapping you want to use and select **[!UICONTROL Actions]** > **[!UICONTROL Modify the options of the targeting dimension]**.

   ![Target mappings list with the Actions menu and Modify the options of the targeting dimension selected.](assets/offer_env_anonymous_001.png)

1. Click **[!UICONTROL Next]**, select the **[!UICONTROL Generate a storage schema for propositions]** option and click **[!UICONTROL Save]**.

   ![Extensions step of the wizard with Generate a storage schema for propositions selected.](assets/offer_env_anonymous_002.png)

   >[!NOTE]
   >
   >If the option is already checked, uncheck it then recheck it.

1. Adobe Campaign creates two environments - **[!UICONTROL Design]** and **[!UICONTROL Live]** - with targeting information from the previously enabled target mapping. The environment is preconfigured with the targeting information.
   
  If you have activated **[!UICONTROL Visitor]** mapping, the **[!UICONTROL Environment dedicated to incoming anonymous interactions]** box is automatically checked in the environment's **[!UICONTROL General]** tab.

   This option lets you activate anonymous interaction specific functions, particularly when configuring environment offer spaces. You can also configure options that allow you to switch from an "identified" environment to an "anonymous" environment.

   For example, you can link a recipient environment offer space (identified contact) with an offer space that matches a visitor environment (unidentified contact). In this way, different offers will be made available to the contact depending on whether this contact is identified or not. For more on this, refer to [Creating offer spaces](interaction-offer-spaces.md).

   ![Visitors design and live environments, with the option dedicated to incoming anonymous interactions checked.](assets/offer_env_anonymous_003.png)

>[!NOTE]
>
>For more information on anonymous interactions on an inbound channel, refer to [Anonymous interactions](anonymous-interactions.md).
