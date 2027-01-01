<!-- SPDX-FileCopyrightText: 2026 Canonique <contact@canonique.co> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Changelog

## Unreleased

- The schema of the `index.json` files is at `https://schemas.canonique.co/coding-standards/2026/12/index.json`, with the year and
  month in which it was written. The address before keeps working.
- Configuration and code examples are licensed under `0BSD` instead of `CC0-1.0`. No coding rule changes, so no code has to.
- `ADOPTING.md` covers all three standards and every language version; it told only how to adopt CoreCXX, had a short note
  on CoreC and did not mention GNUlikeC. Its list of projects names Canonique/catch3 and Canonique/tazelish.
- Examples and links name Canonique where they still named Progmasoft. No rule changes, so no code has to.

## 2026-12-21

- Initial publication of **Canonique Coding Standards** (`Canonique/coding-standards`):
  - `Canonique_CoreC_Coding_Standards` (C11 default, GNU99)
  - `Canonique_CoreCXX_Coding_Standards` (C++20 default, C++17, C++23, and new **C++26** support)
  - `Canonique_GNUlikeC_Coding_Standards` (C11 default, and new strict ISO **C99** support)
- Published JSON Schema `https://schemas.canonique.co/coding-standards-index.json` and wired all `index.json` files to it.
