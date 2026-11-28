
# Jayzz - System Architecture

## Overview

Jayzz is an AI-assisted business growth and marketing automation platform prototype. It uses n8n to coordinate customer data, AI-generated communication, approval workflows and email delivery.

## Architecture Diagram

```mermaid
flowchart TD
    A[Customer Lead Form] --> B[n8n Lead Capture]
    B --> C[Google Sheets CRM]
    B --> D[Gemini AI]
    D --> E[Welcome Email Draft]
    E --> F[Human Approval]
    F --> G[Welcome Email Sending]
    G --> H[Email Status Tracking]

    H --> I[48-Hour Follow-up]
    I --> J[Gemini AI Follow-up Draft]
    J --> K[Human Approval]
    K --> L[Follow-up Email Sending]

    M[Abandoned Cart Data] --> N[n8n Cart Recovery]
    N --> O[Gemini AI Recovery Draft]
    O --> P[Human Approval]
    P --> Q[Recovery Email Sending]
    Q --> R[Sending Status Tracking]

    C --> S[Google Sheets Data Storage]
    H --> S
    L --> S
    R --> S
```

## Core Components

### 1. Workflow Automation
n8n coordinates the different workflows, processes customer records and manages scheduled tasks.

### 2. Customer Data Storage
Google Sheets acts as the temporary CRM and stores customer details, email drafts, approval statuses and sending records.

### 3. AI Content Generation
Gemini generates personalised welcome emails, follow-up emails and abandoned cart recovery emails based on available customer and business information.

### 4. Human Approval
Emails require manual approval before they are sent. This provides a review step before customer communication.

### 5. Email Delivery
Gmail is used to send approved email drafts and update their delivery workflow status.

## Current Prototype Scope

- Lead capture and CRM record creation
- AI-generated welcome emails
- Welcome email approval and sending
- Scheduled customer follow-ups
- Follow-up approval and sending
- Abandoned cart recovery email generation
- Cart recovery approval and sending

## Technology Stack

- n8n - Workflow automation
- Google Sheets - Temporary CRM and data storage
- Google Gemini - AI content generation
- Gmail - Email delivery
- GitHub - Version control and project documentation

## Current Limitations

This is an early-stage working prototype. It uses Google Sheets and simulated abandoned cart data. Live e-commerce integrations, production database infrastructure, frontend application, analytics dashboard and multi-channel integrations are not yet implemented.
