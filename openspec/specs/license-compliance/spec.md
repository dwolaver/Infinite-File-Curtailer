# license-compliance Specification

## Purpose
Defines what the repository must keep and state so that distributing this modified version of an Apache-2.0 work meets the terms of its license.

## Requirements

### Requirement: Keep the original license and notices

The repository SHALL include the original `LICENSE` and `NOTICE` text. Every original file that is still present SHALL keep its copyright, license and attribution notices. New attribution MAY be added alongside them, and SHALL NOT replace or alter them.

#### Scenario: Original file is edited

- **WHEN** a change edits an original file that has a copyright header
- **THEN** the header is the same as before the change

#### Scenario: Original file is moved

- **WHEN** a change moves or renames an original file
- **THEN** the file keeps its copyright header at its new path

### Requirement: Mark modified original files

Every original file whose content differs from the original version SHALL carry a prominent notice near its start saying that it was modified and by whom.

#### Scenario: First modification

- **WHEN** a change modifies an original file that has no change notice
- **THEN** the same change adds the notice to that file

#### Scenario: Later modification

- **WHEN** a change modifies an original file that already has the notice
- **THEN** one notice remains, and no second one is added

#### Scenario: Content moved to another file

- **WHEN** a change moves content from an original file into another file and modifies it, however much
- **THEN** the file that now holds the content carries the original copyright header, if there was one, and the change notice

#### Scenario: File added after the original version

- **WHEN** a change adds a file that is not derived from an original file
- **THEN** the file needs no change notice
