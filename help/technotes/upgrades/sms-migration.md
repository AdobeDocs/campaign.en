---
title: Moving to the new SMS connector v2
description: Learn how to move to the new SMS connector v2
feature: Technote
role: Admin
exl-id: 61a5a3e8-59f8-47ea-afc9-66ec243b8265
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: ab81f6c3-9317-564f-af92-6670a8784294
    internal-label: Technote
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Moving to the new SMS connector v2

>[!BEGINSHADEBOX]

**On this page:** Learn why to move to the new SMS connector v2 so that you can benefit from lower latency, higher throughput, and an SMS process that simplifies troubleshooting, and how to request the migration from Adobe with Managed Cloud Services.

>[!ENDSHADEBOX]

Adobe Campaign v8 introduces a new **dedicated SMS process connector** (v2), which offers improved performance and reliability compared to the legacy MTA-based SMS connector.

## Why Switch to the v2 connector

The dedicated SMS process introduces support for SMPP transceiver mode, reducing connection count and improving resource efficiency, while still supporting transmitter/receiver setups if needed. It offers significantly greater stability, with faster recovery from errors, persistent connections, and no reliance on local files or inter-process communication. Performance is also improved, with lower latency, higher throughput, and intelligent microbatching to balance speed and reliability. Additionally, the isolation of the SMS process simplifies troubleshooting and minimizes cross-channel impact. These enhancements make the dedicated connector a more robust and scalable solution for SMS delivery.

## Configuration

With Adobe Campaign Managed Cloud Services, the server configuration and SMS connector migration are managed by Adobe. This technical procedure requires direct access to the server configuration files and database operations.

If you need to migrate to the new SMS connector v2, contact your Adobe representative or Adobe Customer Care. They will schedule and perform the necessary updates for your instance.

For more information about the SMS channel in Campaign v8, refer to the [SMS documentation](../../v8/send/sms/sms.md).
