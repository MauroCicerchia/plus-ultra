# Plus Ultra maintainer guide

## Layout and portability

The repository root is the plugin for every supported agent. `.claude-plugin/marketplace.json`
lists Superpowers and the local plugin; the Claude, Codex, Cursor, and open-agents manifests point
to the shared `skills/` directory. `commands/` and `agents/` are Claude-specific. `hooks/` holds
the Claude and Codex hook manifests plus zero-dependency Node ESM scripts; shared stdin and
decision helpers live in `hooks/_lib.mjs`.

Seven skills ship: five user-facing capabilities (`new-project`, `product`, `roadmap`,
`refine-issue`, `implement-issue`) and two they share (`conventions`, `integration-boundary`).
`product` alone writes the brief, `docs/product.md`, and the optional charter, `docs/charter.md`,
from the templates in `skills/product/assets/`; the charter keeps a fixed section order and one
bullet per item so code can read it, and every skill that reads the brief reads the charter too.
Issue sections that code reads, such as the `## Intent` that `roadmap` writes at the end of each
Epic, the `## Decisions` in which `refine-issue` names the source settling each decision, the
`## Your steps` in which it lists the work only the human can do, and the `## Acceptance Criteria`
and `## Design` it settles, are specified once in
`skills/conventions/references/issue-sections.md`; `refine-issue` keeps an Epic's Intent when it
rewrites the body. Neither the Intent nor a recorded decision authorizes
integration.
Feature designs are self-contained HTML files; `skills/refine-issue/references/feature-design.md`
owns how they are built, validated, and handed off, and `implement-issue` reads them directly. The
MVP's UI journey, `designs/journey.html`, is proposed by `roadmap` per
`skills/roadmap/references/journey-design.md`, which links to `feature-design.md` for those rules
instead of restating them; `feature-design.md` in turn starts each Story's design from the journey.
Each capability has one Claude command in `commands/` and one Codex interface at
`skills/<name>/agents/openai.yaml`; keep those in sync with the skill set. The portable independent
review contract is the on-demand `skills/implement-issue/references/code-review.md`; both
`implement-issue` and the Claude reviewer agent consume that one copy.

`MauroCicerchia/plus-ultra-template` is the canonical starting point for a compatible TypeScript
web product and owns the stack outright. `skills/new-project/references/canonical-template.md`
holds the fit judgement, the local instantiation commands, and the customization checklist; it must
never restate the template's dependencies, versions, or file layout.

The root `DESIGN.md` has three owners and no overlap between them. Plus Ultra owns creation and
evolution: `skills/new-project/references/design-brief.md` is the only place that material lives.
The [Google Labs `DESIGN.md` convention](https://github.com/google-labs-code/design.md) owns the
document's structure, so that reference links the specification instead of copying it. The product
owns the decisions inside. The canonical template knows nothing about any of it: it exposes a
neutral semantic theme foundation, and the coding agent edits those tokens after reading the
approved brief. Plus Ultra ships no parser, theme generator, or sync command for the document, and
needs none.

GitHub access uses `gh`; no MCP is bundled. The supported floor is GitHub CLI 2.94.0, which
introduced native Issue hierarchy — `plus-ultra:conventions` states the requirement and the failure
message. A portable skill must not refer to Claude-only roots, hooks, commands, or Markdown
subagents. To add an agent platform, add its manifest and reuse the shared skills rather than
duplicating them.

## Validation and local development

Run, from the repository root:

```
node --test tests/*.test.mjs
node scripts/check-context-budget.mjs
node scripts/validate-packaging.mjs
claude plugin validate .
claude plugin validate .claude-plugin/plugin.json
```

`check-context-budget.mjs` is the mechanical complexity budget: it caps the number of skills and the
byte size of each always-loaded `SKILL.md` and of `AGENTS.md`. Detailed material belongs in an
on-demand `references/` file, which the budget deliberately ignores.

Test hooks with representative JSON payloads; allow paths are silent, and deny paths emit a decision
JSON and exit zero.

For local Codex dogfooding, add this working tree as a marketplace under a temporary `CODEX_HOME`
inside `.context/`, then install `plus-ultra@plus-ultra` from it. Use a scratch `CODEX_HOME` so the
released plugin in your real Codex profile is untouched, and delete it when finished.

## Hooks

| Hook | Event | Behaviour |
| --- | --- | --- |
| `integration-gate.mjs` | PreToolUse (Bash) | Denies merges, auto-merge, releases, tags, and protected-branch pushes |
| `dangerous-command.mjs` | PreToolUse (Bash) | Denies recursive force-deletes |
| `secret-scan.mjs` | PreToolUse (Bash) | Denies commits whose staged diff carries credentials |
| `commit-msg-lint.mjs` | PreToolUse (Bash) | Denies non-Conventional commit headers |
| `auto-format.mjs` | PostToolUse (Write/Edit) | Formats edited source files |

The integration gate parses shell syntax — quoting, heredocs, command substitution, `env`, `sudo`,
`xargs`, `sh -c`, `eval` — because that parsing is what makes the guarantee hard to bypass. Do not
replace it with pattern matching over the raw command string.

Its GraphQL classification is deliberately conservative rather than exact: a document that declares
a mutation and invokes a protected field is denied whatever `operationName` would have selected. It
therefore denies a little more than a full GraphQL parser would, and never less. A human can still
run the command.

No hook gates commits on recorded test or typecheck runs. Verifying before a commit is an
instruction in `plus-ultra:conventions`, and CI is the backstop; do not reintroduce a marker-based
commit gate.

## Installation and update reference

Install the stable Codex plugin with `codex plugin marketplace add maurocicerchia/plus-ultra --ref main`
then `codex plugin add plus-ultra@plus-ultra`; update with `codex plugin marketplace upgrade plus-ultra`
and run `codex plugin add plus-ultra@plus-ultra` again. Claude users update with
`claude plugin marketplace update plus-ultra` then `claude plugin update plus-ultra@plus-ultra`.
Cursor users refresh or reinstall from its marketplace because no verified Cursor CLI update command
exists.

## Releases

Release Please owns `version.txt`, `.release-please-manifest.json`, `CHANGELOG.md`, and the version
field of the three plugin manifests. Never hand-edit those; commit a Conventional Commit and let the
release workflow open the release pull request.

The formats in `skills/conventions/references/issue-sections.md` follow its compatibility rule:
changing or removing a format is a major version, so its commit is breaking (`feat!:` with a
`BREAKING CHANGE:` footer); adding one is a minor version (`feat:`).

To force a specific version, add a `Release-As: <version>` footer to the commit.

## Integration policy

The detailed human integration boundary lives in `plus-ultra:integration-boundary`. Hooks provide
cooperative guardrails for Claude and Codex; Cursor receives the portable documentation-only
policy. Never add an automatic integration command or workflow.
