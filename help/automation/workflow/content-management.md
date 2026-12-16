---
product: campaign
title: Content Management
description: Content Management
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9b225f78-1959-4e4f-aa4e-ff8a63051154
TQID: 'https://experienceleague.adobe.com/7owt-TM494cZq-Knz55qMpCAAtGhlpaKOlf2iXXeqo4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
---
# Content Management{#content-management}

>[!BEGINSHADEBOX]

**On this page:** Learn how to select content, update its subject or XML content, and save or generate it so that you can create and manipulate content and generate files based on this content.

>[!ENDSHADEBOX]

A **Content management** activity lets you create and manipulate a content and generate files based on this content. This content can then be delivered via a 'Delivery' activity.

>[!CAUTION]
>
>Content management is an optional Adobe Campaign module. Please check your license agreement.

>[!NOTE]
>
>Adobe Campaign Web User Interface allows you to use Content fragments for your content. It allows marketing users to prebuild multiple custom content blocks, thanks to reusable components that can be referenced in one or more messages, allowing you to quickly assemble message contents in an improved design process. To learn more about Content fragments, please refer to the [Adobe Campaign Web UI documentation.](https://experienceleague.adobe.com/en/docs/campaign-web/v8/content/manage-reusable-content/fragments/fragments){target=_blank}

The properties of the activity are divided into three steps:

* **Content selection**: the content can have been created previously or can be created via the activity.
* **Content update**: the task can modify the subject of the content or import all of the XML content.
* **Action**: the resulting content can be saved or generated.

  ![Content Management activity with Content, Update content and Action to perform sections and an outbound transition](assets/content_mgmt_edit.png)

1. **Content**

    * **[!UICONTROL Specified in the transition]**

      This option lets you use the content specified in the transition, i.e. the event that activates content management must contain a **[!UICONTROL contentId]** variable. This variable can have been set by a previous content management or by any script.
    
    * **[!UICONTROL Explicit]**

      This option lets you select a content already created, via the **[!UICONTROL Content]** field. This field is visible only when the **[!UICONTROL Explicit]** option is selected.
    
      ![Content section with the Explicit option selected and a Content field set to an existing content](assets/content_mgmt_explicit.png)

    * **[!UICONTROL Calculated by a script]**

      The content identifier is calculated by a script. The **[!UICONTROL Script]** field lets you define a JavaScript template evaluating the identifier (primary key) of the content. This field is visible only when the **[!UICONTROL Calculated by a script]** option is selected.
    
      ![Content section with Calculated by a script selected and the Script field displayed](assets/content_mgmt_script.png)

    * **[!UICONTROL New, created from a publication template]**

      Creates a new content from a publication template. This new content will be saved in the file specified in the **[!UICONTROL String]** field. The **[!UICONTROL Template]** field specifies the publication template to be used to create the content.
    
      ![Content section with New, created from a publication template selected and the Template and Channel fields](assets/content_mgmt_new.png)

1. **Update content**

    * **[!UICONTROL Subject]**

      This field lets you modify the subject of the content.
    
    * **[!UICONTROL Access to data from an XML feed]**

      This option lets you construct the content from an XML document downloaded via an XSL stylesheet. When this option is selected, the **[!UICONTROL URL]** field specifies the XML content downloading URL. The **[!UICONTROL XSL stylesheet]** lets you specify the stylesheet to be used to transform the downloaded XML document. This property is optional.
    
      ![Update content section with Access to data from an XML feed checked, showing the URL and XSL style sheet fields](assets/content_mgmt_xmlcontent.png)

1. **Action to execute**

    * **[!UICONTROL Save]**

      This option saves the created or modified content.

      The outbound transition is activated only once, with the content saved in the **[!UICONTROL contentId]** variable as a parameter.
    
    * **[!UICONTROL Generate]**

      This option saves the content, then generates the output files for each transformation template with a 'File' type publication.
    
      ![Action to perform section with Generate selected and the Publication folder field displayed](assets/content_mgmt_generate.png)

      The outbound transition is activated for each file generated with the identifier of the content saved in the **[!UICONTROL contentId]** variable as its parameter and the filename in the **[!UICONTROL filename]** variable.

## Input parameters {#input-parameters}

* contentId

Identifier of the content to be used if the **[!UICONTROL Specified in the transition]** option is enabled.

## Output parameters {#output-parameters}

* contentId

  Content identifier.

* filename

  Full name of the generated file if the selected action is **[!UICONTROL Generate]**.
