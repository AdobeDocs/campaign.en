---
product: campaign
title: Present an offer (inbound interaction)
description: Learn how to present the best offer using Campaign Interaction module
feature: Interaction, Offers
role: User, Admin
exl-id: d0137fa7-3d04-4205-b49c-46973e45a5b8
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/aC-hN1JwwFkuGc6ZNV0M3uHpM7LcXTHpyC9wCbxKziQ'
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
---
# Present the best offer{#interaction-present-offers}

Offers can be presented on various offer spaces using [an inbound or outbound channel](interaction-architecture.md#interaction-types). This chapter details some specific features for inbound channels.

![Inbound flow: browse a site, identify the visitor by cookie or login, Offer Engine picks the best offer from the catalog](assets/inbound-interactions.png)

In order for an offer to be selected by the Offer engine, it has to be approved and be available in a live environment.

For more on this, refer to [Approving offer content](approving-and-activating-an-offer.md#approving-offer-content).

In the context of an inbound contact, the user who is browsing the page can be identified by the website or not. The Offer engine presents different offers for identified profiles and for anonymous profiles.

Before being able to present offers on an inbound channel, you must configure the Offer engine call where you would like the offers to be presented. In most cases for an inbound interaction, this is the Web page.

>[!NOTE]
>
>For inbound interactions, you must specifically configure the Offer engine to present and update one or several offers.
>
>You also have to enable unitary mode on your offer spaces. For more on this, refer to [Campaign Interaction Offer spaces](interaction-offer-spaces.md).
