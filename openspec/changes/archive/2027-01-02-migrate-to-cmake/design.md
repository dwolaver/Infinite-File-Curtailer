# Design

## Context

See proposal.md for the motivation, and the specs for the requirements.

The current build compiles five C files into one program and one library, in shared and static form. It generates a `config.h` that no source file uses.

Every point marked "tested" comes from a prototype that was built next to the autotools build on Ubuntu 22.04 (CMake 3.22.1, GCC 11.4) and 24.04 (CMake 3.28.3, GCC 13.3). On both:

| Compared | Result |
|---|---|
| Program, header and library names and locations | Same |
| Library soname | Same, `libcurtail.so.0` |
| Functions the library exports | Same 15 |
| Libraries the program and library need | Same |
| Program hardening (PIE, immediate binding) | Same |
| `libcurtail.la` | Autotools only |
| `LICENSE`, `NOTICE` | CMake only |
| Mode of the shared library file | 755 with autotools, 644 with CMake |
| Functions the program exports | 22 with autotools, 4 with CMake |

## Goals / Non-Goals

**Goals:**
- Show that the new build is equivalent by comparing it with the old one, before the old one is removed.

**Non-Goals:**
- Supporting both build systems side by side.
- Building on anything other than Linux, which curtail requires.

## Decisions

- **Two files: `CMakeLists.txt` and `src/CMakeLists.txt`.** They match the current split, and `adopt-standard-layout` can then move the source without rewriting the top level. Both are based on the removed build files, so both carry the original header and the change notice. This is the "Content moved to another file" case in the `license-compliance` spec.

- **Carry over the compiler settings that matter, and drop the rest** (tested).

  | Current setting | With CMake |
  |---|---|
  | `-g -O2` | Default build type `RelWithDebInfo`, which gives `-O2 -g`. CMake has no optimization by default. |
  | `-std=c11` | C11 required, with compiler extensions off |
  | `-fPIC` | Position-independent code for every target, including the static library |
  | `_GNU_SOURCE`, `_REENTRANT`, `_FILE_OFFSET_BITS=64` | Kept as they are |
  | `-Wall` | Kept |
  | `-Werror` | CI only |
  | `-rdynamic` | Dropped. It only exports the program's own functions, and nothing in curtail looks them up. |
  | `config.h` | Dropped, because nothing uses it |

  `RelWithDebInfo` also defines `NDEBUG`. That has no effect today, because the source has no assertions.

- **Link the thread library explicitly.** The library uses threads, but the current build never says so. That only works where threads are part of the C library, as on glibc 2.34 and later.

  The shared library then brings in the thread library itself. A static library can't, so an application that links to it has to add `-pthread` on older systems. Tested with GCC on Ubuntu 20.04 (glibc 2.31): `-lcurtail` alone fails for the static library and works for the shared one. `README.md` will give `-pthread` for the static library on every system, because it does no harm where it isn't needed.

- **Library version `0.0.0` with soname version `0`,** which is what libtool produces now. It is separate from the project version, 1.0.

- **Use CMake's standard install directories.** These give `lib` on Debian and Ubuntu with the default prefix, and `lib64` on some other distributions, where autotools always used `lib`. Following the distribution is the normal behavior for CMake projects, and `-DCMAKE_INSTALL_LIBDIR=lib` restores the old location. The license files go in `share/doc/curtail`.

- **Keep CMake's file mode for the shared library.** CMake picks the mode that the distribution expects, and a shared library doesn't need to be executable to be loaded.

- **CI runs in `ubuntu:22.04` and `ubuntu:24.04` containers.** The runner's own CMake is newer than 3.22, so without a container the minimum would never be tested.

- **CI passes `-DCMAKE_C_FLAGS=-Werror`.** CMake's own option for this needs version 3.24.

- **One required check named `build`.** The two container builds run as a matrix, and a final job named `build` reports the combined result. The ruleset then needs one name, which stays the same when a distribution is added or replaced. The final job always runs, and passes only if the matrix result is `success`. Otherwise GitHub would skip it when a build fails, and a skipped job counts as passing.

- **CI checks the list of installed files, then runs the installed program.** It pipes in more data than the size limit, then checks that the file is within the limit and ends with the last line of input. The run uses the workspace, which is on a filesystem that supports trimming. Anything more belongs to `add-test-suite`.

- **The comparison with autotools is made once and recorded in the pull request.** It can't be repeated in CI after autotools is gone.

## Risks / Trade-offs

- [Someone's script still runs `./configure`] → It fails immediately, and `README.md` has the new commands.
- [CMake has no `make uninstall` or `make dist`] → CMake lists the installed files in `build/install_manifest.txt`, and GitHub provides source archives. Packaging belongs to `add-release-procedure`.
- [Ubuntu updates its compiler in a container image, and a new warning fails CI] → The failure is real information, and only affects pull requests. Users' builds don't treat warnings as errors.
- [A package mirror is unavailable and blocks merging] → Re-run the job.

## Migration Plan

1. Add the CMake build while autotools is still there, and compare the two.
2. Remove autotools.
3. Push, and confirm that `build` passes before the ruleset requires it. Requiring it earlier could block merging on a check that doesn't work.

To roll back, remove `build` from the ruleset first, then revert the merge commit. In the other order, the revert would be waiting for a check that no longer exists.
