# Project Policies

Repository policies enforced by automation.

## GitHub Actions policy

### External actions must be SHA pinned

Policy file: [pinned actions policy](https://github.com/stelewis/tq/blob/main/.github/workflows/pinned-actions-policy.yml)

All external `uses:` references in workflows and composite actions must pin to a full 40-character commit SHA.

Allowed exceptions:

- local actions (`./...`)
- `docker://` references

Why this matters:

- protects workflows from mutable tag drift,
- supports reproducible and auditable CI behavior,
- reduces supply-chain risk.

## Pre-commit hook policy

### External pre-commit hooks must be SHA pinned

Policy file: [frozen pre-commit policy](https://github.com/stelewis/tq/blob/main/.github/workflows/frozen-pre-commit-policy.yml)

All external pre-commit hooks in `.pre-commit-config.yaml` must pin `rev:` to a full 40-character commit SHA.

Allowed exceptions:

- local hooks (`repo: local`)

Why this matters:

- protects local quality and secret-scanning automation from mutable tag drift,
- keeps hook execution reproducible across contributor machines and CI,
- aligns pre-commit hooks with the same supply-chain bar as GitHub Actions.

## Dependabot coverage policy

GitHub Actions dependency updates must cover both workflow files and local composite actions.

Required coverage:

- `directory: "/"` or `directories: ["/"]` to cover `.github/workflows`
- `directory: "/.github/actions/*"` or equivalent `directories` entry to cover local composite actions
- a single `github-actions` update block that owns the whole GitHub Actions surface

Enforcement:

- CI runs `cargo dev policy verify-dependabot --repo-root .`

Why this matters:

- prevents local actions from drifting outside automated dependency updates,
- keeps workflow and composite-action maintenance in one explicit policy surface,

## Dependency advisories

Dependabot proposes weekly updates for GitHub Actions, pre-commit hooks, Rust, Python and npm. CI enforces immutable action and hook refs independently of version updates.

The [dependency security workflow](https://github.com/stelewis/tq/blob/main/.github/workflows/dependency-security.yml) runs independent scans weekly and on demand so new advisories are visible even when the lockfiles do not change.

- Rust: `cargo audit -D warnings` and `cargo deny check` also run in CI on Rust dependency and security-policy changes.
- Python: `uv audit --locked` runs on every CI change, including development dependencies.
- Docs: `npm audit --package-lock-only` also runs in CI on Node dependency and docs-toolchain changes.

## Release provenance policy

Tag-triggered release runs must:

- promote only `dist/*` artifacts validated by the tag-triggered CI run,
- verify the CI-generated build provenance attestations before publish,
- re-run artifact content policy validation before publish,
- publish only after successful provenance verification.

Why this matters:

- establishes cryptographic provenance for released artifacts,
- gives maintainers and consumers a verifiable trust signal,
- aligns release validation with supply-chain security best practices.

## Packaging content policy

Release artifacts must only contain runtime content required for users.

Forbidden repository paths in wheel and sdist artifacts:

- `scripts/`
- `tests/`
- `docs/`
- `tmp/`
- `.github/`
- `.vscode/`

Enforcement:

- CI and publish checks run `cargo dev release verify-artifacts --dist-dir dist --profile <expected-profile>` to validate the expected artifact topology and archive contents together

Why this matters:

- keeps installed artifacts minimal and predictable,
- reduces accidental leakage of internal automation, editor metadata, or repository-only files,
- tightens release hygiene and consumer trust.

### References

- Release workflow: [publish workflow](https://github.com/stelewis/tq/blob/main/.github/workflows/publish.yml)
- Verification guide: [attestation verification](../attestation.md)

## Security disclosure policy

Policy file: [SECURITY.md](https://github.com/stelewis/tq/blob/main/SECURITY.md)

Potential vulnerabilities must be reported privately using GitHub private vulnerability reporting.

## Dependency trust posture

Dependency admission is treated as a supply-chain security decision, not a convenience decision.

Contributors must prefer mainstream, widely adopted, actively maintained packages with clear ownership and strong engineering discipline. New, obscure, weakly maintained, or otherwise low-trust packages require a documented exception and should normally be rejected.

Policy files: [Security standards](./security.md), [Supply-chain security standards](./supply-chain-security.md)
