# Tasks

## 1. License practice

- [x] 1.1 Update `CONTRIBUTING.md`: add the change notice, replace the upstream contributor agreement section with the license's contribution terms, and add a License section covering what to keep, the notice text, its placement and the command that lists modified original files; verify the documented command runs as written
- [x] 1.2 Add two `tasks` rules to `openspec/config.yaml`, one for change notices and one for keeping original notices; verify `openspec instructions tasks` returns them and the existing rules

## 2. Contacts and links

- [x] 2.1 Turn on issues for dwolaver/Infinite-File-Curtailer; verify `gh repo view` reports them enabled and the issues page loads
- [x] 2.2 Set the issues page as the bug report address in `src/crtl_main.c` and `configure.ac`, with change notices; verify `curtail --help` ends with it, and that the documented build succeeds in a clean container
- [x] 2.3 Link to `ROADMAP.md` from `README.md` and `CONTRIBUTING.md`, with a change notice in `README.md`; verify both links resolve on the branch

## 3. Roadmap and compliance check

- [x] 3.1 Update `ROADMAP.md`: set `establish-license-compliance` to Done, and add to `migrate-to-cmake` that installing includes `LICENSE` and `NOTICE`; verify no other entry changes
- [x] 3.2 Check license compliance against `1d7b1b9`; verify every modified original file has exactly one change notice, `LICENSE` and `NOTICE` are unchanged, and every original copyright header is unchanged
- [x] 3.3 Open a pull request against `master` on dwolaver/Infinite-File-Curtailer; verify `archive-check` runs and fails only because this change is still active

## Workflow follow-up

- The repository owner reviews the pull request. Any changes are made before archive, in the active change.
- Archive the change on this branch as the last step, which should turn `archive-check` green.
- The repository owner squash merges once the required checks pass, so that the code, specs and archive land as one commit on `master`.
