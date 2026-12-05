# Test Case Design — GivingTree

| Item | Details |
|------|---------|
| Subject | Software Testing |
| Project | Online Donation and Fundraising Management System |
| Application Under Test | GivingTree |
| Team Member 1 | Dikshith S (1MS24IS406) |
| Team Member 2 | Akshay Kumar (1MS24IS403) |
| College | M. S. Ramaiah Institute of Technology |
| Department | Information Science and Engineering |
| Semester | VII |
| Project Date | 25/11/2026 |
| Version | 1.0 |
| Manual Test Cases | 30 |
| Postman API Test Cases | 10 |
| Total Test Cases | 40 |

---

## 1. Introduction

This document contains the test cases designed to verify
the functional behavior of the GivingTree application.

A total of 40 test cases are designed, consisting of
30 manual functional test cases and 10 Postman API
test cases.

The test cases cover valid inputs, invalid inputs,
boundary conditions, authentication and application
state transitions.

## 2. Test Design Techniques

| Technique | Abbreviation | Description |
|-----------|--------------|-------------|
| Equivalence Partitioning | EP | Divides inputs into valid and invalid classes |
| Boundary Value Analysis | BVA | Tests values at and near input boundaries |
| Decision Table Testing | DTT | Tests combinations of conditions and outcomes |
| State Transition Testing | STT | Tests transitions between application states |

## 3. Test Data

| Parameter | Test Data |
|-----------|-----------|
| Valid Name | Test Donor |
| Valid Email | donor.test@example.com |
| Valid Password | Test@12345 |
| Invalid Email | donortest |
| Incorrect Password | Wrong@123 |
| Unregistered Email | unknown.donor@example.com |
| Minimum Password Length | 6 characters |
| Below Minimum Password Length | 5 characters |
| Valid One-Time Donation | 50 USD |
| Valid Recurring Donation | 25 USD |
| Negative Donation Amount | -10 USD |
| Zero Donation Amount | 0 USD |
| Minimum Donation Amount | 5 USD |
| Recurring Frequency | Monthly |
| API Test Email | postman.donor001@example.com |
| API Invalid Password | WrongPassword@123 |

Only dummy accounts and simulated donations are used.
Fresh email addresses may be used wherever necessary.

---

## 4. User Registration

**Total Test Cases:** 6

**Precondition:** User is logged out and the registration
page is accessible.

| Test ID | Technique | Test Scenario | Test Steps | Expected Result |
|---------|-----------|---------------|------------|-----------------|
| REG_01 | EP | Valid registration | Enter valid name, email and password. Submit registration form. | Account is created successfully. |
| REG_02 | EP | Invalid email | Enter valid name and password with email `donortest`. Submit form. | Registration is rejected with email validation. |
| REG_03 | EP | Empty required fields | Leave registration fields empty and submit form. | Submission is prevented with required field validation. |
| REG_04 | DTT | Duplicate email | Enter an already registered email with valid name and password. Submit form. | Duplicate registration is rejected with an appropriate error message. |
| REG_05 | BVA | Password below minimum length | Enter valid name, fresh email and a five-character password. Submit form. | Registration is rejected due to insufficient password length. |
| REG_06 | BVA | Minimum password length | Enter valid name, fresh email and a six-character password. Submit form. | Account is created successfully. |

---

## 5. Login and Logout

**Total Test Cases:** 5

**Precondition:** A valid registered donor account exists.

| Test ID | Technique | Test Scenario | Test Steps | Expected Result |
|---------|-----------|---------------|------------|-----------------|
| LOG_01 | DTT | Valid login | Enter registered email and correct password. Click Sign In. | User is authenticated successfully and can access the dashboard. |
| LOG_02 | DTT | Incorrect password | Enter registered email and incorrect password. Click Sign In. | Login is rejected with an invalid credentials message. |
| LOG_03 | DTT | Unregistered email | Enter an unregistered email and a password. Click Sign In. | Login is rejected with an appropriate error message. |
| LOG_04 | EP | Empty credentials | Leave email and password fields empty. Click Sign In. | Login submission is prevented. |
| LOG_05 | STT | Logout and protected dashboard access | Log in, access dashboard, log out and attempt to access dashboard again. | User is logged out and redirected to Sign In when accessing the protected dashboard. |

---

## 6. Charity Browsing

**Total Test Cases:** 4

**Precondition:** Seeded charity data is available.

| Test ID | Technique | Test Scenario | Test Steps | Expected Result |
|---------|-----------|---------------|------------|-----------------|
| CHR_01 | EP | View available charities | Open the Discover page and inspect charity cards. | Available charities and their images are displayed correctly. |
| CHR_02 | EP | View charity details | Select a charity and inspect its description, goals and updates. | Correct details of the selected charity are displayed. |
| CHR_03 | EP | Verify fundraising goal | Compare displayed fundraising progress with target and raised amounts. | Displayed fundraising percentage matches the calculated percentage after rounding. |
| CHR_04 | STT | Navigate between charities | Open different charity detail pages from the Discover page. | Details of the newly selected charity are displayed correctly. |

---

## 7. One-Time Donation

**Total Test Cases:** 6

**Precondition:** A registered donor, available charity
and payment simulation mode.

The donor must be logged out for DON_06.

| Test ID | Technique | Test Scenario | Test Steps | Expected Result |
|---------|-----------|---------------|------------|-----------------|
| DON_01 | EP | Valid one-time donation | Log in, select a charity, choose One-time, enter 50 USD and submit. | Donation is accepted and recorded successfully in simulation mode. |
| DON_02 | EP | Negative donation amount | Select One-time and attempt to enter -10 USD. | Negative amount is rejected and donation is prevented. |
| DON_03 | BVA | Zero donation amount | Enter 0 USD and attempt to submit donation. | Zero amount is rejected with validation. |
| DON_04 | EP | Empty donation amount | Clear the donation amount field and attempt submission. | Donation submission is prevented. |
| DON_05 | BVA | Minimum donation amount | Enter 5 USD, submit donation and verify the donor dashboard. | Minimum valid donation is accepted and recorded correctly. |
| DON_06 | DTT | Unauthenticated donation | Log out, select a charity and attempt to donate. | User is required to authenticate before donating. |

---

## 8. Recurring Donation

**Total Test Cases:** 4

**Precondition:** Authenticated donor, available charity
and payment simulation mode.

| Test ID | Technique | Test Scenario | Test Steps | Expected Result |
|---------|-----------|---------------|------------|-----------------|
| REC_01 | EP | Valid recurring donation | Select Monthly frequency, enter 25 USD and submit donation. | Recurring donation request is recorded successfully with pending status in simulation mode. |
| REC_02 | EP | Negative recurring amount | Select Monthly and attempt to enter -10 USD. | Negative amount is rejected and submission is prevented. |
| REC_03 | BVA | Zero recurring amount | Select Monthly, enter 0 USD and attempt submission. | Zero amount is rejected with validation. |
| REC_04 | STT | Donation frequency switching | Switch from One-time to Monthly, enter 25 USD, submit and inspect dashboard. | Donation is recorded with the selected recurring frequency. |

---

## 9. Donor Dashboard and Receipts

**Total Test Cases:** 3

**Precondition:** Authenticated donor with existing
simulated donation records.

| Test ID | Technique | Test Scenario | Test Steps | Expected Result |
|---------|-----------|---------------|------------|-----------------|
| DSH_01 | STT | Verify donation history | Complete a donation and open the donor dashboard. | Newly recorded donation appears in the donation history. |
| DSH_02 | EP | Verify donation details | Inspect charity name, donation amount and frequency in the dashboard. | Displayed details match the submitted donation information. |
| DSH_03 | EP | Access donation receipt | Select an eligible successful donation and click View receipt. | Donation receipt is accessible and contains correct donation details. |

---

## 10. Transparency Dashboard

**Total Test Cases:** 2

**Precondition:** Charity and fundraising information
is available.

| Test ID | Technique | Test Scenario | Test Steps | Expected Result |
|---------|-----------|---------------|------------|-----------------|
| TRN_01 | EP | View transparency dashboard | Click Impact in the application navigation. | Transparency dashboard opens and displays fund allocation information. |
| TRN_02 | EP | Verify transparency data consistency | Compare displayed transparency information with corresponding source data. | Displayed transparency information matches the source data. |

---

## 11. Postman API Test Cases

**Total Test Cases:** 10

**Base URL:** `http://localhost:5000`

**Precondition:** Backend server and MongoDB are running,
seeded charity data is available and Postman is configured.

| Test ID | Test Scenario | Method | API Endpoint | Test Input / Condition | Expected Result |
|---------|---------------|--------|--------------|------------------------|-----------------|
| PM_01 | Valid user registration | POST | /api/auth/register | Valid name, fresh email and password | 201 Created; account registered successfully. |
| PM_02 | Duplicate email registration | POST | /api/auth/register | Email already registered in PM_01 | 409 Conflict; duplicate registration rejected. |
| PM_03 | Valid user login | POST | /api/auth/login | Registered email and correct password | 200 OK; JWT token and user details returned. |
| PM_04 | Invalid login credentials | POST | /api/auth/login | Registered email and incorrect password | 401 Unauthorized; invalid credentials message returned. |
| PM_05 | Retrieve charity listings | GET | /api/charities | Request without authentication | 200 OK; available charity data returned. |
| PM_06 | Valid one-time donation | POST | /api/donations/one-time | Valid JWT, charity ID and amount of 50 USD | 201 Created; donation recorded successfully. |
| PM_07 | Negative donation amount | POST | /api/donations/one-time | Valid JWT, charity ID and amount of -10 USD | 400 or 422; negative amount rejected and no donation created. |
| PM_08 | Valid recurring donation | POST | /api/donations/recurring | Valid JWT, charity ID, 25 USD and monthly frequency | 201 Created; recurring donation recorded with pending status in simulation mode. |
| PM_09 | Unauthorized donation request | POST | /api/donations/one-time | Valid donation data without JWT | 401 Unauthorized; donation request rejected. |
| PM_10 | Retrieve transparency data | GET | /api/donations/transparency | Request without authentication | 200 OK; transparency summary and charity information returned. |

### API Authentication Requirements

| Test Cases | Authorization |
|------------|---------------|
| PM_01 – PM_05 | No Auth |
| PM_06 – PM_08 | JWT Bearer Token |
| PM_09 | Intentionally omitted |
| PM_10 | No Auth |

Detailed request bodies, JavaScript assertion scripts and
API execution results are maintained in:

`05_Test_Automation/Postman_Tests.md`

---

## 12. Equivalence Partitioning

Input values are divided into valid and invalid classes
to reduce redundant testing.

| Input Field | Valid Partition | Invalid Partition | Related Test Cases |
|-------------|-----------------|-------------------|--------------------|
| Registration Email | Correct email format | Incorrect email format | REG_01, REG_02 |
| Registration Fields | Required fields completed | Required fields empty | REG_01, REG_03 |
| Login Credentials | Required fields completed | Required fields empty | LOG_04 |
| One-Time Donation | Valid donation amount | Negative or empty amount | DON_01, DON_02, DON_04 |
| Recurring Donation | Valid donation amount | Negative amount | REC_01, REC_02 |
| Charity Selection | Available charity | Not applicable to selected scenarios | CHR_01, CHR_02, CHR_03 |
| Donation Details | Correct donation information | Incorrect or inaccessible information | DSH_02, DSH_03 |
| Transparency Information | Accessible and consistent information | Inaccessible or inconsistent information | TRN_01, TRN_02 |

---

## 13. Boundary Value Analysis

### 13.1 Password Length

Minimum password length (L) = 6 characters.

| Test Input | Boundary Position | Expected Result | Test ID |
|------------|-------------------|-----------------|---------|
| 5 characters | L - 1 | Rejected | REG_05 |
| 6 characters | L | Accepted | REG_06 |

### 13.2 Donation Amount

Minimum donation amount (M) = 5 USD.

| Test Input | Boundary Position | Expected Result | Test ID |
|------------|-------------------|-----------------|---------|
| 0 USD | Invalid lower-bound probe | Rejected | DON_03 |
| 5 USD | M | Accepted | DON_05 |
| 0 USD | Invalid recurring amount | Rejected | REC_03 |

Zero-value donation tests are retained as lower-bound
invalid-input probes in the existing test design.

Zero is not the strict adjacent boundary of 5 USD.
Additional adjacent-boundary values are outside the
selected 30 manual test cases.

---

## 14. Decision Table Testing

### 14.1 Registration Decision Table

| Conditions / Actions | Rule 1 | Rule 2 |
|----------------------|--------|--------|
| Required fields valid | Yes | Yes |
| Email already registered | No | Yes |
| Account created | Yes | No |
| Duplicate email error | No | Yes |
| Related Test Case | REG_01 | REG_04 |

### 14.2 Login Decision Table

| Conditions / Actions | Rule 1 | Rule 2 | Rule 3 |
|----------------------|--------|--------|--------|
| Email registered | Yes | Yes | No |
| Password matches registered account | Yes | No | N/A |
| Login successful | Yes | No | No |
| Invalid credentials error | No | Yes | Yes |
| Related Test Case | LOG_01 | LOG_02 | LOG_03 |

### 14.3 Donation Authentication Decision Table

| Conditions / Actions | Rule 1 | Rule 2 |
|----------------------|--------|--------|
| User authenticated | Yes | No |
| Donation amount valid | Yes | Yes |
| Donation permitted | Yes | No |
| Authentication required | No | Yes |
| Related Test Case | DON_01 | DON_06 |

The successful scenarios in the registration and donation
decision tables serve as reference conditions for comparison.

---

## 15. State Transition Testing

### 15.1 Login and Logout

**Related Test Case:** LOG_05

```mermaid
stateDiagram-v2
    [*] --> LoggedOut
    LoggedOut --> LoggedIn: Valid login
    LoggedIn --> Dashboard: Open dashboard
    Dashboard --> LoggedOut: Logout
    LoggedOut --> SignIn: Attempt protected access
    SignIn --> LoggedIn: Valid login
```

### 15.2 Charity Navigation

**Related Test Case:** CHR_04

```mermaid
stateDiagram-v2
    [*] --> Discover
    Discover --> CharityA: Select charity A
    CharityA --> Discover: Return to Discover
    Discover --> CharityB: Select charity B
    CharityB --> Discover: Return to Discover
    Discover --> CharityC: Select charity C
```

### 15.3 Donation Frequency Switching

**Related Test Case:** REC_04

```mermaid
stateDiagram-v2
    [*] --> OneTime
    OneTime --> Monthly: Select Monthly
    Monthly --> OneTime: Select One-time
    Monthly --> RecurringRecorded: Submit valid donation
    RecurringRecorded --> Pending: Simulation mode
```

### 15.4 Donation History

**Related Test Case:** DSH_01

```mermaid
stateDiagram-v2
    [*] --> Authenticated
    Authenticated --> DonationForm: Select charity
    DonationForm --> DonationRecorded: Submit valid donation
    DonationRecorded --> Dashboard: Open dashboard
    Dashboard --> HistoryDisplayed: View donation history
```

---

## 16. Test Case Summary

### 16.1 Module-Wise Test Case Distribution

| Module | Manual Test Cases | API Test Cases | Total |
|--------|------------------:|---------------:|------:|
| User Registration | 6 | 2 | 8 |
| Login and Logout | 5 | 2 | 7 |
| Charity Browsing | 4 | 1 | 5 |
| One-Time Donation | 6 | 3 | 9 |
| Recurring Donation | 4 | 1 | 5 |
| Donor Dashboard and Receipts | 3 | 0 | 3 |
| Transparency Dashboard | 2 | 1 | 3 |
| **Total** | **30** | **10** | **40** |

### 16.2 Technique-Wise Manual Test Case Distribution

| Testing Technique | Test Cases |
|-------------------|-----------:|
| Equivalence Partitioning (EP) | 16 |
| Boundary Value Analysis (BVA) | 5 |
| Decision Table Testing (DTT) | 5 |
| State Transition Testing (STT) | 4 |
| **Total** | **30** |

### 16.3 Overall Test Case Distribution

| Testing Type | Designed Test Cases |
|--------------|--------------------:|
| Manual Functional Testing | 30 |
| Postman API Testing | 10 |
| **Total** | **40** |

---

## Conclusion

A total of 40 test cases have been designed for the
GivingTree application, covering seven functional modules
and the corresponding backend API endpoints.

The manual test cases apply Equivalence Partitioning,
Boundary Value Analysis, Decision Table Testing and
State Transition Testing.

Actual execution results are maintained separately in
the manual execution and Postman testing reports.

---

**Prepared By**

Dikshith S — 1MS24IS406

Akshay Kumar — 1MS24IS403

Department of Information Science and Engineering

M. S. Ramaiah Institute of Technology

**Subject:** Software Testing
