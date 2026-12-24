# Security

We want to hear about a weakness before somebody uses it. That includes private data that we published by accident.

## Report it in private

1. **On GitHub (best):** open the repository, then **Security**, then **Report a vulnerability**. Only the maintainers see it.
2. **By email:** security@sanctum.run

Please do not open a public issue.

Tell us the repository, the version (`sanctum --version`) or the commit, your macOS version, the steps, and what an attacker gets. A rough report today is better than a perfect one next month.

## What happens then

We are a small team. These are our goals, not a contract:

| Goal | What we do |
|---|---|
| 3 working days | A person answers you |
| 7 working days | We tell you if we can repeat it, and how bad it is |
| 90 days | We publish a repair and an advisory. Faster when somebody uses the weakness already |

If we miss one, write again. You are not a bother.

We name you in the advisory, if you want that. We have no money for rewards yet.

## Which versions get repairs

The newest release of each program. The beta moves fast, and we do not repair older versions.

## You act in good faith, and so do we

We take no legal steps against you when you test on your own devices and accounts, do not touch the data of other people, and give us time to repair before you publish.

## Check what you install

- **The command line:** `gh attestation verify FILE --repo sanctum-haus/sanctum-cli` proves that GitHub Actions built the file from this source. Each release also has a [Sigstore](https://www.sigstore.dev) signature.
- **The engine:** we sign each program with our Apple Developer ID, and Apple's notary service accepted them. `sanctum` checks the signature and the checksum before it installs.
- **Homebrew:** the formula names the SHA-256 of each file.
