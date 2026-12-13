# IntelliBank AI Enterprise — University FYP Edition

**Intelligent Banking Operations & Predictive Analytics System**

A premium dark-theme academic banking intelligence prototype with simulated banking operations, an AI assistant, a specialist agent network, dataset profiling, predictive-analytics foundations, automation workflows, reporting and an audit trail.

> **Important scope statement:** This is a university research/demo system, not a production core-banking platform. It does not connect to a real bank, move real funds, perform legally valid KYC/AML screening, make binding credit decisions, or submit regulatory reports. Banking actions are simulated locally. Real deployment requires authorised banking integrations, secure identity controls, persistent databases, security testing, compliance review and human approval.

## Included modules

- Executive dashboard with KPIs, transaction activity and portfolio risk visualisations.
- Banking operations: demo customer onboarding, account service actions, internal transfers, cash desk, card/payment examples and reconciliation.
- Transaction explorer with CSV/XLSX import, filtering and review flags.
- Customer 360° segmentation and retention watchlist examples.
- Loan risk assessment sandbox with transparent heuristic signals (not a trained model).
- Fraud & AML review centre with case queue and analyst status workflow.
- Predictive analytics dataset profile: actual row/column counts, missingness, detected types and unique-value counts.
- Eight specialist AI-agent cards and supervised orchestration-cycle simulation.
- Twelve automation workflows with local execution history.
- Reports (CSV), audit register, responsive interface and optional Gemini chatbot endpoint.
- Python FastAPI backend, ML training starter, SQL schema and test starter in `/backend` and `/database`.

## Quick start — local preview

1. Extract the ZIP.
2. Open the extracted project folder.
3. Run a local static server from the project root, for example: `python -m http.server 8000`.
4. Open `http://localhost:8000`.
5. Import a CSV or Excel workbook from **Predictive analytics** or **Import dataset**.

Some libraries (Chart.js, SheetJS, Lucide icons and Google Fonts) are loaded from CDNs, so an internet connection is needed for those enhancements. Core navigation and local demo workflows are written in vanilla JavaScript.

## GitHub Pages deployment

1. Create a repository named `IntelliBank-AI-Enterprise-System` (or use a different name if you prefer).
2. Extract this ZIP and upload the **contents** of the project folder to the repository root. Do not upload an extra enclosing folder.
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the Pages deployment and open the generated URL.

GitHub Pages serves the static frontend only. It does **not** run the Python FastAPI backend or Vercel serverless functions.

## Vercel deployment and Gemini assistant

1. Import the GitHub repository into Vercel.
2. Keep the included `vercel.json` and `api/chat.js` at the repository root.
3. In Vercel → Project → Settings → Environment Variables, add `GEMINI_API_KEY` with your own Google AI Studio API key. Never paste the key into `app.js`, HTML, or a public repository.
4. Redeploy. The browser calls `/api/chat`; the serverless function uses the secret on the server side.
5. If the key is absent or the endpoint is unavailable, the chatbot uses a built-in educational fallback.

## Optional Python backend

The `/backend` folder contains a FastAPI service and an ML training starter. It is a separate service; Vercel static hosting does not automatically run it. Follow `backend/README.md` to create a virtual environment, install dependencies and run the API locally. For a public demo, deploy it separately to a Python-capable host and configure an API base URL/CORS policy. Do not upload real customer data to an unsecured demo endpoint.

## Dataset handling

- The frontend can read CSV and Excel files in the browser. It prefers a sheet named `Banking_Operations`, otherwise it uses the first sheet.
- Column mapping is heuristic and is only used to populate a basic transaction preview. Review the detected fields yourself.
- The dataset profile shows row count, column count, missing cells, detected types and unique counts.
- No target column is assumed. Read your actual data dictionary and confirm the prediction label, label timing, feature permissions, class balance and leakage risks before model training.
- Browser import is local to the current page session; it is not a secure, persistent data store.

## ML research workflow

1. Inspect the real workbook and its data dictionary.
2. Define one target at a time (e.g., fraud label or historical default outcome) only if a valid label exists.
3. Remove post-outcome and identifier leakage; document permitted features.
4. Split data using a strategy that reflects the prediction setting (often time-aware).
5. Establish a baseline and compare models.
6. Report precision, recall, F1, ROC-AUC, PR-AUC, confusion matrix, calibration and subgroup metrics where appropriate.
7. Document limitations, false-positive costs, drift monitoring and human review.

## Security and academic integrity

- Demo login is not implemented as production authentication. Do not treat the UI as access control.
- No real transaction, KYC, sanctions, AML or credit-decision capability is claimed.
- Never use real personally identifiable or financial data in a public demo. Use synthetic or properly de-identified data with permission.
- Any consequential action requires authorised human review.
- Do not report sample metrics as measured model performance.

## Project structure

```text
IntelliBank-AI-Enterprise-System/
├── index.html, styles.css, app.js
├── api/chat.js                 # Vercel serverless Gemini proxy
├── backend/                    # FastAPI + ML starter + tests
├── database/schema.sql         # Relational schema starter
├── automation/workflows.json   # Workflow catalogue
├── docs/                       # Setup, presentation and research guidance
├── README.md
├── ARCHITECTURE.md
├── OPERATIONS_CATALOG.md
├── AUTOMATION_PLAYBOOK.md
├── MODEL_GOVERNANCE.md
└── PROJECT_IMPLEMENTATION_GUIDE.md
```

## Suggested FYP demonstration

Use the prepared checklist in `docs/COMPETITION_DEMO_SCRIPT.md`. Demonstrate a complete story: import dataset → profile data → inspect transactions → flag an anomaly → open a review case → run a workflow → invoke specialist agents → ask the Copilot → export an audit/report file. Explain clearly which outputs are simulated and which ML experiments were actually trained and evaluated.
