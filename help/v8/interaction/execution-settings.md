---
product: campaign
title: Execution settings
description: Execution settings
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: simulating-offers
exl-id: e2dea4a0-9ed8-47b6-a16b-eeee653d2290
TQID: 'https://experienceleague.adobe.com/k2-e-laXDXtVyBJnoiyKAdNHKiS3nB-t1X1cEaqeudM'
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
---
# Execution settings{#execution-settings}

>[!BEGINSHADEBOX]

**On this page:** Learn how to schedule a simulation for a time of low activity based on priority and log SQL queries in the journal in order to optimize Adobe Campaign performance and detect possible malfunctions.

>[!ENDSHADEBOX]

When creating a simulation, you can specify execution settings if necessary. These settings let you execute the simulation during a time of low activity depending on its priority, or record SQL queries in the log. This stage is optional.

These settings can be changed later in the **[!UICONTROL General]** tab of the simulation window.

![General tab of a simulation with execution settings: low activity scheduling, SQL logging and Priority list.](assets/offer_simulation_008.png)

* **[!UICONTROL Schedule execution for a time of low activity]** : lets you schedule the simulation based on the chosen priority (Low, Average or High) in order to optimize Adobe Campaign performance.
* **[!UICONTROL Priority]** : this is the level applied to the simulation to schedule it. When the **[!UICONTROL Schedule execution for a time of low activity]** option is checked, the campaign processing workflow selects a time of low activity to start the campaign.
* **[!UICONTROL Log SQL queries in the journal]** : this functionality is for expert users only. It lets you add a tab to the log displaying SQL queries to detect possible malfunctions if the simulation finishes with errors.
