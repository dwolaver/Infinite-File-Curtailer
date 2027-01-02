# Tasks

## 1. Move the source

- [x] 1.1 Move the source files with `git mv` to the layout in proposal.md, and update `src/CMakeLists.txt` as described in design.md; verify that the build passes on Ubuntu 22.04 and 24.04 with warnings as errors
- [x] 1.2 Compare the build with one from `master` on both systems; verify that the list of installed files and the header are the same, and that the program, the shared library and the objects in the static library are identical once debug information and the build ID are removed
- [x] 1.3 Update the program's path in `README.md`, and describe the layout in `CONTRIBUTING.md`; verify that the program is at the documented path after the documented commands, that the description matches the tree, and that no reference to an old path remains outside `openspec/`

## 2. Pull request

- [x] 2.1 Update `ROADMAP.md`: set `adopt-standard-layout` to Done and remove tests from its entry, and add creating `tests/` to `add-test-suite`; verify that no other entry changes
- [x] 2.2 Check license compliance: each original file this change modifies has exactly one change notice, in the form the License section of `CONTRIBUTING.md` gives, and `LICENSE`, `NOTICE` and every original copyright header are unchanged, including in the moved files; verify with the command in that section, and that `git diff -M master` reports all six moves as `R100`
- [x] 2.3 Push the implementation to the pull request that holds this proposal, and update its description with the comparison from 1.2; verify that `build` and `secret-scan` pass, and that `archive-check` fails only because this change is still active

## Workflow follow-up

- The pull request is opened with the proposal alone. The implementation is pushed to it after the repository owner approves the proposal.
- The repository owner reviews the implementation on the same pull request. Any changes are made before archive, in the active change.
- Archive the change on this branch as the last step, which should turn `archive-check` green.
- The repository owner squash merges once the required checks pass, so that the code and archive land as one commit on `master`.
