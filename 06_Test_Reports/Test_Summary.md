# Test Summary Report — GivingTree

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

---

## 1. Introduction

This report summarizes the testing results of the GivingTree
application, including manual functional testing, Postman API
testing, identified defects and overall application quality.

A total of 40 test cases were designed, consisting of
30 manual test cases and 10 Postman API test cases.

## 2. Manual Test Execution Summary

| Module | Total | Passed | Failed | Blocked |
|--------|------:|-------:|-------:|--------:|
| User Registration | 6 | 6 | 0 | 0 |
| Login and Logout | 5 | 5 | 0 | 0 |
| Charity Browsing | 4 | 3 | 1 | 0 |
| One-Time Donation | 6 | 6 | 0 | 0 |
| Recurring Donation | 4 | 4 | 0 | 0 |
| Donor Dashboard and Receipts | 3 | 2 | 1 | 0 |
| Transparency Dashboard | 2 | 0 | 1 | 1 |
| **Total** | **30** | **26** | **3** | **1** |

### Technique-Wise Execution Summary

| Testing Technique | Total | Passed | Failed | Blocked |
|-------------------|------:|-------:|-------:|--------:|
| Equivalence Partitioning (EP) | 16 | 12 | 3 | 1 |
| Boundary Value Analysis (BVA) | 5 | 5 | 0 | 0 |
| Decision Table Testing (DTT) | 5 | 5 | 0 | 0 |
| State Transition Testing (STT) | 4 | 4 | 0 | 0 |
| **Total** | **30** | **26** | **3** | **1** |

Detailed manual execution results:

[Manual Test Execution Report](../03_Test_Execution/Test_Execution.md)

---

## 3. Postman API Test Summary

| Test ID | Test Scenario | HTTP Status | Assertions Passed | Result |
|---------|---------------|-------------|------------------:|--------|
| PM_01 | Valid user registration | 201 Created | 3/3 | Pass |
| PM_02 | Duplicate email registration | 409 Conflict | 3/3 | Pass |
| PM_03 | Valid user login | 200 OK | 3/3 | Pass |
| PM_04 | Invalid login credentials | 401 Unauthorized | 3/3 | Pass |
| PM_05 | Retrieve charity listings | 200 OK | 3/3 | Pass |
| PM_06 | Valid one-time donation | 201 Created | 3/3 | Pass |
| PM_07 | Negative donation amount | 201 Created | 0/3 | Fail |
| PM_08 | Valid recurring donation | 201 Created | 3/3 | Pass |
| PM_09 | Unauthorized donation request | 401 Unauthorized | 3/3 | Pass |
| PM_10 | Retrieve transparency data | 200 OK | 3/3 | Pass |
| **Total** | | | **27/30** | **9 Pass, 1 Fail** |

### API Assertion Summary

| Parameter | Count |
|-----------|------:|
| Total API Test Cases | 10 |
| Passed API Test Cases | 9 |
| Failed API Test Cases | 1 |
| Total Automated Assertions | 30 |
| Passed Assertions | 27 |
| Failed Assertions | 3 |
| API Test Pass Rate | 90% |
| Assertion Pass Rate | 90% |

The results represent individual Postman request executions.

Detailed API execution results:

[Postman Testing Report](../05_Test_Automation/Postman_Tests.md)

---

## 4. Overall Test Execution Summary

| Testing Type | Planned | Executed | Passed | Failed | Blocked |
|--------------|--------:|---------:|-------:|-------:|--------:|
| Manual Functional Testing | 30 | 29 | 26 | 3 | 1 |
| Postman API Testing | 10 | 10 | 9 | 1 | 0 |
| **Total** | **40** | **39** | **35** | **4** | **1** |

Executed test cases include passed and failed cases.
Blocked test cases are counted separately.

### Test Execution Metrics

| Metric | Calculation | Result |
|--------|-------------|-------:|
| Execution Coverage | (39 / 40) × 100 | 97.50% |
| Overall Pass Rate | (35 / 39) × 100 | 89.74% |
| Overall Failure Rate | (4 / 39) × 100 | 10.26% |
| Blocked Test Rate | (1 / 40) × 100 | 2.50% |
| Manual Test Pass Rate | (26 / 29) × 100 | 89.66% |
| API Test Pass Rate | (9 / 10) × 100 | 90.00% |
| API Assertion Pass Rate | (27 / 30) × 100 | 90.00% |

---

## 5. Defect Summary

| Defect ID | Defect Title | Related Test Case | Severity | Status |
|-----------|--------------|-------------------|----------|--------|
| DEF_01 | Broken Charity Image | CHR_01 | Minor | Open |
| DEF_02 | Receipt Authentication Error | DSH_03 | Major | Open |
| DEF_03 | Impact Page Navigation Failure | TRN_01, TRN_02 | Major | Open |
| DEF_04 | Negative Donation Amount Accepted by API | PM_07 | Major | Open |

### Defect Severity Distribution

| Severity | Count |
|----------|------:|
| Critical | 0 |
| Major | 3 |
| Minor | 1 |
| Cosmetic | 0 |
| **Total** | **4** |

TRN_02 was blocked because of DEF_03 and does not
represent an additional defect.

All identified defects remain open. No source-code
modifications or defect fixes were performed.

Detailed defect reports:

[Defect Reports](../04_Defect_Reports/)

---

## 6. Key Findings

- User registration, login and logout functionality
  worked as expected in the selected scenarios.
- Charity browsing functionality worked, except for
  a broken charity image.
- One-time and recurring donation workflows operated
  successfully in simulation mode.
- Donation history and donation details were displayed
  correctly in the donor dashboard.
- Receipt accessibility failed due to an authentication error.
- The Impact page could not be accessed through the
  application navigation.
- The transparency API returned data successfully,
  despite the Impact page navigation failure.
- The frontend rejected negative donation amounts,
  but the backend API accepted a negative amount.

The negative donation API defect highlights the importance
of server-side validation in addition to frontend validation.

---

## 7. Recommendations

| Defect ID | Recommended Improvement |
|-----------|-------------------------|
| DEF_01 | Correct the broken charity image URL or image resource. |
| DEF_02 | Ensure authenticated donors can access eligible receipts with proper authorization. |
| DEF_03 | Investigate and correct Impact page routing and frontend integration. |
| DEF_04 | Implement server-side donation amount validation before creating donation records. |

After resolving the defects, the affected test cases
should be retested and regression testing should be
performed on related functionality.

---

## 8. Testing Limitations

- Testing was performed in a local development environment.
- Stripe payments were tested using simulation mode.
- Real payment settlement and recurring deductions were not tested.
- Performance, comprehensive security and cross-browser
  compatibility testing were outside the selected scope.

---

## 9. Conclusion

The GivingTree application was evaluated using manual
functional testing and Postman API testing.

Out of 40 designed test cases, 35 passed, 4 failed and
1 was blocked. A total of 4 defects were identified,
including 3 major defects and 1 minor defect.

The application achieved an overall pass rate of 89.74%
among executed test cases and an execution coverage
of 97.50%.

Most selected core functionalities operated as expected.
However, receipt authentication, transparency navigation
and backend donation validation require improvement.

The testing activity demonstrates the practical application
of test planning, test case design, manual execution,
API automation, defect reporting and test result analysis.

**Academic Testing Activity:** Completed

**Application Status:** Requires Improvements

**Project Date:** 25/11/2026
