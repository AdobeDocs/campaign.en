---
title: Why use Campaign Standard APIs?
description: Learn more on Campaign Standard APIs and why using them.
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: ef045e5d-cd02-44a0-9a1e-d468483a38d9
TQID: 'https://experienceleague.adobe.com/LQcvDU0T852Mq-1DtFQSsQ-Wpg5eQfh5I7--MsfNBqU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
---
# Why using Campaign Standard APIs {#why-using-campaign-standard-apis}

>[!BEGINSHADEBOX]

**On this page:** Learn how Campaign Standard APIs support sign-up landing pages and profile preference management, and how to import a JSON collection of pre-designed API requests into Postman so that you can familiarize yourself with Campaign Standard APIs requests.

>[!ENDSHADEBOX]

Adobe Campaign Standard provides APIs which allow existing systems to integrate with the Campaign platform to solve real-world problems in real-time.

Public websites like the sign-up or opt-out page need to connect to backend systems to store profile information. Backend systems like Adobe Campaign have the flexibility and power to ingest profile data into and to perform custom operations on it.

Here are some examples:

* Prospects online registration.
* Existing customer profile and marketing communication preference management.
<!--* Event based transactional communication triggering – order confirmation, booking Itinerary, password reset, etc.-->
* Even cart abandonment email communication.

Sign up landing pages provide a way for customers or prospects to register their name and email address. Once Campaign Standard captures the profile information and preferences, it can send personalized messages based on the person's interests.

They are built with the elements below:

1. A registration form with campaign API listeners.

    ![alt text](assets/apis_uc1.png)

1. Custom actions to be taken based on checkboxes. A customer selecting "Email Special Offers" would be sent a different custom mail with a gift coupon compared to the normal registration process.

    ![alt text](assets/apis_uc2.png)

1. A profile may change their details after clicking the "Update Details" link in the email. This brings the profile to the "Update your Profile and Preference Details" page. To perform the operation, the profile details (Pkey) are passed to the Campaign server and the profile is retrieved and represented. Once the profile clicks the "Update" button, the information is updated into the system (via a PATCH command).

    ![alt text](assets/apis_uc3.png)

A collection of requests is available to help you familiarize yourself with Campaign Standard APIs requests. This collection in JSON format provides pre-designed API requests representing common use cases.

The steps below describe a step-by-step use case to import and use the collection to create a profile in the Campaign Standard database.

>[!NOTE]
>
>Our example uses Postman. However, feel free to use your favorite REST client.

1. Download the JSON collection by clicking [here](https://helpx.adobe.com/content/dam/help/en/campaign/kb/working-with-acs-api/_jcr_content/main-pars/download_section/download-1/KB_postman_collection.json.zip).

1. Open Postman, then select the **File** / **Import** menu.

1. Drag and drop the downloaded file into the window. Pre-designed API requests display, ready to be used.

    ![alt text](assets/postman_collection.png)

1. Select the **Creating a profile** request, then update the POST request and the **Headers** tab with your own information (&lt;ORGANIZATION&gt;, &lt;API_KEY&gt;, &lt;ACCESS_TOKEN&gt;). For more on this, refer to [Setting-up API access](setting-up-api-access.md).

    ![alt text](assets/postman_uc1.png)

1. Fill in the **Body** tab with the information you want to add to the new profile, then click the **Send** button to execute the request.

    ![alt text](assets/postman_uc2.png)

1. Once an object is created, a primary key (PKey) is associated to it. It is visible in the request response, as well as other attributes.

    ![alt text](assets/postman_uc3.png)

1. Open your Campaign Standard instance, then check that the profile is created, with all the information from the payload.

    ![alt text](assets/postman_uc4.png)
