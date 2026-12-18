# Run 02 · Findings and retest priorities

**17 failed cases grouped into nine findings.** These are observations against the portfolio acceptance criteria on the isolated build. The severity labels are proposed for triage. They do not establish defects in a deployed banking product.

| ID | Impact | Cases | Observed behaviour | Recommended action |
|---|---|---|---|---|
| PB-F01 | Review privately | 034 | A recovery result differed from the expected outcome. One controlled observation. | Review with the application owner before further verification. |
| PB-F02 | High | 048, 080, 097 | Opening an account, making a transfer or paying a bill left the funding account 0.01 below zero. | Confirm overdraft policy and enforce the agreed limit before posting. |
| PB-F03 | Medium | 074, 077 | Blank and alphabetic transfer amounts produced internal errors rather than actionable validation. | Require a valid amount and show field feedback. |
| PB-F04 | Medium | 075, 095 | Zero-value requests added activity rows. | Reject zero before writing ledger entries. |
| PB-F05 | High | 076, 096 | Negative amounts increased the source balance. | Require positive values for both operations. |
| PB-F06 | High | 079 | A fractional-cent posting appeared as zero on the receipt and the overview then failed to load. | Validate currency precision before posting and check that account data remains readable. |
| PB-F07 | Medium | 105, 106 | The impossible date and reversed range both produced empty tables without explaining the invalid input. | Distinguish invalid searches from valid empty results. |
| PB-F08 | High | 120 | A 19.99 down payment was approved for 100 at a configured 20% threshold. | Confirm rounding policy and compare amounts at the threshold. |
| PB-F09 | Medium | 123, 124, 126 | Blank, zero and alphabetic principal inputs gave internal errors. No loan opened. | Validate the principal and give a field-specific explanation. |

## Reproduction and evidence

For each case, start with the [fixture settings and actual outcomes](../04-execution/ParaBank-Execution.md), then follow the corresponding [case steps](../03-test-cases/ParaBank-Test-Cases.md). The 16 non-recovery failures recurred in two additional completed checks each. One retry of TC-124 timed out during setup and was repeated. PB-F01 is a single observation and is excluded from this reproduction count.

### PB-F06 · Receipt and stored value disagree

The source fell by 0.0010 and the ledger acquired one new row. The confirmation displayed $0.00. The overview returned an internal error. The same pattern occurred on three independent fixture pairs.

### PB-F08 · Loan decision at the boundary

The control amounts of 20.00 and 20.01 were approved, as expected. The 19.99 request also opened a loan and debited 19.99. Two repeat checks also returned approval.

## Additional observations

TC-078 prevented posting but returned a generic error. TC-140 protected account data after sign-out but displayed an error alongside the login panel. Neither observation adds a separate failure to the counts. Retest the affected cases after a product change before recommending release.
