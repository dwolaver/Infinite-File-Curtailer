# command-line Specification

## Purpose
Defines what the curtail program accepts on its command line, what it reports to the user, and what it returns to the calling shell.

## Requirements

### Requirement: Help names where to report bugs

The program's help output SHALL direct bug reports to this repository's GitHub issues page, and that page SHALL accept new issues.

#### Scenario: User asks for help

- **WHEN** a user runs `curtail --help`
- **THEN** the output ends with the address of the repository's issues page
