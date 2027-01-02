# Proposal

## Why

All of curtail's source is in one directory, so nothing shows which header is public, or which files belong to the library, the program or both. The test suite is next on the roadmap, and needs to build against the shared code on its own.

This is item 4 on the roadmap.

## What Changes

- Move the public header to `include/`, and split `src/` into `common/`, `lib/` and `cli/`:

  ```
  include/curtail.h
  src/
    CMakeLists.txt
    common/   crtl_common.c, crtl_file_io.c, crtl_private.h
    lib/      crtl_lib.c
    cli/      crtl_main.c
  ```

- Build the program to `build/bin/curtail` instead of `build/src/curtail`, so that its location no longer depends on the source layout.
- Describe the layout in `CONTRIBUTING.md`, and update the program's path in `README.md`.

Files are moved without being renamed or edited. The program, the library and everything that gets installed stay the same.

Out of scope:
- A `tests/` directory. Git can't store an empty one, so `add-test-suite` creates it. The roadmap entries for both changes are corrected to say so.
- Making the program use the library, or removing code that the two duplicate.
- Any change to the C source.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. This change moves files and doesn't alter any specified behavior, so it sets `skip_specs: true`.

## Impact

- Moved: the four C files and two headers in `src/`.
- Updated: `src/CMakeLists.txt`, `README.md`, `CONTRIBUTING.md` and `ROADMAP.md`. Those that need a change notice already have one.
- License: the moved files keep their copyright headers. They need no new change notice, because their content doesn't change.
- Anyone who runs the program from the build directory has to use the new path.
- Anyone with local changes to the source has to apply them at the new paths. Git usually does this by itself when it merges or rebases.
