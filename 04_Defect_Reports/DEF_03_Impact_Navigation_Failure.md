# DEF_03 — Impact Page Navigation Failure

## Defect Information

| Field | Details |
|-------|---------|
| Defect ID | DEF_03 |
| Module | Transparency and Impact |
| Test Case IDs | TRN_01, TRN_02 |
| Defect Type | Functional / Navigation |
| Severity | Major |
| Priority | High |
| Status | Open |
| Reported Date | 03/12/2026 |

## Defect Description

Clicking the Impact option in the navigation bar does not
display the transparency and fund allocation page.

## Steps to Reproduce

1. Open the GivingTree application.
2. Log in using valid donor credentials.
3. Navigate to the Dashboard.
4. Click on Impact in the navigation bar.
5. Observe the displayed page.

## Expected Result

The Impact page should open and display transparency
and fund allocation information.

## Actual Result

The application remains on the Dashboard after clicking
Impact. Transparency and fund allocation information
is not displayed.

- TRN_01: Fail — Impact page is inaccessible.
- TRN_02: Blocked — Fund allocation data consistency
  cannot be verified due to the navigation failure.

## Screenshot Evidence

![Impact Navigation Failure](../07_Screenshots/Transparency/TRN_01_Impact_Navigation_Failure.png)

## Possible Cause

The Impact navigation link may have an incorrect route
or missing page implementation. The exact cause requires
source-code verification.

## Recommended Fix

Verify the Impact navigation route and ensure that it
correctly loads the transparency and fund allocation page.
