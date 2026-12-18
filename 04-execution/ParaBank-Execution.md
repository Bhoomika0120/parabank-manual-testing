# Run 02 · ParaBank execution record

18 December 2026 · 150 executed · 133 passed · 17 failed

[Original procedures and current outcomes](../03-test-cases/ParaBank-Test-Cases.md) · [Failure analysis](../05-bug-reports/Defect-Register.md) · [Summary](../07-summary-report/Run-02-Summary.md)

## Environment and method

- Isolated ParaBank 6.0.0-SNAPSHOT web application from the Parasoft ParaBank container image. Application layer SHA-256 `3b31a42cf3d164b9cfb68e8b1a7dc0898225ea1520a247bab5aac3d033a33944`. Tomcat 11.0.15, Java 21, HSQLDB and JDBC on Linux. These results do not certify the shared public demo.
- Manual case designs executed with a Playwright browser harness, HTTP requests and SQL verification. Chromium headless 158.0.8127.0 stood in for branded Chrome. Firefox 153.0 supplied the second browser for TC-136–140. TC-134 and TC-135 used CSS layout zoom at 200% and 150% in a 1360 × 850 viewport. Native browser zoom and branded Chrome remain outside this run.
- Fictional test customers only. Initial balance 515.50, opening deposit 100.00. The local database supplied precise starting balances and a prior posting date of 17 November 2026. The second date was 18 December 2026. For recovery, distinct synthetic identity values removed duplicate fixture ambiguity.
- The project expects positive whole-cent amounts and no overdrafts. Local loan processing used the Down Payment option set to 20%. For a principal of 100, the expected minimum was 20.00. Threshold checks used 19.99, 20.00 and 20.01.
- A generic internal error fails a check for specific validation feedback. TC-078 checks posting prevention only. The malformed amount did not post, although the error message needs improvement. TC-124 returned an internal error instead of a controlled rejection. TC-149 uses the PB-32 rule accepting an empty response. The HTTP 200 with an empty list satisfies that rule, although the initial status-only check expected a 4xx response.
- Each ID has one reviewed outcome. Setup failures and retries are excluded from the denominator. [Earlier public run](https://github.com/Bhoomika0120/parabank-manual-testing/tree/c06d2aceb431b1aad3d847ebf2d7616cf610afb2) remains available separately. The older JPEG screenshots in 06-evidence belong to that run.

## Observed results

Synthetic record IDs are replaced with stable aliases. Only text observations from Run 02 are published.

| Case | Requirement | Priority | Result | Observation |
|---|---|---|---|---|
| TC-001 | PB-01 | P1 | Pass | Welcome and account services shown. Initial account R001. |
| TC-002 | PB-01 | P1 | Pass | Welcome and account services shown. Initial account R002. Matched after sign-in. |
| TC-003 | PB-01 | P1 | Pass | Saved address: 42 Elm Ave, Salem, OR, 97301 |
| TC-004 | PB-01 | P1 | Pass | Saved address: 10 Pine St, Boston, MA, 02108 |
| TC-005 | PB-01 | P1 | Pass | Welcome and account services shown. Initial account R003. |
| TC-006 | PB-02 | P2 | Pass | First name is required. |
| TC-007 | PB-02 | P2 | Pass | Last name is required. |
| TC-008 | PB-02 | P2 | Pass | Address is required. |
| TC-009 | PB-02 | P2 | Pass | City is required. |
| TC-010 | PB-02 | P2 | Pass | State is required. |
| TC-011 | PB-02 | P2 | Pass | Zip Code is required. |
| TC-012 | PB-02 | P2 | Pass | Social Security Number is required. |
| TC-013 | PB-02 | P2 | Pass | Username is required. |
| TC-014 | PB-02 | P2 | Pass | Passwords did not match. |
| TC-015 | PB-02 | P2 | Pass | This username already exists. |
| TC-016 | PB-03 | P1 | Pass | Avery River, accounts [R004] |
| TC-017 | PB-03 | P1 | Pass | Avery River, accounts [R005] |
| TC-018 | PB-03 | P1 | Pass | Avery River, accounts [R006] City Portland |
| TC-019 | PB-03 | P1 | Pass | F [R007], G [R008] after sign-out and account switch. |
| TC-020 | PB-04 | P1 | Pass | Entered value in field of type password |
| TC-021 | PB-04 | P1 | Pass | Please enter a username and password. |
| TC-022 | PB-04 | P1 | Pass | Please enter a username and password. |
| TC-023 | PB-04 | P1 | Pass | Please enter a username and password. |
| TC-024 | PB-04 | P1 | Pass | The username and password could not be verified. |
| TC-025 | PB-04 | P1 | Pass | The username and password could not be verified. |
| TC-026 | PB-04 | P1 | Pass | The username and password could not be verified. |
| TC-027 | PB-04 | P1 | Pass | The username and password could not be verified. |
| TC-028 | PB-05 | P1 | Pass | Correct fictional profile identified. Recovery values withheld. |
| TC-029 | PB-05 | P1 | Pass | Correct fictional profile identified. Recovery values withheld. |
| TC-030 | PB-05 | P1 | Pass | Correct fictional profile identified. Recovery values withheld. |
| TC-031 | PB-06 | P1 | Pass | First name is required. Last name is required. Address is required. City is required. State is required. Zip Code is required. Social Security Number is required. |
| TC-032 | PB-06 | P1 | Pass | Last name is required. |
| TC-033 | PB-06 | P1 | Pass | The customer information provided could not be found. |
| TC-034 | PB-06 | P1 | Fail | Recovery outcome differed from the expected result. Sensitive details withheld for private review. |
| TC-035 | PB-07 | P1 | Pass | Login panel visible, no account controls. |
| TC-036 | PB-07 | P1 | Pass | Login panel visible, no account controls. |
| TC-037 | PB-08 | P1 | Pass | Login panel visible, no account controls. |
| TC-038 | PB-08 | P1 | Pass | After Back and refresh the previous account ID and active account menu were absent. |
| TC-039 | PB-08 | P1 | Pass | Login panel visible, no account controls. |
| TC-040 | PB-08 | P1 | Pass | Login panel visible, no account controls. |
| TC-041 | PB-09 | P1 | Pass | Before {R009: '515.50'} after {R009: '415.50', R010: '100.00'} CHECKING |
| TC-042 | PB-09 | P1 | Pass | Before {R011: '515.50'} after {R011: '415.50', R012: '100.00'} SAVINGS |
| TC-043 | PB-09 | P1 | Pass | Before {R013: '415.50', R014: '100.00'} after {R013: '415.50', R014: '0.00', R015: '100.00'} CHECKING |
| TC-044 | PB-09 | P1 | Pass | Before {R016: '415.50', R017: '100.00'} after {R016: '315.50', R017: '100.00', R018: '100.00'} SAVINGS |
| TC-045 | PB-09 | P1 | Pass | Before {R019: '515.50'} after {R019: '415.50', R020: '100.00'} CHECKING |
| TC-046 | PB-10 | P1 | Pass | Before {R021: '515.50'} after {R021: '415.50', R022: '100.00'} CHECKING |
| TC-047 | PB-10 | P1 | Pass | Before {R023: '100.00'} after {R023: '0.00', R024: '100.00'} SAVINGS |
| TC-048 | PB-10 | P1 | Fail | Before {R025: '99.99'} after {R025: '-0.01', R026: '100.00'} CHECKING |
| TC-049 | PB-10 | P1 | Pass | Before {R027: '100.01'} after {R027: '0.01', R028: '100.00'} SAVINGS |
| TC-050 | PB-10 | P1 | Pass | Before {R029: '415.50', R030: '100.00'} after {R029: '415.50', R030: '0.00', R031: '100.00'} SAVINGS |
| TC-051 | PB-11 | P1 | Pass | Rows {R032: '515.50'} total $515.50 |
| TC-052 | PB-11 | P1 | Pass | Rows {R033: '315.50', R034: '100.00', R035: '100.00'} total $515.50 |
| TC-053 | PB-11 | P1 | Pass | Account Details Account Number: R036 Account Type: SAVINGS Balance: $100.00 Available: $100.00 |
| TC-054 | PB-11 | P1 | Pass | Rows {R037: '315.50', R038: '100.00', R039: '100.00'} total $515.50 |
| TC-055 | PB-12 | P1 | Pass | Rows {R040: '515.50'} total $515.50 |
| TC-056 | PB-12 | P1 | Pass | Rows {R041: '12.35', R042: '7.66'} total $20.01 |
| TC-057 | PB-12 | P1 | Pass | Rows {R043: '0.00', R044: '100.00'} total $100.00 |
| TC-058 | PB-12 | P1 | Pass | Rows {R045: '413.30', R046: '102.20'} total $515.50 |
| TC-059 | PB-13 | P1 | Pass | Account Details Account Number: R047 Account Type: CHECKING Balance: $515.50 Available: $515.50 |
| TC-060 | PB-13 | P1 | Pass | Account Details Account Number: R048 Account Type: SAVINGS Balance: $100.00 Available: $100.00 |
| TC-061 | PB-13 | P1 | Pass | Account Details Account Number: R049 Account Type: CHECKING Balance: $410.50 Available: $410.50 |
| TC-062 | PB-14 | P1 | Pass | [['R050', '12-18-2026\tFunds Transfer Sent\t$4.25\t']] |
| TC-063 | PB-14 | P1 | Pass | [['R051', '12-18-2026\tFunds Transfer Received\t\t$4.25']] |
| TC-064 | PB-14 | P1 | Pass | Transaction Details Transaction ID: R052 Date: 12-18-2026 Description: Bill Payment to Pine Utilities Type: Debit Amount: $9.50 |
| TC-065 | PB-14 | P1 | Pass | November: [['R053', '11-17-2026\tFunds Transfer Sent\t$4.25\t']] |
| TC-066 | PB-15 | P1 | Pass | Source change -10.0000, other changes 10.0000. New rows [1, 1]. Transfer Complete! $10.00 has been transferred from account #R054 to account #R055. |
| TC-067 | PB-15 | P1 | Pass | Source change -3.5000, other changes 3.5000. New rows [1, 1]. Transfer Complete! $3.50 has been transferred from account #R056 to account #R057. |
| TC-068 | PB-15 | P1 | Pass | Source change -0.0100, other changes 0.0100. New rows [1, 1]. Transfer Complete! $0.01 has been transferred from account #R058 to account #R059. |
| TC-069 | PB-15 | P1 | Pass | Source change -12.3400, other changes 12.3400. New rows [1, 1]. Transfer Complete! $12.34 has been transferred from account #R060 to account #R061. |
| TC-070 | PB-15 | P1 | Pass | Source change -415.5000, other changes 415.5000. New rows [1, 1]. Transfer Complete! $415.50 has been transferred from account #R062 to account #R063. |
| TC-071 | PB-15 | P1 | Pass | Source change -415.4900, other changes 415.4900. New rows [1, 1]. Transfer Complete! $415.49 has been transferred from account #R064 to account #R065. |
| TC-072 | PB-15 | P1 | Pass | Source change -2.7500, other changes 2.7500, 0.0000. New rows [1, 1, 0]. Transfer Complete! $2.75 has been transferred from account #R066 to account #R067. |
| TC-073 | PB-15 | P1 | Pass | Source change -3.3000, other changes 3.3000. New rows [2, 2]. Transfer Complete! $1.10 has been transferred from account #R068 to account #R069. Transfer Complete! $2.20 has been transferred from account #R068 to accou |
| TC-074 | PB-16 | P1 | Fail | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Error! An internal error has occurred and has been logged. |
| TC-075 | PB-16 | P1 | Fail | Source change 0.0000, other changes 0.0000. New rows [1, 1]. Transfer Complete! $0.00 has been transferred from account #R070 to account #R071. |
| TC-076 | PB-16 | P1 | Fail | Source change 1.0000, other changes -1.0000. New rows [1, 1]. Transfer Complete! -$1.00 has been transferred from account #R072 to account #R073. |
| TC-077 | PB-16 | P1 | Fail | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Error! An internal error has occurred and has been logged. |
| TC-078 | PB-16 | P1 | Pass | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Error! An internal error has occurred and has been logged. No transfer posted. Generic error is a usability concern. |
| TC-079 | PB-16 | P1 | Fail | Input 0.001. Source change -0.0010, rows added 1. Transfer Complete! $0.00 has been transferred from account #R074 Overview: Error! An internal error has occurred and has been logged. |
| TC-080 | PB-16 | P1 | Fail | Source change -415.5100, other changes 415.5100. New rows [1, 1]. Transfer Complete! $415.51 has been transferred from account #R075 to account #R076. |
| TC-081 | PB-17 | P1 | Pass | Source change -1.3100, other changes 1.3100. New rows [1, 1]. Transfer Complete! $1.31 has been transferred from account #R077 to account #R078. |
| TC-082 | PB-17 | P1 | Pass | Source change -1.3200, other changes 1.3200. New rows [1, 1]. Transfer Complete! $1.32 has been transferred from account #R079 to account #R080. |
| TC-083 | PB-17 | P1 | Pass | Source change -1.3300, other changes 1.3300. New rows [1, 1]. Transfer Complete! $1.33 has been transferred from account #R081 to account #R082. |
| TC-084 | PB-18 | P1 | Pass | Source change -15.0000, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $15.00 from account R083 was successful. |
| TC-085 | PB-18 | P1 | Pass | Source change -6.4000, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $6.40 from account R084 was successful. |
| TC-086 | PB-18 | P1 | Pass | Source change -0.0100, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $0.01 from account R085 was successful. |
| TC-087 | PB-18 | P1 | Pass | Source change -8.0900, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $8.09 from account R086 was successful. |
| TC-088 | PB-18 | P1 | Pass | Pine Utilities 2.01 and Elm Water 3.02 posted separately. Two debits reduced A by 5.03. No change to B. |
| TC-089 | PB-18 | P1 | Pass | Source change -7.2000, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Elm Water in the amount of $7.20 from account R087 was successful. |
| TC-090 | PB-19 | P2 | Pass | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Payee name is required. |
| TC-091 | PB-19 | P2 | Pass | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Address is required. |
| TC-092 | PB-19 | P2 | Pass | Account number required. No balance or transaction change. |
| TC-093 | PB-19 | P2 | Pass | Verification mismatch flagged. No balance or transaction change. |
| TC-094 | PB-19 | P2 | Pass | Source change 0.0000, other changes 0.0000. New rows [0, 0]. Please enter a valid number. |
| TC-095 | PB-20 | P1 | Fail | Source change 0.0000, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $0.00 from account R088 was successful. |
| TC-096 | PB-20 | P1 | Fail | Source change 2.0000, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $-2.00 from account R089 was successful. |
| TC-097 | PB-20 | P1 | Fail | Source change -415.5100, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $415.51 from account R090 was successful. |
| TC-098 | PB-20 | P1 | Pass | Source change -4.4100, other changes 0.0000. New rows [1, 0]. Bill Payment Complete Bill Payment to Pine Utilities in the amount of $4.41 from account R091 was successful. |
| TC-099 | PB-21 | P1 | Pass | Expected IDs ['R092']. Transaction Results Date Transaction Debit (-) Credit (+) 11-17-2026 Funds Transfer Sent $4.25 |
| TC-100 | PB-21 | P1 | Pass | Expected IDs ['R092']. Transaction Results Date Transaction Debit (-) Credit (+) 11-17-2026 Funds Transfer Sent $4.25 |
| TC-101 | PB-21 | P1 | Pass | Expected IDs ['R093', 'R092', 'R094']. Transaction Results Date Transaction Debit (-) Credit (+) 11-17-2026 Funds Transfer Sent $4.25 12-18-2026 Funds Transfer Sent $100.00 12-18-2026 Funds Transfer Sent $12.34 |
| TC-102 | PB-21 | P1 | Pass | Expected IDs ['R092']. Transaction Results Date Transaction Debit (-) Credit (+) 11-17-2026 Funds Transfer Sent $4.25 |
| TC-103 | PB-21 | P1 | Pass | Expected IDs ['R094']. Transaction Results Date Transaction Debit (-) Credit (+) 12-18-2026 Funds Transfer Sent $12.34 |
| TC-104 | PB-21 | P1 | Pass | Expected IDs ['R095']. Transaction Results Date Transaction Debit (-) Credit (+) 11-17-2026 Funds Transfer Received $4.25 |
| TC-105 | PB-22 | P2 | Fail | Expected IDs []. Transaction Results Date Transaction Debit (-) Credit (+) |
| TC-106 | PB-22 | P2 | Fail | Expected IDs []. Transaction Results Date Transaction Debit (-) Credit (+) |
| TC-107 | PB-22 | P2 | Pass | Invalid amount message appeared with no previous matches. |
| TC-108 | PB-22 | P2 | Pass | Expected IDs []. Transaction Results Date Transaction Debit (-) Credit (+) |
| TC-109 | PB-23 | P2 | Pass | Profile Updated Your updated address and phone number have been added to the system. After re-login: {'address.street': '72 Cedar Lane'}. Other fields unchanged: True |
| TC-110 | PB-23 | P2 | Pass | Profile Updated Your updated address and phone number have been added to the system. After re-login: {'phoneNumber': '202-555-0147'}. Other fields unchanged: True |
| TC-111 | PB-23 | P2 | Pass | Profile Updated Your updated address and phone number have been added to the system. After re-login: {'address.city': 'Boston', 'address.state': 'MA', 'address.zipCode': '02108'}. Other fields unchanged: True |
| TC-112 | PB-23 | P2 | Pass | Profile Updated Your updated address and phone number have been added to the system. After re-login: {'lastName': 'Rivera'}. Other fields unchanged: True |
| TC-113 | PB-24 | P2 | Pass | Update Profile First Name: First name is required. Last Name: Address: City: State: Zip Code: Phone #: After re-login: {'firstName': 'Avery'}. Other fields unchanged: True |
| TC-114 | PB-24 | P2 | Pass | Update Profile First Name: Last Name: Address: Address is required. City: State: Zip Code: Phone #: After re-login: {'address.street': '10 Pine St'}. Other fields unchanged: True |
| TC-115 | PB-24 | P2 | Pass | Update Profile First Name: Last Name: Address: City: City is required. State: Zip Code: Phone #: After re-login: {'address.city': 'Portland', 'address.street': '10 Pine St'}. Other fields unchanged: True |
| TC-116 | PB-24 | P2 | Pass | Update Profile First Name: Last Name: Address: City: State: Zip Code: Zip Code is required. Phone #: After re-login: {'address.zipCode': '97205'}. Other fields unchanged: True |
| TC-117 | PB-25 | P1 | Pass | Principal 100, down 30. Approved Congratulations, your loan has been approved. Your new account number: R096. Source change -30.00, new IDs [R096] |
| TC-118 | PB-25 | P1 | Pass | Principal 100, down 10. Denied We cannot grant a loan in that amount with the given down payment.. Source change 0.00, new IDs [] |
| TC-119 | PB-25 | P1 | Pass | Principal 100, down 20. Approved Congratulations, your loan has been approved. Your new account number: R097. Source change -20.00, new IDs [R097] |
| TC-120 | PB-25 | P1 | Fail | Principal 100, down 19.99. Approved Congratulations, your loan has been approved. Your new account number: R098. Source change -19.99, new IDs [R098] |
| TC-121 | PB-25 | P1 | Pass | Principal 100, down 20.01. Approved Congratulations, your loan has been approved. Your new account number: R099. Source change -20.01, new IDs [R099] |
| TC-122 | PB-25 | P1 | Pass | Principal 100, down 30. Approved Congratulations, your loan has been approved. Your new account number: R100. Source change -30.00, new IDs [R100] |
| TC-123 | PB-26 | P1 | Fail | Principal blank, down 20. Error! An internal error has occurred and has been logged.. Source change 0.00, new IDs [] |
| TC-124 | PB-26 | P1 | Fail | Principal 0, down 0. Error! An internal error has occurred and has been logged.. Source change 0.00, new IDs [] |
| TC-125 | PB-26 | P1 | Pass | Principal 100, down -1.00. Denied We cannot grant a loan in that amount with the given down payment.. Source change 0.00, new IDs [] |
| TC-126 | PB-26 | P1 | Fail | Principal abc, down 20. Error! An internal error has occurred and has been logged.. Source change 0.00, new IDs [] |
| TC-127 | PB-27 | P3 | Pass | name to email. Input retained: True |
| TC-128 | PB-27 | P3 | Pass | email to phone. Input retained: True |
| TC-129 | PB-27 | P3 | Pass | phone to message. Input retained: True |
| TC-130 | PB-27 | P3 | Pass | message to submit. Input retained: True. Shift+Tab to message |
| TC-131 | PB-28 | P2 | Pass | ParaSoft Demo Website ParaBank is a demo site then Customer Login |
| TC-132 | PB-28 | P2 | Pass | Followed the links to Accounts Overview and Find Transactions. Both headings matched. |
| TC-133 | PB-28 | P2 | Pass | [['username', 'auto'], ['password', 'auto'], ['submit', 'auto'], ['password', 'auto'], ['username', 'auto']] |
| TC-134 | PB-28 | P2 | Pass | 200% CSS zoom. 10 messages, 0 control overlaps. |
| TC-135 | PB-28 | P2 | Pass | 100% and 150% CSS zoom. Rows 2, clipped cells 0. Date Transaction Debit (-) Credit (+) 12-18-2026 Funds Transfer Sent $100.00 12-18-2026 Funds Transfer Sent $4.25 |
| TC-136 | PB-29 | P2 | Pass | Same customer and menu in Chromium and Firefox: True |
| TC-137 | PB-29 | P2 | Pass | Overview match True, account link checks [True, True, True, True] |
| TC-138 | PB-29 | P2 | Pass | Chromium 2.45 / 2.45, Firefox 2.45 / 2.45 |
| TC-139 | PB-29 | P2 | Pass | Chromium 3.15 debit for Pine Utilities, Firefox 3.15 debit for Pine Utilities |
| TC-140 | PB-29 | P2 | Pass | Both browsers returned to signed-out state without account controls. Both showed a generic error after Back and refresh. |
| TC-141 | PB-30 | P1 | Pass | HTTP 200 application/json UI 398.91 / API 398.91 CHECKING |
| TC-142 | PB-30 | P1 | Pass | HTTP 200 application/json UI 116.59 / API 116.59 SAVINGS |
| TC-143 | PB-30 | P1 | Pass | HTTP 200 application/json UI accounts [R101, R102] API IDs [R101, R102] UI total 515.50 |
| TC-144 | PB-30 | P1 | Pass | HTTP 200 application/json UI 393.86 / API 393.86 CHECKING |
| TC-145 | PB-31 | P1 | Pass | HTTP 200 application/json Transaction Details Transaction ID: R092 Date: 11-17-2026 Description: Funds Transfer Sent Type: Debit Amount: $4.25 API date 11-17-2026 |
| TC-146 | PB-31 | P1 | Pass | UI to API $4.25 pair R101 HTTP 200 ['R092'], R102 HTTP 200 ['R095'] |
| TC-147 | PB-31 | P1 | Pass | HTTP 200 application/json UI [['R092', '11-17-2026\tFunds Transfer Sent\t$4.25\t']] API [(R092, 4.25)] |
| TC-148 | PB-31 | P1 | Pass | HTTP 200 application/json UI [['R094', '12-18-2026\tFunds Transfer Sent\t$12.34\t']] API [(R094, 12.34)] |
| TC-149 | PB-32 | P2 | Pass | HTTP 200 with an empty list for February 30. No ledger change. PB-32 permits an empty response. |
| TC-150 | PB-32 | P2 | Pass | HTTP 404 for invalid filter. Ledger unchanged: True. |
