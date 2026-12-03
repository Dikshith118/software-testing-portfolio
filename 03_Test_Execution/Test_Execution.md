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
| Testing Type | Manual Functional Testing and API Automation Testing |
| Total Manual Test Cases | 30 |
| Total API Test Cases | 10 |
| Total Test Cases | 40 |

---

## 1. Introduction

This document records the execution of manual functional and
API automation test cases designed for the GivingTree application.

The objective of test execution is to verify the functional
behavior of the application by comparing actual results with
expected results.

Each test case is assigned an execution status based on the
observed application behavior. Identified defects are documented
separately with appropriate screenshot evidence.

The test cases are derived from:

`02_Test_Case_Design/Test_Cases.md`

A total of 40 test cases are planned, consisting of:

- 30 manual functional test cases across seven application modules.
- 10 API automation test cases using Postman.

Manual testing has been completed with 26 passed, 3 failed
and 1 blocked test case.

API automation testing results will be recorded in Section 19
of this document.

Detailed API testing procedures, assertion scripts and the
Postman collection will be maintained in:

`05_Test_Automation/`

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
| Payment Mode | Stripe Simulation Mode |
| API Testing Tool | Postman |
| Assertion Language | JavaScript |
| API Data Format | JSON |
| API Authentication | JWT Bearer Token |
| API Base URL | http://localhost:5000 |
| Sample Data | Three seeded charities |

## 3. Pre-Execution Checklist

- [x] MongoDB service is running.
- [x] Backend server is running.
- [x] Frontend server is running.
- [x] GivingTree homepage is accessible.
- [x] Sample charities are available.
- [x] Payment simulation mode is verified.
- [x] Manual test cases are reviewed.
- [x] Password validation boundaries are confirmed.
- [x] Donation amount boundaries are confirmed.
- [x] Recurring donation options are verified.
- [x] Test data is prepared.
- [x] Screenshot folders are created.

## 4. Test Execution Status

| Status | Description |
|--------|-------------|
| Pass | Actual result matches the expected result |
| Fail | Actual result differs from the expected result |
| Blocked | Test cannot be completed due to an existing defect, environmental issue or missing dependency |
| Not Executed | Test case has not yet been executed |

## 5. Test Data

| Parameter | Test Data |
|-----------|-----------|
| Valid Name | Test Donor |
| Valid Email | donor.test@example.com |
| Valid Password | Test@12345 |
| Invalid Email | donortest |
| Incorrect Password | Wrong@123 |
| Unregistered Email | unknown.donor@example.com |
| Valid Donation Amount | 50 USD |
| Valid Recurring Amount | 25 USD |
| Negative Donation Amount | -10 USD |
| Zero Donation Amount | 0 USD |
| Minimum Password Length (L) | 6 characters |
| Below Minimum Password Length (L-1) | 5 characters |
| Minimum Donation Amount (M) | 5 USD |
| Recurring Interval Tested | Monthly |

Fresh email addresses were used wherever necessary to avoid conflicts with existing accounts.

The minimum password length of six characters and minimum donation amount of 5 USD were verified during manual UI testing.

Monthly recurring donation requests were successfully recorded in simulation mode.

No real financial transactions were performed during testing.

---

## 6. User Registration — Test Execution

**Module:** User Registration

**Total Test Cases:** 6

**Planned Execution Date:** 25/11/2026

**Precondition:** User is logged out and the registration page is accessible.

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

| Test ID | Screenshot Filename | Evidence Status |
|---------|---------------------|-----------------|
| REG_01 | REG_01_Registration.png | Captured |
| REG_02 | REG_02_Invalid_Email.png | Captured |
| REG_03 | REG_03_Empty_Fields.png | Captured |
| REG_04 | REG_04_Duplicate_Email.png | Captured |
| REG_05 | REG_05_Below_Minimum_Password.png | Captured |
| REG_06 | REG_06_Minimum_Password.png | Captured |

### Module Observations

- Valid registration and input validation worked as expected.
- Duplicate email registration was successfully prevented.
- The frontend enforces a minimum password length of six characters.
- All six test cases passed with no functional defects identified.

---

## 7. Login and Logout — Test Execution

**Module:** Authentication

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

| Test ID | Screenshot Filename | Evidence Status |
|---------|---------------------|-----------------|
| LOG_01 | LOG_01_Valid_Login.png | Captured |
| LOG_02 | LOG_02_Incorrect_Password.png | Captured |
| LOG_03 | LOG_03_Unregistered_Email.png | Captured |
| LOG_04 | LOG_04_Empty_Credentials.png | Captured |
| LOG_05 | LOG_05_Logout_Dashboard_Access.png | Captured |

### Module Observations

- Valid credentials allowed successful authentication.
- Incorrect passwords and unregistered emails were rejected with appropriate error messages.
- Empty credentials were prevented through required-field validation.
- Logout successfully restricted access to the protected donor dashboard.
- All five test cases passed with no functional defects identified within the tested scenarios.

---

## 8. Charity Browsing — Test Execution

**Module:** Charity Browsing

**Total Test Cases:** 4

**Planned Execution Date:** 25/11/2026

**Precondition:** Seeded charity data is available.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| CHR_01 | View available charities | Available charities displayed correctly with their images | All three charities were displayed, but the Water Wells for All charity image failed to load. | Fail | DEF_01 |
| CHR_02 | View charity details | Correct charity details displayed | Selected charity description, donation needs, fundraising goals and transparency updates were displayed correctly. | Pass | — |
| CHR_03 | Verify fundraising goal | Fundraising percentage matches the displayed goal and raised amount | The fundraising target of $18,000 and raised amount of $6,200 resulted in 34.44%, matching the displayed 34% after rounding. | Pass | — |
| CHR_04 | Navigate between charities | Newly selected charity details displayed | Navigation between all three charities was successful, and the corresponding charity details were displayed correctly. | Pass | — |

### Screenshot Evidence

Location: `07_Screenshots/Charity_Browsing/`

| Test ID | Screenshot Filename | Evidence Status |
|---------|---------------------|-----------------|
| CHR_01 | CHR_01_Charity_Listing.png | Captured |
| CHR_02 | CHR_02_Charity_Details.png | Captured |
| CHR_03 | CHR_03_Fundraising_Goal.png | Captured |
| CHR_04 | CHR_04_01_Harvest_Together.png | Captured |
| CHR_04 | CHR_04_02_Water_Wells.png | Captured |
| CHR_04 | CHR_04_03_STEM_Sisters.png | Captured |

### Module Observations

- Charity listings and corresponding charity details were displayed successfully.
- Fundraising percentage was consistent with the displayed fundraising goal and raised amount.
- Navigation between different charities worked as expected.
- A broken image was identified for Water Wells for All and documented as DEF_01.
- Three test cases passed and one failed.

---

## 9. One-Time Donation — Test Execution

**Module:** One-Time Donation

**Total Test Cases:** 6

**Precondition:** Registered donor, available charity and verified payment simulation mode. The donor must be logged out for DON_06.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| DON_01 | Valid one-time donation | Simulated donation accepted | $50 donation successfully recorded in simulation mode | Pass | — |
| DON_02 | Negative donation amount | Donation rejected | Negative amount could not be entered in the custom amount field | Pass | — |
| DON_03 | Zero donation amount | Donation rejected | Validation message displayed: "Value must be greater than or equal to 5" | Pass | — |
| DON_04 | Empty donation amount | Donation prevented | Empty input reverted to zero and submission was prevented by minimum amount validation | Pass | — |
| DON_05 | Minimum valid donation amount | Donation accepted | $5 donation successfully recorded and verified in the donor dashboard | Pass | — |
| DON_06 | Unauthenticated donation | Authentication required for protected donation | Unauthenticated user redirected to the Sign in page when attempting to donate | Pass | — |

### Screenshot Evidence

Location: `07_Screenshots/One_Time_Donation/`

| Test ID | Screenshot | Evidence Status |
|---------|------------|-----------------|
| DON_01 | DON_01_Valid_One_Time_Donation.png | Captured |
| DON_02 | DON_02_Negative_Amount.png | Captured |
| DON_03 | DON_03_Zero_Amount.png | Captured |
| DON_04 | DON_04_Empty_Amount.png | Captured |
| DON_05 | DON_05_Minimum_Amount.png | Captured |
| DON_06 | DON_06_Unauthenticated_Donation.png, DON_06_Login_Redirection.png | Captured |

### Module Observations

- Valid one-time donations were successfully recorded in simulation mode.
- Negative, zero and empty donation amounts were prevented.
- The minimum valid donation amount of $5 was accepted and verified in the donor dashboard.
- The donation form reset to its default amount of $50 after successful submission, while the recorded donation amount remained correct.
- Unauthenticated users were redirected to the Sign in page.
- No functional defects were identified during manual testing of this module.
- Live Stripe payments were not tested.

---

## 10. Recurring Donation — Test Execution

**Module:** Recurring Donation

**Total Test Cases:** 4

**Precondition:** Authenticated donor and verified payment simulation mode.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| REC_01 | Valid recurring donation | Recurring donation request accepted | Recurring donation was recorded successfully in simulation mode. | Pass | — |
| REC_02 | Negative recurring amount | Request rejected | Negative amount of -$10 was prevented by input validation with Monthly frequency selected. | Pass | — ||
| REC_03 | Zero recurring amount | Request rejected | Zero amount was rejected with the validation message "Value must be greater than or equal to 5." | Pass | — |
| REC_04 | Switch donation type | Request uses recurring donation type | Frequency was switched from One-time to Monthly, and the $25 recurring donation was verified in the donor dashboard. | Pass | — |

### Screenshot Evidence

Location: `07_Screenshots/Recurring_Donation/`

| Test ID | Screenshot | Evidence Status |
|---------|------------|-----------------|
| REC_01 | REC_01_Valid_Recurring_Donation.png | Captured |
| REC_02 | REC_02_Negative_Amount.png | Captured |
| REC_03 | REC_03_Zero_Amount.png | Captured |
| REC_04 | REC_04_Frequency_Switching.png | Captured |
| REC_04 | REC_04_Dashboard_Verification.png | Captured |

### Module Observations

- Valid recurring donation requests were recorded successfully.
- Negative and zero donation amounts were prevented through input validation.
- The minimum donation amount enforced by the interface is $5.
- Switching from one-time to monthly donation worked correctly.
- Recurring donations appeared with a pending status because Stripe was not configured.
- No new functional defects were confirmed during this module.

---

## 11. Donor Dashboard and Receipts — Test Execution

**Module:** Donor Dashboard and Receipts

**Total Test Cases:** 3

**Precondition:** Authenticated donor with at least one simulated donation record.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| DSH_01 | Verify donation history | Newly created donation record displayed | Previously recorded one-time and recurring donations were displayed successfully in the dashboard. | Pass | — |
| DSH_02 | Verify donation details | Details match submitted charity, amount and donation type | Displayed charity names, donation amounts and donation types matched the submitted information. | Pass | — |
| DSH_03 | Access donation receipt | Correct receipt accessible for an eligible donation | Application displayed an "Authentication required" error despite the donor being logged in. | Fail | DEF_02 |

### Screenshot Evidence

Location: `07_Screenshots/Donor_Dashboard/`

| Test ID | Screenshot | Evidence Status |
|---------|------------|-----------------|
| DSH_01 | DSH_01_Donation_History.png | Captured |
| DSH_02 | DSH_02_Donation_Details.png | Captured |
| DSH_03 | DSH_03_Receipt_Authentication_Error.png | Captured |

### Module Observations

- Donation history was displayed successfully.
- Donation details matched the submitted information.
- Receipt accessibility failed due to an authentication error.
- The receipt accessibility issue was documented as DEF_02.
- Two test cases passed and one failed.

---

---

## 12. Transparency Dashboard — Test Execution

**Module:** Transparency Dashboard

**Total Test Cases:** 2

**Precondition:** Charity and fundraising information is available.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| TRN_01 | View transparency dashboard | Fund allocation information displayed | Clicking Impact did not open the transparency page. The application remained on the Dashboard. | Fail | DEF_03 |
| TRN_02 | Verify transparency data consistency | Displayed information matches corresponding source data | Data consistency could not be verified because the transparency page was inaccessible. | Blocked | DEF_03 |

### Screenshot Evidence

Location: `07_Screenshots/Transparency/`

| Test ID | Screenshot | Evidence Status |
|---------|------------|-----------------|
| TRN_01 | TRN_01_Impact_Navigation_Failure.png | Captured |
| TRN_02 | TRN_02_Impact_Navigation_Failure.png | Captured |

### Module Observations

- Clicking Impact did not display the transparency dashboard.
- Fund allocation information was inaccessible.
- Data consistency verification was blocked due to the navigation failure.
- Both test cases are associated with DEF_03.
- One test case failed and one was blocked.
---

## 13. Manual Module-Wise Test Execution Summary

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

All 30 planned manual test cases were accounted for across seven
functional modules. Of these, 26 passed, 3 failed and 1 was blocked
due to an existing defect.

## 14. Manual Technique-Wise Test Execution Summary

| Testing Technique | Total | Passed | Failed | Blocked | Not Executed |
|-------------------|-------|--------|--------|---------|--------------|
| Equivalence Partitioning (EP) | 16 | 12 | 3 | 1 | 0 |
| Boundary Value Analysis (BVA) | 5 | 5 | 0 | 0 | 0 |
| Decision Table Testing (DTT) | 5 | 5 | 0 | 0 | 0 |
| State Transition Testing (STT) | 4 | 4 | 0 | 0 | 0 |
| **Total** | **30** | **26** | **3** | **1** | **0** |

All four test design techniques were applied during manual testing.

The three failed test cases and one blocked test case belong to
Equivalence Partitioning. All test cases associated with Boundary
Value Analysis, Decision Table Testing and State Transition
Testing passed successfully.

## 15. Manual Test Execution Metrics

| Metric | Final Value |
|--------|-------------|
| Total Planned Manual Test Cases | 30 |
| Total Executed Test Cases | 29 |
| Passed Test Cases | 26 |
| Failed Test Cases | 3 |
| Blocked Test Cases | 1 |
| Not Executed Test Cases | 0 |
| Execution Percentage | 96.67% |
| Pass Percentage | 89.66% |
| Fail Percentage | 10.34% |
| Blocked Percentage | 3.33% |
| Confirmed Defects Recorded | 3 |

### 15.1 Execution Percentage

Execution Percentage = (Executed Test Cases / Total Planned Test Cases) × 100

= (29 / 30) × 100

= **96.67%**

### 15.2 Pass Percentage

Pass Percentage = (Passed Test Cases / Executed Test Cases) × 100

= (26 / 29) × 100

= **89.66%**

### 15.3 Fail Percentage

Fail Percentage = (Failed Test Cases / Executed Test Cases) × 100

= (3 / 29) × 100

= **10.34%**

### 15.4 Blocked Percentage

Blocked Percentage = (Blocked Test Cases / Total Planned Test Cases) × 100

= (1 / 30) × 100

= **3.33%**

Executed Test Cases = Passed Test Cases + Failed Test Cases

= 26 + 3

= 29

Blocked test cases are excluded from the executed test case count
when calculating pass and fail percentages.

---

## 16. Defect Summary

Three defects were identified during manual test execution.

Any additional defects identified during Postman API testing
will be included in this section.

| Defect ID | Related Test ID | Module | Description | Severity | Priority | Status |
|-----------|-----------------|--------|-------------|----------|----------|--------|
| DEF_01 | CHR_01 | Charity Browsing | Water Wells for All charity image failed to load | Minor | Medium | Open |
| DEF_02 | DSH_03 | Donor Dashboard and Receipts | Authenticated donor unable to access donation receipt | Major | High | Open |
| DEF_03 | TRN_01, TRN_02 | Transparency Dashboard | Clicking Impact does not open the transparency page | Major | High | Open |

### 16.1 Defect Statistics

| Parameter | Current Value |
|-----------|---------------|
| Defects Identified During Manual Testing | 3 |
| Defects Identified During API Testing | Pending |
| Total Confirmed Defects | 3 |
| Major Defects | 2 |
| Minor Defects | 1 |
| High Priority Defects | 2 |
| Medium Priority Defects | 1 |
| Open Defects | 3 |
| Resolved Defects | 0 |
| Closed Defects | 0 |

### 16.2 Defect Documentation

Individual defect reports are maintained in:

`04_Defect_Reports/`

Each defect report contains:

- Defect ID and title.
- Related test case IDs.
- Module name.
- Defect description.
- Steps to reproduce.
- Expected result.
- Actual result.
- Severity and priority.
- Defect status.
- Reported date.
- Screenshot evidence.
- Possible cause.
- Recommended fix.

All three defects remain open. No application fixes or defect
retesting were performed during the manual testing phase.

TRN_02 was blocked due to DEF_03 and was not recorded as a
separate defect.

Known application limitations, including Stripe simulation mode,
were distinguished from newly identified functional defects.

Defect statistics will be updated after completing API testing.

## 17. Test Execution Log

The following tables record the manual and API testing activities
performed during the test execution phase.

### 17.1 Manual Test Execution Log

| Session | Actual Date | Assigned Team Member | Module / Test IDs | Observations |
|---------|-------------|----------------------|-------------------|--------------|
| 1 | 02/12/2026 – 03/12/2026 | Dikshith S | Registration (REG_01 – REG_06) | 6 passed |
| 2 | 02/12/2026 – 03/12/2026 | Dikshith S | Login and Logout (LOG_01 – LOG_05) | 5 passed |
| 3 | 02/12/2026 – 03/12/2026 | Dikshith S | Charity Browsing (CHR_01 – CHR_04) | 3 passed, 1 failed; DEF_01 identified |
| 4 | 02/12/2026 – 03/12/2026 | Akshay Kumar | One-Time Donation (DON_01 – DON_06) | 6 passed |
| 5 | 03/12/2026 | Akshay Kumar | Recurring Donation (REC_01 – REC_04) | 4 passed |
| 6 | 03/12/2026 | Akshay Kumar | Donor Dashboard and Receipts (DSH_01 – DSH_03) | 2 passed, 1 failed; DEF_02 identified |
| 7 | 03/12/2026 | Akshay Kumar | Transparency Dashboard (TRN_01 – TRN_02) | 1 failed, 1 blocked; DEF_03 identified |

The assigned team members represent the planned division of
testing responsibilities. Individual execution ownership and
exact session dates are subject to team confirmation.

Screenshot evidence and observed results were recorded for all
30 manual test cases, including the blocked test case.

### 17.2 API Test Execution Log

| Session | Actual Date | Executed By | Module / Test IDs | Observations |
|---------|-------------|-------------|-------------------|--------------|
| 8 | Pending | Pending | Registration API (PM_01 – PM_02) | Not Executed |
| 9 | Pending | Pending | Authentication API (PM_03 – PM_04) | Not Executed |
| 10 | Pending | Pending | Charity API (PM_05) | Not Executed |
| 11 | Pending | Pending | Donation API (PM_06 – PM_09) | Not Executed |
| 12 | Pending | Pending | Transparency API (PM_10) | Not Executed |
| 13 | Pending | Pending | Postman Collection Runner | Not Executed |

The API execution log will be updated with actual dates,
team member details and observed results after execution.

The collection runner session represents automated execution
of the existing 10 API test cases and is not counted as an
additional test case.

## 18. Execution Issues and Observations

The following observations were recorded during manual testing.

### 18.1 Registration and Authentication

- Valid registration and login functionality worked as expected.
- Invalid email addresses, empty fields and duplicate email
  registrations were successfully rejected.
- The minimum password length of six characters was verified.
- Invalid login credentials were rejected.
- Logout successfully restricted access to the protected dashboard.

### 18.2 Charity Browsing

- All three seeded charities were displayed.
- Charity details and fundraising information were accessible.
- Fundraising percentages were consistent with the displayed
  goal and raised amounts in the tested scenario.
- The Water Wells for All charity image failed to load.
- The broken charity image was documented as DEF_01.

### 18.3 Donation Processing

- Valid one-time and recurring donation requests were recorded
  successfully in simulation mode.
- Negative, zero and empty donation amounts were prevented
  through frontend validation.
- The minimum donation amount of 5 USD was verified.
- Unauthenticated users were redirected to the Sign In page.
- The donation form reset to its default amount after successful
  submission, while the recorded donation amount remained correct.
- Recurring donations appeared with a pending status because
  Stripe was not configured.

### 18.4 Donor Dashboard and Receipts

- Donation history was displayed successfully.
- Charity names, donation amounts and donation types matched
  the submitted information.
- Accessing a successful donation receipt returned an
  "Authentication required" error.
- The receipt accessibility issue was documented as DEF_02.

### 18.5 Transparency Dashboard

- Clicking Impact did not display the transparency dashboard.
- The application remained on the existing Dashboard page.
- The navigation failure was documented as DEF_03.
- TRN_02 was blocked because fund allocation information
  could not be accessed for verification.

### 18.6 Testing Limitations

- All donation transactions were tested in simulation mode.
- Live Stripe payment processing was not tested.
- Actual recurring payment deductions were not verified.
- Backend API validation will be verified separately using Postman.
- No application source-code modifications were performed.
- Identified defects remain open and require resolution
  before retesting.

### 18.7 API Testing Observations

API testing observations will be recorded after executing the
10 Postman API test cases.

The observations will include:

- API request and response behavior.
- HTTP status code validation.
- Backend input validation.
- JWT authentication and authorization.
- Donation API functionality.
- Charity and transparency data retrieval.
- Automated assertion results.
- Newly identified defects, if any.

---

## 19. Postman API Test Execution

### 19.1 API Testing Overview

API automation testing is planned using Postman to verify
the backend functionality of the GivingTree application.

The objective of API testing is to validate API endpoints,
request handling, response data, HTTP status codes,
authentication, input validation and donation processing.

JavaScript assertions will be used to automatically verify
whether API responses satisfy the expected results.

| Parameter | Details |
|-----------|---------|
| Application Under Test | GivingTree |
| Automation Tool | Postman |
| Assertion Language | JavaScript |
| API Architecture | REST API |
| Request and Response Format | JSON |
| Backend | Node.js and Express.js |
| Database | MongoDB |
| Base URL | http://localhost:5000 |
| Authentication | JWT Bearer Token |
| Payment Mode | Stripe Simulation Mode |
| Total API Test Cases | 10 |
| Test Case IDs | PM_01 to PM_10 |
| Current Status | Not Executed |

### 19.2 API Testing Objectives

- Verify successful user registration and authentication.
- Verify rejection of duplicate email registration.
- Verify rejection of invalid login credentials.
- Validate charity data retrieval.
- Verify one-time and recurring donation API functionality.
- Validate backend handling of invalid donation amounts.
- Verify authentication requirements for protected endpoints.
- Validate transparency data retrieval.
- Automate response validation using Postman assertions.
- Identify backend defects that may not be visible through UI testing.

### 19.3 API Testing Pre-Execution Checklist

- [ ] MongoDB service is running.
- [ ] Backend server is running.
- [ ] Postman is installed and accessible.
- [ ] API endpoints are identified and verified.
- [ ] Postman collection is created.
- [ ] Collection or environment variables are configured.
- [ ] API test data is prepared.
- [ ] Seeded charity data is available.
- [ ] JWT authentication mechanism is verified.
- [ ] Payment simulation mode is verified.
- [ ] Screenshot evidence folder is available.
- [ ] Automated assertion scripts are prepared.

### 19.4 Postman Variables

The following variables are planned for reusable API requests.

| Variable | Description | Value |
|----------|-------------|-------|
| baseUrl | GivingTree backend server URL | http://localhost:5000 |
| testEmail | Unique test donor email address | To be configured |
| testPassword | Test donor password | To be configured |
| authToken | JWT token obtained after successful authentication | Dynamically generated |
| charityId | Valid charity identifier obtained from the charity API | Dynamically obtained |

Sensitive authentication tokens and environment-specific
credentials will not be committed to the public GitHub repository.

### 19.5 API Test Execution Results

**Total API Test Cases:** 10

**Precondition:** MongoDB and the backend server are running,
Postman is configured and seeded charity data is available.

| Test ID | Test Scenario | HTTP Method | Expected Result | Actual Result | HTTP Status Code | Status | Defect ID |
|---------|---------------|-------------|-----------------|---------------|------------------|--------|-----------|
| PM_01 | Valid user registration | POST | User registered successfully | Pending | Pending | Not Executed | — |
| PM_02 | Duplicate email registration | POST | Duplicate registration rejected | Pending | Pending | Not Executed | — |
| PM_03 | Valid user login | POST | Login successful and authentication token returned | Pending | Pending | Not Executed | — |
| PM_04 | Invalid login credentials | POST | Invalid credentials rejected | Pending | Pending | Not Executed | — |
| PM_05 | Retrieve charity listings | GET | Available charity data returned | Pending | Pending | Not Executed | — |
| PM_06 | Valid one-time donation | POST | Simulated donation recorded successfully | Pending | Pending | Not Executed | — |
| PM_07 | Negative donation amount | POST | Invalid donation amount rejected | Pending | Pending | Not Executed | — |
| PM_08 | Valid recurring donation | POST | Recurring donation request accepted | Pending | Pending | Not Executed | — |
| PM_09 | Unauthorized donation request | POST | Unauthenticated donation request rejected | Pending | Pending | Not Executed | — |
| PM_10 | Retrieve transparency data | GET | Transparency and fund allocation data returned | Pending | Pending | Not Executed | — |

Actual API responses, HTTP status codes and test execution
statuses will be recorded after executing each request.

Expected HTTP status codes and request body formats will be
verified against the API contract before execution.

### 19.6 API Endpoint Reference

| Test ID | HTTP Method | Planned API Endpoint |
|---------|-------------|----------------------|
| PM_01 | POST | /api/auth/register |
| PM_02 | POST | /api/auth/register |
| PM_03 | POST | /api/auth/login |
| PM_04 | POST | /api/auth/login |
| PM_05 | GET | /api/charities |
| PM_06 | POST | /api/donations/one-time |
| PM_07 | POST | /api/donations/one-time |
| PM_08 | POST | /api/donations/recurring |
| PM_09 | POST | /api/donations/one-time |
| PM_10 | GET | /api/donations/transparency |

The planned endpoints will be confirmed against the backend
route definitions before executing the API test cases.

Detailed request bodies, headers, authentication requirements
and JavaScript assertion scripts will be maintained in:

`05_Test_Automation/Postman_Tests.md`

### 19.7 Automated Assertion Results

JavaScript assertions will be implemented using Postman to
automatically validate the API responses.

The assertions will verify relevant response properties such as:

- Expected HTTP status code.
- Response body structure.
- Expected success or error message.
- Authentication token availability.
- Charity data availability.
- Donation response details.
- Rejection of invalid or unauthorized requests.

| Test ID | Assertion Focus | Assertion Result |
|---------|-----------------|------------------|
| PM_01 | Successful registration response | Pending |
| PM_02 | Duplicate registration rejection | Pending |
| PM_03 | Successful login and JWT token | Pending |
| PM_04 | Invalid credentials rejection | Pending |
| PM_05 | Charity response data | Pending |
| PM_06 | Successful simulated donation response | Pending |
| PM_07 | Negative donation amount rejection | Pending |
| PM_08 | Recurring donation response | Pending |
| PM_09 | Authentication error response | Pending |
| PM_10 | Transparency response data | Pending |

A test case will be marked as Pass only when its actual result
matches the expected result and all required assertions pass.

A failed assertion will be investigated before confirming
whether it represents an application defect, incorrect test
data or an issue in the assertion script.

### 19.8 Screenshot Evidence

Location: `07_Screenshots/Postman/`

| Test ID | Screenshot Filename | Evidence Status |
|---------|---------------------|-----------------|
| PM_01 | PM_01_Valid_Registration.png | Pending |
| PM_02 | PM_02_Duplicate_Registration.png | Pending |
| PM_03 | PM_03_Valid_Login.png | Pending |
| PM_04 | PM_04_Invalid_Login.png | Pending |
| PM_05 | PM_05_Charity_Listings.png | Pending |
| PM_06 | PM_06_One_Time_Donation.png | Pending |
| PM_07 | PM_07_Negative_Donation.png | Pending |
| PM_08 | PM_08_Recurring_Donation.png | Pending |
| PM_09 | PM_09_Unauthorized_Donation.png | Pending |
| PM_10 | PM_10_Transparency_Data.png | Pending |
| Collection Runner | Postman_Collection_Runner.png | Pending |

Screenshot evidence will capture the relevant request,
response, HTTP status code and assertion results.

Authentication tokens and other sensitive information will
be hidden or redacted before uploading screenshots.

### 19.9 Postman Collection Runner Results

After completing individual API test execution, the Postman
Collection Runner will be used to execute the collection
and evaluate the automated assertions.

Fresh registration data will be used where required to avoid
conflicts with accounts created during earlier executions.

| Parameter | Current Result |
|-----------|----------------|
| Collection Name | GivingTree API Tests |
| Total Planned API Requests | 10 |
| Executed API Requests | 0 |
| Collection Iterations | Pending |
| Total Assertions | Pending |
| Passed Assertions | Pending |
| Failed Assertions | Pending |
| Collection Execution Time | Pending |
| Execution Status | Not Executed |

Collection runner results will be recorded after automated
execution of the API test collection.

The number of assertions may exceed the number of API test
cases because each request can contain multiple assertions.

Assertion counts and test case counts will be reported separately.

### 19.10 API Module-Wise Execution Summary

| API Module | Total | Passed | Failed | Blocked | Not Executed |
|------------|-------|--------|--------|---------|--------------|
| User Registration API | 2 | 0 | 0 | 0 | 2 |
| Authentication API | 2 | 0 | 0 | 0 | 2 |
| Charity API | 1 | 0 | 0 | 0 | 1 |
| Donation API | 4 | 0 | 0 | 0 | 4 |
| Transparency API | 1 | 0 | 0 | 0 | 1 |
| **Total** | **10** | **0** | **0** | **0** | **10** |

The API module-wise summary will be updated after completing
all 10 API test cases.

### 19.11 API Test Execution Metrics

| Metric | Current Value |
|--------|---------------|
| Total Planned API Test Cases | 10 |
| Total Executed Test Cases | 0 |
| Passed Test Cases | 0 |
| Failed Test Cases | 0 |
| Blocked Test Cases | 0 |
| Not Executed Test Cases | 10 |
| Execution Percentage | 0% |
| Pass Percentage | Not Applicable |
| Fail Percentage | Not Applicable |
| Blocked Percentage | 0% |
| New Defects Identified | Pending |

#### API Execution Percentage

Execution Percentage = (Executed API Test Cases / Total Planned API Test Cases) × 100

#### API Pass Percentage

Pass Percentage = (Passed API Test Cases / Executed API Test Cases) × 100

#### API Fail Percentage

Fail Percentage = (Failed API Test Cases / Executed API Test Cases) × 100

#### API Blocked Percentage

Blocked Percentage = (Blocked API Test Cases / Total Planned API Test Cases) × 100

Executed API Test Cases = Passed API Test Cases + Failed API Test Cases

The final percentages will be calculated after API test execution.

### 19.12 API Testing Observations

Detailed observations will be recorded after executing the
Postman API test cases.

The following aspects will be evaluated:

- Registration API functionality.
- Authentication API functionality.
- HTTP status code correctness.
- Response body consistency.
- Backend input validation.
- JWT-based access control.
- Charity data retrieval.
- One-time donation processing.
- Recurring donation processing.
- Transparency data retrieval.
- Automated assertion results.
- Differences between frontend and backend validation.
- Newly identified application defects.

Any confirmed defects will be documented in:

`04_Defect_Reports/`

### 19.13 API Testing Limitations

- API testing will be performed against the local backend server.
- Donation APIs will be tested in Stripe simulation mode.
- Live financial transactions will not be performed.
- Actual recurring payment deductions are outside the current scope.
- API testing is limited to the 10 designed functional test cases.
- Performance testing and load testing are outside the current scope.
- API testing does not represent a comprehensive security assessment.

### 19.14 Postman Collection and Documentation Reference

Detailed API testing documentation:

`05_Test_Automation/Postman_Tests.md`

Executable Postman collection:

`05_Test_Automation/GivingTree_API_Tests.postman_collection.json`

API screenshot evidence:

`07_Screenshots/Postman/`

Individual API defect reports, if identified:

`04_Defect_Reports/`

The Postman collection will contain the API requests,
required headers, reusable variables and automated
JavaScript assertion scripts.

---

## 20. Combined Test Execution Summary

This section combines the execution results of manual
functional testing and Postman API automation testing.

A total of 40 test cases are planned, consisting of
30 manual test cases and 10 API test cases.

### 20.1 Combined Test Execution Results

| Testing Type | Total | Passed | Failed | Blocked | Not Executed |
|--------------|-------|--------|--------|---------|--------------|
| Manual Functional Testing | 30 | 26 | 3 | 1 | 0 |
| Postman API Automation Testing | 10 | 0 | 0 | 0 | 10 |
| **Total** | **40** | **26** | **3** | **1** | **10** |

### 20.2 Overall Test Execution Metrics

| Metric | Current Value |
|--------|---------------|
| Total Planned Test Cases | 40 |
| Total Planned Manual Test Cases | 30 |
| Total Planned API Test Cases | 10 |
| Total Executed Test Cases | 29 |
| Passed Test Cases | 26 |
| Failed Test Cases | 3 |
| Blocked Test Cases | 1 |
| Not Executed Test Cases | 10 |
| Overall Execution Percentage | 72.50% |
| Overall Pass Percentage | 89.66% |
| Overall Fail Percentage | 10.34% |
| Overall Blocked Percentage | 2.50% |
| Not Executed Percentage | 25.00% |
| Total Confirmed Defects | 3 |

### 20.3 Overall Execution Percentage

Overall Execution Percentage = (Total Executed Test Cases / Total Planned Test Cases) × 100

= (29 / 40) × 100

= **72.50%**

### 20.4 Overall Pass Percentage

Overall Pass Percentage = (Total Passed Test Cases / Total Executed Test Cases) × 100

= (26 / 29) × 100

= **89.66%**

### 20.5 Overall Fail Percentage

Overall Fail Percentage = (Total Failed Test Cases / Total Executed Test Cases) × 100

= (3 / 29) × 100

= **10.34%**

### 20.6 Overall Blocked Percentage

Overall Blocked Percentage = (Total Blocked Test Cases / Total Planned Test Cases) × 100

= (1 / 40) × 100

= **2.50%**

### 20.7 Not Executed Percentage

Not Executed Percentage = (Not Executed Test Cases / Total Planned Test Cases) × 100

= (10 / 40) × 100

= **25.00%**

The overall execution, pass and fail percentages exclude
blocked test cases from the executed test case count.

All combined metrics will be recalculated after completing
the 10 Postman API test cases.

### 20.8 Combined Defect Statistics

| Defect Category | Current Count |
|-----------------|---------------|
| Defects Identified During Manual Testing | 3 |
| Defects Identified During API Testing | Pending |
| Total Confirmed Defects | 3 |
| Major Defects | 2 |
| Minor Defects | 1 |
| Open Defects | 3 |
| Resolved Defects | 0 |
| Closed Defects | 0 |

Defect counts represent unique confirmed defects rather
than the number of failed test cases.

If an API test identifies an issue already documented
during manual testing, the corresponding test ID will
be linked to the existing defect report instead of
creating a duplicate defect.

### 20.9 Overall Testing Status

| Testing Activity | Status |
|------------------|--------|
| Test Planning | Completed |
| Test Case Design | Completed |
| Manual Functional Testing | Completed with 1 Blocked Test Case |
| Manual Screenshot Evidence | Recorded |
| Manual Defect Documentation | Completed |
| Postman API Test Execution | Pending |
| Automated Assertion Execution | Pending |
| Postman Collection Runner | Pending |
| API Screenshot Evidence | Pending |
| Combined Test Execution Summary | Partially Completed |
| Final Application Quality Assessment | Pending |

The final test summary report will be maintained in:

`06_Test_Reports/Test_Summary.md`

---

## 21. Conclusion

The GivingTree application is being evaluated through
manual functional testing and API automation testing
using a total of 40 planned test cases.

Manual functional testing was completed across seven
application modules using 30 planned test cases.

Out of the 30 manual test cases, 26 passed, 3 failed
and 1 was blocked.

The manual test execution percentage was 96.67%,
with a pass percentage of 89.66% among executed test cases.

Registration, authentication, charity browsing, donation
processing and donation history functionality generally
worked as expected within the tested scenarios.

Three defects were identified during manual testing:

- DEF_01: Charity image loading failure.
- DEF_02: Donation receipt authentication error.
- DEF_03: Impact page navigation failure.

All identified defects were documented with corresponding
screenshot evidence and remain open for resolution.

The application demonstrated satisfactory functionality
in most manually tested scenarios. However, the receipt
accessibility and transparency navigation issues require
resolution to improve application reliability and user experience.

The additional 10 Postman API automation test cases will
evaluate backend functionality, API responses, authentication,
input validation and donation processing.

Automated JavaScript assertions and the Postman Collection
Runner will be used to validate API behavior and improve
the repeatability of test execution.

The final application quality assessment will be prepared
after completing manual and API automation testing and
reviewing the combined execution results.

**Total Planned Test Cases:** 40

**Manual Test Cases:** 30

**API Test Cases:** 10

**Current Execution Status:** Manual Testing Completed

**Manual Test Result:** 26 Passed, 3 Failed, 1 Blocked

**API Automation Status:** Pending

**Total Confirmed Defects:** 3

**Overall Execution Percentage:** 72.50%

**Final Assessment:** Manual testing completed with open
defects; combined assessment pending API automation testing.

---

**Prepared By**

Dikshith S — 1MS24IS406

Akshay Kumar — 1MS24IS403

Department of Information Science and Engineering

M. S. Ramaiah Institute of Technology

**Subject: Software Testing**
