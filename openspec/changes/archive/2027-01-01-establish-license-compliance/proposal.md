# Proposal

## Why

This project is a modified, publicly distributed version of an Apache-2.0 work. Section 4 of the license requires original notices to be kept and modified files to say that they were changed. `CONTRIBUTING.md` has already been modified without such a notice, and every fix on the roadmap modifies more original files, so the practice needs to be in place first.

The project also still sends bug reports and contributors to contacts that don't apply to this repository.

## What Changes

- Define a standard change notice, and add it to every original file this change modifies, including the missing one in `CONTRIBUTING.md`.
- Describe the license rules for contributors in `CONTRIBUTING.md`.
- Add `tasks` rules to `openspec/config.yaml`, so that every change checks for license compliance.
- Turn on GitHub issues for the repository, and make the issues page the bug report address in `curtail --help` and `configure.ac`.
- Replace the upstream contributor agreement section in `CONTRIBUTING.md`, which doesn't apply here, with the license's own contribution terms.
- Link to the roadmap from `README.md` and `CONTRIBUTING.md`.
- Add to the `migrate-to-cmake` roadmap entry that installing also installs `LICENSE` and `NOTICE`. The license requires both to accompany binaries, and the current install step leaves them out.

Out of scope:
- Any change to `LICENSE`, `NOTICE` or an existing copyright header.
- The incorrect options in `README.md`, which `fix-cli-size-and-exit-codes` covers.

## Capabilities

### New Capabilities
- `license-compliance`: What the repository must keep and state so that distributing it meets its license.
- `command-line`: What the `curtail` program accepts, reports and returns. This change adds only where its help sends bug reports.

### Modified Capabilities

None.

## Impact

- Updated original files: `CONTRIBUTING.md`, `README.md`, `configure.ac` and `src/crtl_main.c`. Each gets a change notice.
- Updated project files: `ROADMAP.md` and `openspec/config.yaml`.
- Repository setting: GitHub issues turned on, so anyone can open an issue.
- Program behavior: only the bug report address in `curtail --help` changes.
