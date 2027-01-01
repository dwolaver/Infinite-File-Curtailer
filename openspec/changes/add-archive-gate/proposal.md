# Proposal

## Why

Changes to this project are proposed, reviewed, archived on their branch and then merged, so that the code, spec and archive land as one commit. Nothing enforces that order: a pull request with an unarchived change can be merged by accident. A required check makes the order something the repository holds to, not something to remember.

## What Changes

- Add a check, `archive-check`, that runs on pull requests targeting `master`. It fails when a pull request adds or modifies files in an active change under `openspec/changes/`.
- Add a `merge-before-archive` label for changes with work that can only happen after merge. The label passes this check only.
- Require `archive-check` in the repository's "Default Branch Rules" ruleset, after its first run.
- Add a `tasks` rule to `openspec/config.yaml` that describes the review, archive and merge order, so that every future task list includes it.
- Document the workflow, the check and the label in `CONTRIBUTING.md`.

Out of scope:
- Building or testing the C code in CI, which a later change covers.
- Checking that a change's tasks are complete or its specs are valid.
- The existing contributor agreement text in `CONTRIBUTING.md`.

## Capabilities

### New Capabilities
- `continuous-integration`: The automated checks that run on pull requests, and which of them must pass before a merge.

### Modified Capabilities

None.

## Impact

- New: `.github/workflows/archive-check.yml`, the repository's first workflow.
- Updated: `openspec/config.yaml` and `CONTRIBUTING.md`.
- Repository settings: a new label, and the first required status check in the ruleset.
- Every pull request with a change shows a failing `archive-check` until the change is archived. This is expected during review.
- No source code, build files or program behavior change.
