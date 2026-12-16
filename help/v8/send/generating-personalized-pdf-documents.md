---
product: campaign
title: Generate personalized PDF documents
description: Learn how to generate personalized PDF documents
feature: Personalization
role: User
version: Campaign v8, Campaign Classic v7
exl-id: f4a329e3-70d2-43cd-a04a-0bbd5e3ca390
TQID: 'https://experienceleague.adobe.com/qfSKBHeQUkAYJb-PSeTxYMxGp-WicmITitT9qh8tHBs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
---
# Generate personalized PDF documents{#generating-personalized-pdf-documents}

>[!BEGINSHADEBOX]

**On this page:** Learn how to generate variable PDF documents for email attachments, build dynamic tables, and insert external images so that you can personalize documents with the same JavaScript functionalities as for email personalization.

>[!ENDSHADEBOX]

## About variable PDF documents {#about-variable-pdf-documents}

Adobe Campaign lets you generate variable PDF documents for email attachments from LibreOffice or Microsoft Word documents.

The following extensions are supported: ".docx", ".doc", and ".odt".

To personalize your documents, the same JavaScript functionalities as for email personalization are available.

You need to activate the **[!UICONTROL "The content of the file is personalized and converted to PDF during the delivery of each message"]** option. This option is accessible when you attach the file to the delivery email. For more on attaching a calculated file, refer to the [Campaign v8 documentation](attaching-files.md).

To generate dynamic tables or include images via a URL, you need to follow a specific process.

## Generate dynamic tables {#generating-dynamic-tables}

The procedure for generating dynamic tables is as follows:

* Create a table with three lines and as many columns as necessary, then configure its layout (borders, etc.).
* Place your cursor on the table and click the **[!UICONTROL Table > Table properties]** menu. Go to the **[!UICONTROL Table]** tab and enter a name beginning with **NlJsTable**.
* In the first cell of the first line, define a loop ("for", for example) that enables iteration on the values you want to display in the table.
* In each cell of the second line of the table, insert scripts that return the values to display.
* Close the loop in the third and last line of the table.

## Insert external images {#inserting-external-images}

>[!IMPORTANT]
>
>Release 8.9.3 includes an update to the external URL allow list. Make sure the domains used for external images in your attachments are added to your instance's approved allow list so that resources continue to load without interruption. As a Campaign Administrator, use the Control Panel to add and manage allow-listed URLs. See [Add URL permissions](https://experienceleague.adobe.com/en/docs/control-panel/using/instances-settings/url-permissions){target="_blank"} for steps.

The insertion of external images is useful if, for instance, you want to personalize a document with an image whose URL is entered in a field of the recipient.

To do this, you need to configure a personalization block, then include a call to the personalization block in the attachment.

**Example: insert a personalized logo depending on the recipient's country**

**Step 1: create the attachment:**

* Insert the call to the personalization block: **<%@ include view="blockname" %>**.
* Insert your content (personalized or not) into the body of the file.

**Step 2: create the personalization block:**

* Go to the **[!UICONTROL Resources > Campaign management > Personalization blocks]** menu of the Adobe Campaign console.
* Create a new "My Logo" personalization block with "My_Logo" as an internal name.
* Click on the **[!UICONTROL Advanced parameters...]** link then check the **[!UICONTROL "The content of the block is included in an attachment"]** option. This lets you copy the definition of the personalization block directly into the content of the OpenOffice file.

  ![My Logo personalization block with its content type and the OpenOffice XML definition in the editor](assets/s_ncs_pdf_bloc_option.png)

  You need to differentiate two types of declarations within the personalization block:

  * The Adobe Campaign code of the personalization fields for which the "open" and "closed" chevrons must be replaced with escape characters (respectively `&lt;` and `&gt;`).
  * The entire OpenOffice XML code will be copied into the OpenOffice document.

In the example, the personalization block looks like this:

```html
<% if (recipient.country.label == "Germany") { %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_germany.png />
</draw:frame>
<% } else
if (recipient.country.label == "USA")
{ %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_USA.png />
</draw:frame>
<% } %>
```

Depending on the recipient's country, personalization is visible in the document linked to the delivery:
