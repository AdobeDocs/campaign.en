---
title: Create a cube in Adobe Campaign
description: Learn how to create cubes
feature: Reporting
role: Developer
level: Beginner
exl-id: 03a6816b-e51a-4eaf-ab76-02d24f97ba46
TQID: 'https://experienceleague.adobe.com/XLxFJOA5J9hP-CxI3JmYBHyvCBZyerwJYBrX1IkvrMY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Create a cube{#create-a-cube}

>[!BEGINSHADEBOX]

**On this page:** Learn how to select the work table, define dimensions, and build indicators for a cube so that you can export data directly in a report or insert a pivot table based on a cube.

>[!ENDSHADEBOX]

## Cube workspace {#cube-workspace}

To access cubes, browse to **[!UICONTROL Administration > Configuration > Cubes]** from Campaign explorer.

![Cubes node under Administration > Configuration in the explorer, with the list of cubes and the selected cube details](assets/cube-node.png)

With cubes you can:

* Export data directly in a report, designed in the **[!UICONTROL Reports]** tab of the Adobe Campaign platform.

  To do this, create a new report and select the cube you want to use.

  ![Creating a new report from the available cube templates, with Recipients selected and a label entered before Create](assets/create-new-cube.png)

  Cubes appear like templates based on which reports are created. Once you have chosen a template, click **[!UICONTROL Create]** to configure and view the new report.

  You can adapt measures, change the display mode or configure the table, then display the report using the main button.

  ![New report based on a cube, with Measures, Age and Country/Region fields and the button to display the pivot table](assets/display-cube-table.png)

* Reference a cube in the **[!UICONTROL Query]** box of a report to use its indicators, as shown below:

  ![Query activity of a report with the Use a cube option selected and a cube chosen in the Cube field](assets/cube-report-query.png)

* Insert a pivot table based on a cube into any page of a report. To do this, reference the cube to be used in the **[!UICONTROL Data]** tab of the pivot table on the concerned page.

  ![Data tab of a pivot table on a report page, with a cube selected in the Cube field and Age and City dimensions](assets/cube-in-a-report.png)

  For more on this, refer to [Explore the data in a report](cube-tables.md#explore-the-data-in-a-report).


>[!CAUTION]
>
>Admin permissions are required to create cubes.
>

## Build a cube{#cube-create}

Before building a cube report, identify the relevant dimensions and measures, and create them in the cube.

To create a cube, apply the following steps:

1. Select the work table. [Learn more](#select-the-work-table).
1. Define dimensions. [Learn more](#define-dimensions).
1. Define measures. [Learn more](#build-indicators).
1. Create aggregates (optional). [Learn more](customize-cubes.md#calculate-and-use-aggregates).

In the example below, learn how to quickly create a simple cube in a report to export its measures.

### Select the work table {#select-the-work-table}

To create a cube, follow the steps below:

1. Click the **[!UICONTROL New]** button above the list of cubes.

    ![New cube dialog with the fact source options, the Fact schema field, a label and the Save button](assets/create-a-cube.png)

1. Select the schema which contains the elements you want to explore (also known as the 'fact schema'). In this example, select the default **Recipient** table.
1. Click **[!UICONTROL Save]** to create the cube: it is added to the list of cubes. You can now use the tabs to configure it.

1. Click the **[!UICONTROL Filter the source data...]** link to apply the calculations of this cube to data in the database.

    ![Cube General tab with the Filter the source data link opening the Edit filter dialog with the condition Age greater than 18](assets/cube-filter-source.png)

### Define dimensions {#define-dimensions}

Once the cube is created, define its dimensions. Dimensions are the analysis axes defined for each cube based on their related fact schema. These are the dimensions explored in the analysis, such as time (year, month, date), a classification of products or contracts (family, reference, etc.), a population segment (by city, age group, status, etc.).

To create dimensions, follow the steps below:

1. Browse to the **[!UICONTROL Dimension]** tab of the cube and click the **[!UICONTROL Add]** button to create a new dimension.
1. In the **[!UICONTROL Expression field]**, click the **[!UICONTROL Edit expression]** icon to select the field that contains the concerned data.

    ![Dimensions tab with the Add button and the new dimension dialog; the Edit expression icon selects the field](assets/cube-add-dimension.png)

1. In this example, we are selecting the recipient **Age**. For this field, you can define binning to group ages and make information reading easier. We recommend using binning when there is a likelihood of several separate values.

  To do this, check the **[!UICONTROL Enable binning]** option. [Learn more](customize-cubes.md#data-binning).

1. Add a **Date** type dimension. Here, we want to display recipient profile creation dates. To do this, click **[!UICONTROL Add]** and select the **[!UICONTROL Creation date]** field in the recipient table.
  You can customize the date display mode. To do this, select the hierarchy to use and the levels to generate:

  ![Creation date dimension dialog with the Levels to create options: Years, Quarters, Months, Days and Hours](assets/cube-date-dimension.png)

  In our example, we only want to display years, months and days. Note that you cannot work with weeks and semesters/months at the same time: these levels aren't compatible.

1. Create another dimension to analyze data relative to the city of the recipient. To do this, add a new dimension and select the city in the **[!UICONTROL Location]** node of the recipient schema. 

  You can enable binning to make information reading easier and link the values to an [enumeration](../config/enumerations.md).

  Select the enumeration from the drop-down list. Note that this enumeration must be defined as **[!UICONTROL Reserved for binning]**.

  ![City dimension with Enable binning, Dynamically link the values to an enumeration and Label of the other values](assets/cube-dimension-with-enum.png)

  Only the values in the enumeration will be displayed. The others will be grouped under the label defined in the **[!UICONTROL Label of the other values]** field.

  For more on this, refer to [Manage bins dynamically](customize-cubes.md#dynamically-manage-bins).

### Build indicators {#build-indicators}

Once the dimensions are defined, specify a calculation mode for the values to be displayed in the cells. 

To do this, create the indicators in the **[!UICONTROL Measures]** tab. Create as many measures as there are columns to display in the reports based on this cube.

To build indicators, follow the steps below:

1. Browse to the **[!UICONTROL Measures]** tab and click the **[!UICONTROL Add]** button.
1. Select the type of measure and the formula to apply. In this example, we are counting the number of women among the recipients. Our measure is based on the fact schema and uses the **[!UICONTROL Count]** operator.

   ![New measure dialog with the measure defined using the fact schema, the Count operator and the Filter the measure data link](assets/cube-new-measure.png)

   Use the **[!UICONTROL Filter the measure data...]** link to select women only. [Learn more](customize-cubes.md#define-measures).

   ![Edit filter dialog with the condition Gender equal to and the Female value selected in the Value list](assets/cube-filter-measure-data.png)

1. Enter the label of the measure and save it.

   ![Completed Women measure with the Count operator, the filter gender equal to Female and the Label field before saving](assets/cube-save-measure.png)

1. Save the cube.


You can now create a report based on this cube. [Learn more](cube-tables.md).
