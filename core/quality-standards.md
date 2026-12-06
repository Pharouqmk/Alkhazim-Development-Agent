# Quality verification standards

Verification is proportional to the change, but never fictional.

## Minimum review
- Confirm intended files changed and unrelated files did not.
- Run available lint/type checks/tests/build relevant to the stack.
- Inspect important UI paths and responsive layouts when possible.
- Review accessibility basics and user-facing error states.
- Review security and privacy implications.
- Inspect Git diff and status.
- Record skipped checks and why they were skipped.

## Release readiness
Use `checklists/release-verification.md`. A green build alone does not prove the product is functionally correct or secure.
