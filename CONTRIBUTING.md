# Contributing

Thanks for considering a contribution. This guide describes a lightweight workflow that keeps changes focused, reviewable, and easy to maintain.

## Before you start

1. Read the project README and any relevant documentation.
2. Check existing issues and pull requests so work is not duplicated.
3. For a substantial change, open an issue first to discuss the proposed approach.
4. Keep credentials, tokens, private keys, and personal data out of commits. Use environment variables for local secrets and provide a safe example configuration when needed.

## Make a change

1. Fork the repository or create a feature branch from the default branch.
2. Use a descriptive branch name, such as `docs/update-install-guide` or `fix/config-validation`.
3. Keep each change focused on one concern.
4. Follow the style and conventions already used in the project.
5. Add or update tests when behavior changes. Update documentation when setup, behavior, or public interfaces change.
6. Run the relevant tests, linters, and formatters before opening a pull request.

## Commit messages

Prefer short, imperative messages that explain the outcome, for example:

- `docs: clarify local setup`
- `fix: handle empty configuration`
- `test: cover invalid input`

Avoid bundling unrelated changes into one commit.

## Open a pull request

1. Push your branch and open a pull request against the default branch.
2. Explain the problem and why the change is useful.
3. Summarize the implementation and mention any trade-offs.
4. Include the commands used to test the change and their results.
5. Link related issues and add screenshots only when they help explain a user-facing change.
6. Respond to review feedback with follow-up commits and keep the discussion focused on the code.

## Review expectations

Contributions should be correct, understandable, maintainable, and appropriately tested. Reviewers may ask for changes when behavior is unclear, tests are missing, or the scope is too broad. Be respectful and explain disagreements with technical reasoning.

## Scope and safety

Do not submit unrelated formatting churn, generated build output, dependency caches, or secrets. Avoid introducing new dependencies unless they provide clear value. Never include real credentials in examples or test fixtures.

Thanks for helping improve the project.
