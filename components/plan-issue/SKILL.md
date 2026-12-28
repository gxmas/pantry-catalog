---
name: plan-issue
description: "Plans a piece of work with plan-scope, plan-done and plan-approach, then saves the three results as an issue folder (issues/<slug>/ with brief.md, verification.md, approach.md) and updates the issues index. Use for /plan-issue, 'plan this and save it as an issue', or 'save the brief, verification and approach as an issue'. Skip when the user wants only one planning step (use that plan skill) or wants the work carried out."
disable-model-invocation: true
---

# Plan an issue

Inputs: the user's request, the conversation, project guidance (`CLAUDE.md`,
`AGENTS.md`, `README.md`), and any plan-scope, plan-done or plan-approach
output already in the conversation.
Output: `issues/<slug>/` holding `brief.md`, `verification.md` and
`approach.md`, an updated issues index, and a short report.

Plan and save only. Never implement, run experiments, commit, push or open a
PR. Those need a separate instruction.

## Locate the issue

- Folder: `issues/` at the repo root, unless project guidance names another.
  Outside a git repo, ask where to save.
- Slug: kebab-case, 2 to 5 words naming the outcome (`report-csv-export`).
  Use the user's name for it when given.
- `issues/<slug>/` already exists: revise it. Read all three files, keep
  settled decisions, change only what the new run changes, bump `updated`.

## Run the three steps

Run each step by calling the Skill tool with its name, in this order. Follow
each skill's own instructions, including its read-only rule and its rule to
ask only blocking questions.

1. `plan-scope`: frame the task as a brief.
2. `plan-done`: acceptance criteria and a verification plan for that brief.
3. `plan-approach`: methods, build order, and the smallest experiment that
   settles an open choice.

Reuse before rerunning. When a step's output for this same task is already in
the conversation, take it as that step's result. Rerun a step only when the
user asks, or when a later decision invalidates it.

Between steps:

- Hand each step the previous results. Don't re-ask a settled decision.
- Ground once. Reuse what earlier steps read. Read a source again only to
  check something a later step depends on.
- A later step can reveal that a settled decision can't work as stated (a tool
  refuses a path, a dependency is missing). Stop, ask the user with the
  evidence and file:line, then carry the answer into the brief's decisions
  table and every file that relies on it.
- A blocking question still open after step 3: save anyway, mark the affected
  file `Status: provisional`, and list the question in the report.

## Write the files

Conversation output is not a saved document. Rewrite each step's result so it
works in a fresh session with no access to this conversation.

All three files:

- Open with `# <Kind>: <task>`, a `Status:` line (`final`, `provisional`, or
  `planned, not run` for verification), and links to the other two files.
- State the essential context in full. No "as discussed", "the above", or a
  "this" pointing outside the file.
- Date every observation of code or systems: "observed 2026-12-28".
- Paths inside the repo: relative to the repo root, with `:line` when it
  matters. Paths outside: absolute or `~/`.
- Exact identifiers, commands, counts and IDs. No secrets or client data.

`brief.md` starts with this frontmatter, the only place the issue's state
lives:

```markdown
---
title: <one line naming the outcome>
status: <draft | scoped | planned | in progress | done | dropped>
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
component: <component touched, or "<name> (new skill)">
prs: []
---
```

Set `status: planned` when all three files exist and no blocking question is
open. Use `scoped` when only the brief is done. Keep `created` on revisions.

Body of `brief.md`: outcome and deliverable, a **Settled decisions** table
(decision, choice, and the reason when an option was ruled out), what exists
today (dated), scope, out of scope, constraints, a short completion summary
linking to `verification.md`, and open questions that don't block.

`verification.md`: prerequisites, a table of requirement, check, passing
evidence, and what the check leaves unverified, failure cases, limits, and an
**Already observed** section. Planned checks and checks already run never
share a section.

`approach.md`: the recommendation first, methods in build order with why each
fits and what would change it, the smallest useful experiment and how each
result changes the next step, what's needed (in place, assumed, missing), and
limits.

## Update the index

- `issues/index.md` says it is generated: run the command it names, then its
  check mode if it has one. Fix any error it reports in the new issue.
- `issues/index.md` exists and is hand-kept: add or update one row in its
  existing format.
- No index: create `issues/index.md` with a `# Issues` heading and a table of
  Issue (linked to `brief.md`), Status, Updated, and Component.

Leave the changes unstaged.

## Report and stop

Report the folder path, the status, each decision made during the run, any
open question, and the checks run on the files (index rebuild, check mode).
Then ask whether to commit, naming the files and the branch. Stop.

Maintainer notes: [references/authoring.md](references/authoring.md). Read it
only when changing this skill.
