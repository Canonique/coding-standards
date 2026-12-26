<!-- SPDX-FileCopyrightText: 2026 Progmasoft <support@progmasoft.com> -->
<!-- SPDX-FileCopyrightText: 2026 Canonique <contact@canonique.co> -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Adopting Canonique Coding Standards

A project adopts one of the standards by pointing to it, copying its tool profiles and writing down, once, where it
deviates. The steps are the same for all three.

## 1. Choose the standard and the language version

| Standard | For | Versions |
| --- | --- | --- |
| [Canonique CoreCXX Coding Standards](Canonique_CoreCXX_Coding_Standards/Common/PRINCIPLES.md) | C++ | [C++17](Canonique_CoreCXX_Coding_Standards/Cpp17/LANGUAGE.md), [C++20](Canonique_CoreCXX_Coding_Standards/Cpp20/LANGUAGE.md) (default), [C++23](Canonique_CoreCXX_Coding_Standards/Cpp23/LANGUAGE.md), [C++26](Canonique_CoreCXX_Coding_Standards/Cpp26/LANGUAGE.md) |
| [Canonique CoreC Coding Standards](Canonique_CoreC_Coding_Standards/Common/PRINCIPLES.md) | C | [C11](Canonique_CoreC_Coding_Standards/C11/LANGUAGE.md) (default), [GNU99](Canonique_CoreC_Coding_Standards/Gnu99/LANGUAGE.md) |
| [Canonique GNUlikeC Coding Standards](Canonique_GNUlikeC_Coding_Standards/Common/PRINCIPLES.md) | C with the layout and names of the GNU Coding Standards | [C11](Canonique_GNUlikeC_Coding_Standards/C11/LANGUAGE.md) (default), [C99](Canonique_GNUlikeC_Coding_Standards/C99/LANGUAGE.md) |

A C project takes CoreC or GNUlikeC, not both; [GNUlikeC says how the two
differ](Canonique_GNUlikeC_Coding_Standards/Common/PRINCIPLES.md). A project with C and C++ takes one standard for each
language. For C++, [the guidelines say how to choose the
version](Canonique_CoreCXX_Coding_Standards/Common/LANGUAGE.md).

## 2. Point to it

Add a short section to the project's contributing guide that names the standard and the version. For C++:

```markdown
## C++ style

C++ code follows the [Canonique CoreCXX Coding Standards](https://github.com/Canonique/coding-standards) for C++20.
`clang-format` and `clang-tidy` enforce what they can; review covers the rest.
Deviations of this project are listed below.
```

For C, name CoreC or GNUlikeC and its version in the same way:

```markdown
## C style

C code follows the [Canonique CoreC Coding Standards](https://github.com/Canonique/coding-standards) for C11.
```

A guide that names no version means the default.

Do not copy the rules into the project. A copy drifts from the standard, and two documents that disagree are worse
than one.

## 3. Copy the profiles

| File | CoreCXX | CoreC | GNUlikeC |
| --- | --- | --- | --- |
| `.clang-format` | [Profile](Canonique_CoreCXX_Coding_Standards/Common/FORMATTING.md#the-profile) | [Profile](Canonique_CoreC_Coding_Standards/Common/FORMATTING.md#the-profile) | [Profile](Canonique_GNUlikeC_Coding_Standards/Common/FORMATTING.md#the-profile) |
| `.clang-tidy` | [Profile](Canonique_CoreCXX_Coding_Standards/Common/TOOLING.md#132-the-clang-tidy-profile) | [Profile](Canonique_CoreC_Coding_Standards/Common/TOOLING.md#111-the-clang-tidy-profile) | [that of CoreC](Canonique_CoreC_Coding_Standards/Common/TOOLING.md#111-the-clang-tidy-profile), unchanged |
| compiler flags | [Flags](Canonique_CoreCXX_Coding_Standards/Common/TOOLING.md#flags) | [Commands](Canonique_CoreC_Coding_Standards/Common/TOOLING.md#112-commands) | [Commands](Canonique_GNUlikeC_Coding_Standards/Common/TOOLING.md#42-commands) |

Set the path filters of `.clang-tidy`, where it has any, to the project's directories, and put the flags into its build
files. A project with C and C++ keeps each language's profiles in the directories of that language.

The profiles are in the public domain (see [LICENSE.md](LICENSE.md)), so they can be copied under the project's own
license. Note the revision they come from in a comment at the top of each file, so a later update can be compared.

## 4. Record the deviations

Every project has a few rules of its own: a namespace root, an include prefix, a test framework, a component that must
use exceptions because its host does. List them in the contributing guide, each with its reason:

```markdown
### Deviations

- Assertion failures are reported by throwing, as the Catch2 API requires; exceptions stay inside the library
  (Errors, 7.1).
```

Within the project, its documented rule wins over the standard. An undocumented difference is not a deviation; it is
code that has not caught up yet.

## 5. Converge gradually

Existing code is not rewritten in one sweep. A file follows the standard where it is changed. A purely mechanical
change, such as applying `clang-format` to a directory or renaming a member convention, is its own pull request, never
mixed with a change in behavior, so that review and `git blame` stay useful.

## Projects that follow the standards

| Project | Standard | Where it applies |
| --- | --- | --- |
| [Canonique/catch3](https://github.com/Canonique/catch3) | CoreCXX, C++17 | its own sources, under `src/Canonique/` and `src/Progmasoft/`; code derived from Catch2 keeps its upstream style |
| [Canonique/tazelish](https://github.com/Canonique/tazelish) | CoreCXX, C++17 | all of its C++, with the deviations in [its contributing guide](https://github.com/Canonique/tazelish/blob/main/CONTRIBUTING.md) |
