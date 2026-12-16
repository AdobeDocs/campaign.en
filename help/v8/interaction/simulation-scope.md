---
product: campaign
title: Simulation scope
description: Simulation scope
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: simulating-offers
exl-id: 4f6b3de2-3fdf-441d-925d-476e20e75c6f
TQID: 'https://experienceleague.adobe.com/mZ618bV3lzbXS09MXBXJxM5RizvMWl6lEgw0Bwb2bGI'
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
---
# Simulation scope{#simulation-scope}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set the mandatory settings in the Scope tab and add reporting axes in the Calculations tab so that you can enhance the simulation analysis.

>[!ENDSHADEBOX]

## Definition of the scope {#definition-of-the-scope}

Open the **[!UICONTROL Scope]** tab to choose your settings.

The following items are mandatory:

* Environment or offer category.
* Offer space.
* Contact date. Offers that are not eligible on the contact date are not taken into account.
* Target population.

  If you don't configure a filter on your target, the entire recipient table will be taken into account.

* Number of propositions to be simulated per target.

  The recipient will receive this many propositions. For example, if you enter 5, each recipient will receive a maximum of 5 offer propositions. 

  ![Simulation Scope tab with Contact date, Number of propositions and the Folder Great travellers target query](assets/offer_simulation_009.png)

To refine the offers to be taken into account for the simulation, you can add one or several themes (specified beforehand in the categories).

You can also choose to carry out the simulation on all the offers or only those that are online. Some filters allow you to alter your selection if you want to.

>[!NOTE]
>
>You must specify a contact date. This lets the interaction engine sort the offers in the selected environment or category. If no date is configured, the simulation will raise an error.

## Adding reporting axes {#adding-reporting-axes}

You can enhance the simulation analysis by adding reporting axes on the target or the offers themselves via the **[!UICONTROL Calculations]** tab.

To do this, click the **[!UICONTROL Add]** button and choose the appropriate fields. Axes will be used for calculating the simulation and are displayed in the analysis report. For more on this, refer to [Simulation tracking](simulation-tracking.md).

![Calculations tab with the Select an expression dialog choosing End date to add an offer reporting axis](assets/offer_simulation_011.png)
