# Security Policy

Every repository in Le Sanctum (`sanctum-haus`) treats both software vulnerabilities and accidental leaks of private network or personal data as security incidents.

## Reporting a vulnerability

Do not open a public GitHub issue for security reports.

1. **GitHub Security Advisories (preferred):** Open a private advisory under the affected repository's **Security > Advisories** tab.
2. **Email:** Send details to `security@sanctum.run`.

Include the repository name, version or commit SHA, macOS version (if applicable), reproduction steps, and security impact.

## Response timeline

- **Acknowledgement:** Within 3 business days.
- **Triage and assessment:** Within 7 business days.
- **Fix and disclosure:** Coordinated fix and advisory within 90 days, faster for actively exploited issues or live data exposures.

## Supply-chain posture

- Official `sanctum-cli` releases include GitHub artifact attestations (`gh attestation verify`).
- Official Homebrew formulas verify pinned SHA-256 digests and Apple Silicon bottles.
- Every public repository runs automated secret and structural PII checks in CI.
