# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## ⚠️ Current state: empty repository

As of this file's creation, **`golf-game` contains no application code** — it is a
freshly-initialized git repository. The sections below marked _(to fill in)_ are
placeholders. When real code lands, update this file to describe the actual
structure, stack, and workflows rather than leaving the placeholders.

> **For the assistant:** Before answering questions about "the codebase," verify
> what actually exists (`git ls-files`, directory listing). Do not describe an
> architecture that isn't present. When you add the first real code, revisit
> every _(to fill in)_ section here.

## Project overview

`golf-game` — a golf game project (details TBD).

- **Purpose / scope:** _(to fill in)_
- **Target platform(s):** _(to fill in — e.g. web, desktop, mobile)_
- **Language & runtime:** _(to fill in)_
- **Key frameworks / libraries:** _(to fill in)_

## Repository structure

_(to fill in once code exists. Document top-level directories and what lives
where, e.g. `src/`, `assets/`, `tests/`.)_

```
.
├── .git/
└── CLAUDE.md
```

## Development workflow

### Setup

_(to fill in — how to install dependencies and run the project locally.)_

### Common commands

_(to fill in — build, run, test, lint, format. List the exact commands once a
package manager / build tool is chosen.)_

| Task   | Command            |
| ------ | ------------------ |
| Install | _(to fill in)_    |
| Run     | _(to fill in)_    |
| Test    | _(to fill in)_    |
| Lint    | _(to fill in)_    |
| Build   | _(to fill in)_    |

### Testing

_(to fill in — test framework, where tests live, how to run a single test.)_

## Git & contribution conventions

- **Default/integration branch:** _(to fill in once the first branch is pushed.)_
- **Branching:** Develop on feature branches; do not commit directly to the
  integration branch. Use descriptive branch names.
- **Commits:** Write clear, present-tense, descriptive commit messages that
  explain the "why," not just the "what."
- **Pull requests:** Open a PR for review before merging. Keep PRs focused and
  reasonably scoped. Do not create a PR unless it's explicitly requested.
- **Before committing:** Run the project's lint/test commands (once they exist)
  and ensure they pass.

## Conventions for AI assistants

- **Keep this file current.** When you change the structure, tooling, or
  workflow, update the relevant section here in the same change.
- **Match the surrounding code.** Once code exists, mirror its style, naming, and
  patterns rather than introducing new conventions.
- **Verify before asserting.** Check the actual files before describing behavior;
  prefer reading the code over assuming.
- **Scope discipline.** Make the requested change and avoid unrelated edits.

---

_Last updated: 2026-06-04 — repository was empty at the time of writing._
