---
name: refine-issue
description: Use when a GitHub Issue needs to become ready to implement — resolving product ambiguity, settling significant UI direction, and writing acceptance criteria.
---

# Refine an Issue

Accept one positive Issue number. Read the Issue, labels, parent, touched areas, and `docs/product.md`
and `docs/charter.md` when present. If it conflicts with either, say so and ask.
Follow `plus-ultra:conventions` for the `gh` version; check write permission before any GitHub
write.

## What refinement decides

1. **Product ambiguity.** Settle each open decision that would change what gets built, and record
   its source in `## Decisions` per
   [`issue-sections.md`](../conventions/references/issue-sections.md). Ask about each one nothing
   settles, `Needs you`, with a recommendation. Never ask what the repository answers, or about
   reversible implementation details.
2. **Acceptance criteria.** Only observable outcomes a reviewer can check. Human-only work goes
   in `## Your steps`; a criterion waiting on it ends `(after your step N)`.
3. **Design checkpoint.** Decide whether the Story needs significant visual or interaction
   decisions. If there is no significant UI, say so, move on, and read no design context at all.
   If there is, read root `DESIGN.md` when it exists — the approved product-level visual
   direction — and produce one concrete proposal consistent with that direction. The preferred
   reference is a self-contained HTML file at `designs/<issue>-<slug>.html`, built and
   handed off per [feature-design.md](./references/feature-design.md). A screenshot or described
   reference is the fallback when a rendered page would not help. One explicit human
   approval may cover both the displayed Issue proposal and the concrete design when presented
   together; record the approved reference in the Issue. Feature-level design never touches
   `DESIGN.md`.
   Where the Story genuinely needs **new product-level direction**, say so, propose that direction
   with the smallest corresponding `DESIGN.md` change, and get explicit human approval for both.
   Only then edit `DESIGN.md` — minimally, keeping every unaffected part verbatim — and still record
   the feature's approved reference in the Issue.
4. **Whether a spec is warranted.** Note it in the Issue when complexity or risk justifies
   one; implementation decides.

## Proposal

Classify the Issue as a Story or an Epic. An Epic may be refined, but
it is never ready to implement: propose its Stories and hand them
to `plus-ultra:roadmap`. Only a Story, or an untyped Issue
in an existing repository, may be marked ready for `plus-ultra:implement-issue`.

Propose a supported title, labels, milestone, or parent. Use this body, per
`issue-sections.md`:

```markdown
## Context

## Goal

## Scope
### In
### Out

## Acceptance Criteria
- [ ] [Outcome]

## Your steps

## Dependencies

## Design
[First line: "No significant UI" or "Approved reference: <path or link>".]

## Decisions

## Risks and open questions
```

Keep anything uncertain as an open question; never invent a requirement. Keep an Epic's
`## Intent` unless the proposal changes it.

## Verification

With no verification-relevant implementation input changed, skip tests, typecheck, lint, and
build; validate owned artifacts per [verification.md](./references/verification.md).

Do not edit the Issue, add labels, set a milestone, or create a parent-child link until the user
gives **explicit confirmation** of the proposal. Lead the ask with your recommendation, link a
proposal file instead of pasting it, and omit what you have not done. On confirmation, make exactly
those edits and report the Issue URL.

Finish with one readiness statement: **refined and approved** once material product and design
decisions are settled; **ready for implementation** once its dependencies and any approved design
are also durably reachable through Git; **refined but blocked** otherwise, naming the blocker. Hand
a ready Story to `plus-ultra:implement-issue`; hand a refined Epic to decomposition instead.
