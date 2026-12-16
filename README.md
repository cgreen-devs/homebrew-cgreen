# homebrew-cgreen

[Cgreen](https://github.com/cgreen-devs/cgreen), the unit testing and mocking
framework for C (and C++), is now in Homebrew core, so this tap is no longer
needed. On macOS and Linux, just:

    brew install cgreen

This tap is not updated any more. If you installed Cgreen from it, switch to
the core formula:

    brew uninstall cgreen
    brew untap cgreen-devs/cgreen
    brew install cgreen

The formula installs `cgreen-runner`, `cgreen-debug`, the library and headers,
man pages, bash completions and files for using Cgreen from CMake
(`find_package(cgreen)`) and `pkg-config` (`pkg-config --cflags --libs cgreen`).
