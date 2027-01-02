# Design

## Context

See proposal.md for the motivation, and specs/ for the requirements.

"Original" means a file as it was at commit `1d7b1b9`, the last commit before this repository's own changes. That commit is an ancestor of `master`, so the original files that were modified, moved or removed can be listed at any time:

```
git diff -M --name-status --diff-filter=MRD 1d7b1b9
```

Deletions are included because git reports a file that was moved and heavily changed as a deletion and an addition. Each `D` entry has to be checked by hand for content that now lives elsewhere. Lowering git's similarity threshold instead would only move the point where it misses files.

Before this change, that lists only `CONTRIBUTING.md`. This change adds `README.md`, `configure.ac` and `src/crtl_main.c`. GitHub issues are currently turned off for the repository.

## Goals / Non-Goals

**Goals:**
- A notice that is easy to add, easy to search for, and never needs updating.

**Non-Goals:**
- An automated check for the notice. Few original files remain to be modified, and each change already verifies it. It can be added if one is ever missed.
- Notices in files added since `1d7b1b9`. They aren't modified originals.

## Decisions

- **The notice text is the same everywhere:** `Modified by dwolaver. See the git history for changes.` It has no date, because the git history has exact ones and a year would go out of date. One fixed phrase makes `grep "Modified by dwolaver"` a complete check.

- **Placement depends on the file type:**

  | File | Form |
  |---|---|
  | C source and headers | A separate `/* ... */` comment directly after the copyright header |
  | Build files | A `#` comment directly after the copyright header |
  | Markdown | An italic line directly under the title |

  The notice stays outside the copyright header, so that the header is untouched. In Markdown it is visible text and not an HTML comment, because the license asks for it to be prominent.

- **The issues page is the bug report address.** It is public, needs no personal email address, and keeps reports with the code. The alternative was an email address. `argp` and `AC_INIT` both accept a URL. This means turning issues on first, so that the address works when it is published.

- **Contributions are accepted under the Apache License.** Section 5 of the license already says this for anything submitted without other terms, so no separate agreement is needed. The upstream agreement text is instructions, not a copyright or attribution notice, so section 4 doesn't require keeping it.

- **Two `tasks` rules, one for notices and one for attribution.** Every task list then contains a verifiable compliance step.

## Risks / Trade-offs

- [Issues opened by the public need attention] → Accepted. The setting can be turned off, but then the help text must change too.
- [A change forgets the notice] → The task rule requires the check, and the command above finds any omission later.
- [`configure.ac` is edited shortly before CMake replaces it] → It is a one-line fix, and the build stays correct until then.
