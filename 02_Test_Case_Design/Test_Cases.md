# Test Plan — GivingTree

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
| Planned Date | 25/11/2026 |
| Version | 1.0 |
| Manual Test Cases | 30 |
| Postman API Test Cases | 10 |
| Total Planned Test Cases | 40 |

---

## 1. Introduction

GivingTree is a web-based non-profit donation platform that
allows users to discover charitable organizations, make
one-time and recurring donations, view donation history
and access transparency information.

This test plan defines the scope, testing strategy, test
case coverage, environment and deliverables for evaluating
the GivingTree application.

### Application Source

https://github.com/tmrinvee/Non-Profit-Donation-Platform-with-MERN

## 2. Testing Objectives

- Verify the functional behavior of the application.
- Validate user inputs and authentication.
- Verify charity browsing and donation workflows.
- Validate donor dashboard, receipts and transparency features.
- Verify backend functionality using Postman.
- Identify and document defects with screenshot evidence.
- Prepare a final test execution summary.

## 3. Testing Scope

### 3.1 In-Scope Features

| Module | Testing Coverage |
|--------|------------------|
| User Registration | Account creation and input validation |
| Login and Logout | Authentication and protected page access |
| Charity Browsing | Charity listings, details and fundraising goals |
| One-Time Donation | Donation processing and amount validation |
| Recurring Donation | Recurring requests and frequency switching |
| Donor Dashboard and Receipts | Donation history, details and receipts |
| Transparency Dashboard | Impact page and fund allocation information |
| API Automation | REST API responses, authentication and backend validation |

### 3.2 Out-of-Scope Features

- Live Stripe payments and actual financial transactions.
- Administrative dashboard and charity management.
- Performance and load testing.
- Comprehensive security testing.
- Cross-browser and mobile compatibility testing.
- Production deployment and source-code modification.

---

## 4. Testing Strategy

### 4.1 Manual Functional Testing

Manual black-box testing will be performed through the
GivingTree user interface by comparing actual application
behavior with expected results.

A total of 30 manual test cases will cover seven
functional modules.

### 4.2 API Automation Testing

Postman will be used to execute 10 REST API test cases.

JavaScript assertions will validate HTTP status codes,
response data, authentication, input validation and
donation processing.

### 4.3 Test Design Techniques

| Technique | Description |
|-----------|-------------|
| Equivalence Partitioning (EP) | Testing valid and invalid input classes |
| Boundary Value Analysis (BVA) | Testing values at and near input limits |
| Decision Table Testing (DTT) | Testing combinations of conditions and outcomes |
| State Transition Testing (STT) | Testing changes between application states |

---

## 5. Planned Test Cases

### 5.1 User Registration

**Total Test Cases:** 6

| Test ID | Test Scenario | Technique |
|---------|---------------|-----------|
| REG_01 | Verify registration with valid details | EP |
| REG_02 | Verify registration with an invalid email | EP |
| REG_03 | Verify registration with empty required fields | EP |
| REG_04 | Verify registration with a duplicate email | DTT |
| REG_05 | Verify password below minimum length | BVA |
| REG_06 | Verify registration with minimum password length | BVA |

### 5.2 Login and Logout

**Total Test Cases:** 5

| Test ID | Test Scenario | Technique |
|---------|---------------|-----------|
| LOG_01 | Verify login with valid credentials | DTT |
| LOG_02 | Verify login with an incorrect password | DTT |
| LOG_03 | Verify login with an unregistered email | DTT |
| LOG_04 | Verify login with empty credentials | EP |
| LOG_05 | Verify logout and protected dashboard access | STT |

### 5.3 Charity Browsing

**Total Test Cases:** 4

| Test ID | Test Scenario | Technique |
|---------|---------------|-----------|
| CHR_01 | Verify available charity listings and images | EP |
| CHR_02 | Verify selected charity details | EP |
| CHR_03 | Verify fundraising goal and displayed progress | EP |
| CHR_04 | Verify navigation between different charities | STT |

### 5.4 One-Time Donation

**Total Test Cases:** 6

| Test ID | Test Scenario | Technique |
|---------|---------------|-----------|
| DON_01 | Verify valid one-time donation | EP |
| DON_02 | Verify donation with a negative amount | EP |
| DON_03 | Verify donation with a zero amount | BVA |
| DON_04 | Verify donation with an empty amount | EP |
| DON_05 | Verify donation with the minimum valid amount | BVA |
| DON_06 | Verify donation attempt without authentication | DTT |

### 5.5 Recurring Donation

**Total Test Cases:** 4

| Test ID | Test Scenario | Technique |
|---------|---------------|-----------|
| REC_01 | Verify valid recurring donation | EP |
| REC_02 | Verify recurring donation with a negative amount | EP |
| REC_03 | Verify recurring donation with a zero amount | BVA |
| REC_04 | Verify switching from one-time to recurring donation | STT |

### 5.6 Donor Dashboard and Receipts

**Total Test Cases:** 3

| Test ID | Test Scenario | Technique |
|---------|---------------|-----------|
| DSH_01 | Verify donation history after a donation | STT |
| DSH_02 | Verify displayed donation details | EP |
| DSH_03 | Verify donation receipt accessibility | EP |

### 5.7 Transparency Dashboard

**Total Test Cases:** 2

| Test ID | Test Scenario | Technique |
|---------|---------------|-----------|
| TRN_01 | Verify transparency dashboard accessibility | EP |
| TRN_02 | Verify transparency data consistency | EP |

### 5.8 Postman API Automation

**Total Test Cases:** 10

**Base URL:** `http://localhost:5000`

| Test ID | Test Scenario | Method | API Endpoint |
|---------|---------------|--------|--------------|
| PM_01 | Valid user registration | POST | /api/auth/register |
| PM_02 | Duplicate email registration | POST | /api/auth/register |
| PM_03 | Valid user login | POST | /api/auth/login |
| PM_04 | Invalid login credentials | POST | /api/auth/login |
| PM_05 | Retrieve charity listings | GET | /api/charities |
| PM_06 | Valid one-time donation | POST | /api/donations/one-time |
| PM_07 | Negative donation amount | POST | /api/donations/one-time |
| PM_08 | Valid recurring donation | POST | /api/donations/recurring |
| PM_09 | Unauthorized donation request | POST | /api/donations/one-time |
| PM_10 | Retrieve transparency data | GET | /api/donations/transparency |

### 5.9 Module-Wise Test Case Distribution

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

### 5.10 Technique-Wise Test Case Distribution

| Testing Technique | Manual Test Cases |
|-------------------|------------------:|
| Equivalence Partitioning (EP) | 16 |
| Boundary Value Analysis (BVA) | 5 |
| Decision Table Testing (DTT) | 5 |
| State Transition Testing (STT) | 4 |
| **Total** | **30** |

DON_03 and REC_03 are classified as lower-bound probes
in the test design. Zero is an invalid input rather than
a strict adjacent-boundary value for the minimum amount
of 5 USD.

Detailed test steps, test data, expected results, decision
tables and state transition diagrams are maintained in:

`02_Test_Case_Design/Test_Cases.md`

---

## 6. Test Environment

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
| API Testing Tool | Postman |
| Assertion Language | JavaScript |
| Authentication | JWT Bearer Token |
| Payment Mode | Stripe Simulation Mode |
| Sample Data | Three seeded charities |
| Version Control | Git and GitHub |

## 7. Test Data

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

Fresh email addresses will be used wherever necessary.
Only dummy accounts and simulated donations will be used.

---

## 8. Entry and Exit Criteria

### 8.1 Entry Criteria

- Frontend, backend and MongoDB services are running.
- Seeded charity data is available.
- Test cases and test data are prepared.
- Stripe simulation mode is configured.
- Manual and API testing tools are ready.

### 8.2 Exit Criteria

- All 40 planned test cases are accounted for.
- Execution results and screenshot evidence are recorded.
- Failed and blocked test cases are documented.
- Identified defects are reported.
- Postman assertion results and collection are documented.
- Final test summary is prepared.

Open defects may remain at the end of the academic testing
activity, provided they are properly documented.

## 9. Roles, Schedule and Risk Management

### 9.1 Roles and Responsibilities

| Team Member | USN | Assigned Responsibilities |
|-------------|-----|---------------------------|
| Dikshith S | 1MS24IS406 | Application setup, registration, login, charity browsing, Postman testing and repository documentation |
| Akshay Kumar | 1MS24IS403 | One-time donation, recurring donation, dashboard, receipts, transparency, defect reports and test summary |

Both members will contribute to test planning, test case
design, evidence collection and final demonstration.

### 9.2 Test Schedule

| Activity | Planned Date |
|----------|--------------|
| Application Setup | 25/11/2026 |
| Test Planning | 25/11/2026 |
| Test Case Design | 25/11/2026 |
| Manual Test Execution | 25/11/2026 |
| Defect Reporting | 25/11/2026 |
| Postman API Testing | 25/11/2026 |
| Test Summary and Documentation | 25/11/2026 |

**Planned Completion Date:** 25/11/2026

### 9.3 Risks and Mitigation

| Risk | Mitigation |
|------|------------|
| Database or server failure | Verify and restart required services |
| Duplicate test accounts | Use fresh email addresses |
| Stripe configuration unavailable | Use simulation mode |
| Invalid or expired JWT token | Obtain a fresh token through login |
| Existing application defects | Document failed and blocked test cases |
| Missing screenshot evidence | Capture evidence during execution |
| Exposure of authentication tokens | Remove sensitive tokens before GitHub upload |

---

## 10. Test Deliverables

| Deliverable | File or Folder |
|-------------|----------------|
| Project Overview | README.md |
| Test Plan | 01_Test_Plan/Test_Plan.md |
| Test Case Design | 02_Test_Case_Design/Test_Cases.md |
| Manual Test Execution | 03_Test_Execution/Test_Execution.md |
| Defect Reports | 04_Defect_Reports/ |
| Postman Testing Report | 05_Test_Automation/Postman_Tests.md |
| Postman Collection | 05_Test_Automation/GivingTree_API_Tests.postman_collection.json |
| Final Test Summary | 06_Test_Reports/Test_Summary.md |
| Screenshot Evidence | 07_Screenshots/ |
| Project Conclusion | Conclusion.md |

Manual and API execution results will be documented
separately. Identified defects will be linked to their
corresponding test cases.

The combined testing results will be maintained in the
final test summary report.

---

## Conclusion

This test plan defines the testing approach for GivingTree
using 30 manual functional test cases and 10 Postman API
test cases.

The testing activity focuses on functional verification,
input validation, authentication, donation processing
and defect identification.

**Total Planned Test Cases:** 40

**Manual Test Cases:** 30

**Postman API Test Cases:** 10

**Planned Completion Date:** 25/11/2026

---

**Prepared By**

Dikshith S — 1MS24IS406

Akshay Kumar — 1MS24IS403

Department of Information Science and Engineering

M. S. Ramaiah Institute of Technology

**Subject:** Software Testing
