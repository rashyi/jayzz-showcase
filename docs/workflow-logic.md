
# Jayzz - Workflow Logic

This document explains the logic behind the six automation workflows currently implemented in the Jayzz prototype.

## 1. Lead Capture and Email Drafting

**Purpose:** Capture new business leads and generate personalised welcome email drafts.

**Process:**
1. A lead submits the input form.
2. n8n captures the name, email address and business name.
3. The lead information is stored in Google Sheets.
4. Gemini generates a personalised welcome email.
5. The generated subject and body are formatted.
6. The email draft is saved in the CRM spreadsheet with a Pending approval status.

**Output:** A new lead record and a welcome email draft awaiting approval.

## 2. Welcome Approval and Sending

**Purpose:** Send welcome emails only after human approval.

**Process:**
1. A scheduled trigger checks the email drafts spreadsheet.
2. The workflow identifies records marked Approved and Not Sent.
3. Gmail sends the approved email to the lead.
4. Google Sheets is updated with the Sent status and timestamp.

**Output:** An approved welcome email is sent and its status is recorded.

## 3. Customer Welcome Journey

**Purpose:** Generate a follow-up email for eligible leads after 48 hours.

**Process:**
1. A scheduled trigger retrieves customer records.
2. The workflow checks the original welcome email's sent timestamp.
3. It identifies records that have passed the 48-hour waiting period.
4. It excludes records that already have a follow-up draft or are otherwise ineligible.
5. Gemini generates a personalised follow-up email.
6. The draft is saved in Google Sheets.
7. The follow-up status is updated to Pending Approval.

**Output:** A follow-up email draft awaiting human approval.

## 4. Follow-up Approval and Sending

**Purpose:** Send approved follow-up emails.

**Process:**
1. A scheduled trigger retrieves customer records.
2. The workflow checks for follow-up drafts marked Approved.
3. Gmail sends the follow-up email.
4. Google Sheets records the Sent status and sending timestamp.
5. The customer journey status is updated.

**Output:** An approved follow-up email is sent and tracked.

## 5. Abandoned Cart Recovery

**Purpose:** Generate personalised recovery emails for abandoned carts.

**Process:**
1. The workflow retrieves abandoned cart records from Google Sheets.
2. It checks purchase status and recovery eligibility.
3. Gemini generates a recovery email using available customer and product information.
4. The generated subject and body are formatted.
5. The recovery draft is saved in Google Sheets.
6. The approval status is set to Pending Approval and the sent status to Not Sent.

**Output:** A cart recovery email draft awaiting approval.

**Current limitation:** Cart records are simulated test data. There is no live Shopify or other e-commerce integration yet.

## 6. Cart Recovery Approval and Sending

**Purpose:** Send approved abandoned cart recovery emails.

**Process:**
1. A scheduled trigger retrieves abandoned cart records.
2. The workflow checks that:
   - Purchase Status is Abandoned.
   - Approval Status is Approved.
   - Sent Status is Not Sent.
3. Gmail sends the recovery email.
4. Google Sheets updates the sent status to Sent.

**Output:** An approved cart recovery email is sent and its status is recorded.

## Shared Design Principles

### Human-in-the-loop approval
AI generates communication drafts, but a human must approve them before sending.

### Workflow separation
Draft generation and email delivery are handled by separate workflows.

### Status-based processing
Google Sheets statuses determine which records are eligible for processing.

### Scheduled automation
Scheduled triggers periodically check for eligible records and execute the relevant workflow logic.

### Traceability
The prototype records approval and sending statuses, along with relevant timestamps.

## Current Limitations

- No live e-commerce event integration.
- Google Sheets is used as temporary data storage.
- No dedicated frontend or customer-facing dashboard.
- No production-grade analytics or reporting engine.
- Duplicate prevention and production email compliance require further development.
