# Test Case Design — GivingTree

| Item                   | Details                                           |
|------------------------|---------------------------------------------------|
| Subject                | Software Testing                                  |
| Project                | Online Donation and Fundraising Management System |
| Application Under Test | GivingTree                                        |
| Team Member 1          | Dikshith S (1MS24IS406)                           |
| Team Member 2          | Akshay Kumar (1MS24IS403)                         |
| Planned Date           | 25/11/2026                                        |
| Version                | 1.0                                               |
| Manual Test Cases      | 30                                                |
| Postman API Test Cases | 10                                                |
| Total                  | 40                                                |

## 1. Introduction

This document defines manual black-box and Postman API test scenarios for GivingTree. Expected results describe intended behavior, not observed results. Actual results, dates, defects and evidence will be recorded during execution.

## 2. Testing Techniques

| Technique                      | Description                             |
|--------------------------------|-----------------------------------------|
| EP — Equivalence Partitioning  | Valid and invalid input classes         |
| BVA — Boundary Value Analysis  | Values at and near defined limits       |
| DTT — Decision Table Testing   | Combinations of conditions and outcomes |
| STT — State Transition Testing | Changes between application states      |

## 3. Preconditions

- MongoDB is running with three seeded charities.
- Frontend: http://localhost:5173; backend: http://localhost:5000.
- Stripe simulation mode is enabled; no real payments are made.
- Brave browser and Postman are available.
- Use dummy accounts and record actual execution dates.
- Confirm password and donation limits, recurring intervals, API payloads and receipt eligibility before execution. If a requirement cannot be established, mark the affected test blocked or revise it with a documented reason.

## 4. Test Data

| Parameter          | Value                                                    |
|--------------------|----------------------------------------------------------|
| Name               | Test Donor                                               |
| Email              | <donor.test@example.com> (use a fresh address if needed) |
| Password           | Test@12345                                               |
| Invalid email      | donortest                                                |
| Incorrect password | Wrong@123                                                |
| Valid donation     | 50 USD (confirm displayed currency)                      |
| Negative donation  | -10                                                      |
| Zero donation      | 0                                                        |
| L                  | Confirmed minimum password length                        |
| M                  | Confirmed minimum donation amount                        |

## 5. User Registration

Precondition: Logged out; registration page accessible.

| Test ID | Technique | Scenario                | Test Data / Steps                                                | Expected Result                               |
|---------|-----------|-------------------------|------------------------------------------------------------------|-----------------------------------------------|
| REG_01  | EP        | Valid registration      | Enter valid name, fresh email and password; submit               | Account created successfully                  |
| REG_02  | EP        | Invalid email           | Enter donortest with otherwise valid details; submit             | Registration rejected with validation message |
| REG_03  | EP        | Empty fields            | Leave required fields empty; submit                              | Registration prevented                        |
| REG_04  | DTT       | Duplicate email         | Submit an existing email with otherwise valid details            | Duplicate registration rejected               |
| REG_05  | BVA       | Password below minimum  | Use fresh email and password of L-1 characters                   | Registration rejected                         |
| REG_06  | BVA       | Minimum password length | Use fresh email and password of L characters meeting other rules | Registration succeeds                         |

## 6. Login and Logout

Precondition: Registered donor account exists.

| Test ID | Technique | Scenario                       | Test Data / Steps                                  | Expected Result                          |
|---------|-----------|--------------------------------|----------------------------------------------------|------------------------------------------|
| LOG_01  | DTT       | Valid login                    | Enter registered email and correct password        | User authenticated                       |
| LOG_02  | DTT       | Incorrect password             | Enter registered email and wrong password          | Login rejected with error                |
| LOG_03  | DTT       | Unregistered email             | Enter unregistered email and valid-format password | Login rejected                           |
| LOG_04  | EP        | Empty credentials              | Leave both fields empty; submit                    | Login prevented                          |
| LOG_05  | STT       | Logout and protected dashboard | Login, logout, then attempt dashboard access       | Protected donor information inaccessible |

## 7. Charity Browsing

Precondition: Seeded charity data available.

| Test ID | Technique | Scenario             | Test Data / Steps                                     | Expected Result                   |
|---------|-----------|----------------------|-------------------------------------------------------|-----------------------------------|
| CHR_01  | EP        | View charities       | Open Discover                                         | Available charities displayed     |
| CHR_02  | EP        | View charity details | Select a charity                                      | Correct charity details displayed |
| CHR_03  | EP        | Fundraising goal     | Compare displayed goal with corresponding source data | Goal matches source data          |
| CHR_04  | STT       | Switch charities     | Open charity, return to Discover, select another      | New charity details displayed     |

## 8. One-Time Donation

Precondition: Authenticated donor and available charity; simulation mode.

| Test ID | Technique | Scenario                 | Test Data / Steps                                  | Expected Result                                |
|---------|-----------|--------------------------|----------------------------------------------------|------------------------------------------------|
| DON_01  | EP        | Valid donation           | Select charity; enter 50; submit one-time donation | Simulated donation accepted                    |
| DON_02  | EP        | Negative amount          | Enter -10; submit                                  | Donation rejected                              |
| DON_03  | BVA       | Zero amount              | Enter 0; submit                                    | Donation rejected                              |
| DON_04  | EP        | Empty amount             | Clear amount; submit                               | Donation prevented                             |
| DON_05  | BVA       | Minimum valid amount     | Enter confirmed minimum M; submit                  | Donation accepted                              |
| DON_06  | DTT       | Unauthenticated donation | Logout; attempt valid donation                     | Authentication required for protected donation |

## 9. Recurring Donation

Precondition: Authenticated donor; simulation mode.

| Test ID | Technique | Scenario                  | Test Data / Steps                                             | Expected Result             |
|---------|-----------|---------------------------|---------------------------------------------------------------|-----------------------------|
| REC_01  | EP        | Valid recurring donation  | Enter 25 and select supported interval if available; submit   | Recurring request accepted  |
| REC_02  | EP        | Negative recurring amount | Enter -10; submit                                             | Request rejected            |
| REC_03  | BVA       | Zero recurring amount     | Enter 0; submit                                               | Request rejected            |
| REC_04  | STT       | Switch donation type      | Select one-time, switch to recurring and submit valid details | Request uses recurring type |

## 10. Donor Dashboard and Receipts

Precondition: Authenticated donor with simulated donation record.

| Test ID | Technique | Scenario         | Test Data / Steps                                      | Expected Result               |
|---------|-----------|------------------|--------------------------------------------------------|-------------------------------|
| DSH_01  | STT       | Donation history | Complete valid donation; open dashboard                | New donation record displayed |
| DSH_02  | EP        | Donation details | Compare record with submitted charity, amount and type | Details match submitted data  |
| DSH_03  | EP        | Receipt access   | Open receipt for an eligible donation                  | Correct receipt accessible    |

## 11. Transparency Dashboard

Precondition: Charity and fundraising information available.

| Test ID | Technique | Scenario          | Test Data / Steps                                                            | Expected Result                           |
|---------|-----------|-------------------|------------------------------------------------------------------------------|-------------------------------------------|
| TRN_01  | EP        | View transparency | Open Impact page                                                             | Fund allocation information displayed     |
| TRN_02  | EP        | Data consistency  | Compare displayed allocation and charity data with corresponding source data | Displayed information matches source data |

## 12. Decision Tables

### 12.1 Login

| Condition / Action       | R1     | R2     | R3     | R4     |
|--------------------------|--------|--------|--------|--------|
| Required fields provided | Yes    | Yes    | Yes    | No     |
| Registered email         | Yes    | Yes    | No     | N/A    |
| Correct password         | Yes    | No     | N/A    | N/A    |
| Allow login              | Yes    | No     | No     | No     |
| Test ID                  | LOG_01 | LOG_02 | LOG_03 | LOG_04 |

### 12.2 Registration

| Condition / Action       | R1     | R2     | R3     | R4     |
|--------------------------|--------|--------|--------|--------|
| Required fields provided | Yes    | Yes    | Yes    | No     |
| Valid email format       | Yes    | No     | Yes    | N/A    |
| Email already registered | No     | N/A    | Yes    | N/A    |
| Valid password           | Yes    | Yes    | Yes    | N/A    |
| Allow registration       | Yes    | No     | No     | No     |
| Test ID                  | REG_01 | REG_02 | REG_04 | REG_03 |

### 12.3 Donation

| Condition / Action | R1     | R2     | R3     | R4     |
|--------------------|--------|--------|--------|--------|
| Authenticated      | Yes    | Yes    | Yes    | No     |
| Valid charity      | Yes    | Yes    | Yes    | Yes    |
| Amount provided    | Yes    | Yes    | No     | Yes    |
| Valid amount       | Yes    | No     | N/A    | Yes    |
| Allow donation     | Yes    | No     | No     | No     |
| Test ID            | DON_01 | DON_02 | DON_04 | DON_06 |

## 13. Boundary Value Analysis

| Input            | Boundary | Expected Result                 | Test ID |
|------------------|----------|---------------------------------|---------|
| Password         | L-1      | Reject                          | REG_05  |
| Password         | L        | Accept if other rules satisfied | REG_06  |
| One-time amount  | 0        | Reject                          | DON_03  |
| One-time amount  | M        | Accept                          | DON_05  |
| Recurring amount | 0        | Reject                          | REC_03  |

L and M must be confirmed. Zero is a lower-bound probe; if the actual minimum is greater than the smallest supported positive increment, revise the zero cases to the immediately adjacent invalid boundary for formal BVA and document the change.

## 14. State Transition Testing

### 14.1 Authentication

``` mermaid
stateDiagram-v2
    [*] --> LoggedOut
    LoggedOut --> LoggedIn: Valid credentials
    LoggedOut --> LoggedOut: Invalid credentials
    LoggedIn --> Dashboard: Access dashboard
    Dashboard --> LoggedOut: Logout
    LoggedIn --> LoggedOut: Logout
```

Related cases: LOG_01, LOG_02, LOG_05.

### 14.2 Donation Workflow

``` mermaid
stateDiagram-v2
    [*] --> CharitySelected
    CharitySelected --> DonationForm
    DonationForm --> DonationForm: Invalid input
    DonationForm --> RequestSubmitted: Valid input
    RequestSubmitted --> SimulationResult
    SimulationResult --> Dashboard: View record
```

Related cases: DON_01, DON_02, DON_04, REC_04, DSH_01. Simulation acceptance does not imply real payment settlement.

## 15. Postman API Test Case Design

Base URL: `http://localhost:5000/api`. Use a fresh API test account, store the returned JWT as a collection variable, and retrieve a valid charity identifier. Use JSON request bodies where required. Confirm exact payload fields, response schemas and status codes against backend routes before implementing assertions; the status codes below are proposed expectations, not measured results.

| Test ID | Method | Endpoint (relative to base URL) | Scenario / Input                                                 | Expected Result / Assertion                            |
|---------|--------|---------------------------------|------------------------------------------------------------------|--------------------------------------------------------|
| PM_01   | POST   | /auth/register                  | Valid name, fresh email, password                                | 201 or documented success code; account created        |
| PM_02   | POST   | /auth/register                  | Repeat PM_01 email                                               | 400 or 409 as specified; duplicate rejected            |
| PM_03   | POST   | /auth/login                     | Valid PM_01 credentials                                          | 200; JWT returned and saved                            |
| PM_04   | POST   | /auth/login                     | Valid email, wrong password                                      | 401 or documented client error; no JWT                 |
| PM_05   | GET    | /charities                      | Retrieve charity list                                            | 200; valid charity list; save charity ID               |
| PM_06   | POST   | /donations/one-time             | Valid JWT, charity ID, amount 50                                 | Documented 2xx; simulated donation accepted            |
| PM_07   | POST   | /donations/one-time             | Valid JWT, charity ID, amount -10                                | Documented 4xx; invalid amount rejected                |
| PM_08   | POST   | /donations/recurring            | Valid JWT, charity ID, amount 25, supported interval if required | Documented 2xx; recurring request accepted             |
| PM_09   | POST   | /donations/one-time             | Valid donation payload without JWT                               | 401 or 403 as specified; unauthorized request rejected |
| PM_10   | GET    | /donations/transparency         | Retrieve transparency data; authenticate if required             | 200; valid transparency response                       |

### Automation Implementation Plan

- Create a Postman collection with the ten requests in the above order.
- Configure base URL, test credentials, token and charity ID as variables.
- Implement JavaScript assertions for exact confirmed status codes and relevant response fields.
- Ensure PM_09 explicitly disables inherited authorization.
- Execute using Collection Runner and capture results and screenshots.
- Export the collection without secrets or live tokens.

Implementation and actual API results will be maintained in `05_Test_Automation/Postman_Tests.md` and `05_Test_Automation/GivingTree_API_Tests.postman_collection.json`.

## 16. Test Case Summary

| Module                 |  EP | BVA | DTT | STT | Manual Total |
|------------------------|----:|----:|----:|----:|-------------:|
| Registration           |   3 |   2 |   1 |   0 |            6 |
| Login and Logout       |   1 |   0 |   3 |   1 |            5 |
| Charity Browsing       |   3 |   0 |   0 |   1 |            4 |
| One-Time Donation      |   3 |   2 |   1 |   0 |            6 |
| Recurring Donation     |   2 |   1 |   0 |   1 |            4 |
| Dashboard and Receipts |   2 |   0 |   0 |   1 |            3 |
| Transparency           |   2 |   0 |   0 |   0 |            2 |
| Total                  |  16 |   5 |   5 |   4 |           30 |

| Testing Category          | Designed | Execution Status |
|---------------------------|---------:|------------------|
| Manual functional testing |       30 | Pending          |
| Postman API testing       |       10 | Pending          |
| Total                     |       40 | Pending          |

Technique counts refer to primary classifications of manual cases only.

## 17. Conclusion

This document defines 40 planned test cases: 30 manual cases across seven functional modules and 10 Postman API cases. The manual cases use EP, BVA, DTT and STT. Actual manual results will be recorded in `03_Test_Execution/Test_Execution.md`, API results in `05_Test_Automation/`, defects in `04_Defect_Reports/`, and evidence in `07_Screenshots/`. Combined results will be reported in `06_Test_Reports/Test_Summary.md`. No execution results or defects are claimed at the design stage.
