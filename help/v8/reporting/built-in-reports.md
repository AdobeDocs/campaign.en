---
title: Adobe Campaign built-in reports
description: Built-in reports
feature: Reporting
role: User
level: Beginner
exl-id: b63e6905-3bd4-4de4-9e7e-7638e5fc1192
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RhCg7xBGV7zT23x2WGHFHDPhk3mYF9YB8GPqWLI5Hcs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
---
# Adobe Campaign built-in reports {#ootb-reports}

>[!BEGINSHADEBOX]

**On this page:** Learn how to use the list of key reports on the Campaign home page so that you can access delivery data quickly, open built-in reports from the Reports tab, and understand data freshness and email delivery rates.

>[!ENDSHADEBOX]

This page provides the list of Adobe Campaign built-in reports, their content and their context. Adobe Campaign provides a range of built-in reports, accessible with the Client Console or an internet browser.

The following types of report are available:

* Reports on the entire platform. [Learn more](global-reports.md).
* Delivery reports. [Learn more](delivery-reports.md).

You can access built-in reports from the Campaign home page, the dedicated reports dashboard or the delivery list. The way the report displays in the UI depends on its context. 

A list of key reports is available on the home page and lets you access delivery data quickly. This list can be changed to suit your needs. You can also learn how to add your own reports to the **[!UICONTROL Reports]** tab. 

For more information about these custom configurations, refer to [Configure access to the report](configuring-access-to-the-report.md). Other possible actions on a report being edited are detailed in [Actions on reports](actions-on-reports.md).


## Access built-in reports {#access-ootb-reports}

To access Campaign built-in reports:

1. Select the **[!UICONTROL Reports]** tab of the Adobe Campaign interface.

    ![Reports tab highlighted in the Campaign home, showing the Global reports list of built-in reports.](assets/reporting-access-from-home.png)

1. Use the search fields to filter the displayed reports.

1. Then click the report you want to display.

    ![Global reports list filtered with the search field on budget, showing the matching reports to open.](assets/edit-a-report.png)

1. Click the **[!UICONTROL Back]** link at the top of the screen to go back to the list of reports.

    ![Cost analysis report with the Back button highlighted at the top right to return to the list of reports.](assets/back-button.png)

Reports that are specific to a campaign or a delivery are accessible via their respective dashboards.

![Delivery dashboard with the Reports link highlighted, listing the delivery reports.](assets/reporting-on-delivery.png)

The principle is the same for lists, services, offers, etc. as shown below:

![List dashboard with the Reports link highlighted to access the list reports.](assets/reporting-on-offer.png)


## Data freshness and email delivery rates {#data-freshness}

Delivery reports are based on the delivery logs and on counters, which are not refreshed at the same time:

* The delivery logs are copied from the mid-sourcing instance to the marketing instance every hour, and the counters are updated every 10 minutes. The data displayed in a report can therefore be slightly delayed, depending on its source.
* When email feedback is handled by the [Email Feedback Service (EFS)](../send/send.md#email-feedback-service), the **[!UICONTROL Success]** rate of an email delivery starts at 0% and can be hidden at first. It increases as the email service provider reports the status of the messages. A hard bounce does not change the rate immediately (the log is **Failed**), a temporary bounce does not change it either, and a successful retry increases it (the log is **Sent**).

## Reports on deliveries {#reports-on-deliveries}

The built-in reports provided by Adobe Campaign can be found in the table below.

For more on the content of these reports, refer to [Adobe Campaign built-in delivery reports](delivery-reports.md).

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Label and Internal name</strong><br /> </td> 
   <td> <strong>Description</strong><br /> </td> 
   <td> <strong>Schema</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> User activities (recipientActivity)<br /> </td> 
   <td> Breakdown of opens, clicks and transactions by time period.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Delivery throughput (throughput)<br /> </td> 
   <td> Delivery throughput charts, in messages/hour and Mbits/s.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Failures and bounces (errors)<br /> </td> 
   <td> Bounces and non-deliverables by cause and domain.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Tracking indicators (deliveryFeedback)<br /> </td> 
   <td> Summary of key indicators for tracking recipient behavior.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Tracking indicators (mobileAppDeliveryFeedback)<br /> </td> 
   <td> Tracking indicators of a delivery to a mobile application.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Browsers (browserStatistics)<br /> </td> 
   <td> Statistics on browsers used by recipients who clicked in messages.<br /> </td> 
   <td> xtk:none<br /> </td> 
  </tr> 
  <tr> 
   <td> Sharing to social networks (deliveryForward)<br /> </td> 
   <td> Sharing activity and mail open statistics.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Hot clicks (hoturls)<br /> </td> 
   <td> Displays the message and the click rates superimposed.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Hypothesis report (deliveryHypothesis)<br /> </td> 
   <td> Displays the summary of measures on delivery hypotheses.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Delivery statistics (statisticsPerDelivery)<br /> </td> 
   <td> Statistics (processed messages, delivered messages, hard bounces, soft bounces, clicks, unsubscriptions) per email domain.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Sharing activity statistics (forwardActivities)<br /> </td> 
   <td> Analysis of sharing activities, opens and subscriptions per time period.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Tracking statistics (trackingStatistics)<br /> </td> 
   <td> Open, click and transaction rates report.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Delivery summary (deliverySending)<br /> </td> 
   <td> Summary of delivery indicators: target, exclusion and messages sent.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Delivery summary (deliveryStatistics)<br /> </td> 
   <td> Summary table for selected deliveries: Targets, Exclusions and Messages Sent.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Operating systems (osStatistics)<br /> </td> 
   <td> Statistics on the operating systems used by recipients who clicked in a message.<br /> </td> 
   <td> xtk:none<br /> </td> 
  </tr> 
  <tr> 
   <td> Reactivity rate (deliveryFeedbackSocial)<br /> </td> 
   <td> Delivery reactivity rate and reaction breakdown.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> URLs and click throughput (topUrlDelivery)<br /> </td> 
   <td> Most reactive URLs and associated click streams.<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Reports on campaigns {#reports-on-campaigns}

Reports on campaigns concern the data in the **nms:operation** table.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Label and Internal name</strong><br /> </td> 
   <td> <strong>Description</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> User activities (operationRecipientActivity)<br /> </td> 
   <td> Breakdown of opens, clicks and transactions by time period, depends on Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Delivery throughput (operationThroughput)<br /> </td> 
   <td> Delivery throughput charts, in mails/hour and Mbits/s, depends on Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Campaign expenses (budgetOperationExpenses)<br /> </td> 
   <td> Displays the campaign line items in detail, depends on Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Failures and bounces (operationErrors)<br /> </td> 
   <td> Bounces and non-deliverables by cause and domain, depends on Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Exploring cost lines (budgetExplorerOperation)<br /> </td> 
   <td> Descriptive analysis of cost lines, depends on MRM.<br /> </td> 
  </tr> 
  <tr> 
   <td> Tracking indicators (operationFeedback)<br /> </td> 
   <td> Overview of key tracking indicators: Opens, Clicks and Transactions, depends on Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Sharing to social networks (operationForward)<br /> </td> 
   <td> Sharing activity and mail open statistics, depends on Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Hypothesis report (operationHypothesis)<br /> </td> 
   <td> Displays the summary of hypothesis measurements for the campaign deliveries, depends on Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Sharing activity statistics (forwardActivityOpt)<br /> </td> 
   <td> Analysis of sharing activities, opens and subscriptions per time period, depends on Campaign.<br /> </td> 
  </tr> 
  <tr> 
   <td> Delivery summary (operationStatistics)<br /> </td> 
   <td> Summary chart of the campaign deliveries: Targets, Exclusions and Messages Sent.<br /> </td> 
  </tr> 
  <tr> 
   <td> URLs and click throughput (operationTopUrlDelivery)<br /> </td> 
   <td> Most reactive URLs and associated click streams, depends on Campaign.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Reports on services {#reports-on-services}

Reports on services concern the data in the **nms:service** table.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Label and Internal name</strong><br /> </td> 
   <td> <strong>Description</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Fan acquisitions (socialAcquisitionsByWebapp)<br /> </td> 
   <td> Which web applications enabled the prospect acquisitions? Depends on Social marketing add-on.<br /> </td> 
  </tr> 
  <tr> 
   <td> Breakdown of subscriptions (mobileAppDistribution)<br /> </td> 
   <td> Breakdown of active subscriptions per mobile application, depends on Mobile app channel add-on.<br /> </td> 
  </tr> 
  <tr> 
   <td> Subscription tracking (subscriptionsProgress)<br /> </td> 
   <td> Evolution of the subscriptions to information services<br /> </td> 
  </tr> 
  <tr> 
   <td> Reactivity rate (socialReactionRate)<br /> </td> 
   <td> What are the reactivity rates for the latest deliveries? Depends on Social marketing add-on.<br /> </td> 
  </tr> 
  <tr> 
   <td> Reactivity rate (mobileAppReactivityRate)<br /> </td> 
   <td> Reactivity rate for the latest deliveries, depends on Mobile app channel add-on.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Budget reports {#budget-reports}

The built-in reports provided by Adobe Campaign can be found in the table below.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Label and Internal name</strong><br /> </td> 
   <td> <strong>Description</strong><br /> </td> 
   <td> <strong>Schema</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Costs linked to the program(s) (budgetProgramCost)<br /> </td> 
   <td> Breakdown of program costs.<br /> </td> 
   <td> nms:program<br /> </td> 
  </tr> 
  <tr> 
   <td> Budget evolution (budgetEvolution)<br /> </td> 
   <td> Evolution of budget costs by commitment level.<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> Cumulative evolution of the budget (budgetCumulativeEvolution)<br /> </td> 
   <td> Evolution of the cumulated budget costs broken down by commitment level. </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> Exploring cost lines (budgetExplorerBudget)<br /> </td> 
   <td> Descriptive analysis of cost lines.<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> Exploring cost lines (budgetExplorer)<br /> </td> 
   <td> Descriptive analysis of cost lines.<br /> </td> 
   <td> nms:costLine<br /> </td> 
  </tr> 
  <tr> 
   <td> Exploring cost lines (budgetExplorerPlan)<br /> </td> 
   <td> Descriptive analysis of cost lines.<br /> </td> 
   <td> nms:plan<br /> </td> 
  </tr> 
  <tr> 
   <td> Exploring cost lines (budgetExplorerProgram)<br /> </td> 
   <td> Descriptive analysis of cost lines.<br /> </td> 
   <td> nms:program<br /> </td> 
  </tr> 
  <tr> 
   <td> Summary of the budget(s) (budget)<br /> </td> 
   <td> Snapshot of the main costs, expense categories and budgets.<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Reports on simulations {#reports-on-simulations}

Reports on simulations concern the data in the **nms:simulation** table.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Label and Internal name</strong><br /> </td> 
   <td> <strong>Description</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Detail of simulation exclusions (dlvSimuLossesDetail)<br /> </td> 
   <td> Detailed table of all causes of exclusion.<br /> </td> 
  </tr> 
  <tr> 
   <td> Breakdown of offers by rank (offerSimulationRanking)<br /> </td> 
   <td> Breakdown of offers in the simulation, by rank.<br /> </td> 
  </tr> 
  <tr> 
   <td> Simulation summary (dlvSimuLossesSummary)<br /> </td> 
   <td> Summary of simulation volumes and exclusions.<br /> </td> 
  </tr> 
  <tr> 
   <td> Overlap statistics (dlvSimuOverlapping)<br /> </td> 
   <td> Delivery target overlap volumes.<br /> </td> 
  </tr> 
  <tr> 
   <td> Summary of exclusions due to the simulation (dlvSimuLossesSimu)<br /> </td> 
   <td> Table of exclusions due to the simulation.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Reports on Web applications {#reports-on-web-applications}

Reports on Web applications concern the data in the **nms:WebApp** table.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Label and Internal name</strong><br /> </td> 
   <td> <strong>Description</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Documentation (surveyDictionary)<br /> </td> 
   <td> Description of survey structure, depends on the Survey Manager add-on.<br /> </td> 
  </tr> 
  <tr> 
   <td> Main (surveyProperties)<br /> </td> 
   <td> Survey properties<br /> </td> 
  </tr> 
  <tr> 
   <td> Breakdown of responses (surveyDistribution)<br /> </td> 
   <td> Breakdown of responses to questions.<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Other ootb reports {#other-ootb-reports}

The following reports are also provided built-in. For more on this, refer to the document on functionality which they concern.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Label and Internal name</strong><br /> </td> 
   <td> <strong>Description</strong><br /> </td> 
   <td> <strong>Schema</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Offer analysis (offerAnalysis)<br /> </td> 
   <td> Offer analysis per date and channel, depends on the Interaction add-on.<br /> </td> 
   <td> nms:offer<br /> </td> 
  </tr> 
  <tr> 
   <td> Re-marketing efficiency (remarketingEffect)<br /> </td> 
   <td> Measurement of re-marketing efficiency<br /> </td> 
   <td> nms:webEvent<br /> </td> 
  </tr> 
  <tr> 
   <td> History of social prospect acquisitions (socialVisitorStatistics)<br /> </td> 
   <td> History of X (formerly known as Twitter) and Facebook prospect acquisitions, depends on the Social marketing add-on.<br /> </td> 
   <td> nms:visitor<br /> </td> 
  </tr> 
  <tr> 
   <td> Recent proposition tracking (recentPropositions)<br /> </td> 
   <td> Real-time proposition tracking<br /> </td> 
   <td> nms:propositionRcp<br /> </td> 
  </tr> 
 </tbody> 
</table>
