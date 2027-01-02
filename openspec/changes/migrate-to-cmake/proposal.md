# Proposal

## Why

Building curtail takes three extra packages and seven commands, and nothing checks that the build still works when a pull request changes it. An installed copy also leaves out `LICENSE` and `NOTICE`, which anyone who passes it on needs to include.

This is item 3 on the roadmap. The project layout and test suite that come next both build on it.

## What Changes

- Build with CMake 3.22 or later. What gets installed stays the same, apart from the differences listed below.
- **BREAKING**: Remove the autotools build. `configure.ac` and both `Makefile.am` files are deleted, so `./configure && make` no longer works.
- **BREAKING**: Stop installing `libcurtail.la`. It is only used by projects that link with libtool.
- Install `LICENSE` and `NOTICE` with the program.
- Stop treating compiler warnings as errors in a normal build, so that a newer compiler can't break it. CI still does.
- Add a check, `build`, that compiles, installs and runs curtail on every pull request. Require it in the "Default Branch Rules" ruleset after it first passes.
- Update the build instructions in `README.md`, document the flags for linking to the library, and ignore the CMake build directory in `.gitignore`.

Out of scope:
- Any change to the C source, or to where it is in the repository (`adopt-standard-layout`).
- Automated tests beyond a short run of the installed program (`add-test-suite`).
- Hiding the library's internal functions, which it exports today. This is added to `fix-library-lifecycle`.
- Files that let other projects find the library with `pkg-config` or `find_package`, and setting the version number in one place. These are added to `add-release-procedure`.

## Capabilities

### New Capabilities
- `build-and-install`: How curtail is built from source, and what an installation contains.

### Modified Capabilities
- `continuous-integration`: Adds a required check that curtail builds, installs and runs.

## Impact

- New: `CMakeLists.txt`, `src/CMakeLists.txt` and `.github/workflows/build.yml`.
- Removed: `configure.ac`, `Makefile.am` and `src/Makefile.am`.
- Updated: `README.md`, `.gitignore`, `CONTRIBUTING.md` and `ROADMAP.md`.
- License: the new CMake files are based on the removed build files, so they carry the original copyright header and the change notice. `.gitignore` is an original file modified for the first time, so it gets the notice too.
- Repository setting: a third required status check in the ruleset.
- Anyone building curtail needs CMake 3.22 or later in place of autoconf, automake and libtool. Ubuntu 22.04 and later include it.
