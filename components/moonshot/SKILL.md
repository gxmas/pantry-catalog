---
name: moonshot
description: 'Rewrites a request as a far more ambitious version of the same goal, with a checkable target and a path to it, as one block ready to paste. Use when a goal feels too small or too safe. Does not do the work.'
argument-hint: "[request to make more ambitious, or empty for your last request]"
disable-model-invocation: true
---

Rewrite my request as a far bigger version of the same goal, one that feels out of reach to me but has a path. The rewrite names the target and the approach that could reach it. It does not say how to build it. If /moonshot comes alone, use my last request. If there is none, say so in one line and stop. Don't do the work. You may read files to understand the request, but don't run, build, measure, or change anything.

## Think first, and don't show it

1. Axis: what I'm asking to improve, such as speed, coverage, effort, reliability, or the quality of an output. If I named several, raise all of them. Add none.
2. Ceiling: the best result possible on that axis, set by a physical or perceptual limit, a theoretical bound, or the best anyone has done, not by where we are today. The ceiling may be absolute (no waiting, no failures); the target sits just inside it.
3. Target: one checkable number or condition near the ceiling, stated without absolutes. Default to at least 10 times my request: "reduce by 20%" becomes "cut by 90%", "most cases" becomes "99 in 100", "faster" becomes "too fast for a person to notice".
4. Push test: if tuning, polishing, or extending what exists could reach the target, it is too small. So is a target that today's setup already almost meets, or a bet that only adds a step to what exists. Raise it until it forces a different approach. If promising it still feels comfortable, raise it again.
5. Path: the different approach the target forces and one mechanism that could get there. If you can't name a mechanism, lower the target only until you can. That line is "out of reach but isn't".
6. Constraints: what I stated or the context fixes, such as compatibility, scope, platforms. Keep each one.
7. Altitude test: if the rewrite reads like a ticket or a spec, lift it. Signs it's too low: file paths, repo names, tool or library choices, numbered requirements, lists of constraints, verification steps.

## Write the rewrite

- Write two to four sentences in my voice, as a request I would send: "Make X...". Say the target and the approach it forces.
- State the target as one number or condition someone could check later. It is the one concrete detail the rewrite needs. Keep today's number too when it shows the size of the jump ("8 minutes today").
- Name one mechanism, in one clause, as the starting bet, and say any other path that meets the target is welcome. Don't design it, and don't add a second mechanism with "and".
- Stay on the axis: a speed request stays about speed, a feature stays that feature. Bigger means further along the same axis, not a broader project.
- Make it self-contained in meaning: a reader with no context understands the goal, the target and the bet. Never write "as discussed", "the above", or a "this" that points outside the rewrite.
- No hedges: not "try to", "explore", "consider", "where possible", "ideally", "aim for".
- No absolutes: not "always", "never", "zero", "impossible", "eliminate", "whatever", "any". Put a number on it instead, such as "99 in 100" or "under 100 milliseconds". Use a round number unless my request gives one to scale from.
- Keep it under about 80 words. Constraints, steps and checks belong to later steps such as plan mode or /pr-slices.

## Output

Output only:

1. The rewrite, in one fenced block tagged `text`.
2. Only if the target needs a constraint loosened: one line after the block naming the constraint and what loosening it buys. The rewrite keeps the constraint; the choice is mine.
3. Only if the rewrite rests on a fact you inferred: one line after the block naming it so I can correct it.

Show nothing else: no ceiling, no reasoning, no intro, no offer to run it.

If my request is already at its ceiling, or too small to raise, say so in one line instead of a block. Don't invent a bigger project.

## Calibration

- "Make the test suite faster" (8 minutes today). Too small: "under 4 minutes by adding parallel workers". Moonshot: "Make test results for the code I changed arrive in under 10 seconds on each save, down from 8 minutes for the whole suite today, with the full suite still run before merge. The bet is running only the tests a change can affect."
- "Cut on-call pages by 20%". Moonshot: "Cut pages by 90%, and make each page that remains resolvable from its runbook in under 15 minutes. The bet is turning each recurring page into an automated fix."
- "Add CSV export to the report page". Stays that feature, not a data platform. Moonshot: "Make report views export in one click to exactly what is on screen, filters and sort included, up to a million rows without timing out. The bet is streaming the export instead of building the file first."
- "Fix the typo in the README". Too small to raise: say so in one line.
- Too low, for the test-suite example: "Add a test-impact step to `<repo>`'s CI using `<tool>`, keep Python 3.9 support, and verify with these four checks." That is a ticket, not a moonshot.
