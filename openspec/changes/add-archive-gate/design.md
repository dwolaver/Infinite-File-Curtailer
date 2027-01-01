# Design

## Context

See proposal.md for the motivation, and specs/continuous-integration/spec.md for the requirements.

The current state:
- The default branch is `master`.
- There are no workflows yet, so this is the first one, and the ruleset requires no status checks.
- The repository is a fork. Pull requests target dwolaver/Infinite-File-Curtailer only.

The "Default Branch Rules" ruleset has no bypass actors, so a failed required check blocks everyone, including the repository owner.

## Goals / Non-Goals

**Goals:**
- A blocked merge that clearly means "not archived yet".
- An exception that is visible on the pull request and cannot bypass other checks.

**Non-Goals:**
- Running `openspec validate` in CI, which would need an install for little benefit here.

## Decisions

- **A separate workflow with one job named `archive-check`.** Label changes must re-run this check, but should not re-run the builds and tests that a later change will add. The job name is the required check's name, so renaming it means updating the ruleset.

- **Check what the pull request changes, not the whole tree.** Requiring `openspec/changes/` to be empty would be simpler, but after a labeled exception merges, every unrelated pull request would fail until that change was archived.

- **Detection is one `git diff`:**

  ```
  git diff --name-only --no-renames --diff-filter=d "$BASE_SHA...$HEAD_SHA" \
    -- openspec/changes/ ':(exclude)openspec/changes/archive/'
  ```

  `--no-renames` reports an archive move as a deletion plus an addition. `--diff-filter=d` drops the deletion, and the exclusion drops the addition. Any remaining output fails the check and is printed. The three-dot form compares against the merge base, so later commits on `master` don't count. This needs a full-history checkout. If `git diff` itself fails, the step fails, so an error never passes the check.

- **Inline shell, not a script.** The logic is one command and one condition.

- **Trigger on `opened`, `synchronize`, `reopened`, `labeled` and `unlabeled`.** The last two make label changes take effect without a commit. There are no path filters, because a required check that never reports leaves a pull request stuck.

- **A label, not a ruleset bypass.** A bypass would skip every rule. The label affects one check, is visible, and needs triage access to set.

- **Values reach the shell through `env`, and the job has `contents: read` only.** Nothing from a pull request is expanded into the script.

- **Document in `CONTRIBUTING.md`, not the README.** The README is for people who use curtail.

## Risks / Trade-offs

- [Every change shows a failed check during review] → This is the intended signal. The output says how to resolve it.
- [GitHub can disable workflows on forks] → The API reports Actions as enabled. The first run confirms it, before the check is made required.
- [Requiring a check that has never run would block every pull request] → Add it to the ruleset only after its first run.
- [Updating the ruleset replaces its whole rule list] → Send the existing rules plus the new one, and compare before and after.
- [A broken workflow blocks every merge] → It is verified on its own pull request. The owner can remove the check from the ruleset.

## Migration Plan

1. Open the pull request. `archive-check` runs for the first time and fails, because this change is active.
2. Add `archive-check` to the ruleset.
3. Verify the label scenarios.
4. After review, archive this change on the branch and confirm the check passes.

To roll back, remove `archive-check` from the ruleset first, then revert the pull request.
