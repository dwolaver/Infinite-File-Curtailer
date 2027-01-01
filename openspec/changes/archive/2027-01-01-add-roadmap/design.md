# Design

## Context

See proposal.md for the motivation. This document holds the decisions behind the roadmap, and its proposed text.

## Goals / Non-Goals

**Goals:**
- An order that each later proposal can follow without reopening it.
- Entries short enough to stay accurate.

**Non-Goals:**
- Designing the listed changes. Their proposals do that, and can adjust scope.
- Dates or estimates.

## Decisions

- **Foundation before fixes.** The build system and file layout change first, so that each fix lands once, in its final location, with tests. The alternative was to fix command line sizes and exit codes third, which would help users sooner but need rework after the build and layout change.

- **CMake before the layout change, in separate pull requests.** Changing the layout first would mean updating autotools paths and then deleting them. Keeping them separate makes the layout change almost entirely file moves, so it is easy to review and git can follow each file's history.

- **The build check arrives with CMake, and tests arrive after the layout change.** Every pull request after the migration is then protected by at least a build.

- **Tests cover working behavior first.** `add-test-suite` covers what works today. Each fix adds tests for the bugs it fixes, so CI never carries known failures.

- **Status lives in the roadmap, and each change updates its own entry.** The entry is set to Done in the change's own pull request, so the roadmap is correct as soon as the change merges. A `tasks` rule in `openspec/config.yaml` makes this part of every task list.

- **The open decision is recorded, not guessed.** It blocks only `survive-output-failures`.

## Proposed text of ROADMAP.md

```markdown
# Roadmap

This is the planned order of changes to curtail. Each entry is one [OpenSpec](openspec/) change with its own proposal, review and pull request. A proposal can adjust an entry's scope, and updates this file when it does.

Status is Planned or Done.

## Foundation

| # | Change | Delivers | Depends on | Status |
|---|---|---|---|---|
| 1 | `establish-license-compliance` | A standard change notice for modified original files, the missing notice in `CONTRIBUTING.md`, a proposal rule that checks for it, and current contact details | - | Planned |
| 2 | `add-secret-scanning` | A Gitleaks check required on every pull request, and a scan of the full history | - | Planned |
| 3 | `migrate-to-cmake` | CMake in place of autotools, and a build check required on every pull request | 1 | Planned |
| 4 | `adopt-standard-layout` | A standard project structure, with public headers, library, program and tests in separate directories | 3 | Planned |
| 5 | `add-test-suite` | Unit tests and end-to-end tests for current working behavior, required on every pull request | 3, 4 | Planned |

## Fixes

Each fix adds tests for the problems it solves.

| # | Change | Delivers | Depends on | Status |
|---|---|---|---|---|
| 6 | `fix-cli-size-and-exit-codes` | Sizes without a suffix work, invalid sizes are rejected, failures return a non-zero exit code, and the documented options work | 5 | Planned |
| 7 | `survive-output-failures` | A failure to write or trim the output no longer stops the program feeding curtail. Covers unsupported filesystems, files truncated by something else, partial writes, and existing files over 4 GB | 5, open decision A | Planned |
| 8 | `improve-full-file-throughput` | Much faster writing once the file reaches its maximum size, by trimming more at a time | 7 | Planned |
| 9 | `fix-library-lifecycle` | No lost output at shutdown, no hangs or leaked file descriptors, capture that survives signals, and capture that works from a terminal | 7 | Planned |
| 10 | `fix-signal-handling` | Predictable shutdown of the program on signals, and a crash handler that is safe to run | 9 | Planned |

## Release

| # | Change | Delivers | Depends on | Status |
|---|---|---|---|---|
| 11 | `add-documentation` | Usage, library API and architecture documentation, and a man page | 6-10 | Planned |
| 12 | `add-release-procedure` | Versioning, a changelog, tagging, and a check before each release that the documentation still matches the code. Ends with the first release | 11 | Planned |

## Open decisions

- **A. What curtail does when it can't write its output.** It could keep reading and discard the data, which protects the program feeding it but loses output, or it could stop. Needed before `survive-output-failures` is proposed.

## Settled decisions

- The library stays alongside the command line program.

## Later ideas

Not planned yet:

- Trim at line boundaries, so that the file never starts partway through a line.
- Pass input through to standard output as well as the file.
```

## Risks / Trade-offs

- [Five foundation changes come before the first bug fix] → Accepted, to avoid rework. The command line fix can be moved up if it becomes urgent.
- [The roadmap drifts from the real state] → Each change updates its own entry, under the new rule.
- [Entries turn out to be too large] → Their proposals can split them, and update the roadmap in the same pull request.
