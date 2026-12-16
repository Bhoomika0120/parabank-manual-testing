# ParaBank test summary

**Run 01 · 16 December 2026 · Desktop Chrome · Public pages**

**Recommendation — Hold release.** The completed checks cover public forms and navigation. They provide no evidence about the correctness of balances, transfers, bill payments or authenticated access. Only 2 of 107 P1 cases passed. The other 105 remain unexecuted.

## Results

| Area | Planned | Pass | Fail | Not Run |
|---|---:|---:|---:|---:|
| Customer access | 40 | 2 | 0 | 38 |
| Accounts | 25 | 0 | 0 | 25 |
| Payments and history | 43 | 0 | 0 | 43 |
| Customer services | 22 | 4 | 0 | 18 |
| Interface and compatibility | 10 | 2 | 0 | 8 |
| REST services | 10 | 0 | 0 | 10 |
| **Total** | **150** | **8** | **0** | **142** |

Execution coverage was **5.33%** (8/150). The pass rate was 100% among the eight completed checks. The denominator excludes all incomplete checks. No repeat attempts were counted.

| Priority | Planned | Pass | Fail | Not Run |
|---|---:|---:|---:|---:|
| P1 | 107 | 2 | 0 | 105 |
| P2 | 39 | 2 | 0 | 37 |
| P3 | 4 | 4 | 0 | 0 |

## Requirement coverage

| Requirement | Completed | Finding |
|---|---:|---|
| PB-04 | 1/8 | Empty login produced feedback and left the visitor signed out. |
| PB-06 | 1/4 | Blank recovery showed seven required-field messages. |
| PB-27 | 4/4 | Keyboard navigation and input retention worked across the customer care form. No message was sent. |
| PB-28 | 2/5 | About Us, Home and login keyboard focus behaved as expected. |

One of 32 requirements was fully executed (3.13%). Three were partially executed and 28 had no completed cases. The partial observation for TC-134 is excluded from completed counts.

## Defects by severity

| Critical | High | Medium | Low | Total confirmed |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |

No observed failure qualified for reproduction. The [defect register](../05-bug-reports/Defect-Register.md) separates environment limitations from product defects.

## Release criteria and next run

The [plan](../01-test-plan/ParaBank-Test-Plan.md) requires at least 143 completed cases and all P1 cases passing. At least 135 additional completions are needed, including all 105 outstanding P1 checks with passing results. No known Critical or High defect is open. Significant coverage gaps remain.

Start with an authenticated fictional customer. Record the initial balance, open a second account and reconcile a transfer against both histories before making another posting. Use those records for REST comparisons. Confirm lending and overdraft rules, arrange a second browser and verify zoom levels before completing the remaining checks.

[Execution log and screenshot links](../04-execution/ParaBank-Execution.md) · [Requirements matrix](../02-rtm/ParaBank-RTM.md)
