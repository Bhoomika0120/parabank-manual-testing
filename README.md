# ParaBank manual testing

A manual QA portfolio for the [ParaBank banking demo](https://parabank.parasoft.com/parabank/index.htm). It covers customer access, accounts, payments, transaction history, loans and manual REST checks.

**Run 01 · Hold release**
8 passed, 0 failed and 142 not run out of 150 planned cases. Execution covered public pages only. Authenticated transactions and API responses remain unverified.

## Project files

| Document | What to review |
|---|---|
| [Test plan](01-test-plan/ParaBank-Test-Plan.md) | Scope, setup, test data and release criteria |
| [Traceability matrix](02-rtm/ParaBank-RTM.md) | 32 requirements and their case ranges |
| [Case specifications](03-test-cases/ParaBank-Test-Cases.md) | Approved baseline with 150 manual procedures |
| [Execution log](04-execution/ParaBank-Execution.md) | Actual results, evidence and reasons for incomplete cases |
| [Defect register](05-bug-reports/Defect-Register.md) | Review of potential issues and reproduction criteria |
| [Screenshots](06-evidence/) | Eleven captures, including the blocked login and partial zoom check |
| [Summary report](07-summary-report/Run-01-Summary.md) | Counts, coverage, release decision and next steps |

## Example of traceability

PB-06 covers incomplete or mismatched recovery details. For TC-031, submitting a blank lookup returned seven field errors without revealing recovery information. [View the observed result](06-evidence/TC-031.jpg). The other three cases for this requirement still need a controlled test profile.

The execution log is the source of truth for results. The case specifications retain their original pre-run status.
