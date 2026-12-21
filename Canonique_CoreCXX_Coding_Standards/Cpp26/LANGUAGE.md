<!-- SPDX-FileCopyrightText: 2026 Canonique <contact@canonique.co> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# C++26

C++26 is for an application, or a library used inside one product, whose pinned toolchain implements every C++26
feature the project uses, in the compiler and in the standard library. A C++26 project follows every chapter of
[Common](../Common/PRINCIPLES.md), every rule of the [C++20](../Cpp20/LANGUAGE.md) and [C++23](../Cpp23/LANGUAGE.md)
pages, and the rules below, which use what C++26 adds.

## Building

- The compiler flag is `-std=c++26` (or `-std=c++2c` while the pinned compiler uses the draft flag), and
  `/clang:-std=c++26` with `clang-cl`, next to the [flags](../Common/TOOLING.md#flags) every project uses.
- The [clang-format profile](../Common/FORMATTING.md#the-profile) says `Standard: Latest`.
- No compiler extensions: `-Wpedantic` is on.
- A feature the pinned standard library does not implement yet is not used, even when the compiler accepts it. Raising
  the pin to get one is its own change, as [Versions](../Common/TOOLING.md#134-versions) says.

## Language and safety

- **Placeholder variables (`_`):** use `_` for deliberately ignored structured-binding elements and RAII lock guards
  instead of invented dummy names (`unused`, `guard1`).
- **`= delete("reason")`:** give a short, plain reason when deleting a function or overload so diagnostics explain the
  alternative.
- **Pack indexing (`T...[N]`, `args...[N]`):** replace recursive template metaprogramming or `std::get<N>(std::forward_as_tuple(...))`
  when indexing a parameter pack directly.
- **`constexpr` structured bindings and `static_assert` messages:** use compile-time formatted `static_assert` messages
  where they clarify a failed invariant.
- **Erroneous behavior for uninitialized locals:** still initialize every local explicitly, as
  [Language](../Common/LANGUAGE.md) requires; do not rely on erroneous-behavior zeroing as a default value.

## Library

- **`std::inplace_vector<T, N>`:** for a small, bounded-capacity sequence that must not allocate on the heap.
- **`std::function_ref`:** for a non-owning callback parameter that is invoked synchronously and not stored past the
  call, in place of `const std::function<...>&` or an unconstrained template parameter when ABI or compile time matters.
- **`std::copyable_function`:** for an owning, copyable stored callback, beside `std::move_only_function`.
- **`std::saturation_add`, `std::saturation_sub`, `std::saturation_mul`, `std::saturation_div`, and `std::saturate_cast`:**
  for saturating integer arithmetic instead of hand-written clamping branches.
- **`std::debugging` (`std::breakpoint_if_debugging`):** only inside assertion failure hooks, never in production logic.

## Not used

| Feature | Instead |
| --- | --- |
| `import std;` and C++ modules | headers, until the build system and pinned toolchains support modules uniformly |
| Reflection (`^^`, splicers) | explicit code generation or straightforward templates until the pinned toolchain and static analyzers support it cleanly |
| Contracts (`pre`, `post`, `contract_assert`) | the project's assertion macros until contract evaluation semantics are pinned project-wide |
