---
name: plan-done
description: "Define acceptance criteria and a practical verification plan when the user invokes plan-done or asks to establish success criteria or plan verification. Use focused read-only investigation and clarify blocking user decisions. A request only to implement work, write tests, or run checks does not activate this planning skill."
---

# Define verification

Turn an agreed objective into acceptance criteria and a practical verification plan. Accept a task brief or equivalent context; no other skill is a prerequisite. The work may concern implementation, investigation, documentation, design, or another deliverable.

Work read-only except for saving a requested plan. Writing tests, creating fixtures, running checks or experiments, and changing environments are separate activities.

## Ground expected results

Start with the conversation, agreed requirements, and authoritative contracts. Inspect relevant available sources. Existing tests and current behavior help explain the system; they do not determine correctness when the task intentionally changes behavior. Explain conflicting expectations instead of silently choosing between them. Preserve settled choices and flag intended behavior that could break existing API clients or other consumers.

Derive expected results from requirements and suitable independent references or examples. A check that repeats the implementation's assumptions may reproduce its mistakes. Keep requirements, observations, hypotheses, and unresolved choices distinct. Resolve factual gaps when practical without performing the underlying task.

Use the resources that exist. A repository, fixture, database, runnable environment, or automated test is not required to write a useful plan. Identify missing resources and their effect on verification. Distinguish documented commands from commands known to have run successfully.

## Resolve blocking decisions interactively

If a user decision prevents useful acceptance criteria or a verification plan, ask a focused question. Explain which expectation depends on the answer. Reuse available answers and continue independent planning while waiting. Do not invent product behavior or treat elapsed time as an answer.

Leave unknowns that the task should investigate unresolved. Assess an investigation through relevant evidence, consideration of competing explanations, and justified conclusions. An inconclusive finding with clear limits can be a valid result; do not require a predetermined diagnosis.

If tools or environments are unavailable, list them as prerequisites or limits. Do not force a question when useful planning can continue. If a user decision still blocks part of the plan, label that part provisional.

## Connect requirements to checks

For each requirement that matters to completion, describe:

- The expected result, observable behavior, or review criterion.
- A suitable check, measurement, example, scenario, or review.
- The evidence that would support a conclusion and how to interpret it.
- Required resources or conditions, and what the assessment could leave unresolved.

Include failure and boundary cases that could expose a meaningful defect. Fit coverage and effort to the task's consequences and uncertainty. Address compatibility when relevant. An exact text correction may need only a diff; a consequential behavior change may need several complementary checks.

Choose checks that could distinguish a satisfactory result from a plausible but incorrect one. Specify the artifact or behavior to observe. State what indirect evidence, such as a success message or existing test, would leave unverified. Identify important requirements with no adequate available check.

Use measurements or qualitative judgment as appropriate. When several outcomes could be acceptable, define review criteria. Ground numerical thresholds in agreed requirements or evidence; ask about choices that affect acceptance instead of inventing precision.

Illustrative plan for an agreed requirement that a failed import leaves stored records unchanged:

> Capture the initial records in a disposable test database. Force a later write to fail after an earlier write succeeds during the import. Confirm the import reports failure and the stored records still match the baseline. This requires a test database and a way to trigger the failure. The check is planned, not performed.

For a design review, criteria could instead require comparison against consumer requirements, compatibility commitments, and agreed scenarios. A useful review need not produce a numerical score or one predetermined answer.

## Deliver the plan and stop

Present the plan in the conversation. Use short prose, a table, or another suitable format. The concerns above are not mandatory headings or an exhaustive test inventory. Refer to established context and maintained artifacts instead of duplicating them. Save a file when requested.

Finish when the expected results, checks, evidence, prerequisites, and limits are clear enough for the next step. Distinguish planned checks from checks already performed. A verification plan does not establish that the work passes.

The plan does not grant execution permission. If the user has also authorized execution, it can follow as separate work without another approval gate.
