# Contribute to Sanctum

Thank you for your time. Code, documentation, tests, and good bug reports all help.

## Find something to do

- **A bug or an idea:** search the issues first, then open a new one.
- **A first change:** look for the label [`good first issue`](https://github.com/search?q=org%3Asanctum-haus+label%3A%22good+first+issue%22+state%3Aopen&type=issues).
- **A large change:** open an issue before you write code. We do not want to waste your evening.

## Send a change

1. Fork the repository, and make a branch from `main`.
2. Make 1 change. A second topic is a second pull request.
3. Add a test. A repaired bug gets a test that failed before.
4. Run the checks of the repository. Its README names the command.
5. Open the pull request, and say how we can check it.

GitHub runs the same checks again, and a maintainer reads your change. We are a small team. If you hear nothing for a week, write a comment: we forgot you, and we are sorry.

| Repository | Set it up | Check it |
|---|---|---|
| `sanctum-cli` | `make venv && make install` | `make check` |
| `sanctum-screen-time` | `pip install -e . -r requirements-dev.txt` | `make test` |
| `sanctum-docs`, `sanctum-haus` | `pnpm install` | `pnpm build` |
| `homebrew-sanctum` | `brew tap sanctum-haus/sanctum` | `brew audit --strict sanctum-haus/sanctum/sanctum-cli` |

## Write it so that everybody understands it

- **Commits:** 1 line that says what is different now, such as `fix(backup): the daily job waits for the network`. Then the reason.
- **Text:** short sentences and plain words. Many of our readers have dyslexia, or read English as a second language.

## Nothing private, ever

This is the 1 rule without exceptions. A change must not hold:

- a password, a token, a key, or a `.env` file
- a real address of a device or a network: use `02:00:00:00:00:01` and `192.0.2.1`
- a real name, a phone number, or a home folder such as `/Users/somebody`

A check in each repository looks for them. If something slips through, tell us at security@sanctum.run. We help you to clean it up, and nobody gets blamed.

## License

You keep the copyright of your work. With a pull request you agree that it gets the license of the repository, which is in its `LICENSE` file.
