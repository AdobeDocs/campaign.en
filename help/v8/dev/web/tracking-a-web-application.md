---
product: campaign
title: Track visits on a web application
description: Track visits on a web application
feature: Web Apps, Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: 07bd36ce-c701-4998-974f-81fd4fac22a0
TQID: 'https://experienceleague.adobe.com/TtUrQKKVdMc4ZttsgFG9ly8hTCdqCnb3bMm2Tn3E6ww'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
---
# Track visits on a web application{#tracking-a-web-application}

>[!BEGINSHADEBOX]

**On this page:** Learn how to track visits with tracking tags, identify the traffic source, and insert tags in pages designed with Digital Content Editor so that you can define several navigation paths and assess their success.

>[!ENDSHADEBOX]

Adobe Campaign allows you to track and measure visits on Web application pages by inserting tracking tags. This functionality can be used for all Web application types (forms, Web pages, etc.).

Thus, you can define several navigation paths and assess their success. The data recovered is then available in the reports of each application.

The main improvements featured in this version are as follows:

* Possibility to insert several tracking tags on the same page in order to ease the navigation paths definition (e.g. purchase, subscription, return, etc.).
* Viewing navigation paths and tracking tags of the different pages in the Web application dashboard.

  ![Web application dashboard with Tracking tags section listing conversion paths and the tracking tag stage on each page](assets/trackers_1.png)

* Generating a full tracking report.

  ![Tracking tags analysis report with total visits, unique visitors, conversion rate, bounce rate and a visits chart](assets/trackers_5.png)

  The main indicators are as follows:

    * **Conversion rate**: number of persons who displayed all steps of a navigation path.
    * **Bounce rate**: number of persons who displayed the first step only 
    * **Conversion funnel**: loss rate between each step.

  In addition, a **Sector** type chart shows the population according to its source.

## Identifying the traffic source {#identifying-the-traffic-source}

Two different modes can be used to identify where the visitor comes from when accessing a Web application:

1. Sending a specific delivery to grant access to the Web application pages: in this case, the traffic source is this delivery,
1. Associating the Web application to a dedicated traffic source: in this case, it must be an external 'traffic source'-type delivery. It can be selected from the Web application properties or from the target mapping.

   ![Advanced parameters dialog of the web application properties, with the Traffic source field set to a Web delivery](assets/trackers_6.png)

In order to identify the traffic source in a Web application, Adobe Campaign successively looks for the following information:

1. the source delivery identifier, if it exists (nlId cookie),
1. the identifier of the external delivery defined in the Web application properties, if it exists,
1. the identifier of the external delivery defined in the target mapping, if it exists.

>[!NOTE]
>
>Anonymous tracking is only available if the option has been activated in the deployment wizard when installing Campaign. 

## Web applications designed with Digital Content Editor (DCE) {#web-applications-designed-with-digital-content-editor--dce-}

When a Web application is created using the HTML content editor - **Digital Content Editor (DCE)** - tracking tags are inserted from the **[!UICONTROL Properties]** tab of the editor. For more information on the Digital Content Editor (DCE), refer to [Get started with Campaign HTML editor](about-campaign-html-editor.md).

![DCE page Properties tab where a tracking tag is assigned a Goal such as Subscription, Conversion or Update](assets/trackers_2.png)

When using the Web interface, tracking tags must be inserted from the page properties.

![Properties of the page dialog, Tracking tags tab, listing each tag with its stage and target action](assets/trackers_3.png)

The **[!UICONTROL Display blocks]** icon lets you view the number of tracking tags defined for the page.

![Display blocks icon in the web editor, with a tooltip indicating 2 tracking tags in the page](assets/trackers_4.png)
