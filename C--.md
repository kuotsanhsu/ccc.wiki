# C++ Features

## Unicode

- https://en.cppreference.com/w/cpp/io/vprint_unicode.html
- [Don't mix `cout` and `wcout`](https://www.reddit.com/r/cpp_questions/comments/190mzf0/unexpected_behavior_of_stdcout_following_stdwcout/)
- [Ridiculously fast unicode (UTF-8) validation](https://www.reddit.com/r/programming/comments/jewhep/ridiculously_fast_unicode_utf8_validation/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
    > So, an extension of the existing [utf-8 DFA validation method](http://bjoern.hoehrmann.de/utf-8/decoder/dfa/) but using SIMD, bit-masking, and swizzles to process multiple bytes at once.
    > 
    > Really clever trick to pack the lookup tables into individual SIMD registers... Is the code public?

    > I thought it couldn't get any better than [Bjoern Hoehrmann's UTF-8 Decoder](http://bjoern.hoehrmann.de/utf-8/decoder/dfa/), but they took it a step above. Very impressive.
- [You probably don't need to validate UTF-8 strings](https://news.ycombinator.com/item?id=40381511)

## Iterators and stream adaptors

- https://en.cppreference.com/w/cpp/io.html#Stream-based_I.2FO
- https://en.cppreference.com/w/cpp/iterator.html
- https://en.cppreference.com/w/cpp/header/iterator.html
- https://stackoverflow.com/questions/61793688/c-iterator-of-any-container-with-specific-value-type-using-concepts
- [Modern std::byte stream IO for C++](https://open-std.org/JTC1/SC22/WG21/docs/papers/2020/p2146r2.pdf)

## Error handling and exceptions

- https://en.cppreference.com/w/cpp/error/errc.html
- https://www.reddit.com/r/cpp/comments/kylb82/a_slightly_better_assert_using_c20s_stdis/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button
    - `std::is_contant_evaluated`
    - `[[warn_if_always_reached("reason")]]`
    - [The confusion with `std::is_constant_evaluated`, hopefully cleared up](https://gist.github.com/Som1Lse/5309b114accc086d24b842fd803ba9d2)
- [std::is_constant_evaluated and static_assert](https://www.reddit.com/r/cpp_questions/comments/uvf9gx/stdis_constant_evaluated_and_static_assert/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
    - `if consteval`
    - [`if constexpr (std::is_constant_evaluated())` is always true!](https://stackoverflow.com/a/68213013)
- [Tuesday Coding Tip 66 — consteval assertions](https://medium.com/@nerudaj/tuesday-coding-tip-66-consteval-assertions-719098a77306)
    - `consteval void consteval_assert(bool e) { if (!e) std::unreachable(); }`
    - `std::ignore`

## Standard C++ modules

- https://clang.llvm.org/docs/StandardCPlusPlusModules.html

## Virtual function elimination

- [Using Modern C++ to Eliminate Virtual Functions - Jonathan Gopel - CppCon 2022](https://www.youtube.com/watch?v=gTNJXVmuRRA)
- [Boost.PolyCollection](https://www.boost.org/doc/libs/master/doc/html/poly_collection/an_efficient_polymorphic_data_st.html)
- [tag_invoke](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1895r0.pdf)

## Template

- [C++20 unroll with template lambda](https://stackoverflow.com/a/68568744/16371358)
    - `f.template`
- [Perfect forwarding and universal references in C++](https://eli.thegreenplace.net/2014/perfect-forwarding-and-universal-references-in-c)

## constexpr

- [constexpr format string parsing. I am fully prepared to suffer the consequences.](https://gist.github.com/komiga/5790115)

## Misc

- `std::has_single_bit`
- `std::bit_cast`
- `std::start_lifetime_as`
- `std::as_bytes`
- `std::owner_less`
- out_ptr_t
- enable_shared_from_this
- bad_weak_ptr
- default_delete

## JSON

- [Boost.JSON](https://www.boost.org/doc/libs/latest/libs/json/doc/html/json/dom/nested_access.html)
