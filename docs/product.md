# Product brief

## Target user

A person who builds a software product by directing coding agents (Claude Code, Codex, or Cursor)
in a GitHub repository, and who keeps the product decisions and the final review.

A program that directs those agents on that person's behalf is a **consumer** of Plus Ultra. One For
All, a desktop app that drives coding agents, is the first one.

## Core problem

Coding agents already know how to write code. What is missing around them is a path from an idea to
work they can pick up, a clear line between what they settle alone and what comes back to the
person, and a safe place to stop. Without it, the person prompts and supervises every step, or
agents decide things nobody approved.

## Current alternative

Use a coding agent directly, with or without Superpowers, and supply the rest by hand: write the
Issues, restate the context in each session, and watch for unapproved decisions and merges.

## Value proposition

Plus Ultra is an independent method that takes a product idea to GitHub Issues, and each Issue to a
tested pull request that a human merges. It adds five steps and a small set of guardrails around
what Superpowers and the agent already do, and it leaves its results in the repository and on
GitHub, where a person or a program can read them.

## MVP hypothesis

If direction is approved up front and each Issue records what to build and who settled each decision,
an agent can take an ordinary Issue to a pull request ready for review without supervision between
checkpoints, using a method small enough to maintain.

## Core user journeys

1. **Start a product.** `new-project` runs discovery, records the approved direction, and
   initializes the repository.
2. **Set or change direction.** `product` keeps the approved brief and charter.
3. **Plan the work.** `roadmap` turns direction into Epics and Stories as GitHub Issues.
4. **Make an Issue ready.** `refine-issue` settles ambiguity and UI direction and writes the
   acceptance criteria.
5. **Get it built.** `implement-issue` takes the Issue to a tested, reviewed pull request and stops.

An existing repository can start at step 4, without a brief or a charter.

## Non-goals

- Being One For All's engine, or requiring any consumer in order to work.
- Running the work: an app, scheduling, agent sessions, or retries.
- Replacing Superpowers' reasoning loop or the coding agent.
- Owning an application stack; the canonical template does.
- Deploying to or operating production, and planning the business around the product.

## Success criteria

- With only a supported agent, Superpowers, and GitHub CLI, a person can go from an idea to a pull
  request ready for review.
- An ordinary Story needs at most two human checkpoints before the final pull request review.
- The person can see from the Issue and the pull request what was decided, who or what settled it,
  how it was verified, and what is left for them to do.
- A consumer can tell from a release whether something it relies on changed. This is not true yet:
  see the last section.

## Product principles and constraints

- **Autonomy between checkpoints.** Ask for material decisions only; do not add checkpoints.
- **The agent stops at the pull request.** Agents never merge, release, tag, or push the default
  branch. No plan, Issue, or delegation changes that.
- **Small on purpose.** Five capabilities and at most eight skills. Additions come from friction
  seen in a real project.
- **Portable.** One shared set of skills serves every agent. Guardrails run as hooks in Claude Code
  and Codex; in Cursor they are documentation only.
- **GitHub is the source of truth for work.** The repository holds direction; Issues hold work.

### What independence means

**Plus Ultra promises any consumer** the same method it gives a person working alone: public
releases, documented workflows, results in the repository and on GitHub, and an agent that stops at
the pull request. No consumer gets a private variant.

**The consumer owns** everything about running the method: its interface, scheduling, agent
sessions, state, retries, reports, which release it uses, and adapting when it moves to a new one.
A need that helps only one consumer is solved in that consumer.

**One For All relies today on these parts**, which need to become an explicit contract:

- the names and arguments of `new-project`, `roadmap`, `refine-issue`, and `implement-issue`, and
  the Claude `code-reviewer` agent file;
- the paths and section names of the brief, the charter, `DESIGN.md`, and `designs/journey.html`;
- the Issue sections `Intent`, `Decisions`, `Your steps`, `Acceptance Criteria`, and `Design`, and
  the labels `type:epic` and `type:story`;
- the point where the agent stops;
- the plugin's file layout and release tags.

Only the charter and the first three Issue sections are written down as formats that code reads.
Nothing yet says which changes to the rest would break a consumer.
