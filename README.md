# uro-log · APRIL R10 — 10.12.2026

Release `20261210_R10` aligns shared layouts, fixes mobile settings/download duplication, preserves the existing clinical database, and adds an eight-category ambulatory navigation catalogue. Public DE/RU include 18 and 8 guarded field corrections respectively: distinct prostate biopsy standard/variant, one Sachse sequence correction, and relevant guided-biopsy OPS labels. Existing forms, editable reports, links and images are retained.

Validation: unchanged inherited operation nodes compared with R9 after reverting the enumerated corrections; all four standalone ZIPs and 17 email wrappers pass CRC, exact HTML comparison and split reassembly. Browser checks cover desktop layouts, constrained mobile viewports, navigation, bookmarks and Ctrl/Meta+K. Physical macOS/Windows/iPhone and AMEOS workstation testing are outside this run.

Deployment restores `release-20261210-r10.part-00` through `18` and verifies SHA-256 `83e925734ae1ec9ed23b21fdfe3bcc159546c8d6138ac7a85f0de8ae629f412e`. Public Halberstadt remains a redirect to the protected existing portal.
