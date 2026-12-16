---
product: campaign
title: Configure filtering rules
description: Learn how to configure filtering rules
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 17507cdf-211f-4fa2-abb9-33d4f6dc47bb
TQID: 'https://experienceleague.adobe.com/4dOJKJq9bGT93592ugAfrbQU27OBBpUp25QRpzDqtW0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
# Filtering rules{#filtering-rules}

>[!BEGINSHADEBOX]

**On this page:** Learn how to create a filtering rule to prevent communications from being sent to recipients who are underage, condition it on the linked delivery or delivery outline, and use a filtering typology.

>[!ENDSHADEBOX]

Use filtering rules to select messages to exclude based on criteria defined in a query. These rules are linked to a targeting dimension.

Filtering rules can be linked to other types of rules (control, pressure, etc.) in typologies, or grouped in a dedicated **Filtering** typology. [Learn more](#create-and-use-a-filtering-typology).

## Create a filtering rule {#create-a-filtering-rule}

For example, you can filter your newsletter subscribers to prevent communications from being sent to recipients who are underage.

To define this filter, apply the following steps:

1. Browse to the **[!UICONTROL Administration > Campaign management > Typology management > Typology rules]** folder of Campaign exporer and click the **New** icon to create a typology rule.
1. Create a **[!UICONTROL Filtering]** typology rule applicable to all channels.

   ![New typology rule with Filtering as the rule type and the All channels option selected in the Channel list.](assets/campaign_opt_create_filter_01.png)

1. From the **Filter** tab change the default targeting dimension to **Subscriptions** (**nms:subscription**).

   ![Filter tab with the Subscriptions (nms) schema selected as the targeting dimension.](assets/campaign_opt_create_filter_02.png)

1. Create the filter using the **[!UICONTROL Edit the query from the targeting dimension...]** link.

   ![Edit filtering query dialog, Target type step, with Filtering conditions selected.](assets/campaign_opt_create_filter_03.png)

1. Filter on the recipient age and save the filtering condition.

   ![Edit filtering query dialog with the condition Age (recipient/@age) greater than 18.](assets/campaign_opt_create_filter_03b.png)

1. From the **Typologies** tab, link this rule to a campaign typology and save it.

   ![Typologies tab of the filtering rule with the Add typologies dialog and the Newsletters typology selected.](assets/campaign_opt_create_filter_04.png)

When this rule is used in a delivery, underage subscribers are excluded automatically. A specific message indicates when the rule is applied:

![Delivery analysis log with an arrow on the lines applying the Exclude addresses and Exclude domains rules.](assets/campaign_opt_create_filter_05.png)

## Condition a filtering rule {#condition-a-filtering-rule}

You can restrict the application field of the filtering rule based on the linked delivery or delivery outline.

To do this, go to the **[!UICONTROL General]** tab of the typology rule, select the type of restriction to apply and create the filter.
<!--
![](assets/campaign_opt_create_filter_06.png)
-->


In this case, even if the rule is linked to all deliveries, it will only be applied to those which match the criteria of the defined filter.

>[!NOTE]
>
>Typologies and filtering rules can be used in a workflow, in the **[!UICONTROL Delivery outline]** activity. [Learn more](../workflow/delivery-outline.md).

## Create and use a filtering typology {#create-and-use-a-filtering-typology}

You can create **[!UICONTROL Filtering]** typologies: they only contain filtering rules. 

![Typology with the Type list set to Filtering and its Rules tab listing the filtering rules to apply.](assets/campaign_opt_create_typo_filtering.png)

These specific typologies can be linked to a delivery when the target is selected: in the delivery wizard, click the **[!UICONTROL To]** link, then click the **[!UICONTROL Exclusions]** tab. 

![Select target dialog, Exclusions tab, with the Add a filtering rule link under Filtering rules.](assets/campaign_opt_apply_typo_filtering.png)

Then select the filtering typology to be applied to the delivery. To do this, click the **[!UICONTROL Add]** button and select the typologies to apply.

You can also link filtering rules directly via this tab, without them being grouped in a typology. To do this, use the lower section of the window. 

![Exclusions tab with a filtering typology and a filtering rule added through the two Add buttons.](assets/campaign_opt_select_typo_filtering.png)

>[!NOTE]
>
>Only typologies and filtering rules are available in the selection window.
>
>These configurations can be defined in the delivery template to be applied automatically to all new deliveries created using the template.
>

## Default deliverability exclusion rules {#default-deliverability-exclusion-rules}

Two filtering rules are available by default: **[!UICONTROL Exclude addresses]** ( **[!UICONTROL addressExclusions]** ) and **[!UICONTROL Exclude domains]** ( **[!UICONTROL domainExclusions]** ). During the email analysis, these rules compare the recipient email addresses with the forbidden addresses or domain names contained in an encrypted global suppression list managed in the deliverability instance. If there is a match, the message is not sent to that recipient.

This is to avoid being added to the denylist due to malicious activity, especially the use of a Spamtrap. For example, if a Spamtrap is used to subscribe via one of your web forms, a confirmation email is automatically sent to that Spamtrap, and this results in your address being automatically added to the denylist.

>[!NOTE]
>
>The addresses and domain names contained in the global suppression list are hidden. Only the number of excluded recipients is indicated in the delivery analysis logs.
