# Tasks

Build and test in containers, and run the program on a filesystem that supports trimming, such as ext4.

## 1. CMake build

- [x] 1.1 Add `CMakeLists.txt` and `src/CMakeLists.txt` as described in design.md, with the original copyright header and the change notice; verify that they configure, build and install on Ubuntu 22.04 and 24.04 with warnings as errors
- [x] 1.2 Compare the result with the autotools build on both systems; verify that the installed files, soname, exported library functions and needed libraries differ only as listed in design.md, and keep the output for the pull request
- [x] 1.3 Check the library from both sides; verify that a small application builds and runs with the shared library using `-lcurtail` and the static library using `-lcurtail -pthread`, including on a system with glibc before 2.34, and that one built against the autotools library runs with the CMake library without being rebuilt
- [x] 1.4 Check the build options; verify that the default build uses `-O2 -g`, a debug build type and another prefix are respected, a warning doesn't fail a default build, a 32-bit build uses 64-bit file offsets, and a CMake version before 3.22 is refused with a message that states the required version

## 2. Remove autotools

- [x] 2.1 Delete `configure.ac`, `Makefile.am` and `src/Makefile.am`, and replace the autotools section of `.gitignore` with the CMake build directory, adding the change notice; verify that `git status` is clean after a build, and that no reference to autotools remains outside `openspec/` and the roadmap
- [x] 2.2 Update the build and install instructions in `README.md`, and give the link flags for the shared and static library in its library section; verify that the instructions and flags work exactly as written in a clean Ubuntu 22.04 container

## 3. Required check

- [x] 3.1 Add `.github/workflows/build.yml` as described in design.md; verify that it parses as YAML, and that its scripts, run locally in the same containers, pass on this branch and fail for a compile error, a compiler warning, a missing installed file and a program that doesn't limit the file size
- [x] 3.2 Verify that the script of the final `build` job passes only for `success`, and fails for `failure`, `cancelled` and `skipped`
- [x] 3.3 Describe the check in the change workflow section of `CONTRIBUTING.md`; verify that the description matches the workflow

## 4. Pull request and ruleset

- [x] 4.1 Update `ROADMAP.md`: set `migrate-to-cmake` to Done, add hiding the library's internal functions to `fix-library-lifecycle`, and add the `pkg-config` and CMake package files and a single version number to `add-release-procedure`; verify that no other entry changes
- [x] 4.2 Check license compliance: each original file this change modifies has exactly one change notice, in the form the License section of `CONTRIBUTING.md` gives; both CMake files have the original header and the notice; and `LICENSE`, `NOTICE` and every original copyright header that remains are unchanged; verify with the command in that section, including its `D` entries
- [x] 4.3 Verify that no C source or header file differs from `master`
- [ ] 4.4 Push the implementation to the pull request that holds this proposal, and update its description with the comparison from 1.2; verify that `build` and `secret-scan` pass, and that `archive-check` fails only because this change is still active
- [ ] 4.5 Add `build` to the required status checks in the "Default Branch Rules" ruleset; verify that `gh api repos/dwolaver/Infinite-File-Curtailer/rules/branches/master` lists all three checks and that the other rules are unchanged

## Workflow follow-up

- The pull request is opened with the proposal alone. The implementation is pushed to it after the repository owner approves the proposal.
- The repository owner reviews the implementation on the same pull request. Any changes are made before archive, in the active change.
- Archive the change on this branch as the last step, which should turn `archive-check` green.
- The repository owner squash merges once the required checks pass, so that the code, spec and archive land as one commit on `master`.
