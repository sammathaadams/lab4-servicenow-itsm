# Lab 4 — ServiceNow ITSM: Incident, Change & Service Catalog Management

## Overview

This lab deploys a free ServiceNow Personal Developer Instance (PDI) and walks through the four core ITSM workflows used across enterprise IT: creating and resolving an incident, building a self-service catalogue item, running a change request through CAB approval, and reporting on ticket metrics.

**Platform:** ServiceNow Personal Developer Instance (SaaS, free forever, no credit card)
**Modules used:** Incident · Change Management · Service Catalog · Reports
**Certification alignment:** CompTIA A+ · Network+ · ITIL 4 Foundation

---

## Business Context

When users report IT problems, those problems need to be tracked, routed, prioritised, assigned, worked, and resolved — consistently and auditably. Without a structured system, things fall through the cracks: a server goes down, three people report it to three different team members, nobody knows who's working it, and a one-hour fix takes four hours.

ServiceNow is how most enterprise IT organisations solve this. It's one of the most widely deployed ITSM platforms in the world — incidents follow a defined workflow, change requests require CAB approval before work begins, and service requests come from a catalogue with predefined fulfilment steps instead of a phone call to the help desk. Anyone going into IT support will use ServiceNow or something built exactly like it from their first week on the job.

| Role | How this lab applies |
|---|---|
| IT Support / Help Desk | Creating and resolving incidents — the core daily task |
| Sysadmin | Change management — logging, approving, and documenting infrastructure changes |
| IT Service Manager | Building service catalogues, defining workflows, reporting on SLA compliance |
| Cloud Engineer | Change requests, incident management, and service requests for cloud resources |

---

## Prerequisites

- Free email address (no credit card required — ServiceNow PDI never expires or charges)
- Git installed locally (`git --version`)
- GitHub CLI installed and authenticated (`gh auth status`)
- Basic familiarity with ITIL terms (incident, problem, change, service request) is helpful but not required — see the ITIL reference table in the SOP

---

## Architecture

![Lab 4 ServiceNow ITSM Architecture](screenshots/architecture.svg)

Unlike Labs 1–3, this lab has no cloud infrastructure to provision — ServiceNow PDI is a fully hosted SaaS platform, so there's no VM, VNet, or NSG to stand up. The instance is reached directly over HTTPS from any browser.

| Resource | Value | Type |
|---|---|---|
| ServiceNow Instance | `devXXXXX.service-now.com` | Personal Developer Instance (SaaS) |
| Release | Washington (or newer stable) | ServiceNow platform release |
| GitHub Repository | `sammathaadams/lab4-servicenow-itsm` | Public portfolio repo |

> **⚠ Navigation workaround — Change Management:** On this PDI, the Change module isn't pinned in the **All** application menu, and it won't surface no matter what you type into the app navigator's filter box either. The reliable path is the **global search bar** (top nav, magnifying glass icon): search **"change request"** → select **Change Requests** → **Go to list view** → **New** → choose **Normal** (not Standard — Standard change templates are pre-approved and skip the manual CAB approval step this lab demonstrates). See Step 5 below for the full walkthrough with screenshots.

---

## Steps

### 1. Initialize the Project Repository

Create the local project directory, initialize Git, scaffold the folder structure, and push to GitHub.

```bash
cd ~/Documents/Repos
mkdir lab4-servicenow-itsm
cd lab4-servicenow-itsm
git init
echo "# Lab 4 — ServiceNow ITSM" > README.md
mkdir screenshots
git add .
git commit -m "initial commit: lab4-servicenow-itsm project structure"
gh repo create lab4-servicenow-itsm --public --source=. --remote=origin --push
```

---

### 2. Provision Your Free ServiceNow PDI

1. Go to **developer.servicenow.com** and sign up with email and password — no credit card
2. Click **Request Instance**, select the latest stable release (Washington or newer), and click **Request**
3. Wait 10–15 minutes for provisioning, then log in at your instance URL (`devXXXXX.service-now.com`)

> **Keep it active:** ServiceNow hibernates PDIs idle for 10 days and reclaims instances idle for 30 — log in at least once a week or you'll lose your work and have to start over.

---

### 3. Create and Work an Incident

Simulated scenario: a user can't access Outlook. Log the incident, work it, and close it with resolution notes — the single most common task in any IT support role.

**Navigate:** Service Desk → Incidents → New

| Field | Value |
|---|---|
| Caller | Abel Tuter |
| Category / Subcategory | Software / Email |
| Short description | User cannot access Outlook — error: Cannot connect to server |
| Priority | 3 — Moderate |
| Assignment Group | Service Desk |

Work the ticket: set State to In Progress, assign it to yourself, add a work note, add resolution notes, then close it.

![Closed incident INC0010001 — Priority 3-Moderate, assigned to Beth Anglin](screenshots/incident-INC0010001-closed.png)

![Activity log — full incident lifecycle and work notes from New through Closed](screenshots/incident-activity-log.png)

![Resolution Information tab — resolution notes documenting the fix](screenshots/incident-resolution-notes.png)

---

### 4. Build a Service Catalogue Item

Service catalogue items let users self-serve common requests without calling the help desk.

**Navigate:** Service Catalog → Catalog Definitions → Maintain Items (not "Catalogs → Service Catalog" — that opens the live storefront, not the admin form)

Create a **New Laptop Request** item under the Hardware category, with fulfillment group **IT Hardware Team**, then add four variables: Requester Name, Business Justification, Required By Date, and Laptop Model Preference. Save and preview to confirm it appears in the portal.

![New Laptop Request catalogue item — live order form with all four variables](screenshots/catalog-new-laptop-request-form.png)

![Catalog search results confirming the item is published under Hardware](screenshots/catalog-search-results.png)

---

### 5. Create a Change Request with CAB Approval

Change requests require manager approval before work begins on production infrastructure — a core ITIL control that prevents uncoordinated changes.

**Navigate:** Change isn't in the **All** menu on this PDI. Use global search instead:

1. Click the global search icon (top nav) and type **change request**
2. Select **Change Requests** → click **Go to list view**
3. Click **New** in the upper right
4. On the "Create a change request" template picker, click **Normal** — not Standard

![Create a change request template picker — Normal selected over Standard/Emergency](screenshots/change-request-template-picker-normal.png)

Fill in the change (patch deployment scenario), add a Test Plan and Backout Plan under the Planning tab, then click **Submit** to save. Reopen the record and click **Request Approval** to move it to Pending Approval.

![Change request CHG0030001 — Test Plan and Backout Plan completed under the Planning tab](screenshots/change-request-scheduled-with-plans.png)

To approve as the admin user, open the **Approvers** tab, click **Requested** next to the approver's name to open the approval record, then click **Approve**.

![Approvers tab — CAB Approval group, Bernard Laboy approved](screenshots/change-approvers-tab.png)

---

### 6. Build Reports

**Navigate:** Reports → Create New

Build **Incident Volume by Priority — Last 30 Days** as a bar chart (Data: Incident, Group by: Priority, Condition: Created in the last 30 days). For the portfolio, also build **Mean Time to Resolution (MTTR)** by Assignment Group and **Open Incidents by Assigned Agent**.

![Incident Volume by Priority — Last 30 Days bar chart](screenshots/report-incident-volume-by-priority.png)

---

### 7. Commit and Push to GitHub

```bash
cd ~/Documents/Repos/lab4-servicenow-itsm
git add .
git commit -m "feat: servicenow lab4 — incident lifecycle, service catalog item, change approval workflow, reports"
git push
```

---

## Key Skills Demonstrated

- ServiceNow Personal Developer Instance provisioning and platform navigation
- Incident lifecycle management — creation, triage, work notes, resolution, closure
- Service catalogue item design — fields, fulfillment groups, custom variables
- Change management with CAB approval workflow — Normal vs. Standard change types, test/backout planning
- Report building — bar charts, grouping, time-window conditions
- ITIL process mapping — incident, problem, change, service request, SLA, CMDB, knowledge base
- Diagnosing and working around inconsistent application navigation in a live enterprise platform
- Git version control and GitHub portfolio management via CLI

---

## Cleanup

Nothing to tear down — the ServiceNow PDI is permanently free with no ongoing cost, unlike the Azure resources in Labs 1–3.

Continue logging into the instance at least once a week for the rest of the lab series to prevent hibernation or reclamation.
