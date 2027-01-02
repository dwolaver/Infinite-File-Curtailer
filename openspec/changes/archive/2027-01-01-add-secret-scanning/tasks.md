# Tasks

## 1. Required check

- [x] 1.1 Add `.github/workflows/secret-scan.yml` as described in design.md; verify it parses as YAML, and that its scripts, run locally in a scratch clone with a generated fake token, give the specified result for no secret, an added secret, an added and removed secret, a secret in a merge commit, a secret on an unrelated branch, a shallow checkout, each documented way of allowing a false positive before and after a squash merge, and a wrong hash, without printing the token

## 2. Local hook

- [x] 2.1 Add `.pre-commit-config.yaml` with the pinned Gitleaks hook; verify in a scratch clone that it stops a commit with a fake token, redacts it, and allows a clean commit
- [x] 2.2 Document the check, the hook and how to handle a finding in `CONTRIBUTING.md`; verify the documented install commands work as written in a scratch clone

## 3. Change workflow

- [x] 3.1 Update the change workflow in `CONTRIBUTING.md` and the first `tasks` rule in `openspec/config.yaml`, so that a pull request is opened with the proposal alone and the implementation is pushed to it after approval; verify the two describe the same steps, and that `openspec instructions tasks` returns the updated rule

## 4. Pull request and ruleset

- [x] 4.1 Update `ROADMAP.md`: set `add-secret-scanning` to Done, and correct its entry to include the local hook; verify no other entry changes
- [x] 4.2 Check license compliance: each original file this change modifies has exactly one change notice, in the form the License section of `CONTRIBUTING.md` gives, and `LICENSE`, `NOTICE` and every original copyright header are unchanged; verify with the command in that section
- [x] 4.3 Push the implementation to the pull request that holds this proposal, and update its description; verify `secret-scan` runs and passes, and that `archive-check` fails only because this change is still active
- [x] 4.4 Add `secret-scan` to the required status checks in the "Default Branch Rules" ruleset; verify `gh api repos/dwolaver/Infinite-File-Curtailer/rules/branches/master` lists both checks and that the other rules are unchanged

## Workflow follow-up

- The pull request was opened with the proposal alone, and the implementation was pushed to it after the repository owner approved the proposal.
- The repository owner reviews the implementation on the same pull request. Any changes are made before archive, in the active change.
- Archive the change on this branch as the last step, which should turn `archive-check` green.
- The repository owner squash merges once the required checks pass, so that the code, spec and archive land as one commit on `master`.
