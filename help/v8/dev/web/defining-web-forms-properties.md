---
product: campaign
title: Define web forms properties
description: Define web forms properties
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 37aaaa03-0656-4a9b-bcae-74de33e3737b
TQID: 'https://experienceleague.adobe.com/noM8sS3EYxAkGQdb3nLaXLIIXZ-jIKvD56BCz-pNhj0'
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
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Defining web forms properties{#defining-web-forms-properties}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set form data storage, an error page, rendering, access control, and URL parameters so that you can fully configure and personalize web forms to satisfy your requirements.

>[!ENDSHADEBOX]

You can fully configure and personalize web forms to satisfy your requirements. The parameters must be entered in the properties window.

The properties window is accessible via the **[!UICONTROL Properties]** button in the toolbar of the Web form. This window lets you access a range of settings specific to the Web form. Some settings may stem from template configuration. 

![Web application editor with the Properties button, which opens the form properties window, highlighted in the toolbar](assets/s_ncs_admin_survey_properties_general.png)

## Overall form properties {#overall-form-properties}

In the **[!UICONTROL General]** tab of the properties window, you can modify the **Label** of the form. It is strongly recommended not to change the **Internal name**. 

![General tab of the form Properties window with Label, Internal name, Nature, Status, Start and End date, Access control](assets/s_ncs_admin_survey_properties_general_tab.png)

The form template is chosen during form creation. It cannot be changed later. For more on creating and managing form templates, refer to [Using a web form template](using-a-web-form-template.md).

## Form data storage {#form-data-storage}

The fields of Web forms are stored in the recipients table by default. You can change the table used by selecting a new table from the **[!UICONTROL Document type]** field. The **[!UICONTROL Zoom]** icon lets you view the content of the selected table.

By default, answers are stored in the **Answer to a recipient form** table.

## Setting up an error page {#setting-up-an-error-page}

You can configure an error page: this page will be displayed in case of errors during form execution.

The error page is defined in the corresponding tab of the form properties window.

By default, it displays the following information:

![Browser page showing the default error message: An error occurred. If this problem persists, contact your administrator](assets/s_ncs_admin_survey_default_error_page.png)

The content of the strings displayed is defined in the **[!UICONTROL Error page]** tab of the properties window. The **[!UICONTROL HTML]** tab displays the rendering and the **[!UICONTROL Texts]** tab lets you modify the text strings and add some text if necessary:

![Error page tab of Properties, with the Texts tab listing the line1 and line2 strings of the error message](assets/s_ncs_admin_survey_error_page.png)

## Form localization {#form-localization}

The **[!UICONTROL Localization]** tab lets you select the design and display languages for the Web form.

See [Translating a web form](translating-a-web-form.md).

## Form browsing and rendering {#form-browsing-and-rendering}

The **[!UICONTROL Rendering]** tab lets you define the type of browsing between pages of the Web form and the rendering template used.

You can choose to navigate via links or buttons. 

![Navigation options: a Next button and a Next link, the two ways to move between form pages](assets/s_ncs_admin_survey_wz_02_navig_type.png)

Buttons are the navigation elements by default. They let you perform the following actions:

* Approve the current page and display the next page by clicking **[!UICONTROL Next]**. This button is displayed on all pages except the last.
* Display the previous page by clicking **[!UICONTROL Previous]**. This button is displayed on all pages except the first.
* Save the form responses by clicking the **[!UICONTROL Approve]** button. This button is only shown on the last page.

These elements are displayed at the bottom of each page. Their positions can be changed. To do this, you must modify the style sheet.

>[!NOTE]
>
>It's possible to hide the **[!UICONTROL Previous]** button on some pages. To do this, go to the concerned page and check the **[!UICONTROL Disallow returning to the previous page]** option. This option is accessible when the root of the page tree is selected.

The **[!UICONTROL Template]** field of the **[!UICONTROL Rendering]** tab lets you select a theme from those available.

Themes are saved in the **[!UICONTROL Administration>Configuration>Form rendering]** node of the tree. See [Selecting the form rendering template](form-rendering.md#selecting-the-form-rendering-template)

A sample rendering is displayed in the lower part of the properties window. The **[!UICONTROL Edit link]** icon lets you view the configuration for the selected theme.

![Rendering tab of Properties with Use buttons or Use links, Label position and a Template preview with the Edit link icon](assets/s_ncs_admin_survey_properties_render.png)

## Logo in the form {#logo-in-the-form}

You can change the logo used in the form by your own logo.

In the **[!UICONTROL Rendering]** tab inside the **[!UICONTROL Properties]** of your web app, click on the glass icon of your template:

![Rendering tab of Properties with the magnifier icon next to the Template field highlighted to open the template](assets/logo_glass.png)

In the new window, click on the **[!UICONTROL Page layout]** link:

![Form generation template window with the Page layout link highlighted](assets/logo_pagelayout.png)

You will have the possibility to change the path of the logo image here:

![Page layout window with the Image field under Logo highlighted, holding the path of the logo image](assets/logo_path.png)

The images available are under **[!UICONTROL Administration]** > **[!UICONTROL Configuration]** > **[!UICONTROL Images]**. You can add your logo here.

These images are placed in the back-end directory of the instance *datakit\nms\fra\img\activities* or *datakit\nms\eng\img\activities* (eng or fra, depending on the language of the instance).

To have a new image available in this directory (and in Images), contact Adobe support to make changes to the backend directories.

For on-premises instances, you can add images to the datakit yourself.

The uploaded image doesn't have to be visible from the Campaign Client. The correct path is enough to use as a new logo.

## Texts in the form {#texts-in-the-form}

The **[!UICONTROL Page]** tab lets you define the content of the form header and footer. See [Defining headers and footers](form-rendering.md#defining-headers-and-footers).

It also lets you manage translations. See [Translating a web form](translating-a-web-form.md).

## Accessibility of the form {#accessibility-of-the-form}

A Web form is accessible to users if it is **[!UICONTROL Online]** and if the current date is within its validity period. The status of the form is modified during the publication stage (see [Publishing a form](publishing-a-web-form.md#publishing-a-form)). The status is displayed in the **Project** section of the **[!UICONTROL General]** tab of the properties window.

The validity period runs from the **[!UICONTROL Start]** date to the **[!UICONTROL End date]**. If no dates are specified in these fields, the form has permanent validity.

![General tab of Properties with the End date calendar open to select the date the form stops being valid](assets/s_ncs_admin_survey_properties_date.png)

>[!NOTE]
>
>If the form is closed, and therefore its validity period has not been reached or has expired, or if it was closed by the Adobe Campaign operator, a message is displayed when the user attempts to access it. You can personalize this message by clicking **[!UICONTROL Personalize the message displayed if the form is closed...]**.

## Form access control {#form-access-control}

By default, access to the Web forms is carried out in anonymous mode: all operators who access the form are assigned WebApp operator rights.

You can enable access control for the display of the form, for example when delivering a form on an intranet site, in order to authenticate users. To do this, display the **[!UICONTROL Properties]** window of the concerned form and click the **[!UICONTROL Enable access control]** option, as shown below:

![General tab of Properties with the Enable access control option selected under Access control](assets/s_ncs_admin_survey_access_ctrl.png)

When the page is accessed, the following authentication form will come up:

![Authentication form with Login and Password fields and a Log in button, displayed when access control is enabled](assets/s_ncs_admin_survey_access_login.png)

Login and password are those used by Adobe Campaign operators. For more on this, refer to [this section](https://experienceleague.adobe.com/en/docs/campaign-classic/using/getting-started/permissions/access-management){target="_blank"}.

The **[!UICONTROL Use a specific account]** option lets you limit the read or write permission of the operator who accesses the form. Use the drop-down box to select an operator or group of operators who will be in charge of granting these permissions. 

![Use a specific account option selected, with the Operator drop-down listing operators to choose from](assets/s_ncs_admin_survey_access_op_select.png)

## Form URL parameters {#form-url-parameters}

You can add additional parameters in the URL of a form to personalize its content and initialize a context (language, encrypted recipient ID, company, calculated formula stored in a variable, etc.). This lets you give access to one form via several different URLs and personalize page content based on the value of the parameter(s) indicated in the URL.

By default, Adobe Campaign offers parameters for previewing the form and checking errors. You can create new settings linked to the form, which may use the values of a field in the database or of a local variable.

## Standard parameters {#standard-parameters}

The following parameters are available by default:

* **id** to indicate the encrypted identifier.
* **lang** to change the display language.
* **origin** to specify the origin of the respondent.
* **_uuid** enables form viewing before publication and error tracking. This parameter is for internal use (creation and debug): when you access the Web form via this URL, the records created aren't taken into account in the tracking (reports). The origin is forced to the **[!UICONTROL Adobe Campaign]** value.

  It is used with the **_preview** parameters and/or **_debug**:

  **_preview** to display the last saved version. This parameter must be used in the test phase only.

  **_debug** to display the trace of the data input or calculated in the pages of the form. This is used to obtain more information about errors, including once the form has been published.

  >[!CAUTION]
  >
  >When the form is displayed via a URL with the **_uuid** parameter, the value of the **[!UICONTROL origin]** parameter is forced to **Adobe Campaign**.

## Adding parameters {#adding-parameters}

Parameters can be added via the **[!UICONTROL Parameters...]** tab in the Properties window of the form. They can be made mandatory, as shown below: 

![Parameters tab listing company, gender and status, with the Required parameter option checked for status](assets/s_ncs_admin_survey_properties_param.png)

You must specify a storage location from which the value of the parameter will be retrieved. To do this, select one of the storage options and then click the **[!UICONTROL Storage]** tab to select the field or the variable concerned. The storage options are detailed in [Response storage fields](web-forms-answers.md#response-storage-fields).

The respondent status (0, 1 or any other value) may then be added to the URL for accessing the form. This information can be re-used in the pages of the form or in a test box. The pages displayed can be conditioned based on the value of the context, as shown below:

1. Home page for customers (**status=1**):

   ![Client Home Page of the form, opened with the URL parameter status=1 and an ID field](assets/s_ncs_admin_survey_test_client.png)

1. Home page for prospects (**status=0**):

   ![Prospect Home Page of the form, opened with the URL parameter status=0 and name, email and captcha fields](assets/s_ncs_admin_survey_test_prospect.png)

1. Home page for other profiles (e.g., **status=12**):

   ![Contact Home Page of the form, opened with the URL parameter status=12 and name, email and message fields](assets/s_ncs_admin_survey_test_other.png)

To configure this form, create a test box and place it at the start of the diagram, as shown below:

![Form diagram where a Client/Prospect/Contact test box branches to the Prospect, Client and Contact home pages](assets/s_ncs_admin_survey_test.png)

The test box lets you configure the page sequencing conditions:

![Test box dialog with branches defined by status, where the status variable is selected from the Context fields](assets/s_ncs_admin_survey_test_box.png)
