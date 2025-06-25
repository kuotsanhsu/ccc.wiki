- [Arbitrary-sized Integers in C23](https://blog.tal.bi/posts/c23-bitint/)
- [C23 template](https://www.reddit.com/r/C_Programming/comments/1cmqqgw/c23_makes_errors_awesome/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
- https://en.wikipedia.org/wiki/C23_(C_standard_revision)#Constants
    > Add `wb` and `uwb` integer literal suffixes for `_BitInt(N)` and `unsigned _BitInt(N)` types, such as `6uwb` yields an `unsigned _BitInt(3)`, and `-6wb` yields a signed `_BitInt(4)` which has three value bits and one sign bit.
- https://stackoverflow.com/a/71848927
    > As of c++20, you can now copy objects that have one or more const member objects by defining your own copy-assignment operator.
- [Growing Immutable Value](https://martin-moene.blogspot.com/2012/08/growing-immutable-value.html)


Hypothetically, can the lifetime of local variables in the body of a do-while loop be extended to the conditional expression?
```cpp
do {
    int x;
} while (x); // Looks good.

std::mutex m;
do {
    const std::lock_guard lock(m);
} while (true); // Looks fishy; should already be unlocked.
```

- highest bit set: for 32 bits, use [de Bruijn multiplication](https://stackoverflow.com/a/31718095).

- C++ string literal concatenate
    - https://stackoverflow.com/a/75866219
    - https://stackoverflow.com/a/72510788
- Raw I/O
    - https://viewsourcecode.org/snaptoken/kilo/index.html
    - https://xn--rpa.cc/irl/term.html
    - https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797
    - https://invisible-island.net/xterm/ctlseqs/ctlseqs.html
    - https://man.freebsd.org/cgi/man.cgi?query=screen&apropos=0&sektion=4&manpath=FreeBSD+5.4-RELEASE&format=html
- [RFC: Enforcing Bounds Safety in C (-fbounds-safety)](https://news.ycombinator.com/item?id=36068619)
    - [Microsoft SAL](https://learn.microsoft.com/en-us/cpp/code-quality/understanding-sal?view=msvc-170)
- [Implementation plans for `-fbounds-safety`](https://clang.llvm.org/docs/BoundsSafetyImplPlans.html)
    - [C++ Buffer Hardening](https://discourse.llvm.org/t/rfc-c-buffer-hardening/65734)
- [List of ANSI color escape sequences](https://stackoverflow.com/a/33206814)
    - ECMA-48

## Pastebin

Try viewing the code snippets in VSCode using clangd.

```cpp
int main() {
  struct tight {
    _BitInt(6) src_shift : 6;
    _BitInt(6) dst_shift : 6;
  };
  constexpr _BitInt(6) shift = 1;
  static_assert(_BitInt(6){-1} == int{-1});
  using Shift = unsigned _BitInt(6);
  static_assert(Shift{0} == Shift{0x3f});
  static_assert(Shift{0} - Shift{0x3f} == -63);
  static_assert(-1 / 8 == 0);
  static_assert(-2 / 8 == 0);
  static_assert(-8 / 8 == -1);
  static_assert(-1 % 8 == -1);
  static_assert(-2 % 8 == -2);
  static_assert(-8 % 8 == 0);
  Shift s = -1; // DANGER: should warn about implicit conversion. Is there a linter check for this?
  Shift s{-1};
}
```
