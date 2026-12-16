---
title: Create a new schema in Campaign
description: Learn how to create a new schema in Campaign
feature: Schema Extension, Configuration
role: Developer
level: Intermediate, Experienced
exl-id: 796af848-b537-4b8d-a601-fe0628a1fc83
TQID: 'https://experienceleague.adobe.com/Dg-EjmzC6bY4nnsIWmEe-XE4xdWxukCbIfNBxXooGVY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Create a new schema {#create-new-schema}

>[!BEGINSHADEBOX]

**On this page:** Learn how to open the Data schemas node, review a schema in the Edit, Preview, and Documentation tabs, and create a schema for a new table so that you can generate the corresponding table by updating the database structure.

>[!ENDSHADEBOX]

To edit, create and configure the schemas, click the **[!UICONTROL Administration > Configuration > Data schemas]** node of the Adobe Campaign Client Console.

>[!NOTE]
>
>Built-in data schemas can only be deleted by an administrator of your Adobe Campaign console.

![Explorer tree with Administration, Configuration and the Data schemas node highlighted.](assets/schema_navtree.png)

The **[!UICONTROL Edit]** tab shows the XML content of a schema:

![Source schema editor, Edit tab, showing the Name and Label fields and the schema XML content.](assets/schema_edition.png)

>[!NOTE]
>
>The "Name" edit control lets you enter the schema key made up of the name and namespace. The "name" and "namespace" attributes of the root element of the schema are automatically updated in the XML editing zone of the schema. Note that some namespaces are internal only. [Learn more](schemas.md#reserved-namespaces)

The **[!UICONTROL Preview]** tab automatically generates the extended schema:

![Source schema editor, Preview tab, showing the generated extended schema XML.](assets/schema_edition2.png)

>[!NOTE]
>
>When the source schema is saved, generation of the extended schema is automatically launched.

If you need to check the complete structure of a schema, you can use the **[!UICONTROL Preview]** tab. If the schema has been extended, you will then be able to visualize all its extensions. As a complement, the **[!UICONTROL Documentation]** tab displays all the schema attributes and elements, and their properties (SQL Field, type/length, label, description). The **[!UICONTROL Documentation]** tab only applies to generated schemas. 

## Use case: create a contract table {#example--creating-a-contract-table}

In the following example, you create a new table for **contracts** in the database. This table lets you store first and last names and email addresses of holders and co-holders, for each contract.

To do this, you need to create the schema of the table and update the database structure to generate the corresponding table. Detailed steps are listed below.

1. Edit the **[!UICONTROL Administration > Configuration > Data schemas]** node of the Adobe Campaign tree and click **[!UICONTROL New]**.
1. Choose the **[!UICONTROL Create a new table in the data template]** option and click **[!UICONTROL Next]** .

   ![Schema type page of the data schema wizard with Create a new table in the data template selected.](assets/create_new_schema.png)

1. Specify a name for the table and a namespace.

   ![Schema parameters page with Namespace cus, Name Contracts, Label, Label (singular) and Description filled in.](assets/create_new_param.png)

   >[!NOTE]
   >
   >By default, schemas created by users are stored in the 'cus' namespace. For more on this, refer to [Identification of a schema](extend-schema.md).

1. Create the content of the table. We recommend using the dedicated assistant to make sure no settings are missing. To do this, click the **[!UICONTROL Insert]** button and choose the type of setting to be added.

   ![Edit schema page with the Insert menu open, showing Attribute types such as String and Integer.](assets/create_new_content.png)

1. Define the settings for the contract table.

   As a best practice, create the table in the Cloud database by adding the `dataSource="nms:extAccount:ffda"` attribute. This attribute is added by default when creating a new table.

   ```xml
   <srcSchema created="YYYY-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" lastModified="YYYY-MM-DD HH:MM:SS.TZ"
           mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

   Add the type of contract enumeration.

   ```xml
   <srcSchema created="AA-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png" label="Contracts" labelSingular="Contract" AA-MM-DD HH:MM:SS.TZ"mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <enumeration basetype="byte" name="typeContract">
         <value label="Home" name="home" value="0"/>
         <value label="Car" name="car" value="1"/>
         <value label="Health" name="health" value="2"/>
         <value label="Pension fund" name="pension fund" value="2"/>
      </enumeration>
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

1. Save the schema and click the **[!UICONTROL Structure]** tab to generate the structure:

   ![Structure tab of the Contracts schema listing holder, co-holder, contract number and subscription date attributes.](assets/configuration_structure.png)

1. Update the database structure to create the table which the schema will be linked to. For more on this, refer to [Update the database structure](update-database-structure.md).
