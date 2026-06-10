# Contributing

This document explains how to contribute to Engine².

## Table of Contents

- [Build the project](#build-the-project)
- [How to Contribute](#how-to-contribute)
  - [Creating an Issue](#creating-an-issue)
  - [Creating a Pull Request](#creating-a-pull-request)
  - [Labels](#labels)
- [Project Structure](#project-structure)
- [Commit naming convention](#commit-naming-convention)
  - [Commit structure](#commit-structure)
    - [Type](#type)
    - [Scope](#scope)
    - [Summary](#summary)
- [Codebase Structure](#codebase-structure)
- [Coding Style](#coding-style)
  - [Local Coding Style](#local-coding-style)
    - [Apply the coding style](#apply-the-coding-style)
  - [Automatic Coding Style](#automatic-coding-style)
  - [Namespace convention](#namespace-convention)
  - [Header](#header)
  - [File and folder naming](#file-and-folder-naming)
- [Code Documentation](#code-documentation)
  - [Style](#style)
  - [Online](#online)
  - [Local](#local)
    - [Dependency](#dependency)
    - [Build](#build)
    - [Access](#access)
- [AI](#ai)
- [Architecture Decisions Record (ADR) Workflow](#architecture-decisions-record-adr-workflow)
  - [Dependencies](#dependencies)
  - [Lifecycle](#lifecycle)
  - [Rules](#rules)
  - [ADR template](#adr-template)
- [Release](#release)



## Compile source code

### Clone the project

```
git clone https://github.com/EngineSquared/EngineSquared.git
cd EngineSquared
```

### Compile source code

```
xmake build -y
```

## How to contribute

You can contribute to the project in several ways. You can either report a bug, request a feature, discuss the current state of the project or request a modification from your work. To do so, you can create an issue or a pull request with your fork.

### Creating an issue

There is currently 4 kinds of issues you can create:
- Feature: if you want to suggest a feature you want in the engine / project
- Bug: if you found a possible bug or an undefined behavior you think it should be there
- Question: if there is something not clear at all, where you can't find in the documentation or you just want information like an advice or whatever not related to the project's codebase
- Blank: if those 3 previous kinds of issues doesn't correspond to the thing you want to ask

Before contributing, make sure to check if there's an existing issue for the task you want to work on.
If not, you can create an issue with the following rules:

- Name the issue with a short description
- Fill the fields asked by the template
- Add labels to the issue

### Creating a pull request

Before contributing, make sure to check if there's an existing pull request for the task you want to work on.

When you do a pull request, you have to use the following rules:

- Name the pull request exactly like your commits
- Fill the pull request with details asked in the template. You must not remove check box excepting it is clearly said. If a field is not relevant to the PR you made, don't remove it, just say "None".
- Add the core team as reviewers.
- You have to squash your commits to one commit with the number of the issue and the short description. (It should be automatic)

If the pull request is related to an issue, you have to add the issue number in the description.

If the pull request is related to a graphical feature, you have to add a screenshot of the feature in the description or a link to a video or a link to a repository with the feature.

To meet the requirements of the project, the pull request has to be approved by one member of the core team and have tests if applicable. (Look at [Testing Policies](#testing-policies) for more details)

> [!IMPORTANT]
> You need to have the whole (last) CI to pass to validate your PR.

> [!IMPORTANT]
> In the case your feature is "critical" (we don't have a definition of "critical" yet but for example, it can be a major feature), you must add "critical" label to your pull request.
> If it's a draft, it will do nothing.
> If it's a final version, it will be automatically merged only if all the core team members approve it (and all other needed CI job succeed).
> When "critical" label is added, the Core teams will automatically be added as reviewers.

### Labels
 
#### Naming Conventions
 
- **Lowercase**, hyphen-separated: `good-first-issue`, `quality of life`
- **No category prefixes** — label names are self-explanatory
- **No version or platform suffixes** — labels describe the nature of the work

| Label              | Meaning                    | Apply when...                                                          |
|--------------------|----------------------------|------------------------------------------------------------------------|
| `bug`.             | Something is broken        | You've identified a defect in existing behaviour                       |
| `build`.           | Build system work          | The change touches `xmake.lua`, compiler flags, or dependencies        |
| `chore`            | Housekeeping               | Maintenance with no runtime impact (templates, metadata, workflow)     |
| `ci`               | CI/CD pipeline             | The change is scoped to `.github/workflows/` or automation             |
| `documentation`    | Docs only                  | No executable code is touched — only prose, guides, or comments        |
| `enhancement`      | New feature or improvement | Something that didn't exist before, or a significant extension         |
| `good-first-issue` | Beginner-friendly          | Maintainers only — well-scoped, no deep architecture knowledge needed  |
| `quality of life`  | Developer ergonomics       | Reduces friction without adding core features; pair with `enhancement` |
| `refactor`         | Internal restructuring.    | Same behaviour, better implementation                                  |
| `test`             | Test suite work.           | Adding, fixing, or wiring up tests                                     |
 
Labels can be combined when genuinely applicable (e.g. `bug` + `refactor`, `ci` + `test`, `enhancement` + `quality of life`).
  
#### Who Applies Labels
 
_Maintainers_ own label creation, triage, and final assignment.
 
_Contributors_ can suggest labels in the issue body or a comment — but should not create new labels without prior discussion.

## Project structure

Currently, the project contains 2 main parts: the engine squared core and plugins, respectively located in `./src/engine` and `./src/plugin`.
The core contains the minimal code to have a working engine. The plugins contain the code for the plugins that can be added to the engine. The plugins are part of the engine that is used for a specific purpose.

## Commit naming convention

### Commit structure

```
<type>(<scope>): <short summary>
  │       │             │
  │       │             └─⫸ Summary in present tense. Not capitalized. No period at the end.
  │       │
  │       └─⫸ Commit Scope
  │
  └─⫸ Commit Type: build|ci|docs|feat|fix|perf|refactor|test|chore
```

The `<type>` and `<short summary>` fields are mandatory, the `(<scope>)` field is optional.

#### Type

Must be one of the following:

* **build** : Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
* **ci** : Changes to our CI configuration files and scripts (examples: CircleCi, SauceLabs)
* **docs** : Documentation only changes
* **feat** : A new feature
* **fix** : A bug fix
* **perf** : A code change that improves performance
* **refactor** : A code change that neither fixes a bug nor adds a feature
* **test** : Adding missing tests or correcting existing tests
* **chore** : Chore changes (update .gitignore, dependencies, etc.)

#### Scope

The scope should be the plugin / core related to the feature involved in the commit.

Here are some examples:

* Core
* Physics
* Graphic
* NativeScripting

#### Summary

Use the summary field to provide a succinct description of the change:

* use the imperative, present tense: "change" not "changed" nor "changes"
* don't capitalize the first letter
* no dot (.) at the end
* must be in English

> [!IMPORTANT]
> We a CI that check if your commit message is correct. If it's not, you will have to change it before pushing your code.

## Codebase Structure

### Source Directories

You can find all the source files inside `/src` directory and this is split into 3 different directories: `engine`, `plugin` & `utils`.

#### `engine`

This directory contains all core elements for the engine to work properly. As a key value of the project, this part should remain as small as possible to avoid having too much complexity and rigidity. If possible, all features should be made with `plugin`s.

#### `plugin`

This directory contains all `plugin`s of the engine. Those plugins must all have the same layout structure:
- `examples` directory should contain a list of example folders with `xmake.lua` file inside that compile into executable binaries.
- `src`: all source files related to the implementation of the plugin. All of them are optional depending on their content (avoid empty directories)
  - `component`: all files related to `component`s
  - `event`: all files related to `event`s
  - `exception`: all files related to `exception`s
  - `plugin`: plugin class files
  - `resource`: all files related to `resource`s
  - `scheduler`: all files related to `scheduler`s
  - `system`:  all files related to `system`s
  - `utils`: everything else
  - `...`: if there is any other kind of directory necessary or cleaner, feel free to add one and explain it in the PR. You should also add it in the `xmake plugin` task and the template.
- `tests`
  - `main.cpp`: gtest main file
  - `...`: add any .cpp test file here
- `xmake.lua`

You can find the template of plugins inside `/tools/xmake/plugins/template`.

#### `utils`

Everything in this directory is used near or far in multiple locations in the codebase, from core of the engine to any kind of plugin. 

## Coding style

To have a consistent codebase, we follow a coding style. This coding style is enforced by clang-format. You can find the configuration file in the root of the project.

### Local coding style

1. Download clang-format from [here](https://releases.llvm.org/download.html) or from [Github](https://github.com/llvm/llvm-project/releases/latest)
2. Add the clang-format executable to your PATH

#### Apply the coding style

You can use the following command to apply the coding style to the project:

```bash
xmake format
```

And if you want to run format only on one file you can run:

```bash
xmake format f Foo.cpp Bar.hpp Fuzz.inl
```

For more informations, type `xmake format -h`

### C++ files

As the codebase is mainly c++ code, some choices are made to ensure the consistency across the codebase. 3 kind of c++ can be found: ".cpp", ".hpp" and ".ipp".

For ".cpp" and ".hpp" those are just global convention made by c++ community. For the usage of ".ipp" files, you can check a [this issue](https://github.com/EngineSquared/EngineSquared/issues/526) to understand why we're using it for inline and templates implementation.

### Namespace convention

As we are using C++, we have to use namespaces. The namespace should define precisely what the file is about. For example, if you have a `.hpp` that contains all the math functions, you should put it in the `math` namespace like:

```cpp
namespace Math {
  // Your code here
}
```

and in the `.cpp` file, you should put it in the same namespace as:

```cpp
namespace Math {
ReturnType ClassName::FunctionName() {
  // Your code here
}
}
```

> [!WARNING]
> Don't put local namespace in the `.cpp` file like:
> ```cpp
> ReturnType Math::ClassName::FunctionName() {
>   // Your code here
> }
> ```

#### Kinds

In Engine², you can have a lot of different kind of data that you can use as a suffix of namespaces, here is some namespaces that you can use to make your implementations:

- `Component`
- `System`
- `Resource`
- `Plugin`
- `Utils` (which is kinda delicate as it's often a dump for everything)
- `Exceptions`
- ...

Then, for example, if you want to implement a component in a "foo" plugin, you should have this in the `.hpp` file:
```cpp
...
namespace Foo::Component {
...
} // namespace Foo::Component
```

### Headers

You should not put header guards at the beginning of the files. If you find some, it may be a relic of old coding style in the project, and you are free to remove it.

### Constructors

Class and struct constructors must use `{}` initializers instead of `()`. In a few very specific cases, using () is still allowed.

### File and folder naming

Source and header files should be named with PascalCase convention like `FooBar.hpp` or `FooBar.cpp`.

Folder names should be named with dash-case convention like `./foo-bar/`.

### Type naming

Any kind of type in the engine should be the most explicit possible, no "nbr" for "number", no "lib" for "library", no "ctx" for "context". Everything should be the most understandable.

Some exceptions can be made/found in the code base like "Id", "src" or "utils" but they are some very specific cases.

## Code Documentation

### Style

Some rules have been established to ensure the stability and consistency of code documentation across the codebase. Here is an exhaustive list:

- Documentation must be written using `///`, not other formats such as `//!` or `/** */`.

> [!NOTE]
> If you find documentation that is not aligned with this, it may be a relic of old rules in the project, and you are free to update it.

> [!TIP]
> Here is common Doxygen tags you should use when writing code: `@struct`, `@class`, `@brief`, `@param`, `@tparam`, `@return`, `@see`

### Online

If you want to look at the technical documentation of the project online, you can look at this website: https://enginesquared.github.io/EngineSquared/

### Local

#### Dependency

If you are looking to check the local built documentation, you must install dependencies before with:
```
xmake require -yvD 669aeeefca743c148e2d935b3d3c69535c7491e6
```

#### Build

Then after having dependencies installed, you can build the documentation with:
```
xmake build_documentation
```

#### Access

Then you can access it through the file `docs/doxygen/html/index.html`

## AI

Code should be 100% written by hand. You can use any kind of AI research to understand concepts and find solutions to your problem, but no code should be made or copied / pasted by AI. We know that AI is a tool that helps produce stuff, but code is something that AI doesn't do well at a large scale with a very specific context. A lot of outcomes can be found by not using AI at all:

- If we write too much code to do the same stuff, it means we should think about factorizing it. When using AI, we don't feel the frustration of doing the same stuff multiple times.
- We can think of stuff we want to implement but not how. AI will give you the easiest way to implement it; sometimes it will use specific tools to do it, but still, the implementation idea will stay small for the context of the project. If we try to adapt the goals of the prompt to have a bigger context of implementation, it will still lack of context as the project has a very singular one.
- When writing anything, specifically documentation, with AI and reading it as an external user, it gives a feeling of non-consideration for us. It feels like it is here to fill some problems (for users).
- By making a PR without AI, it creates a self-QA loop and scrutinizes what we are submitting.
- We learn better when writing code by ourself. That's maybe not an "industrial" way to create code, but as a teacher, I think that everyone should learn by doing work. We should improve ourself by doing what we love to do. At term, we want to have curious, innovative people loving what they do working with Engine Squared.

At the current state of the art, AI is not a viable solution for a project of this kind (very technical for plenty of kinds of users, including very technical ones). A big notion can be found here: criticism. We want people that have criticism in their mind, thinking about how things should work in a specific context. Sadly AI is not a critic at all in the majority of cases.

But some cases can be found where AI is just a gain of time without degrading the quality of the codebase or even improving it. Those cases happen when we don't specifically need smart people but rather just someone that can produce code quickly.

- One of these cases is the "outcomes" of refactoring. When you need to change one variable name a hundred or a thousand times in the codebase.
- A second case is when we don’t find a good explanation of a specific concept; then in this case it can be optimal to ask an LLM to explain some concepts to us.
- As we're currently not using a TDD method to develop Engine², unit tests are mainly non-regression tests. In this case we could implement tests to save the state of the project. But still, we suggest not using AI for tests because of the previous reasons to not use it.
- We can also use AI to do a review of our code. Still, this will ask us to have criticism about AI suggestions but most of the time, those are beneficial to the codebase.
- When working on task or thinking of something like a new feature (big or not), it can also be a good use-case to use LLM to challenge ourself with the way we are thinking and it can also extend our vision of it.


## Architecture Decisions Record (ADR) Workflow

Each ADR in `docs/decisions/` maps to a GitHub Issue and (eventually) a PR.
Apply these rules every time work touches an ADR.

### Dependencies

The `depends_on` / `required_by` fields form a DAG that defines implementation order.

**Rule:** an ADR may only move to `in-progress` once all its `depends_on` entries are `completed`.

When writing or modifying an ADR:
1. Set `depends_on` to every ADR whose completion is a prerequisite.
2. Add this ADR to `required_by` on each of those dependency ADRs (symmetric relation).
3. Update the dependency table and implementation order in `docs/adr/README.md`.

### Lifecycle

| Status        | When to set it                                                    |
|---------------|-------------------------------------------------------------------|
| `todo`        | ADR written, work not yet started                                 |
| `in-progress` | Branch created / work begun                                       |
| `completed`   | PR merged to `main`                                               |
| `abandoned`   | Decision dropped — add an `## Abandonment` section explaining why |

### Rules

- Starting work: set `status: in-progress`, create the GitHub Issue if absent, fill `github_issue` + `github_issue_url`.
- Opening a PR: fill `pr` + `pr_url`, add `Closes #<github_issue>` in the PR body so GitHub auto-links it.
- PR merged: set `status: completed`.
- Work dropped: set `status: abandoned`, add an `## Abandonment` section with the reason.

### ADR template

See [`adr-template.md`]() for the canonical structure to use when creating a new ADR.

## Release

When writing a new release you should follow some rules.

- When writing the title, use the [Semantic Versioning](https://semver.org).
- For the content, use the GitHub release generator an then update it with this:
  - (Optional) Add a description of the release for what is the major stuffs added just after "What's Changed"
  - Split PRs depending on their types (docs, feat, test, etc.) and add emojis like this: 
    - 📝 Documentation
    - ✨ Feature
    - 🐛 Fix
    - ✅ Test
    - ♻️ Refactor
    - 🛠️ Build
    - 🐙 CI
    - 📈 Perfomance
    - 🧼 Chore
  - Add an emoji (👥) before "New Contributors".
