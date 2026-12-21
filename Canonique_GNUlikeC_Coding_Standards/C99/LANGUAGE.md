<!-- SPDX-FileCopyrightText: 2026 Canonique <contact@canonique.co> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# C99

C99 is for a project that follows Canonique GNUlikeC Coding Standards and must compile as strict ISO C99, with no GNU
extensions. A C99 project follows every chapter of [Common](../Common/PRINCIPLES.md) and the portable subset of
[CoreC Language](../../Canonique_CoreC_Coding_Standards/Common/LANGUAGE.md), with the C11-only rules adjusted below.

## Building

- **Code compiles with `-std=c99 -pedantic-errors`**, next to the warnings of
  [Tooling](../Common/TOOLING.md#42-commands).
- **No GNU extensions**: no statement expressions, no `__typeof__`, no nested functions, no `__attribute__`, no
  zero-length arrays, no `{}` as an empty initializer. Use `{ 0 }` for zero-initialization.
- **`#pragma once` and `extern "C"`:** if strict ISO C99 portability without `#pragma once` is required by a target
  compiler, use traditional `#ifndef` / `#define` / `#endif` include guards; `extern "C"` remains behind
  `#ifdef __cplusplus`.
- **No compiler is required.** Code that only one compiler accepts is a defect.

## Differences from C11

Where [C11](../C11/LANGUAGE.md) uses a C11-only keyword or header, a C99 project writes the ISO C99 equivalent:

| C11 | C99 |
| --- | --- |
| `_Static_assert (cond, "msg")` | a negative-array-size compile-time check macro (e.g. `typedef char assert_name[(cond) ? 1 : -1]`) |
| `_Atomic (Type)` and `<stdatomic.h>` | platform synchronization primitives (POSIX mutexes or Win32 critical sections) behind an internal wrapper |
| `_Thread_local` | avoid thread-local storage in portable C99; pass explicit context structs instead |
| `_Alignas` / `_Alignof` | union with `max_align`-equivalent standard types (`double`, `long double`, `void *`, `uintmax_t`) |
| `_Generic` | distinct typed functions with clear type suffixes |
| `_Noreturn` | document non-returning behavior in the function comment and return or abort cleanly at call sites |
| `<threads.h>` | POSIX `<pthread.h>` or Windows threads behind an internal portability header |
| Anonymous structs and unions | named inner structs and unions |
