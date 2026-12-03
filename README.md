# SAP Consultant Incidence Resolver

A browser-based troubleshooting and process-navigation assistant designed for SAP consultants working across SAP For Me (SAP Notes/KBAs), SAP Community threads, and client incidents.

## Key Features

- **Dual-Mode Workflow (`Auto-Detect`, `Incident Triage`, `Process Guide`):**
  - **Incident Triage:** Synthesizes error context, SAP Note/KBA snippets, and SAP Community threads into a structured resolution path, highlights thread disagreements or release mismatches, and drafts a ticket closure summary.
  - **Process Guide:** Helps consultants navigate natural-language "how-to" tasks (such as creating multiple similar assets) by stating assumptions and design choices first, outlining options, and walking through execution steps and pitfalls.
- **SAP Governance Guardrails:** Enforces provenance labeling (official SAP Notes/KBAs vs. Community discussions), flags version/architecture drift (e.g., S/4HANA On-Premise vs. Public Cloud, ECC 6.0, BTP), and avoids inventing unverified T-codes or Note numbers.
- **Verified Knowledge Base & Prompt Export:** Lets users save resolved cases locally for reuse and view or copy the underlying system prompt.

## How to Run Locally or on GitHub Pages

1. Open `sap-consultant-copilot.html` directly in a modern browser (Chrome, Edge, Firefox), **or** enable **GitHub Pages** in repository **Settings -> Pages** (deploy from branch `main`, folder `/ (root)`).
2. Enter your API key in the app interface (if configured for live AI calls) or use the built-in sample scenarios to test the layout and workflow.

## Data & Security Notes

- **Do not paste sensitive client data:** Avoid entering confidential client names, proprietary system details, or production credentials during testing.
- **Local storage:** Any saved Verified Knowledge Base items or settings stored in browser `localStorage` stay on the individual user's device unless exported.
- **Human verification required:** Always verify SAP Note numbers, T-codes/apps, transport impacts, and configuration steps in an appropriate non-production environment before applying changes.
