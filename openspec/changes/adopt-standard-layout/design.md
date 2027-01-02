# Design

## Context

See proposal.md for the motivation.

The program doesn't use the library. Each compiles its own copy of `crtl_common.c` and `crtl_file_io.c`. That shared code calls `crtl_log_enabled`, which the program and the library each define for themselves, so the two can't be linked together as they are.

The layout was tested in a scratch copy on Ubuntu 22.04 and 24.04. Built before and after the move, the program, the shared library and the objects in the static library were identical once debug information and the build ID were removed. Both record or depend on source paths.

## Goals / Non-Goals

**Goals:**
- A move that can be shown to change nothing, by comparing the compiled code.

**Non-Goals:**
- Improving the code's structure. Later changes do that, with tests in place.

## Decisions

- **The shared code gets its own directory, `src/common/`.** The alternative was to keep it with the library and have the program compile files from there. That has one directory fewer, but suggests that the program uses the library, which it doesn't. Separate shared code is also what the unit tests will build against.

- **`include/` holds only what is installed.** `crtl_private.h` stays next to the code it describes.

- **Files keep their names and content.** The `#include` lines name only the file, so they still work once the compiler is given both header directories. Unedited files are recognized as moves by git, so their history stays easy to follow, and they need no change notice.

- **Keep one `src/CMakeLists.txt`.** It is short, and describes all the targets in one place. A file in each directory would also have to repeat the license header and change notice.

- **Keep compiling the shared code separately for each target.** Compiling it once would be tidier, but would change the program's compiler flags, and the result could no longer be compared directly. `add-test-suite` can do this if the tests need it.

- **Put the program in `build/bin/`.** Otherwise its path would follow the location of the CMake file that builds it, and change whenever that does.

- **Order the source files as they are now** when linking, so that the output can be compared.

## Risks / Trade-offs

- [`git log` on a moved file stops at the move] → Use `git log --follow`. `git blame` follows moves without an option.
- [A later edit in the same pull request hides the move from git] → No C source is edited in this change, and a task checks that git reports every move as exact.
