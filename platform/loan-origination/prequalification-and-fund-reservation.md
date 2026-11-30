---
description: Submit a prequalification and reserve program funds for a loan.
---

# Prequalification and Fund Reservation

**Who this is for:** Loan Officers and Members with Can Edit or Full Access

You start every loan the same way, by creating a new application. For programs with prequalification conditions, the loan begins in a prequalification stage. It moves to qualified once those conditions are met. After the loan is qualified, the Loan Officer creates the loan application from it. For programs without prequalification conditions, you go straight to the application. See [Create a Loan Application](create-a-loan-application.md).

## Before you start

* You have Can Edit or Full Access on the branch.
* You have the borrower's loan file (MISMO) and supporting documents.
* The program you need is visible to the Loan Officer. If it is not, see [Troubleshooting Access](../getting-started/troubleshooting-access.md).

## Steps

{% stepper %}
{% step %}
### Create a new application

On the **Applications** page, select **Create New Application**. This is the same action you use for any loan.

<figure><img src="../.gitbook/assets/lo-09-start-application.png" alt="Applications page with the Create New Application button highlighted"><figcaption></figcaption></figure>
{% endstep %}
{% step %}
### Import the loan file (MISMO)

On the **Import** step, drop the borrower's MISMO file in the **MISMO file** box, or click to browse. Only XML files up to 5MB work. Select **Import & Continue**. To enter the details yourself, select **Continue without import** instead.

<figure><img src="../.gitbook/assets/lo-03-mismo-upload.png" alt="Import step with a MISMO file upload box"><figcaption></figcaption></figure>
{% endstep %}
{% step %}
### Check property and loan information

On the **Property & Loan Information** step, review the details. Correct anything that is wrong or missing.

<!-- TODO: confirm field labels -->
<!-- SCREENSHOT: lo-04-prequal-property-loan.png | Property and loan information screen -->
{% endstep %}
{% step %}
### Check borrower information

On the **Borrower Information** step, review the borrower details. Correct anything that is wrong or missing.

<!-- SCREENSHOT: lo-05-prequal-borrower.png | Borrower information screen -->
{% endstep %}
{% step %}
### Check liabilities

On the **Liabilities** step, review the borrower's liabilities. Correct anything that is wrong or missing.

<!-- TODO: confirm what this step shows for a prequalification -->
<!-- SCREENSHOT: lo-06a-prequal-liabilities.png | Liabilities screen -->
{% endstep %}
{% step %}
### Upload documents

On the **Documents Upload** step, add the supporting documents for the borrower.

<!-- TODO: confirm required document list -->
<!-- SCREENSHOT: lo-06-prequal-documents.png | Documents upload screen -->
{% endstep %}
{% step %}
### Review and submit

On the **Prequalification Review** step, check the **Loan Overview**. Select **Submit** when it looks right. Select **Save & exit** to finish later.

<figure><img src="../.gitbook/assets/lo-07-prequal-review.png" alt="Prequalification Review step showing the loan overview"><figcaption></figcaption></figure>
{% endstep %}
{% step %}
### Reserve and accept

When the loan is qualified, make the reservation and accept the result.

<!-- TODO: confirm label for reservation and acceptance actions -->
<!-- SCREENSHOT: lo-08-reservation-accept.png | Reservation and acceptance screen -->
{% endstep %}
{% endstepper %}

## What happens next

Once the loan is qualified, the Loan Officer creates the loan application from it. See [Create a Loan Application](create-a-loan-application.md).

## Common issues

{% hint style="info" %}
**I can't submit.** Check that you have Can Edit or Full Access. Email support@homium.io to change access.
{% endhint %}

{% hint style="info" %}
**The file will not upload.** Check that it is an XML file under 5MB. Try again. If it still fails, email support@homium.io.
{% endhint %}
