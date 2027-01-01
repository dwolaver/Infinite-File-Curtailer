# Tasks

## 1. Label and workflow

- [x] 1.1 Create the `merge-before-archive` label on dwolaver/Infinite-File-Curtailer, with a description of when to use it; verify `gh label list` shows it
- [x] 1.2 Add `.github/workflows/archive-check.yml` as described in design.md, with output that names the unarchived files and says how to resolve them; verify it parses as YAML, and that its script, run locally in a scratch clone, gives the specified result for an active change, an archived change, an archive-only move, no OpenSpec change, an untouched active change on `master`, and the label

## 2. Rule and documentation

- [x] 2.1 Add a `tasks` rule to `openspec/config.yaml` giving the normal order (review, archive on the branch, squash merge) and the label as the exception; verify `openspec instructions tasks` returns the rule
- [x] 2.2 Describe the OpenSpec workflow, the check and the label in `CONTRIBUTING.md`; verify the names match the workflow file and the label

## 3. Pull request verification

- [ ] 3.1 Open a pull request against `master` on dwolaver/Infinite-File-Curtailer; verify `archive-check` runs and fails, naming this change's files
- [ ] 3.2 Add `archive-check` to the required status checks in the "Default Branch Rules" ruleset; verify the existing rules are unchanged, `gh api repos/dwolaver/Infinite-File-Curtailer/rules/branches/master` lists the check, and the pull request's merge state is `BLOCKED`
- [ ] 3.3 Add the label to the pull request; verify `archive-check` re-runs without a new commit and passes
- [ ] 3.4 Remove the label; verify `archive-check` re-runs and fails, and the merge state returns to `BLOCKED`

## Workflow follow-up

- The repository owner reviews the pull request. Any changes are made before archive, in the active change.
- Archive the change on this branch as the last step, which should turn `archive-check` green.
- The repository owner squash merges once `archive-check` passes, so that the code, spec and archive land as one commit on `master`.
