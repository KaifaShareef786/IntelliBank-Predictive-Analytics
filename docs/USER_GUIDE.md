# User Guide

## Navigation
Use the left sidebar to open Executive overview, Banking operations, Transactions, Customer 360°, Credit & lending, Fraud & AML, Predictive analytics, AI agents, Automation studio, Reports & audit and Settings.

## Import a workbook
Open Predictive analytics and select Import dataset. Choose CSV or Excel. If the workbook has a `Banking_Operations` sheet it is selected; otherwise the first sheet is used. The application profiles actual headers, rows, missing cells and unique values. Large workbooks may take longer to parse in the browser.

## Banking operation simulation
Open Banking operations, select a workflow, enter demo values and confirm. A simulated ledger entry and audit event are created in the current browser session. No real account is opened and no real funds are moved.

## Risk review
Open Transactions and flag a row. Open Fraud & AML to create a review case and update its status. Alerts are indicators only; they are not determinations of criminal activity.

## Automation
Open Automation studio and run a workflow. The result appears in execution history and the audit trail. Run demo batch executes a small set of example workflows.

## AI Copilot
Open Ask IntelliBank AI. When deployed on Vercel with `GEMINI_API_KEY` configured, the app attempts to call the server-side Gemini endpoint. Otherwise, the built-in educational fallback responds. Do not enter sensitive or personal financial information.

## Export
Reports & audit offers CSV exports. These are research/demo summaries, not official bank statements or regulatory filings.
