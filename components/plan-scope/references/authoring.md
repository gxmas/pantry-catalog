# Authoring guidance and selection checks

Use this reference when maintaining `plan-scope`.

## Guidance sources

The recommendations for focused scope, concise content, imperative steps,
explicit inputs and outputs, appropriate discretion, and progressive disclosure
follow the [Codex skills documentation](https://developers.openai.com/codex/skills/#best-practices)
and [OpenAI skill-creator](https://github.com/openai/skills/blob/main/skills/.system/skill-creator/SKILL.md).

The framing workflow, clarification policy, read-only boundary, examples, and
optional brief organization are local design choices. Punctuation, heading
capitalization, and emphasis are local style defaults. These choices are not
claims of demonstrated gains in model performance.

## Selection checks

When changing the skill's name, description, or other selection metadata, check
representative requests that should select it and similar requests that should
skip it. Use the target runtime's normal skill discovery when available. Check
which skill is actually loaded, rather than inferring selection from the reply.

| Request | Expected selection |
| --- | --- |
| `$plan-scope Define the scope and completion criteria for the report-expiry change.` | Select explicitly. Update the invocation if the skill is renamed. |
| `Turn this request into a task brief: investigate why the nightly export sometimes omits its final page.` | Select through normal discovery. |
| `Help me scope an assignment to review the pagination proposal and define what the reviewer should deliver.` | Select through normal discovery. |
| `Fix the intermittent missing-page bug in the nightly export.` | Skip. An implementation request does not activate framing merely because its cause is unknown. |
| `Implement the approved fourteen-day report-expiry policy.` | Skip. The requested activity is implementation. |
| `Explain the difference between cursor and offset pagination.` | Skip. The requested activity is explanation. |

Keep selection results separate from behavior after loading. The existing
`tests/frame-task/benchmark.py` (from when the skill was named frame-task) supplies the skill inline, so its results do not
test normal discovery. Record the runtime and checks performed. Label static
assessments and unavailable runtime access explicitly.
