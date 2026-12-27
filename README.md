# uro-log · MAY R25

[Deutsch](https://uro-log.de/de/) · [Русский](https://uro-log.de/ru/)

## Public release

The current release is `20261215_R25` (15 December 2026). GitHub Pages publishes the generated `_site` directory. The private Halberstadt and PCa editions are separate.

## Build inputs

[Publish uro-log](.github/workflows/pages.yml) defines the build order and checksums.

1. Join the 19 parts of the R12 base archive in numeric order, from `00` through `18`. The [R12 manifest](release-20261210-r12.json) lists each part and its checksum.
2. Apply R13, R14, R15, R16, R17, R18, R19, R21, R22, R24 and R25 in that order.
3. Verify both language editions and their download manifests before deployment.

Keep the base archive and every update until a new full build replaces this chain. Earlier standalone archives remain in Git history.
