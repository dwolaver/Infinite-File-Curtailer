# build-and-install Specification

## Purpose
Defines how curtail is built from source, and what an installation provides to the people who run the program, link to the library or redistribute either one.

## Requirements

### Requirement: Build from the documented instructions

The program and the library SHALL build and install with CMake 3.22 or later and a C compiler, by following the instructions in `README.md`.

#### Scenario: Oldest supported CMake

- **WHEN** the documented commands are run with CMake 3.22
- **THEN** the program and the library build and install without errors

#### Scenario: CMake is too old

- **WHEN** the build is configured with a CMake version before 3.22
- **THEN** it stops with an error that states the required version

### Requirement: Optimize by default

A build SHALL be optimized and include debug information when the user chooses no build type. A build type that the user chooses SHALL be used instead.

#### Scenario: No build type chosen

- **WHEN** the documented commands are run as written
- **THEN** the code is compiled with optimization and debug information

#### Scenario: Build type chosen

- **WHEN** the user configures a debug build
- **THEN** the debug build type is used

### Requirement: Use 64-bit file offsets

The program and the library SHALL be built with 64-bit file offsets on every platform.

#### Scenario: 32-bit build

- **WHEN** curtail is built for a 32-bit platform
- **THEN** it uses 64-bit file offsets

### Requirement: Tolerate compiler warnings

A compiler warning SHALL NOT fail a build unless the person building asks for that.

#### Scenario: Newer compiler adds a warning

- **WHEN** the documented commands are run with a compiler that reports a warning in the source
- **THEN** the warning is shown and the build succeeds

### Requirement: Install the program and library

An installation SHALL contain the `curtail` program, the `curtail.h` header, and the library in both shared and static form, in the standard directories under the chosen prefix. The prefix SHALL be `/usr/local` by default.

#### Scenario: Default installation

- **WHEN** curtail is installed with no options
- **THEN** the program, header and both forms of the library are in the `bin`, `include` and library directories under `/usr/local`

#### Scenario: Other prefix

- **WHEN** the user chooses another prefix
- **THEN** every file is installed under that prefix

### Requirement: Link applications to the library

An application that includes `curtail.h` SHALL build and run with either form of the library, using the flags documented in `README.md`: `-lcurtail` for the shared library, and `-lcurtail -pthread` for the static library.

#### Scenario: Shared library

- **WHEN** an application is linked to the shared library with `-lcurtail`
- **THEN** it builds and runs

#### Scenario: Static library

- **WHEN** an application is linked to the static library with `-lcurtail -pthread`
- **THEN** it builds and runs, including on systems where threads are separate from the C library

### Requirement: Keep the shared library compatible

The shared library SHALL keep the soname `libcurtail.so.0` for as long as applications built against an earlier library with that soname still work with it.

#### Scenario: Application built against the earlier library

- **WHEN** an application linked to the library from the autotools build runs with the library from this build
- **THEN** it works without being rebuilt

### Requirement: Install the license files

An installation SHALL include `LICENSE` and `NOTICE`, identical to the ones in the repository.

#### Scenario: Installed copy is passed on

- **WHEN** curtail is installed
- **THEN** `LICENSE` and `NOTICE` are in curtail's documentation directory under the prefix
