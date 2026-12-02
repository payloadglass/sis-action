# Changelog

## v1.0.1

- Fix: `sarif-category` now takes effect. sis writes a fixed `automationDetails.id` that GitHub preferred over the input, so every upload landed in category `sis` and replaced the previous one. The action now sets each SARIF run's `automationDetails.id` to `<category>/` before the upload. The verification asserts that two calls with different categories produce two analyses.

## v1.0.0

First stable release.

- Linux **x86_64 and arm64** runners (`aarch64-unknown-linux-gnu`). macOS and Windows runners are refused with exit 4.
- Downloads a pinned, checksum-verified sis release binary from `payloadglass/sis-release` (optional Sigstore provenance check).
- One scan emits SARIF, the authoritative JSON report and the verdict gate. A directory is a batch scan.
- Exit codes 0-6 mapped and documented. Exit 5 (answered, incomplete) and exit 6 (cannot tell, sis 0.73+) are never reported as scanner failures.
- `artifact-name` input (default `sis-report`) so several calls or matrix legs in one run do not collide on the artifact name; the `exit-code` output reports `4` when setup fails.
- Third-party actions are pinned to full commit SHAs.
- Verified from the public path (`uses: payloadglass/sis-action@v1`) on ubuntu-latest and ubuntu-24.04-arm in `payloadglass/sis-sarif-smoke`.
