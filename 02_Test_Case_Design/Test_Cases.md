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

This test plan defines the objectives, scope, testing strategy,
resources, environment and deliverables for testing the
GivingTree application.

GivingTree is a web-based non-profit donation platform that
allows users to explore charitable organizations, register
as donors, make one-time and recurring donations, view
donation history and access transparency information.

The application will be evaluated using manual functional
testing and Postman API automation testing to identify
functional defects and assess application reliability
within the selected testing scope.

## 2. Application Under Test

| Parameter | Details |
|-----------|---------|
| Application Name | GivingTree |
| Application Type | Web Application |
| Domain | Online Donation and Fundraising |
| Architecture | MERN Stack |
| Frontend | React with Vite |
| Backend | Node.js and Express.js |
| Database | MongoDB |
| Authentication | JSON Web Token (JWT) |
| Payment Integration | Stripe |
| Testing Environment | Local Development Environment |
| Payment Testing Mode | Simulation Mode |

### Application Source

GitHub Repository:

https://github.com/tmrinvee/Non-Profit-Donation-Platform-with-MERN

### Application Overview

GivingTree provides a platform for donors to discover
charitable organizations and contribute towards fundraising
initiatives.

The application supports:

- User registration and authentication.
- Charity browsing and fundraising information.
- One-time and recurring donations.
- Donor dashboard and donation history.
- Donation receipt accessibility.
- Transparency and fund allocation information.

---

## 3. Testing Objectives

The main objectives of testing are:

- Verify the functional behavior of the application.
- Validate user registration and authentication.
- Verify charity browsing and fundraising information.
- Validate one-time and recurring donation workflows.
- Verify donation amount and password input validation.
- Verify donation history and receipt accessibility.
- Validate transparency dashboard functionality.
- Verify backend API responses and authentication.
- Identify and document application defects.
- Record test execution results with screenshot evidence.
- Prepare a consolidated test summary report.

## 4. Testing Scope

### 4.1 In-Scope Features

| Module | Features to be Tested |
|--------|-----------------------|
| User Registration | Valid registration, invalid email, empty fields, duplicate email and password validation |
| Login and Logout | Valid login, invalid credentials, logout and protected dashboard access |
| Charity Browsing | Charity listings, charity details, fundraising goals and navigation |
| One-Time Donation | Valid donations, invalid amounts, minimum amount and authentication requirements |
| Recurring Donation | Valid recurring donations, invalid amounts and frequency switching |
| Donor Dashboard and Receipts | Donation history, donation details and receipt accessibility |
| Transparency Dashboard | Impact page navigation, fund allocation and data consistency |
| API Automation | Registration, authentication, charity retrieval, donation processing and transparency APIs |

### 4.2 Out-of-Scope Features

- Live Stripe payment processing.
- Actual financial transactions and recurring deductions.
- Administrative dashboard and charity management.
- Performance and load testing.
- Comprehensive security and penetration testing.
- Cross-browser and mobile device compatibility testing.
- Production deployment testing.
- Source-code modification and defect fixing.

Testing is limited to the selected functional scenarios
and the local application environment.

---

## 5. Testing Strategy

### 5.1 Manual Functional Testing

Manual black-box testing will be performed through the
GivingTree user interface.

Test cases will be executed by providing valid and invalid
inputs, performing application workflows and comparing
actual results with expected results.

A total of 30 manual test cases will be executed across
seven functional modules.

### 5.2 API Automation Testing

Postman will be used to test the REST API endpoints of
the GivingTree backend.

JavaScript assertions will be implemented to automatically
validate:

- HTTP status codes.
- Response body structure.
- Expected success and error messages.
- JWT authentication responses.
- Charity and donation data.
- Invalid input rejection.
- Unauthorized request rejection.

A total of 10 API test cases will be executed.

### 5.3 Testing Approach

The testing process will follow the sequence below:

1. Understand the application and its functionality.
2. Identify functional modules and testing scope.
3. Prepare the test plan.
4. Design manual and API test cases.
5. Configure the local testing environment.
6. Execute manual test cases.
7. Record actual results and screenshot evidence.
8. Identify and document defects.
9. Execute Postman API tests and automated assertions.
10. Prepare the final test summary and conclusion.

---

## 6. Test Design Techniques

The following black-box test design techniques will be
used for manual functional testing.

| Technique | Description | Application |
|-----------|-------------|-------------|
| Equivalence Partitioning (EP) | Divides inputs into valid and invalid classes | Registration, donation amounts and charity browsing |
| Boundary Value Analysis (BVA) | Tests values at or near input boundaries | Password length and donation amount validation |
| Decision Table Testing (DTT) | Evaluates combinations of conditions and outcomes | Registration, login and donation authentication |
| State Transition Testing (STT) | Verifies transitions between application states | Login, logout, charity navigation and donation workflows |

### Planned Technique Distribution

| Testing Technique | Planned Manual Test Cases |
|-------------------|--------------------------:|
| Equivalence Partitioning | 16 |
| Boundary Value Analysis | 5 |
| Decision Table Testing | 5 |
| State Transition Testing | 4 |
| **Total** | **30** |

The technique distribution represents the primary
classification of each designed manual test case.

Boundary values will be confirmed against the application
before execution. Zero-value donation tests are included
as lower-bound invalid-input probes.

Detailed test cases, decision tables, boundary values
and state transition diagrams are maintained in:

`02_Test_Case_Design/Test_Cases.md`

## 7. Test Case Distribution

### 7.1 Manual Functional Test Cases

| Module | Test Case IDs | Planned Test Cases |
|--------|---------------|-------------------:|
| User Registration | REG_01 – REG_06 | 6 |
| Login and Logout | LOG_01 – LOG_05 | 5 |
| Charity Browsing | CHR_01 – CHR_04 | 4 |
| One-Time Donation | DON_01 – DON_06 | 6 |
| Recurring Donation | REC_01 – REC_04 | 4 |
| Donor Dashboard and Receipts | DSH_01 – DSH_03 | 3 |
| Transparency Dashboard | TRN_01 – TRN_02 | 2 |
| **Total** | | **30** |

### 7.2 Postman API Test Cases

| Module | Test Case IDs | Planned Test Cases |
|--------|---------------|-------------------:|
| User Registration | PM_01 – PM_02 | 2 |
| Authentication | PM_03 – PM_04 | 2 |
| Charity Browsing | PM_05 | 1 |
| Donation Processing | PM_06 – PM_09 | 4 |
| Transparency Dashboard | PM_10 | 1 |
| **Total** | | **10** |

### 7.3 Overall Test Case Distribution

| Testing Type | Planned Test Cases |
|--------------|-------------------:|
| Manual Functional Testing | 30 |
| Postman API Automation Testing | 10 |
| **Total** | **40** |

---

## 8. Test Environment

| Parameter | Details |
|-----------|---------|
| Operating System | Windows |
| Browser | Brave |
| IDE | Kiro |
| Frontend Framework | React with Vite |
| Backend Framework | Node.js and Express.js |
| Node.js Version | v22.14.0 |
| npm Version | 10.9.2 |
| Database | MongoDB 8.0.9 |
| Frontend URL | http://localhost:5173 |
| Backend URL | http://localhost:5000 |
| API Testing Tool | Postman |
| Assertion Language | JavaScript |
| API Data Format | JSON |
| Authentication | JWT Bearer Token |
| Payment Mode | Stripe Simulation Mode |
| Sample Data | Three seeded charities |
| Documentation | Markdown |
| Version Control | Git and GitHub |

### Environment Requirements

- MongoDB service must be running.
- Frontend and backend servers must be accessible.
- Seeded charity data must be available.
- Stripe simulation mode must be configured.
- Test donor accounts must be available.
- Postman must be installed and configured.
- Screenshot evidence folders must be prepared.

## 9. Test Data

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
| API Test Email | postman.donor001@example.com |
| API Invalid Password | WrongPassword@123 |

The password and donation amount limits must be verified
against the application before executing boundary tests.

Fresh test email addresses will be used wherever necessary
to avoid conflicts with existing donor accounts.

Only dummy test data will be used. No real donor information,
payment credentials or financial transactions are involved.

---

## 10. Entry and Exit Criteria

### 10.1 Entry Criteria

Testing can begin when:

- The application source code is available.
- Frontend, backend and database services are running.
- Seeded charity data is available.
- Test plan and test cases are prepared.
- Required test data is available.
- Payment simulation mode is configured.
- Manual and API testing tools are ready.

### 10.2 Exit Criteria

The testing activity can be concluded when:

- All 40 planned test cases have been accounted for.
- Actual results and execution statuses are recorded.
- Failed and blocked test cases are documented.
- Identified defects are recorded with screenshot evidence.
- Postman requests and automated assertion results are documented.
- The Postman collection is exported without sensitive tokens.
- Test execution metrics are calculated.
- The final test summary and conclusion are prepared.

Open defects do not prevent completion of the academic
testing activity, provided they are properly documented.

Completion of testing does not imply that the application
is ready for production deployment.

## 11. Test Execution and Defect Management

### 11.1 Test Execution Status

| Status | Description |
|--------|-------------|
| Pass | Actual result matches the expected result |
| Fail | Actual result differs from the expected result |
| Blocked | Test cannot be completed due to an existing defect or dependency |
| Not Executed | Test case has not yet been executed |

Manual execution results will be maintained in:

`03_Test_Execution/Test_Execution.md`

Postman API execution results will be maintained in:

`05_Test_Automation/Postman_Tests.md`

### 11.2 Defect Reporting

Each identified defect will be assigned a unique defect ID
and linked to its corresponding test case.

Defect reports will contain:

- Defect ID and title.
- Related test case ID.
- Module name.
- Steps to reproduce.
- Expected and actual results.
- Severity and priority.
- Defect status and reported date.
- Screenshot evidence.
- Possible cause and recommended fix.

Individual defect reports will be maintained in:

`04_Defect_Reports/`

### 11.3 Defect Severity

| Severity | Description |
|----------|-------------|
| Critical | Application or essential functionality becomes unusable |
| Major | Important functionality fails or data integrity is affected |
| Minor | Limited functional or visual issue |
| Cosmetic | Appearance-related issue with minimal functional impact |

### 11.4 Defect Priority

| Priority | Description |
|----------|-------------|
| High | Requires immediate or early resolution |
| Medium | Requires resolution within the normal development cycle |
| Low | Can be resolved later without significant functional impact |

Known application limitations will be distinguished from
newly identified defects.

Multiple test cases affected by the same defect will be
linked to the existing defect report instead of creating
duplicate defects.

---

## 12. Roles and Responsibilities

The project will be completed by a team of two members.

| Team Member | USN | Assigned Responsibilities |
|-------------|-----|---------------------------|
| Dikshith S | 1MS24IS406 | Application setup, registration testing, authentication testing, charity browsing, Postman API testing and repository documentation |
| Akshay Kumar | 1MS24IS403 | One-time donation testing, recurring donation testing, dashboard and receipt testing, transparency testing, defect documentation and test summary |

Both team members will contribute to:

- Test planning and test case design.
- Test execution and evidence collection.
- Defect analysis and documentation.
- GitHub repository maintenance.
- Final project demonstration and viva preparation.

The assignments represent the planned division of work.

## 13. Test Schedule

| Activity | Planned Date |
|----------|--------------|
| Application Selection and Setup | 25/11/2026 |
| Test Planning | 25/11/2026 |
| Test Case Design | 25/11/2026 |
| Manual Test Execution | 25/11/2026 |
| Defect Identification and Reporting | 25/11/2026 |
| Postman API Automation Testing | 25/11/2026 |
| Test Summary Preparation | 25/11/2026 |
| GitHub Portfolio Documentation | 25/11/2026 |

**Planned Completion Date:** 25/11/2026

Actual execution dates and results will be recorded in the
corresponding execution documents.

## 14. Risks and Mitigation

| Risk | Possible Impact | Mitigation |
|------|-----------------|------------|
| MongoDB service failure | Application data becomes inaccessible | Verify database service before execution |
| Frontend or backend server failure | Test execution is interrupted | Restart services and verify application URLs |
| Duplicate test accounts | Registration test conflicts | Use fresh test email addresses |
| Stripe configuration unavailable | Live payment processing cannot be verified | Perform testing in simulation mode |
| Invalid or expired JWT token | Protected API requests fail | Obtain a fresh token through valid login |
| Missing or changed charity data | Donation and browsing tests may fail | Verify seeded charity data and valid charity IDs |
| Existing functional defects | Dependent test cases may be blocked | Record the blocked status and link the relevant defect |
| Missing screenshot evidence | Test results become difficult to verify | Capture evidence immediately after execution |
| Exposure of sensitive tokens | Authentication information may be compromised | Redact tokens and remove secrets before GitHub upload |

---

## 15. Test Deliverables

The following documents and supporting files will be
maintained in the Software Testing Portfolio.

| Deliverable | File or Folder |
|-------------|----------------|
| Project Overview | README.md |
| Test Plan | 01_Test_Plan/Test_Plan.md |
| Test Case Design | 02_Test_Case_Design/Test_Cases.md |
| Manual Test Execution Report | 03_Test_Execution/Test_Execution.md |
| Individual Defect Reports | 04_Defect_Reports/ |
| Postman API Testing Report | 05_Test_Automation/Postman_Tests.md |
| Executable Postman Collection | 05_Test_Automation/GivingTree_API_Tests.postman_collection.json |
| Final Test Summary | 06_Test_Reports/Test_Summary.md |
| Screenshot Evidence | 07_Screenshots/ |
| Project Conclusion | Conclusion.md |

### Repository Structure

```text
Software-Testing-Portfolio/
│
├── README.md
│
├── 01_Test_Plan/
│   └── Test_Plan.md
│
├── 02_Test_Case_Design/
│   └── Test_Cases.md
│
├── 03_Test_Execution/
│   └── Test_Execution.md
│
├── 04_Defect_Reports/
│   └── Individual Defect Reports
│
├── 05_Test_Automation/
│   ├── Postman_Tests.md
│   └── GivingTree_API_Tests.postman_collection.json
│
├── 06_Test_Reports/
│   └── Test_Summary.md
│
├── 07_Screenshots/
│   ├── Application_Setup/
│   ├── Registration/
│   ├── Login/
│   ├── Charity_Browsing/
│   ├── One_Time_Donation/
│   ├── Recurring_Donation/
│   ├── Donor_Dashboard/
│   ├── Transparency/
│   ├── Postman/
│   └── Defects/
│
└── Conclusion.md
```

Manual and API testing results will be documented
separately to avoid duplication.

The combined results will be maintained in the final
test summary report.

All deliverables will be maintained in the GitHub
repository using meaningful commits.

---

## 16. Conclusion

This test plan establishes a structured approach for
evaluating the functional behavior of the GivingTree
application.

A total of 40 test cases are planned, consisting of
30 manual functional test cases and 10 Postman API
automation test cases.

Manual testing will cover seven application modules using
Equivalence Partitioning, Boundary Value Analysis,
Decision Table Testing and State Transition Testing.

Postman API testing will evaluate backend functionality,
authentication, response data, input validation and
donation processing using JavaScript assertions.

The testing process will include test case design,
execution, defect identification, screenshot evidence
collection and final test summary preparation.

The objective is to demonstrate the practical application
of software testing concepts through a documented and
reproducible testing portfolio.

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
