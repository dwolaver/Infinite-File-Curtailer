# Design

## Context

See proposal.md for the motivation, and specs/secret-scanning/spec.md for the requirements.

Every decision marked "tested" was tried with Gitleaks 8.30.1 in a scratch clone, with a generated fake token that was never pushed.

## Goals / Non-Goals

**Goals:**
- The same tool and version in the check and the hook.

**Non-Goals:**
- Replacing GitHub's push protection, which stays on as another layer.

## Decisions

- **Scan `HEAD` with merge commits expanded** (tested):

  ```
  gitleaks git --redact --verbose --no-banner --log-opts="-m HEAD" .
  ```

  On a pull request, `HEAD` is the merge of the pull request and `master`.
  - Gitleaks scans every fetched branch by default. A secret on one branch would then fail every pull request.
  - Without `-m`, git shows no changes for merge commits, so a secret added in one is missed.
  - Scanning only the final files would miss a secret that was added and then removed, which is still public.

- **Scan the full history, not only the new commits.** It takes under a second for this repository, and new Gitleaks versions bring new rules that are worth applying to old commits.

- **Download the release and check it against a SHA-256 pinned in the workflow.** The official action was the alternative, but it adds a third-party layer with its own license terms around one command. A hash in the repository also means a replaced release file fails the check. A failed download or hash fails the job, so an error never passes. The program is stored outside the checkout.

- **A separate workflow with one job named `secret-scan`,** with `contents: read` only. The ruleset requires it by name.

- **The hook uses the pre-commit framework and Gitleaks' own hook definition** (tested). It installs without Go or Gitleaks on the machine; the first run takes some seconds to build and uses a few hundred MB of cache. A hand-written git hook was the alternative, but each contributor would have to install Gitleaks and copy the file.

- **The hook is pinned to the commit of the 8.30.1 tag,** because a tag can be moved. The workflow and the hook each name the version, with a comment pointing to the other.

- **What to do about a finding is documented.** A real secret must be revoked first, because removing it doesn't undo the exposure. It is then removed from the branch's history, since the check covers every commit. A false positive gets a `gitleaks:allow` comment on its line, which reviewers can see.

- **The failing case is tested locally, not on the pull request.** The workflow's own script is run in a scratch clone. Pushing even a fake token would put it in public history.

- **One pull request holds the proposal and then its implementation.** Two pull requests per change would merge a proposal before its change is done, which `archive-check` exists to prevent. With one, the check keeps it from merging until the change is implemented and archived.

## Risks / Trade-offs

- [A new Gitleaks version flags something in old history and blocks every pull request] → Versions are pinned, so this can only happen in the pull request that updates Gitleaks.
- [The download is unavailable and blocks merging] → Re-run the job.
- [A pull request can add an exception for its own secret] → The exception is visible in review.
- [The two pinned versions drift apart] → The comments point to each other, and both are changed rarely.

## Migration Plan

1. Push the implementation to the pull request that holds this proposal, which runs `secret-scan` for the first time.
2. Add `secret-scan` to the ruleset, keeping `archive-check` and every other rule.

To roll back, remove `secret-scan` from the ruleset first, then revert the pull request.
