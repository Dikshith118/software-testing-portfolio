# API Automation Testing — GivingTree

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
| Actual Execution Date | 05/12/2026 |
| Version | 1.0 |
| Testing Type | API Automation Testing |
| Automation Tool | Postman |
| Total API Test Cases | 10 |

---

## 1. Introduction

API automation testing was performed using Postman to verify
the backend functionality of the GivingTree application.

The testing focused on REST API endpoints, HTTP status codes,
response data, authentication, input validation and donation
processing.

JavaScript assertions were used to automatically validate
API responses against expected results.

A total of 10 API test cases were executed across five
functional modules.

## 2. Testing Objectives

- Verify user registration and authentication APIs.
- Validate charity and transparency data retrieval.
- Verify one-time and recurring donation functionality.
- Validate backend handling of invalid donation amounts.
- Verify authentication requirements for protected endpoints.
- Automate API response validation using JavaScript assertions.
- Identify backend functional defects.

## 3. Test Environment

| Parameter | Details |
|-----------|---------|
| Operating System | Windows |
| IDE | Kiro |
| Automation Tool | Postman |
| API Architecture | REST API |
| Assertion Language | JavaScript |
| Backend | Node.js and Express.js |
| Node.js Version | v22.14.0 |
| Database | MongoDB 8.0.9 |
| Base URL | http://localhost:5000 |
| Data Format | JSON |
| Authentication | JWT Bearer Token |
| Payment Mode | Stripe Simulation Mode |
| Collection Name | GivingTree API Tests |

## 4. Pre-Execution Checklist

- [x] MongoDB service is running.
- [x] Backend server is running.
- [x] Postman is installed and accessible.
- [x] GivingTree API Tests collection is created.
- [x] API endpoints and test data are identified.
- [x] Seeded charity data is available.
- [x] Payment simulation mode is verified.
- [x] JavaScript assertion scripts are prepared.
- [x] Screenshot evidence folder is created.

## 5. API Endpoint Reference

| Test ID | Test Scenario | Method | Endpoint | Authentication |
|---------|---------------|--------|----------|----------------|
| PM_01 | Valid user registration | POST | /api/auth/register | No |
| PM_02 | Duplicate email registration | POST | /api/auth/register | No |
| PM_03 | Valid user login | POST | /api/auth/login | No |
| PM_04 | Invalid login credentials | POST | /api/auth/login | No |
| PM_05 | Retrieve charity listings | GET | /api/charities | No |
| PM_06 | Valid one-time donation | POST | /api/donations/one-time | Yes |
| PM_07 | Negative donation amount | POST | /api/donations/one-time | Yes |
| PM_08 | Valid recurring donation | POST | /api/donations/recurring | Yes |
| PM_09 | Unauthorized donation request | POST | /api/donations/one-time | Intentionally omitted |
| PM_10 | Retrieve transparency data | GET | /api/donations/transparency | No |

## 6. Test Data and Configuration

| Parameter | Value |
|-----------|-------|
| Test Donor Name | Postman Donor |
| Test Email | postman.donor001@example.com |
| Valid Password | Registered test account password |
| Invalid Password | WrongPassword@123 |
| Charity Name | STEM Sisters Initiative |
| Charity ID | 6b0a6c5dac36829949059a55 |
| Valid One-Time Donation | 50 USD |
| Negative Donation Amount | -10 USD |
| Valid Recurring Donation | 25 USD |
| Currency | usd |
| Recurring Frequency | monthly |

### 6.1 Request Headers

| Header | Value |
|--------|-------|
| Content-Type | application/json |
| Authorization | Bearer token, where required |

### 6.2 Authentication

A JWT token is obtained after successful login using PM_03.

The token is used for authenticated donation requests in
PM_06, PM_07 and PM_08.

PM_09 intentionally excludes authentication to verify that
unauthorized donation requests are rejected.

Authentication tokens must not be exposed in the public
GitHub repository.

The request configurations and assertion scripts below
provide reproducible versions of the tested scenarios.
Fresh registration data and a valid JWT token are required
when repeating the tests.

---

## 7. API Test Cases and Execution

### 7.1 PM_01 — Valid User Registration

**Module:** User Registration

**Objective:** Verify that a new donor can register
successfully using valid credentials.

| Parameter | Details |
|-----------|---------|
| HTTP Method | POST |
| Request URL | http://localhost:5000/api/auth/register |
| Authorization | No Auth |
| Content-Type | application/json |

#### Request Body

```json
{
    "name": "Postman Donor",
    "email": "postman.donor001@example.com",
    "password": "{{testPassword}}"
}
```

The `testPassword` variable must contain the password
selected for the test account.

#### Expected Result

- User registration is successful.
- HTTP status code is 201 Created.
- A valid JSON response is returned.

#### Postman Test Script

```javascript
pm.test("User registration is successful", function () {
    pm.response.to.have.status(201);
});

pm.test("Response is in JSON format", function () {
    pm.response.to.be.json;
});

pm.test("Registration response contains data", function () {
    const response = pm.response.json();
    pm.expect(response).to.be.an("object");
    pm.expect(Object.keys(response).length).to.be.above(0);
});
```

#### Execution Result

| Parameter | Result |
|-----------|--------|
| HTTP Status Code | 201 Created |
| Actual Result | New donor account registered successfully |
| Assertions Passed | 3/3 |
| Test Status | Pass |
| Defect ID | — |

**Screenshot:** `PM_01_Valid_Registration.png`

---

### 7.2 PM_02 — Duplicate Email Registration

**Module:** User Registration

**Objective:** Verify that registration using an already
registered email address is rejected.

**Precondition:** The email used in PM_01 is already registered.

| Parameter | Details |
|-----------|---------|
| HTTP Method | POST |
| Request URL | http://localhost:5000/api/auth/register |
| Authorization | No Auth |
| Content-Type | application/json |

#### Request Body

```json
{
    "name": "Postman Donor",
    "email": "postman.donor001@example.com",
    "password": "{{testPassword}}"
}
```

#### Expected Result

- Duplicate registration is rejected.
- HTTP status code is 409 Conflict.
- An appropriate error message is returned.

#### Postman Test Script

```javascript
pm.test("Duplicate registration is rejected", function () {
    pm.response.to.have.status(409);
});

pm.test("Response is in JSON format", function () {
    pm.response.to.be.json;
});

pm.test("Duplicate email error message is returned", function () {
    const response = pm.response.json();
    pm.expect(response).to.have.property("message");
    pm.expect(response.message).to.include("already exists");
});
```

#### Execution Result

| Parameter | Result |
|-----------|--------|
| HTTP Status Code | 409 Conflict |
| Actual Result | Duplicate email registration was rejected |
| Assertions Passed | 3/3 |
| Test Status | Pass |
| Defect ID | — |

**Screenshot:** `PM_02_Duplicate_Registration.png`

---

### 7.3 PM_03 — Valid User Login

**Module:** Authentication

**Objective:** Verify that a registered donor can log in
using valid credentials and obtain an authentication token.

| Parameter | Details |
|-----------|---------|
| HTTP Method | POST |
| Request URL | http://localhost:5000/api/auth/login |
| Authorization | No Auth |
| Content-Type | application/json |

#### Request Body

```json
{
    "email": "postman.donor001@example.com",
    "password": "{{testPassword}}"
}
```

#### Expected Result

- Login is successful.
- HTTP status code is 200 OK.
- A valid authentication token is returned.

#### Postman Test Script

```javascript
pm.test("User login is successful", function () {
    pm.response.to.have.status(200);
});

pm.test("Response is in JSON format", function () {
    pm.response.to.be.json;
});

pm.test("Authentication token is returned", function () {
    const response = pm.response.json();
    pm.expect(response).to.have.property("token");
    pm.expect(response.token).to.be.a("string");
    pm.expect(response.token.length).to.be.above(0);
});
```

#### Execution Result

| Parameter | Result |
|-----------|--------|
| HTTP Status Code | 200 OK |
| Actual Result | User authenticated successfully and JWT token returned |
| Assertions Passed | 3/3 |
| Test Status | Pass |
| Defect ID | — |

**Screenshot:** `PM_03_Valid_Login.png`

---

### 7.4 PM_04 — Invalid Login Credentials

**Module:** Authentication

**Objective:** Verify that login using an incorrect
password is rejected.

| Parameter | Details |
|-----------|---------|
| HTTP Method | POST |
| Request URL | http://localhost:5000/api/auth/login |
| Authorization | No Auth |
| Content-Type | application/json |

#### Request Body

```json
{
    "email": "postman.donor001@example.com",
    "password": "WrongPassword@123"
}
```

#### Expected Result

- Login request is rejected.
- HTTP status code is 401 Unauthorized.
- An invalid credentials error message is returned.

#### Postman Test Script

```javascript
pm.test("Invalid login credentials are rejected", function () {
    pm.response.to.have.status(401);
});

pm.test("Response is in JSON format", function () {
    pm.response.to.be.json;
});

pm.test("Invalid credentials message is returned", function () {
    const response = pm.response.json();
    pm.expect(response.message).to.eql("Invalid credentials");
});
```

#### Execution Result

| Parameter | Result |
|-----------|--------|
| HTTP Status Code | 401 Unauthorized |
| Actual Result | Application returned "Invalid credentials" |
| Assertions Passed | 3/3 |
| Test Status | Pass |
| Defect ID | — |

**Screenshot:** `PM_04_Invalid_Login.png`

---

### 7.5 PM_05 — Retrieve Charity Listings

**Module:** Charity Browsing

**Objective:** Verify that available charity information
can be retrieved successfully through the API.

| Parameter | Details |
|-----------|---------|
| HTTP Method | GET |
| Request URL | http://localhost:5000/api/charities |
| Authorization | No Auth |
| Request Body | None |

#### Expected Result

- Charity information is retrieved successfully.
- HTTP status code is 200 OK.
- Response contains a non-empty charities array.

#### Postman Test Script

```javascript
pm.test("Charity listings retrieved successfully", function () {
    pm.response.to.have.status(200);
});

pm.test("Response is in JSON format", function () {
    pm.response.to.be.json;
});

pm.test("Response contains charity data", function () {
    const response = pm.response.json();
    pm.expect(response.charities).to.be.an("array");
    pm.expect(response.charities.length).to.be.above(0);
});
```

#### Execution Result

| Parameter | Result |
|-----------|--------|
| HTTP Status Code | 200 OK |
| Actual Result | Charity listings, donation needs and fundraising goals were returned |
| Assertions Passed | 3/3 |
| Test Status | Pass |
| Defect ID | — |

**Screenshot:** `PM_05_Charity_Listings.png`

---

### 7.6 PM_06 — Valid One-Time Donation

**Module:** Donation Processing

**Objective:** Verify that an authenticated donor can
submit a valid one-time donation.

**Precondition:** A valid JWT token and charity ID are available.

| Parameter | Details |
|-----------|---------|
| HTTP Method | POST |
| Request URL | http://localhost:5000/api/donations/one-time |
| Authorization | Bearer Token |
| Content-Type | application/json |

#### Request Body

```json
{
    "charityId": "6b0a6c5dac36829949059a55",
    "amount": 50,
    "currency": "usd"
}
```

#### Expected Result

- One-time donation is recorded successfully.
- HTTP status code is 201 Created.
- Donation amount and frequency match the submitted data.

#### Postman Test Script

```javascript
pm.test("One-time donation request is successful", function () {
    pm.response.to.have.status(201);
});

pm.test("Response is in JSON format", function () {
    pm.response.to.be.json;
});

pm.test("Donation response contains correct data", function () {
    const response = pm.response.json();
    pm.expect(response).to.have.property("donation");
    pm.expect(response.donation.amount).to.eql(50);
    pm.expect(response.donation.currency).to.eql("usd");
    pm.expect(response.donation.frequency).to.eql("one-time");
    pm.expect(response.donation.status).to.eql("succeeded");
});
```

#### Execution Result

| Parameter | Result |
|-----------|--------|
| HTTP Status Code | 201 Created |
| Donation Amount | 50 USD |
| Donation Frequency | one-time |
| Donation Status | succeeded |
| Payment Mode | Simulated |
| Actual Result | One-time donation recorded successfully |
| Assertions Passed | 3/3 |
| Test Status | Pass |
| Defect ID | — |

**Screenshot:** `PM_06_One_Time_Donation.png`

---

### 7.7 PM_07 — Negative Donation Amount

**Module:** Donation Processing

**Objective:** Verify that the backend rejects a donation
request containing a negative amount.

**Precondition:** A valid JWT token and charity ID are available.

| Parameter | Details |
|-----------|---------|
| HTTP Method | POST |
| Request URL | http://localhost:5000/api/donations/one-time |
| Authorization | Bearer Token |
| Content-Type | application/json |

#### Request Body

```json
{
    "charityId": "6b0a6c5dac36829949059a55",
    "amount": -10,
    "currency": "usd"
}
```

#### Expected Result

- Negative donation amount is rejected.
- An appropriate client error status code is returned.
- A validation error message is returned.
- No donation record is created.

#### Postman Test Script

```javascript
pm.test("Negative donation amount is rejected", function () {
    pm.expect(pm.response.code).to.be.oneOf([400, 422]);
});

pm.test("Validation error message is returned", function () {
    const response = pm.response.json();
    pm.expect(response).to.have.property("message");
});

pm.test("No invalid donation record is returned", function () {
    const response = pm.response.json();
    pm.expect(response).to.not.have.property("donation");
});
```

#### Execution Result

| Parameter | Result |
|-----------|--------|
| Expected HTTP Status Code | 400 or 422 |
| Actual HTTP Status Code | 201 Created |
| Submitted Amount | -10 USD |
| Recorded Amount | -10 USD |
| Donation Status | succeeded |
| Payment Mode | Simulated |
| Actual Result | Backend accepted the negative donation amount and created a donation record |
| Assertions Passed | 0/3 |
| Assertions Failed | 3/3 |
| Test Status | Fail |
| Defect ID | DEF_04 |

#### Defect Observation

The backend accepted a negative donation amount of -10 USD
and returned HTTP 201 Created.

The response contained a donation record with a negative
amount and a succeeded status.

Although the frontend prevents negative donation amounts,
the backend did not enforce equivalent validation in the
tested simulation mode.

This issue may affect donation records, fundraising totals
and financial data integrity.

The defect was documented as DEF_04.

**Screenshot:** `PM_07_Negative_Donation.png`

**Defect Report:**

`04_Defect_Reports/DEF_04_Negative_Donation_Validation.md`

---

### 7.8 PM_08 — Valid Recurring Donation

**Module:** Donation Processing

**Objective:** Verify that an authenticated donor can
submit a valid monthly recurring donation.

| Parameter | Details |
|-----------|---------|
| HTTP Method | POST |
| Request URL | http://localhost:5000/api/donations/recurring |
| Authorization | Bearer Token |
| Content-Type | application/json |

#### Request Body

```json
{
    "charityId": "6b0a6c5dac36829949059a55",
    "amount": 25,
    "currency": "usd",
    "frequency": "monthly"
}
```

#### Expected Result

- Recurring donation request is accepted.
- HTTP status code is 201 Created.
- Donation amount and frequency match the request.
- Donation remains pending in simulation mode.

#### Postman Test Script

```javascript
pm.test("Recurring donation request is successful", function () {
    pm.response.to.have.status(201);
});

pm.test("Response is in JSON format", function () {
    pm.response.to.be.json;
});

pm.test("Recurring donation contains correct data", function () {
    const response = pm.response.json();
    pm.expect(response).to.have.property("donation");
    pm.expect(response.donation.amount).to.eql(25);
    pm.expect(response.donation.currency).to.eql("usd");
    pm.expect(response.donation.frequency).to.eql("monthly");
    pm.expect(response.donation.status).to.eql("pending");
});
```

#### Execution Result

| Parameter | Result |
|-----------|--------|
| HTTP Status Code | 201 Created |
| Donation Amount | 25 USD |
| Donation Frequency | monthly |
| Donation Status | pending |
| Payment Mode | Simulated |
| Actual Result | Monthly recurring donation request recorded successfully |
| Assertions Passed | 3/3 |
| Test Status | Pass |
| Defect ID | — |

The pending status is expected because Stripe is not
configured for actual recurring payment processing.

**Screenshot:** `PM_08_Recurring_Donation.png`

---

### 7.9 PM_09 — Unauthorized Donation Request

**Module:** Donation Processing

**Objective:** Verify that an unauthenticated user cannot
submit a protected donation request.

| Parameter | Details |
|-----------|---------|
| HTTP Method | POST |
| Request URL | http://localhost:5000/api/donations/one-time |
| Authorization | No Auth |
| Content-Type | application/json |

#### Request Body

```json
{
    "charityId": "6b0a6c5dac36829949059a55",
    "amount": 50,
    "currency": "usd"
}
```

#### Expected Result

- Unauthorized donation request is rejected.
- HTTP status code is 401 Unauthorized.
- Authentication error message is returned.

#### Postman Test Script

```javascript
pm.test("Unauthorized donation request is rejected", function () {
    pm.response.to.have.status(401);
});

pm.test("Response is in JSON format", function () {
    pm.response.to.be.json;
});

pm.test("Authentication error message is returned", function () {
    const response = pm.response.json();
    pm.expect(response.message).to.eql("Authentication required");
});
```

#### Execution Result

| Parameter | Result |
|-----------|--------|
| HTTP Status Code | 401 Unauthorized |
| Actual Result | Application returned "Authentication required" |
| Assertions Passed | 3/3 |
| Test Status | Pass |
| Defect ID | — |

**Screenshot:** `PM_09_Unauthorized_Donation.png`

---

### 7.10 PM_10 — Retrieve Transparency Data

**Module:** Transparency Dashboard

**Objective:** Verify that charity transparency and
donation summary information can be retrieved through the API.

| Parameter | Details |
|-----------|---------|
| HTTP Method | GET |
| Request URL | http://localhost:5000/api/donations/transparency |
| Authorization | No Auth |
| Request Body | None |

#### Expected Result

- Transparency information is retrieved successfully.
- HTTP status code is 200 OK.
- Response contains donation summary and charity information.

#### Postman Test Script

```javascript
pm.test("Transparency data retrieved successfully", function () {
    pm.response.to.have.status(200);
});

pm.test("Response is in JSON format", function () {
    pm.response.to.be.json;
});

pm.test("Response contains transparency summary", function () {
    const response = pm.response.json();
    pm.expect(response.summary).to.be.an("array");
    pm.expect(response.summary.length).to.be.above(0);
});
```

#### Execution Result

| Parameter | Result |
|-----------|--------|
| HTTP Status Code | 200 OK |
| Charity Name | STEM Sisters Initiative |
| Total Amount Returned | 280 USD |
| Donation Count | 10 |
| Recurring Count | 2 |
| Fundraising Target | 18,000 USD |
| Amount Raised | 6,200 USD |
| Actual Result | Transparency summary, fundraising goals and updates were returned successfully |
| Assertions Passed | 3/3 |
| Test Status | Pass |
| Defect ID | — |

#### Observation

The transparency API returned data successfully even though
the Impact page navigation failed during manual UI testing.

This confirms that transparency data is accessible through
the tested backend endpoint. The frontend navigation issue
remains documented as DEF_03.

The returned donation totals were observed but were not
independently reconciled against database records.

**Screenshot:** `PM_10_Transparency_Data.png`

---

## 8. API Test Execution Summary

| Test ID | Test Scenario | Expected HTTP Status | Actual HTTP Status | Assertions Passed | Status | Defect ID |
|---------|---------------|----------------------|--------------------|-------------------|--------|-----------|
| PM_01 | Valid user registration | 201 | 201 | 3/3 | Pass | — |
| PM_02 | Duplicate email registration | 409 | 409 | 3/3 | Pass | — |
| PM_03 | Valid user login | 200 | 200 | 3/3 | Pass | — |
| PM_04 | Invalid login credentials | 401 | 401 | 3/3 | Pass | — |
| PM_05 | Retrieve charity listings | 200 | 200 | 3/3 | Pass | — |
| PM_06 | Valid one-time donation | 201 | 201 | 3/3 | Pass | — |
| PM_07 | Negative donation amount | 400 or 422 | 201 | 0/3 | Fail | DEF_04 |
| PM_08 | Valid recurring donation | 201 | 201 | 3/3 | Pass | — |
| PM_09 | Unauthorized donation request | 401 | 401 | 3/3 | Pass | — |
| PM_10 | Retrieve transparency data | 200 | 200 | 3/3 | Pass | — |
| **Total** | **10 Test Cases** | — | — | **27/30** | **9 Pass, 1 Fail** | **1 Defect** |

Expected rejection responses such as HTTP 401 and 409
are considered successful test outcomes when they match
the expected application behavior.

## 9. Module-Wise API Execution Summary

| Module | Total | Passed | Failed | Blocked |
|--------|-------|--------|--------|---------|
| User Registration | 2 | 2 | 0 | 0 |
| Authentication | 2 | 2 | 0 | 0 |
| Charity Browsing | 1 | 1 | 0 | 0 |
| Donation Processing | 4 | 3 | 1 | 0 |
| Transparency Dashboard | 1 | 1 | 0 | 0 |
| **Total** | **10** | **9** | **1** | **0** |

## 10. API Test Execution Metrics

| Metric | Final Value |
|--------|-------------|
| Total Planned API Test Cases | 10 |
| Total Executed API Test Cases | 10 |
| Passed Test Cases | 9 |
| Failed Test Cases | 1 |
| Blocked Test Cases | 0 |
| Not Executed Test Cases | 0 |
| Execution Percentage | 100% |
| Pass Percentage | 90% |
| Fail Percentage | 10% |
| Total Automated Assertions | 30 |
| Passed Assertions | 27 |
| Failed Assertions | 3 |
| Assertion Pass Percentage | 90% |
| New Defects Identified | 1 |

### Metric Calculations

| Metric | Formula | Calculation |
|--------|---------|-------------|
| Execution Percentage | (Executed / Planned) × 100 | (10 / 10) × 100 = 100% |
| Pass Percentage | (Passed / Executed) × 100 | (9 / 10) × 100 = 90% |
| Fail Percentage | (Failed / Executed) × 100 | (1 / 10) × 100 = 10% |
| Assertion Pass Percentage | (Passed Assertions / Total Assertions) × 100 | (27 / 30) × 100 = 90% |

Test case counts and assertion counts are maintained
separately because each API test case contains multiple
automated assertions.

---

## 11. Screenshot Evidence

Location: `07_Screenshots/Postman/`

| Test ID | Screenshot Filename |
|---------|---------------------|
| PM_01 | PM_01_Valid_Registration.png |
| PM_02 | PM_02_Duplicate_Registration.png |
| PM_03 | PM_03_Valid_Login.png |
| PM_04 | PM_04_Invalid_Login.png |
| PM_05 | PM_05_Charity_Listings.png |
| PM_06 | PM_06_One_Time_Donation.png |
| PM_07 | PM_07_Negative_Donation.png |
| PM_08 | PM_08_Recurring_Donation.png |
| PM_09 | PM_09_Unauthorized_Donation.png |
| PM_10 | PM_10_Transparency_Data.png |

Screenshot evidence records the API requests, response
bodies, HTTP status codes and automated assertion results.

Sensitive authentication tokens must be redacted before
uploading screenshot evidence to GitHub.

## 12. Defect Summary

One new functional defect was identified during API testing.

| Defect ID | Related Test ID | Description | Severity | Priority | Status |
|-----------|-----------------|-------------|----------|----------|--------|
| DEF_04 | PM_07 | Backend accepts negative donation amounts and creates invalid donation records | Major | High | Open |

**Defect Report:**

`04_Defect_Reports/DEF_04_Negative_Donation_Validation.md`

**Recommended Fix:**

Implement server-side donation amount validation before
creating donation records or initiating payment processing.

The backend should reject negative, zero and otherwise
invalid donation amounts according to the application's
donation amount requirements.

No defect fixes or retesting were performed.

## 13. API Testing Observations

- Registration and authentication APIs worked as expected.
- Duplicate email registration and invalid login credentials
  were correctly rejected.
- Charity listings and transparency information were
  retrieved successfully.
- Valid one-time donations were recorded with a succeeded status.
- Valid recurring donations were recorded with a pending status
  because Stripe was not configured.
- Unauthorized donation requests were rejected.
- Negative donation amounts were accepted by the backend
  in simulation mode, resulting in DEF_04.
- The frontend and backend exhibited inconsistent donation
  amount validation.
- The transparency API returned data despite the frontend
  Impact navigation issue.

## 14. Postman Collection

| Parameter | Details |
|-----------|---------|
| Collection Name | GivingTree API Tests |
| Total API Requests | 10 |
| Assertion Scripts | JavaScript |
| Individual Request Execution | Completed |
| Collection Runner Execution | Pending verification |
| Collection Export | Pending |

The collection contains the API requests, request bodies,
authentication configuration and automated assertion scripts.

The exported Postman collection will be maintained in:

`05_Test_Automation/GivingTree_API_Tests.postman_collection.json`

The individual API requests were executed using Postman,
and their response assertions were evaluated automatically.

Collection Runner execution can be used to repeat the
complete API test suite in a single run.

Fresh registration data and valid authentication tokens
must be configured before repeating the collection.

Collection Runner execution is not counted as an additional
API test case.

## 15. Testing Limitations

- API testing was performed against the local backend server.
- All donation requests were tested in Stripe simulation mode.
- Live financial transactions were not performed.
- Actual recurring payment deductions were not verified.
- Donation summary totals were not independently reconciled
  against database records.
- Performance, load and comprehensive security testing were
  outside the current scope.
- No application source-code modifications were performed.

---

## 16. Conclusion

API automation testing of the GivingTree application was
performed using Postman and JavaScript assertions.

A total of 10 API test cases were executed across five
functional modules. Nine test cases passed and one failed,
resulting in a test execution percentage of 100% and
a pass percentage of 90%.

A total of 30 automated assertions were evaluated, of which
27 passed and three failed.

Registration, authentication, charity retrieval, valid
donation processing and transparency data retrieval worked
as expected within the tested scenarios.

One major defect was identified in backend donation amount
validation. The application accepted a negative donation
amount and created an invalid donation record in simulation
mode.

This defect demonstrates the importance of backend validation
in addition to frontend input validation.

The identified defect was documented as DEF_04 with
corresponding screenshot evidence and remains open
for resolution and retesting.

**Total API Test Cases:** 10

**Final API Test Result:** 9 Passed, 1 Failed.

**Automated Assertion Result:** 27 Passed, 3 Failed.

**API Test Pass Percentage:** 90%

**New Defects Identified:** 1

**Execution Status:** Individual API Testing Completed
with One Open Defect.

---

**Prepared By**

Dikshith S — 1MS24IS406

Akshay Kumar — 1MS24IS403

Department of Information Science and Engineering

M. S. Ramaiah Institute of Technology

**Subject:** Software Testing
