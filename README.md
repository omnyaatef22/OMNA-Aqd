# Aqd · AI Contract Review Desk (عقد)

Part of [OMNA Automation Studio](https://omnyaatef22.github.io/OMNA-Automation-Projects/). Built with n8n by Omneya.

**Live site:** https://omnyaatef22.github.io/OMNA-Aqd/

Aqd reads contracts in Arabic or English, scanned ones too. It checks every clause against a company playbook, scores the risk, suggests redlines, sends risky contracts to legal for a decision and reminds everyone before deadlines.

## Workflows

| File | What it does |
|---|---|
| `aqd-0-setup.json` | One-time setup: creates the Google Sheet (Contracts, Clauses, Obligations, Playbook, Settings, Errors) with a 10-rule playbook |
| `aqd-1-review-engine.json` | Sub-workflow: checks the PDF, sends it to Gemini with the playbook, validates the answer, computes a 0–100 risk score |
| `aqd-2-intake-filing-decisions.json` | Staff form → review → files the contract, clauses and obligations → emails legal (and Telegram if set) with Approve / Changes / Reject links that open a confirmation page |
| `aqd-3-deadlines-reports-errors.json` | Daily 08:30 deadline reminders (30/7/1 days, renewal-notice dates), Sunday portfolio report, error log |
| `aqd-4-website-live-api.json` | Webhooks for this site: rate-limited live review and anonymous portfolio |

## Set up in your own n8n

1. Import all five files. Connect your Google Sheets, Gmail, Gemini (Google PaLM API) and, optionally, Telegram credentials.
2. Run **Aqd 0 · One-time setup** once. It returns the new spreadsheet ID.
3. In the other workflows, replace `YOUR_SPREADSHEET_ID` with that ID. In Aqd 2 and Aqd 4, also replace `YOUR_ENGINE_WORKFLOW_ID` with the ID of Aqd 1.
4. In the sheet's **Settings** tab, check `legal_email`, `n8n_base` and, optionally, `telegram_chat_id`.
5. Publish Aqd 1–4. Set Aqd 3 as the error workflow of the others.

`samples/` holds two fictional contracts (a risky one and a balanced one) and the recorded results the site shows when the server is offline.
