---
title: Get started with Adobe Campaign analytics reports
description: Learn how to create cubes
feature: Reporting
role: Developer
level: Beginner
exl-id: f57f3074-981f-4bcf-9274-7908cd00a4a2
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/rWE0PPnY4uRgpGy9a-cucZFSGnRyaI9IwwjJFmvYY9s'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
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
---
# Get started with Campaign analytics reports {#gs-cube}

Adobe Campaign comes with an intuitive data exploration tool to create dynamic reports.

Use marketing analytics capabilities to analyze and measure data, calculate statistics, simplify and optimize report creation and calculation. You can create reports and build target populations and store them into lists which can be used in Adobe Campaign for targeting or segmentation tasks.
    
You can extend the database exploration and analysis capacities while making it easier for final users to configure reports and tables: all they need to do is select an existing (fully configured) cube when creating their report or table to process calculations, measures and statistics.

Cubes are used for generating certain built-in reports, including [delivery reports](delivery-reports.md) (delivery tracking, clicks, opens, etc.). 

>[!NOTE]
>
>Depending on your data topology (FDA or FFDA), a cube can be stored in Snowflake, which can improve the performance of analytical queries. A single cube cannot combine data from the local database and from Snowflake.


Once they have been created and configured, cubes are used in report query boxes and Web applications. They can be used and manipulated within pivot tables.

Use the Campaign Marketing Analytics module to:

1. Create cubes and indicators

    * aggregate and store data in a work table to pre-calculate indicators based on user needs,
    * reduce the volume of data involved in the various calculations used for reports and queries, thus significantly optimizing indicator calculation times,
    * simplify access to data, enable users to manipulate data (whether it is pre-aggregated or not) depending on various dimensions.

   For more on this, refer to [Create indicators](cube-indicators.md).

1. Create pivot tables and explore data

    * explore calculated data, configured measures,
    * select the data to display as well as its display mode,
    * personalize the measures and indicators used,
    * offer interactive analysis tools to users with a non-technical background.

   For more on this, refer to [Use cubes to explore data](cube-tables.md).

1. Build a query using data calculated and aggregated in a Cube.
1. Identify populations and reference them in lists.

## Terminology {#terminology}

Specific terms when working with cubes are listed below.

* **Cube** - A cube is a representation of multidimensional information: it provides end users with structures designed for interactive data analysis.

* **Fact table/schema** - The fact table (or fact schema) contains the raw or elementary data on which analyses will be based. These are mainly large volume tables (possibly with linked tables) with potentially long calculations. For example, a fact table can be: the broadlog table, the purchase table, etc.

* **Dimension** - Dimensions let you segment data into groups: once they have been created, the dimensions serve as analysis axes. In most cases, for a given dimension, several levels will be defined. For example, for a temporal dimension, the levels will be months, days, hours, minutes, etc. This set of levels represents the dimension hierarchy and enables various levels of data analysis.

* **Binning** - For some fields, you can define binning to group values and make it easier to read information. Binning is applied to levels. We recommend that you define binning when there is a possibility of many different values.

* **Measure** - The most frequent measures are sum, average, maximum, minimum, standard deviation etc. Measures can be calculated: for instance, the acceptance rate of an offer is the ratio of the number of times it was presented compared to the number of times it was accepted.
