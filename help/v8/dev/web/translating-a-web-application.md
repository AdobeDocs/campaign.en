---
product: campaign
title: Translate a web application
description: Translate a web application
feature: Web Apps
version: Campaign v8, Campaign Classic v7
exl-id: 82c5c610-8161-4686-aa79-1b690e763765
TQID: 'https://experienceleague.adobe.com/AVV-TybR3s6d68N7DS0TSKBN46-etor1Ezhlaah-MJs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
---
# Translate a web application{#translating-a-web-application}

>[!BEGINSHADEBOX]

**On this page:** Learn how to flag HTML blocks in DCE, collect the strings to translate, and translate and approve them so that you can preview the translations by selecting the desired language.

>[!ENDSHADEBOX]

You can translate Web application pages created with the Adobe Campaign Digital content editor (DCE).

If you select at least one additional language via the **[!UICONTROL Localization]** tab in the **[!UICONTROL Properties]** of a Web application, a new option becomes available when adding an HTML content block in a page edited with DCE.

This option lets you indicate if the block content has to be translated or not.

Strings to be translated are collected the same way as the other strings of the Web application, via the **[!UICONTROL Translations]** tab of the application. For more on this, refer to [Translate a web form](translating-a-web-form.md).

To flag the strings to be translated:

1. Open a content page edited with DCE in a Web application.

   ![Web application editor with the Page activity highlighted in the Preloading, Page, Storage, End flow](assets/dce_translation_3.png)

1. Select an HTML block.
1. In the parameters block on the right, the **[!UICONTROL Localization]** option lets you flag the content of the selected block. By default, only the page title is to be translated.

   ![Block options with the Localization section and its Translate Yes/No toggle highlighted](assets/dce_translation_1.png)

   >[!NOTE]
   >
   >Strings must not exceed 1023 characters.

   There are three specific cases:

    * When the selected block contains several strings/blocks, it is flagged as a single string to be translated. The string then contains the HTML code of the elements inside this block.
    * When you want to flag a block that contains several strings and if at least one of these strings is already flagged, a warning is displayed. You can then remove the flag from the isolated string and add the entire block.
    
      ![Grouping confirmation dialog warning that the block already contains 2 elements to be translated](assets/dce_translation_4.png)

    * When you want to remove the flag from a string contained in a block which is already flagged, you cannot directly modify the string translation option. However, you can access the block containing the string in order to change it.
    
      ![Localization section warning that the element is already in a block to be translated, with a Select block button](assets/dce_translation_2.png)

1. Once you have finished flagging the strings, go back to the Web application and select the **[!UICONTROL Translations]** tab.
1. Select **[!UICONTROL Collect the strings to translate]**. The strings flagged in DCE are added to the Web application's strings.

   >[!NOTE]
   >
   >Once the strings have been collected, they will not be removed from the list if you remove the translation flag in DCE. This allows you to keep them in the translation memory.

1. Translate and approve the strings.

   You can then preview the translations by selecting the desired language from the **[!UICONTROL Preview]** tab in the Web application.
