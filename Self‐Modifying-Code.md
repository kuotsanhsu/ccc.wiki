Use `mprotect()` to make instruction pages writable and then modify it. Instead of directly modifying existing code, a program can generate new machine code at runtime in a writable and executable memory region (often allocated dynamically) and then transfer control to this newly generated code. This is the principle behind Just-In-Time (JIT) compilers.

While not true self-modifying code in the sense of altering instruction bytes, programs can achieve a similar effect by dynamically changing program flow or behavior based on runtime conditions. This can involve:
1. Function Pointers: Using function pointers to select and execute different functions based on runtime logic. The function being pointed could possibly be updated with `dlopen`.
2. Configuration: Loading different configurations or modules at runtime to alter program behavior, effectively changing what code is executed without modifying the core executable. It's possible to use a shared object as configuration to completely do away with parsing configuration files if portability is not an issue. This is true essense of code-as-data/data-as-code.

Use cases:
1. JIT.
2. Bootloading.
3. Optimizing for binary size.
4. As a general programming pattern.

- HN, [Writing a Self-Mutating x86_64 C Program (2013)](https://news.ycombinator.com/item?id=18881652)

## llvm-jit c++

- Google search using this section title as keywords.
- ORC (On-Request Compilation) JIT API
- An interface between the C++ compiler and JIT compiler [#64233](https://github.com/llvm/llvm-project/issues/64233)
- How to link c++ standard library in LLVM's JIT? [#81](https://github.com/llvm/llvm-project/issues/81)

## Hot/Live reload

- null program, [Interactive Programming in C](https://nullprogram.com/blog/2014/12/23/)
- SO, [How to dynamically load often re-generated c code quickly?](https://stackoverflow.com/questions/12319329/how-to-dynamically-load-often-re-generated-c-code-quickly)
    - [gcc-melt](http://gcc-melt.org/)
    - [GNU ligtning](http://www.gnu.org/software/lightning/)
    - [GNU libjit](http://www.gnu.org/software/dotgnu/libjit-doc/libjit.html)
    - [ASMJIT](https://github.com/kobalicek/asmjit)
    - [GCCJIT](https://gcc.gnu.org/onlinedocs/jit/)
- HN, [C and C++ Hot-Reload/Live Coding](https://news.ycombinator.com/item?id=38856696)
    - [live++](https://liveplusplus.tech)
- SO, [Is there any way to compile additional code at runtime in C or C++?](https://stackoverflow.com/questions/10564670/is-there-any-way-to-compile-additional-code-at-runtime-in-c-or-c)
- [Handmade Hero Day 022 - Instantaneous Live Code Editing](https://guide.handmadehero.org/code/day022/#208)
- [Dynamic Code Evolution for Java](https://ssw.jku.at/dcevm/)

## REPL

- [[clang-repl] Add a command to load dynamic libraries](https://reviews.llvm.org/D141824)
- [Code Completion in Clang Repl](https://compiler-research.org/blogs/gsoc23_ffu_experience_blog/)

## LLDB

- SO, [How to preserve lldb session between builds](https://stackoverflow.com/questions/58125753/how-to-preserve-lldb-session-between-builds)

## macOS specifics

- SO, [What are the differences between .so and .dylib on macOS?](https://stackoverflow.com/questions/2339679/what-are-the-differences-between-so-and-dylib-on-macos)
