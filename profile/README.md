# Sanctum Haus

Your haus, your hardware, your AI.

Sanctum is a local-first Apple Silicon AI, home-governance, and family screen-time platform built around verified safety invariants, post-quantum transport, and zero cloud dependency.

## Install

```bash
curl -fsSL https://sanctum.run/install.sh | bash
```

Or install the CLI directly via Homebrew:

```bash
brew install sanctum-haus/sanctum/sanctum-cli
```

## Flagship repositories

| # | Repository | Purpose | License |
|---:|---|---|---|
| 1 | [sanctum-cli](https://github.com/sanctum-haus/sanctum-cli) | Unified terminal binary (`sanctum`): local MLX + subscription router, health doctor, backups, and screen-time CLI. | FSL-1.1-ALv2 |
| 2 | [sanctum-screen-time](https://github.com/sanctum-haus/sanctum-screen-time) | Local-first family screen-time enforcement across network bridges, Apple Screen Time, PlayStation, Nintendo, and Xbox. | FSL-1.1-ALv2 |
| 3 | [sanctum-docs](https://github.com/sanctum-haus/sanctum-docs) | Architecture, runbooks, parents guide, and operations field notes published at [https://sanctum.run](https://sanctum.run). | Dual (CC-BY-4.0 / Apache-2.0) |
| 4 | [sanctum-haus](https://github.com/sanctum-haus/sanctum-haus) | Product site published at [https://sanctum.haus](https://sanctum.haus). | FSL-1.1-ALv2 |
| 5 | [homebrew-sanctum](https://github.com/sanctum-haus/homebrew-sanctum) | Official Homebrew tap and Apple Silicon bottles (`brew tap sanctum-haus/sanctum`). | Apache-2.0 |

## Security and licensing

- **Source-available with open future:** Core Sanctum software ships under the Functional Source License 1.1 with Apache 2.0 Future Grant (`FSL-1.1-ALv2`), converting each release to Apache 2.0 after two years.
- **No-Leak discipline:** Every public repository enforces automated secret scanning, push protection, and structural PII guards in CI.
- **Report a vulnerability:** Use GitHub Security Advisories on the affected repository or email `security@sanctum.run`.
