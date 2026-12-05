# DEF_04 — Negative Donation Amount Accepted by Backend

## Defect Details

| Field | Details |
|---|---|
| Defect ID | DEF_04 |
| Related Test Case | PM_07 |
| Module | Donation API |
| Defect Type | Backend Input Validation |
| Severity | Major |
| Priority | High |
| Status | Open |
| Reported Date | 05/12/2026 |
| Reproducibility | Observed once; repeat verification pending |

## Description

The backend accepts a negative donation amount of -10 USD
and creates a simulated donation with a succeeded status.

Although frontend validation prevents negative amounts
(DON_02), direct API requests bypass this restriction.

## Test Environment

- Application: GivingTree
- Operating System: Windows
- Testing Tool: Postman
- Backend: Node.js and Express.js
- Database: MongoDB
- Payment Mode: Stripe Simulation Mode

## Steps to Reproduce

1. Open Postman and authenticate using a valid donor account.
2. Configure Bearer Token authorization using a valid JWT.
3. Create a POST request to:
   `http://localhost:5000/api/donations/one-time`
4. Select Body → raw → JSON and enter the following request body:

```json
{
    "charityId": "6b0a6c5dac36829949059a55",
    "amount": -10,
    "currency": "usd"
}
```

5. Send the request and observe the HTTP response and
   automated assertion results.

## Expected Result

The backend should reject the negative donation amount,
return HTTP 400 or 422 with a validation error, and prevent
donation creation.

## Actual Result

- HTTP Status: 201 Created
- Donation Amount: -10 USD
- Donation Frequency: one-time
- Donation Status: succeeded
- Simulation Mode: true
- Response Time: 17 ms
- Automated Assertions: 0/3 passed
- Test Status: Fail

The API returned a newly created simulated donation with
a negative amount instead of rejecting the request.

No live payment was processed.

## Impact

- Invalid donation records can be created.
- Donation history may contain negative amounts.
- Fundraising totals and financial reports may become
  inaccurate if invalid records are included.
- Frontend validation can be bypassed through direct
  API requests.

## Screenshot Evidence

- [PM_07_Negative_Donation.png](../07_Screenshots/Postman/PM_07_Negative_Donation.png)

Additional assertion failure screenshot, if captured:

`../07_Screenshots/Postman/PM_07_Assertion_Failure.png`

## Possible Cause

Missing or insufficient server-side donation amount
validation in the simulated donation processing path.

The exact source-code cause has not been verified.

## Recommended Fix

Implement server-side validation to ensure donation
amounts are numeric, finite and meet the permitted
minimum donation amount before creating records.

Return an appropriate HTTP 400 or 422 validation response
for invalid donation amounts.

## Defect Status

Open — Requires correction and retesting.

Severity and priority are recommended classifications.
Live Stripe payment behavior has not been tested.
