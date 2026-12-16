# Defect register

**Run 01 · 16 December 2026**

The [execution log](../04-execution/ParaBank-Execution.md) contains eight completed checks and no observed failures. There were no defect candidates to reproduce. No defect IDs were assigned.

## Review of incomplete checks

- TC-134 produced [inline validation messages](../06-evidence/TC-134-partial.jpg). The required zoom level could not be verified. The result remains Not Run.
- An unsubmitted registration form cannot establish a registration failure. No authenticated session was available for the banking workflows.
- A missing comparison browser is an environment limitation.

## Reporting rule

For each future mismatch, preserve the original observation and repeat it twice from comparable starting conditions. Record both outcomes. A confirmed report must include the case ID, environment, preconditions, data, steps, expected and actual behavior, severity, priority, and screenshot links. Track inconsistent outcomes separately and retain the original execution result.
