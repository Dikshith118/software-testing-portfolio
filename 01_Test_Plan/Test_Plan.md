# Test Plan: Online Donation and Fundraising Management System (GivingTree)

| Item | Details |
|------|---------|
| Project | Software Testing Portfolio |
| Subject | Software Testing |
| Application Under Test | GivingTree |
| Prepared by | Dikshith S (1MS24IS406), Akshay Kumar (1MS24IS403) |
| College | M. S. Ramaiah Institute of Technology (MSRIT) |
| Department | Information Science and Engineering |
| Semester | VII |
| Team Size | 2 |
| Version | 1.0 |
| Planned Date | 25-11-2026 |

---

## 1. Introduction

This document describes the testing plan for GivingTree, an open-source MERN stack application designed for online donations and fundraising management.

The application allows users to create accounts, log in, browse charities, make one-time and recurring donations, view donation records, access digital receipts and track fund utilization through a transparency dashboard.

The test plan defines the testing objectives, application scope, testing techniques, environment, team responsibilities and deliverables. The application will be evaluated through manual functional testing and API testing using Postman.

## 2. Objectives

- Verify that the main functionalities of GivingTree work as expected.
- Validate user registration, login and logout functionalities.
- Check input validation and boundary conditions.
- Verify charity browsing and charity details.
- Test one-time and recurring donation functionalities.
- Verify donor dashboard, donation records and receipts.
- Evaluate the transparency dashboard and fundraising information.
- Identify and document defects with appropriate screenshot evidence.
- Perform API testing using Postman.
- Prepare a test execution summary based on actual testing results.

## 3. Application Under Test

| Item | Details |
|------|---------|
| Application Name | GivingTree |
| Project Theme | Online Donation and Fundraising Management System |
| Source | https://github.com/tmrinvee/Non-Profit-Donation-Platform-with-MERN |
| Application Type | Full-stack web application |
| Frontend | React with Vite |
| Backend | Node.js and Express.js |
| Database | MongoDB |
| Authentication | JSON Web Token (JWT) |
| Payment Integration | Stripe simulation mode |
| Frontend URL | http://localhost:5173 |
| Backend URL | http://localhost:5000 |
| API Base URL | http://localhost:5000/api |

The application was developed by its original author and is selected as the Application Under Test (AUT) for this academic project.

The original application is intended to be tested without unnecessary modifications to its source code. Local environment configuration is performed to run the application.

## 4. Scope

### 4.1 In Scope

| Module | Functions to be Tested | Planned Test Cases |
|--------|------------------------|-------------------|
| User Registration | Valid registration, invalid inputs, empty fields and duplicate email | 6 |
| Login and Logout | Valid credentials, invalid credentials, authentication and logout | 5 |
| Charity Browsing | Charity listing, charity details and fundraising goals | 4 |
| One-Time Donation | Valid donation, invalid amount, boundary conditions and donation confirmation | 6 |
| Recurring Donation | Recurring donation setup, input validation and confirmation | 4 |
| Donor Dashboard and Receipts | Donation records, dashboard information and receipt accessibility | 3 |
| Transparency Dashboard | Fund allocation and fundraising information | 2 |
| Total | Manual Functional Testing | 30 |

In addition to the manual test cases, 10 API test cases will be planned and executed using Postman.

The API testing scope includes registration, login, charity retrieval, one-time donations, recurring donations, authorization and transparency data.

The detailed scenarios will be finalized after verifying the available application functionalities.

### 4.2 Out of Scope

- Real financial transactions using Stripe.
- Live payment gateway integration testing.
- Stripe webhook processing.
- Complete admin authentication and role-based access control.
- Charity approval workflows that are not implemented.
- Performance, stress and load testing.
- Comprehensive security and penetration testing.
- Mobile application testing.
- Cross-browser compatibility testing.
- Automated UI testing using Selenium.

Basic authentication and authorization checks are included in functional and API testing.

## 5. Types of Testing

### 5.1 Functional Testing

Verify that the application functionalities work according to their expected behavior.

### 5.2 Input Validation Testing

Check whether the application accepts valid inputs and handles invalid or empty inputs appropriately.

### 5.3 Boundary Value Testing

Verify the behavior of input fields and donation amounts at their defined minimum and maximum limits, wherever applicable.

### 5.4 Usability Testing

Perform basic checks on navigation, readability, form validation messages and accessibility of application features.

### 5.5 API Testing

Use Postman to verify backend API endpoints, request handling, response status codes, response data and error handling.

### 5.6 Retesting

Re-execute failed test cases if any defects are fixed during the testing period.

## 6. Test Design Techniques

The following black-box testing techniques will be used to design the test cases.

| Technique | Description | Application |
|-----------|-------------|-------------|
| Equivalence Partitioning (EP) | Divides input data into valid and invalid groups | Registration details, email, password and donation amounts |
| Boundary Value Analysis (BVA) | Tests values at and around input boundaries | Password length and donation amount limits, wherever defined |
| Decision Table Testing (DTT) | Tests combinations of conditions and corresponding outcomes | Login credentials, authentication and donation eligibility |
| State Transition Testing (STT) | Verifies application behavior when moving between different states | Login, logout and simulated donation workflow |

The detailed test cases will be documented in:

`02_Test_Case_Design/Test_Cases.md`

## 7. Test Environment

| Item | Details |
|------|---------|
| Operating System | Windows |
| Browser | Brave |
| IDE | Kiro |
| Terminal | Windows PowerShell |
| Node.js Version | v22.14.0 |
| npm Version | 10.9.2 |
| Database | MongoDB Community Server |
| MongoDB Version | 8.0.9 |
| Database Type | Local MongoDB instance |
| Frontend Server | http://localhost:5173 |
| Backend Server | http://localhost:5000 |
| API Testing Tool | Postman |
| Version Control | Git and GitHub |
| Documentation Format | Markdown |
| Payment Environment | Simulation mode |
| Sample Data | Three charities loaded using the database seed script |

Test accounts will be created using dummy names, email addresses and passwords.

No real personal information, banking information or payment credentials will be used during testing.

## 8. Test Deliverables

| Sl. No. | Deliverable | Repository Location |
|---------|-------------|---------------------|
| 1 | Project README | README.md |
| 2 | Test Plan | 01_Test_Plan/Test_Plan.md |
| 3 | Manual Test Cases | 02_Test_Case_Design/Test_Cases.md |
| 4 | Test Execution Results | 03_Test_Execution/Test_Execution.md |
| 5 | Individual Defect Reports | 04_Defect_Reports/ |
| 6 | Postman API Testing Documentation | 05_Test_Automation/Postman_Tests.md |
| 7 | Postman Collection | 05_Test_Automation/GivingTree_API_Tests.postman_collection.json |
| 8 | Test Summary Report | 06_Test_Reports/Test_Summary.md |
| 9 | Screenshot Evidence | 07_Screenshots/ |
| 10 | Project Conclusion | Conclusion.md |

The portfolio will contain 30 manual test cases, 10 planned Postman API tests, actual execution results, identified defects and supporting screenshots.

## 9. Roles and Responsibilities

| Team Member | USN | Responsibilities |
|-------------|-----|------------------|
| Dikshith S | 1MS24IS406 | Application setup, test plan preparation, registration, login, charity browsing, API testing and README documentation |
| Akshay Kumar | 1MS24IS403 | Donation testing, recurring donation testing, dashboard testing, defect documentation, screenshot organization and test summary report |

Both team members will participate in test case design, test execution, defect verification, documentation and project demonstration.

Each member will contribute meaningful commits to the GitHub repository to demonstrate individual participation and project progress.

## 10. Schedule

| Sl. No. | Activity | Planned Date |
|---------|----------|--------------|
| 1 | Application selection and environment setup | 25-11-2026 |
| 2 | Application exploration and module identification | 25-11-2026 |
| 3 | Test plan preparation | 25-11-2026 |
| 4 | Manual test case design | 25-11-2026 |
| 5 | Manual test execution | 25-11-2026 |
| 6 | Defect identification and reporting | 25-11-2026 |
| 7 | Postman API testing | 25-11-2026 |
| 8 | Screenshot collection and organization | 25-11-2026 |
| 9 | Test summary report and conclusion | 25-11-2026 |
| 10 | GitHub portfolio completion | 25-11-2026 |
| 11 | Demonstration preparation | 25-11-2026 |

All project activities were originally planned for completion on 25-11-2026. Actual execution dates will be recorded in the respective test execution and defect reports.

## 11. Entry and Exit Criteria

### 11.1 Entry Criteria

- The application source code is available locally.
- All required software and dependencies are installed.
- MongoDB is running and connected to the backend.
- The frontend and backend servers are running.
- Sample charity data is available.
- Payment simulation mode is configured.
- Test cases are prepared and reviewed by the team.
- Postman is available for API testing.

### 11.2 Exit Criteria

- All 30 planned manual test cases are accounted for.
- All planned Postman API tests are accounted for.
- Actual results are recorded for every executed test case.
- Any blocked or unexecuted test cases are documented with reasons.
- Identified defects are documented with appropriate evidence.
- Screenshots are organized according to the tested modules.
- Test summary report and conclusion are prepared.
- All deliverables are uploaded to the GitHub repository.

## 12. Defect Severity and Priority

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

Each defect report will contain a unique defect ID, module, description, steps to reproduce, expected result, actual result, severity, priority, status and screenshot evidence.

## 13. Risks and Mitigation

| Risk | Mitigation |
|------|-----------|
| MongoDB service is unavailable | Verify and restart the local MongoDB service |
| Frontend or backend server stops | Restart the respective server using npm run dev |
| Stripe credentials are unavailable | Use the application's built-in payment simulation mode |
| Frontend displays mock data when the backend is unavailable | Verify API responses and database connectivity independently |
| Limited application functionalities | Focus on implemented modules and document known limitations |
| Limited testing time | Prioritize registration, authentication, donations and API testing |
| Test data changes between executions | Use separate test accounts and record the input data |
| Missing screenshot evidence | Capture screenshots immediately during test execution |
| Dependency vulnerabilities | Record existing audit findings without modifying dependencies unnecessarily |
| Incomplete admin or webhook functionality | Document these as known limitations and exclude them from the testing scope |

## 14. Assumptions

- The application is tested in a local development environment.
- The original project documentation and implemented business rules are used to understand expected behavior.
- MongoDB and both application servers remain available during testing.
- Sample charity data is sufficient for the planned test scenarios.
- All donation transactions are performed in simulation mode.
- No real personal or financial information is used.
- Known limitations mentioned in the original repository are distinguished from newly identified defects.
- Test results are recorded based on actual application behavior.
- The application is evaluated for the selected functional scope and not for production readiness.
