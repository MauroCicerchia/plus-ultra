# Sections code reads in Issue bodies

Some Issue sections are read by whoever directs the work, a person or a program, so their shape is
fixed. Each has one `##` heading, then its fixed `###` subsections in a fixed order if it has any,
with one `- ` bullet per item and no other prose, unless its own format below says
otherwise. A subsection with no items stays empty. A section
ends at the next `##` heading or at the end of the body.

Each format below has its example in a `markdown` code block that starts with the section's heading.
Line endings, `\n` or `\r\n`, and spaces at the end of a line mean nothing.

## Intent

An Epic's body ends with its Intent, and nothing follows it: what the Epic is for, what it
refuses, which screens its Stories may change without asking, and how much is delegated.
`plus-ultra:roadmap` proposes it with the Issue tree, and one human approval covers both.

```markdown
## Intent

### Purpose
- <one sentence: what the Epic is for>

### Non-goals
- <work this Epic refuses>

### Screens
- designs/journey.html#<id>

### Delegation
- Delegated
```

- **Purpose** — what the Epic is for.
- **Non-goals** — work the Epic refuses. Do not restate the brief's or the charter's non-goals.
- **Screens** — the journey sections the Epic's Stories may change without asking, one
  `designs/journey.html#<id>` per bullet, where `<id>` is the `id` of a `<section>` in the journey
  that exists or is approved with the tree. An empty `Screens` means no screen may change without
  asking.
- **Delegation** — `Delegated` or `Manual`:
  - `Delegated`: whoever directs the work may decide within the charter and this Intent without
    asking, and still brings everything `Always ask` lists to the human. `Delegated`
    authorizes no agent to integrate. With no charter, this Intent alone bounds those decisions.
  - `Manual`: the human confirms each decision, as every workflow asks by default.

`Purpose` and `Delegation` hold exactly one bullet. The default delegation is `Delegated` when
`docs/charter.md` exists and `Manual` otherwise; the human may change it at approval.

The Intent records a delegation; it never authorizes integration. A person merges, or the code that
person delegated merging to; an agent never merges on its own decision.
`plus-ultra:integration-boundary` applies whatever the delegation says.

## Decisions

A refined Issue records each material product or design decision its refinement settled, with the
source that settles it. `plus-ultra:refine-issue` writes it with the approved body, before
`## Risks and open questions`, and before an Epic's Intent, which still ends the body.

```markdown
## Decisions
- Charter: <decision>
- Needs you: <question>; recommended: <answer>
```

Each bullet is `- <Source>: <decision>`: one decision and exactly one source, from this fixed set.
The source is the text before the first `: `; the decision may contain colons. A `Needs you`
bullet's decision reads `<question>; recommended: <answer>`.

- `Brief` — `docs/product.md`.
- `Charter` — `docs/charter.md`.
- `Intent` — the parent Epic's `## Intent`.
- `DESIGN.md` — the root design brief.
- `Journey` — `designs/journey.html`.
- `Human` — the human's answer during refinement.
- `Needs you` — nothing above settles it. Refinement asks it with a recommendation, as it asks any
  open decision; once the human answers, it becomes `Human`. An Issue written with a `Needs you`
  bullet is refined but blocked on it.

Name the source that settles the decision. A decision the human answered is `Human`, even where a
document said otherwise; when several documents settle it, name the first in this list. A source
the repository lacks settles nothing. Repository facts and reversible implementation details are not
decisions. With none, the section stays empty. Re-refinement keeps earlier bullets unless the
proposal changes them.

A recorded decision never authorizes integration, whatever its source.

## Your steps

A refined Story lists the work only the human can do, apart from its acceptance criteria:
something in an account, console, or credential the agent cannot reach, a payment, an outside
approval, or a check on a real device. Reviewing and merging the pull request are never steps.
`plus-ultra:refine-issue` writes the section after `## Acceptance Criteria` and before
`## Dependencies`. An Issue with no such work has no `## Your steps` section.

```markdown
## Your steps
1. <what to do, in one short line>
   - How: <where to go, what to enter or which value to use, which command to run>
     1. <one action, with exact menus, values, or `commands`>
   - Blocks: <the step or outcome that waits on it>
   - Done: <what done looks like>
   - Record: <what to record>, in a comment on this Issue
```

Number the steps `1.`, `2.`, … in the order to do them, with no blank line inside the section.
Each step's first line says what to do. Its bullets follow, indented three spaces, in this order,
each label at most once and nothing else:

- `How:` — required, and concrete enough to do without asking. When the step needs several
  actions, it continues with a numbered sub-list indented five spaces, one action per item,
  numbered from `1.`.
- `Blocks:` — what waits on the step, in free text. `Blocks:` is left out when the step blocks
  nothing.
- `Done:` — required: what done looks like.
- `Record:` — only when the result must be recorded: what to record, ending
  `, in a comment on this Issue`.

`Blocks:`, `Done:` and `Record:` are one line each. Write every step so it can be copied elsewhere
unchanged.

A step that can only be done after the pull request merges ends its first line with exactly
` (after the merge)`. Nothing follows it, not even a period, and no other line carries it.

Acceptance criteria hold only observable outcomes; the human's work is a step, never a criterion. A
criterion, or a checkable sub-item of one, that can only be proven after a step ends with
`(after your step N)` for one step, or `(after your steps N, M)` for several, where each number is a
step in this section. Nothing follows the marker, not even a period.

## Acceptance Criteria

What must be true for the Issue to be done, one observable outcome per criterion.

```markdown
## Acceptance Criteria

- [ ] The plant list shows the plant that needs water soonest first.
  - Plants due on the same day sort by name.
- [ ] A reminder arrives on the day a plant needs water.
  - [ ] With the app open, it shows as a banner.
  - [ ] With the app closed, it shows as a notification (after your step 1)
```

- **A criterion is a top-level item:** a line that starts, with no indentation, with `- [ ] `, or
  with `- [x] ` once it is met. Its text is the rest of that line: write it on one line, however
  long, and never wrap it. The criteria are counted and numbered from 1 in the order they appear;
  the example has two.
- **Anything indented under a criterion is its detail,** at any depth. It belongs to that criterion
  and never counts as another one. Indent it at least two spaces.
- **An indented `- [ ] ` or `- [x] ` item is a checkable sub-item,** also written on one line. No
  other form is a checkbox. A criterion with checkable sub-items is met only when all of them are:
  its own box and every box under it are checked. A checked criterion over an unchecked sub-item is
  not met.
- **A `(after your step N)` marker,** defined in `Your steps`, ends the line of a criterion or of a
  checkable sub-item. A criterion waits on every step that its own line or its sub-items name.

Blank lines mean nothing here, and the section holds nothing else.

## Design

Whether a refined Issue has an approved design. The first line that is not blank is exactly one of
these two; `plus-ultra:refine-issue` writes no other.

```markdown
## Design

No significant UI
```

```markdown
## Design

Approved reference: designs/42-plant-list.html

The design's pull request is #57. The empty state is the journey's.
```

- `No significant UI` — the Issue needs no design.
- `Approved reference: <path or link>` — the human approved the design at that one repository path
  or link, written plain and running to the end of the line. When the reference is an image or a
  description, link to the Issue comment that holds it.

Nothing follows either one on its line, not even a period. Free text can follow on later lines,
after a blank line; it never changes what the first line says. `Approved reference` says that the
design is approved, not that its file is already on the default branch.

Any other first line, an empty section, or no section means that no design is settled in this
format. Refinement that ends without settling the design leaves the section empty. Issues written
before this format are not rewritten.

## Compatibility

These formats are a contract with the programs that read them, and Plus Ultra's version says when
it changes:

- Changing or removing a format is a major version. A format changes when a program that reads it
  correctly would misread or reject an Issue written to the new one.
- Adding a format is a minor version.

Rewording an explanation without changing what a program reads is neither.
