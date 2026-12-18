# ParaBank release assessment · Run 02

**Hold release.** All 150 cases have results. Of these, 133 passed (88.67%) and 17 failed (11.33%). Execution covered 32 of 32 requirements. The 95% execution target was met, but 15 of 107 P1 cases failed.

| Area | Executed | Passed | Failed |
|---|---:|---:|---:|
| Customer access | 40 | 39 | 1 |
| Accounts | 25 | 24 | 1 |
| Payments and history | 43 | 32 | 11 |
| Customer services | 22 | 18 | 4 |
| Interface and compatibility | 10 | 10 | 0 |
| REST checks | 10 | 10 | 0 |
| **Total** | **150** | **133** | **17** |

| Priority | Executed | Passed | Failed |
|---|---:|---:|---:|
| P1 | 107 | 92 | 15 |
| P2 | 39 | 37 | 2 |
| P3 | 4 | 4 | 0 |

## Decision

Prioritise balance integrity, fractional currency precision and lending thresholds. Review the recovery observation privately. After corrections, repeat affected checks and adjacent valid transactions. Resolve all P1 failures before sign-off.

The recommendation applies to the isolated test build and portfolio rules. Chromium replaced branded Chrome, and layout zoom was simulated with CSS. See the [environment and observations](../04-execution/ParaBank-Execution.md), [findings](../05-bug-reports/Defect-Register.md) and [requirements matrix](../02-rtm/ParaBank-RTM.md).
