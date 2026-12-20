# Security Policy

## Scope

This repository publishes **aggregate-only** research data (means, counts and
percentages in the shared long schema). It intentionally contains **no
individual-level responses, no respondent identifiers and no free-text
respondent content**. The security-relevant surfaces are therefore:

1. **Data integrity** — a published aggregate that misrepresents its source,
   or a schema/validator regression that would let a malformed administration
   into `data/`.
2. **Supply chain** — GitHub Actions workflows (`portal-update.yml`, CI
   validation) and any script under `tools/` or `survey/tools/`.
3. **The published portal** (`dtl-ai.github.io/cures`) — content injection via
   a merged contribution.

## Supported Versions

| Version | Supported |
|---------|-----------|
| v1.1.0  | ✅ |
| v1.0.0  | ❌ (superseded by v1.1.0) |

## Reporting a Vulnerability

Please **do not** open a public issue for a vulnerability.

- **Preferred:** GitHub private vulnerability reporting — open a draft at
  `https://github.com/DTL-AI/cures/security/advisories/new`
- **Alternative:** email the curator at yuhan.jiang@morgan.edu with the
  subject line `[cures security]`.

You should receive an acknowledgement within 7 days. Please include:

- the affected file(s), commit or release tag,
- a minimal reproduction (for data-integrity reports: the source citation and
  the expected vs. observed values),
- the impact you believe it has (misleading published statistics, broken
  validator gate, workflow compromise).

## Response Process

1. Acknowledgement and triage within 7 days.
2. Fix or mitigation committed to `main`; a new tagged release follows when a
   published dataset is affected (Zenodo version bump, so the corrected files
   get a fresh DOI). Published Zenodo versions are immutable snapshots with
   file checksums; we correct forward through new versions, never by silent
   edits to a released DOI.
3. Reporter credited in the release notes unless they prefer anonymity.
   Data-integrity reports may be held under embargo until a corrected release
   is published; say so in your report and we will coordinate disclosure
   timing with you.

## Out of Scope

- Requests for individual-level or respondent data (this repository does not
  hold any; contact the original study authors for microdata).
- Stylistic disputes about the portal — use a normal issue or discussion.