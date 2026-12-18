# ParaBank | Banking workflow testing

**Test execution complete** · 150 of 150 cases executed on a local build · 133 passed · 17 failed · 32 requirements covered

The release recommendation is **hold**. A transfer changed the stored balance by 0.001 while the receipt showed $0.00. The account overview then stopped loading. The same behaviour appeared with three separate account pairs.

[Release assessment](07-summary-report/Run-02-Summary.md) · [Case results CSV](04-execution/Run-02.csv) · [Findings](05-bug-reports/Defect-Register.md)

## What the checks covered

The project follows fictional customers from registration to account opening, transfers, bill payments, transaction search and loan applications. The checks compare the customer-facing result with account activity, database balances and REST responses.

| Question | Evidence |
|---|---|
| Did the ledger and receipt agree? | [TC-079 posting and overview observations](04-execution/ParaBank-Execution.md) |
| Did the loan meet the configured minimum? | [TC-120 decision and boundary review](05-bug-reports/Defect-Register.md) |
| What was tested for each requirement? | [Traceability matrix](02-rtm/ParaBank-RTM.md) and [150 case specifications](03-test-cases/ParaBank-Test-Cases.md) |
| How was the run conducted? | [Execution log](04-execution/ParaBank-Execution.md) and [test plan](01-test-plan/ParaBank-Test-Plan.md) |

## Scope

Run 02 used an isolated ParaBank 6.0.0-SNAPSHOT deployment with synthetic records. A Playwright harness executed the manual case designs using Chromium and Firefox, with HTTP and SQL checks. CSS zoom was used for layout checks. The findings describe this environment and its acceptance criteria. They do not certify the public demo.

[Earlier public demo assessment](07-summary-report/Run-01-Summary.md)
