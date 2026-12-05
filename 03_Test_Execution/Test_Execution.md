# Test Execution Report — GivingTree

| Item | Details |
|------|---------|
| Subject | Software Testing |
| Project | Online Donation and Fundraising Management System |
| Application Under Test | GivingTree |
| Team Member 1 | Dikshith S (1MS24IS406) |
| Team Member 2 | Akshay Kumar (1MS24IS403) |
| College | M. S. Ramaiah Institute of Technology |
| Department | Information Science and Engineering |
| Planned Date | 25/11/2026 |
| Actual Execution Date | 02/12/2026 – 03/12/2026 |
| Version | 1.0 |
| Testing Type | Manual Functional Testing |
| Total Test Cases | 30 |

---

## 1. Introduction

This document records the manual functional testing performed
on the GivingTree application across seven functional modules.

The objective is to verify application functionality by
comparing expected results with actual results and identifying
functional defects.

A total of 30 manual test cases were considered for execution
based on the test cases defined in:

`02_Test_Case_Design/Test_Cases.md`

Execution results, screenshot evidence and identified defects
are documented in this report.

## 2. Test Environment

| Parameter | Details |
|-----------|---------|
| Operating System | Windows |
| Browser | Brave |
| IDE | Kiro |
| Frontend | React with Vite |
| Backend | Node.js and Express.js |
| Node.js Version | v22.14.0 |
| npm Version | 10.9.2 |
| Database | MongoDB 8.0.9 |
| Frontend URL | http://localhost:5173 |
| Backend URL | http://localhost:5000 |
| Testing Method | Manual Black-Box Testing |
| Payment Mode | Stripe Simulation Mode |
| Sample Data | Three seeded charities |

## 3. Pre-Execution Checklist

- [x] MongoDB service is running.
- [x] Frontend and backend servers are running.
- [x] GivingTree application is accessible.
- [x] Seeded charity data is available.
- [x] Payment simulation mode is verified.
- [x] Manual test cases and test data are prepared.
- [x] Screenshot evidence folders are created.

## 4. Test Execution Status

| Status | Description |
|--------|-------------|
| Pass | Actual result matches the expected result |
| Fail | Actual result differs from the expected result |
| Blocked | Test cannot be completed due to an existing defect or dependency |
| Not Executed | Test case has not been executed |

## 5. Test Data

| Parameter | Test Data |
|-----------|-----------|
| Valid Name | Test Donor |
| Valid Email | donor.test@example.com |
| Valid Password | Test@12345 |
| Invalid Email | donortest |
| Incorrect Password | Wrong@123 |
| Unregistered Email | unknown.donor@example.com |
| Valid One-Time Donation | 50 USD |
| Valid Recurring Donation | 25 USD |
| Negative Donation Amount | -10 USD |
| Zero Donation Amount | 0 USD |
| Minimum Password Length (L) | 6 characters |
| Below Minimum Password Length (L-1) | 5 characters |
| Minimum Donation Amount (M) | 5 USD |
| Recurring Interval | Monthly |

Fresh email addresses were used wherever necessary.
All donation transactions were performed in simulation mode.

---

## 6. User Registration — Test Execution

**Total Test Cases:** 6

**Precondition:** User is logged out and the registration
page is accessible.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| REG_01 | Valid registration | Account created successfully | Account created successfully and user logged in using registered credentials. | Pass | — |
| REG_02 | Invalid email | Registration rejected with validation message | Browser displayed a missing '@' validation message and prevented submission. | Pass | — |
| REG_03 | Empty fields | Registration prevented | Browser displayed "Please fill out this field" and prevented submission. | Pass | — |
| REG_04 | Duplicate email | Duplicate registration rejected | Application displayed "A user with that email already exists". | Pass | — |
| REG_05 | Password below minimum length | Registration rejected | Five-character password rejected with a minimum six-character validation message. | Pass | — |
| REG_06 | Minimum password length | Registration succeeds | Account created with a six-character password. User successfully logged in and was redirected to the homepage. | Pass | — |

### Screenshot Evidence

Location: `07_Screenshots/Registration/`

| Test ID | Screenshot Filename |
|---------|---------------------|
| REG_01 | REG_01_Registration.png |
| REG_02 | REG_02_Invalid_Email.png |
| REG_03 | REG_03_Empty_Fields.png |
| REG_04 | REG_04_Duplicate_Email.png |
| REG_05 | REG_05_Below_Minimum_Password.png |
| REG_06 | REG_06_Minimum_Password.png |

### Module Observations

- Registration and input validation worked as expected.
- Duplicate email registration was prevented.
- The frontend enforces a minimum password length of six characters.

**Result:** 6 Passed, 0 Failed.

---

## 7. Login and Logout — Test Execution

**Total Test Cases:** 5

**Precondition:** A valid registered donor account exists.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| LOG_01 | Valid login | User authenticated successfully | User successfully logged in and accessed the personalized donor dashboard. | Pass | — |
| LOG_02 | Incorrect password | Login rejected with error | Application rejected the incorrect password and displayed "Invalid credentials". | Pass | — |
| LOG_03 | Unregistered email | Login rejected | Login with an unregistered email was rejected with an "Invalid credentials" message. | Pass | — |
| LOG_04 | Empty credentials | Login prevented | Browser displayed "Please fill out this field" and prevented submission. | Pass | — |
| LOG_05 | Logout and protected dashboard access | Protected donor information inaccessible | User successfully logged out. Attempting to access the dashboard redirected the user to the Sign In page. | Pass | — |

### Screenshot Evidence

Location: `07_Screenshots/Login/`

| Test ID | Screenshot Filename |
|---------|---------------------|
| LOG_01 | LOG_01_Valid_Login.png |
| LOG_02 | LOG_02_Incorrect_Password.png |
| LOG_03 | LOG_03_Unregistered_Email.png |
| LOG_04 | LOG_04_Empty_Credentials.png |
| LOG_05 | LOG_05_Logout_Dashboard_Access.png |

### Module Observations

- Valid credentials allowed successful authentication.
- Invalid and empty credentials were rejected.
- Logout successfully restricted access to the protected dashboard.

**Result:** 5 Passed, 0 Failed.

---

## 8. Charity Browsing — Test Execution

**Total Test Cases:** 4

**Precondition:** Seeded charity data is available.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| CHR_01 | View available charities | Available charities displayed correctly with their images | All three charities were displayed, but the Water Wells for All charity image failed to load. | Fail | DEF_01 |
| CHR_02 | View charity details | Correct charity details displayed | Selected charity description, donation needs, fundraising goals and transparency updates were displayed correctly. | Pass | — |
| CHR_03 | Verify fundraising goal | Fundraising percentage matches the displayed goal and raised amount | The fundraising target of $18,000 and raised amount of $6,200 resulted in 34.44%, matching the displayed 34% after rounding. | Pass | — |
| CHR_04 | Navigate between charities | Newly selected charity details displayed | Navigation between all three charities was successful, and the corresponding charity details were displayed correctly. | Pass | — |

### Screenshot Evidence

Location: `07_Screenshots/Charity_Browsing/`

| Test ID | Screenshot Filename |
|---------|---------------------|
| CHR_01 | CHR_01_Charity_Listing.png |
| CHR_02 | CHR_02_Charity_Details.png |
| CHR_03 | CHR_03_Fundraising_Goal.png |
| CHR_04 | CHR_04_01_Harvest_Together.png |
| CHR_04 | CHR_04_02_Water_Wells.png |
| CHR_04 | CHR_04_03_STEM_Sisters.png |

### Module Observations

- Charity details and navigation worked as expected.
- Fundraising percentage was consistent with the displayed amounts.
- A broken image for Water Wells for All was documented as DEF_01.

**Result:** 3 Passed, 1 Failed.

---

## 9. One-Time Donation — Test Execution

**Total Test Cases:** 6

**Precondition:** Registered donor, available charity and
verified payment simulation mode. The donor must be logged
out for DON_06.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| DON_01 | Valid one-time donation | Simulated donation accepted | $50 donation successfully recorded in simulation mode. | Pass | — |
| DON_02 | Negative donation amount | Donation rejected | Negative amount could not be entered in the custom amount field. | Pass | — |
| DON_03 | Zero donation amount | Donation rejected | Validation message displayed: "Value must be greater than or equal to 5". | Pass | — |
| DON_04 | Empty donation amount | Donation prevented | Empty input reverted to zero and submission was prevented by minimum amount validation. | Pass | — |
| DON_05 | Minimum valid donation amount | Donation accepted | $5 donation successfully recorded and verified in the donor dashboard. | Pass | — |
| DON_06 | Unauthenticated donation | Authentication required for protected donation | Unauthenticated user redirected to the Sign In page when attempting to donate. | Pass | — |

### Screenshot Evidence

Location: `07_Screenshots/One_Time_Donation/`

| Test ID | Screenshot Filename |
|---------|---------------------|
| DON_01 | DON_01_Valid_One_Time_Donation.png |
| DON_02 | DON_02_Negative_Amount.png |
| DON_03 | DON_03_Zero_Amount.png |
| DON_04 | DON_04_Empty_Amount.png |
| DON_05 | DON_05_Minimum_Amount.png |
| DON_06 | DON_06_Unauthenticated_Donation.png |
| DON_06 | DON_06_Login_Redirection.png |

### Module Observations

- Valid donations were recorded successfully in simulation mode.
- Negative, zero and empty amounts were prevented through frontend validation.
- The minimum valid donation amount of $5 was accepted.
- The form reset to $50 after submission, but the recorded donation amount remained correct.

**Result:** 6 Passed, 0 Failed.

---

## 10. Recurring Donation — Test Execution

**Total Test Cases:** 4

**Precondition:** Authenticated donor and verified payment
simulation mode.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| REC_01 | Valid recurring donation | Recurring donation request accepted | Recurring donation was recorded successfully in simulation mode. | Pass | — |
| REC_02 | Negative recurring amount | Request rejected | Negative amount of -$10 was prevented by input validation with Monthly frequency selected. | Pass | — |
| REC_03 | Zero recurring amount | Request rejected | Zero amount was rejected with the validation message "Value must be greater than or equal to 5." | Pass | — |
| REC_04 | Switch donation type | Request uses recurring donation type | Frequency was switched from One-time to Monthly, and the $25 recurring donation was verified in the donor dashboard. | Pass | — |

### Screenshot Evidence

Location: `07_Screenshots/Recurring_Donation/`

| Test ID | Screenshot Filename |
|---------|---------------------|
| REC_01 | REC_01_Valid_Recurring_Donation.png |
| REC_02 | REC_02_Negative_Amount.png |
| REC_03 | REC_03_Zero_Amount.png |
| REC_04 | REC_04_Frequency_Switching.png |
| REC_04 | REC_04_Dashboard_Verification.png |

### Module Observations

- Recurring donation requests were recorded successfully.
- Negative and zero amounts were prevented through frontend validation.
- Switching between donation types worked as expected.
- Recurring donations remained pending because Stripe was not configured.

**Result:** 4 Passed, 0 Failed.

---

## 11. Donor Dashboard and Receipts — Test Execution

**Total Test Cases:** 3

**Precondition:** Authenticated donor with at least one
simulated donation record.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| DSH_01 | Verify donation history | Newly created donation record displayed | Previously recorded one-time and recurring donations were displayed successfully in the dashboard. | Pass | — |
| DSH_02 | Verify donation details | Details match submitted charity, amount and donation type | Displayed charity names, donation amounts and donation types matched the submitted information. | Pass | — |
| DSH_03 | Access donation receipt | Correct receipt accessible for an eligible donation | Application displayed an "Authentication required" error despite the donor being logged in. | Fail | DEF_02 |

### Screenshot Evidence

Location: `07_Screenshots/Donor_Dashboard/`

| Test ID | Screenshot Filename |
|---------|---------------------|
| DSH_01 | DSH_01_Donation_History.png |
| DSH_02 | DSH_02_Donation_Details.png |
| DSH_03 | DSH_03_Receipt_Authentication_Error.png |

### Module Observations

- Donation history and donation details were displayed correctly.
- Receipt access failed despite successful authentication.
- The receipt authentication issue was documented as DEF_02.

**Result:** 2 Passed, 1 Failed.

---

## 12. Transparency Dashboard — Test Execution

**Total Test Cases:** 2

**Precondition:** Charity and fundraising information is available.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| TRN_01 | View transparency dashboard | Fund allocation information displayed | Clicking Impact did not open the transparency page. The application remained on the Dashboard. | Fail | DEF_03 |
| TRN_02 | Verify transparency data consistency | Displayed information matches corresponding source data | Data consistency could not be verified because the transparency page was inaccessible. | Blocked | DEF_03 |

### Screenshot Evidence

Location: `07_Screenshots/Transparency/`

| Test ID | Screenshot Filename |
|---------|---------------------|
| TRN_01 | TRN_01_Impact_Navigation_Failure.png |
| TRN_02 | TRN_02_Impact_Navigation_Failure.png |

### Module Observations

- Clicking Impact did not open the transparency dashboard.
- The navigation failure was documented as DEF_03.
- Transparency data verification was blocked due to the same defect.

**Result:** 0 Passed, 1 Failed, 1 Blocked.

---

## 13. Module-Wise Test Execution Summary

| Module | Total | Passed | Failed | Blocked | Not Executed |
|--------|-------|--------|--------|---------|--------------|
| User Registration | 6 | 6 | 0 | 0 | 0 |
| Login and Logout | 5 | 5 | 0 | 0 | 0 |
| Charity Browsing | 4 | 3 | 1 | 0 | 0 |
| One-Time Donation | 6 | 6 | 0 | 0 | 0 |
| Recurring Donation | 4 | 4 | 0 | 0 | 0 |
| Donor Dashboard and Receipts | 3 | 2 | 1 | 0 | 0 |
| Transparency Dashboard | 2 | 0 | 1 | 1 | 0 |
| **Total** | **30** | **26** | **3** | **1** | **0** |

## 14. Technique-Wise Test Execution Summary

| Testing Technique | Total | Passed | Failed | Blocked |
|-------------------|-------|--------|--------|---------|
| Equivalence Partitioning (EP) | 16 | 12 | 3 | 1 |
| Boundary Value Analysis (BVA) | 5 | 5 | 0 | 0 |
| Decision Table Testing (DTT) | 5 | 5 | 0 | 0 |
| State Transition Testing (STT) | 4 | 4 | 0 | 0 |
| **Total** | **30** | **26** | **3** | **1** |

All four test design techniques were applied during manual
testing. The failed and blocked test cases were associated
with Equivalence Partitioning.

## 15. Test Execution Metrics

| Metric | Final Value |
|--------|-------------|
| Total Planned Test Cases | 30 |
| Total Executed Test Cases | 29 |
| Passed Test Cases | 26 |
| Failed Test Cases | 3 |
| Blocked Test Cases | 1 |
| Not Executed Test Cases | 0 |
| Execution Percentage | 96.67% |
| Pass Percentage | 89.66% |
| Fail Percentage | 10.34% |
| Blocked Percentage | 3.33% |
| Defects Identified | 3 |

### Metric Calculations

| Metric | Formula | Calculation |
|--------|---------|-------------|
| Executed Test Cases | Passed + Failed | 26 + 3 = 29 |
| Execution Percentage | (Executed / Planned) × 100 | (29 / 30) × 100 = 96.67% |
| Pass Percentage | (Passed / Executed) × 100 | (26 / 29) × 100 = 89.66% |
| Fail Percentage | (Failed / Executed) × 100 | (3 / 29) × 100 = 10.34% |
| Blocked Percentage | (Blocked / Planned) × 100 | (1 / 30) × 100 = 3.33% |

Blocked test cases are excluded from the executed test case
count when calculating pass and fail percentages.

---

## 16. Defect Summary

Three defects were identified during manual test execution.

| Defect ID | Related Test ID | Module | Description | Severity | Priority | Status |
|-----------|-----------------|--------|-------------|----------|----------|--------|
| DEF_01 | CHR_01 | Charity Browsing | Water Wells for All charity image failed to load | Minor | Medium | Open |
| DEF_02 | DSH_03 | Donor Dashboard and Receipts | Authenticated donor unable to access donation receipt | Major | High | Open |
| DEF_03 | TRN_01, TRN_02 | Transparency Dashboard | Clicking Impact does not open the transparency page | Major | High | Open |

Individual defect reports are maintained in:

`04_Defect_Reports/`

All three defects remain open. No defect fixes or retesting
were performed during manual testing.

TRN_02 was blocked due to DEF_03 and was not recorded as
a separate defect.

## 17. Test Execution Log

| Session | Date | Assigned Team Member | Module | Result |
|---------|------|----------------------|--------|--------|
| 1 | 02/12/2026 – 03/12/2026 | Dikshith S | User Registration | 6 Passed |
| 2 | 02/12/2026 – 03/12/2026 | Dikshith S | Login and Logout | 5 Passed |
| 3 | 02/12/2026 – 03/12/2026 | Dikshith S | Charity Browsing | 3 Passed, 1 Failed |
| 4 | 02/12/2026 – 03/12/2026 | Akshay Kumar | One-Time Donation | 6 Passed |
| 5 | 03/12/2026 | Akshay Kumar | Recurring Donation | 4 Passed |
| 6 | 03/12/2026 | Akshay Kumar | Donor Dashboard and Receipts | 2 Passed, 1 Failed |
| 7 | 03/12/2026 | Akshay Kumar | Transparency Dashboard | 1 Failed, 1 Blocked |

Team member assignments represent the planned division of
testing responsibilities. Individual execution ownership
and exact session dates are subject to team confirmation.

Screenshot evidence was recorded for all 30 manual test
cases, including the blocked test case.

## 18. Testing Limitations

- Testing was performed in a local development environment.
- All donation transactions were performed in Stripe simulation mode.
- Live payment processing and actual recurring payment deductions were not tested.
- Input validation observations are limited to manual UI testing.
- No application source-code modifications were performed.
- Identified defects remain open and require resolution before retesting.

---

## 19. Conclusion

Manual functional testing of the GivingTree application
was conducted across seven functional modules using
30 designed test cases.

Out of the 30 test cases, 26 passed, 3 failed and
1 was blocked. The execution percentage was 96.67%,
with a pass percentage of 89.66% among executed test cases.

Registration, authentication, charity browsing, donation
processing and donation history functionality generally
worked as expected within the tested scenarios.

Three defects were identified involving charity image loading,
donation receipt accessibility and transparency page navigation.
All defects were documented with corresponding screenshot
evidence.

The application demonstrated satisfactory functionality in
most manually tested scenarios. However, the identified
defects require resolution and retesting to improve application
reliability and user experience.

**Final Manual Test Result:** 26 Passed, 3 Failed, 1 Blocked.

**Total Defects Identified:** 3

**Execution Status:** Manual Testing Completed with Open Defects.

---

**Prepared By**

Dikshith S — 1MS24IS406

Akshay Kumar — 1MS24IS403

Department of Information Science and Engineering

M. S. Ramaiah Institute of Technology

**Subject:** Software Testing
