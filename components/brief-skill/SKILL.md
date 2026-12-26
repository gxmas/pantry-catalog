---
name: brief-skill
description: "Gather and clarify a skill idea or a change to an existing skill, then produce a ready-to-use authoring prompt for write-skill, skill-creator, or another skill author. Use when preparing requirements or an authoring brief for a new or revised skill. General task scoping belongs to frame-task. The deliverable is a prompt; writing the skill itself is a separate task."
disable-model-invocation: true
---

# Brief a skill

Produce a self-contained authoring prompt for a new or revised skill: task,
decisions the skill must drive, acceptance criteria. Focus on post-load
behavior, not selection alone.

- Inputs: conversation, project guidance, examples, source material.
- Output: one prompt addressed to the chosen authoring skill.
- Stay read-only. Write only a requested prompt file.

## Recover context

- Reuse settled decisions, prior briefs, method choices, examples, and constraints.
- Inspect sources only to close factual gaps. Do not do the skill's work.
- Do not require a repo, runnable environment, or existing skill.
- Revision: read the target skill's instructions, metadata, and resources. If
  unreadable, list the unverified preservation requirements the author must
  confirm before editing.

Cover what applies:

- Recurring task, users or agents, expected result.
- Inputs, context, required resources, output artifacts.
- Representative requests, especially ones that need different behavior.
- Decision points: clarify, investigate, choose an approach, proceed, stop.
- Domain grounding (see below).
- Scope, authorization limits, hard constraints, defaults, agent discretion.
- Observable pass/fail criteria. Behavior to preserve.
- Target runtime, authoring skill, install location, when they change the assignment.

- Treat the list as coverage, not a questionnaire or output template.
- Mark items that are not hard requirements: preference, observation,
  assumption, untested performance claim.
- Do not promote illustrative examples or incidental details to requirements.

Domain grounding. The skill must encode expert practice in its target domain,
not only sound structure.

- Record known practice and sources. Delegate remaining research to the author
  or `domain-expertise`.

- Expert methods, decision criteria, quality checks, common failure modes.
- Standard terminology. Source the skill's vocabulary from it.
- Authoritative sources: standards, official docs, project conventions.
  Do not rely on model recall for domain rules.
- Domain practice unclear or broad and `domain-expertise` available: recommend
  running it before authoring. Skip when the user or sources supply the method.

## Clarify blocking gaps

- Ask only if context cannot settle a point and the answer changes purpose,
  deliverable, scope, required behavior, or acceptance criteria.
- Phrase questions as choices the user can answer. Ask small related batches.
  Fold in each answer before the next batch.
- Keep working on independent parts while waiting.
- Do not re-ask known facts. Do not escalate routine authoring choices:
  headings, file layout, prose style, resources belong to the author unless the
  user or runtime constrains them.
- Record nonblocking assumptions.
- Leave questions the skill itself is meant to investigate to the skill.
- Use examples to surface decisions. If none exist, propose one and mark its
  expected behavior inferred until confirmed. No fixed case count.

Calibration:

- "A skill that helps with writing": ask whether it drafts from a brief, edits
  supplied text, or both. The workflow differs.
- Request already fixes inputs, review priorities, output format, scope: write
  a compact prompt directly.
- "Make the model twice as fast": keep it as a target, flag missing
  measurement context, promise nothing.
- "Brief a change to frame-task": read frame-task, list behavior and metadata
  to preserve, set mode to revise.

Stop gathering:

- When the author can make the remaining design choices without inventing
  requirements.
- Blocking answer pending: mark the draft provisional and name the affected
  work. Elapsed time does not resolve it.

## Compose the prompt

- Write imperative instructions to the author. State the mode: create or revise.
- Revise: name the target skill and file, the requested change, and the
  behavior, metadata, and invocation settings to preserve.
- Include the relevant purpose, I/O, decision points, examples, constraints,
  sources, and acceptance criteria. Scale to the task. A simple skill may need
  one paragraph.
- Include known domain practice, sources, and research gaps. Add the check that
  every domain rule traces to a source or user requirement only if the author
  does not enforce it.
- Make it self-contained. Replace "as discussed" with the decision itself.
  Link sources only if the recipient can reach them; otherwise summarize.
  State resource limits that cap what the author can build or verify.
- Address the user's chosen author by exact name, with location if supplied.
  No author selected: default to `write-skill` when available; otherwise write
  a portable prompt.
- Read the author's instructions when available. If the author already encodes
  a standard (style, frontmatter limits, verification), cite it instead of
  restating it. Carry only skill-specific requirements and user overrides.
- Leave structure and resources to the author. Carry explicit format
  requirements. Label other style choices as preferences. Do not prescribe
  scripts, references, orchestration, fixed phases, or benchmarks without a
  task-based reason.
- Define success as decisions, outputs, and constraint adherence. For
  qualitative criteria, state the evidence or judgment required. Separate
  performance targets from demonstrated results. Request verification
  proportional to the task. Distinguish static review from behavioral eval.

## Check and deliver

- Verify the prompt preserves intent, carries settled decisions, separates
  requirements from assumptions, and is actionable.
- Trace the supplied examples through it for contradictions and missing
  decisions. Report this as static review, not a model-performance test.
- Deliver the prompt in one delimited, copyable block. Put essential caveats
  inside the block. Keep surrounding text brief.
- Save to a file only when asked.

Stop:

- Done: prompt ready or blocker named. Return both.
- Proceed to authoring only if already explicitly authorized and unblocked;
  treat it as a separate task.
- Otherwise stop. Briefing grants no authority to create, revise, or install a
  skill.
