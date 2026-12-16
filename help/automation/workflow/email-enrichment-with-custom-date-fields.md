---
product: campaign
title: Email enrichment with custom date fields
description: Learn how to enrich emails with custom date fields
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 2bb3443c-37d8-4d49-9be1-81217f56823c
TQID: 'https://experienceleague.adobe.com/Mgo8JMtAXLW86GgkEsoVTtMSfUUKPsp-G9lL0p9JBg8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# Email enrichment with custom date fields{#email-enrichment-with-custom-date-fields}

>[!BEGINSHADEBOX]

**On this page:** Learn how to target recipients with a Split activity, add custom date fields with the Enrichment activity, and design an email delivery so that you can use them as validity dates in the email for a special offer.

>[!ENDSHADEBOX]

In this example, we want to send an email with custom data fields to recipients who will celebrate their birthdays this month. The email will include a coupon valid one week before and after their birthdays.

We need to target recipients from a list who will celebrate their birthdays this month with a **[!UICONTROL Split]** activity. Then, using the **[!UICONTROL Enrichment]** activity, the custom data field will act as validity dates in the email for the customer's special offer.

![Workflow: list read, Split with Subset to Enrichment then Email delivery, and Complement to End.](assets/uc_enrichment.png)

To create this example, apply the following steps:

1. In the **[!UICONTROL Targeting and workflows]** tab of your campaign, drag and drop a **[!UICONTROL Read list]** activity to target your list of recipients.
1. The list to be processed can be specified explicitly, computed by a script or localized dynamically, according to options selected and parameters defined here.

   ![Read list activity with the list specified explicitly and the Source filtering section.](assets/uc_enrichment_1.png)

1. Add a **[!UICONTROL Split]** activity to differentiate recipients who will celebrate their birthdays this month from other recipients.
1. To split your list, in the **[!UICONTROL Filtering of selected records]** category, select **[!UICONTROL Add a filtering condition on the inbound population]**. Then, click **[!UICONTROL Edit]**.

   ![Split Subsets tab with Add a filtering condition on the inbound population and the Edit link highlighted.](assets/uc_enrichment_2.png)

1. Select **[!UICONTROL Filtering conditions]** then click the **[!UICONTROL Edit expression]** button to filter the month of the recipient's birthday.

   ![Target element window with the Edit expression button highlighted next to the Expression field.](assets/uc_enrichment_3.png)

1. Click **[!UICONTROL Advanced Selection]** then **[!UICONTROL Edit the formula using an expression]** and add the following expression: Month(@birthDate).
1. In the **[!UICONTROL Operator]** column, select the **[!UICONTROL equal to]**.
1. Further filter your condition, by adding the **[!UICONTROL Value]** month of the current date: Month(GetDate()).

   This will query recipients whose birthday's month corresponds to the current month.

   ![Target element condition: month of date of birth equal to month of current date plus 14 days.](assets/uc_enrichment_4.png)

1. Click **[!UICONTROL Finish]**. Then, in the **[!UICONTROL General]** tab of your **[!UICONTROL Split]** activity, click the **[!UICONTROL Generate complement]** in the **[!UICONTROL Results]** category.

   With the **[!UICONTROL Complement]** result, you can add a delivery activity or update a list. Here, we just added an **[!UICONTROL End]** activity.

   ![Split General tab with the Generate complement option checked in the Results section.](assets/uc_enrichment_6.png)

You now need to configure your **[!UICONTROL Enrichment]** activity:

1. Add an **[!UICONTROL Enrichment]** activity after your subset to add your custom date fields.

   ![Workflow with an Enrichment activity added to the Subset transition of the Split activity.](assets/uc_enrichment_7.png)

1. Open your **[!UICONTROL Enrichment]** activity. In the **[!UICONTROL Complementary information]** category, click **[!UICONTROL Add data]**.

   ![Enrichment activity with the Add data link highlighted in the Complementary information section.](assets/uc_enrichment_8.png)

1. Select **[!UICONTROL Data linked to the filtering dimension]** then **[!UICONTROL Data of the filtering dimension]**.
1. Click the **[!UICONTROL Add]** button. 

   ![Data to add window with the Add button highlighted next to the Output columns list.](assets/uc_enrichment_9.png)

1. Add a **[!UICONTROL Label]**. Then, in the **[!UICONTROL Expression]** column, click **[!UICONTROL Edit expression]**.

   ![Output columns with the Birthdate label and the Edit expression button highlighted in the Expression column.](assets/uc_enrichment_10.png)

1. First, we need to target the week before the birthdate as the **Validity start date** with the following **[!UICONTROL Expression]**: `SubDays([target/@birthDate], 7)`.

   ![Output columns with the Birthdate label and the expression Date of birth (target/@birthDate).](assets/uc_enrichment_11.png)

1. Then, to create the custom date field **Validity end date** which will target the week after the birthdate, you need to add the **[!UICONTROL Expression]**: `AddDays([target/@birthDate], 7)`.

   You can add a label to your expression.

   ![Output columns listing Birthdate and the Validity start date column with its expression and alias.](assets/uc_enrichment_12.png)

1. Click **[!UICONTROL Ok]**. Your enrichment is now ready.

After your **[!UICONTROL Enrichment]** activity, you can add a delivery. In this case, we added an email delivery to send recipients a special offer with validity dates to customers celebrating their birthdays this month.

1. Drag and drop an **[!UICONTROL Email delivery]** activity after your **[!UICONTROL Enrichment]** activity.

   ![Workflow with an Email delivery activity added after the Enrichment activity.](assets/uc_enrichment_15.png)

1. Double-click your **[!UICONTROL Email delivery]** activity to start personalizing your delivery.
1. Add a **[!UICONTROL Label]** to your delivery and click **[!UICONTROL Continue]**.
1. Click **[!UICONTROL Save]** to create your email delivery.
1. Check in the **[!UICONTROL Approval]** tab of the email delivery **[!UICONTROL Properties]** that the **[!UICONTROL Confirm delivery before sending option]** is checked.

   Then, start your workflow to enrich your outbound transition with the targeted information.

   ![Delivery properties Approvals tab with Confirm the delivery before sending checked.](assets/uc_enrichment_18.png)

You can now start designing your email delivery with the custom date fields created in the **[!UICONTROL Enrichment]** activity.

1. Double-click your **[!UICONTROL Email delivery]** activity.
1. Add your target extensions to your email. It should be inside the following expression in order to configure the format of your validity dates:

   ```
   <%=
           formatDate(targetData.alias of your expression,"%2D.%2M")  %>
   ```

1. Click ![Personalization toolbar button with a drop-down arrow.](assets/uc_enrichment_16.png). Select **[!UICONTROL Target extension]** then the previously created custom validity dates with the **[!UICONTROL Enrichment]** activity to add your extension to the formatDate expression.

   ![Personalization menu Target extension submenu listing validity start date and validity end date.](assets/uc_enrichment_19.png)

1. Configure your email content as needed.

   ![Email HTML content with formatDate expressions using targetData fields for the validity dates.](assets/uc_enrichment_17.png)

1. Preview your email to check if your custom date fields were correctly configured

   ![Email Preview tab showing the birthday message with the validity dates 12/20 to 01/03 filled in.](assets/uc_enrichment_20.png)

Your email is now ready. You can start sending your proofs and confirm your delivery to send your birthday emails.
