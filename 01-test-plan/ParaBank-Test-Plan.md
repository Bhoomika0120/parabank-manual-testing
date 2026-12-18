# ParaBank manual test plan

**PB-TP-01 · Version 1.0 · 16 December 2026 · Bhoomika · Approved baseline**

[Completed Run 02 and environment notes](../04-execution/ParaBank-Execution.md) · [Results](../07-summary-report/Run-02-Summary.md)

## Objective

Determine whether a customer can access a demo account, move money once, and reconcile the resulting balances and transaction records across the website and REST service. Give the highest priority to incorrect postings, misleading confirmations and access after logout.

This assessment covers the [ParaBank demo](https://parabank.parasoft.com/parabank/index.htm). Any release recommendation applies only to the tested demo build and environment.

## Scope and allocation

The baseline contains 150 distinct manual cases. Each case has one primary requirement and one allocation below. Secondary links, repeat runs and defect reproductions do not increase the baseline.

| Area | Allocation by module | Cases |
|---|---|---:|
| Customer access | Registration 15, login 12, recovery 7, logout and sessions 6 | 40 |
| Accounts | Opening 10, overview 8, details 7 | 25 |
| Payments and history | Transfers 18, bill pay 15, transaction search 10 | 43 |
| Customer services | Contact updates 8, loans 10, customer care 4 | 22 |
| Presentation and compatibility | UI and navigation 5, cross-browser 5 | 10 |
| REST services | Manual account and transaction checks 10 | 10 |
| **Total** | **16 areas** | **150** |

Include positive, negative and boundary checks, keyboard navigation, password masking and session handling. Exclude automation, code, load testing, penetration testing, database access, administrative changes, resets, unrelated services, third-party sites and real payments. Limit customer care to form checks without sending support messages.

## Environment and data

| Item | Planned setup |
|---|---|
| Website | Public HTTPS demo. Record the final page path, run date and time zone. Omit session identifiers. |
| Browser | Desktop Chrome for the primary run. Target Firefox for five comparisons. Record actual browser version, OS, viewport and zoom for each run. Only Chrome access was confirmed during verification. |
| REST | Use the [published API documentation](https://parabank.parasoft.com/parabank/api-docs/index.html) to select documented read operations under /parabank/services/bank. Submit requests individually through an interactive interface. Record status, relevant fields and response format. |
| Data | Use a unique fictional customer and two project-owned demo accounts. Label accounts A and B. Record starting balances, transaction references and displayed dates before dependent checks. |
| Build | Record the displayed version when available. Otherwise record “Version unavailable” and the observation time. |

Keep passwords, recovery values and session tokens out of shared files. Use fictional identity values only. Store screenshots under 06-evidence by case ID and run number. Verify the relevant result remains visible after removing sensitive details.

## Test basis and approach

Use the [site map](https://parabank.parasoft.com/parabank/sitemap.htm), public forms, [service descriptions](https://parabank.parasoft.com/parabank/services.htm) and the accompanying ParaBank-RTM.md. No formal business specification was supplied. Distinguish a visible capability from a proposed acceptance rule. Confirm disputed rules before classifying a difference as a defect.

1. Check availability, registration, sign-in, account visibility and sign-out before dependent work.
2. Prioritize transfers and bill payments. Compare both account balances before and after a transfer. For a fee-free transfer of X, A decreases by X, B increases by X and the combined balance stays constant. Check each posting after refresh. Confirm any fee rule first.
3. Compare transaction references, amounts and dates across history, search and REST responses. Capture the same account state before another transaction changes it.
4. Partition valid and invalid inputs. Check values below, at and above confirmed limits. Treat undocumented limits, overdrafts, rounding and lending thresholds as open questions.
5. Compare the same five journeys in both browsers using equivalent data. Record exploratory observations separately. Add new cases only through a documented scope change.

## Entry and suspension criteria

Begin formal execution after the plan, matrix and case set are approved, every case has an expected result, and evidence storage is ready. Confirm the site loads and fictional data is available. Require a working login and sufficient account balances for dependent flows. Confirm browser and API access separately.

Pause affected checks if data resets, login fails, responses become inconsistent or the environment becomes unavailable. Preserve evidence, run independent checks and mark blocked cases **Blocked** with a specific reason. Resume after confirming availability, recreating data as needed and recording fresh starting balances. Never reset the shared environment.

## Risks and controls

| Risk | Priority | Control |
|---|---|---|
| RSK-01, 02, 03, 06 · Wrong balances, duplicates or invalid payments | P1 | Compare both sides of each posting, review history and recheck after refresh. |
| RSK-04 · Session persists after logout | P1 | Check protected pages after logout with back navigation and refresh. |
| RSK-05, 08 · Missing entries or inconsistent API data | P1 | Match the same reference and amount across views at a recorded time. |
| RSK-07 · Incorrect loan outcome | P2 | Capture the displayed decision and its account effects. Confirm the decision rule before judging eligibility. |
| RSK-09, 10 · Lost edits or browser differences | P2 | Reopen saved details and compare equivalent workflows in the target browsers. |
| Shared data, unclear rules or unavailable environments | P1 for affected critical flows | Preserve baselines, document uncertainty and report coverage gaps separately. |

## Results and defects

Use **Pass** when all expected checks match, **Fail** for an observed mismatch against an established expectation and **Blocked** when completion is impossible. Record partial observations and the reason for every incomplete case. Keep each attempt, including retests. Use the latest reviewed outcome per unique case in the summary.

For each suspected defect, repeat the original observation twice from equivalent starting conditions. Record both attempts. Report confirmed defects with linked IDs, steps, data, expected and actual behavior, severity, priority, environment and screenshots. Retain intermittent observations separately if both repeats do not confirm them. A failed case remains visible even without a confirmed defect.

Severity describes impact. Critical covers incorrect movement of funds or loss of account privacy. High blocks a core workflow. Medium affects a function with a workaround. Low covers minor presentation issues. Priority describes urgency, from P1 immediate through P2 next fix to P3 routine.

## Exit criteria and recommendation

Close the cycle when every planned ID has a recorded outcome, all failures have evidence and a disposition, and each gap has a reason. Reconcile Pass + Fail + Blocked to 150 unless the baseline changes with approval. Count distinct confirmed defect IDs by severity.

- Execution coverage = completed cases (Pass + Fail) divided by planned cases.
- Pass rate = Pass divided by completed cases. Report N/A if none ran.
- Requirement execution coverage = requirements with all primary cases completed divided by all requirements. Report partial coverage separately.

Proposed release criteria require all P1 cases to pass, at least 95% execution (143 of 150), no open Critical or High defects and review of all remaining risks. Recommend holding release if any criterion is unmet. Closing the test cycle does not imply release approval.

## Deliverables

Maintain the plan in 01-test-plan and the matrix in 02-rtm. Link cases in 03-test-cases to results in 04-execution, confirmed defects in 05-bug-reports and screenshots in 06-evidence. Reconcile totals in 07-summary-report before publication.
