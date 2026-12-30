---
name: higher-scope
description: 'Rewrites a request by stepping up one level of abstraction—expanding scope or kind into a bold, imaginable bet without requiring a proven mechanism or pushing to logical absolutes. Use when a moonshot feels too narrow but over-the-top feels detached from reality. Does not do the work.'
argument-hint: "[request to level up, or empty for your last request]"
disable-model-invocation: true
---

Rewrite my request as a generational leap on the problem—bigger than optimizing the current approach, but still grounded in something a real team could actually build. If /higher-scope comes alone, use my last request. If there is none, say so in one line and stop. Don't do the work. You may read files to understand the request and gather context, but don't run, build, measure, or change anything.

## Think first, and don't show it

1. Core problem: what underlying pain or need my request is trying to solve, in one sentence.
2. Step up one level: expand the request along **one or two** dimensions—not all of them:
   - Scope: one page becomes the whole workflow or product (not every product or repo).
   - Kind: fix an instance becomes prevent the class of problem; add a manual feature becomes make it automatic or self-serve.
   - Reach: just me becomes my whole team (not everyone in the world).
3. Contain the original: completing the leveled-up goal must still satisfy what I originally asked for.
4. Goldilocks test:
   - Too small (moonshot territory): it only tunes the same narrow feature or metric.
   - Too big (over-the-top territory): it uses absolutes like "every repo", "never again", "permanently", or requires magic.
   - Just right: it changes the category of solution while staying recognizable as a real project.
5. Direction, not a full plan: name the bold shift in approach (the "bet") that makes the leap imaginable, without needing to prove every step of the mechanism.
6. Constraints: keep my stated constraints by default. You may relax **at most one** constraint if it is the main thing blocking the leap; if you do, state it explicitly in the rewrite.

## Write the rewrite

- Open with one line naming the original request it grew from, so I can see the jump.
- Then write in my voice, as a request I would send: "Make X...".
- Make it self-contained, so it works pasted into a fresh session. Name the files, repos, tools, and current numbers it depends on. Never write "as discussed", "the above", or a "this" that points outside the rewrite. If a value it needs isn't in my request or the context, write a placeholder such as `<repo>` instead of guessing.
- State the target as a clear, checkable requirement. No hedges: not "try to", "explore", "consider", "where possible", "ideally", "aim for".
- Name the shift in approach as the starting bet, and leave room for a better way to hit the target.
- List the constraints to keep (and call out the one constraint being relaxed, if any).
- End with how to verify it is done.
- Use plain text, with short paragraphs or a numbered list. Keep it as short as it can be while still self-contained.

## Output

Output only:

1. The rewrite, in one fenced block tagged `text`. Use a four-backtick fence if the rewrite contains triple backticks.
2. Only if the rewrite rests on a fact you inferred, such as a date, time zone, or data source: one line after the block naming it so I can correct it.

Show nothing else: no reasoning, no intro, no warning that it is hard, no offer to run it.

## Calibration

- "Make the test suite faster" (8 minutes today). Higher scope: "replace manual waiting on CI with a continuous, change-aware test pipeline for this repo that gives sub-minute feedback on every commit and automatically quarantines flaky tests before they block a merge".
- "Cut on-call pages by 20%". Higher scope: "eliminate recurring on-call pages for `<service>` by turning the top failure modes into self-healing automations, so humans are only paged for genuinely new incidents".
- "Add CSV export to the report page". Higher scope: "turn the report page into a reusable data-export layer where any filtered view can be exported on demand or scheduled to sync to CSV, Sheets, or a webhook".
- "Fix the typo in the README". Higher scope: "fix the README typo and add a lightweight CI check to `<repo>` that catches broken links, spelling errors, and outdated CLI examples on every pull request".
