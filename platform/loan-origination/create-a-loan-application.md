---
description: Start a new loan, complete prequalification if the program requires it, and submit the application.
---

# Create a Loan Application

**Who this is for:** Loan Officers and Members with Can Edit or Full Access (on behalf of a Loan Officer)

Every loan starts with **Create New Application**. If the program you choose requires prequalification, the loan goes through prequalification first. Homium reviews and approves it before you can start the application. If the program doesn't require prequalification, you go straight to the application.

## Before you start

* You have Can Edit or Full Access on the branch.
* You have the borrower's MISMO file and supporting documents.
* For non-LO members, you know which Loan Officer will own the loan. Every loan belongs to one Loan Officer and one branch.
* You can save a draft before the initial submission. Loans can't be deleted.
* The program you need is visible to the Loan Officer. If it is not, see [Troubleshooting Access](../getting-started/troubleshooting-access.md).

## Start a new loan

On the **Applications** page, select **Create New Application** in the top right part of the screen. You start every loan this way.

<figure><img src="../.gitbook/assets/lo-09-start-application.png" alt="Applications page with the Create New Application button highlighted"><figcaption></figcaption></figure>

The **Create New Application** dialog has three steps: **Loan Program**, **Property**, and **Loan Details**.

**Loan Program:** Choose a **Loan Product**. Then choose a loan type under **Select Loan Type**. Programs marked **Prequalification Required** go through prequalification next. Select **Next**.

<figure><img src="../.gitbook/assets/lo-09a-create-loan-program.png" alt="Create New Application dialog on the Loan Program step"><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/lo-09b-create-program-list.png" alt="Loan type list with Prequalification Required labels, program names hidden"><figcaption></figcaption></figure>

**Property:** Enter **First Name**, **Middle Name**, and **Last Name**. A MISMO upload later replaces the name with the name on the file. Select the **State** and **County** of the property. Select **Next**.

<figure><img src="../.gitbook/assets/lo-09c-create-property.png" alt="Create New Application dialog on the Property step"><figcaption></figcaption></figure>

**Loan Details:** Fill in **Estimated Purchase Price**, **Estimated First Mortgage Amount**, **Loan Amount**, **Borrower Contribution Amount**, **Estimated Additional Financing**, and **Monthly Household Income**. Select **Create Prequalification**.

<figure><img src="../.gitbook/assets/lo-09d-create-loan-details.png" alt="Create New Application dialog on the Loan Details step"><figcaption></figcaption></figure>

<!-- TODO: confirm the final button label for programs without prequalification conditions -->

## Prequalification

{% hint style="info" %}
This section applies only if your program shows **Prequalification Required**. Otherwise, skip to [Application](#application).
{% endhint %}

{% stepper %}
{% step %}
### Import

Drop the borrower's MISMO file in the **MISMO file** box, or click to browse. Only XML files up to 5MB work. Select **Import & Continue**. To enter the details yourself, select **Continue without import** instead.

<figure><img src="../.gitbook/assets/lo-03-mismo-upload.png" alt="Import step with a MISMO file upload box"><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Property & Loan Information

Review the details. Correct anything that is wrong or missing.

<!-- TODO: confirm field labels -->
<!-- SCREENSHOT: lo-04-prequal-property-loan.png | Property and loan information screen -->
{% endstep %}

{% step %}
### Borrower Information

Review the borrower details. Correct anything that is wrong or missing.

<!-- SCREENSHOT: lo-05-prequal-borrower.png | Borrower information screen -->
{% endstep %}

{% step %}
### Liabilities

Review the borrower's liabilities. Correct anything that is wrong or missing.

<!-- TODO: confirm what this step shows for a prequalification -->
<!-- SCREENSHOT: lo-06a-prequal-liabilities.png | Liabilities screen -->
{% endstep %}

{% step %}
### Documents Upload

Add the supporting documents for the borrower.

<!-- TODO: confirm required document list -->
<!-- SCREENSHOT: lo-06-prequal-documents.png | Documents upload screen -->
{% endstep %}

{% step %}
### Prequalification Review

Check the **Loan Overview**. Select **Submit** to send it to Homium. Select **Save & exit** to finish later.

<figure><img src="../.gitbook/assets/lo-07-prequal-review.png" alt="Prequalification Review step showing the loan overview"><figcaption></figcaption></figure>
{% endstep %}
{% endstepper %}

### Homium review and approval

The Homium team reviews your prequalification. You can't start the application until it is approved. When it is approved, the loan shows a green confirmation message and a **Create application** button at the bottom right. Select **Create application** to continue.

<!-- SCREENSHOT: lo-08-prequal-approved.png | Approved prequalification with green confirmation and Create application button -->
<!-- TODO: confirm exact approval message text, whether users get an email when approved, and whether fund reservation is part of approval -->

## Application

You reach the application one of two ways: by selecting **Create application** on an approved prequalification, or straight from the Create New Application dialog if the program doesn't require prequalification.

{% stepper %}
{% step %}
### Import

Upload the borrower's MISMO file. If the file matches the one from your prequalification, the information you already entered carries over.

<!-- TODO: confirm carry-over behavior when the file differs -->
<!-- SCREENSHOT: lo-10-application-mismo.png | MISMO upload with file selected -->
{% endstep %}

{% step %}
### Verify Originator Information

Check the Loan Officer and branch shown on the loan.

<!-- TODO: confirm field labels -->
<!-- SCREENSHOT: lo-11-originator-info.png | Originator information screen -->
{% endstep %}

{% step %}
### Property & Loan Information

Review the details. Correct anything that is wrong or missing, including how title will be held and the property type.

<!-- TODO: confirm field labels -->
<!-- SCREENSHOT: lo-12-property-loan.png | Property and loan information screen -->
{% endstep %}

{% step %}
### Borrower Information

Review and correct the borrower details.

<!-- SCREENSHOT: lo-12b-application-borrower.png | Borrower information screen -->
{% endstep %}

{% step %}
### Liabilities

Review the borrower's liabilities. Correct anything that is wrong or missing.

<!-- SCREENSHOT: lo-13-liabilities.png | Liabilities screen -->
{% endstep %}

{% step %}
### Initial Application Review

Check the application. Select **Save & exit** to finish later. When it looks right, submit the initial application.

<!-- TODO: confirm label for submitting the initial application -->
<!-- SCREENSHOT: lo-14-initial-review.png | Initial application review screen -->
{% endstep %}
{% endstepper %}

### After the initial submission

The application continues with **Appraisal**, **Application Documents Upload**, **Final Application Review**, and **Confirm and Submit**. See [Loan Phases](loan-phases.md) for what happens at each step.

## Common issues

{% hint style="info" %}
**I can't submit.** Check that you have Can Edit or Full Access. Email support@homium.io to change access.
{% endhint %}

{% hint style="info" %}
**The file will not upload.** Check that it is an XML file under 5MB. Try again. If it still fails, email support@homium.io.
{% endhint %}

{% hint style="info" %}
**I can't find the loan.** Go to the **Applications** page. Use the **All**, **Applications**, and **Prequalifications** tabs, or search by borrower, loan ID, city, address, or ZIP. If it still does not show, check your access level and email support@homium.io.
{% endhint %}

{% hint style="info" %}
**I can't edit the loan.** You need Can Edit or Full Access. Email support@homium.io to change access.
{% endhint %}

{% hint style="info" %}
**I need to remove a loan.** Loans can't be deleted. Contact support@homium.io.
{% endhint %}
