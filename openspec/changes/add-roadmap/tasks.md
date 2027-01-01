# Tasks

## 1. Roadmap

- [x] 1.1 Add `ROADMAP.md` with the text in design.md; verify it matches that text exactly, and that it lists twelve changes whose dependencies all point to earlier entries
- [x] 1.2 Add a `tasks` rule to `openspec/config.yaml` requiring a tracked task that updates the change's `ROADMAP.md` entry, or says that the change isn't on the roadmap; verify `openspec instructions tasks` returns the new rule and the existing ones
- [x] 1.3 Check license compliance; verify `git diff --name-status master` shows no modified or deleted original file
- [x] 1.4 Update this change's `ROADMAP.md` entry: none, because this change creates the roadmap and isn't on it; verify `ROADMAP.md` has no `add-roadmap` entry

## 2. Pull request

- [x] 2.1 Open a pull request against `master` on dwolaver/Infinite-File-Curtailer; verify `archive-check` runs and fails only because this change is still active, and that the tables display correctly on GitHub

## Workflow follow-up

- The repository owner reviews the pull request. Any changes are made before archive, in the active change.
- Archive the change on this branch as the last step, which should turn `archive-check` green.
- The repository owner squash merges once the required checks pass, so that the roadmap and archive land as one commit on `master`.
