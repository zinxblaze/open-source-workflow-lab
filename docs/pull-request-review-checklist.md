# Pull Request Review Checklist

Use this checklist to make reviews consistent without turning them into a formality. Not every item applies to every change; explain exceptions where they matter.

## Author checklist

- [ ] The pull request has one clear purpose and a descriptive title.
- [ ] The description explains the problem, the approach, and relevant trade-offs.
- [ ] The diff contains no unrelated changes, generated artifacts, or accidental secrets.
- [ ] Tests cover the important behavior changed by this pull request.
- [ ] Relevant tests, linters, and formatters have been run, and the results are reported.
- [ ] Documentation and examples match the new behavior.
- [ ] Configuration changes include safe defaults and do not expose credentials.
- [ ] Breaking changes and migration steps are called out explicitly.

## Reviewer checklist

### Correctness

- [ ] The change addresses the stated problem.
- [ ] Edge cases and failure paths are considered.
- [ ] Error handling is useful and does not hide failures.

### Maintainability

- [ ] Names and structure make the implementation understandable.
- [ ] The change follows established project conventions.
- [ ] New dependencies are justified and actively maintained where practical.
- [ ] Comments explain non-obvious decisions rather than restating the code.

### Security and privacy

- [ ] No secrets, tokens, private data, or sensitive logs are introduced.
- [ ] Inputs are validated at appropriate trust boundaries.
- [ ] Permissions and access are no broader than necessary.

### Verification

- [ ] Automated checks pass, or failures are understood and documented.
- [ ] Tests exercise the changed behavior rather than only implementation details.
- [ ] User-facing changes have been checked in the relevant environment when practical.

## Before merging

- Resolve or explicitly document outstanding review comments.
- Confirm required checks and repository policies are satisfied.
- Ensure the pull request title and final commit history communicate the change clearly.
- Prefer the repository's normal merge strategy and preserve useful context.
- Delete the feature branch after merging when it is no longer needed.

A checklist supports judgment; it does not replace careful review or project-specific requirements.
