
# Jayzz - Setup Guide

## 1. Project Overview

Jayzz is an early-stage AI-assisted business growth and marketing automation prototype built using n8n, Google Sheets, Gemini and Gmail.

The project currently contains six independent automation workflows.

## 2. Prerequisites

Before running the workflows, you need:

- An n8n account or compatible n8n installation
- A Google account
- Access to Google Sheets
- Gmail access
- A Google Gemini API connection supported by your n8n setup

## 3. Google Sheets Configuration

Create a Google Spreadsheet named:

`Jayzz CRM - Leads`

The prototype uses two sheets:

### Sheet 1: Email Drafts

Create the following columns in this exact order:

| Column |
|---|
| Lead Name |
| Lead Email |
| Business Name |
| Email Subject |
| Email Body |
| Approval Status |
| Generated At |
| Sent Status |
| Sent At |
| Follow-up Subject |
| Follow-up Body |
| Follow-up Status |
| Follow-up Sent At |
| Journey Status |

### Sheet 2: Abandoned Carts

Create the following columns in this exact order:

| Column |
|---|
| Customer Name |
| Customer Email |
| Business Name |
| Product Name |
| Cart Value |
| Cart Date |
| Purchase Status |
| Recovery Email Subject |
| Recovery Email Body |
| Approval Status |
| Sent Status |

## 4. Importing Workflows

The six workflow JSON files are available in the `workflows` folder.

To import a workflow:

1. Open your n8n instance.
2. Select the workflow import option.
3. Import the required JSON file.
4. Review the imported nodes and connections.
5. Configure the required credentials.
6. Verify Google Sheets document and sheet references.
7. Check email recipient mappings and test data.
8. Execute a controlled test before activating the workflow.

Repeat these steps for each workflow.

## 5. Workflow List

| Workflow | Purpose |
|---|---|
| 01 - Lead Capture and Email Drafting | Captures lead information and generates a welcome email |
| 02 - Welcome Approval and Sending | Sends approved welcome emails |
| 03 - Customer Welcome Journey | Generates scheduled follow-up emails |
| 04 - Follow-up Approval and Sending | Sends approved follow-up emails |
| 05 - Abandoned Cart Recovery | Generates cart recovery email drafts |
| 06 - Cart Recovery Approval and Sending | Sends approved recovery emails |

## 6. Credentials and Configuration

The workflows require connections to:

- Google Sheets
- Gmail
- Gemini AI

Credentials must be configured securely inside n8n.

Do not add API keys, passwords, access tokens or private customer information to workflow JSON files or GitHub.

Some imported workflows may require changes to document references, credentials, recipient fields and other node settings before execution.

## 7. Testing

Use dummy customer information for testing.

Verify that:

- Lead information is saved correctly.
- AI-generated email drafts are created.
- Drafts require human approval.
- Only approved emails are sent.
- Sending statuses and timestamps are updated.
- Follow-up eligibility is checked correctly.
- Cart recovery workflows process eligible records only.

## 8. Important Notes

This setup guide describes the current prototype, not a production deployment.

The abandoned cart workflow currently uses simulated cart records rather than a live e-commerce integration.

Production use would require additional work, including customer consent management, unsubscribe handling, duplicate-send prevention, email authentication, secure infrastructure and live event integrations.

Never test email automation using customer addresses without appropriate permission.
