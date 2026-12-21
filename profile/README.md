<p align="center">
  <a href="https://sanctum.haus">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sanctum-haus/.github/main/assets/le-sanctum-banner-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sanctum-haus/.github/main/assets/le-sanctum-banner-light.png">
      <img alt="Le Sanctum: Private Apple Silicon AI OS. Proved in Lean 4. Post-Quantum Across the Board. Conçu au Québec." src="https://raw.githubusercontent.com/sanctum-haus/.github/main/assets/le-sanctum-banner-dark.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Your haus. Your data. Your rules.</strong><br>
  Built in Québec · Runs in your haus · <a href="https://sanctum.haus">sanctum.haus</a> · <a href="https://sanctum.run">sanctum.run</a>
</p>

---

**Le Sanctum** is a local-first Apple Silicon AI operating system, home-governance suite, and family screen-time platform built in Montréal, Québec. Every safety boundary runs on hardware you own with zero cloud dependency.

## Install

```bash
curl -fsSL https://sanctum.run/install.sh | bash
```

Or install the signed CLI directly via Homebrew:

```bash
brew install sanctum-haus/sanctum/sanctum-cli
```

## Architecture at a glance

- **Math as law:** 66 Lean 4 constitutional theorems verify safety invariants before runtime execution.
- **Notarized Apple Silicon core:** 31 signed Rust daemons operate behind Two-Door macOS TCC isolation with zero raw UI scripting.
- **Post-quantum transport:** Every internal link uses ML-KEM-768 hybrid TLS 1.3 and post-quantum WireGuard with classical fallback disabled.

## Repositories

| # | Repository | Purpose | License |
|---:|---|---|---|
| 1 | [sanctum-cli](https://github.com/sanctum-haus/sanctum-cli) | Unified CLI (`sanctum`) for local MLX and subscription routing, honest health checks, encrypted backups, and screen-time control. | FSL-1.1-ALv2 |
| 2 | [sanctum-screen-time](https://github.com/sanctum-haus/sanctum-screen-time) | Local-first family screen-time enforcement across network bridges, Apple Screen Time, PlayStation, Nintendo, and Xbox. | FSL-1.1-ALv2 |
| 3 | [sanctum-docs](https://github.com/sanctum-haus/sanctum-docs) | Architecture, runbooks, parents guide, and operations field notes published at [https://sanctum.run](https://sanctum.run). | Dual (CC-BY-4.0 / Apache-2.0) |
| 4 | [sanctum-haus](https://github.com/sanctum-haus/sanctum-haus) | Product site published at [https://sanctum.haus](https://sanctum.haus). | FSL-1.1-ALv2 |
| 5 | [homebrew-sanctum](https://github.com/sanctum-haus/homebrew-sanctum) | Official Homebrew tap and Apple Silicon bottles (`brew tap sanctum-haus/sanctum`). | Apache-2.0 |

## Security and licensing

- **Source-available with open future:** Core Le Sanctum software ships under the Functional Source License 1.1 with Apache 2.0 Future Grant (`FSL-1.1-ALv2`), converting each release to Apache 2.0 after two years.
- **Verified provenance:** Official `sanctum-cli` releases ship with keyless Sigstore OIDC and SLSA v1 GitHub artifact attestations (`gh attestation verify`).
- **No-Leak discipline:** Every public repository enforces secret scanning, push protection, and automated structural PII checks in CI.
- **Report a vulnerability:** Open a private GitHub Security Advisory on the affected repository or email `security@sanctum.run`.
