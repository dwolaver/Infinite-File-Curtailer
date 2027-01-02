# Infinite-File-Curtailer - a program that reads stdin and writes to a fixed size file.

*Modified by dwolaver. See the git history for changes.*

Requires Linux 3.15+ and a filesystem that supports the FALLOC_FL_COLLAPSE_RANGE flag for fallocate.  This is currently ext4 and XFS.  Hopefully more in the future...

----

## Usage

```
./curtail [-s size] <output file>
```

Options:

```
-verbose  enable all debug output (on stderr)
-quiet    disable all non-error output (on stderr)
-size     Maximum size of the output file (ie. 8192, 64K, 10M, 1G, etc) - default is 16K
```

## Example

A typical usage scenario is to capture the output of a program in a file.  Using curtail prevents the program from creating a runaway file that will eventually fill up the filesystem and cause system failure if not handled at the system level.  In the example below, the file my_app_log.txt cannot exceed 2 megabytes in size.

```
./my_app | curtail -s 2M ./my_app_log.txt
```

## Build instructions

Curtail needs a C compiler, make, and CMake 3.22 or later. On Ubuntu 22.04 or later, install them with:

```
sudo apt install gcc make cmake
```

To build curtail, run the following commands from the base dir of the project:

```
cmake -B build
cmake --build build
```

The program is then at `build/bin/curtail`. To install it in the local system, run the following additional command:

```
sudo cmake --install build
```

Everything is installed under `/usr/local`. To use another location, add `-DCMAKE_INSTALL_PREFIX=<directory>` to the first `cmake` command.

## Library usage

Curtail can also be integrated directly into an application instead of used on the command line.  Include the file curtail.h and link the application with -lcurtail.  After successfully calling crtl_init, the program's stdout will be directed to the specified file until crtl_term is called.

The library is installed in shared and static form. To use the shared library:

```
sudo ldconfig
gcc my_app.c -o my_app -lcurtail
```

`ldconfig` is needed once after installing, so that the system finds the new library.

To use the static library, also add `-pthread`, which systems with glibc before 2.34 need:

```
gcc my_app.c -o my_app -static -lcurtail -pthread
```

If you installed curtail in another location, the compiler and the system need to be told where it is. For the shared library, use this command, without `ldconfig`:

```
gcc my_app.c -o my_app -I<directory>/include -L<directory>/lib -Wl,-rpath,<directory>/lib -lcurtail
```

For the static library, add only the `-I` and `-L` options to its command. Some distributions use `lib64` instead of `lib`.

## Logrotate comparision

Curtail is not intended to be a replacement for logrotate.  They are fundamentally different.  Some of the notable differences are below:

logrotate mitigates runaway files... curtail prevents them.  
logrotate requires sysadmin... curtail does not.
logrotate creates multiple files...  curtail only one.

## Roadmap

Planned changes are listed in the [roadmap](ROADMAP.md).
