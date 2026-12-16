---
title: Update the database structure
description: Update the database structure
feature: Configuration
role: Developer
level: Intermediate, Experienced
exl-id: fc64f3ca-67f1-47b7-b154-9c9dd044192c
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/1UBvvvkN-05BqOe4aOMpYFtKEMp0Yf-q9ECtbtmHzb0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
---
# Update the database structure {#updating-the-database-structure}

>[!BEGINSHADEBOX]

**On this page:** Learn how to launch the Database update wizard, review the SQL update script, and start the update so that you can apply the modifications made to the schemas.

>[!ENDSHADEBOX]

To apply the modifications made to the schemas, launch the Database update wizard. This assistant is accessible via **[!UICONTROL Tools > Advanced > Update database structure]**. It checks whether the physical structure of the database matches its logical description and executes the SQL update scripts.

![Database update wizard Update parameters page with the Next button to start the auto-discovery process](assets/schema_update.png)

The modules in the database are automatically populated and activated.

![Database update wizard Edit tables page listing tables, with the CusContracts table set to synchronize](assets/schema_update_select2.png)

Follow the steps and view the database update SQL script:

![Database update wizard Update script page with the SQL CREATE TABLE script for CusContracts](assets/schema_update2.png)

>[!NOTE]
>
>This is in an editing field and can be modified in order to delete or add SQL code.

Next, launch the database update:

![Database update wizard Start database update page with the log showing the update completed at 100%](assets/schema_update3.png)
