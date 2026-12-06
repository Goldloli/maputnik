# PR #2365 visual evidence

Captured in Chromium, English, 900px high, with the same repository rectangles style and device scale 1.

Before: 253b58446254c6ca9dc92e4d810cef864972872c. After: c650b0aa6b5f10aebe735c273cd3ea56415df451.

| Width | Before | After | Open overflow menu |
| --- | --- | --- | --- |
| 1600px | ![Before](maplibre-maputnik-2365-before-1600.png) | ![After](maplibre-maputnik-2365-after-1600.png) | Not needed |
| 1280px | ![Before](maplibre-maputnik-2365-before-1280.png) | ![After](maplibre-maputnik-2365-after-1280.png) | ![Menu](maplibre-maputnik-2365-menu-1280.png) |
| 800px | ![Before](maplibre-maputnik-2365-before-800.png) | ![After](maplibre-maputnik-2365-after-800.png) | ![Menu](maplibre-maputnik-2365-menu-800.png) |
| 390px | ![Before](maplibre-maputnik-2365-before-390.png) | ![After](maplibre-maputnik-2365-after-390.png) | ![Menu](maplibre-maputnik-2365-menu-390.png) |

The toolbar remains fully expanded at 1600px. At the other widths, Maplibre Settings opens from the overflow menu and the menu closes. No page exceptions were observed. The 390px regression test fails before the alignment fix (viewport ratio 0.8636) and passes after it. Three targeted E2E tests, ESLint, Stylelint, and the application build pass. The existing narrow editor panels are visible in the captures; this PR changes the toolbar.

Evidence collected by Codex (GPT-6); provided for the contributor to review in accordance with MapLibre’s AI policy.
