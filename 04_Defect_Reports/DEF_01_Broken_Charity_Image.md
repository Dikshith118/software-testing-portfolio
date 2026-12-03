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
| Reproducibility | Pending retest |

## 2. Environment

- Application: GivingTree
- Operating System: Windows
- Browser: Brave
- Environment: Local Development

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

The charity image should load and display correctly along
with the charity name, description and fundraising details.

## 6. Actual Result

The Water Wells for All charity card displays a broken
image icon instead of the intended charity image.
Other charity details are displayed correctly.

## 7. Impact

The missing image affects the visual appearance and user
experience of the charity listing. The charity information
and action buttons remain visible.

## 8. Screenshot Evidence

![Broken Charity Image](../07_Screenshots/Defects/DEF_01_Broken_Charity_Image.png)

## 9. Suggested Resolution

Verify the charity image URL and ensure that the image
resource is accessible. Implement a fallback image when
the original image fails to load.

## 10. Retest Status

Pending.

## 11. Remarks

The defect was observed during manual functional testing
of the Charity Browsing module. The root cause has not
been confirmed, and no application code was modified.
