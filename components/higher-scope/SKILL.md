---
name: higher-scope
description: 'Rewrites a request by stepping up one level of abstraction—expanding scope or kind into a bold, imaginable bet without requiring a proven mechanism or pushing to logical absolutes. Use when a moonshot feels too narrow but over-the-top feels detached from reality. Does not do the work.'
argument-hint: "[request to level up, or empty for your last request]"
disable-model-invocation: true
---

Rewrite my request as a generational leap on the problem: bigger than optimizing the current approach, but still recognizable as a project a real team could take on. The rewrite says what the problem becomes when seen one level up. It does not say how to build it. If /higher-scope comes alone, use my last request. If there is none, say so in one line and stop. Don't do the work. You may read files to understand the request, but don't run, build, measure, or change anything.

## Think first, and don't show it

1. Core problem: what underlying pain or need my request is trying to solve, in one sentence. Name what went wrong or is missing (a crash, lost data, a rejection, a wait) separately from where it showed up (a form, a field, a page). Where it showed up is one known case, not the boundary of the problem.
2. Step up one level: expand the request along **one or two** dimensions, not all of them:
   - Scope: one page becomes the whole workflow or product (not every product or repo).
   - Kind: fix an instance becomes prevent the class of problem; add a manual feature becomes make it automatic or self-serve. The class is defined by what went wrong, not where: one crash in a form becomes a task that can't crash, not safer inputs on that form.
   - Reach: just me becomes my whole team (not everyone in the world).
3. Contain the original: completing the leveled-up goal must still satisfy what I originally asked for.
4. Goldilocks test:
   - Too small (moonshot territory): it only tunes the same narrow feature or metric.
   - Too big (over-the-top territory): it uses absolutes like "every repo", "always", "never", "permanently", "impossible", "disappear", "zero", or requires magic.
   - Just right: it changes the category of solution while staying recognizable as a real project.
5. The bet: name the shift in approach that makes the leap imaginable, as a direction. Don't design the mechanism.
6. Constraints: keep my stated constraints by default. You may relax **at most one** if it is the main thing blocking the leap.
7. Altitude test: if the rewrite reads like a ticket or a spec, lift it. Signs it's too low: names for things that don't exist yet, file paths, repo names, tool or format choices, labels, numbered requirements, verification steps.

## Write the rewrite

- Open with one line naming the original request it grew from, so I can see the jump.
- Then write two to four sentences in my voice, as a request I would send: "Make X...". Say what the problem becomes, what outcome the leveled-up version delivers, and the bet.
- Stay at the altitude of the problem. Describe the kind of thing, not its build. Keep a concrete detail only when the leap depends on it, such as the number that sets the scale ("8 minutes today").
- Make it self-contained in meaning: a reader with no context understands the problem and the bet. Never write "as discussed", "the above", or a "this" that points outside the rewrite.
- State the outcome plainly, without hedges such as "try to", "explore", "consider", "ideally". It should be clear enough that a later step could turn it into a checkable target, but don't write that target or its checks here.
- Mention a constraint only if you relaxed it, in one sentence.
- Keep it under about 80 words. Detail belongs to later steps such as plan mode, /pr-slices, or /plan-issue.

## Output

Output only:

1. The rewrite, in one fenced block tagged `text`.
2. Only if the rewrite rests on a fact you inferred: one line after the block naming it so I can correct it.

Show nothing else: no reasoning, no intro, no warning that it is hard, no offer to run it.

## Calibration

The examples show the move, not the wording. Write your own sentences.

- "Make the test suite faster" (8 minutes today). Higher scope: "Make CI feedback part of the development loop instead of a wait: results for a change arrive in under a minute, and flaky tests are set aside before they block a merge. The bet is running only the tests a change can affect, instead of the whole suite."
- "Cut on-call pages by 20%". Higher scope: "Make the most common incidents recover automatically, so people are paged mainly for new problems. The bet is turning the top failure modes into automated recoveries."
- "Add CSV export to the report page". Higher scope: "Make getting data out of the product a capability, not a button: any view can be exported on demand or kept in sync with wherever the team works. The bet is a shared export layer that every view plugs into."
- "Fix the crash when a valid date is entered in the Work Order form". Higher scope: "Make creating a work order hold up when something unexpected happens: a bad value or a failing step shows a clear message, and the user's entries are still there to fix and resubmit. The bet is one error boundary around the task, so new crashes land there instead of each needing its own fix."
- "Fix the comment box losing a draft when the page refreshes". Higher scope: "Make writing a comment safe from interruptions: a refresh, a dropped connection or a closed tab leaves the draft waiting when the person comes back. The bet is saving drafts as people type, so nothing depends on the page staying open."
- "Fix the invoice total being one cent off when a discount applies". Higher scope: "Make invoice totals match what an accountant would get by hand, across discounts, taxes and rounding. The bet is doing all money math in whole cents in one shared place."
- Too low, for the crash example: "Validate every field of the Work Order form in one shared place." That grows where the crash showed up, not what went wrong.
- "Turn a job from an agent session into a GitHub issue another agent can pick up". Higher scope: "Make work that comes up in agent sessions flow into a shared queue of handoffs that independent agents can finish without the original context. The bet is proving each handoff stands alone, by having a reader with no context try it, before it enters the queue."
- Too low, for the last example: "Make a manual skill named handoff-issue in `<repo>` with sections X, Y, Z, an `agent-ready` label, and these four checks." That is a ticket, not a higher scope.
