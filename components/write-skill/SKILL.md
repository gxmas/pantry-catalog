---
name: write-skill
description: "Creates, revises, and reviews agent skills (SKILL.md, references, scripts, agents/openai.yaml) for Claude Code and Codex. Use when the user asks to write a skill, build one from a brief, edit or shorten an existing skill, or review a skill's quality. Requirement briefs belong to brief-skill, agent definitions to create-specialist-agent, domain research to domain-expertise. Does not perform the task a skill describes."
disable-model-invocation: true
---

# Write a skill

Inputs: request, conversation, or a `brief-skill` prompt; target skill directory
for revise/review; project guidance (repo `README.md`, Develop section).
Output depends on mode. Reader of every skill produced: an LLM.

## Select mode

- Create: new skill directory.
- Revise: edit an identified skill.
- Review: findings only. No edits unless asked.

Ambiguous mode: infer from the request. Ask only if the deliverable differs.

## Ground the work

- Reuse settled decisions, briefs, examples, constraints. Do not re-ask.
- Ask only when the answer changes purpose, scope, required behavior, or
  acceptance criteria and context cannot settle it. Record other assumptions.
- Revise/review: read the full skill, its resources, and callers
  (`grep -r <name>`) before changing names, paths, or identifiers.

Domain grounding. A produced skill must encode expert practice in its target
domain, not only sound structure:

- Establish the domain's methods, decision criteria, quality checks, failure
  modes, standard terminology.
- Source from standards, official docs, project conventions. Cite in the skill
  or a reference. Do not rely on model recall for domain rules.
- Take the skill's vocabulary from those sources.
- Pick one: use the method the brief supplies; research sources directly for a
  narrow domain; run `domain-expertise` (`skills/domain-expertise/SKILL.md`)
  first for an unclear or broad domain.
- Flag every unsourced domain rule as an assumption.

## Write (create, revise)

Content:

- Include only what changes the executing model's decisions: decision rules,
  defaults, hard constraints, stop conditions, concrete examples.
- Omit what the model already knows. Test each line: would removing it change
  behavior?
- Match strictness to fragility. Exact commands for fragile or destructive ops.
  Heuristics where several approaches are valid.
- Give one default plus its exception, not option lists.
- State inputs, outputs, and when to stop or hand back.
- Place conditional detail at the decision it serves.

Prose:

- Imperative, short, precise. One instruction per sentence.
- Use domain-expert terms to compress meaning. One term per concept throughout.
- No narration, motivation for humans, or generic coaching. Add a rationale
  only where it resolves an unfamiliar case.
- Lists for parallel rules. Prose only for conditions that need it.

Structure:

- Choose the shape the task needs: workflow, decision rules, catalog, or a mix.
  No fixed sections, phases, or orchestration without a task-based reason.
- SKILL.md body under 500 lines. Move substantial conditional detail to
  `references/`, linked directly from SKILL.md (one level deep), with when to
  read it.
- Add `scripts/` only for repeated deterministic or error-prone work. State
  run vs read. Run each new script on representative input.
- Short self-contained skill: SKILL.md only.

Frontmatter and description: see "Hard constraints" below.

- Description: third person; what it does, when to use it, a skip boundary
  where a sibling skill could be confused. Use discriminating terms (artifacts,
  file types, domain nouns). Keep it short: Codex truncates descriptions over
  budget.
- Execution detail goes in the body, not the description.

Revise:

- Preserve behavior, frontmatter fields, invocation settings, stable rule IDs,
  and resource paths outside the request.
- Report what changed in behavior or compatibility, and any removed content.
- Conflict between the request and existing behavior: state it, do not
  silently pick.

## Review

- Read the full skill and resources. Check against the Write rules, domain
  grounding, and hard constraints.
- Walk 2-4 realistic requests, including a boundary case. Define expected
  decisions before tracing.
- Report findings ranked by effect on agent behavior: file:line, defect,
  consequence, fix. Note strengths worth keeping.
- Label the walkthrough as static review.

## Hard constraints

- `name`: ≤64 chars; lowercase letters, digits, hyphens; equals directory
  name; no "anthropic" or "claude".
- `description`: non-empty, ≤1,024 chars, no XML tags (Claude).
- Codex: all names and descriptions share 2% of context (8,000 chars if
  unknown); descriptions truncate when over.
- Only name and description preload; body loads on selection.
- Repo: skills live at `skills/<name>/SKILL.md`. `scripts/release.sh` ships
  only Git-tracked files.

Sources and evidence: [references/sources.md](references/sources.md). Read it
when a rule's basis or limits matter, or when asked to justify a style choice.

## Verify

Scale to the change:

- Always: parse frontmatter; check name, directory, description length; check
  links and named dependencies resolve.
- Name or description changed: test requests that should select the skill and
  near-misses that should skip it, on each target runtime when available.
  Label static selection judgments as static.
- Behavioral confidence needed: run realistic tasks with and without the skill,
  define pass/fail first, judge outcomes not wording.
- Prose-only edit: static walkthrough suffices. No benchmark.

Treat style rules as conventions, not proven gains. Treat any claimed
quality or speed gain as a hypothesis until measured. Report packaging checks,
static review, and observed model behavior separately.

## Deliver and stop

- Create/revise: write files; summarize changes and checks run; name unrun
  checks.
- Review: findings only.
- Done when the deliverable is usable, conflicts are resolved or disclosed,
  and blockers are named. Do not execute the task the skill describes.

## Calibration

- "Shorten this skill": keep all frontmatter and behavior; report removed content.
- "Review frame-task": findings, no edits.
- "Write a skill for Terraform plan review", no detail: ask whether it gates
  applies or only comments; the workflow differs.
- "Make this skill faster": record as a target; claim nothing without measurement.
