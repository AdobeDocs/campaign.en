---
title: Share audiences with Adobe Experience Cloud solutions
description: Learn how to share audiences with Adobe Experience Cloud solutions
feature: Audiences
role: User
level: Beginner
hide: true
exl-id: c4d30771-db5e-40be-8af6-50f0fab9f9af
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/Q7eY7lPXlHWEcaj-Hx4Bbqj-hwzMvrlxGGYeN5AxzRE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
---
# Share audiences with [!DNL Adobe CX Enterprise] solutions{#shared-audiences}


>[!CAUTION]
>
>To share audiences with Adobe CX Enterprise solutions, you need to implement the Adobe Identity Management System (IMS). [Learn more about connecting with an Adobe ID](connect.md).

With Adobe Campaign, you can share audiences and segments with Adobe CX Enterprise services. Two options are available:

* **Option 1: Adobe Experience Platform Sources and Destinations.** Send Adobe Experience Platform segment data to Adobe Campaign. To implement this integration, you need to connect your Real-Time Customer Data Platform (RTCDP) to Campaign. [Learn more in this section](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html){target="_blank"}
* **Option 2: Adobe People core service or Adobe Audience Manager.** Integrate **Adobe Campaign** with **People core service** or Adobe Audience Manager. You will then be able to:

    * Import shared audiences/segments from different [!DNL CX Enterprise] solutions into Adobe Campaign. Audiences can be imported via lists in Adobe Campaign.
    * Export lists in the form of [!DNL CX Enterprise] shared audiences. These audiences can be used in the different [!DNL CX Enterprise] solutions that you use. Audiences can be exported after targeting in a workflow, using a dedicated **[!UICONTROL Update shared audience]** activity.

This integration supports two types of Adobe Experience Cloud IDs:

* **Visitor ID**: this type of identifier reconciles Adobe Experience Cloud visitors with Adobe Campaign recipients.
* **Declared ID**: this type of identifier reconciles all types of data with elements from the Adobe Campaign database. It is represented in Adobe Campaign as a predefined reconciliation key.

    >[!NOTE]
    >
    > Declared ID data source can now also be used with People core service integration.
    >
    >If you are using the People core service integration and want to add the Audience Manager integration, you will need the help of an Adobe Audience Manager consultant's to avoid losing all of the ID syncs collected when transitioning to using this Declared ID data source in an Adobe Audience Manager context.

See:

[Adobe Audience Manager documentation](https://experienceleague.adobe.com/docs/experience-cloud-kcs/kbarticles/KA-16471.html){target="_blank"}

[Adobe Experience Cloud Central Interface Components Guide](https://experienceleague.adobe.com/docs/core-services/interface/services/audiences/audience-library.html){target="_blank"}

