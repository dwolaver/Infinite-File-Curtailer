# Proposal

## Why

The repository is public, so a committed password, key or token is exposed as soon as it is pushed. Nothing in the repository checks for this. GitHub's secret scanning and push protection are on, but they cover known provider formats, and can be bypassed when pushing.

A scan of the full history on every branch, made for this proposal, found no secrets. Starting from a clean history means the check needs no exceptions.

## What Changes

- Add a check, `secret-scan`, that runs Gitleaks on every pull request targeting `master`, over the full history of the pull request and `master`.
- Require `secret-scan` in the "Default Branch Rules" ruleset, after its first run.
- Add an optional pre-commit hook that runs Gitleaks on staged changes, so that a secret is caught before it leaves the contributor's machine.
- Document in `CONTRIBUTING.md` how to install the hook, and what to do when either one finds something.
- Update the change workflow in `CONTRIBUTING.md` and the matching `tasks` rule in `openspec/config.yaml`: a pull request is opened with the proposal alone, and the implementation is pushed to it after the proposal is approved. This is unrelated to scanning, and is included here because this pull request is the first to work that way.

Out of scope:
- Other pre-commit hooks, such as formatting or linting.
- Custom Gitleaks rules. The defaults are used until there is a reason to change them.
- Changes to GitHub's own secret scanning settings.

## Capabilities

### New Capabilities
- `secret-scanning`: How the repository detects secrets before they are committed and before they are merged.

### Modified Capabilities

None. The requirements in `continuous-integration` don't change.

## Impact

- New: `.github/workflows/secret-scan.yml` and `.pre-commit-config.yaml`.
- Updated: `CONTRIBUTING.md`, which already has its change notice, `openspec/config.yaml` and `ROADMAP.md`.
- Repository setting: a second required status check in the ruleset.
- Contributors who want the hook need [pre-commit](https://pre-commit.com). Nobody is required to install it.
- No source code, build files or program behavior change, and nothing is added to what is built or installed.
