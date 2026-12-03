# DEF_01 — Broken Charity Image

## 1. Defect Details

| Parameter | Details |
|-----------|---------|
| Defect ID | DEF_01 |
| Defect Title | Broken image for Water Wells for All charity |
| Module | Charity Browsing |
| Related Test Case | CHR_01 |
| Defect Type | UI / Visual Defect |
| Severity | Minor |
| Priority | Low |
| Status | New |
| Reproducibility | Pending verification |

## 2. Environment

- Application: GivingTree
- Operating System: Windows
- Browser: Brave
- Environment: Local Development
- Application URL: http://localhost:5173

## 3. Preconditions

- Application is running.
- Discover page is accessible.

## 4. Steps to Reproduce

1. Open the GivingTree application.
2. Navigate to the Discover page.
3. Scroll to the Vetted non-profits section.
4. Locate the Water Wells for All charity card.
5. Observe the charity image.

## 5. Expected Result

All charity cards should display their respective images correctly along with their charity details and fundraising information.

## 6. Actual Result

The Water Wells for All charity card displays a broken image icon instead of its intended image, while the other two charity images are displayed correctly.

## 7. Impact

The defect affects visual consistency and user experience. However, charity information and action buttons remain visible. Hence, it is classified as Minor severity and Low priority.

## 8. Screenshot Evidence

**Filename:** CHR_01_Charity_Listing.png

**Location:** `07_Screenshots/Charity_Browsing/`

![Broken Charity Image](../07_Screenshots/Charity_Browsing/CHR_01_Charity_Listing.png)

## 9. Suggested Resolution

- Verify the image URL and resource availability.
- Provide a fallback image if the original image fails to load.

## 10. Retest Status

Pending — no fix has been implemented.

## 11. Remarks

The defect was identified during CHR_01 manual testing. The root cause has not been confirmed, and no application code was modified.
