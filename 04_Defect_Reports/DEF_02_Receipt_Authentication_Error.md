# DEF_02 — Donation Receipt Authentication Error

## Defect Information

| Field | Details |
|-------|---------|
| Defect ID | DEF_02 |
| Module | Donor Dashboard and Receipts |
| Test Case ID | DSH_03 |
| Defect Type | Functional |
| Severity | Major |
| Priority | High |
| Status | Open |
| Reported Date | 03/12/2026 |

## Defect Description

An authenticated donor is unable to access the donation receipt
from the dashboard.

## Steps to Reproduce

1. Log in using valid donor credentials.
2. Navigate to the Dashboard.
3. Locate a successful one-time donation.
4. Click on "View receipt".
5. Observe the displayed response.

## Expected Result

The corresponding donation receipt should be displayed successfully.

## Actual Result

The application displays the following error:

`{"message":"Authentication required"}`

The receipt is not accessible even though the donor is logged in.

## Screenshot Evidence

![Receipt Authentication Error](../07_Screenshots/Donor_Dashboard/DSH_03_Receipt_Authentication_Error.png)

## Possible Cause

The receipt request may not include the required JWT authentication
token. The exact cause requires source-code verification.

## Recommended Fix

Ensure that receipt requests include valid authentication credentials
and allow authorized donors to access their own receipts.
