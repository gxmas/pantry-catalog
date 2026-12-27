---
name: plan-approach
description: "Selects and justifies the methods, techniques, and tools to use on one objective, drawing on expert practice and the project's resources. Use when the user invokes plan-approach or asks how to approach, investigate, or carry out a task. Skip for comparing candidate solutions (plan-options), testing a specific claim (factcheck), surveying a whole field (domain-expertise), or plain implementation requests."
---

# Choose methods

Recommend methods and tools for a specific objective. Explain why they fit the task, its uncertainties, available resources, and quality requirements. Accept a task brief or equivalent context; no other skill is a prerequisite.

Work read-only except for saving a requested recommendation. Applying methods, running experiments, installing tools, and changing environments are separate activities.

## Ground the selection

Start with the conversation, agreed requirements, and project guidance. Inspect relevant sources to identify the uncertainties and quality requirements that affect the approach. Stop when further inspection would become the work you are selecting methods for.

Consider existing methods, tools, evidence, and conventions first. Distinguish resources known to be usable from documented or assumed capabilities. A configured tool may still be unavailable. Identify missing inputs, access, or environments and explain their effect. Do not assume a repository, test suite, or runnable environment exists.

Treat tools and methods the user chose as requirements; treat suggestions as options.

## Identify expert practice

- Name the field the objective belongs to (for example, database migration, security review, performance tuning).
- List the methods a practitioner in that field would use for this objective.
- Source them in this order: project conventions, then standards or official docs. Cite each source.
- Mark any method chosen from recall alone as an assumption.
- Broad or unfamiliar field: recommend running `domain-expertise` first instead of guessing.
- Then filter: keep only methods that pass the rule in "Produce a practical recommendation".

## Resolve uncertainty that affects the choice

Resolve factual gaps from available evidence when practical. If a user decision prevents a useful recommendation, ask a focused question and explain which choice depends on it. Reuse established answers and continue independent work while waiting. Label affected recommendations provisional until the blocking choice is settled.

If an experiment is needed to choose, recommend the smallest useful one. State what to observe and how each possible finding would change the next step. Do not run the experiment as part of selection or describe an untested approach as demonstrated to work.

If a resource is unavailable, recommend a conditional approach or a feasible alternative. State the prerequisite and what a narrower approach would leave unresolved. Do not invent availability, measurements, or evidence to force a choice.

## Produce a practical recommendation

Include a method only when it addresses an uncertainty that affects the task or meets a relevant quality requirement.

For build work (implementation, migration, documents, design), choose methods by risk and quality requirements, not only by unknowns. Example: a schema migration on a live table calls for expand/contract steps and characterization tests before the change.

Explain whichever concerns matter:

- The method or technique, its purpose, and any supporting tools.
- Why it fits this objective and context, including tradeoffs between plausible alternatives.
- The evidence or artifact it should produce and how that result helps the task.
- Required inputs, access, tools, environments, and availability limits.
- Where to start, dependencies between methods, and findings that would justify changing or extending the approach.
- Limitations, including what the approach cannot establish.

Recommend additional tools only when their contribution justifies them, with prerequisites explicit. Reputation alone does not establish relevance. Fit effort to the task's consequences and uncertainty; a straightforward task may need one technique and a short explanation.

Illustrative recommendation for a slow request when traces are available:

> Start with the existing traces to locate the delay. If database calls dominate, inspect their query plans. If application processing dominates, profile that processing. The first step should produce timings that justify the next method; the bottleneck is not yet established.

Missing resource: parser tests exist, no usable database.

> Isolate parsing with the existing parser tests, then trace how validation errors are reported. Rollback and uniqueness behavior stay unverified: checking them needs a disposable database with the production schema.

Keep verification recommendations at the level needed to justify the approach. A detailed acceptance specification or completed outcome assessment is separate work.

## Deliver the recommendation and stop

Present the approach in the conversation. Use concise prose, a table, or another suitable format. Refer to established context instead of repeating it. Save a file when requested.

Finish when the recommendation explains where to start, why, what is needed, and which findings would change the approach. State its limits and distinguish expected evidence from observations already made.

Selection alone does not authorize execution. If the user has also requested applying the approach, execution can follow as separate work in the same session without another approval gate.
