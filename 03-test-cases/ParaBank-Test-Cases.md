# ParaBank manual test cases

**Bhoomika · 16 December 2026 · Version 1.0 · Manual design · Browser-assisted execution**

150 cases across 32 requirements. Use the [test plan](../01-test-plan/ParaBank-Test-Plan.md) and [requirements matrix](../02-rtm/ParaBank-RTM.md) for scope, priorities and source decisions. The procedures retain their original scope. The final two columns show Run 02 outcomes. See the [execution log](../04-execution/ParaBank-Execution.md) for results and evidence.

## How to run the cases

Use an isolated ParaBank installation for posting and balance checks. See the [Run 02 fixture notes](../04-execution/ParaBank-Execution.md) for environment differences. Start each case independently with its stated data. Sign in as F for protected pages unless another profile is specified. Use the module named in the row to reach the relevant form. Enter monetary values as plain numbers in dollars. Change only the fields named in a negative case.

For each operation that could change data, record the starting account list, balances and relevant activity. After the attempt, refresh the overview and check the affected histories. Compare amounts to the cent. For rejected actions verify that no new record or balance change occurred. Use one submission unless the steps explicitly require another.

The plan and matrix identify proposed rules. Verify limits, permitted inputs, fees and lending criteria before relying on them. If the data, rule, browser or service is unavailable, record the limitation and the specific reason in the execution log. Use the same ID for evidence and any retest. Never include credentials, session IDs or recovery values in evidence.

## Fictional test data

| Reference | Setup |
|---|---|
| F | Avery River, 10 Pine St, Portland, OR 97205, 202-555-0136. For registration, choose a fresh username and a unique disposable password with matching confirmation. Use a fictional identity placeholder such as 000-00-0000 only where accepted. |
| G | Casey Brook, 8 Ash Ave, Salem, OR 97301, 202-555-0147. Use a separate username, disposable password and distinct fictional identity placeholder. Never enter real identity data. |
| A, B, C | Project-owned checking, savings and optional third account. Use sufficient funds for valid transactions. Map equivalent accounts separately for G. Use dedicated balances for boundary checks without resetting shared data. |
| M, L | M is the confirmed opening deposit. L is the available source balance immediately before submission under a fee-free, no-overdraft rule. Confirm the smallest permitted amount for cent-level checks. |
| P, Q | P is Pine Utilities, 24 Pine St, Portland, OR 97205, 202-555-0151, account 451200. Q is Elm Water, 18 Elm St, Salem, OR 97301, 202-555-0152, account 761300. Repeat the same account number in verification unless instructed otherwise. |
| T, D0, D1, D2 | T is a recorded transaction from the project customer. D1 and D2 are actual posting dates with D1 earlier than D2. D0 is a valid date without postings. Use the format shown by each interface. |
| K, N, H, J | K is a permitted loan principal and N is its confirmed minimum down payment. Record the qualifying combination H and ineligible combination J with actual amounts and the applicable rule before testing. Never infer a lending threshold from a single response. |
| REST | Use the [published service directory](https://parabank.parasoft.com/parabank/services.htm) and [interactive reference](https://parabank.parasoft.com/parabank/api-docs/index.html). Select the documented GET operation by purpose. Confirm parameters, response type, success status and error contract first. Submit each read individually using only project-owned records. Record the operation, response status and relevant fields. |

## Case index

[Access](#customer-access) · [Accounts](#accounts) · [Payments](#payments-and-history) · [Customer services](#customer-services) · [Interface](#interface-and-compatibility) · [REST](#manual-rest-checks)

## Customer access

### PB-01 · Registration

A complete, unique fictional registration creates one usable customer profile.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-001 | Registration | PB-01 | New visitor | Open Register. Complete all fields and submit once. | F with a fresh username | A welcome message identifies the new user and account services appear. | P1 | Welcome and account services shown. Initial account R001. | Pass |
| TC-002 | Registration | PB-01 | Fresh registration complete | Sign out. Log back in with the registered credentials and open the overview. | F credentials | The same customer and initial account reappear. | P1 | Welcome and account services shown. Initial account R002. Matched after sign-in. | Pass |
| TC-003 | Registration | PB-01 | New visitor | Register with the alternate address. Open Update Contact Info and compare the saved address. | F with 42 Elm Ave, Salem, OR 97301 | Street, city, state and postal code match the submitted values. | P1 | Saved address: 42 Elm Ave, Salem, OR, 97301 | Pass |
| TC-004 | Registration | PB-01 | New visitor | Register with a leading zero in the postal code. Reopen the profile. | F with Boston, MA 02108 | Registration succeeds and the profile retains all five digits. | P1 | Saved address: 10 Pine St, Boston, MA, 02108 | Pass |
| TC-005 | Registration | PB-01 | New visitor | Register using a unique mixed letter and digit username. Compare the welcome name with the submission. | F with unique qaRiver plus six digits | The complete username is accepted and one profile opens. | P1 | Welcome and account services shown. Initial account R003. | Pass |

### PB-02 · Registration

Missing required data, mismatched passwords and duplicate usernames produce clear feedback without creating another profile.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-006 | Registration | PB-02 | Register open | Leave First Name empty. Complete the other fields and select Register. | F without first name | A first name error appears and registration stays open. | P2 | First name is required. | Pass |
| TC-007 | Registration | PB-02 | Register open | Clear Last Name and submit the remaining valid fields. | F without last name | A last name error appears and no customer session starts. | P2 | Last name is required. | Pass |
| TC-008 | Registration | PB-02 | Register open | Submit with the street address empty. | F without street | The address is flagged and registration remains incomplete. | P2 | Address is required. | Pass |
| TC-009 | Registration | PB-02 | Register open | Submit with City empty. | F without city | A city error identifies the missing value and prevents registration. | P2 | City is required. | Pass |
| TC-010 | Registration | PB-02 | Register open | Submit with State empty. | F without state | The state field is flagged and no account opens. | P2 | State is required. | Pass |
| TC-011 | Registration | PB-02 | Register open | Submit without the postal code. | F without ZIP | A ZIP error appears and the registration form remains open. | P2 | Zip Code is required. | Pass |
| TC-012 | Registration | PB-02 | Register open | Leave the identity field blank and submit. | F without SSN | A required identity field error prevents registration. | P2 | Social Security Number is required. | Pass |
| TC-013 | Registration | PB-02 | Register open | Clear Username and submit. | F without username | The form requests a username and no session starts. | P2 | Username is required. | Pass |
| TC-014 | Registration | PB-02 | Register open | Enter a different confirmation and select Register. | F with one extra character in confirmation | The mismatch is identified and the profile is not created. | P2 | Passwords did not match. | Pass |
| TC-015 | Registration | PB-02 | F registered and signed out | Submit a different fictional profile using F’s existing username. Sign in with the original credentials. | G with F username | A duplicate warning appears and F’s original profile remains unchanged. | P2 | This username already exists. | Pass |

### PB-03 · Login

Valid credentials open the matching customer overview.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-016 | Login | PB-03 | F registered and signed out | Enter valid credentials and select Log In. Open Accounts Overview. | F | The greeting and account list match F. | P1 | Avery River, accounts [R004] | Pass |
| TC-017 | Login | PB-03 | Login open | Enter the username and password. Press Enter from the password field. | F | One authenticated session opens for F. | P1 | Avery River, accounts [R005] | Pass |
| TC-018 | Login | PB-03 | F signed out after a saved contact change | Log in from a fresh browser window. Open the profile. | F and saved city | The expected account and saved city appear. | P1 | Avery River, accounts [R006] City Portland | Pass |
| TC-019 | Login | PB-03 | Two owned profiles registered | Sign in as F and note the account list. Sign out and sign in as G. | F then G | Only G’s greeting and accounts appear after the switch. | P1 | F [R007], G [R008] after sign-out and account switch. | Pass |

### PB-04 · Login

Password entry is masked. Incomplete or incorrect credentials leave the visitor signed out.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-020 | Login | PB-04 | Login open | Type a temporary password and inspect the field before submitting. Clear it. | Disposable test password | Characters are masked as entered. | P1 | Entered value in field of type password | Pass |
| TC-021 | Login | PB-04 | Login open | Submit with both fields empty. | Two empty fields | A validation message appears and no account controls become available. | P1 | Please enter a username and password. | Pass |
| TC-022 | Login | PB-04 | Login open | Enter only the password and click Log In. | F password, empty username | Login is rejected and the missing username is indicated. | P1 | Please enter a username and password. | Pass |
| TC-023 | Login | PB-04 | Login open | Enter only the username and click Log In. | F username, empty password | Login is rejected and a password is requested. | P1 | Please enter a username and password. | Pass |
| TC-024 | Login | PB-04 | F signed out | Submit the registered username with a deliberately incorrect password once. | F and one altered character | An error appears without opening the overview or revealing the correct password. | P1 | The username and password could not be verified. | Pass |
| TC-025 | Login | PB-04 | Login open | Submit an unused fictional username with a test password. | Fresh unused name | The visitor remains signed out and no profile data appears. | P1 | The username and password could not be verified. | Pass |
| TC-026 | Login | PB-04 | F signed out | Change the case of one password letter and submit once. | F with case changed | The incorrect password does not start a session. | P1 | The username and password could not be verified. | Pass |
| TC-027 | Login | PB-04 | Login open | Enter spaces in both fields and submit. | Three spaces per field | No account opens and the visitor receives feedback. | P1 | The username and password could not be verified. | Pass |

### PB-05 · Recovery

Matching fictional details lead to the recovery outcome for the intended test profile.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-028 | Recovery | PB-05 | F registered and signed out | Select Forgot login info, enter F’s matching identity fields and submit. | F lookup details | The recovery outcome identifies the intended fictional customer. | P1 | Correct fictional profile identified. Recovery values withheld. | Pass |
| TC-029 | Recovery | PB-05 | G registered and signed out | Complete Customer Lookup with G’s own saved details. Compare the returned identity. | G lookup details | Only G’s recovery information appears. | P1 | Correct fictional profile identified. Recovery values withheld. | Pass |
| TC-030 | Recovery | PB-05 | F has a saved new address and is signed out | Complete lookup with the updated street and remaining saved details. | F with current street | The matching updated identity leads to F’s recovery outcome. | P1 | Correct fictional profile identified. Recovery values withheld. | Pass |

### PB-06 · Recovery

Missing or mismatched identity details do not reveal account information.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-031 | Recovery | PB-06 | Lookup open | Submit the untouched form. | All fields empty | Required fields are flagged without showing recovery data. | P1 | First name is required. Last name is required. Address is required. City is required. State is required. Zip Code is required. Social Security Number is required. | Pass |
| TC-032 | Recovery | PB-06 | Lookup open | Enter all matching details except the last name. Submit. | F without last name | A last name error prevents disclosure. | P1 | Last name is required. | Pass |
| TC-033 | Recovery | PB-06 | Lookup open | Submit matching values with one changed identity digit. | F with a different fictional SSN | The lookup does not reveal the account or credentials. | P1 | The customer information provided could not be found. | Pass |
| TC-034 | Recovery | PB-06 | Lookup open | Submit an incorrect postal code with the other matching details. | F with ZIP 00000 | The mismatched identity returns no recovery information. | P1 | Recovery outcome differed from the expected result. Sensitive details withheld for private review. | Fail |

### PB-07 · Logout

Signing out ends access to customer services and returns the login option.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-035 | Logout | PB-07 | F on Accounts Overview | Select Log Out and inspect the customer panel. | F | The login form replaces account services and the customer greeting disappears. | P1 | Login panel visible, no account controls. | Pass |
| TC-036 | Logout | PB-07 | F viewing account details | Select Log Out from the account page. Return to Home. | Account A | Home displays a signed-out panel without account controls. | P1 | Login panel visible, no account controls. | Pass |

### PB-08 · Session

After logout, returning to a protected screen or refreshing it requires a new login before customer actions can proceed.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-037 | Session | PB-08 | Signed out from overview | Press Back and try to open the previously listed account. | F’s prior overview | Fresh account details require authentication. | P1 | Login panel visible, no account controls. | Pass |
| TC-038 | Session | PB-08 | Signed out from account details | Return with Back and refresh the page. | A details | The refreshed page does not display protected account data. | P1 | After Back and refresh the previous account ID and active account menu were absent. | Pass |
| TC-039 | Session | PB-08 | F overview open in two tabs | Log out in the first tab. Reload the second tab. | Two tabs in one session | The second tab cannot reload the authenticated overview. | P1 | Login panel visible, no account controls. | Pass |
| TC-040 | Session | PB-08 | F transfer form open in another tab | Sign out in the first tab. Refresh the transfer tab and inspect available controls. | Unsubmitted transfer form | The signed-out customer cannot continue a transfer without logging in. | P1 | Login panel visible, no account controls. | Pass |

## Accounts

### PB-09 · Opening

Each supported account type produces one distinct account linked to the customer after successful opening.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-041 | Opening | PB-09 | A funded | Open New Account. Choose Checking and A, submit once and follow the new account link. | Checking, A | One new checking account opens with the confirmed ID. | P1 | Before {R009: '515.50'} after {R009: '415.50', R010: '100.00'} CHECKING | Pass |
| TC-042 | Opening | PB-09 | A funded | Choose Savings and A on Open New Account. Submit and inspect details. | Savings, A | The new ID belongs to a savings account. | P1 | Before {R011: '515.50'} after {R011: '415.50', R012: '100.00'} SAVINGS | Pass |
| TC-043 | Opening | PB-09 | Two funded accounts | Choose B as funding source, open a checking account and compare the overview with the baseline. | Checking, B | Exactly one additional account appears with a previously unused ID. | P1 | Before {R013: '415.50', R014: '100.00'} after {R013: '415.50', R014: '0.00', R015: '100.00'} CHECKING | Pass |
| TC-044 | Opening | PB-09 | Customer already owns a savings account | Open another permitted savings account and compare both IDs and types. | Savings, A | Both savings accounts remain distinct and selectable. | P1 | Before {R016: '415.50', R017: '100.00'} after {R016: '315.50', R017: '100.00', R018: '100.00'} SAVINGS | Pass |
| TC-045 | Opening | PB-09 | New account just opened | Note its ID, sign out, sign in again and reopen it from the overview. | New account ID | The same ID and account type persist exactly once. | P1 | Before {R019: '515.50'} after {R019: '415.50', R020: '100.00'} CHECKING | Pass |

### PB-10 · Opening

Opening funds reconcile with the source account. Rejected openings leave both the account list and balances unchanged.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-046 | Opening | PB-10 | Funding rule confirmed, A has more than M | Record balances. Open a checking account from A and reconcile both balances. | A, opening amount M | A falls by M and the new balance equals M under the fee-free rule. | P1 | Before {R021: '515.50'} after {R021: '415.50', R022: '100.00'} CHECKING | Pass |
| TC-047 | Opening | PB-10 | A has exactly M and full funding is allowed | Open a savings account using A and inspect both accounts. | A balance M | Opening succeeds with zero remaining in A and M in savings. | P1 | Before {R023: '100.00'} after {R023: '0.00', R024: '100.00'} SAVINGS | Pass |
| TC-048 | Opening | PB-10 | No overdraft allowed, A below minimum | Attempt opening from A. Refresh overview and compare IDs and balances. | A balance M minus $0.01 | Opening is rejected and no account or debit is added. | P1 | Before {R025: '99.99'} after {R025: '-0.01', R026: '100.00'} CHECKING | Fail |
| TC-049 | Opening | PB-10 | A has one cent above M | Open a permitted account from A. Inspect both balances. | A balance M plus $0.01 | A retains $0.01 and the new account receives M. | P1 | Before {R027: '100.01'} after {R027: '0.01', R028: '100.00'} SAVINGS | Pass |
| TC-050 | Opening | PB-10 | A and B funded | Record A and B. Open savings from B. Review the funding entry and A. | B, amount M | Only B funds the opening once and A remains unchanged. | P1 | Before {R029: '415.50', R030: '100.00'} after {R029: '415.50', R030: '0.00', R031: '100.00'} SAVINGS | Pass |

### PB-11 · Overview

The overview lists the customer’s accounts once each and links to the selected account.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-051 | Overview | PB-11 | One account on record | Open Accounts Overview and count linked account rows. | A only | One selectable row matches A. | P1 | Rows {R032: '515.50'} total $515.50 | Pass |
| TC-052 | Overview | PB-11 | Several accounts on record | Compare every overview ID against the recorded list and count occurrences. | A, B and new account | Every owned ID appears once. | P1 | Rows {R033: '315.50', R034: '100.00', R035: '100.00'} total $515.50 | Pass |
| TC-053 | Overview | PB-11 | At least two rows | Select the second account link. Compare its details with the selected row. | Second listed ID | The details belong to the selected account. | P1 | Account Details Account Number: R036 Account Type: SAVINGS Balance: $100.00 Available: $100.00 | Pass |
| TC-054 | Overview | PB-11 | New account opened | Refresh the overview twice and compare IDs after each refresh. | Previous list plus new ID | The new ID appears once and existing rows remain present. | P1 | Rows {R037: '315.50', R038: '100.00', R039: '100.00'} total $515.50 | Pass |

### PB-12 · Overview

The total matches the sum of the displayed balances in the same column after refresh.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-055 | Overview | PB-12 | Single account | Compare the Balance column with the total row. | A with positive balance | The total equals A’s displayed balance. | P1 | Rows {R040: '515.50'} total $515.50 | Pass |
| TC-056 | Overview | PB-12 | Two accounts with cents | Add the Balance column manually and compare with Total. | Example $12.35 and $7.66 | The displayed total matches the sum, $20.01 for the example. | P1 | Rows {R041: '12.35', R042: '7.66'} total $20.01 | Pass |
| TC-057 | Overview | PB-12 | One zero-balance account | Refresh and add every displayed balance including zero. | A $0.00 and B funded | The zero row remains visible and contributes zero to the total. | P1 | Rows {R043: '0.00', R044: '100.00'} total $100.00 | Pass |
| TC-058 | Overview | PB-12 | Fee-free transfer just completed | Refresh the overview and compare the total before and after the transfer. | A to B, $2.20 | The total is unchanged and equals the updated row sum. | P1 | Rows {R045: '413.30', R046: '102.20'} total $515.50 | Pass |

### PB-13 · Details

The selected account number and balance agree with the overview for the same point in time.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-059 | Details | PB-13 | Checking account visible | Note its ID and balance. Open the account and compare both fields. | Checking A | The details match the selected overview row to the cent. | P1 | Account Details Account Number: R047 Account Type: CHECKING Balance: $515.50 Available: $515.50 | Pass |
| TC-060 | Details | PB-13 | Savings account visible | Open savings from the overview and compare the displayed number and balance. | Savings B | The savings ID and balance match the overview. | P1 | Account Details Account Number: R048 Account Type: SAVINGS Balance: $100.00 Available: $100.00 | Pass |
| TC-061 | Details | PB-13 | Payment posted | Refresh the overview and open the debited account. Compare current balances. | A and known payment | Both views reflect the same post-payment balance. | P1 | Account Details Account Number: R049 Account Type: CHECKING Balance: $410.50 Available: $410.50 | Pass |

### PB-14 · Details

History shows the correct debit or credit, date and amount for each known posting.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-062 | Details | PB-14 | Known outgoing transfer | Open A’s activity and locate the transfer by date and amount. | A to B, $4.25 | A shows one dated $4.25 debit for the transfer. | P1 | [['R050', '12-18-2026\tFunds Transfer Sent\t$4.25\t']] | Pass |
| TC-063 | Details | PB-14 | Known incoming transfer | Open B’s activity and locate the matching credit. | A to B, $4.25 | B shows one dated $4.25 credit. | P1 | [['R051', '12-18-2026\tFunds Transfer Received\t\t$4.25']] | Pass |
| TC-064 | Details | PB-14 | Known bill payment | Find its debit in activity and open its transaction details. | Payee P, $9.50 | The amount, description and posting date match the payment. | P1 | Transaction Details Transaction ID: R052 Date: 12-18-2026 Description: Bill Payment to Pine Utilities Type: Debit Amount: $9.50 | Pass |
| TC-065 | Details | PB-14 | Known transactions in two months | Filter activity by one month and compare with recorded dates. | Two distinct posting months | Only entries in the selected month appear with correct debit or credit amounts. | P1 | November: [['R053', '11-17-2026\tFunds Transfer Sent\t$4.25\t']] | Pass |

## Payments and history

### PB-15 · Transfer

A successful transfer debits the chosen source and credits the chosen destination once for the confirmed amount.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-066 | Transfer | PB-15 | A and B funded | Transfer from A to B once and reconcile both histories. | $10.00 | A loses $10 and B gains $10 in one matching pair of entries. | P1 | Source change -10.0000, other changes 10.0000. New rows [1, 1]. Transfer Complete! $10.00 has been transferred from account #R054 to account #R055. | Pass |
| TC-067 | Transfer | PB-15 | A and B funded | Reverse the source and destination. Submit and reconcile. | B to A, $3.50 | B loses $3.50 and A gains $3.50 exactly once. | P1 | Source change -3.5000, other changes 3.5000. New rows [1, 1]. Transfer Complete! $3.50 has been transferred from account #R056 to account #R057. | Pass |
| TC-068 | Transfer | PB-15 | One cent permitted | Transfer the smallest supported unit and compare balances. | A to B, $0.01 | Exactly one cent moves from A to B. | P1 | Source change -0.0100, other changes 0.0100. New rows [1, 1]. Transfer Complete! $0.01 has been transferred from account #R058 to account #R059. | Pass |
| TC-069 | Transfer | PB-15 | A has at least $20 available | Transfer a value with two fractional digits and reconcile the confirmation. | A to B, $12.34 | The confirmation and both postings preserve $12.34. | P1 | Source change -12.3400, other changes 12.3400. New rows [1, 1]. Transfer Complete! $12.34 has been transferred from account #R060 to account #R061. | Pass |
| TC-070 | Transfer | PB-15 | Full balance transfer permitted | Transfer all available funds and reopen A. | A to B, amount L | A has zero available and B gains L once. | P1 | Source change -415.5000, other changes 415.5000. New rows [1, 1]. Transfer Complete! $415.50 has been transferred from account #R062 to account #R063. | Pass |
| TC-071 | Transfer | PB-15 | A has more than one cent | Transfer one cent below the available limit. Recheck A and B. | A to B, L minus $0.01 | A retains one cent and B receives the requested amount. | P1 | Source change -415.4900, other changes 415.4900. New rows [1, 1]. Transfer Complete! $415.49 has been transferred from account #R064 to account #R065. | Pass |
| TC-072 | Transfer | PB-15 | Three owned accounts | Select the third account as destination. Compare all three balances after submission. | A to C, $2.75 | A loses $2.75, C gains $2.75 and B is unchanged. | P1 | Source change -2.7500, other changes 2.7500, 0.0000. New rows [1, 1, 0]. Transfer Complete! $2.75 has been transferred from account #R066 to account #R067. | Pass |
| TC-073 | Transfer | PB-15 | Two funded accounts | Complete two separate transfers and compare both confirmations and histories. | A to B, $1.10 then $2.20 | Two distinct postings total $3.30 on each side with opposite signs. | P1 | Source change -3.3000, other changes 3.3000. New rows [2, 2]. Transfer Complete! $1.10 has been transferred from account #R068 to account #R069. Transfer Complete! $2.20 has been transferred from account #R068 to accou | Pass |

### PB-16 · Transfer

Invalid amounts and amounts outside confirmed funding limits are rejected without a posting.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-074 | Transfer | PB-16 | Transfer form open | Leave Amount empty and select Transfer. | A to B, blank | Feedback requests an amount and neither account changes. | P1 | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Error! An internal error has occurred and has been logged. | Fail |
| TC-075 | Transfer | PB-16 | Transfer form open | Submit a zero amount and inspect both histories. | A to B, 0.00 | Zero is rejected without creating a transaction. | P1 | Source change 0.0000, other changes 0.0000. New rows [1, 1]. Transfer Complete! $0.00 has been transferred from account #R070 to account #R071. | Fail |
| TC-076 | Transfer | PB-16 | Transfer form open | Enter a negative amount and attempt submission. | A to B, -1.00 | No reverse transfer or balance change occurs and the input is rejected. | P1 | Source change 1.0000, other changes -1.0000. New rows [1, 1]. Transfer Complete! -$1.00 has been transferred from account #R072 to account #R073. | Fail |
| TC-077 | Transfer | PB-16 | Transfer form open | Enter letters in Amount and try to submit. | A to B, abc | The input is prevented or flagged without a posting. | P1 | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Error! An internal error has occurred and has been logged. | Fail |
| TC-078 | Transfer | PB-16 | Transfer form open | Enter an invalid decimal and submit if allowed. | A to B, 1.2.3 | The malformed amount cannot produce a partial or full transfer. | P1 | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Error! An internal error has occurred and has been logged. No transfer posted. Generic error is a usability concern. | Pass |
| TC-079 | Transfer | PB-16 | Two-decimal rejection rule confirmed | Attempt to transfer a fraction of a cent. | A to B, 0.001 | The amount is rejected without a rounded posting. | P1 | Input 0.001. Source change -0.0010, rows added 1. Transfer Complete! $0.00 has been transferred from account #R074 Overview: Error! An internal error has occurred and has been logged. | Fail |
| TC-080 | Transfer | PB-16 | No overdraft allowed | Attempt to exceed the available balance by one cent. | A to B, L plus $0.01 | An insufficient funds message appears and both accounts remain unchanged. | P1 | Source change -415.5100, other changes 415.5100. New rows [1, 1]. Transfer Complete! $415.51 has been transferred from account #R075 to account #R076. | Fail |

### PB-17 · Transfer

Revisiting a completed confirmation does not create a second transfer.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-081 | Transfer | PB-17 | Successful transfer confirmation visible | Refresh once. If asked to resubmit, cancel. Reconcile both histories. | A to B, $1.31 | Refreshing alone leaves exactly one transfer. | P1 | Source change -1.3100, other changes 1.3100. New rows [1, 1]. Transfer Complete! $1.31 has been transferred from account #R077 to account #R078. | Pass |
| TC-082 | Transfer | PB-17 | Successful transfer confirmation visible | Go Back then Forward without submitting again. Count matching postings. | A to B, $1.32 | History navigation adds no second debit or credit. | P1 | Source change -1.3200, other changes 1.3200. New rows [1, 1]. Transfer Complete! $1.32 has been transferred from account #R079 to account #R080. | Pass |
| TC-083 | Transfer | PB-17 | Completed transfer and overview open | Return to the confirmation using Back, then reopen the overview. Compare balances. | A to B, $1.33 | Revisiting the result preserves the original single posting. | P1 | Source change -1.3300, other changes 1.3300. New rows [1, 1]. Transfer Complete! $1.33 has been transferred from account #R081 to account #R082. | Pass |

### PB-18 · Bill pay

A successful payment identifies the intended payee and amount and creates one debit on the selected account.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-084 | Bill pay | PB-18 | A funded | Open Bill Pay. Enter P, select A and send once. Check confirmation and history. | P, A, $15.00 | The confirmation identifies P, A and $15. One matching debit appears. | P1 | Source change -15.0000, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $15.00 from account R083 was successful. | Pass |
| TC-085 | Bill pay | PB-18 | A and B funded | Choose B as the payment source. Send once and compare both accounts. | P, B, $6.40 | Only B is debited $6.40 and the confirmation identifies P. | P1 | Source change -6.4000, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $6.40 from account R084 was successful. | Pass |
| TC-086 | Bill pay | PB-18 | One-cent payment permitted | Submit the smallest permitted payment and review the posting. | P, A, $0.01 | One cent is debited once for P. | P1 | Source change -0.0100, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $0.01 from account R085 was successful. | Pass |
| TC-087 | Bill pay | PB-18 | A funded | Pay a fractional amount. Compare receipt, activity and balance. | P, A, $8.09 | All three views agree on an $8.09 payment to P. | P1 | Source change -8.0900, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $8.09 from account R086 was successful. | Pass |
| TC-088 | Bill pay | PB-18 | Two fictional payees prepared | Pay each separately from A. Match the descriptions and amounts in history. | P $2.01, Q $3.02 | Each payee has one correct payment and A falls by $5.03. | P1 | Pine Utilities 2.01 and Elm Water 3.02 posted separately. Two debits reduced A by 5.03. No change to B. | Pass |
| TC-089 | Bill pay | PB-18 | A funded | Send one bill payment, sign out and sign in again. Find the original debit. | Q, A, $7.20 | One $7.20 debit for Q persists after login. | P1 | Source change -7.2000, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Elm Water in the amount of $7.20 from account R087 was successful. | Pass |

### PB-19 · Bill pay

Incomplete payee information or inconsistent account confirmation prevents payment and identifies the field to correct.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-090 | Bill pay | PB-19 | Bill Pay open | Omit the payee name and submit the remaining valid fields. | P without name, $5 | A name error prevents payment and A is unchanged. | P2 | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Payee name is required. | Pass |
| TC-091 | Bill pay | PB-19 | Bill Pay open | Omit the street address and send. | P without street, $5 | The address is flagged and no debit appears. | P2 | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Address is required. | Pass |
| TC-092 | Bill pay | PB-19 | Bill Pay open | Leave the payee account number empty and submit. | P without account number, $5 | An account number error prevents payment. | P2 | Account number required. No balance or transaction change. | Pass |
| TC-093 | Bill pay | PB-19 | Bill Pay open | Enter different account and verification values and submit. | P, verification 451201, $5 | The mismatch is identified and no payment posts. | P2 | Verification mismatch flagged. No balance or transaction change. | Pass |
| TC-094 | Bill pay | PB-19 | Bill Pay open | Enter letters for both account number fields and send. | P, both values ABC, $5 | The form flags the invalid account and no debit appears. | P2 | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Please enter a valid number. | Pass |

### PB-20 · Bill pay

Rejected amounts leave the balance unchanged. Refreshing a completed payment does not repeat the debit.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-095 | Bill pay | PB-20 | Bill Pay open | Submit a zero payment and check activity. | P, A, $0.00 | Zero is rejected and no entry is created. | P1 | Source change 0.0000, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $0.00 from account R088 was successful. | Fail |
| TC-096 | Bill pay | PB-20 | Bill Pay open | Submit a negative payment and review the balance. | P, A, -$2.00 | The invalid amount cannot create a debit or credit. | P1 | Source change 2.0000, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $-2.00 from account R089 was successful. | Fail |
| TC-097 | Bill pay | PB-20 | Overdraft prohibited | Send a payment one cent over available funds. | P, A, L plus $0.01 | Payment is rejected and the balance stays unchanged. | P1 | Source change -415.5100, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $415.51 from account R090 was successful. | Fail |
| TC-098 | Bill pay | PB-20 | Payment confirmation visible | Refresh without confirming resubmission. Reopen history and count matching debits. | P, A, $4.41 | Exactly one payment remains. | P1 | Source change -4.4100, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $4.41 from account R091 was successful. | Pass |

### PB-21 · Search

Supported reference, date, range and amount searches return matching entries for the selected account.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-099 | Search | PB-21 | Known transaction in A | Open Find Transactions. Choose A and search by the recorded ID. Open the result. | Reference T | The single result matches T’s ID, amount and date. | P1 | Expected IDs ['R092']. Transaction Results Date Transaction Debit (-) Credit (+) 11-17-2026 Funds Transfer Sent $4.25 | Pass |
| TC-100 | Search | PB-21 | A has postings on two dates | Search by the first posting date and inspect every result. | D1 | Only A’s transactions dated D1 appear. | P1 | Expected IDs ['R092']. Transaction Results Date Transaction Debit (-) Credit (+) 11-17-2026 Funds Transfer Sent $4.25 | Pass |
| TC-101 | Search | PB-21 | A has dated postings | Search from D1 to D2 and compare the rows to the recorded history. | D1 through D2 | All matching transactions within the confirmed boundaries appear once. | P1 | Expected IDs ['R093', 'R092', 'R094']. Transaction Results Date Transaction Debit (-) Credit (+) 11-17-2026 Funds Transfer Sent $4.25 12-18-2026 Funds Transfer Sent $100.00 12-18-2026 Funds Transfer Sent $12.34 | Pass |
| TC-102 | Search | PB-21 | Inclusive dates confirmed | Enter the same known date as both range endpoints and search. | D1 to D1 | Results match the single-date search for D1. | P1 | Expected IDs ['R092']. Transaction Results Date Transaction Debit (-) Credit (+) 11-17-2026 Funds Transfer Sent $4.25 | Pass |
| TC-103 | Search | PB-21 | Known debit in A | Search by its exact amount and inspect the returned values. | Amount 12.34 | All entries match the selected amount and include the known debit. | P1 | Expected IDs ['R094']. Transaction Results Date Transaction Debit (-) Credit (+) 12-18-2026 Funds Transfer Sent $12.34 | Pass |
| TC-104 | Search | PB-21 | A and B have different postings | Select B and search for a value present in both accounts. Compare references. | Shared amount $4.25 | Only B’s matching references appear. | P1 | Expected IDs ['R095']. Transaction Results Date Transaction Debit (-) Credit (+) 11-17-2026 Funds Transfer Received $4.25 | Pass |

### PB-22 · Search

Invalid criteria and valid searches with no matches give distinct feedback without stale results.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-105 | Search | PB-22 | Previous successful search | Replace the date with a nonexistent calendar date and search. | February 30 in displayed format | A date validation message appears without stale matches. | P2 | Expected IDs []. Transaction Results Date Transaction Debit (-) Credit (+) | Fail |
| TC-106 | Search | PB-22 | Previous successful search | Run a date range with the end before the start. | D2 to D1 | The invalid range is identified and previous results are cleared. | P2 | Expected IDs []. Transaction Results Date Transaction Debit (-) Credit (+) | Fail |
| TC-107 | Search | PB-22 | Previous successful search | Enter letters in the amount search and submit. | abc | The invalid amount is flagged and previous matches are absent. | P2 | Invalid amount message appeared with no previous matches. | Pass |
| TC-108 | Search | PB-22 | Known date without postings | Run a successful search, then search for the empty date. | D0 | A valid empty result appears without an input error or previous rows. | P2 | Expected IDs []. Transaction Results Date Transaction Debit (-) Credit (+) | Pass |

## Customer services

### PB-23 · Contact updates

Saved changes persist after a new login without changing unrelated fields.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-109 | Contact updates | PB-23 | F signed in | Open Update Contact Info. Change the street, save, sign out and back in. Reopen the form. | 72 Cedar Lane | Only the new street replaces the previous value. | P2 | Profile Updated Your updated address and phone number have been added to the system. After re-login: {'address.street': '72 Cedar Lane'}. Other fields unchanged: True | Pass |
| TC-110 | Contact updates | PB-23 | F signed in | Replace the phone number, save and reopen after login. | 202-555-0147 | The saved phone digits persist and address fields remain unchanged. | P2 | Profile Updated Your updated address and phone number have been added to the system. After re-login: {'phoneNumber': '202-555-0147'}. Other fields unchanged: True | Pass |
| TC-111 | Contact updates | PB-23 | F signed in | Change city, state and ZIP together. Save and verify after login. | Boston, MA 02108 | All three values persist including the leading zero. Name and phone are unchanged. | P2 | Profile Updated Your updated address and phone number have been added to the system. After re-login: {'address.city': 'Boston', 'address.state': 'MA', 'address.zipCode': '02108'}. Other fields unchanged: True | Pass |
| TC-112 | Contact updates | PB-23 | F signed in | Edit the last name, save and sign in again. Compare profile fields. | Rivera | The new last name persists and other fields retain their values. | P2 | Profile Updated Your updated address and phone number have been added to the system. After re-login: {'lastName': 'Rivera'}. Other fields unchanged: True | Pass |

### PB-24 · Contact updates

Rejected edits identify invalid fields and preserve the last saved profile.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-113 | Contact updates | PB-24 | Saved profile recorded | Clear First Name, select Update and reopen the profile. | Empty first name | The first name error appears and the saved name is retained. | P2 | Update Profile First Name: First name is required. Last Name: Address: City: State: Zip Code: Phone #: After re-login: {'firstName': 'Avery'}. Other fields unchanged: True | Pass |
| TC-114 | Contact updates | PB-24 | Saved profile recorded | Clear the street, save and revisit the profile. | Empty address | The street is flagged and the prior address persists. | P2 | Update Profile First Name: Last Name: Address: Address is required. City: State: Zip Code: Phone #: After re-login: {'address.street': '10 Pine St'}. Other fields unchanged: True | Pass |
| TC-115 | Contact updates | PB-24 | Saved profile recorded | Clear City while changing the street. Submit and reopen. | Blank city, 15 Oak Way | City is flagged and neither field is partially saved. | P2 | Update Profile First Name: Last Name: Address: City: City is required. State: Zip Code: Phone #: After re-login: {'address.city': 'Portland', 'address.street': '10 Pine St'}. Other fields unchanged: True | Pass |
| TC-116 | Contact updates | PB-24 | Saved profile recorded | Clear the ZIP, attempt to save and reopen after login. | Blank ZIP | The ZIP is flagged and the saved postal code is unchanged. | P2 | Update Profile First Name: Last Name: Address: City: State: Zip Code: Zip Code is required. Phone #: After re-login: {'address.zipCode': '97205'}. Other fields unchanged: True | Pass |

### PB-25 · Loans

The displayed decision agrees with the confirmed lending rule and resulting account changes. A denial creates no loan account.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-117 | Loans | PB-25 | Confirmed approval fixture | Open Request Loan. Enter the qualifying values, select A and apply. Inspect the decision and overview. | Approved set H | The decision is Approved and exactly one matching loan account appears. | P1 | Principal 100, down 30. Approved Congratulations, your loan has been approved. Your new account number: R096. Source change -30.00, new IDs [R096] | Pass |
| TC-118 | Loans | PB-25 | Confirmed denial fixture | Apply using the ineligible combination. Compare account lists and A before and after. | Denied set J | The decision is Denied, no loan opens and A is unchanged. | P1 | Principal 100, down 10. Denied We cannot grant a loan in that amount with the given down payment.. Source change 0.00, new IDs [] | Pass |
| TC-119 | Loans | PB-25 | Inclusive minimum down payment confirmed | Request the fixed principal at the qualifying threshold and compare the decision and new account. | Principal K, down payment N | The eligible application is approved once and its loan ID opens the correct details. | P1 | Principal 100, down 20. Approved Congratulations, your loan has been approved. Your new account number: R097. Source change -20.00, new IDs [R097] | Pass |
| TC-120 | Loans | PB-25 | Minimum down payment confirmed | Apply one cent below the minimum with all other eligibility conditions met. | K, N minus $0.01 | The request is denied or blocked under the confirmed rule with no new loan or debit. | P1 | Principal 100, down 19.99. Approved Congratulations, your loan has been approved. Your new account number: R098. Source change -19.99, new IDs [R098] | Fail |
| TC-121 | Loans | PB-25 | Qualifying amount above threshold | Use B as the source and apply one cent above the minimum. Inspect both funding accounts. | K, N plus $0.01, B | The eligible loan opens once. Any required down payment comes only from B. | P1 | Principal 100, down 20.01. Approved Congratulations, your loan has been approved. Your new account number: R099. Source change -20.01, new IDs [R099] | Pass |
| TC-122 | Loans | PB-25 | Approved decision with reference | Record the new ID. Sign out, sign in and reopen the loan from overview. | H and recorded loan ID | One loan persists with the confirmed ID and agreed principal under the documented funding rule. | P1 | Principal 100, down 30. Approved Congratulations, your loan has been approved. Your new account number: R100. Source change -30.00, new IDs [R100] | Pass |

### PB-26 · Loans

Missing or invalid amounts and down payments cannot create a loan or debit the funding account.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-123 | Loans | PB-26 | Loan form open | Leave the principal blank, enter a valid down payment and apply. | Blank principal, N | A required amount error prevents a loan and funding debit. | P1 | Principal blank, down 20. Error! An internal error has occurred and has been logged.. Source change 0.00, new IDs [] | Fail |
| TC-124 | Loans | PB-26 | Loan form open | Enter zero principal and submit. | Principal 0, down payment 0 | The invalid principal is rejected and account balances remain unchanged. | P1 | Principal 0, down 0. Error! An internal error has occurred and has been logged.. Source change 0.00, new IDs [] | Fail |
| TC-125 | Loans | PB-26 | Loan form open | Submit a negative down payment for a valid principal. | K, -1.00 | No loan or credit is created and the invalid value is identified. | P1 | Principal 100, down -1.00. Denied We cannot grant a loan in that amount with the given down payment.. Source change 0.00, new IDs [] | Pass |
| TC-126 | Loans | PB-26 | Loan form open | Enter letters in the principal field and attempt submission. | Principal abc, N | The form prevents or reports invalid numeric input without changing account data. | P1 | Principal abc, down 20. Error! An internal error has occurred and has been logged.. Source change 0.00, new IDs [] | Fail |

### PB-27 · Customer care

The contact form presents usable name, email, phone and message fields that can be reached by keyboard.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-127 | Customer care | PB-27 | Home open | Select Contact Us. Tab to Name, enter a fictional full name and move onward. | Avery River | The Name field is labelled, reachable and retains the entered text. | P3 | name to email. Input retained: True | Pass |
| TC-128 | Customer care | PB-27 | Customer care open | Move from Name to Email by keyboard and enter the address. Tab onward. | avery@example.test | Email is reachable and the address remains legible. | P3 | email to phone. Input retained: True | Pass |
| TC-129 | Customer care | PB-27 | Customer care open | Tab from Email to Phone and enter a fictional number. Move to Message. | 202-555-0136 | Phone retains the digits and focus advances to Message. | P3 | phone to message. Input retained: True | Pass |
| TC-130 | Customer care | PB-27 | Customer care open | Type two lines in Message. Tab to the send control and return with Shift+Tab. Leave without sending. | Line one then line two | The message retains its line break and focus returns without submission. | P3 | message to submit. Input retained: True. Shift+Tab to message | Pass |

## Interface and compatibility

### PB-28 · UI and navigation

Internal links reach their named pages. Labels, focus indicators and validation messages remain readable at the recorded zoom.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-131 | UI and navigation | PB-28 | Signed-out homepage | Open About Us, then Home. Compare each heading with the link selected. | About Us and Home | The demo description opens and Home returns to the customer login page. | P2 | ParaSoft Demo Website ParaBank is a demo site then Customer Login | Pass |
| TC-132 | UI and navigation | PB-28 | Site Map open and F signed in | Follow Accounts Overview and then Find Transactions. Read each page heading. | Two service links | Each link reaches its named page in the active session. | P2 | Followed the links to Accounts Overview and Find Transactions. Both headings matched. | Pass |
| TC-133 | UI and navigation | PB-28 | Login panel visible | Use Tab and Shift+Tab through username, password and login controls. | Keyboard only, 100% zoom | Focus is visible, follows a logical order and can move backwards. | P2 | [['username', 'auto'], ['password', 'auto'], ['submit', 'auto'], ['password', 'auto'], ['username', 'auto']] | Pass |
| TC-134 | UI and navigation | PB-28 | Registration open | Increase zoom to 200%, submit empty fields and inspect labels and errors. Restore zoom. | Desktop viewport at 200% | Required messages remain readable and do not overlap controls. | P2 | 200% CSS zoom. 10 messages, 0 control overlaps. | Pass |
| TC-135 | UI and navigation | PB-28 | A has a known posting | Open account activity at 100% and 150% zoom. Compare column headings and amounts. | A, reference T | Dates and amounts remain associated with the correct columns and no digits are clipped. | P2 | 100% and 150% CSS zoom. Rows 2, clipped cells 0. Date Transaction Debit (-) Credit (+) 12-18-2026 Funds Transfer Sent $100.00 12-18-2026 Funds Transfer Sent $4.25 | Pass |

### PB-29 · Cross-browser

Login, overview, transfer, bill pay and logout give equivalent outcomes in Chrome and Firefox. Each comparison requires both browsers.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-136 | Cross-browser | PB-29 | Both browsers available and F signed out | Sign in separately in Chrome and Firefox using equivalent sessions. Compare greetings and navigation. | F in each browser | Both browsers open the same customer overview with usable controls. | P2 | Same customer and menu in Chromium and Firefox: True | Pass |
| TC-137 | Cross-browser | PB-29 | Both browsers signed in to F | Refresh Accounts Overview in each browser before any posting. Compare IDs, balances and totals. | Same account state | Rows, amounts and total agree and each account link works. | P2 | Overview match True, account link checks [True, True, True, True] | Pass |
| TC-138 | Cross-browser | PB-29 | Matched funded profiles in both browsers | Send one transfer per browser using separate profiles. Compare confirmation and balance changes. | Equivalent A to B, $2.45 each | Each browser shows one successful transfer and equal opposite balance changes. | P2 | Chromium 2.45 / 2.45, Firefox 2.45 / 2.45 | Pass |
| TC-139 | Cross-browser | PB-29 | Matched funded profiles in both browsers | Make one payment per browser. Compare the confirmation and debit in each profile. | P, $3.15 each | Both browsers identify P and post one $3.15 debit per profile. | P2 | Chromium 3.15 debit for Pine Utilities, Firefox 3.15 debit for Pine Utilities | Pass |
| TC-140 | Cross-browser | PB-29 | Independent active sessions | Log out in each browser. Go Back and refresh the overview separately. | F in Chrome, G in Firefox | Both browsers return to signed-out behavior and prevent further protected actions. | P2 | Both browsers returned to signed-out state without account controls. Both showed a generic error after Back and refresh. | Pass |

## Manual REST checks

### PB-30 · Account data

A documented account read returns the expected status and format. Account ID and balance match the same customer’s overview.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-141 | Account data | PB-30 | Documented account read available | Note A’s UI values. Submit the account GET with A’s ID and compare the returned fields. | A ID, JSON | The documented success status and JSON type are returned. ID and balance match A. | P1 | HTTP 200 application/json UI 398.91 / API 398.91 CHECKING | Pass |
| TC-142 | Account data | PB-30 | Savings account B recorded | Submit the account GET for B. Compare account type, number and balance with Details. | B ID, JSON | The success response identifies B as savings and preserves the cents shown in the UI. | P1 | HTTP 200 application/json UI 116.59 / API 116.59 SAVINGS | Pass |
| TC-143 | Account data | PB-30 | Customer account list operation available | Record every overview ID. Submit the customer accounts GET and compare the list and sum. | F customer ID | The documented success response lists each owned account once and matches the displayed total. | P1 | HTTP 200 application/json UI accounts [R101, R102] API IDs [R101, R102] UI total 515.50 | Pass |
| TC-144 | Account data | PB-30 | A freshly debited and UI refreshed | Read A after the posting. Compare the new balance against the baseline and refreshed overview. | A ID, known debit $5.05 | The returned balance equals the baseline less $5.05 and matches the overview. | P1 | HTTP 200 application/json UI 393.86 / API 393.86 CHECKING | Pass |

### PB-31 · Transactions

Returned transaction references, dates and amounts match the recorded UI postings for the same account.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-145 | Transactions | PB-31 | Transaction detail operation available | Open T in the UI. Submit the transaction GET and compare the returned record. | T ID | The successful response matches the ID, account, amount and posting date under the documented time zone. | P1 | HTTP 200 application/json Transaction Details Transaction ID: R092 Date: 11-17-2026 Description: Funds Transfer Sent Type: Debit Amount: $4.25 API date 11-17-2026 | Pass |
| TC-146 | Transactions | PB-31 | Transfer posted to both accounts | Read each account’s transaction list separately. Match the two UI references. | A and B IDs, known transfer | One outgoing and one incoming entry match their respective UI references and amount. | P1 | UI to API $4.25 pair R101 HTTP 200 ['R092'], R102 HTTP 200 ['R095'] | Pass |
| TC-147 | Transactions | PB-31 | Date filter documented | Search A by date in the UI. Request transactions for the same date and compare the ID sets. | A ID and D1 in required format | The response contains the same dated references and amounts as the UI. | P1 | HTTP 200 application/json UI [['R092', '11-17-2026\tFunds Transfer Sent\t$4.25\t']] API [(R092, 4.25)] | Pass |
| TC-148 | Transactions | PB-31 | Amount filter documented | Find A’s exact amount matches in the UI. Submit the corresponding filtered GET and compare results. | A ID and 12.34 | All returned amounts and references match the UI search without extra records. | P1 | HTTP 200 application/json UI [['R094', '12-18-2026\tFunds Transfer Sent\t$12.34\t']] API [(R094, 12.34)] | Pass |

### PB-32 · API validation

Unsupported filter values on a project-owned account return the documented error or empty response without changing data.

| ID | Module | Requirement | Preconditions | Steps | Data | Expected | Priority | Actual | Status |
|---|---|---|---|---|---|---|---|---|---|
| TC-149 | API validation | PB-32 | Date filter error contract confirmed | Record A’s balance. Submit the documented date filter with an impossible date. Reopen A. | A ID and February 30 | The documented invalid-date response appears, with no unrelated records or change to A. | P2 | HTTP 200 with an empty list for February 30. No ledger change. PB-32 permits an empty response. | Pass |
| TC-150 | API validation | PB-32 | Amount filter error contract confirmed | Record A’s history. Attempt a nonnumeric amount in the documented request form. Check whether a request was sent and compare history. | A ID and abc | A submitted request returns the documented invalid-amount outcome without changing history. If blocked locally, document the browser limitation separately. | P2 | HTTP 404 for invalid filter. Ledger unchanged: True. | Pass |
