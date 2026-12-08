---
name: conventions
description: Use when committing, writing a commit message, deciding where a workflow artifact belongs, numbering an optional spec, or checking which GitHub CLI features a workflow may rely on.
---

# Repository conventions

## GitHub CLI

Plus Ultra requires **GitHub CLI 2.94.0 or newer**, which introduced native Issue hierarchy
(`gh issue create --parent`, `gh issue edit --add-sub-issue`, and the `parent`, `subIssues`, and
`subIssuesSummary` JSON fields).

Before the first GitHub write in a workflow, check `gh --version`. Below 2.94.0, stop and say:

```
Plus Ultra requires GitHub CLI 2.94.0 or newer; found <version>. Upgrade gh and retry.
```

Do not fall back to GraphQL to emulate a missing hierarchy capability.

The `gh stack` extension is optional. Use it when installed to group stacked pull requests; without
it, a pull request based on another pull request's branch is still a valid stack.

## Where artifacts live

| Artifact | Location | Committed |
| --- | --- | --- |
| Product brief | `docs/product.md` | yes |
| Charter, when approved | `docs/charter.md` | yes |
| Project design brief, for a product with a UI | `DESIGN.md` at the root | yes |
| UI journey, for a product with a UI | `designs/journey.html` | yes |
| Work items | GitHub Issues | n/a |
| Epic intent | `## Intent` in the Epic's body, per [`issue-sections.md`](./references/issue-sections.md) | n/a |
| Refinement decisions | `## Decisions` in a refined Issue's body, per [`issue-sections.md`](./references/issue-sections.md) | n/a |
| Optional technical spec | `specs/NNN-slug.md` | yes |
| Optional design reference | Issue comment, `designs/`, or a link | as convenient |
| Plans, notes, scratch work | `.context/` | **no** |
| Durable project documentation | `docs/` | yes |

The design brief follows the [Google Labs `DESIGN.md`
convention](https://github.com/google-labs-code/design.md): Plus Ultra owns when it is created and
how it changes, that external format owns its structure.

Ensure `.gitignore` contains `/.context/` before writing anything there. A plan belongs there, not in
the repository's documentation.

Specs are optional. Number them with a zero-padded three-digit prefix, never reuse a number, and
take the next number from the highest existing one. There is no draft/approved/superseded
lifecycle: a committed spec is the current contract, and the Issue owns work state.

## Engineering principles

[`references/engineering-principles.md`](./references/engineering-principles.md) holds the design
principles for judging structure. Load it only when the changed surface materially involves business
rules, architecture, persistence, external integrations, or side-effect isolation. Ordinary small
and local changes do not need it, and it never mandates a folder layout.

## Before committing

Verify before every commit: run the project's checks that cover what changed (tests, typecheck,
lint, or build, as the project exposes them) and commit only when they pass. Intermediate commits
may scope checks to the changed area; a change to prose or images alone needs none. Never commit
over a failing check without saying so. CI is the backstop for what escapes local verification,
not a substitute for it.

## Commit messages

Every commit follows [Conventional Commits](https://www.conventionalcommits.org), because release
tooling derives versions and changelogs from history.

```
type(scope): subject

[optional body explaining why]

[optional footer: BREAKING CHANGE: …, Refs: #12, Closes #12]
```

- **type** — `feat` (minor), `fix` (patch), `perf` (patch), `docs`, `refactor`, `test`, `build`,
  `ci`, `chore`, `revert`.
- **scope** — optional, lowercase, a noun for the area touched. Omit when genuinely cross-cutting.
- **subject** — imperative mood, no leading capital, no trailing period, header ≤ 72 characters.
- **breaking** — append `!` after the type or scope **and** explain in a `BREAKING CHANGE:` footer.

Write the body for the reader who asks why this change exists; the diff already says what changed.
