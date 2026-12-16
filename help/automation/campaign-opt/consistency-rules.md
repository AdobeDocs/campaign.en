---
product: campaign
title: Consistency rules
description: Consistency rules
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: dcb4ffcf-71e5-48a2-b0f7-42915a599652
TQID: 'https://experienceleague.adobe.com/KaybpQFNgtTiMgQOWX0-bNqPEMeWGWR8vb6qjZzr63k'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
---
# Consistency rules{#consistency-rules}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create capacity typology rules, define the maximum load, and exclude excess messages so that you can avoid overloading the platform concerned by the delivery of messages.

>[!ENDSHADEBOX]

Adobe Campaign guarantees consistent communications thanks to a set of rules contained in campaign typologies. Their aim is to control the deliveries sent to recipients, such as volume, nature, relevance, etc.

**Capacity** rules, for example can avoid overloading the platform concerned by the delivery of messages. As an example, special offers which contain a download link must not be sent to too many people at once, to avoid saturating the server; phone campaigns must not exceed the processing capacity of call centers, etc. 

## Control capacity {#control-capacity}

Before delivering messages, you need to make sure your organization has the capacity (physical infrastructure) to process the delivery, the responses which the delivery may generate (inbound messages), and the number of calls to be made to contact subscribers (call center processing capacity), for example.

To do this, create **[!UICONTROL Capacity]** typology rules.

In the following example, we create a typology rule for a loyalty campaign by phone. We restrict the number of messages to 20 per day, i.e. the daily processing capacity of a call center. Once the rule applied to two deliveries, we can monitor consumption through logs.

To design a new capacity rule, follow the steps below:

1. Under the **[!UICONTROL Administration > Campaign management > Typology management > Typology rules]** folder, click **[!UICONTROL New]**.
1. Select a **[!UICONTROL Capacity]** rule type.

   ![Typology rule creation screen with the Capacity option selected in the Rule type drop-down list.](assets/campaign_opt_create_capacity_01.png)

1. In the **[!UICONTROL Capacity]** tab, create the availability lines: in our example, these are time periods during which calls can be made. Select a 24 hours period and enter 150 in the initial quantity, which means that the call center can handle 150 calls per day.

   ![Capacity tab with the Edit availability line dialog for entering start, end and initial quantity.](assets/campaign_opt_create_capacity_02.png)

   >[!NOTE]
   >
   >Availability lines are for information purpose only. If you need to exclude messages when the capacity limit is reached, refer to [Exclude messages when capacity limit reached](#exclude-messages-when-capacity-limit-reached).

1. Associate this rule to a typology and then reference the typology into your delivery to apply this capacity rule. For more on this, refer to [Apply a typology to a delivery](apply-rules.md#apply-a-typology-to-a-delivery).
1. You can monitor consumption from the rule **[!UICONTROL Consumptions]** and **[!UICONTROL Capacity]** tabs.

   When a rule is used in a delivery, the **[!UICONTROL Consumed]** and **[!UICONTROL Remaining]** columns provide information on the load, as shown below:

   ![Capacity tab showing an availability line with 150 initial quantity, 200 Consumed and -50 Remaining.](assets/campaign_opt_create_capacity_03.png)

   For more on this, refer to [this section](#monitor-consumption).

## Define the maximum load {#define-the-maximum-load}

To define the maximum load, you need to define availability lines. To do this, two options are available: you can manually [create one or more availability lines](#add-availability-lines-one-by-one) or create availability ranges. The frequency of these time periods can be automated. [Learn more](#add-a-set-of-availability-lines).

### Add availability lines one by one {#add-availability-lines-one-by-one}

To create an availability line, click the **[!UICONTROL Add]** button and select **[!UICONTROL Add an availability line]**. Enter the availability period and the available load.

![Edit availability line dialog opened from the Add button, with start, end and initial quantity fields.](assets/campaign_opt_create_capacity_02.png)

Add as many lines as necessary to suit your processing capacity.

### Add a set of availability lines {#add-a-set-of-availability-lines}

To define availability periods for a given time, click the **[!UICONTROL Add]** button and select the **[!UICONTROL Add a set of availability lines]** option. Indicate a duration for each time period and the number of periods to create.

To automate the frequency of page creation, click the **[!UICONTROL Change]** button and define time period scheduling.

![Edit availability line dialog with Add a set of availability lines selected and the Change button for scheduling.](assets/campaign_opt_create_capacity_07.png)

For example, let's define a schedule to create availability periods for all work days at a rate of 10 calls per hour between 9AM and 5PM. To do this, apply the following steps:

1. Select the type of periodicity and the days and hours during which it is valid:

   ![Schedule editing wizard Validity period page with Valid from and To dates selected from a calendar.](assets/campaign_opt_create_capacity_08.png)

1. Indicate the validity dates:

   ![Schedule editing wizard Validity period page with the end validity date being picked from a calendar.](assets/campaign_opt_create_capacity_09.png)

1. Check the schedule before you approve it:

   ![Schedule editing wizard Summary page with the schedule description and the list of launch times before Finish.](assets/campaign_opt_create_capacity_10.png)

The **[!UICONTROL Forecasting]** workflow automatically creates all matching lines.

![Capacity tab of the Call Center rule listing the availability lines created automatically by the schedule.](assets/campaign_opt_create_capacity_12.png)

>[!NOTE]
>
>We recommend creating availability lines via file imports. This tab lets you view and check consumption lines.

## Exclude messages when capacity limit reached {#exclude-messages-when-capacity-limit-reached}

Availability lines are for information purposes only. To exclude excess messages, check the **[!UICONTROL Exclude from the target messages in excess of capacity]** option. This prevents the capacity from being exceeded. For the same population as in the previous example, the consumption and remaining capacity may not exceed the initial quantity:

![Capacity tab with Exclude from the target messages in excess of capacity selected: 100 consumed, 50 remaining.](assets/campaign_opt_create_capacity_04.png)

The maximum number of messages that can be processed is broken down evenly over the defined availability range. This is particularly relevant for call centers since their maximum number of calls per days is limited. In the case of email deliveries, the **[!UICONTROL Do not limit instantaneous delivery capacity]** option lets you ignore this availability range and send your emails at the same time.

![Capacity tab with Do not limit instantaneous delivery capacity selected, showing 150 consumed and 0 remaining.](assets/campaign_opt_create_capacity_05.png)

>[!NOTE]
>
>In case of an overload, the saved messages are selected according to the formula defined in the delivery properties.

![Delivery properties Typology tab with Capacity settings: Call Center channel capacity and importance formula.](assets/campaign_opt_create_capacity_06.png)

## Monitor consumption {#monitoring-consumption}

By default, capacity rules are for indication purposes only. Select the **[!UICONTROL Exclude messages in excess of capacity from the target]** option to prevent the defined load from being exceeded. In this case, excess messages will be automatically excluded from the deliveries using this typology rule.

To monitor consumptions, view the values displayed in the **[!UICONTROL Consumed]** column of the **[!UICONTROL Capacity]** tab in the typology rule.

![Capacity tab with the exclusion option selected, showing 100 Consumed and 50 Remaining of 150 initial quantity.](assets/campaign_opt_create_capacity_04.png)

To view consumption lines, click the **[!UICONTROL Consumptions]** tab in the rule.
