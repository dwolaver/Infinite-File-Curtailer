# Roadmap

This is the planned order of changes to curtail. Each entry is one [OpenSpec](openspec/) change with its own proposal, review and pull request. A proposal can adjust an entry's scope, and updates this file when it does.

Status is Planned or Done.

## Foundation

| # | Change | Delivers | Depends on | Status |
|---|---|---|---|---|
| 1 | `establish-license-compliance` | A standard change notice for modified original files, the missing notice in `CONTRIBUTING.md`, a proposal rule that checks for it, and current contact details | - | Done |
| 2 | `add-secret-scanning` | A Gitleaks check required on every pull request, covering the full history, and an optional local commit hook | - | Done |
| 3 | `migrate-to-cmake` | CMake in place of autotools, installing `LICENSE` and `NOTICE` with the program, and a build check required on every pull request | 1 | Done |
| 4 | `adopt-standard-layout` | A standard project structure, with public headers, library, program and the code they share in separate directories | 3 | Done |
| 5 | `add-test-suite` | Unit tests and end-to-end tests for current working behavior, in a new `tests/` directory, required on every pull request | 3, 4 | Planned |

## Fixes

Each fix adds tests for the problems it solves.

| # | Change | Delivers | Depends on | Status |
|---|---|---|---|---|
| 6 | `fix-cli-size-and-exit-codes` | Sizes without a suffix work, invalid sizes are rejected, failures return a non-zero exit code, and the documented options work | 5 | Planned |
| 7 | `survive-output-failures` | A failure to write or trim the output no longer stops the program feeding curtail. Covers unsupported filesystems, files truncated by something else, partial writes, and existing files over 4 GB | 5, open decision A | Planned |
| 8 | `improve-full-file-throughput` | Much faster writing once the file reaches its maximum size, by trimming more at a time | 7 | Planned |
| 9 | `fix-library-lifecycle` | No lost output at shutdown, no hangs or leaked file descriptors, capture that survives signals, capture that works from a terminal, and internal functions that are no longer exported | 7 | Planned |
| 10 | `fix-signal-handling` | Predictable shutdown of the program on signals, and a crash handler that is safe to run | 9 | Planned |

## Release

| # | Change | Delivers | Depends on | Status |
|---|---|---|---|---|
| 11 | `add-documentation` | Usage, library API and architecture documentation, and a man page | 6-10 | Planned |
| 12 | `add-release-procedure` | Versioning with the number set in one place, `pkg-config` and CMake package files, a changelog, tagging, and a check before each release that the documentation still matches the code. Ends with the first release | 11 | Planned |

## Open decisions

- **A. What curtail does when it can't write its output.** It could keep reading and discard the data, which protects the program feeding it but loses output, or it could stop. Needed before `survive-output-failures` is proposed.

## Settled decisions

- The library stays alongside the command line program.

## Later ideas

Not planned yet:

- Trim at line boundaries, so that the file never starts partway through a line.
- Pass input through to standard output as well as the file.
