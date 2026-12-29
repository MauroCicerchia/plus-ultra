# plus-ultra

A small harness for turning a product idea into GitHub Issues, and each Issue into a tested pull
request that is ready to merge.

It does not reinvent a methodology. [Superpowers](https://github.com/obra/superpowers) supplies the
reasoning loop — brainstorming, planning, TDD, systematic debugging, verification — and your coding
agent already knows how to write code. Plus Ultra adds the five steps around that, and a small set
of guardrails derived from mistakes that actually happened.

The [product brief](docs/product.md) says who it is for, what problem it solves, and what it leaves
out.

```
Idea → new-project → product → roadmap → refine-issue → implement-issue → reviewed PR → merge
```

## The five capabilities

| Capability | What it does |
| --- | --- |
| `plus-ultra:new-project` | Runs discovery, records the approved brief and design brief, and initializes a repository — from the canonical template when the product is compatible with it |
| `plus-ultra:product` | Owns `docs/product.md`, the approved statement of what is being built, and `docs/charter.md`, how work on it is judged |
| `plus-ultra:roadmap` | Turns product direction into GitHub Epics and Stories |
| `plus-ultra:refine-issue` | Makes one Issue ready to implement: ambiguity, acceptance criteria, UI direction |
| `plus-ultra:implement-issue` | Takes that Issue to a tested pull request, then stops |

The daily unit of work is a GitHub Issue. For an ordinary Story the whole instruction is:

```text
Implement Issue #123 end to end.
```

## Human checkpoints

Plus Ultra maximizes autonomy between checkpoints rather than maximizing checkpoints. Five decisions
stay yours:

1. **Product direction** — when a decision changes what is being built.
2. **Significant UI/UX direction** — before an agent invents an interface. For a product with a
   real interface, that starts with one approved root `DESIGN.md`.
3. **Technical direction of a new project** — the template verdict, the major stack and deployment
   choices, and what is deliberately left out, approved once before anything is initialized.
4. **Material unresolved ambiguity** — product, UX, security, data, contract, or anything else
   externally observable that the agent cannot settle from context.
5. **Final review and merge** — yours. A person merges, or the code that person delegated merging
   to; an agent never merges on its own decision.

Everything else runs autonomously unless evidence forces an escalation. A normal Story has at most
two checkpoints before the final PR review.

## Install

### Codex

```
codex plugin marketplace add maurocicerchia/plus-ultra --ref main
codex plugin add plus-ultra@plus-ultra
```

To update, run `codex plugin marketplace upgrade plus-ultra`, then run
`codex plugin add plus-ultra@plus-ultra` again.

### Claude Code

```
claude plugin marketplace add maurocicerchia/plus-ultra
claude plugin add plus-ultra@plus-ultra
```

To update, run `claude plugin marketplace update plus-ultra`, then
`claude plugin update plus-ultra@plus-ultra`.

### Cursor

Refresh or reinstall Plus Ultra from the Cursor marketplace. Cursor has no documented CLI command
for this workflow, so the marketplace UI remains the supported path.

Superpowers is declared as a dependency and installed automatically from the same marketplace.

Requires **GitHub CLI 2.94.0 or newer**; workflows check `gh --version` and stop with a clear
message below it.

## Getting started

### A new product

```text
Use plus-ultra:new-project to start a project for [describe the idea].
```

Discovery runs first. Nothing is written until you approve `docs/product.md`. A short charter
follows at `docs/charter.md`: principles, non-goals, the quality bar a Story must meet, and the
decisions that always come back to you. Whoever directs the work, you or an orchestrator, applies
it; decline it and nothing is written. If the product has a real user interface, a short design
conversation follows and produces an approved root `DESIGN.md` in the [Google Labs `DESIGN.md`
format](https://github.com/google-labs-code/design.md): durable visual direction that later
refinement and implementation build against, readable by any agent that already speaks the
convention. Products without a UI skip it entirely. Refinement can later propose a change to that
direction, but only as an explicit decision you approve — never as a side effect of building a
feature. Before anything is initialized, you see a short Technical Direction — whether the canonical
template fits, the major stack and deployment choices, and what is deliberately left out — and
approve it. Then the repository is initialized, the approved direction is recorded in its
`AGENTS.md`, and `plus-ultra:roadmap` breaks the direction into Epics and Stories. Each Epic ends
with a short Intent you approve with the tree: its purpose, its non-goals, the screens its Stories
may change without asking, and whether its work is `Delegated` — whoever directs it decides within
the charter and the Intent, and still brings you what the charter says to always ask — or `Manual`.
Neither value lets an agent merge.

### An existing repository

Skip straight to the Issue. Refine it when it is vague, or hand it to implementation when it is
already clear:

```text
Use plus-ultra:refine-issue for Issue #123.
Use plus-ultra:implement-issue for Issue #123.
```

A refined Issue lists its decisions, each with the source that settles it — the brief, the charter,
the Epic's Intent, `DESIGN.md`, the journey, or you — and marks `Needs you` on any that nothing
settles, so whoever directs the work can tell what it may decide alone and what to bring you.
Work only you can do — creating a client in a provider's console, setting a secret, trying it on a
real phone — is listed apart under `Your steps`, each with how to do it, what it blocks, and what
done looks like, marked `(after the merge)` when it must wait for the merge, so the acceptance
criteria hold only what implementation and review can check.

`docs/product.md` and `docs/charter.md` are optional. A repository without them works normally and
never gains them implicitly.

## How implementation decides

`implement-issue` picks a depth for each Issue instead of applying one ceremony to everything:

| Depth | When | What it does |
| --- | --- | --- |
| Small | Localized and understood; no material decision | Implement, focused tests, PR |
| Normal | Significant behaviour, or several files | Short plan, tests, review when warranted, PR |
| High-risk | Auth, payments, destructive data, migrations, concurrency, critical infrastructure | Written contract, stronger verification, mandatory independent review, PR |

A separate `specs/NNN-slug.md` is written only when a durable technical decision has to exist before
the code does. A refined Issue is the contract for everything else.

The pull request carries the full record, with your steps copied from the Issue. The agent's last
message is a few lines: what is ready, the link, and how many steps are yours.

## Guardrails

Deterministic, cheap, and each one derived from a real failure. On Claude Code and Codex these run
as lifecycle hooks; Cursor receives the portable policy as documentation.

- **Integration boundary** — blocks autonomous merges, auto-merge, default-branch pushes, releases,
  and tags, including through `gh api`, GraphQL, and shell wrappers.
- **Dangerous commands** — blocks recursive force-deletes. Force-pushing a feature branch is
  allowed; the integration boundary blocks any push to a protected branch.
- **Secret scan** — blocks commits with credentials in the staged diff.
- **Commit message lint** — enforces Conventional Commits, which drive releases.
- **Auto-format** — runs the project's formatter on edited files.

Verification before a commit is a skill instruction, not a hook: agents run the checks that cover
the change, and CI catches what escapes.

The rule the whole harness serves: **the agent finishes at a pull request that is ready for review;
it never merges it.**

## Maintaining this repository

See the [maintainer guide](docs/maintainer-guide.md) for layout, validation commands, and
platform-specific details.
