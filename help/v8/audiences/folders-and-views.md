---
title: Folders and views
description: Learn how to manage folders and views in Campaign explorer
feature: Audiences, Profiles, Application Settings
role: User
level: Beginner, Intermediate
exl-id: 762dcacc-4aeb-4990-af01-7f793bd69170
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/JeoAcZo-o2JlrbFAHdwYfOS4Ij-HjZW3x9171G9g5fc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Manage folders and views {#folders-and-views}

>[!BEGINSHADEBOX]

**On this page:** Learn how to follow best practices for folders, such as using built-in folders so that you can make it easier to use, maintain and troubleshoot the application, then create a folder and turn it to a view.

>[!ENDSHADEBOX]

Campaign folders are nodes in the explorer tree. Based on their type, they contain certain types of data.

A view is a specific folder which does not contain any data but displays data that is physically stored in other folders of the same type. For example, if you turn a delivery folder to a view, this folder will show all the deliveries. This data can then be filtered.


>[!NOTE]
>
>To distinguish views from standard folders, their name is displayed in light blue instead of black.

Note that you can assign permissions to folders to restrict access to certain data. [Learn more](#restrict-access-to-a-folder)

## Best practices when working with folders{#best-practices-folders}

* **Use built-in folders** to make it easier for every person involved in the project to use, maintain and troubleshoot the application. Avoid creating custom folder structures for recipients, lists, deliveries, etc., but use the standard folders such as **Administration**, **Profiles & Targets**, **Campaign management**.

* **Create sub-folders**, for example save your technical workflows under the built-in folder: **[!UICONTROL Administration > Production > Technical Workflows]**, and create sub-folders per workflow type.

* **Define and apply a naming convention**, for example you can name the workflows in alphabetical order, so that they appear sorted in the order of execution, such as:

   A1 – import recipients, starts at 10:00;
   A2 – import tickets, starts at 11:00.

## Create a folder{#create-a-folder}

To create a folder, right-click on an existing folder and use the contextual menu.

To create the same type of folder as the one you selected, choose the first option in the contextual menu. For example, from a Recipients folder, select **[!UICONTROL Create a new 'Recipients' folder]**.

![Context menu of the Recipients folder with the Create a new 'Recipients' folder option highlighted](assets/create-recipient-folder.png)

You can drag and drop the new folder to organize Campaign explorer tree as you need.

To create another type of folder, right-click on an existing folder and select **[!UICONTROL Add new folder]**. You can create all types of folders, depending on the data to be stored.

![Add new folder menu showing the Database submenu with the Lists folder type selected](assets/add-new-folder.png)

>[!CAUTION]
>
>These changes apply to all Campaign users.

## Turn a folder to a view{#turn-a-folder-to-a-view}

A view is a specific folder which does not contain any data but displays data that is physically stored in other folders of the same type.

You can turn any folder to a view, but the folder must be empty. Any data stored in the folder is deleted as you turn the folder to a view.

>[!IMPORTANT]
>
>Out of the box folders should not be turned into a view.


>[!CAUTION]
>
>A view displays data and provides access to it, even if the data is not physically stored in the view folder. To have access to the content, the operator must have the appropriate permissions in the source folders, at least Read access.  
>
>To grant access to a view without granting access to its source folder, do not grant read access to the parent node of the source folder.

In the example below, we will create a new folder to display only US deliveries, based on their internal name.

1. Create a **[!UICONTROL Deliveries]** folder, and name it **US Deliveries**.
1. Right-click this folder and select **[!UICONTROL Properties...]**.
1. In the **[!UICONTROL Restriction]** tab, select **[!UICONTROL This folder is a view]**. All the deliveries in the database will then be displayed.

   ![Folder properties of US Deliveries with the This folder is a view option selected in the Restriction tab](assets/this-folder-is-a-view.png)
    
1. Define the filter criteria from the query editor in the central section of the window: only the deliveries corresponding to the filter are displayed in the folder.

   ![Restriction tab filter conditions defining the view as internal name starts with US](assets/filter-view.png)

   >[!NOTE]
   >
   >Learn how to design queries in [Advanced filters](create-filters.md#advanced-filters)


>[!CAUTION]
>
>When managing [transactional messaging](../send/transactional.md) events, the **[!UICONTROL Real time events]** or **[!UICONTROL Batch events]** folders must not be set as views on the execution instances, as this could lead to permission issues.

## Organize your folders{#organize-your-folders}

By default, a new folder is added on the top of the hierarchy.

Browse the **Sub-folders** tab of the folder properties to organize its sub-folders.

You can move the folders with the arrows on the right or select the **[!UICONTROL Sort the sub-folders in alphabetical order]** option to sort them automatically.

![Sub-folders tab of the folder properties with the Move down arrow and the sort alphabetically option](assets/sort-folders.png)


## Filter data in a folder{#filter-data-in-a-folder}

To filter data stored in a folder, access the folder properties and select the Restriction tab.

For example, the folder below will contain only contacts with an email address and whose origin is not flagged as 'External' - or is empty.

![Restriction tab of the US Deliveries folder properties, filtered on internal name starts with US](assets/add-a-filter-to-a-folder.png)


## Restrict access to a folder{#restrict-access-to-a-folder}

Use permissions on folders to organize and control access to Campaign data. Learn more about permissions on folders in [Grant and restrict permissions on Campaign folders](../start/folder-permissions.md).
