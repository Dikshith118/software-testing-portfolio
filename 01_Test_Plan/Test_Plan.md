# Test Plan — Online Donation and Fundraising Management System (GivingTree)

| Item | Details |
|------|---------|
| Project | Software Testing Portfolio |
| Subject | Software Testing |
| Application Under Test | GivingTree |
| Team Member 1 | Dikshith S (1MS24IS406) |
| Team Member 2 | Akshay Kumar (1MS24IS403) |
| College | M. S. Ramaiah Institute of Technology (MSRIT) |
| Department | Information Science and Engineering |
| Semester | VII |
| Team Size | 2 |
| Version | 1.0 |
| Planned Date | 25-11-2026 |
| Manual Test Cases | 30 |
| API Automation Test Cases | 10 |
| Total Test Cases | 40 |

---

## 1. Introduction

This document describes the testing plan for GivingTree, an open-source MERN stack application designed for online donations and fundraising management.

The application allows users to create accounts, log in, browse charities, make one-time and recurring donations, view donation records, access digital receipts and track fund utilization through a transparency dashboard.

The test plan defines the testing objectives, scope, testing techniques, test environment, team responsibilities, schedule and deliverables.

The application will be evaluated using manual functional testing and API automation testing through Postman. A total of 40 test cases are planned, consisting of 30 manual test cases and 10 automated API test cases.

## 2. Objectives

- Verify that the main functionalities of GivingTree work as expected.
- Validate user registration, login and logout functionalities.
- Check input validation and boundary conditions.
- Verify charity browsing and charity details.
- Test one-time and recurring donation functionalities.
- Verify donor dashboard, donation records and receipts.
- Evaluate the transparency dashboard and fundraising information.
- Design test cases using black-box testing techniques.
- Execute 30 manual functional test cases.
- Implement and execute 10 automated API test cases using Postman.
- Validate API response status codes, response bodies and authentication mechanisms.
- Identify and document defects with appropriate screenshot evidence.
- Prepare a combined test execution summary based on actual testing results.

## 3. Application Under Test

| Item | Details |
|------|---------|
| Application Name | GivingTree |
| Project Theme | Online Donation and Fundraising Management System |
| Source Repository | https://github.com/tmrinvee/Non-Profit-Donation-Platform-with-MERN |
| Application Type | Full-stack web application |
| Frontend | React with Vite |
| Backend | Node.js and Express.js |
| Database | MongoDB |
| Authentication | JSON Web Token (JWT) |
| Payment Integration | Stripe |
| Payment Testing Mode | Simulation mode |
| Frontend URL | http://localhost:5173 |
| Backend URL | http://localhost:5000 |
| API Base URL | http://localhost:5000/api |

GivingTree is an open-source application developed by its original author and selected as the Application Under Test (AUT) for this academic project.

The original application will be tested without unnecessary modifications to its source code. Local environment configuration is performed to execute the application.

## 4. Scope

### 4.1 In Scope — Manual Testing

| Sl. No. | Module | Functions to be Tested | Test Cases |
|---------|--------|------------------------|------------|
| 1 | User Registration | Valid registration, invalid inputs, empty fields, duplicate email and password validation | 6 |
| 2 | Login and Logout | Valid credentials, invalid credentials, authentication and logout | 5 |
| 3 | Charity Browsing | Charity listing, charity details, fundraising goals and navigation | 4 |
| 4 | One-Time Donation | Valid donation, invalid amount, boundary conditions and authorization | 6 |
| 5 | Recurring Donation | Recurring donation setup, input validation and donation type selection | 4 |
| 6 | Donor Dashboard and Receipts | Donation records, dashboard information and receipt accessibility | 3 |
| 7 | Transparency Dashboard | Fund allocation and fundraising information | 2 |
| | **Total Manual Test Cases** | | **30** |

### 4.2 In Scope — API Automation Testing

The following API functionalities will be tested using Postman.

| Test ID | Method | API Endpoint | Test Scenario |
|---------|--------|--------------|---------------|
| PM_01 | POST | /api/auth/register | Valid user registration |
| PM_02 | POST | /api/auth/register | Duplicate email registration |
| PM_03 | POST | /api/auth/login | Valid user login |
| PM_04 | POST | /api/auth/login | Invalid login credentials |
| PM_05 | GET | /api/charities | Retrieve available charities |
| PM_06 | POST | /api/donations/one-time | Valid one-time donation |
| PM_07 | POST | /api/donations/one-time | Invalid donation amount |
| PM_08 | POST | /api/donations/recurring | Valid recurring donation |
| PM_09 | POST | /api/donations/one-time | Unauthorized donation request |
| PM_10 | GET | /api/donations/transparency | Retrieve transparency information |

The API endpoints, request parameters, authentication requirements and expected response codes will be verified against the application implementation before execution.

### 4.3 Overall Testing Scope

| Testing Category | Number of Test Cases |
|------------------|----------------------|
| Manual Functional Testing | 30 |
| Postman API Automation Testing | 10 |
| **Total Test Cases** | **40** |

### 4.4 Out of Scope

- Real financial transactions using Stripe.
- Live payment gateway integration testing.
- Actual recurring payment collection.
- Stripe webhook processing.
- Complete admin authentication and role-based access control.
- Charity approval workflows that are not implemented.
- Performance, stress and load testing.
- Comprehensive security and penetration testing.
- Mobile application testing.
- Cross-browser compatibility testing.
- Automated UI testing using Selenium.

Basic authentication and authorization checks are included in manual functional testing and API automation testing.

## 5. Types of Testing

### 5.1 Functional Testing

Functional testing will be performed to verify whether the application functionalities work according to their expected behavior.

The main functionalities include user registration, authentication, charity browsing, donations, donor dashboard and transparency information.

### 5.2 Input Validation Testing

Input validation testing will verify whether the application accepts valid inputs and appropriately handles invalid, incomplete or empty inputs.

This includes email validation, password validation and donation amount validation.

### 5.3 Boundary Value Testing

Boundary value testing will verify the behavior of input fields at and around their defined minimum and maximum limits, wherever applicable.

The actual validation boundaries will be confirmed from the application requirements or implementation before executing the corresponding test cases.

### 5.4 Usability Testing

Basic usability testing will be performed to evaluate:

- Application navigation.
- Readability of displayed information.
- Form validation messages.
- Accessibility of application features.
- Consistency of user interface behavior.

### 5.5 API Automation Testing

Postman will be used to implement and execute 10 automated API test cases.

JavaScript assertions will be implemented to automatically validate:

- HTTP response status codes.
- Response body contents.
- JSON response structure.
- JWT authentication tokens.
- Error messages.
- Input validation.
- Authorization behavior.
- Correctness of returned application data.

Postman environment or collection variables will be used to manage the base URL, test credentials, authentication tokens and charity identifiers.

The Postman Collection Runner will be used to execute the API test collection and record the results.

### 5.6 Retesting

Failed test cases will be re-executed if the corresponding defects are fixed during the testing period.

If defects are not fixed, they will remain open and will be documented in the final test summary report.

## 6. Test Design Techniques

The following black-box testing techniques will be used to design the test cases.

| Technique | Description | Application |
|-----------|-------------|-------------|
| Equivalence Partitioning (EP) | Divides input data into valid and invalid groups | Registration details, email, password and donation amounts |
| Boundary Value Analysis (BVA) | Tests values at and around defined input boundaries | Password length and donation amount limits |
| Decision Table Testing (DTT) | Tests combinations of conditions and corresponding outcomes | Login credentials, registration and donation eligibility |
| State Transition Testing (STT) | Verifies application behavior when moving between different states | Login, logout and simulated donation workflow |

### 6.1 Manual Test Case Distribution

| Testing Technique | Number of Test Cases |
|-------------------|----------------------|
| Equivalence Partitioning (EP) | 16 |
| Boundary Value Analysis (BVA) | 5 |
| Decision Table Testing (DTT) | 5 |
| State Transition Testing (STT) | 4 |
| **Total** | **30** |

### 6.2 API Test Design

The API test cases will include positive and negative scenarios covering valid requests, invalid requests, duplicate registration, authentication, authorization and data retrieval.

All 40 test cases, including 30 manual test cases and 10 API automation test cases, will be documented in:

`02_Test_Case_Design/Test_Cases.md`

The Postman collection, automation assertions and API execution results will be maintained separately in:

`05_Test_Automation/`

## 7. Test Environment

### 7.1 Software Environment

| Item | Details |
|------|---------|
| Operating System | Windows |
| Browser | Brave |
| IDE | Kiro |
| Terminal | Windows PowerShell |
| Node.js Version | v22.14.0 |
| npm Version | 10.9.2 |
| Frontend Framework | React with Vite |
| Backend Framework | Express.js |
| Database | MongoDB Community Server |
| MongoDB Version | 8.0.9 |
| Database Type | Local MongoDB instance |
| Frontend Server | http://localhost:5173 |
| Backend Server | http://localhost:5000 |
| API Testing Tool | Postman |
| Automation Language | JavaScript (Postman assertions) |
| Version Control | Git and GitHub |
| Documentation Format | Markdown |
| Payment Environment | Simulation mode |
| Sample Data | Three charities loaded using the database seed script |

### 7.2 Test Data

The following types of test data will be used during testing:

| Test Data | Description |
|-----------|-------------|
| Valid User Data | Valid dummy name, email and password |
| Invalid User Data | Invalid email, incorrect password and empty fields |
| Duplicate User Data | Previously registered email address |
| Valid Donation Data | Positive donation amounts and valid charity identifiers |
| Invalid Donation Data | Negative, zero and empty donation amounts |
| Authentication Data | Valid, invalid and missing authentication tokens |
| Recurring Donation Data | Valid donation amounts and supported recurring intervals |

Test accounts will be created using dummy user information.

No real personal information, banking information or payment credentials will be used during testing.

Sensitive environment values and authentication tokens will not be committed to the GitHub repository.

## 8. Test Deliverables

| Sl. No. | Deliverable | Repository Location |
|---------|-------------|---------------------|
| 1 | Project README | README.md |
| 2 | Test Plan | 01_Test_Plan/Test_Plan.md |
| 3 | Manual and API Test Case Design (40 Test Cases) | 02_Test_Case_Design/Test_Cases.md |
| 4 | Manual Test Execution Results | 03_Test_Execution/Test_Execution.md |
| 5 | Individual Defect Reports | 04_Defect_Reports/ |
| 6 | Postman API Testing Documentation and Results | 05_Test_Automation/Postman_Tests.md |
| 7 | Postman Automation Collection | 05_Test_Automation/GivingTree_API_Tests.postman_collection.json |
| 8 | Combined Test Summary Report | 06_Test_Reports/Test_Summary.md |
| 9 | Screenshot Evidence | 07_Screenshots/ |
| 10 | Project Conclusion | Conclusion.md |

The final portfolio will contain:

- 30 manual test cases.
- 10 automated API test cases.
- Decision tables and state transition diagrams.
- Manual test execution results.
- Postman automation scripts and execution results.
- Defect reports for identified defects.
- Supporting screenshot evidence.
- Combined test summary report.
- Project conclusion.

All test results will be recorded based on actual application behavior.

## 9. Roles and Responsibilities

| Team Member | USN | Responsibilities |
|-------------|-----|------------------|
| Dikshith S | 1MS24IS406 | Application setup, test plan preparation, registration testing, login testing, charity browsing, Postman API testing and README documentation |
| Akshay Kumar | 1MS24IS403 | One-time donation testing, recurring donation testing, dashboard testing, transparency testing, defect documentation, screenshot organization and test summary report |

Both team members will participate in:

- Test planning.
- Manual and API test case design.
- Test execution.
- Defect identification and verification.
- Documentation.
- GitHub repository maintenance.
- Project demonstration and viva.

Each member will contribute meaningful commits to the GitHub repository to demonstrate individual participation and project progress.

## 10. Schedule

| Sl. No. | Activity | Planned Date |
|---------|----------|--------------|
| 1 | Application selection and environment setup | 25-11-2026 |
| 2 | Application exploration and module identification | 25-11-2026 |
| 3 | Test plan preparation | 25-11-2026 |
| 4 | Manual test case design | 25-11-2026 |
| 5 | API automation test case design | 25-11-2026 |
| 6 | Manual test execution | 25-11-2026 |
| 7 | Defect identification and reporting | 25-11-2026 |
| 8 | Postman collection creation and assertion implementation | 25-11-2026 |
| 9 | Postman API automation execution | 25-11-2026 |
| 10 | Screenshot collection and organization | 25-11-2026 |
| 11 | Combined test summary report and conclusion | 25-11-2026 |
| 12 | GitHub portfolio completion | 25-11-2026 |
| 13 | Demonstration preparation | 25-11-2026 |

All project activities were originally planned for completion on 25-11-2026.

Actual execution dates will be recorded in the respective test execution documents and defect reports.

## 11. Entry and Exit Criteria

### 11.1 Entry Criteria

Testing can begin when the following conditions are satisfied:

- The application source code is available locally.
- All required software and dependencies are installed.
- MongoDB is running and connected to the backend.
- The frontend and backend servers are running.
- Sample charity data is available.
- Payment simulation mode is configured.
- All 40 test cases are prepared and reviewed by the team.
- Application validation rules are identified wherever required.
- Postman is available for API automation testing.
- Required test data is available.
- API endpoints and authentication requirements are verified before API execution.

### 11.2 Exit Criteria

Testing will be considered complete when the following conditions are satisfied:

- All 30 manual test cases are accounted for.
- All 10 API automation test cases are accounted for.
- Actual results are recorded for every executed test case.
- Passed, failed, blocked and unexecuted test cases are documented.
- Blocked or unexecuted test cases include appropriate reasons.
- Postman automation assertions are implemented and execution results are recorded.
- Identified defects are documented with appropriate evidence.
- Screenshots are organized according to the tested modules.
- The combined test summary report is prepared.
- The project conclusion is completed.
- All required deliverables are uploaded to the GitHub repository.

The completion of testing does not require every test case to pass. Failed test cases and unresolved defects will be documented in the final report.

## 12. Defect Management

### 12.1 Defect Severity

| Severity | Description |
|----------|-------------|
| Critical | Application crashes, data loss or complete failure of a core functionality |
| Major | An important functionality such as registration, login or donation fails |
| Minor | A limited functional or usability issue with an available workaround |
| Trivial | Cosmetic, alignment, spelling or minor display issue |

### 12.2 Defect Priority

| Priority | Description |
|----------|-------------|
| High | Requires immediate attention |
| Medium | Should be resolved after high-priority defects |
| Low | Can be resolved in a future update |

### 12.3 Defect Status

| Status | Description |
|--------|-------------|
| Open | Defect identified and documented |
| Fixed | Defect corrected by the developer |
| Verified | Correction successfully verified through retesting |
| Closed | Defect resolved and no further action required |
| Reopened | Defect continues to occur after an attempted fix |

### 12.4 Defect Report Format

Each identified defect will be documented using the following information:

| Field | Description |
|-------|-------------|
| Defect ID | Unique identifier assigned to the defect |
| Defect Title | Short description of the issue |
| Related Test Case | Corresponding manual or API test case ID |
| Module | Application module where the defect occurred |
| Description | Detailed explanation of the issue |
| Preconditions | Conditions required to reproduce the defect |
| Steps to Reproduce | Sequential steps to reproduce the issue |
| Expected Result | Expected application behavior |
| Actual Result | Observed application behavior |
| Severity | Impact of the defect |
| Priority | Urgency of resolving the defect |
| Status | Current defect status |
| Reported By | Team member who identified the defect |
| Reported Date | Actual date of defect identification |
| Evidence | Screenshot or API response evidence |

Known limitations already documented by the original application developer will be distinguished from newly identified defects.

## 13. Risks and Mitigation

| Risk | Mitigation |
|------|-----------|
| MongoDB service is unavailable | Verify and restart the local MongoDB service |
| Frontend or backend server stops | Restart the respective server using npm run dev |
| Stripe credentials are unavailable | Use the application's built-in payment simulation mode |
| Frontend displays mock data when the backend is unavailable | Verify API responses and database connectivity independently |
| Limited application functionalities | Focus on implemented modules and document known limitations |
| Limited testing time | Prioritize registration, authentication, donations and API testing |
| Test data changes between executions | Use separate test accounts and record input data |
| Duplicate test accounts affect repeated API execution | Generate unique test email addresses for independent test runs |
| Authentication tokens expire | Generate a fresh token through the login API |
| Incorrect API request parameters | Verify request structure against the backend implementation |
| API tests depend on previous requests | Maintain the required execution order and use collection variables |
| Missing screenshot evidence | Capture screenshots immediately during test execution |
| Dependency vulnerabilities | Record existing audit findings without modifying dependencies unnecessarily |
| Incomplete admin or webhook functionality | Document known limitations and exclude them from the testing scope |
| Exposure of credentials or tokens | Use local variables and avoid committing sensitive information |

## 14. Assumptions

- The application is tested in a local development environment.
- The original project documentation and implemented business rules are used to understand expected behavior.
- MongoDB and both application servers remain available during testing.
- Sample charity data is sufficient for the planned test scenarios.
- All donation transactions are performed in simulation mode.
- No real personal or financial information is used.
- Postman is used as the API automation testing tool.
- JavaScript assertions are used to automatically validate API responses.
- API test cases are executed using appropriate test data and authentication tokens.
- The actual password length and donation amount boundaries are verified before executing boundary value test cases.
- Known limitations mentioned in the original repository are distinguished from newly identified defects.
- Test results are recorded based on actual application behavior.
- The application is evaluated for the selected functional scope and not for production readiness.

---

## 15. Test Reporting and Metrics

The manual and API test execution results will be recorded separately and consolidated into a combined test summary report.

### 15.1 Test Execution Status

| Status | Description |
|--------|-------------|
| Pass | Actual result matches the expected result |
| Fail | Actual result differs from the expected result |
| Blocked | Test case cannot be executed due to a dependency or environmental issue |
| Not Executed | Test case has not yet been executed |

### 15.2 Test Execution Metrics

The following metrics will be calculated after test execution:

**Total Planned Test Cases**

Total Planned = Manual Test Cases + API Test Cases

Total Planned = 30 + 10 = 40

**Total Executed Test Cases**

Total Executed = Passed Test Cases + Failed Test Cases

**Test Execution Percentage**

Execution Percentage = (Total Executed / Total Planned) x 100

**Pass Percentage**

Pass Percentage = (Passed Test Cases / Total Executed) x 100

**Fail Percentage**

Fail Percentage = (Failed Test Cases / Total Executed) x 100

Pass and fail percentages will be reported only when at least one test case has been executed.

### 15.3 Planned Test Summary

| Testing Category | Planned | Passed | Failed | Blocked | Not Executed |
|------------------|---------|--------|--------|---------|--------------|
| Manual Testing | 30 | 0 | 0 | 0 | 30 |
| API Automation Testing | 10 | 0 | 0 | 0 | 10 |
| **Total** | **40** | **0** | **0** | **0** | **40** |

The above table represents the initial planning status before formal test execution. Actual results will be updated in the respective execution documents and final test summary report.

The combined test summary report will be maintained in:

`06_Test_Reports/Test_Summary.md`

## 16. Conclusion

This test plan establishes a structured approach for evaluating the GivingTree Online Donation and Fundraising Management System.

A total of 40 test cases are planned, including 30 manual functional test cases and 10 automated API test cases using Postman.

The testing process covers seven functional modules and applies Equivalence Partitioning, Boundary Value Analysis, Decision Table Testing and State Transition Testing.

Manual testing will evaluate application functionality and user interactions, while API automation testing will validate backend services, authentication, request handling and response correctness.

All execution results, identified defects, automation scripts and supporting evidence will be documented in the Software Testing Portfolio repository.

The final objective is to demonstrate the practical application of software testing principles, black-box testing techniques, defect management and API automation testing.

---

**Prepared By**

Dikshith S — 1MS24IS406

Akshay Kumar — 1MS24IS403

Department of Information Science and Engineering

M. S. Ramaiah Institute of Technology

**Subject: Software Testing**
