# Authoring notes for plan-issue

Use this reference when maintaining `plan-issue`.

## Where the rules come from

The workflow comes from one manual run on 2026-12-28 in a private repo. The
user ran `plan-scope`, `plan-done` and `plan-approach` one at a time, then
asked to save the results as an issue folder. These rules address what that
run had to fix by hand:

| Rule | What happened in the run |
| --- | --- |
| Reuse a step's output already in the conversation | All three steps had run before the save request. Rerunning them would have repeated questions already answered. |
| Stop and ask when a later step breaks a settled decision | plan-scope settled on a folder layout. plan-done then found that the tool that writes those files refuses that layout. The user picked a new choice, and the brief had to be updated to match. |
| Rewrite output for a fresh session | The conversational brief said "established context" and relied on earlier tool output. The saved brief needed the store layout, decisions and dated observations written out. |
| Frontmatter in `brief.md` | Added after the fact so a generated index could read each issue's state. |
| Planned checks apart from checks run | The verification plan mixed "planned" checks with facts already read from the code. They were split into an "Already observed" section. |
| Never commit | The run ended with a separate commit and PR request. |

The file layout, frontmatter fields and status values match the index
generator that run used (`issues/build-index.py`). When no generator
exists, the skill keeps a hand-written index instead. These are local design
choices, not measured gains.

## Selection checks

The skill is manual (`disable-model-invocation: true`). Check that normal
discovery doesn't select it, and that the explicit invocation does.

| Request | Expected selection |
| --- | --- |
| `/plan-issue add CSV export to the report page` | Select explicitly. |
| `Save the brief, verification and approach as an issue.` | Select only when invoked. Otherwise none. |
| `Scope this request.` | Skip. Use `plan-scope`. |
| `How should I approach the migration?` | Skip. Use `plan-approach`. |
| `Implement the issue in issues/report-export/.` | Skip. Implementation, not planning. |
