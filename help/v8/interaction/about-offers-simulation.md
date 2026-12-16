---
product: campaign
title: About offers simulation
description: About offers simulation
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
exl-id: facaa88e-1fa2-4189-9d8f-348aaef3e235
TQID: 'https://experienceleague.adobe.com/034-CFbQIFVm9QiSpDyRHlVsIrF46NSqKMwp-Gm3-mc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
---
# About offers simulation{#about-offers-simulation}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create a simulation with execution settings, a scope, and reporting axes so that you can test and refine offer propositions without over or under soliciting a target.

>[!ENDSHADEBOX]

The **Simulation** module lets you test the distribution of offers belonging to a category or an environment before sending your proposition to recipients.

Simulation takes into account the contexts and eligibility rules previously applied to offers (refer to [Offer catalog overview](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/offers/interaction-offer-catalog){target="_blank"} (Campaign v8 documentation)), as well as their presentation rules (refer to [Managing offer presentation](managing-offer-presentation.md)). This lets you test and refine various versions of your offer proposition without actually using an offer or over/under soliciting a target, since simulation has no impact on the targeted recipients.

To learn how to simulate an offer, read the steps below.

![Play video](assets/how-to-video.png) You can also watch this [video](https://helpx.adobe.com/campaign/classic/how-to/simulate-offer-in-acv6.html?playlist=/ccx/v1/collection/product/campaign/classic/segment/digital-marketers/explevel/intermediate/applaunch/introduction/collection.ccx.js&ref=helpx.adobe.com).

## Main steps for creating a simulation {#main-steps-for-creating-a-simulation}

To run a simulation of your offers, apply the following steps:

1. In the **[!UICONTROL Profiles and Targets]** tab, click the **[!UICONTROL Simulations]** link, then click the **[!UICONTROL Create]** button.

   ![Simulations list with the Create button opening the New offer simulation dialog with template, label and folder](assets/offer_simulation_001.png)

1. Save and edit the simulation which you have just created.
1. Go to the **[!UICONTROL Edit]** tab and specify the execution settings.

   For more on this, refer to [Execution settings](execution-settings.md).

   ![Simulation General tab, Execution settings: low activity scheduling, SQL logging and Priority list](assets/offer_simulation_003.png)

   >[!NOTE]
   >
   >Execution settings are only available if you are using Interaction with Campaign.

1. Specify the simulation scope.

   For more on this, refer to [Definition of the scope](simulation-scope.md#definition-of-the-scope).

   ![Simulation Scope tab with environment, offer space, contact date, propositions and the Folder Great travellers target](assets/offer_simulation_004.png)

1. Add reporting axes to enhance the **[!UICONTROL Offer distribution by rank]** report (optional).

   For more on this, refer to [Adding reporting axes](simulation-scope.md#adding-reporting-axes).

   ![Simulation Calculations tab with reporting axes on the target and on the offers, and the Add button](assets/offer_simulation_005.png)

1. Click **[!UICONTROL Save]** to record the simulation settings.
1. Start the simulation via the dashboard.

   ![Simulation dashboard with the Start simulation button highlighted](assets/offer_simulation_006.png)

1. Check the simulation result and display the analysis report.

   For more on this, refer to [Simulation tracking](simulation-tracking.md).

   ![Results tab and Breakdown of offers by rank report with offer ranking table and pie chart](assets/offer_simulation_007.png)
