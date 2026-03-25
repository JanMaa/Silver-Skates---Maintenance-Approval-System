# 🛼 Silver Skates: Maintenance Approval System

![Workflow Overview](./assets/Silver-Skates-Maintenance-Approval-System-n8n-Workflow.jpg)

## Overview

This n8n automation system streamlines the maintenance service request and approval pipeline for **Silver Skates**. When a customer or front desk staff submits a maintenance service request, the system validates the input, intelligently routes it through either an automatic approval path or a senior technician review process, notifies all relevant stakeholders at every decision point, and confirms the outcome back to the customer — all with a global error capture layer running in the background.

The automation is composed of **three interconnected sub-workflows**, each handling a distinct stage of the maintenance approval lifecycle.

***

## 🗂️ Workflow Architecture

| Sub-Workflow | Trigger | Primary Function |
|---|---|---|
| Service Request → Input Validation → Auto Approve/Approval Request | Webhook (POST) | Intake, validate, and route service requests |
| Senior Tech Decision → Alert Front Desk/Customer | Webhook (GET) | Process tech decisions and notify stakeholders |
| Capture and Log Global System Errors | Error Trigger | Catch, log, and alert on system-wide failures |

***

## ⚙️ Sub-Workflow Breakdown

### 1. 📥 Service Request → Input Validation → Auto Approve/Approval Request

**On Auto-Approve Path:**
- Logs request as *Auto Approved* to Google Sheets
- Sends invoice ready notification to Customer via Gmail
- Alerts Front Desk of auto-approval via Gmail

**On Pending Approval Path:**
- Logs request as *Pending Approval* to Google Sheets
- Generates senior tech decision links, sends approval request via Gmail + Slack
- Sends pending status update to Customer via Gmail

**On Validation Failure:**
- Prepares structured validation error, logs to Google Sheets, alerts Owner via Gmail

***

### 2. 🔧 Senior Tech Decision → Alert Front Desk/Customer

**On Approved:** Updates Google Sheets → Sends confirmation to Customer → Alerts Front Desk via Gmail

**On Rejected:** Updates Google Sheets → Alerts Front Desk with details → Sends rejection notice to Customer via Gmail

***

### 3. 🚨 Capture and Log Global System Errors

Intercepts unhandled failures across all workflow stages, logs them to Google Sheets, and immediately notifies the Owner via Gmail.

***

## 🛠️ Tech Stack & Integrations

| Tool / Service | Usage |
|---|---|
| **n8n** | Core workflow automation platform |
| **Google Sheets** | Request logging, status tracking, and error logging |
| **Gmail** | Notifications for Customer, Senior Tech, Front Desk, and Owner |
| **Slack** | Real-time approval request alert for Senior Tech |
| **Webhooks** | Service request intake and decision callbacks |

***

## 👥 Stakeholder Notification Map

| Event | Notified Party | Channel |
|---|---|---|
| Request auto-approved | Customer + Front Desk | Gmail |
| Request pending approval | Senior Tech | Gmail + Slack |
| Request pending (status update) | Customer | Gmail |
| Request validation failed | Owner | Gmail |
| Senior tech approved | Customer + Front Desk | Gmail |
| Senior tech rejected | Customer + Front Desk | Gmail |
| System error detected | Owner | Gmail |

***

## 🔄 End-to-End Process Flow

```
Customer/Staff Submits Service Request
        │
        ▼
[Service Request Intake & Validation]
        │
        ├── ❌ Invalid → Log Error → Alert Owner
        │
        ▼ ✅ Valid
   Gatekeeper Decision
        ├── ⚡ Auto-Approve → Log → Invoice Customer → Alert Front Desk ✅
        ▼ 🔍 Needs Review
   Notify Senior Tech (Gmail + Slack) → Send Pending Status to Customer
        │
        ▼
[Senior Tech Decision]
        ├── ❌ Rejected → Update Sheet → Alert Front Desk → Notify Customer
        ▼ ✅ Approved
   Update Sheet → Confirm to Customer → Alert Front Desk ✅

[Global Error Handler] ← monitors all stages → Alert Owner
```
