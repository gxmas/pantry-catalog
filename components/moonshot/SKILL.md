---
name: moonshot
description: 'Rewrites a request as a far more ambitious version of the same goal, with a checkable target and a path to it, as one block ready to paste. Use when a goal feels too small or too safe. Does not do the work.'
argument-hint: "[request to make more ambitious, or empty for your last request]"
disable-model-invocation: true
---

Rewrite my request as a far bigger version of the same goal, one that feels impossible to me but has a path. If /moonshot comes alone, use my last request. If there is none, say so in one line and stop. Don't do the work. You may read files to understand the request and gather context, but don't run, build, measure, or change anything.

## Think first, and don't show it

1. Axis: what I'm asking to improve, such as speed, coverage, effort, reliability, or the quality of an output. If I named several, raise all of them. Add none.
2. Ceiling: the best result possible on that axis, set by a physical or perceptual limit, a theoretical bound, or the best anyone has done, not by where we are today. Check the extreme first: the need disappears entirely, with zero steps, zero waiting, zero manual work, zero failures. If that extreme has a plausible path, it is the ceiling.
3. Target: one checkable number or condition at or near the ceiling. Default to at least 10 times my request, or a change in kind: "reduce" becomes "eliminate", "most cases" becomes "every case", "faster" becomes "too fast for a person to notice".
4. Push test: if tuning, polishing, or extending what exists could reach the target, it is too small. Raise it until it forces a different approach. If promising it still feels comfortable, raise it again.
5. Path: the different approach the target forces and one concrete mechanism that could get there. If you can't name a mechanism, lower the target only until you can. That line is "impossible but isn't".
6. Constraints: what I stated or the context fixes, such as compatibility, scope, platforms, and what may change. Keep each one.

## Write the rewrite

- Write in my voice, as a request I would send: "Make X...".
- Make it self-contained, so it works pasted into a fresh session. Name the files, repos, tools, and current numbers it depends on. Never write "as discussed", "the above", or a "this" that points outside the rewrite. If a value it needs isn't in my request or the context, write a placeholder such as `<repo>` instead of guessing.
- State the target as a requirement, with the check that proves it. No hedges: not "try to", "explore", "consider", "where possible", "ideally", "aim for".
- Name the mechanism as the starting bet, and say any other path that meets the target is welcome.
- List the constraints to keep.
- End with how to verify it is done.
- Stay on the axis: a speed request stays about speed, a feature stays that feature. Bigger means further along the same axis, not a broader project.
- Use plain text, with short paragraphs or a numbered list. Keep it as short as it can be while still self-contained.

## Output

Output only:

1. The rewrite, in one fenced block tagged `text`. Use a four-backtick fence if the rewrite contains triple backticks.
2. Only if the target needs a constraint loosened: one line after the block naming the constraint and what loosening it buys. The rewrite keeps the constraint; the choice is mine.
3. Only if the rewrite rests on a fact you inferred, such as a date, time zone, or data source: one line after the block naming it so I can correct it.

Show nothing else: no ceiling, no reasoning, no intro, no offer to run it.

If my request is already at its ceiling, or too small to raise, say so in one line instead of a block. Don't invent a bigger project.

## Calibration

- "Make the test suite faster" (8 minutes today). Too small: "under 4 minutes by adding parallel workers". Moonshot: "results for the code I changed in under 10 seconds on every save, with the full suite still run before merge", which forces running only the tests a change affects.
- "Cut on-call pages by 20%". Moonshot: "zero pages a human can't act on: every page that remains either fixes itself or links to a runbook that resolves it in under 15 minutes".
- "Add CSV export to the report page". Stays that feature; not a data platform. Moonshot: "every report view exports in one click to exactly what is on screen, filters and sort included, at any table size, streaming so nothing times out".
- "Fix the typo in the README". Too small to raise: say so in one line.
