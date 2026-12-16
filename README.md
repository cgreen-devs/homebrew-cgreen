# homebrew-cgreen

This is the [Homebrew](https://brew.sh) tap for [Cgreen](https://github.com/cgreen-devs/cgreen),
the unit testing and mocking framework for C (and C++). It works on macOS and Linux.

To install:

    brew tap cgreen-devs/cgreen
    brew trust cgreen-devs/cgreen
    brew install cgreen

Homebrew refuses formulae from taps that are not trusted, hence the `brew trust`.

This installs `cgreen-runner`, `cgreen-debug`, the library and headers, man pages,
bash completions and files for using Cgreen from CMake (`find_package(cgreen)`) and
`pkg-config` (`pkg-config --cflags --libs cgreen`).
