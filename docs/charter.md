# Charter

## Principles and taste

- Prefer removing an abstraction to raising a limit or adding a layer.
- Prefer a fix for friction seen in a real project to a feature that might be useful.
- Prefer more autonomy between checkpoints to more checkpoints.
- Accept a consumer's request only when it also helps someone using Plus Ultra alone.
- Prefer portable skill text to behavior that only one agent supports.
- State each rule in one place and link to it from the others.
- When a guardrail on integration cannot be exact, deny slightly too much rather than too little.

## Non-goals

- An orchestrator, workflow engine, saved workflow state, telemetry, or benchmark harness.
- Mandatory handoffs between agents.
- Skill text, formats, or options that name or special-case one consumer.
- A commit gate based on recorded test runs.
- A copy of the template's stack, versions, or file layout.

## Quality bar

- Every validation command in `docs/maintainer-guide.md` passes, and so does the `validate` CI job.
- Every `SKILL.md` and `AGENTS.md` stays within the existing context budget.
- A hook change has tests for both what it allows and what it denies.
- A hook has no dependencies and fails open, except on its deliberate deny paths.
- A changed capability keeps its Claude command and Codex interface in sync with its skill.
- A change to something a consumer reads says so in the pull request.
- The pull request states what changed, why, and how it was verified.

## Always ask

- Merging, auto-merge, default-branch pushes, releases, and tags: the human performs them.
- Changing the brief or this charter.
- Adding a capability or a skill, or raising a context budget limit.
- Changing the integration boundary or loosening a guardrail.
- Renaming, removing, or changing the format of something a consumer reads.
- Adding a dependency, or pinning Superpowers to a version.
- Making a breaking change.

## Rules
