# Jayzz
### AI-Assisted Business Growth & Marketing Automation Platform

Jayzz is an early-stage AI-assisted business growth and marketing automation platform designed to coordinate customer engagement, marketing workflows and business growth activities.

The prototype explores how businesses can automate customer communication, generate personalised marketing content and manage customer journeys through connected workflows.

---

## 1. Project Overview

Jayzz aims to simplify business growth operations by bringing customer engagement and marketing automation into a unified system.

The current prototype focuses on three key use cases:

- **Lead Engagement:** Capturing leads and generating personalised welcome emails.
- **Customer Retention:** Automating follow-up communication through customer journeys.
- **Cart Recovery:** Generating recovery emails for abandoned shopping carts.

## 2. Implemented Workflows

Six n8n workflows have been developed and tested.

| No. | Workflow | Function |
|---|---|---|
| 01 | Lead Capture & Email Drafting | Captures lead details and generates personalised welcome emails |
| 02 | Welcome Approval & Sending | Enables human approval before sending welcome emails |
| 03 | Customer Welcome Journey | Identifies eligible customers and generates 48-hour follow-up drafts |
| 04 | Follow-up Approval & Sending | Approves and sends follow-up emails |
| 05 | Abandoned Cart Recovery | Generates personalised abandoned-cart recovery emails |
| 06 | Cart Recovery Approval & Sending | Approves and sends recovery emails |

## 3. Workflow Screenshots

### 01. Lead Capture & Email Drafting

![Lead Capture and Email Drafting](screenshots/01-lead-capture-and-email-drafting.png.png)

### 02. Welcome Approval & Sending

![Welcome Approval and Sending](screenshots/02-welcome-approval-and-sending.png.png)

### 03. Customer Welcome Journey

![Customer Welcome Journey](screenshots/03-customer-welcome-journey.png.png)

### 04. Follow-up Approval & Sending

![Follow-up Approval and Sending](screenshots/04-follow-up-approval-and-sending.png.png)

### 05. Abandoned Cart Recovery

![Abandoned Cart Recovery](screenshots/05-abandoned-cart-recovery.png.png)

### 06. Cart Recovery Approval & Sending

![Cart Recovery Approval and Sending](screenshots/06-cart-recovery-approval-and-sending.png.png)

## 4. Key Capabilities

- Automated lead capture and CRM record creation.
- AI-assisted personalised email generation using Google Gemini.
- Human-in-the-loop approval before email delivery.
- Automated welcome and follow-up journeys.
- Abandoned-cart recovery workflows.
- Email delivery and journey status tracking.
- Scheduled workflow execution through n8n.

## 5. System Architecture

The prototype connects n8n automation workflows with Google Sheets, Google Gemini and Gmail.

Google Sheets currently acts as the central data layer, while n8n coordinates workflow execution and Gemini generates personalised email content.

See [System Architecture](docs/architecture.md) for the architecture diagram.

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | AI-generated email content |
| Google Sheets | CRM and workflow data storage |
| Gmail | Email delivery |
| GitHub | Version control and project documentation |

## 7. Project Documentation

- [System Architecture](docs/architecture.md)
- [Workflow Logic](docs/workflow-logic.md)
- [Setup Guide](docs/setup-guide.md)
- [Development Roadmap](docs/roadmap.md)

## 8. Current Project Status

**Stage: Working Prototype**

Six automation workflows have been developed and tested using controlled test data.

### Current Limitations

- Google Sheets is being used as temporary CRM storage.
- Abandoned-cart data is simulated rather than connected to a live e-commerce platform.
- No dedicated frontend or analytics dashboard has been implemented.
- Production deployment, consent management, unsubscribe handling and duplicate prevention require further development.

## 9. Future Roadmap

- Develop a dedicated business-facing interface.
- Integrate a production-ready database and CRM layer.
- Connect e-commerce platforms for real-time customer and cart events.
- Expand customer segmentation and automation capabilities.
- Develop campaign analytics and performance reporting.
- Introduce broader business objective-led automation.

---

*Jayzz is an independent prototype exploring AI-assisted business growth and marketing automation.*
