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
| Actual Execution Date | To be recorded |
| Version | 1.0 |
| Testing Type | Manual Functional Testing |
| Total Manual Test Cases | 30 |

---

## 1. Introduction

This document records the execution of manual test cases designed for the GivingTree application.

The objective of test execution is to verify the functional behavior of the application by comparing actual results with expected results.

Each test case will be assigned an execution status based on the observed application behavior. Any identified defects will be documented separately with appropriate screenshot evidence.

The test cases are derived from:

`02_Test_Case_Design/Test_Cases.md`

A total of 30 manual test cases will be executed across seven application modules.

The additional 10 Postman API automation test cases will be executed and documented separately in:

`05_Test_Automation/Postman_Tests.md`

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
| Testing Method | Manual Black-Box Testing |
| Sample Data | Three seeded charities |

## 3. Pre-Execution Checklist

- [ ] MongoDB service is running.
- [ ] Backend server is running.
- [ ] Frontend server is running.
- [ ] GivingTree homepage is accessible.
- [ ] Sample charities are available.
- [ ] Payment simulation mode is verified.
- [ ] Manual test cases are reviewed.
- [ ] Password validation boundaries are confirmed.
- [ ] Donation amount boundaries are confirmed.
- [ ] Recurring donation options are verified.
- [ ] Test data is prepared.
- [ ] Screenshot folders are created.

## 4. Test Execution Status

| Status | Description |
|--------|-------------|
| Pass | Actual result matches the expected result |
| Fail | Actual result differs from the expected result |
| Blocked | Test cannot be completed due to an environmental issue, missing dependency or unconfirmed requirement |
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
| Negative Donation Amount | -10 |
| Zero Donation Amount | 0 |
| Minimum Password Length (L) | To be verified |
| Minimum Donation Amount (M) | To be verified |
| Recurring Interval | To be verified |

Fresh email addresses will be used wherever necessary to avoid conflicts with existing accounts.

The actual test data used during execution will be recorded if it differs from the planned data.

No real financial transactions will be performed.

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
## 12. Transparency Dashboard — Test Execution

**Module:** Transparency Dashboard

**Total Test Cases:** 2

**Precondition:** Charity and fundraising information is available.

| Test ID | Test Scenario | Expected Result | Actual Result | Status | Defect ID |
|---------|---------------|-----------------|---------------|--------|-----------|
| TRN_01 | View transparency dashboard | Fund allocation information displayed | Pending | Not Executed | — |
| TRN_02 | Verify transparency data consistency | Displayed information matches corresponding source data | Pending | Not Executed | — |

### Screenshot Evidence

Location: `07_Screenshots/Transparency/`

| Test ID | Planned Screenshot | Evidence Status |
|---------|--------------------|-----------------|
| TRN_01 | TRN_01.png | Pending |
| TRN_02 | TRN_02.png | Pending |

### Module Observations

To be updated after execution.

---

## 13. Module-Wise Test Execution Summary

| Module | Total | Passed | Failed | Blocked | Not Executed |
|--------|-------|--------|--------|---------|--------------|
| User Registration | 6 | 0 | 0 | 0 | 6 |
| Login and Logout | 5 | 0 | 0 | 0 | 5 |
| Charity Browsing | 4 | 0 | 0 | 0 | 4 |
| One-Time Donation | 6 | 0 | 0 | 0 | 6 |
| Recurring Donation | 4 | 0 | 0 | 0 | 4 |
| Donor Dashboard and Receipts | 3 | 0 | 0 | 0 | 3 |
| Transparency Dashboard | 2 | 0 | 0 | 0 | 2 |
| **Total** | **30** | **0** | **0** | **0** | **30** |

The above table represents the initial execution status. It will be updated after completing the manual test cases.

## 14. Technique-Wise Test Execution Summary

| Testing Technique | Total | Passed | Failed | Blocked | Not Executed |
|-------------------|-------|--------|--------|---------|--------------|
| Equivalence Partitioning (EP) | 16 | 0 | 0 | 0 | 16 |
| Boundary Value Analysis (BVA) | 5 | 0 | 0 | 0 | 5 |
| Decision Table Testing (DTT) | 5 | 0 | 0 | 0 | 5 |
| State Transition Testing (STT) | 4 | 0 | 0 | 0 | 4 |
| **Total** | **30** | **0** | **0** | **0** | **30** |

## 15. Test Execution Metrics

| Metric | Current Value |
|--------|---------------|
| Total Planned Manual Test Cases | 30 |
| Total Executed Test Cases | 0 |
| Passed Test Cases | 0 |
| Failed Test Cases | 0 |
| Blocked Test Cases | 0 |
| Not Executed Test Cases | 30 |
| Execution Percentage | 0% |
| Pass Percentage | Not Applicable |
| Fail Percentage | Not Applicable |
| Confirmed Defects Recorded | 0 |

### 15.1 Execution Percentage

Execution Percentage = (Executed Test Cases / Total Planned Test Cases) × 100

### 15.2 Pass Percentage

Pass Percentage = (Passed Test Cases / Executed Test Cases) × 100

### 15.3 Fail Percentage

Fail Percentage = (Failed Test Cases / Executed Test Cases) × 100

Executed Test Cases = Passed Test Cases + Failed Test Cases

Pass and fail percentages will be calculated only after at least one test case has been executed.

## 16. Defect Summary

Any defects identified during test execution will be recorded in the following table.

| Defect ID | Related Test ID | Module | Description | Severity | Priority | Status |
|-----------|-----------------|--------|-------------|----------|----------|--------|
| — | — | — | No confirmed defects recorded yet | — | — | — |

Individual defect reports will be maintained in:

`04_Defect_Reports/`

Each defect report will include:

- Defect ID and title.
- Related test case ID.
- Module name.
- Preconditions.
- Steps to reproduce.
- Expected result.
- Actual result.
- Severity and priority.
- Defect status.
- Reported date.
- Reported by.
- Screenshot evidence.

Known application limitations will be distinguished from newly identified defects.

## 17. Test Execution Log

The execution log records the actual testing activities performed by the team members.

| Session | Actual Date | Executed By | Module / Test IDs | Observations |
|---------|-------------|-------------|-------------------|--------------|
| 1 | Pending | Dikshith S | Registration | Pending |
| 2 | Pending | Dikshith S | Login and Logout | Pending |
| 3 | Pending | Dikshith S | Charity Browsing | Pending |
| 4 | Pending | Akshay Kumar | One-Time Donation | Pending |
| 5 | Pending | Akshay Kumar | Recurring Donation | Pending |
| 6 | Pending | Akshay Kumar | Donor Dashboard and Receipts | Pending |
| 7 | Pending | Akshay Kumar | Transparency Dashboard | Pending |

The assigned team members represent the planned division of responsibilities. Actual execution details will be updated after testing.

## 18. Execution Issues and Observations

The following information will be recorded during testing:

- Application behavior observed during execution.
- Input validation issues.
- Authentication and authorization issues.
- Donation processing issues.
- Dashboard and receipt-related issues.
- Environmental issues affecting test execution.
- Differences between expected and actual behavior.
- Known application limitations.
- Blocked test cases and their reasons.

Detailed observations will be added after executing the corresponding test cases.

## 19. API Automation Execution Reference

The 10 API automation test cases designed in the Test Case Design document will be executed using Postman.

| Parameter | Details |
|-----------|---------|
| Automation Tool | Postman |
| Assertion Language | JavaScript |
| Total API Test Cases | 10 |
| Test Case IDs | PM_01 to PM_10 |
| Current Status | Not Executed |

API execution documentation:

`05_Test_Automation/Postman_Tests.md`

Postman collection:

`05_Test_Automation/GivingTree_API_Tests.postman_collection.json`

The manual and API automation results will be combined in:

`06_Test_Reports/Test_Summary.md`

## 20. Conclusion

This document provides a structured approach for recording the execution of 30 manual test cases across seven functional modules of the GivingTree application.

The test execution process will evaluate the application by comparing actual results with expected results and documenting any identified defects.

Screenshot evidence will be collected to support the recorded results.

The final execution metrics, defect statistics and application quality assessment will be prepared after completing manual testing and Postman API automation testing.

**Current Execution Status:** Not Started

**Final Assessment:** Pending Test Execution

---

**Prepared By**

Dikshith S — 1MS24IS406

Akshay Kumar — 1MS24IS403

Department of Information Science and Engineering

M. S. Ramaiah Institute of Technology

**Subject: Software Testing**
