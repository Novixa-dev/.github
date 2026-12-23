# Contributing to Novixa repositories

A repository's own `CONTRIBUTING.md`, `README.md` or `AGENTS.md` takes priority over this page.

## Before you start

- For a bug or a small fix, open an issue or go straight to a pull request.
- For a new feature or a change in behaviour, open an issue first so we can agree on the scope.
- For a security problem, follow the [security policy](SECURITY.md) and don't open a public issue.

## Making a change

1. Create a branch from the default branch. Use a short name with a type, such as `feat/arabic-search` or `fix/receipt-rtl`.
2. Keep the change to one purpose.
3. Write commit messages in the [Conventional Commits](https://www.conventionalcommits.org) style: `feat:`, `fix:`, `docs:`, `refactor:`, `test:` or `chore:`.
4. Run the checks listed in the repository's README.
5. Open a pull request and fill in the template.

## What we look for in review

- User-facing text exists in both Arabic and English where the product supports both.
- Layout works right to left and left to right, on a phone and on a desktop.
- New behaviour has a test, or the pull request says why it doesn't.
- No passwords, keys, `.env` files, client documents or personal data are in the commit.

## Licensing

Being public doesn't make a repository open source. The `LICENSE` file in each repository sets the terms. Where there is no `LICENSE` file, no permission to reuse the code is granted, so [ask us](mailto:info@novixa.dev) first.
