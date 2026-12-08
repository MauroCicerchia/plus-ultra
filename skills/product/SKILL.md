---
name: product
description: Use when establishing a product brief and charter from an idea, or when product direction changes and the approved brief or charter needs a focused update.
---

# Product direction

Own the current, human-approved product state: the brief at `docs/product.md` and, when the human
wants one, the charter at `docs/charter.md`. The brief is a short, durable statement of what is
being built and why — not an interview transcript, decision journal, roadmap, or plan.

Only this skill writes `docs/product.md` or `docs/charter.md`. Every other capability reads them.

## Initial discovery

Ground discovery in what the conversation and repository already say. Infer what you can, state
material assumptions visibly instead of presenting them as facts, and ask about what is left.

Ask **one relevant decision at a time**, adapting the next question to the answers so far. For every
consequential decision:

- offer two or three real alternatives;
- explain the trade-offs concretely;
- give your recommendation and why.

Challenge scope that has no clear line to the MVP hypothesis. A smaller first product that can
actually ship is a better answer than a complete one that cannot.

When the required decisions are settled, fill in the template from
[`assets/product.md`](./assets/product.md) and show the **complete proposed brief**. Write the file
only after explicit human approval. A declined or unanswered proposal leaves the repository
unchanged.

## Focused update

Use this when the target user, problem, value proposition, MVP hypothesis, core journeys,
non-goals, success criteria, or product principles materially change.

Show only the affected decisions for approval; preserve the rest verbatim in meaning. After
approval, rewrite the brief as its current state — replace it, never append a history or changelog
to it. Keep the canonical section order.

## Charter

The charter tells whoever directs the work, a person or an orchestrator, how to judge it and what
never to decide alone. After the brief is approved at initial discovery, propose a complete charter
from [`assets/charter.md`](./assets/charter.md) and write it only after explicit human approval. A
declined charter writes nothing.

Keep it readable by code: the template's sections in order, one `- ` bullet per item, no other
prose. A section with no items stays empty.

- **Principles and taste** — how to choose between acceptable options.
- **Non-goals** — work to refuse; do not restate the brief's non-goals.
- **Quality bar** — the gates and evidence a Story needs before it is ready for review.
- **Always ask** — decisions that always come to the human, whatever else the charter says.
- **Rules** — answered questions, each `- <rule> (from <link to the decision>)`, where the link is
  a URL or an Issue or pull request reference such as `#12`.

A focused update shows only the items it adds, changes, or removes, and leaves every other line as
it was. When the human answers a question the charter did not settle, propose the answer as one
`Rules` bullet citing where it was decided, and change no other line. An answer that contradicts an
existing item is a contradiction: raise it and change that item only once the human decides.

## Reading the brief and charter elsewhere

Other capabilities read both as context and leave them alone. A repository without them is fine:
continue normally and never create either implicitly. Bring what `Always ask` lists to the human.

When work would contradict the brief or the charter — both cannot stay true — say so plainly and
ask the user which one is right. If they choose the new direction, return here for a focused
update. There is no protocol to follow beyond raising it: notice, name it, ask.
