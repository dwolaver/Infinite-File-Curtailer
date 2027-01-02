# secret-scanning Specification

## Purpose
Defines how the repository detects passwords, keys and tokens before they are committed and before they are merged.

## Requirements

### Requirement: Block pull requests that contain secrets

A required check SHALL scan every pull request targeting `master` for secrets, covering every commit that the merge would bring together. It SHALL fail when it finds a secret, and when the scan itself cannot run.

#### Scenario: No secrets

- **WHEN** no commit in the pull request or `master` contains a secret
- **THEN** the check passes

#### Scenario: Secret in a pull request

- **WHEN** a commit in the pull request adds a secret
- **THEN** the check fails, and the pull request cannot be merged

#### Scenario: Secret added and then removed

- **WHEN** one commit in the pull request adds a secret and a later one removes it
- **THEN** the check fails

#### Scenario: Secret added in a merge commit

- **WHEN** a secret is added only while resolving a merge
- **THEN** the check fails

#### Scenario: Secret on an unrelated branch

- **WHEN** another branch contains a secret and the pull request does not
- **THEN** the check passes for that pull request

#### Scenario: Incomplete history

- **WHEN** the check runs without the full history available
- **THEN** it fails, and does not report that no secrets were found

### Requirement: Allow reviewed false positives

The repository SHALL allow a specific finding to be marked as not a secret, in a way that is visible in the pull request's changes. The exception SHALL keep working after the pull request is squash merged.

#### Scenario: False positive is marked

- **WHEN** a finding is marked as a false positive in the documented way
- **THEN** the check passes on that pull request, and on later ones after it is squash merged

### Requirement: Keep secrets out of the scan output

The check and the hook SHALL report the file, line and type of each secret they find, and SHALL NOT print its value.

#### Scenario: Secret is reported

- **WHEN** the check or the hook finds a secret
- **THEN** the output identifies where it is, with the value redacted

### Requirement: Offer a local check before committing

The repository SHALL provide an optional commit hook that scans staged changes for secrets. The required check SHALL give its result whether or not the hook was used.

#### Scenario: Secret is staged with the hook installed

- **WHEN** a contributor who installed the hook commits a staged secret
- **THEN** the commit is stopped

#### Scenario: Hook not installed or skipped

- **WHEN** a contributor commits and pushes a secret without running the hook
- **THEN** the required check fails on the pull request
