---
product: campaign
title: Content editor interface
description: Content editor interface
feature: Web Apps, Web Forms, Landing Pages, Email Design
version: Campaign v8, Campaign Classic v7
exl-id: cb76f3dc-7f3a-49de-89cb-c106865ecb17
TQID: 'https://experienceleague.adobe.com/azxivK9YlO8E7jQzYWJX-8BechsrZiY51DNy2q6n8bw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
---
# Content editor interface{#content-editor-interface}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use the editing window, global options, block options, and content toolbar so that you can view, modify and check the state of the content.

>[!ENDSHADEBOX]

## Editing window {#editing-window}

The DCE editing window is broken down into three different sections. They let you view, modify and check the state of the content.

![DCE editing window with three numbered sections: status message, content area and right options panel](assets/dce_decoupe_window_nb.png)

1. The **top** section is a display area for messages to the user. These messages indicate the status of the Web application or the delivery being created as well as warnings and error messages related to the content. For more on this, refer to [HTML content statuses](content-editing-best-practices.md#html-content-statuses).
1. The section to the **left** of the window is the area for editing content. From this area, the user can directly interact with the content using the pop-up toolbar: insert a link into an image, change the font, delete a field, etc. For more on this refer to [Editing forms](editing-content.md#editing-forms).
1. The section to the **right** of the window is the control panel area. This area groups the different options for the editor, particularly those related to configuring the page heading and general options for a block: add a border, link a database field with an input zone, access Web page properties, etc. For more on this, refer to the [Global options](#global-options) and [Editing content](editing-content.md) sections.

## Global options {#global-options}

The top right section of the editor lets you access global options allowing you to control the content currently being created.

![Top right of the editor with four global option icons above the block options panel](assets/dce_global_options.png)

It has four icons:

![Global option icons: Display / Hide blocks, Choose another content, Save as template and Properties of the page](assets/dce_icons_sidebar.png)

* The **Display/Hide blocks** icon lets you display blue frames around the content blocks (corresponding to the `<div>` HTML tag).

* The **Choose another content** icon lets the user load new content from a template (existing template or out-of-the-box template).

  ![Choose a content dialog with From a file and available templates such as Contact and Clickthrough](assets/dce_popup_templatechoice.png)

  >[!CAUTION]
  >
  >The selected content replaces the current content.

* The **Save as template** icon lets you save the current content as a template. You must enter the label and internal name for the template. Templates are stored in the **[!UICONTROL Resources > Templates > Content templates]** node.

  ![Save as a template dialog with the Label, Internal name and Folder fields](assets/dce_popup_savetemplate.png)

  Once saved, the template is available and can be selected when creating new content.

  ![Email delivery HTML content tab with the saved Music & Arts template available among the content templates](assets/dce_create_fromtemplate.png)

* The **Page properties** icon lets you select content information at the top of the HTML page.

  ![Properties of the page dialog with Title, Key words and Description fields for the HTML page header](assets/dce_popup_headerhtml.png)

  >[!NOTE]
  >
  >This information corresponds to the **`<title>`** and **`<meta>`** HTML tags on the page.
  >
  >The key words must be separated by commas. 

## Block options {#block-options}

The section to the right of the editor groups the main options which allow you to act upon the content. To display these options, you must select a block: the nature of these options depends on the block selected.

![Right section of the editor with the Block options: Visibility condition, Borders and Background color](assets/dce_right_section.png)

You can:

* Determine the display for one or several blocks, refer to [Defining a visibility condition](editing-content.md#defining-a-visibility-condition),
* Define the borders and frames, refer to [Adding a border and background](editing-content.md#adding-a-border-and-background),
* Define image attributes (size, caption), refer to [Editing image properties](editing-content.md#editing-image-properties),
* Link the database to a form element (input zone, checkbox), refer to [Changing the data properties for a form](editing-content.md#changing-the-data-properties-for-a-form),
* Make a part of a form mandatory, refer to [Changing the data properties for a form](editing-content.md#changing-the-data-properties-for-a-form),
* Define an action for a button, refer to [Adding an action to a button](editing-content.md#adding-an-action-to-a-button).

## Content toolbar {#content-toolbar}

The toolbar is a **pop-up element** of the DCE interface that presents different functions according to the selected block.

>[!CAUTION]
>
>Certain toolbar functions let you format the HTML content. However, if the page contains a CSS style sheet, the **instructions** from the style sheet may prove to take **priority** over the instructions specified with the toolbar.
