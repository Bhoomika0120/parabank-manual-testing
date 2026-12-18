# ParaBank execution log

**Run 01 · 16 December 2026 · Public checks 11:15–11:17 IST and subsequent login attempt · Selected public checks complete, authenticated coverage pending**

[Public demo](https://parabank.parasoft.com/parabank/index.htm) · Desktop Chrome · Default zoom restored for keyboard checks. Browser version, OS, exact viewport and application build were unavailable. Evidence consists of original browser captures of the relevant screen regions. Customer care entries are fictional and were never sent.

**8 Pass · 0 Fail · 142 Not Run** out of 150 in this run. See the [case specifications](../03-test-cases/ParaBank-Test-Cases.md) for procedures and data. Each range below includes both endpoints.

| Case | Requirement | Actual observation | Status | Evidence |
|---|---|---|---|---|
| TC-021 | PB-04 | Submitted the login form empty. The page requested a username and password and retained the signed-out panel. | Pass | [Login](../06-evidence/TC-021.jpg) |
| TC-031 | PB-06 | Empty lookup showed seven required-field messages. No customer or recovery values appeared. | Pass | [Lookup](../06-evidence/TC-031.jpg) |
| TC-127 | PB-27 | From Home, opened Contact Us. Five Tab presses from Username reached Name. Avery River remained after advancing. | Pass | [Form](../06-evidence/TC-127-129.jpg) |
| TC-128 | PB-27 | Tab advanced from Name to Email. The full test address remained visible when focus moved to Phone. | Pass | [Form](../06-evidence/TC-127-129.jpg) |
| TC-129 | PB-27 | Phone retained 202-555-0136 when Tab advanced to Message. | Pass | [Form](../06-evidence/TC-127-129.jpg) |
| TC-130 | PB-27 | Tab reached Send to Customer Care. Shift+Tab returned to Message with both lines preserved. Left without sending. | Pass | [Message](../06-evidence/TC-130-message.jpg) |
| TC-131 | PB-28 | About Us opened the demo description. Home restored Customer Login and the online services panel. | Pass | [About](../06-evidence/TC-131-about.jpg) · [Home](../06-evidence/TC-131-home.jpg) |
| TC-133 | PB-28 | Tab moved from Username to Password to Log In. Shift+Tab reversed the order. All three showed a visible outline. | Pass | [Button](../06-evidence/TC-133-button.jpg) · [Password](../06-evidence/TC-133-back.jpg) · [Username](../06-evidence/TC-133-user.jpg) |

## Outstanding cases

| Case IDs | Count | Status | Reason |
|---|---:|---|---|
| TC-001–TC-015 | 15 | Not Run | Registration requires private credential entry. A blank submission does not establish individual field behavior. |
| TC-016 | 1 | Not Run | [Sign-in rejected](../06-evidence/TC-016-blocked.jpg). A registered profile with valid credentials could not be confirmed. This attempt does not establish a product failure or a controlled negative test. |
| TC-017–TC-020 | 4 | Not Run | A registered customer or private credential input is needed. |
| TC-022–TC-030 | 9 | Not Run | Login variations need private credential entry and recovery requires controlled profiles. |
| TC-032–TC-034 | 3 | Not Run | No registered baseline identity for comparison. |
| TC-035–TC-040 | 6 | Not Run | No authenticated session to terminate. |
| TC-041–TC-065 | 25 | Not Run | No project account or starting balance established. |
| TC-066–TC-098 | 33 | Not Run | No signed-in funded test accounts for transfers or payments. |
| TC-099–TC-108 | 10 | Not Run | No project transaction references or posting dates. |
| TC-109–TC-116 | 8 | Not Run | No saved project profile available to edit. |
| TC-117–TC-126 | 10 | Not Run | Loan form requires a signed-in customer. Lending thresholds remain unconfirmed. |
| TC-132 | 1 | Not Run | Requires signed-in navigation. |
| TC-134 | 1 | Not Run | Blank registration produced inline feedback. The browser zoom shortcut did not establish a verifiable 200% view. [Partial observation](../06-evidence/TC-134-partial.jpg) |
| TC-135 | 1 | Not Run | Requires a known posting and verified zoom levels. |
| TC-136–TC-140 | 5 | Not Run | Firefox unavailable for comparison. |
| TC-141–TC-150 | 10 | Not Run | No project-owned account or transaction identifiers to use for the documented reads. |
