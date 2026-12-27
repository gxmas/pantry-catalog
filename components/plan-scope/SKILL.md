---
name: plan-scope
description: "Turn a request into an actionable task brief when the user invokes plan-scope or asks to define, scope, or clarify an assignment. Use focused read-only investigation and interactive clarification. Do not activate solely because an ordinary implementation request is underspecified."
---

# Frame a task

Use the user's request, relevant conversation, applicable project guidance, and available source material as inputs. Produce a task brief an agent can carry out and the user can assess. Preserve the intended outcome, deliverable, scope, and settled choices. The task may concern implementation, investigation, documentation, review, or other work.

Work read-only except for saving a requested brief. Framing does not include implementation, experiments, environment changes, or updates to project guidance.

## Ground the assignment

Start with the conversation and applicable project guidance. Inspect available sources to resolve factual gaps when practical. Stop when you have enough information to frame the task; leave the underlying investigation to the agent doing that task.

Keep requirements, observations, inferred intent, hypotheses, and missing evidence distinct. Treat a suspected cause or tentative remedy as a hypothesis. Preserve an approach the user has deliberately chosen. If ambiguity or conflicting evidence calls a requested change into question, explain the conflict and clarify it.

Use the resources that exist. A repository, fixture, database, runnable environment, or automated test is not required. Identify missing access when it limits the brief or how the result can be checked. Do not ask the user to repeat available information or supply a diagnosis the task should discover.

Apply the user's authorization and project rules. Preserve compatibility requirements and flag proposed behavior that could break existing API clients or other consumers.

## Resolve blocking decisions interactively

Ask the user only when a decision they must make prevents you from writing a useful task brief. First check whether the available context settles it. Explain how different answers would change the outcome, scope, constraints, or completion criteria.

Ask a small, related set of questions. Continue independent framing work while answers are pending. Incorporate each answer into the brief and update the remaining blockers. Ask follow-up questions only for those blockers. Remove the provisional label once all blocking decisions are resolved. Do not invent a decision or treat elapsed time as an answer.

Leave unknowns that the eventual task should investigate unresolved. "Investigate the intermittent failure and recommend a fix" is actionable without knowing the cause. "Implement the new retention policy" may require a user decision about how long to retain records.

Leave routine execution choices to the agent doing the task. Record other uncertainty without forcing a question. If the request is already clear, write a compact brief directly.

## Deliver a proportional brief

Present the brief in the conversation. Include whichever concerns matter:

- The intended outcome and requested deliverable.
- Relevant context, available evidence, and useful source references.
- Scope, constraints, settled decisions, and authorization boundaries.
- How to judge completion and what evidence would support it.
- Remaining nonblocking uncertainty, resource limits, or deferred decisions.

Use enough detail for the next step or handoff. These are not mandatory headings; a simple request may need only a sentence or two. Refer to established context when it is available to the recipient. For a saved or transferred brief, include the essential context, constraints, and settled decisions or link to sources the recipient can access. Save a file when requested.

Completion criteria may involve measurements or qualitative judgment. Describe them only far enough to make the brief useful; detailed method selection and verification planning are separate work. Distinguish evidence needed later from observations already made. If a blocking decision remains unanswered, label the brief provisional and identify the affected work.

For investigations, define an acceptable inconclusive result when the assignment permits one. It should report evidence gathered, supported conclusions, remaining uncertainty, and what further evidence would be needed.

Illustrative briefs:

- For an exact correction: "Replace the single occurrence of 'teh server' with 'the server' in the installation guide. Change only that occurrence and confirm the diff contains just that replacement."
- For an unsettled policy: "Provisional: Implement the new log-retention policy. The retention duration needs a user decision before expiry behavior and completion criteria can be specified."

## Stop at framing

Finish when the brief is usable for its intended next step and no unresolved user decision blocks it. If a blocking answer is still pending, report the provisional brief and keep the decision open.

Framing alone does not authorize execution. If the user has also authorized the underlying work, it can follow as a separate activity without another approval gate.

## Authoring notes

When maintaining this skill, read [Authoring guidance and selection checks](references/authoring.md) for source attribution, local conventions, and checks relevant to changes in selection behavior.
