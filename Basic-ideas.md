Write the libraries and executables in C, but test in C++.

- https://www.gnu.org/software/libc/manual/html_node/Consistency-Checking.html

## C caveats

- [scope rules](https://www.reddit.com/r/cprogramming/comments/e9t1c5/variable_undeclared_first_use_in_this_function/)

## C coding style

- https://github.com/torvalds/linux/blob/master/.clang-format
- https://clang.llvm.org/docs/ClangFormatStyleOptions.html#examples

## Makefile

- https://www.cmcrossroads.com/article/basics-vpath-and-vpath
- [Environment variables](https://github.com/microsoft/vscode-makefile-tools/issues/123)
    - use `makefile.preConfigureScript`

### compile_command.json

- https://devblogs.microsoft.com/cppblog/makefile-tools-december-2021-update-problem-matchers-and-compilation-database-generation/#generate-compile_commands.json
- [How to get accurate diagnostics when viewing files included from external libraries?](https://github.com/clangd/clangd/discussions/2075)
- [Add separate setting to set --compile-commands-dir](https://github.com/clangd/vscode-clangd/issues/644)
- [clangd cannot figure C++ standard in STL headers in VS Code](https://github.com/clangd/clangd/discussions/2220)
- [How do I fix errors I get when opening headers outside of my project directory?](https://clangd.llvm.org/faq#how-do-i-fix-errors-i-get-when-opening-headers-outside-of-my-project-directory)
- [Header extension .h interpreted as C](https://github.com/clangd/coc-clangd/issues/40)
- [Source file chosen to infer compile commands for a header sometimes has the wrong language](https://github.com/clangd/clangd/issues/519)

## Unicode

- https://www.gnu.org/software/c-intro-and-ref/manual/html_node/Unicode-Character-Codes.html
- https://en.cppreference.com/w/c/string/multibyte.html
- https://www.gnu.org/software/gnulib/manual/html_node/The-char32_005ft-type.html
- https://www.gnu.org/software/gnulib/manual/html_node/uchar_002eh.html
- https://en.cppreference.com/w/c/language/string_literal.html
- https://encoding.spec.whatwg.org/#utf-8
- [U+FFFD Substitution of Maximal Subparts](https://www.unicode.org/versions/Unicode16.0.0/core-spec/chapter-3/#G66453)
- [Conformance clause C10](https://www.unicode.org/versions/Unicode16.0.0/core-spec/chapter-3/#G23402)

## Coredumps

- https://www.appspector.com/blog/core-dump
- https://www.baeldung.com/linux/managing-core-dumps
- https://github.com/vadimcn/codelldb/issues/24#issuecomment-287409381
- http://jackywoo.cn/analyze-core-dump-with-lldb-en/
- https://zed.dev/docs/development/debugging-crashes
- https://nullprogram.com/blog/2022/06/26/
    - __builtin_trap
    - __builtin_debugtrap
- https://werat.dev/blog/debugging-lldb-with-source-stepping/
- https://stackoverflow.com/a/74882522/16371358
    - https://developer.apple.com/forums/thread/694233#695943022
    - https://nasa.github.io/trick/howto_guides/How-to-dump-core-file-on-MacOS.html
- https://reverse.put.as/2019/11/19/how-to-make-lldb-a-real-debugger/
- https://clang.llvm.org/docs/analyzer/user-docs/Annotations.html
- `~/Library/Logs/DiagnosticReports`

```sh
lldb -c ~/Library/Logs/DiagnosticReports/test_unicode-2025-05-31-162110.ips
# Unknown core file format '/Users/gordonh/Library/Logs/DiagnosticReports/test_unicode-2025-05-31-162110.ips'
open ~/Library/Logs/DiagnosticReports/test_unicode-2025-05-31-162110.ips

cd json
lldb test_unicode ## Listing: lldb session
```

### Listing: lldb session

```log
(lldb) target create "test_unicode"
Current executable set to '/Users/gordonh/Documents/ccc/json/test_unicode' (arm64).
(lldb) r
Process 14973 launched: '/Users/gordonh/Documents/ccc/json/test_unicode' (arm64)
Assertion failed: (c == code_points[i]), function main, file test_unicode.c, line 27.
Process 14973 stopped
* thread #1, queue = 'com.apple.main-thread', stop reason = hit program assert
    frame #4: 0x00000001000005b8 test_unicode`main + 264
test_unicode`main:
->  0x1000005b8 <+264>: b      0x1000005bc    ; <+268>
    0x1000005bc <+268>: b      0x1000005c0    ; <+272>
    0x1000005c0 <+272>: ldr    x8, [sp, #0x8]
    0x1000005c4 <+276>: add    x8, x8, #0x1
Target 0: (test_unicode) stopped.
(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = hit program assert
    frame #0: 0x000000018d8cd388 libsystem_kernel.dylib`__pthread_kill + 8
    frame #1: 0x000000018d90688c libsystem_pthread.dylib`pthread_kill + 296
    frame #2: 0x000000018d80fc60 libsystem_c.dylib`abort + 124
    frame #3: 0x000000018d80eeec libsystem_c.dylib`__assert_rtn + 284
  * frame #4: 0x00000001000005b8 test_unicode`main + 264
    frame #5: 0x000000018d566b98 dyld`start + 6076
(lldb) 
```

## YAML schema

- https://github.com/redhat-developer/vscode-yaml?tab=readme-ov-file#associating-a-schema-in-the-yaml-file
- https://json-schema-everywhere.github.io/

## lldb-dap

- [2025 EuroLLVM - What is LLDB-DAP?](https://www.youtube.com/watch?v=sfJkf7U2FUg)
- User settings: `"lldb-dap.executable-path": "/Library/Developer/CommandLineTools/usr/bin/lldb-dap"`
    - `xcrun -f lldb-dap`
- [Debugging Wine with LLDB and VSCode](https://werat.dev/blog/debugging-wine-with-lldb-and-vscode/)
    - https://asciinema.org/

## std::ranges

- [How to concisely express the C++20 concept of range containing T-typed values?](https://stackoverflow.com/questions/65894358/how-to-concisely-express-the-c20-concept-of-range-containing-t-typed-values)
- [Use std::span or std::ranges::contiguous_range when wrapping C arrays in C++?](https://stackoverflow.com/questions/75665237/use-stdspan-or-stdrangescontiguous-range-when-wrapping-c-arrays-in-c)

## assert

- `__assert_fail`
- [`#define assert(c)  while (!(c)) __builtin_unreachable()`](https://news.ycombinator.com/item?id=39174294)
- https://www.reddit.com/r/cpp_questions/comments/1k0pwi6/what_is_stacktrace_used_for/
- https://learn.microsoft.com/en-us/windows-hardware/drivers/debuggercmds/time-travel-debugging-walkthrough
- [Show HN: Using C++23 `<stacktrace>` to get proper crash logs in C++ programs](https://news.ycombinator.com/item?id=36577290)
    - https://news.ycombinator.com/item?id=36608212
        > IMHO, the printf-style API is superior to the stream based API, because it can be adapted into a logging API that defers string formatting or delegates it to another thread.
    - [patching LLVM's libunwind](https://news.ycombinator.com/item?id=36578642)

## Function definitions in headers and weak linkage

- The Linux kernel header [`ip.h`](https://github.com/torvalds/linux/blob/master/include/linux/ip.h) defines `static inline` functions.
- Wikipedia, [Weak symbol](https://en.wikipedia.org/wiki/Weak_symbol)
    - clang, [`weak` and `extern_weak`](https://clang.llvm.org/docs/AttributeReference.html#weak)
    - MaskRay, [Weak symbol](https://maskray.me/blog/2021-04-25-weak-symbol)
    - StackOverflow, [Does LLVM/Clang support the 'weak' attribute for weak linking?](https://stackoverflow.com/questions/32879801/does-llvm-clang-support-the-weak-attribute-for-weak-linking)
- clang, [LTO Visibility](https://clang.llvm.org/docs/LTOVisibility.html)
- gcc, [Why is the new C++ visibility support so useful?](https://gcc.gnu.org/wiki/Visibility)

## Array size in C

- [`counted_by`, `counted_by_or_null`, `sized_by`, `sized_by_or_null`](https://clang.llvm.org/docs/AttributeReference.html#counted-by-counted-by-or-null-sized-by-sized-by-or-null)
