# Sections code reads in Issue bodies

Some Issue sections are read by whoever directs the work, a person or a program, so their shape is
fixed. Each has one `##` heading and fixed `###` subsections in a fixed order, with one `- ` bullet
per item and no other prose. A subsection with no items stays empty. A section ends at the next
`##` heading or at the end of the body.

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
    asking, and still brings everything `Always ask` lists to the human. Integration stays with the
    human. With no charter, this Intent alone bounds those decisions.
  - `Manual`: the human confirms each decision, as every workflow asks by default.

`Purpose` and `Delegation` hold exactly one bullet. The default delegation is `Delegated` when
`docs/charter.md` exists and `Manual` otherwise; the human may change it at approval.

The Intent records a delegation; it never authorizes integration. `plus-ultra:integration-boundary`
applies whatever the delegation says.
