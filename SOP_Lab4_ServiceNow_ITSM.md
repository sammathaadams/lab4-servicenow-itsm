# SOP — Lab 4: ServiceNow ITSM

| Field | Value |
|---|---|
| **Author** | Sammatha Adams |
| **Lab Series** | Home Lab 5-Series — Lab 4 of 5 |
| **Environment** | macOS (local) · ServiceNow Personal Developer Instance (cloud, free) |
| **Certifications** | CompTIA A+ · Network+ · ITIL 4 Foundation |
| **Date** | 2026-07-30 |

---

## PURPOSE

This lab deploys a free ServiceNow Personal Developer Instance (PDI) and walks through the four core ITSM workflows used in every enterprise IT organisation: incident management, service catalogue self-service, change approval, and reporting.

Without a structured system, IT problems fall through the cracks — a server goes down, three people report it three different ways, and nobody knows who owns the fix. ServiceNow is how most enterprise IT shops solve this, and it's one of the most widely deployed platforms in the industry. Completing this lab gives demonstrable, hands-on ServiceNow experience that appears on job descriptions for IT Support, Help Desk, Sysadmin, and ITSM Platform Administrator roles.

| Role | How this lab applies |
|---|---|
| IT Support / Help Desk | Creating and resolving incidents — the core daily task |
| Sysadmin | Change management — logging, approving, documenting infrastructure changes |
| IT Service Manager | Building service catalogues, defining workflows, reporting on SLA compliance |
| Cloud Engineer | Change requests, incident management, and service requests for cloud resources |

---

## PREREQUISITES

Before starting, confirm you have:

- [ ] Git installed (`git --version`)
- [ ] GitHub CLI installed and authenticated (`gh auth status`)
- [ ] A working email address (no credit card needed — ServiceNow PDI is permanently free)
- [ ] Your Mac Terminal open and ready

> If Git or GitHub CLI are not yet installed, see Section 0 of the Lab 3 SOP (`lab3-splunk-siem/SOP_Lab3_Splunk_SIEM.md`) for install steps — they only need to be set up once across the whole lab series.

---

## SECTION 1 — LOCAL REPOSITORY SETUP

> **Why do this first?** Setting up your Git repo before touching ServiceNow means every screenshot and note you take during the lab is version-controlled from the start.

### 1.1 Create the project folder and initialize Git

```bash
cd ~/Documents/Repos
mkdir lab4-servicenow-itsm
cd lab4-servicenow-itsm
git init
```
> **What this does:** Moves into your Repos folder, creates a new project folder following the same naming pattern as Labs 1–3, and initializes an empty Git repository inside it.

### 1.2 Create the project scaffold

```bash
echo "# Lab 4 — ServiceNow ITSM" > README.md
mkdir screenshots
```
> **What this does:** Creates a placeholder `README.md` and a `screenshots` folder to hold your portfolio evidence (incident, catalogue item, change approval, and report screenshots).

```bash
git add .
git commit -m "initial commit: lab4-servicenow-itsm project structure"
```

### 1.3 Create the GitHub repository and push

```bash
gh repo create lab4-servicenow-itsm --public --source=. --remote=origin --push
```
> **What this does — broken down:**
> - `gh repo create lab4-servicenow-itsm` — creates a new public repo on GitHub.com
> - `--source=.` — uses the current folder as the source
> - `--remote=origin` — sets up the `origin` remote
> - `--push` — pushes your initial commit immediately
>
> Confirm it's live at `github.com/YOUR_USERNAME/lab4-servicenow-itsm`.

---

## SECTION 2 — GET YOUR FREE SERVICENOW INSTANCE

1. Go to **developer.servicenow.com**
2. Click **Sign Up** and create a free account — email and password only, no credit card
3. Once logged in, click **Request Instance**
4. Select the latest stable release (Washington or newer)
5. Click **Request** — your instance provisions in 10–15 minutes
6. You'll receive an email with your instance URL (format: `dev12345.service-now.com`) and login credentials

> **Keep your instance active.** ServiceNow hibernates Personal Developer Instances that haven't been accessed in 10 days and reclaims instances inactive for more than 30 days. Log in at least once a week. If it gets reclaimed, you can request a new one for free — but you lose your work.

---

## SECTION 3 — NAVIGATE THE PLATFORM

When you first log in, you land in the ServiceNow admin interface. The left navigation panel gives access to all modules. Key areas for this lab:

| Module | Where it is | What it does |
|---|---|---|
| Incident | Service Desk → Incidents | Primary module for IT support tickets |
| Problem | Service Desk → Problems | Root cause analysis for recurring incidents |
| Change | Not pinned in the All menu on this PDI — reach it via global search (see Section 6) | Planned modifications to IT infrastructure |
| Service Catalog | Service Catalog → Catalogs | The user-facing request portal |
| Reports | Reports → Create New | Analytics and metrics |
| Workflow Editor | Process Automation → Flow Designer | Visual workflow builder |

> **Note:** "Service Catalog → Catalogs" opens the storefront/preview view of your catalogs, not the admin form. To build or edit catalogue items, use **Service Catalog → Catalog Definitions → Maintain Items** instead (see Section 5, Troubleshooting below).

---

## SECTION 4 — CREATE AND WORK AN INCIDENT

### 4.1 Create the incident

1. Navigate to **Service Desk → Incidents → New**
2. Fill in the form:

| Field | Value |
|---|---|
| Caller | Abel Tuter (test user from directory) |
| Category | Software |
| Subcategory | Email |
| Short description | User cannot access Outlook — error: Cannot connect to server |
| Description | User reports that Outlook stopped working this morning at approximately 9am. Error message: "Cannot connect to the Exchange server. Verify your network settings." Other users in the same building are not affected. User is on a laptop, connected via Wi-Fi. |
| Priority | 3 — Moderate (one user affected, workaround available — use webmail) |
| Assignment Group | Service Desk |

3. Click **Submit**
4. Note the ticket number (format `INC0001234`) — this is your tracking ID

### 4.2 Work the incident

1. Open the incident you just created
2. Change **State** to **In Progress**
3. Assign it to yourself via the **Assigned to** field
4. Add a **Work Note** (visible to IT staff only):
   ```
   Contacted user. Confirmed error message. Outlook profile appears corrupted.
   Attempting profile repair. Instructed user to use OWA (webmail) in the interim.
   Resolution ETA: 30 minutes.
   ```
5. Add a **Resolution Note**:
   ```
   Rebuilt Outlook profile. Removed and re-added the Exchange account.
   User confirmed Outlook is working. Issue was a corrupted OST file.
   Closed with user confirmation.
   ```
6. Change **State** to **Resolved → Closed**

> **Why this matters:** Creating and resolving incidents is the single most common task in every IT support role, done from day one.

---

## SECTION 5 — BUILD A SERVICE CATALOGUE ITEM

Service catalogue items let users request common IT services through a self-service portal without calling the help desk — reducing ticket volume for routine requests and speeding up fulfilment.

### 5.1 Create a New Laptop Request item

1. Navigate to **Service Catalog → Catalog Definitions → Maintain Items**
2. Click **New**
3. Fill in:

| Field | Value |
|---|---|
| Name | New Laptop Request |
| Category | Hardware |
| Short description | Request a new or replacement laptop |
| Description | Use this form to request a new laptop for a new hire or to replace a failed or end-of-life device. Requests are reviewed within 2 business days. Delivery takes 5–7 business days after approval. |
| Fulfillment group | IT Hardware Team |
| Price | Leave blank — internal requests do not have a user-facing cost |

4. Click **Submit** to save the catalogue item
5. Click the **Variables** tab and add:

| Variable Name | Type | Mandatory |
|---|---|---|
| Requester Name | Single Line Text | Yes |
| Business Justification | Multi Line Text | Yes |
| Required By Date | Date | Yes |
| Laptop Model Preference | Select Box (Standard, Developer, Executive) | No |

6. Click **Save and Preview** — confirm the item now appears in the service catalogue portal

> **Troubleshooting:** If you navigate to Service Catalog → Catalogs → Service Catalog first, you'll land on the live end-user storefront (categories like Hardware, Software, Desktops), not an admin form. There's no "Maintain Items" button there. Back out to the left nav and use **Catalog Definitions → Maintain Items** to reach the record editor.

---

## SECTION 6 — CREATE AN APPROVAL WORKFLOW (CHANGE REQUEST)

Change requests require manager approval before work begins — a core ITIL control that prevents uncoordinated changes to production infrastructure.

### Navigate to Change Requests

**Change** is not a standalone item in the **All** application menu on this release — use global search instead:

1. Click the global search icon (magnifying glass, top nav) and type **change request**
2. Select **Change Requests** from the results — this opens a filtered "Tasks - Change Requests" widget
3. Click **Go to list view** to open the full Change Requests list
4. Click **New** in the upper right
5. On the "Create a change request" template picker, click **Normal** — not **Standard**

> **Why Normal, not Standard:** The lab doc says "New (Standard)," but in this release, Standard change templates (e.g. "Reboot Windows Server," "Add network switch to cabinet") are pre-approved and skip the manual approval step entirely. **Normal** gives you the blank change form and actually routes through Pending Approval, which is what steps 26–28 below require.

> **Optional shortcut:** Once you've landed on the Change Requests page, click the star/favorite icon next to the page title in the top nav bar to pin it to your **Favorites**. On future visits it's then one click from the **All** menu instead of a fresh search — but don't rely on this being there for a brand-new instance; the search path above always works.

6. Fill in:

| Field | Value |
|---|---|
| Short description | Deploy security patch MS24-001 to all Windows workstations |
| Category | Software |
| Risk | Low |
| Impact | 2 — Medium |
| Start date | Next Saturday at 2:00 AM |
| End date | Next Saturday at 6:00 AM |
| Description | Monthly security patch deployment. Patch addresses CVE-2024-0001 rated CVSS 7.8. Workstations will require one reboot. Deployed via WSUS. Rollback plan: uninstall via WSUS if issues reported post-deployment. |

7. Under the **Planning** tab, add a **Test Plan** and **Backout Plan**:

**Test Plan:**
```
1. Deploy MS24-001 to a pilot group of 5 non-critical workstations first.
2. Confirm patch installs successfully via WSUS deployment report — target 100%
   install rate on pilot group before proceeding.
3. Reboot pilot workstations and verify they return to a normal login state.
4. Confirm core business applications (Outlook, browser, VPN client) launch
   without error on each pilot workstation post-reboot.
5. If pilot group shows no issues after 24 hours, proceed with deployment to
   all remaining Windows workstations during the approved maintenance window.
6. After full deployment, pull the WSUS compliance report and confirm patch
   install rate is at or above 95%. Investigate and remediate any failures.
```

**Backout Plan:**
```
1. If a workstation fails to boot or a critical application breaks post-patch,
   uninstall MS24-001 via WSUS (Control Panel > Programs > View Installed
   Updates, or push an uninstall command through WSUS/SCCM).
2. Reboot the affected workstation and confirm it returns to its
   pre-patch working state.
3. If uninstall via WSUS fails, restore the workstation from the most recent
   system image/snapshot taken before the maintenance window.
4. Document the failure (workstation name, error observed, action taken) in
   the change record's work notes.
5. Notify the affected user(s) and IT Support that the rollback is complete.
6. If more than 10% of workstations require backout, halt further deployment
   and escalate to the Change Advisory Board before re-attempting.


8. Click **Submit** to save the record first, then reopen the change request
9. With the change reopened, click **Request Approval** — moves the change to **Pending Approval**
10. Return to the change and open the **Approvers** tab. To approve it as the admin user:
   - Click **Requested** (the state link) next to the approver's name — this opens the approval record
   - Click **Approve**
11. Confirm the change moves to **Scheduled** state

---

## SECTION 7 — BUILD REPORTS

Metrics drive IT operations decisions — every level of IT is expected to pull and interpret reports.

### 7.1 Incident Volume by Priority

1. Navigate to **Reports → Create New**
2. Name: `Incident Volume by Priority — Last 30 Days`
3. Data: **Incident [incident]**
4. Type: **Bar Chart**
5. Group by: **Priority**
6. Add a condition: **Created is on or after 30 days ago**
7. Click **Save and Run**

### 7.2 Two additional reports for your portfolio

- **Mean Time to Resolution (MTTR)** — bar chart grouped by Assignment Group
- **Open Incidents by Assigned Agent** — useful for workload balancing

---

## ITIL CONCEPTS REFERENCE

| ITIL Term | Definition | ServiceNow Module |
|---|---|---|
| Incident | Unplanned interruption to a service. Goal: restore service quickly. | Service Desk → Incidents |
| Problem | Root cause of one or more incidents. Goal: eliminate root cause permanently. | Service Desk → Problems |
| Change | Planned modification to infrastructure/applications. Goal: minimal risk. | Change → Changes |
| Service Request | A user request for something new (access, hardware, information) — not a break/fix. | Service Catalog |
| SLA | Committed response and resolution time per priority level. | SLA → SLA Definitions |
| CMDB | Configuration Management Database — record of every IT asset and its relationships. | Configuration → CIs |
| Knowledge Base | Articles documenting known issues and solutions — reduces repeat incident volume. | Knowledge → Articles |

---

## SECTION 8 — GIT COMMIT AND PUSH TO GITHUB

Back on your Mac Terminal:

```bash
cd ~/Documents/Repos/lab4-servicenow-itsm
```

Add your screenshots to the `screenshots/` folder, then:

```bash
git add .
git commit -m "feat: servicenow lab4 — incident lifecycle, service catalog item, change approval workflow, reports"
git push
```

**Expected files in this commit:**
- `README.md` — lab documentation
- `SOP_Lab4_ServiceNow_ITSM.md` — this file
- `screenshots/` — incident, catalogue item, change approval, and report screenshots

---

## VERIFICATION CHECKLIST

| Check | How to verify | Expected result |
|---|---|---|
| Instance provisioned | Log in at your `devXXXXX.service-now.com` URL | ServiceNow admin interface loads |
| Incident lifecycle | Open your INC ticket | State shows Resolved/Closed with work note and resolution note present |
| Service catalogue item | Service Catalog portal → Hardware category | "New Laptop Request" item appears and opens with all four variables |
| Change approval | Open the change record | State shows Scheduled, Approvals tab shows Approved |
| Reports | Reports → open each saved report | All three reports return data and render correctly |

---

## TROUBLESHOOTING

**Can't find "Maintain Items"**
"Service Catalog → Catalogs → Service Catalog" opens the live storefront, not an admin form. Use **Service Catalog → Catalog Definitions → Maintain Items** instead.

**Catalogue item doesn't appear in the portal after saving**
Confirm you clicked **Save and Preview**, not just Submit, and that Price/Category fields don't have validation errors. Refresh the portal page.

**Instance shows as hibernated**
Log back into developer.servicenow.com and click **Wake Instance**. If it's been more than 30 days since last access, the instance may be fully reclaimed and you'll need to request a new one — remember, you lose prior work.

**Approval never appears on the Approvals tab**
Confirm you clicked **Request Approval** on the change record first — approvals are only generated after that action, not automatically at creation.

---

## CLEANUP

Nothing to delete — the ServiceNow Personal Developer Instance is permanently free with no ongoing cost, unlike the Azure resources in Labs 1–3.

> Continue logging into your PDI at least once a week for the rest of the lab series to prevent hibernation or reclamation.

---

## NOTES

- **Portfolio entry for this lab:** capture screenshots of the completed incident (with work notes and resolution), the service catalogue item, the approval workflow on the change request, and one dashboard report. Write a short paragraph for each explaining what process it supports and why it matters in an IT environment — these go in the README.
- Test user **Abel Tuter** is a standard seeded user in every ServiceNow PDI — safe to reuse across future labs.
- CompTIA A+, Network+, and ITIL 4 Foundation all test incident/problem/change/service request terminology directly — the ITIL Concepts Reference table above doubles as exam prep.
