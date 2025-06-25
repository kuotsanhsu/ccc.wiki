## Coding style and readability

For coding style, follow Linus's many practical considerations for C. These don't apply to C++/Rust/Lean4, so try to write the most commonly read code in C.
- 80 columns for C code.
- Indent with tab and use a tabsize of 8.

The real test of code readability is whether you can work out the implications of the code just by reading it in plain text as dumped directly into the terminal with `cat`; not camel-case/whatever-case nor syntax highlighting nor OOP rituals. The Spring framework is the antithesis to readability. Dynamically-typed languages are also unfavorable in this sense.

## Design patterns

Don't fool yourself with decoupling/separation-of-concerns when things are essentially tightly coupled. Two entangled particles separated by a light year are still coupled. Their separation merely conceals their entanglement. What is essential cannot be cheaply overcome. As if coming up with the name *dark matter* resolves gravitional effects unaccountable by general relativity.

Strongly favor *structured programming*.
- The concept of structured programming is rarely relevant these days, as assembly language is probably the only unstructured programming language that programmers know of nowadays.
- Don't write assembly *on first try*. Of course, as an optimization done *maturely*, assembly is very feasible: [GMP](https://gmplib.org/manual/Assembly-Coding).
- C/C++/Fortran still has the `goto` keyword. Fortran even supports computed-goto; pedantically speaking, GCC allows C code to use [labels as values](https://gcc.gnu.org/onlinedocs/gcc/Labels-as-Values.html). In C proper, there also exists `setjump`/`longjump`; GCC further supports [nonlocal gotos](https://gcc.gnu.org/onlinedocs/gcc/Nonlocal-Gotos.html). Use them as last resorts. However, I can think of 2 cases in C that still shows the usefulness of `goto`.
    1. Breaking from a nested inner loop to an outer loop.
    2. Imitating RAII by placing destructor logic (freeing memory, closing a file descriptor, releasing a lock) at the end of a function, give it a label, and goto the label.
- Don't attempt Duff's device for no good reason. An exception could possibly be made for [*Coroutines in C*](https://www.chiark.greenend.org.uk/~sgtatham/coroutines.html) by Simon Tatham.

Align manual memory management patterns as closely as to Rust and garbage collected languages.
- Linear logic analysis. Rust uses affine logic under-the-hood which can be improved.
- Use arenas/bumpalloc as a first step. Given enough time, learn the patterns used by JVM, D, and Go.
- [Counting Immutable Beans: Reference Counting Optimized for Purely Functional Programming](https://arxiv.org/abs/1908.05647)

Have a data-oriented programming mindset but don't be dogmatic about it.
- [Andrew Kelley Practical Data Oriented Design (DoD)](https://www.youtube.com/watch?v=IroPQ150F6c)
- [Carbon Language Successor Strategy: From C++ Interop to Memory Safety - Chandler Carruth - CppNow 23](https://www.youtube.com/watch?v=ZI198eFghJk)
- [CppCon 2014: Mike Acton "Data-Oriented Design and C++"](https://www.youtube.com/watch?v=rX0ItVEVjHc)

Have a functional programming mindset but don't be dogmatic about it.
- Avoid side-effects if possible: pure functions
- Compose side-effects with Monads or [algebraic effects](https://github.com/ocaml-multicore/ocaml-effects-tutorial)
- Erlang/BEAM/OTP
- Chris Okasaki, *Purely functional data structures*

Have an object-oriented programming mindset but don't be dogmatic about it.
- Avoid shallow ecapsulation: Java getter/setter via Lombok. In C++, `std::pair` has public fields; you don't see `getFirst()` nor `getSecond()` defined in `std::pair`.
- Avoid inheritance (unless absolutely beneficial): [Circle is not an ellipse](https://isocpp.org/wiki/faq/proper-inheritance#circle-ellipse). The only place in the C++ standard library (STL) that you will ever see inheritance is `<iostream>`. There is absolutely no need to be so religious as Java that you don't even get free functions; why on Earth do I have to define a static method of a single-use class to get a free function?

Have an event-based/reactive/concurrent programming mindset but don't be dogmatic about it.
- Quite often, you will find that strictly sequential code have better performance because asynchrony requires noticeable runtime overhead (more noticeable than GC pauses?), and asynchrony almost always implies cache invalidation which goes against data-oriented programming.
- More fundamentally, most things cannot be made *embarrassingly parallel*. Thus, look out for Amdahl's law.
- Also, whenever you see mutexes/semaphores, you must be reminded of the sequential nature of things. In this case, contention is bound to happen. Can you guarantee that there are no deadlocks, starvation, race conditions, overfilled buffers, nor cache stampeding? Do you know [lockless algorithms](https://lwn.net/Articles/844224/), TLA+, queueing theory, and exponential backoff? Can you perform
real-time scheduling analysis?
- When it comes to reactive, I don't mean the React web framework. Instead, read the HTML standard on [event loops and queue tasks](https://html.spec.whatwg.org/multipage/webappapis.html#event-loops) so that you can do it properly yourself. Even [TCL's event loop](https://wiki.tcl-lang.org/page/Tcl+event+loop) is a better idea than React.
- Still Erlang/BEAM/OTP
- Hardware description languages (HDL): SystemVerilog, VHDL
- coroutine
- io_uring (safety considerations?). The real performance gain is from significantly reduced number of syscalls and fewer data copies. The async pattern in the user space logic will basically be the same as for epoll.
- Frank Thomson Leighton, *Introduction to Parallel Algorithms and Architectures: Arrays, Trees, Hypercubes*

## Tracing

Do precise tracing and attach a tracer when required instead of plain-text free-form logging. Only do text-based logging as a last resort. A good example is the [Linux Tracing Technologies](https://docs.kernel.org/trace/index.html).

Apply rigorous statistical methods to actively combat cognitive biases and get to the actual truth if there is such a thing. At the very least, we should be aware of Simpson's paradox and the like.

- Profiles
    - timing
    - memory consumption
    - security profiles: seccomp, SELinux, Linux namespaces, C++ profiles proposed by Bjarne Stroustroup
- Coverage
    - gcov
    - llvm-cov
- Profile-guided optimization
    - perf
    - gprof-ng
- strace, ltrace, ftrace, eBPF, etc.

## Debugging

- Make `assert` debugger friendly.
    - Systematically replace `assert` with `__builtin_trap` or `__builtin_unreachable`?
- Allow asserts to clean up like in catch-finally/RAII and continue program execution, i.e. don't abort on assertion failure otherwise we'll have to build many small test programs.
    - Next step: use linker scripts to piece test programs into one big binary? Can we do better than `target_link_libraries(GTest::gtest_main)`?
- coredumps: post-mortem debugging
    - [Remote Post-mortem coredump analysis without having exact debug symbols for shared system libraries](https://stackoverflow.com/q/4329986/16371358)
    - unwind descriptors
- Customize unwinding (libunwind)?
    - ASK HN clickhouse comment for lightweight and precise stacktraces.
    - Can we resume execution after a `utf8_getc` failure is propagated through `json_parse`?
    - Poor men's coroutine? Can we even debug coroutines?
- separate debug info
    - faster link time and better program distribution story
    - gdb: https://sourceware.org/gdb/current/onlinedocs/gdb.html/Separate-Debug-Files.html
    - gsplit-dwarf
        - [DWARF Extensions for Separate Debug Information Files](https://gcc.gnu.org/wiki/DebugFission)
        - clang not emitting debug information with gsplit-dwarf option without -g option [55418](https://github.com/llvm/llvm-project/issues/55418)
         - [how to use strip in conjunction with split-dwarf?](https://stackoverflow.com/questions/69368754/how-to-use-strip-in-conjunction-with-split-dwarf)
    - guix
        - [separate Debug Info](https://guix.gnu.org/manual/en/html_node/Separate-Debug-Info.html)
    - https://news.ycombinator.com/item?id=36848532
        >  I build everything with debugging symbols (albeit in a separate debuginfo downloadable), and debug messages can be turned on at any time.
- valgrind and sanitizers
    - [Memory error checking in C and C++: Comparing Sanitizers and Valgrind](https://developers.redhat.com/blog/2021/05/05/memory-error-checking-in-c-and-c-comparing-sanitizers-and-valgrind)
    - [callgrind](https://news.ycombinator.com/item?id=36834966)
- memory sanitizer (MSan)
    - [MemorySanitizerLibcxxHowTo](https://github.com/google/sanitizers/wiki/MemorySanitizerLibcxxHowTo): Also see
        - A [Dockerfile](https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-c/blob/master/.github/msan-tester.Dockerfile) with libc++ and several other library built with MemorySanitizer instrumentation.
        - Chromium project maintains [docker files](https://www.chromium.org/developers/testing/memorysanitizer#TOC-Running-on-other-distros-using-Docker) with a large list of system libraries built with MemorySanitizer.

## Testing

- Lint with clang-tidy. If necessary, write custom rules.
- testing like how doctest do it: [Mix Tests and Production Code With Doctest - Implementing and Using the Fastest Modern C++ Testing Framework](https://www.youtube.com/watch?v=eH1CxEC29l8)
- test against different compilers
    - different versions of gcc
    - different versions of clang
    - different compiler flags
    - different C/C++ versions: `-std` compiler option
- test against different linkers
    - ld, gold, lld, mold
    - [wild](https://news.ycombinator.com/item?id=42814683)
- test against different standard C libraries
    - different versions of libc
    - musl
    - [The LLVM C Library](https://libc.llvm.org/)
- test against different standard C++ libraries
    - different versions of libstdc++
    - libc++
- test against different malloc
    - There is rumor that musl malloc has poor performance.
    - mimalloc seems to be very good: used by slang (a systemverilog parser) and Lean4
    - jemalloc, tcmalloc, etc.
- testing C using other languages
    - Directly include headers in C++.
    - Python binding: CPython or PyPy-cffi
    - TCL binding: similar to sqlite
    - Rust?
- build with [wasm-sdk](https://github.com/WebAssembly/wasi-sdk)
    - Refactoring code to work also in a self-hosted/semi-hosted environment will definitely improve design, eliminate allocations, and eliminate syscalls.
- fuzzing
- property based testing
    - Software Foundations, Volume 4: [QuickChick: Property-Based Testing in Coq](https://softwarefoundations.cis.upenn.edu/qc-current/toc.html)
- formal methods
    - Rocq/Coq
        - Software Foundations, Volume 5: [Verifiable C](https://softwarefoundations.cis.upenn.edu/vc-current/toc.html)
    - Lean4
        - Modelling
        - FFI
        - Property based testing
    - Why3, Z3
    - Frama-C
    - Linear logic, Prolog
    - TLA+
    - Ada/SPARK

## Projects to study

- [doctest](https://github.com/doctest/doctest)
- Lean4
- sqlite
- LLVM
- GCC
- GNU binutils
- glibc
- Linux kernel
- git
- redis
- postgres
- CompCert
- sel4
- typescript-go
