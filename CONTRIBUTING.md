# Contributing to Sanctum Haus

Contributions are welcome across code, documentation, tests, and bug reports.

## Before you open a pull request

1. **Follow the No-Leak Rule:** Never commit real MAC addresses (use `FA:CE:DE:CA:CA:XX` or `02:00:00:XX:XX:XX`), real Tailscale domains or RFC 6598 CGNAT IPs, real local usernames (`/Users/<name>`), phone numbers outside `+1555555XXXX`, SQLite databases (`*.db`), `.env` files, or credentials.
2. **Run the repository test suite:** Every pull request must pass unit tests and the CI security and PII firewall cleanly.
3. **Keep changes scoped:** One clear problem per pull request with reproducible test coverage.

## Licensing

Core Sanctum software repositories use `FSL-1.1-Apache-2.0` (`FSL-1.1-ALv2`). Documentation and tap repositories state their license in their root `LICENSE` file. By submitting a pull request, you agree your contribution is licensed under the repository's existing license.
