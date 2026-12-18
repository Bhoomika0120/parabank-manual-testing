# ParaBank requirements traceability matrix

**PB-RTM-01 · Version 1.0 · 16 December 2026 · Bhoomika · Approved baseline**

This matrix assigns 150 planned case IDs to 32 requirements. Each range includes both endpoints. All 32 requirements were exercised in [Run 02](../04-execution/ParaBank-Execution.md). Coverage counts include both passing and failing cases. Review the [findings](../05-bug-reports/Defect-Register.md) and [release assessment](../07-summary-report/Run-02-Summary.md).

## Reading the matrix

- **Source** identifies the basis for each requirement. The wording below is a proposed acceptance criterion derived from that source. A feature listing alone does not establish its detailed business rules.
- **P1** covers the highest-risk checks, **P2** covers important supporting functions and **P3** covers lower-impact presentation or support checks.
- **Risk** references the risk register in ParaBank-Test-Plan.md. A dash indicates general functional coverage without a specific risk register entry.
- Use the full case ID in the case sheet, execution log and evidence filename. Add defect IDs only after confirmation. Keep secondary requirement links separate from primary case totals.

## Customer access · 40 cases

| ID | Module | Acceptance criterion | Source | Risk | Priority | Planned IDs | Count | Pass | Fail |
|---|---|---|---|---|---|---|---:|---:|---:|
| PB-01 | Registration | A complete, unique fictional registration creates one usable customer profile. | REG | — | P1 | TC-001–TC-005 | 5 | 5 | 0 |
| PB-02 | Registration | Missing required data, mismatched passwords and duplicate usernames produce clear feedback without creating another profile. | REG, QA | — | P2 | TC-006–TC-015 | 10 | 10 | 0 |
| PB-03 | Login | Valid credentials open the matching customer overview. | HOME, MAP | RSK-04 | P1 | TC-016–TC-019 | 4 | 4 | 0 |
| PB-04 | Login | Password entry is masked. Incomplete or incorrect credentials leave the visitor signed out. | HOME, QA | RSK-04 | P1 | TC-020–TC-027 | 8 | 8 | 0 |
| PB-05 | Recovery | Matching fictional details lead to the recovery outcome for the intended test profile. | LOOK | RSK-04 | P1 | TC-028–TC-030 | 3 | 3 | 0 |
| PB-06 | Recovery | Missing or mismatched identity details do not reveal account information. | LOOK, QA | RSK-04 | P1 | TC-031–TC-034 | 4 | 3 | 1 |
| PB-07 | Logout | Signing out ends access to customer services and returns the login option. | MAP | RSK-04 | P1 | TC-035–TC-036 | 2 | 2 | 0 |
| PB-08 | Session | After logout, returning to a protected screen or refreshing it requires a new login before customer actions can proceed. | QA | RSK-04 | P1 | TC-037–TC-040 | 4 | 4 | 0 |

## Accounts · 25 cases

| ID | Module | Acceptance criterion | Source | Risk | Priority | Planned IDs | Count | Pass | Fail |
|---|---|---|---|---|---|---|---:|---:|---:|
| PB-09 | Opening | Each supported account type produces one distinct account linked to the customer after successful opening. | MAP, SVC | — | P1 | TC-041–TC-045 | 5 | 5 | 0 |
| PB-10 | Opening | Opening funds reconcile with the source account. Rejected openings leave both the account list and balances unchanged. | MAP, QA | RSK-01, 03 | P1 | TC-046–TC-050 | 5 | 4 | 1 |
| PB-11 | Overview | The overview lists the customer’s accounts once each and links to the selected account. | MAP | RSK-05 | P1 | TC-051–TC-054 | 4 | 4 | 0 |
| PB-12 | Overview | The total matches the sum of the displayed balances in the same column after refresh. | MAP, QA | RSK-01 | P1 | TC-055–TC-058 | 4 | 4 | 0 |
| PB-13 | Details | The selected account number and balance agree with the overview for the same point in time. | MAP, SVC | RSK-01 | P1 | TC-059–TC-061 | 3 | 3 | 0 |
| PB-14 | Details | History shows the correct debit or credit, date and amount for each known posting. | SVC, QA | RSK-05 | P1 | TC-062–TC-065 | 4 | 4 | 0 |

## Payments and history · 43 cases

| ID | Module | Acceptance criterion | Source | Risk | Priority | Planned IDs | Count | Pass | Fail |
|---|---|---|---|---|---|---|---:|---:|---:|
| PB-15 | Transfer | A successful transfer debits the chosen source and credits the chosen destination once for the confirmed amount. | MAP, SVC | RSK-01, 02 | P1 | TC-066–TC-073 | 8 | 8 | 0 |
| PB-16 | Transfer | Invalid amounts and amounts outside confirmed funding limits are rejected without a posting. | QA | RSK-03, 06 | P1 | TC-074–TC-080 | 7 | 1 | 6 |
| PB-17 | Transfer | Revisiting a completed confirmation does not create a second transfer. | QA | RSK-02 | P1 | TC-081–TC-083 | 3 | 3 | 0 |
| PB-18 | Bill pay | A successful payment identifies the intended payee and amount and creates one debit on the selected account. | MAP, QA | RSK-01, 02 | P1 | TC-084–TC-089 | 6 | 6 | 0 |
| PB-19 | Bill pay | Incomplete payee information or inconsistent account confirmation prevents payment and identifies the field to correct. | MAP, QA | RSK-02 | P2 | TC-090–TC-094 | 5 | 5 | 0 |
| PB-20 | Bill pay | Rejected amounts leave the balance unchanged. Refreshing a completed payment does not repeat the debit. | QA | RSK-02, 03, 06 | P1 | TC-095–TC-098 | 4 | 1 | 3 |
| PB-21 | Search | Supported reference, date, range and amount searches return matching entries for the selected account. | MAP, SVC | RSK-05 | P1 | TC-099–TC-104 | 6 | 6 | 0 |
| PB-22 | Search | Invalid criteria and valid searches with no matches give distinct feedback without stale results. | QA | RSK-05 | P2 | TC-105–TC-108 | 4 | 2 | 2 |

## Customer services · 22 cases

| ID | Module | Acceptance criterion | Source | Risk | Priority | Planned IDs | Count | Pass | Fail |
|---|---|---|---|---|---|---|---:|---:|---:|
| PB-23 | Contact updates | Saved changes persist after a new login without changing unrelated fields. | MAP, SVC | RSK-09 | P2 | TC-109–TC-112 | 4 | 4 | 0 |
| PB-24 | Contact updates | Rejected edits identify invalid fields and preserve the last saved profile. | QA | RSK-09 | P2 | TC-113–TC-116 | 4 | 4 | 0 |
| PB-25 | Loans | The displayed decision agrees with the confirmed lending rule and resulting account changes. A denial creates no loan account. | MAP, SVC, QA | RSK-07 | P1 | TC-117–TC-122 | 6 | 5 | 1 |
| PB-26 | Loans | Missing or invalid amounts and down payments cannot create a loan or debit the funding account. | QA | RSK-07 | P1 | TC-123–TC-126 | 4 | 1 | 3 |
| PB-27 | Customer care | The contact form presents usable name, email, phone and message fields that can be reached by keyboard. | CARE | — | P3 | TC-127–TC-130 | 4 | 4 | 0 |

## Interface and compatibility · 10 cases

| ID | Module | Acceptance criterion | Source | Risk | Priority | Planned IDs | Count | Pass | Fail |
|---|---|---|---|---|---|---|---:|---:|---:|
| PB-28 | UI and navigation | Internal links reach their named pages. Labels, focus indicators and validation messages remain readable at the recorded zoom. | HOME, MAP, QA | RSK-10 | P2 | TC-131–TC-135 | 5 | 5 | 0 |
| PB-29 | Cross-browser | Login, overview, transfer, bill pay and logout give equivalent outcomes in Chrome and Firefox. Each comparison requires both browsers. | QA | RSK-10 | P2 | TC-136–TC-140 | 5 | 5 | 0 |

## Manual REST checks · 10 cases

| ID | Module | Acceptance criterion | Source | Risk | Priority | Planned IDs | Count | Pass | Fail |
|---|---|---|---|---|---|---|---:|---:|---:|
| PB-30 | Account data | A documented account read returns the expected status and format. Account ID and balance match the same customer’s overview. | API | RSK-08 | P1 | TC-141–TC-144 | 4 | 4 | 0 |
| PB-31 | Transactions | Returned transaction references, dates and amounts match the recorded UI postings for the same account. | API, SVC | RSK-05, 08 | P1 | TC-145–TC-148 | 4 | 4 | 0 |
| PB-32 | API validation | Unsupported filter values on a project-owned account return the documented error or empty response without changing data. | API, QA | RSK-08 | P2 | TC-149–TC-150 | 2 | 2 | 0 |

## Sources and open decisions

| Key | Basis |
|---|---|
| HOME | [Customer login and public navigation](https://parabank.parasoft.com/parabank/index.htm) |
| REG | [Registration form](https://parabank.parasoft.com/parabank/register.htm) |
| LOOK | [Customer lookup](https://parabank.parasoft.com/parabank/lookup.htm) |
| CARE | [Customer care](https://parabank.parasoft.com/parabank/contact.htm) |
| MAP | [Account services listed on the site map](https://parabank.parasoft.com/parabank/sitemap.htm) |
| SVC | [Banking service descriptions](https://parabank.parasoft.com/parabank/services.htm) |
| API | [REST documentation linked by the service directory](https://parabank.parasoft.com/parabank/api-docs/index.html). Confirm each operation and response contract before execution. |
| QA | Proposed acceptance rule based on risk analysis. Requires review before use as a defect criterion. |

Confirm minimum opening funds, overdraft behavior, precision and fees for PB-10 and PB-15 through PB-20. Confirm date format and inclusive range boundaries for PB-21. Confirm loan decision rules for PB-25 and PB-26. Verify the REST contract for PB-30 through PB-32. If a rule remains unresolved, record the affected case as blocked with the missing decision. Continue independent checks.
