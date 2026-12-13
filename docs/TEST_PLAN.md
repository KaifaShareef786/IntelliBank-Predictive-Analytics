# Functional Test Plan

| Test | Steps | Expected result |
|---|---|---|
| Navigation | Open each sidebar item | Correct page appears and breadcrumb updates |
| CSV import | Import a small CSV with headers and rows | Row/column/missing profile appears |
| Excel import | Import workbook with Banking_Operations sheet | Preferred sheet is profiled |
| Search | Search transaction ID | Table filters to matching row |
| Flag transaction | Click Flag for review | Status changes and audit entry is added |
| Demo transfer | Banking operations → Create transfer | Local ledger row is added; no real funds move |
| Loan sandbox | Enter valid numeric inputs | Indicative heuristic score is displayed with warning |
| Case management | Create case and update status | Case list and audit trail update |
| Automation | Run a workflow | Execution history and audit event appear |
| Agent network | Run agent cycle | Activity log receives specialist entries |
| Chat fallback | Ask question without Gemini key | Educational fallback answers |
| Report export | Download audit CSV | CSV file is generated |
| Mobile layout | Use narrow viewport | Sidebar toggles and grids stack |

Test with synthetic data only.
