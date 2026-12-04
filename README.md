# SAP Consultant Co-Pilot

A browser-based incident triage, process-navigation, and cutover-planning assistant for SAP consultants working across SAP ERP (ECC 6.0 / S/4HANA), SAP For Me (SAP Notes/KBAs), SAP Community threads, and Project Manager handoffs.

## Key Features

- **Workflow Modes (`Auto-Detect`, `Incident Triage`, `Process Guide`, `Cutover Plan`):**
  - **Incident Triage & Root Cause:** Synthesizes error context, tolerance/document/period checks, and S/4HANA conversion checks into a structured resolution path, flags release/landscape drift (e.g., S/4HANA On-Premise vs. Public Cloud, ECC 6.0, BTP), and drafts a ticket closure summary.
  - **Guided Process / Config Walkthrough:** Helps consultants execute natural-language "how-to" and customizing tasks (such as creating multiple similar assets or maintaining posting periods) with system entry points, QA-first steps, and key pitfalls to avoid.
  - **Cutover Plan & PM Handoff:** Builds sequenced cutover phases and a PM-ready handoff summary across two tracks:
    - **Greenfield (New Implementation):** Legacy cut-off and freeze, data extraction/cleansing, migration loads, and **Trial Balance (TB)** + open-item reconciliations before PM sign-off.
    - **Brownfield (System Conversion / Upgrade):** Pre-conversion readiness/simplification checks, `SUM` conversion windows, custom code/modification checks (`ATC`, `SPDD`, `SPAU`), and post-conversion balance/process checks.
- **S/4HANA Conversion & Migration Support:**
  - **Simplification Item Check (`/SDF/RC_START_CHECK`):** Guides consultants to inspect results in client `000` (or via `SUM`), separate conversion-blocking consistency errors from warnings or post-conversion tasks, remediate or document eligible exemptions with clear ownership, and re-run before conversion.
  - **Finance Migration Monitor (`FINS_MIG_STATUS` / Migration Cockpit):** Guides consultants to inspect failed activity logs and message numbers, separate root-cause fixes from permitted error acceptance, and reset/repeat migration steps in sequence before final consistency checks and PM sign-off.
- **Drill Down, Verified KB & Prompt View:** Use **Drill Down** on generated outputs to expand specific steps or sign-off gates, save verified summaries locally in browser `localStorage` under **Verified KB**, and view the system prompt or configure an optional Gemini API key (`gemini-2.5-flash`).

## How to Run Locally or on GitHub Pages

1. Open `sap-consultant-copilot.html` directly in a modern browser (Chrome, Edge, Firefox), or enable GitHub Pages in repository **Settings -> Pages** (deploy from branch `main`, folder `/ (root)`).
2. Enter a Gemini API key in **API Key** (optional; the app also works without an API key via its built-in synthesis engine) or use the built-in sample scenarios to test the workflow.

## Running Automated Tests

Run the automated test suite locally with Node.js (Node 18+):

```bash
node test-copilot.js
