---
title: Campaign v8 release notes
description: Latest Campaign v8 release
feature: Release Notes
exl-id: 7cf8111d-9f3a-46a4-813a-d4e43a1d1471
TQID: 'https://experienceleague.adobe.com/Zdo52RLQFbxlRNgE54yLDn3yAMmmOqxKyRhnCJa0Xwg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
---
# Latest releases {#latest-release}

This page lists new capabilities, improvements and fixes coming with Campaign v8 (console) **latest releases**. Learn more about Campaign releases, versions, and upgrades in [this page](upgrades.md). Other releases are listed in the Previous releases section of this documentation. 

## Release 8.10.1 {#release-8-10-1}

>[!NOTE]
>
>Release 8.10.1 is a Limited Availability (LA) release.

_November 26, 2026_

### Features {#features-8-10-1}

<!--
* **Secure storage of encryption keys**: The XtkKey and XtkSecretKey encryption keys are now moved out of the Campaign database to a dedicated secure key store, separating encryption keys from the data they protect. Compatibility with existing encrypted data is preserved. This feature is disabled by default. Contact Adobe to enable it. (NEO-98166)
* **Encryption of stored personal data (PII)**: This release adds encryption for supported delivery-related PII, including preparation data, quarantines and real-time event data, across FFDA Marketing, Mid-sourcing and Message Center instances. It uses securely managed encryption keys and works with the encryption you already use for the tables you own. This opt-in feature is disabled by default. Contact Adobe to enable it. It is currently not supported on non-FFDA instances or instances with Dynamic Reporting enabled. (NEO-97802)
-->
* **Linked-schema read filtering**: Schema-level read restrictions now also apply to data accessed through linked schemas, including workflow queries and enrichments. Previously, these filters applied only when the protected schema was the main query dimension. This capability is disabled by default. To enable it on an instance, create the **FeatureFlag_XtkQuery_ApplySysFilterOnLinks** option with the value 1. (NEO-86385)

### Improvements {#improvements-8-10-1}

* Memory usage for Amazon S3 uploads has been reduced. Multipart upload data is now streamed directly from disk instead of being buffered in memory, preventing memory usage from growing with the size of the exported file. (NEO-96666)
* Campaign execution has been improved. Continuous deliveries that are already started, being retried, paused or being canceled are no longer counted as running jobs, avoiding unnecessary delays in campaign execution. (NEO-98699)

### Fixes {#fixes-8-10-1}

* Fixed an issue where overlays were missing in the Hot Clicks report for links containing decimal HTML character references. Actual click tracking and counting were unaffected. (NEO-95898)
