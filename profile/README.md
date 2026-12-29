<p align="center">
  <a href="https://sanctum.haus">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sanctum-haus/.github/main/assets/le-sanctum-banner-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sanctum-haus/.github/main/assets/le-sanctum-banner-light.png">
      <img alt="Le Sanctum. A private AI council on a Mac that you own." src="https://raw.githubusercontent.com/sanctum-haus/.github/main/assets/le-sanctum-banner-dark.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://sanctum.haus">Website</a> ·
  <a href="https://sanctum.run">Documentation</a> ·
  <a href="https://github.com/sanctum-haus/sanctum-cli/releases/latest">Latest release</a> ·
  <a href="https://github.com/sanctum-haus/.github/blob/main/CONTRIBUTING.md">Contribute</a>
</p>

Sanctum is an AI council that runs on a Mac that you own. You ask a question. 7 advisors answer, and 1 of them sums up. The model runs on your Mac: your questions stay there, and a question costs $0.

Sanctum is in public beta, and it is free.

## Start

```bash
curl -fsSL https://sanctum.run/install.sh | bash
sanctum haus install
sanctum council "What should I back up first?"
```

You need a Mac with Apple Silicon, macOS 15 or newer, and 16 GB of memory. [Read the script first](https://sanctum.run/install.sh), or [install it step by step](https://sanctum.run/getting-started/installation/).

## Repositories

| Repository | What it is | License |
|---|---|---|
| [sanctum-cli](https://github.com/sanctum-haus/sanctum-cli) | The command line: the council, health checks, and encrypted backups | FSL-1.1-ALv2 |
| [homebrew-sanctum](https://github.com/sanctum-haus/homebrew-sanctum) | The Homebrew tap: the recipe, and ready-made files for Apple Silicon | Apache-2.0 |
| [sanctum-screen-time](https://github.com/sanctum-haus/sanctum-screen-time) | Screen-time rules for a family, on your own network | FSL-1.1-ALv2 |
| [sanctum-hands](https://github.com/sanctum-haus/sanctum-hands) | Lets an agent use 1 Mac app, for 1 to 3 minutes, after your Touch ID | FSL-1.1-ALv2 |
| [docs](https://github.com/sanctum-haus/docs) | The documentation at [sanctum.run](https://sanctum.run) | CC-BY-4.0, MIT |
| [sanctum-haus](https://github.com/sanctum-haus/sanctum-haus) | The website at [sanctum.haus](https://sanctum.haus) | FSL-1.1-ALv2 |

## Do not trust us. Check.

- **Built in public.** GitHub Actions builds each release of the command line and signs it. `gh attestation verify FILE --repo sanctum-haus/sanctum-cli` tells you if your copy is the real one.
- **Accepted by Apple.** We sign each program of the engine, and Apple's notary service accepted them. `sanctum` checks our signature before it installs. The source of the engine is not public yet.
- **Fair Source.** You can read, run, and change the code in these repositories. You may not sell it as a competing product. Each version becomes Apache 2.0 after 2 years. Read more at [fsl.software](https://fsl.software).
- **A private door for security reports.** Our [security policy](https://github.com/sanctum-haus/.github/blob/main/SECURITY.md) names it, and our answer times.

<p align="center">Built in Québec. Runs in your haus.</p>
