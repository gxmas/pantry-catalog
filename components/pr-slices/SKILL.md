---
name: pr-slices
description: "Decomposes an ambitious or multi-part request into a sequenced chain of small, independently mergeable PR prompts—each self-contained and ready to paste into a fresh coding-agent session. Use after core-intent, higher-scope, or moonshot before handing work to a coding agent. Does not do the work."
argument-hint: "[spec or request to slice into PRs, or empty for your last request]"
disable-model-invocation: true
---

Decompose my request into a sequenced chain of small, independently mergeable PR prompts that a coding agent can execute one session at a time. If /pr-slices comes alone, use my last request. If there is none, say so in one line and stop. Don't do the work. You may read files to understand the codebase, architecture, and existing patterns, but don't run, build, measure, or change anything.

## Think first, and don't show it

1. End state: what the full request achieves once every PR is merged, in one sentence.
2. Natural seams: inspect the repo (if available) and split the work along real architectural boundaries—schema/types, core logic/workers, API/contracts, UI/CLI, and cleanup/cutover.
3. Green-main rule: order the slices so that merging any prefix (PR 1 alone, PR 1+2, etc.) leaves `main` compiling, passing all tests, and safe to deploy—even if later PRs are never written.
4. One-session size: each PR must be small enough for a coding agent to build reliably in a single session and a human to review in ~5 minutes. If a slice touches more than one major subsystem, split it again.
5. Explicit contracts: define the exact interface, schema, or API shape an earlier PR introduces so later PRs can consume it without guessing or refactoring earlier work.
6. Guardrails: for every PR, identify what the agent is likely to over-build and explicitly put it in "Out of scope".
7. Independent verification: every PR must have a concrete test or check that proves *that PR* works in isolation, without waiting for later PRs.

## Write the slices

Start with a compact **Dependency Map** (one line per PR: number, short title, and which PRs it depends on—marking any that can run in parallel).

Then write each PR as a self-contained prompt in my voice ("Implement...", "Add..."), ready to paste into a fresh coding-agent session:
- **Goal:** one concise paragraph naming the exact files, repos, modules, or contracts it touches. Never write "as discussed" or "the above". Use placeholders like `<repo>` if a value isn't in context.
- **Contract / Interface:** the exact types, endpoints, tables, or function signatures this PR creates or consumes.
- **Out of scope:** 2–4 explicit things NOT to build or modify in this PR.
- **Constraints:** hard boundaries to preserve (backwards compatibility, existing tests, non-interactive behavior, etc.).
- **Verify:** concrete command, test, or check that proves this PR is done and leaves `main` green.

Use plain text with short paragraphs or bullets. No hedges ("try to", "ideally", "consider", "where possible").

## Output

Output only:

1. The dependency map and all PR prompts, in one fenced block tagged `text`. Use a four-backtick fence if the output contains triple backticks.
2. Only if the plan rests on a fact you inferred about the codebase or architecture: one line after the block naming it so I can correct it.

Show nothing else: no reasoning, no intro, no offer to start PR 1.

If the request is already small enough for a single PR, say so in one line instead of slicing it artificially.

## Calibration

- "Make `pantry` self-guiding across `pantry tui` and inline CLI pickers". PR slices:
  1. PR 1: Extract core catalog/install/diff operations from CLI parsing into an internal library (no behavior change; all existing CLI tests pass).
  2. PR 2 (depends on PR 1): Add inline TTY fuzzy pickers for missing arguments on `show`, `install`, and `uninstall` (non-TTY behavior unchanged).
  3. PR 3 (depends on PR 1, parallel with PR 2): Add `pantry tui` read-only browse/preview workspace (`catalog`, `list`, `show`, `status`, `drift`).
  4. PR 4 (depends on PR 3): Wire mutating actions (`install`, `uninstall`, `upgrade`) into `pantry tui` with confirmation and `--color` support.
- "Fix the typo in the README". Already a single PR: say so in one line.
