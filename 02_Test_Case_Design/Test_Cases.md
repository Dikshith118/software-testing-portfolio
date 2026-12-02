# Test Case Design — GivingTree

| Item | Details |
|------|---------|
| Subject | Software Testing |
| Project | Online Donation and Fundraising Management System |
| Application Under Test | GivingTree |
| Team Member 1 | Dikshith S (1MS24IS406) |
| Team Member 2 | Akshay Kumar (1MS24IS403) |
| Planned Date | 25-11-2026 |
| Version | 1.0 |
| Testing Type | Manual Black-Box Testing |
| Total Test Cases | 30 |

---

## 1. Introduction

This document contains the manual test cases designed for the GivingTree application. The test cases cover valid and invalid inputs, boundary conditions, combinations of conditions and transitions between application states.

The objective is to verify the functional behavior of the application and identify defects by comparing expected results with actual results during test execution.

## 2. Testing Techniques

| Abbreviation | Technique |
|--------------|-----------|
| EP | Equivalence Partitioning |
| BVA | Boundary Value Analysis |
| DTT | Decision Table Testing |
| STT | State Transition Testing |

## 3. Test Preconditions

- MongoDB service is running.
- Backend server is running at http://localhost:5000.
- Frontend server is running at http://localhost:5173.
- Three sample charities are available.
- Stripe payment simulation mode is enabled.
- Brave browser is available.
- Test accounts use dummy user information.
- No real financial transactions are performed.

## 4. Test Data

| Parameter | Test Data |
|-----------|-----------|
| Valid Name | Test Donor |
| Valid Email | donor.test@example.com |
| Valid Password | Test@12345 |
| Invalid Email | donortest |
| Incorrect Password | Wrong@123 |
| Valid Donation Amount | 50 USD |
| Invalid Donation Amount | -10 USD |
| Zero Donation Amount | 0 USD |

Use a fresh email address for registration if the test account already exists.

---

## 5. User Registration

Precondition: The user is logged out and the registration page is accessible.

| Test Case ID | Technique | Test Scenario | Test Data / Steps | Expected Result |
|--------------|-----------|---------------|-------------------|-----------------|
| REG_01 | EP | Register with valid details | Enter valid name, email and password; submit | Account is created successfully |
| REG_02 | EP | Register with an invalid email | Enter donortest as email with other valid details | Registration is rejected with a validation message |
| REG_03 | EP | Register with empty fields | Leave all required fields empty and submit | Registration is prevented |
| REG_04 | DTT | Register with an existing email | Enter an already registered email and otherwise valid details | Duplicate registration is rejected |
| REG_05 | BVA | Register with password below minimum length | Enter a password of L-1 characters, where L is the defined minimum length | Registration is rejected |
| REG_06 | BVA | Register with minimum password length | Enter a password of exactly L characters satisfying other password rules | Registration succeeds |

Note: L represents the actual minimum password length defined by the application. Verify the requirement before executing REG_05 and REG_06.

---

## 6. Login and Logout

Precondition: A valid registered donor account exists.

| Test Case ID | Technique | Test Scenario | Test Data / Steps | Expected Result |
|--------------|-----------|---------------|-------------------|-----------------|
| LOG_01 | DTT | Login with valid credentials | Enter registered email and correct password | User is authenticated successfully |
| LOG_02 | DTT | Login with incorrect password | Enter registered email and incorrect password | Login is rejected with an appropriate error |
| LOG_03 | DTT | Login with unregistered email | Enter an unregistered email and valid-format password | Login is rejected |
| LOG_04 | EP | Login with empty credentials | Leave email and password empty and submit | Login is prevented |
| LOG_05 | STT | Logout and access protected dashboard | Login, logout and attempt to access the donor dashboard | User is logged out and protected donor information is inaccessible |

---

## 7. Charity Browsing

Precondition: Sample charity data is available.

| Test Case ID | Technique | Test Scenario | Test Data / Steps | Expected Result |
|--------------|-----------|---------------|-------------------|-----------------|
| CHR_01 | EP | View available charities | Open the Discover page | Available charities are displayed |
| CHR_02 | EP | View charity details | Select an available charity | Correct charity name, description and details are displayed |
| CHR_03 | EP | Verify fundraising goal information | Open a charity and inspect its fundraising goal | Fundraising goal matches the corresponding charity data |
| CHR_04 | STT | Navigate between charities | Open a charity, return to Discover and select another charity | Correct details of the newly selected charity are displayed |

---

## 8. One-Time Donation

Precondition: A registered donor is logged in, a charity is available and payment simulation mode is enabled.

| Test Case ID | Technique | Test Scenario | Test Data / Steps | Expected Result |
|--------------|-----------|---------------|-------------------|-----------------|
| DON_01 | EP | Make a valid one-time donation | Select a charity, enter 50 USD and submit | Donation request is processed successfully in simulation mode |
| DON_02 | EP | Donate a negative amount | Enter -10 USD and submit | Invalid donation amount is rejected |
| DON_03 | BVA | Donate zero amount | Enter 0 USD and submit | Zero-value donation is rejected |
| DON_04 | EP | Donate with an empty amount | Leave the donation amount empty and submit | Donation is prevented with appropriate validation |
| DON_05 | BVA | Donate the minimum permitted amount | Enter the minimum valid donation amount M | Donation request is accepted |
| DON_06 | DTT | Attempt donation without authentication | Logout, select a charity and attempt a valid donation | Authentication is required before creating a protected donation |

Note: M represents the minimum donation amount defined by the application. Verify the actual boundary and supported currency precision before execution.

---

## 9. Recurring Donation

Precondition: A registered donor is logged in and payment simulation mode is enabled.

| Test Case ID | Technique | Test Scenario | Test Data / Steps | Expected Result |
|--------------|-----------|---------------|-------------------|-----------------|
| REC_01 | EP | Create a valid recurring donation | Select recurring donation, enter 25 USD and choose a supported interval | Recurring donation request is created successfully |
| REC_02 | EP | Create recurring donation with invalid amount | Enter -10 USD and submit | Recurring donation request is rejected |
| REC_03 | BVA | Create recurring donation with zero amount | Enter 0 USD and submit | Zero-value recurring donation is rejected |
| REC_04 | STT | Switch donation type | Select one-time donation, switch to recurring and submit valid details | Donation is processed as the selected recurring type |

Recurring donation testing is limited to simulation mode. Actual scheduled payment collection is outside the testing scope.

---

## 10. Donor Dashboard and Receipts

Precondition: A registered donor has completed at least one simulated donation.

| Test Case ID | Technique | Test Scenario | Test Data / Steps | Expected Result |
|--------------|-----------|---------------|-------------------|-----------------|
| DSH_01 | STT | Verify donation history after donation | Complete a valid donation and open the dashboard | Newly created donation record is displayed |
| DSH_02 | EP | Verify donation record details | Inspect a donation record | Charity, amount and donation type match the submitted data |
| DSH_03 | EP | Access donation receipt | Select the available receipt option for an eligible donation | Corresponding receipt is accessible and contains correct donation details |

---

## 11. Transparency Dashboard

Precondition: Charity and fundraising information is available.

| Test Case ID | Technique | Test Scenario | Test Data / Steps | Expected Result |
|--------------|-----------|---------------|-------------------|-----------------|
| TRN_01 | EP | View transparency dashboard | Open the Impact page | Fund allocation and transparency information are displayed |
| TRN_02 | EP | Verify transparency data consistency | Compare displayed charity and allocation information with the corresponding source data | Displayed information is consistent with the available charity data |

---

## 12. Decision Tables

### 12.1 Login Decision Table

| Condition / Action | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|--------------------|--------|--------|--------|--------|
| Registered Email | Yes | Yes | No | No |
| Correct Password | Yes | No | N/A | N/A |
| Required Fields Provided | Yes | Yes | Yes | No |
| Allow Login | Yes | No | No | No |
| Reject Login | No | Yes | Yes | Yes |
| Test Case | LOG_01 | LOG_02 | LOG_03 | LOG_04 |

### 12.2 Registration Decision Table

| Condition / Action | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|--------------------|--------|--------|--------|--------|
| Required Fields Provided | Yes | Yes | Yes | No |
| Valid Email Format | Yes | No | Yes | N/A |
| Email Already Registered | No | N/A | Yes | N/A |
| Valid Password | Yes | Yes | Yes | N/A |
| Allow Registration | Yes | No | No | No |
| Test Case | REG_01 | REG_02 | REG_04 | REG_03 |

### 12.3 Donation Decision Table

| Condition / Action | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|--------------------|--------|--------|--------|--------|
| Authenticated User | Yes | Yes | Yes | No |
| Valid Charity | Yes | Yes | Yes | Yes |
| Valid Donation Amount | Yes | No | No | Yes |
| Amount Provided | Yes | Yes | No | Yes |
| Allow Donation | Yes | No | No | No |
| Test Case | DON_01 | DON_02 | DON_04 | DON_06 |

---

## 13. Boundary Value Analysis

### 13.1 Password Length

Let L represent the minimum permitted password length.

| Boundary Value | Expected Result | Test Case |
|----------------|-----------------|-----------|
| L-1 | Rejected | REG_05 |
| L | Accepted, if other rules are satisfied | REG_06 |

### 13.2 Donation Amount

Let M represent the minimum permitted donation amount.

| Boundary Value | Expected Result | Test Case |
|----------------|-----------------|-----------|
| 0 USD | Rejected | DON_03 |
| M USD | Accepted | DON_05 |
| 0 USD for recurring donation | Rejected | REC_03 |

The exact minimum password length and donation amount must be confirmed from the application requirements or validation rules before execution.

---

## 14. State Transition Testing

### 14.1 User Authentication

```mermaid
stateDiagram-v2
    [*] --> LoggedOut
    LoggedOut --> LoggedIn: Valid credentials
    LoggedOut --> LoggedOut: Invalid credentials
    LoggedIn --> Dashboard: Access dashboard
    Dashboard --> LoggedOut: Logout
    LoggedIn --> LoggedOut: Logout
```

Related test cases: LOG_01, LOG_02, LOG_05.

### 14.2 Donation Workflow

```mermaid
stateDiagram-v2
    [*] --> CharitySelected
    CharitySelected --> DonationForm
    DonationForm --> DonationForm: Invalid input
    DonationForm --> RequestSubmitted: Valid input
    RequestSubmitted --> SimulationResult
    SimulationResult --> Dashboard: View donation record
```

Related test cases: DON_01, DON_02, DON_04, REC_04, DSH_01.

The donation workflow represents the expected functional behavior in simulation mode and does not imply successful real payment settlement.

---

## 15. Test Case Summary

| Module | EP | BVA | DTT | STT | Total |
|--------|----|-----|-----|-----|-------|
| Registration | 3 | 2 | 1 | 0 | 6 |
| Login and Logout | 1 | 0 | 3 | 1 | 5 |
| Charity Browsing | 3 | 0 | 0 | 1 | 4 |
| One-Time Donation | 3 | 2 | 1 | 0 | 6 |
| Recurring Donation | 2 | 1 | 0 | 1 | 4 |
| Donor Dashboard and Receipts | 2 | 0 | 0 | 1 | 3 |
| Transparency Dashboard | 2 | 0 | 0 | 0 | 2 |
| Total | 16 | 5 | 5 | 4 | 30 |

## 16. Conclusion

A total of 30 manual test cases have been designed for the GivingTree application using Equivalence Partitioning, Boundary Value Analysis, Decision Table Testing and State Transition Testing.

The test cases cover positive and negative scenarios across seven functional modules. Actual results, execution status, defect references and screenshot evidence will be recorded separately during test execution.

Execution results are maintained in:

`03_Test_Execution/Test_Execution.md`
