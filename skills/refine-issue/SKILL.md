---
name: refine-issue
description: Use when a GitHub Issue needs to become ready to implement — resolving product ambiguity, settling significant UI direction, and writing acceptance criteria.
---

# Refine an Issue

Accept one positive Issue number. Read the Issue, labels, parent, touched areas, and `docs/product.md`
and `docs/charter.md` when present. If it conflicts with either, say so and ask.
Follow `plus-ultra:conventions` for the required `gh` version and check write permission before any
GitHub write.

## What refinement decides

1. **Product ambiguity.** Identify decisions the Issue leaves open that would change what gets
   built, and ask about those with a recommendation for each. Do not ask what the repository or the
   brief already answers, or about reversible implementation details.
2. **Acceptance criteria.** Write criteria a reviewer can check against a diff: observable
   behaviour, not implementation steps. They are the contract implementation and review work from.
3. **Design checkpoint.** Decide whether the Story involves significant visual or interaction
   decisions. If there is no significant UI, say so, move on, and read no design context at all.
   If there is, read root `DESIGN.md` when it exists — it is the approved product-level visual
   direction — and produce one concrete proposal consistent with that direction. The preferred
   reference is a self-contained HTML file at `designs/<issue>-<slug>.html`, built, validated, and
   handed off per [feature-design.md](./references/feature-design.md). A screenshot or described
   reference is the fallback when a rendered page would not help. One explicit human
   approval may cover both the displayed Issue proposal and the concrete design when presented
   together; record the approved reference in the Issue. Feature-level design never touches
   `DESIGN.md`.
   Where the Story genuinely needs **new product-level direction**, say so, propose that direction
   with the smallest corresponding `DESIGN.md` change, and get explicit human approval for both.
   Only then edit `DESIGN.md` — minimally, keeping every unaffected part verbatim — and still record
   the feature's approved reference in the Issue.
4. **Whether a spec is warranted.** Note in the Issue when complexity or risk justifies a separate
   technical contract. `plus-ultra:implement-issue` decides and writes it.

## Proposal

Classify the Issue as a Story or an Epic from its scope. An Epic may be refined — its context, goal,
and boundaries are worth sharpening — but it is never ready to implement: finish by proposing the
Stories it decomposes into and hand those to `plus-ultra:roadmap`. Only a Story, or an untyped Issue
in an existing repository, may be marked ready for `plus-ultra:implement-issue`.

Propose a supported title, labels, milestone, or parent. Use this body:

```markdown
## Context

## Goal

## Scope
### In
### Out

## Acceptance Criteria

## Dependencies

## Design
[Approved direction and its reference, or "No significant UI".]

## Risks and open questions
```

Keep anything uncertain as an open question; never invent a requirement. Keep an Epic's
`## Intent` section unless the proposal changes it.

## Verification

When no verification-relevant implementation input changed, skip application tests, typecheck,
lint, and build. Validate owned artifacts and handoffs per [verification.md](./references/verification.md).

Do not edit the Issue, add labels, set a milestone, or create a parent-child link until the user
gives **explicit confirmation** of the displayed proposal. On confirmation, make exactly those
edits and report the Issue URL. GitHub's edit history preserves the intake.

Finish with one readiness statement: **refined and approved** once material product and design
decisions are settled; **ready for implementation** once its dependencies and any approved design
are also durably reachable through Git; **refined but blocked** otherwise, naming the blocker. Hand
a ready Story to `plus-ultra:implement-issue`; hand a refined Epic to decomposition instead.
