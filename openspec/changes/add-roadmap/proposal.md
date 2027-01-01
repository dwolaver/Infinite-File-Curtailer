# Proposal

## Why

A review of the project found bugs in the command line program and the library, and gaps in its build, tests, documentation and release process. The work needs an agreed order, because some changes make others easier or depend on them. A roadmap in the repository records that order and guides each later proposal.

## What Changes

- Add `ROADMAP.md` with twelve ordered changes in three phases: foundation, fixes and release. Each entry gives the change's name, what it delivers, what it depends on and its status.
- Record the decision that is still open, and which change it blocks.
- Add a `tasks` rule to `openspec/config.yaml`, so that each change on the roadmap updates its own entry.

The full proposed text of the roadmap is in design.md.

Out of scope:
- Doing any of the work on the roadmap. Each entry gets its own proposal.
- Linking to the roadmap from `README.md` or `CONTRIBUTING.md`. Both are original files that need a change notice when modified, and `establish-license-compliance` defines that notice and adds the link.

## Capabilities

### New Capabilities

None. This change adds planning documentation only, so it sets `skip_specs: true`.

### Modified Capabilities

None.

## Impact

- New: `ROADMAP.md`.
- Updated: `openspec/config.yaml`.
- No source code, build files, program behavior or repository settings change.
- No original file is modified, so no license change notices are needed.
