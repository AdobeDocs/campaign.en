---
title: Campaign Enhanced security add-on
description: Secure configuration guidance for the Campaign Enhanced security add-on
feature: Configuration
role: Developer
level: Experienced
exl-id: 7c586836-82e1-45fb-9c28-18361572e1fa
TQID: 'https://experienceleague.adobe.com/33R4OS8KQrMdktwwbwMUHJe5YG9gZbasiDwrcADS4f4'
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
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
---
# Campaign Enhanced Security add-on {#enhanced-security}

>[!BEGINSHADEBOX]

**On this page:** Learn how to set up Secure Customer-Managed Key integration and Secure Virtual Private Network tunneling so that you can make your network connection more secure and provide improved security for your resources.

>[!ENDSHADEBOX]

This page is part of Adobe's [publicly available recommended secure configuration guidance](security.md#public-guidance) for Campaign v8.

To make your network connection more secure and provide improved security for your resources, [!DNL Adobe Campaign] offers a new **Enhanced security** add-on.

This add-on includes two ecosystem features:

* [Secure Customer-Managed Key (CMK) integration](#secure-cmk-integration)

* [Secure Virtual Private Network (VPN) tunneling](#secure-vpn-tunneling)

These features are detailed below.

Some guardrails and limitations relating to the Enhanced security features are listed in this page. In addition, you must make sure all of your Secure CMK integration / Secure VPN tunneling use cases are working. 

Once these capabilities are implemented, Adobe monitors:

* Your instance availability, and proceed with alerting if the key is not available.

* The VPN tunnels, and proceed with alerting in case any issue arises.

## Secure Customer-Managed Key integration {#secure-cmk-integration}

The **Secure Customer-Managed Key (CMK) integration** allows you to encrypt data at rest using your own key through your Amazon Web Services (AWS) account.

Customer managed keys are Key Management Service (KMS) keys in your AWS account that you create, own, and manage. You have full control over these KMS keys, and use them to encrypt and decrypt data. By making you responsible for generating and managing encryption keys, this capacity enables you to have more control over them, including revoking a key.

>[!CAUTION]
>
>In case you revoke a key, you must be aware of the impacts. [Learn more](#cmk-callouts)

To enable the CMK integration with Campaign, follow the steps below:

1. Connect to your [Amazon Web Services (AWS)](https://aws.amazon.com/){target="_blank"} account.

1. Generate a key with auto-rotation on using the AWS Key Management Service (KMS). [Learn how](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html){target="_blank"}.

1. Apply the policy provided to you by Adobe into your AWS account, in order to grant access to your resources. [Learn more](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-services.html){target="_blank"}. <!--link TBC-->

1. Share your [Amazon Resource Name (key ARN)](https://docs.aws.amazon.com/kms/latest/developerguide/find-cmk-id-arn.html){target="_blank"} with [!DNL Adobe Campaign]. To do this, contact your Adobe representative. <!--or Adobe transition manager?-->

1. Create and test the Amazon EventBridge rules to enable the monitoring of your keys by Adobe.​ [Learn more](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html){target="_blank"}.


### Guardrails and limitations {#cmk-callouts}

The following guardrails and limitations apply to the CMK integration with Adobe Campaign v8:

* Adobe does not provide an [Amazon Web Services (AWS)](https://aws.amazon.com/){target="_blank"} account. You must have your own AWS account and set it up to generate and share your key with Adobe.

* Only [AWS Key Management Service](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html){target="_blank"} (KMS) keys are supported. No customer-generated keys outside KMS can be used.​

* Downtime is expected during the first-time setup. ​The downtime duration depends on the size of your database.

* As a customer, you own and maintain the key. You must reach out to Adobe in case of any change to your key.​

* You can audit your key using [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html){target="_blank"} and revoke it if needed.​

* In case you revoke, disable or delete the key, your encrypted resources and instance become inaccessible until you revert the corresponding action.

    >[!CAUTION]
    >
    >If you disable the key and do not revert this action within 7 days, your database can only be recovered from backup.
    >
    >If you delete the key and do not revert this action within 30 days, then all your data is permanently deleted and will be lost.​

## Secure Virtual Private Network tunneling {#secure-vpn-tunneling}

The **Secure Virtual Private Network (VPN) tunneling** is a site-to-site VPN that provides secure access for your data in transit over a private network, from your premises to the [!DNL Adobe Campaign] instance.

<!--As it connects two networks together, it is a site-to-site VPN.-->

To ensure High Availability (HA), it uses two tunnels to avoid any outage in case an issue happens on one tunnel.

Three use cases are supported:

* Federated Data Access (FDA) over VPN, to access your on-premise database from the Campaign instance over VPN

* Instance login over VPN from a thick client

* Instance SFTP access over VPN

>[!CAUTION]
>
>On-premise and Cloud databases are supported. [Learn more](#vpn-databases)

To ensure proper use of this feature, follow the guidelines below:

* Set up your side VPN based on the Adobe-side VPN configuration.

* Keep both tunnels up for High Availability.

* Monitor your side tunnel.

* You must be the initiator of the tunnel, and be aligned to reinitiate the connection if the tunnel goes down.

* Set up a retry mechanism at your end in case connection failures happen.

### Supported databases and devices {#vpn-databases}

The following on-premise databases are supported:

* MySQL
* Netezza
* Oracle
* SAP HANA
* SQL Server
* Sybase
* Teradata
* Hadoop via HiveSQL
* PostgreSQL

Cloud databases are supported. Refer to the [compatibility matrix](../start/compatibility-matrix.md#FederatedDataAccessFDA).

>[!NOTE]
>
>* VPN connectivity to third parties or external vendors is not supported.
>
>* Adobe-managed additional VPNs to private Cloud databases are not included.
