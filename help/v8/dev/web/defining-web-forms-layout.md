---
product: campaign
title: Define web forms layout
description: Define web forms layout
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 23ca17f8-de1a-4f9c-8357-3965dc3329b1
TQID: 'https://experienceleague.adobe.com/-0PZWl-79Q-MXZ-jHjp-VF12IUPeMcq27aGSgWl5Ans'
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
# Define web forms layout{#defining-web-forms-layout}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create containers, position fields in columns and cells, and define the position of labels so that you can combine the fields of a page and configure their layout.

>[!ENDSHADEBOX]

## Creating containers {#creating-containers}

Containers let you combine the fields of a page and configure their layout and organize the elements in the page.

For each page of the form, containers are created via the **[!UICONTROL Containers]** button of the toolbar.

![Web form page editor with the Containers toolbar button open, offering the Standard container option](assets/s_ncs_admin_survey_containers_add.png)

Use a container to group elements of the page without adding a label to the final rendering. Elements are grouped into the container sub-tree. Standard containers let you manage the layout.

For example:

![Page properties with a tree of two containers, General information and Your contracts, and their form fields](assets/s_ncs_admin_survey_containers_std_arbo.png)

The position of labels is applied to elements placed below the container in the hierarchy. It can be overloaded for each element if necessary. Add or remove columns to change the layout. See [Positioning the fields on the page](#positioning-the-fields-on-the-page).

In the above example, the rendering will be as follows:

![Rendered form page with two containers: personal details fields and a contract checkbox list, plus a Validate button](assets/s_ncs_admin_survey_containers_std_ex.png)

## Positioning the fields on the page {#positioning-the-fields-on-the-page}

The layout of the Web form is defined page by page in each container and can be overloaded if needed.

Pages are broken down into columns: each page contains a certain number of columns. Each field of the page occupies **n** cells. Containers also occupy a certain number of columns and the fields they contain occupy a certain number of cells.

By default, pages are built on a single column and each element occupies one cell. This means that fields are displayed one under another, each one occupying a whole line, as shown below:

![Rendered single-column form page with Gender, Name, First name and Email fields stacked on separate lines](assets/s_ncs_admin_survey_container_ex.png)

In the following example, the default configuration has been kept. The page occupies a single column which includes four containers. 

![Page properties with four containers and Number of columns set to 1 highlighted](assets/s_ncs_admin_survey_container_ex0.png)

Each container occupies one column and each element occupies one cell:

![Information element properties with Number of cells set to 1 highlighted in Display settings](assets/s_ncs_admin_survey_container_ex0a.png)

The rendering is as follows:

![Single-column page rendering with four containers, each with one column, stacked vertically](assets/s_ncs_admin_survey_container_ex0_rend.png)

You can adapt the display parameters to obtain the following rendering:

![Two-column page rendering where containers 1 and 3 fill the left column and containers 2 and 4 the right](assets/s_ncs_admin_survey_container_ex1_rend.png)

In the above rendering example, each input field, title and image occupies one cell in the columns of the containers.

You can modify the formatting in each container. In our example, you can spread the content of container 4 over two columns and distribute the elements.

![Container 4 with two columns: title and combo box take one cell each, the checkbox spans two cells](assets/s_ncs_admin_survey_container_ex2_rend.png)

The title and the list occupy one cell each (and therefore an entire line of the container) and the checkbox extends over two cells. The number of cells attributed to the input field is defined in the **[!UICONTROL General]** tab or the **[!UICONTROL Advanced]** tab, according to the type of field:

![Advanced tab of the checkbox element with Number of cells set to 2 under Display settings](assets/s_ncs_admin_survey_container_ex2.png)

## Defining the position of labels {#defining-the-position-of-labels}

You can define the alignment of fields and labels in the form.

By default, the display parameters for fields and other content of the page are inherited from the general configuration of the form, the configuration of the page, or the configuration of the parent container, if it exists.

The global display parameters for the entire form are specified in the form properties box. The **[!UICONTROL Rendering]** tab lets you select the position of labels. 

![Web form Properties dialog, Rendering tab, with the Label position list: Inherited, Left, Right, Above, Below, Hidden](assets/s_ncs_admin_survey_label_position.png)

This position can be overloaded for each page, each container, and each field, via the **[!UICONTROL Advanced]** tab.

The following alignments are supported:

* Inherited: the alignment is inherited from the parent element (default value), i.e. the parent container if any, or else the page.
* Left/Right: the label is positioned to the right or to the left of the field,
* Above/Below: the label is positioned above or below the field,
* Hidden: the label is not displayed.
