# Spec Delta

## ADDED Requirements

### Requirement: Require a working build

A required check SHALL build curtail on every pull request targeting `master`, install it and run the installed program. It SHALL cover the oldest supported CMake version and a newer one, and SHALL pass only if every step succeeds on both.

#### Scenario: Build works

- **WHEN** a pull request leaves curtail building, installing and running on every covered system
- **THEN** the check passes

#### Scenario: Build is broken on one system

- **WHEN** a pull request breaks the build on only one of the covered systems
- **THEN** the check fails, and the pull request cannot be merged

#### Scenario: Installed file is missing

- **WHEN** a pull request causes a file to be left out of the installation
- **THEN** the check fails

#### Scenario: Build does not finish

- **WHEN** the build on a covered system is cancelled or skipped
- **THEN** the check fails

### Requirement: Fail on compiler warnings

The build check SHALL treat compiler warnings as errors.

#### Scenario: Pull request adds a warning

- **WHEN** a pull request adds code that the compiler warns about
- **THEN** the check fails
