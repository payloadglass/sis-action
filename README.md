# sis-action

Scan a file or a directory with [sis](https://github.com/payloadglass/sis-release) in GitHub Actions. The action
downloads a pinned, checksum-verified sis release binary, publishes SARIF to the Security tab and the
authoritative JSON report as a build artifact, and can gate the job on the verdict.

**Runners: Linux x86_64 and arm64** (`ubuntu-latest`, `ubuntu-24.04-arm`). macOS and Windows runners are refused
with a clear error (exit 4).

## Usage

```yaml
permissions:
  contents: read
  security-events: write        # required for the SARIF upload to the Security tab

jobs:
  scan:
    runs-on: ubuntu-latest      # or ubuntu-24.04-arm
    steps:
      - uses: actions/checkout@v4
      - id: sis
        uses: payloadglass/sis-action@v1
        with:
          path: path/to/suspect-file.pdf     # a file, or a directory (batch scan)
          version: v0.72.1                   # a real sis release tag; never 'latest'
          profile: strict-gateway
          fail-on: malicious                 # fail the job if the verdict reaches this threshold
      - run: echo "verdict=${{ steps.sis.outputs.verdict }} sha=${{ steps.sis.outputs.asset-sha256 }}"
```

Pin the action itself to a full commit SHA if your policy requires it.

## Inputs

| input | default | notes |
|---|---|---|
| `path` | required | File or directory. A directory is a batch scan: the gate trips on ANY file and SARIF/JSON are one merged document. |
| `glob` | `*` | Filter applied when `path` is a directory (for example `**/*.pdf`). |
| `version` | required | sis release tag. Deterministic; do not use `latest`. Minimum sis version: v0.6.6 for directory scans, v0.6.5 for a single file. Exit codes 5 and 6 need the sis versions listed below. |
| `mirror-repo` | `payloadglass/sis-release` | Public release repo to download the binary and `SHA256SUMS` from. |
| `profile` | `""` | `strict-gateway`, `analyst-deep`, `low-noise-triage` or `ai-ingestion`. |
| `deep` | `false` | Enable deep analysis. |
| `fail-on` | `none` | `none`, `suspicious`, `anomalous` or `malicious`. A tripped gate exits 1. |
| `fail-on-axis` | `none` | `none` or `ingest-unsafe`: the AI-ingestion axis gate, orthogonal to `fail-on`. |
| `upload-sarif` | `true` | Upload SARIF to code scanning. Degrades gracefully without `security-events: write`. |
| `upload-json` | `true` | Upload the JSON report as an artifact. |
| `artifact-name` | `sis-report` | Artifact name. Names must be unique within a workflow run: set one per call or matrix leg. |
| `sarif-category` | `sis-scan` | Code-scanning category. Each SARIF run's `automationDetails.id` is set to `<category>/`, so calls with different categories produce separate code-scanning analyses instead of replacing one another. A batch scan with several SARIF runs gets `<category>/<n>/` per run. |
| `checksum-policy` | `enforce` | `enforce` aborts with exit 4 on a checksum or attestation failure; `warn` continues. |
| `verify-attestation` | `false` | Verify Sigstore build provenance of the archive. |
| `attestation-mode` | `repo` | `repo`: verify against the mirror repo's public attestation store. `bundle`: verify offline against a `.sigstore.json` bundle on the release. |
| `attestation-bundle` | derived | Bundle asset name (mode `bundle`); default `<asset>.sigstore.json`. |
| `attestation-identity-regexp` | `""` | Expected signer identity for bundle verification; empty skips the identity assertion. |
| `github-token` | `${{ github.token }}` | Token for the SARIF upload and attestation verification. |

## Outputs

| output | notes |
|---|---|
| `verdict` | `clean`, `suspicious`, `anomalous`, `malicious` or `unknown`. For a directory, the worst verdict across files. |
| `exit-code` | The sis exit code (table below); `4` when setup failed. |
| `findings-count` | Number of findings (batch total for a directory). |
| `sarif-path`, `json-path` | On-runner paths of the emitted reports. |
| `sis-version` | The release tag used. |
| `asset-sha256` | SHA-256 of the downloaded archive. |

## Exit codes (`exit-code` output and the job's own status)

The uploads always run first, so a non-zero status never suppresses SARIF or JSON.

| code | meaning | sis version that introduced it |
|---|---|---|
| 0 | Clean, or below the `fail-on` threshold. | all |
| 1 | The `fail-on` / `fail-on-axis` gate tripped. A finding, not a malfunction. | v0.6.5 (the oldest version this action supports) |
| 2 | Usage or configuration error. | v0.6.5 |
| 3 | Scanner runtime failure. | v0.6.5 |
| 4 | Action setup failed (download, checksum or attestation, unsupported runner, missing path) or sis could not read the input. | action |
| 5 | **Answered, but incomplete**: coverage was partial or part of the input was refused (for example ambiguous archive member names). A deeper run (`--deep`, a larger object budget) may close the gap. **Not a scanner failure.** The job still fails so an incomplete answer cannot pass as clean; check the report's coverage. | v0.73.0 for `scan` (the same code already means "answered, incomplete" in other sis commands since v0.7.0) |
| 6 | **Cannot tell**: no decision was reached, and the report's residual record says which questions were unsettled. Neither clean nor a detection. **Not a scanner failure.** | v0.73.0 (the number was reserved and documented before 0.73; nothing emits it earlier) |

Exit 1 alone does not prove a detection: always check that the report artifacts exist. Missing output is not a clean scan.

## Supply chain

The binary is verified against `SHA256SUMS` from the same release before use, and the digest is exposed as
`asset-sha256`. With `verify-attestation: true` the action also verifies Sigstore build provenance, either against
the mirror repo's public attestation store (`repo`, default) or offline against a published bundle (`bundle`).
Every third-party action this action calls is pinned to a full commit SHA.

## Pull requests from forks

Do not use `pull_request_target`; a scan needs no secrets. Fork PRs get no `security-events: write`, so the SARIF
upload degrades gracefully (`continue-on-error`) and the JSON artifact is still produced.

## SARIF is best-effort; JSON is authoritative

SARIF is the GitHub UI projection. Nested, binary and document findings may surface as logical rather than
line-anchored locations. Read the `sis-report` JSON artifact for the full verdict and finding set.

## Limits

Linux x86_64 and arm64 runners only. License: MIT.
