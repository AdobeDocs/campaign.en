---
product: campaign
title: Customize the emoticon list
description: Learn how to customize the emoticon list when using Adobe Campaign
feature: Email, Push
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 8a714eef-ea72-48f3-86d9-5a98b8ddcc6f
TQID: 'https://experienceleague.adobe.com/sCGiJu4peYEbt4i-NnuvOpfQp0WkG-iho-xz-4HNuvg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Customize the emoticon list {#customize-emoticons}

>[!BEGINSHADEBOX]

**On this page:** Learn how to add a new emoticon to the Emoticon list enumeration and choose its display order so that you can make additional emoticons available in the Insert emoticon window of your deliveries.

>[!ENDSHADEBOX]

The emoticon list displayed in the pop-up is ruled by an enumeration which allows you to display values in a list to restrict the choices that the user has for a given field.
The emoticon list order can be customized, you can also add other emoticons to your list.

Note that emoticons are only available for email and push. For more on this refer to this [section](defining-the-email-content.md#inserting-emoticons).


## Adding a new emoticon {#add-new-emoticon}

>[!CAUTION]
>
>The emoticon list cannot display more than 81 entries.

1. Choose your new emoticon to add from this [page](https://unicode.org/emoji/charts/full-emoji-list.html). Note that it has to be compatible with the different platforms such as browser and OS.

1. From the **[!UICONTROL Explorer]**, select **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Enumerations]** and click the **[!UICONTROL Emoticon list]** out-of-the-box enumeration.

    >[!NOTE]
    >
    >Out-of-the-box enumerations can only be managed by an administrator of your Adobe Campaign Classic console.

    ![Explorer with Administration, Platform and Enumerations selected, and the Emoticon list enumeration highlighted](assets/emoticon_1.png)

1. Click **[!UICONTROL Add]**.

1. Fill in the fields:

    * **[!UICONTROL U+]**: Code of your new emoticon. You can find the list of emoticons' codes in this [page](https://unicode.org/emoji/charts/full-emoji-list.html).
    To avoid compatibility issues, we advise you to choose emoticons which are supported on browsers and on every operating system.

    * **[!UICONTROL Label]**: Label of your new emoticon.

     ![Enumeration value dialog with the U+ code and Label fields for a new emoticon](assets/emoticon_5.png)

1. Click **[!UICONTROL Ok]** then **[!UICONTROL Save]** when your configuration is finished.
    Your new emoticon will be automatically placed in the store.

1. To display it in the **[!UICONTROL Insert emoticon]** window of your deliveries, select your newly created emoticon by double-clicking it.

1. Choose in the **[!UICONTROL Display order]** drop-down in which order your new emoticon will be displayed. Note that by selecting an already assigned display order the existing emoticon will be automatically moved to the store.

    <br>In this example, we chose the display order number 61 which means that if an entry already had this order it will automatically be moved to the store and our new entry will take its place in the enumeration list.

    ![Enumeration value dialog with U+ code, Label and the Display order field set to 61](assets/emoticon_2.png)

1. Your new emoticon has now been added to the **[!UICONTROL Insert emoticon list]** out-of-the-box enumeration. You can change its **[!UICONTROL Display order]** at any time or move it to the store if you do not need it anymore.

1. For your changes to be taken into account, disconnect then reconnect from Adobe Campaign Classic. If your new emoticon still doesn't appear in the **[!UICONTROL Insert emoticon]** pop-up window, you might need to clear your cache. To do this, use **[!UICONTROL File > Clear the local cache]** menu.

1. Your new emoticon can now be found in your deliveries in the **[!UICONTROL Insert emoticon]** pop-up window in the 61st position as configured in the previous steps. For more information on how to use emoticons in your deliveries, refer to this [section](defining-the-email-content.md#inserting-emoticons).

    ![Insert emoticon pop-up window with the new emoticon added in the last position](assets/emoticon_4.png)

1. If the following emoticons appear in your **[!UICONTROL Insert emoticon]** pop-up window, this means that they were not correctly configured. Check if your **[!UICONTROL U+]** code or **[!UICONTROL Display order]** is correct in the **[!UICONTROL Emoticon list]**.

    ![Insert emoticon pop-up window with two red cross icons marking incorrectly configured emoticons](assets/emoticon_6.png)
