# Competition Demo Script — IntelliBank AI

## 7-minute presentation flow

1. **Problem (40 sec):** Banking teams manage large transaction volumes, operational exceptions, customer needs and credit risk. Manual review can be slow and fragmented.
2. **Proposed system (40 sec):** IntelliBank AI combines an operations command centre, data science workspace, supervised specialist agents and safe workflow automation.
3. **Dashboard (50 sec):** Explain the four sample KPI cards and transaction/risk charts. Explicitly say these are illustrative until replaced by measured data.
4. **Dataset intelligence (60 sec):** Import the approved dataset, show actual rows/columns/missing values and explain the data dictionary. Identify one target only if a valid label exists.
5. **Operations (60 sec):** Demonstrate a simulated transfer or cash workflow and show the local ledger entry. Emphasise that no real money moves.
6. **Risk centre (60 sec):** Flag a transaction, create a case, update its review status and explain that alerts are not proof of fraud.
7. **Automation (60 sec):** Run reconciliation, fraud triage or data-quality workflow and show execution history.
8. **AI agents and Copilot (60 sec):** Run the agent cycle and ask a question about model validation or fraud detection. Explain the specialist roles and human-in-the-loop design.
9. **Reporting and close (30 sec):** Export the audit/report CSV and summarise measurable next steps.

## Suggested competition differentiators

- One integrated platform rather than separate static pages.
- Transparent, supervised multi-agent orchestration.
- Dataset-first ML workflow with leakage and governance checks.
- Explainable triage signals and human approval boundaries.
- Auditability: actions and automation runs are recorded.
- Clear distinction between implemented demo functions, ML experiments and future bank integrations.

## Questions judges may ask

**Is this connected to a real bank?** No. It is an academic prototype with local simulations. Real integrations require formal authorisation and secure bank APIs.

**How do you detect fraud?** A production design can combine business rules and trained anomaly/classification models. This UI demonstrates triage workflow; the actual model must be trained and evaluated on verified labelled data.

**How do you avoid data leakage?** Define the prediction timestamp, remove fields only known after the outcome, use a time-aware split where appropriate and document feature provenance.

**Why multi-agent architecture?** Specialist roles separate operational coordination, fraud, credit, customer intelligence, compliance, analytics, reporting and service support. A coordinator routes work and records results; consequential decisions remain with people.

**What are the limitations?** Synthetic demo data, no production identity/access management, no live core-banking API, no persistent transactional database, and model training requires verified labels, validation and monitoring.
