# uro-log · APRIL R7 — 09.12.2026

Release `20261209_01` completes the mobile layout corrections from R7. The two quick actions now use the same card component as the remaining home actions: all 14 cards have matching dimensions, icon sizes and alignment at 390 and 430 px. At 320 px they use one column. The Russian bottom-navigation labels fit within equal buttons. The DE recommendations action opens the German recommendations section.

R7 also updates the language glyph, theme-aware toolbar icons, equal header and wordmark geometry, centered subtitle and Donate position, approved transparent emblems and favicons. The original Anatomy icon is retained. Current CSS is consolidated. Clinical data, source documents, form drafts and existing access boundaries are preserved.

Validation: DE/RU home-card geometry at 320, 390, 430 and 1280 px; download ZIP CRC and exact restored HTML SHA-256; original-page preservation. Earlier R7 checks cover other sections, themes, navigation and form editing. Print-lifecycle tests use explicit native-print/image doubles and do not establish physical-device printing. This interface release does not claim completion of the full clinical-content audit.

Deployment restores `release-20261209-01.part-00` through `08` and verifies archive SHA-256 `8252f81437a35eaf509b58c4c0c8fbf4dab0cb4640a2f2f18625890b85c9cbb7`.

Standalone HTML SHA-256:
- DE: `b4b317feb8d61b2d959dbbe858fefe1fe8f9998f837da7327dfb8fa77e88bde2`
- RU: `077347c5c8c34001ae3e2eb9978e68bfb4c936589c394513e5c7d6f55eba3aec`
