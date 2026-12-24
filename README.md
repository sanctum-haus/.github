# Shared files of the sanctum-haus organisation

This repository holds what all repositories of [sanctum-haus](https://github.com/sanctum-haus) share. GitHub shows these files in each repository that has no version of its own.

| File | What it does |
|---|---|
| [`profile/README.md`](profile/README.md) | The front page of the organisation |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to send a change |
| [`SECURITY.md`](SECURITY.md) | How to report a security problem in private |
| [`SUPPORT.md`](SUPPORT.md) | Where to get help |
| [`GOVERNANCE.md`](GOVERNANCE.md) | Who decides, and how |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | How we treat each other |
| [`.github/`](.github) | Forms for issues and pull requests |
| [`scripts/public-leak-guard.py`](scripts/public-leak-guard.py) | The check that stops private addresses and names before they become public |

## Use the leak guard in your repository

```yaml
jobs:
  guard:
    uses: sanctum-haus/.github/.github/workflows/pii-and-secret-guard.yml@main
```

It runs [gitleaks](https://github.com/gitleaks/gitleaks) on the history and on the files, and then our own check for network addresses, phone numbers, databases, and home folders.
