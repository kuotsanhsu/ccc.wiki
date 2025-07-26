It's impossible not to depend on the system. NixOS is a good concept but the dependency on libc and the system linker leaks through; Guix is probably better in this regard? Languages with their own package managers also leak through, e.g. the `python3-*` apt packages. The more realistic approach is to use a stable system like Debian and make all development depend on system headers/libraries only. Debian/Ubuntu also allow libraries of different architectures to co-exist so that your program can be cross-compiled, cross-linked, and cross-interpreted using binfmt_misc together with qemu-user-static. Source code of system libraries are available as [source packages](https://wiki.debian.org/Packaging/SourcePackage), and split debug symbols are available as [debug packages](https://wiki.debian.org/DebugPackage). See also [*How to Get a BackTrace*](https://wiki.debian.org/HowToGetABacktrace) and [automatic debug packages](https://wiki.debian.org/AutomaticDebugPackages).

1. Start with GNU make.
2. For portability across UNIX-like systems restrict to POSIX make.
3. For even greater portability, use CMake.
4. For maximal portability, use Bazel or Buck2.

One can probably skip everything in between and go from GNU make straight to Buck2? With great portability comes great complexity; can you translate *War and Peace*, which was written in Russian and French, into English as a Chinese speaker?
