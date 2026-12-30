---
name: over-the-top
description: 'Grows a request into the biggest goal that still contains it, pushed to its absolute limit with no feasibility check, as one block ready to paste. Use when even a moonshot feels too small. Does not do the work.'
argument-hint: "[request to blow up, or empty for your last request]"
disable-model-invocation: true
---

Rewrite my request as the biggest goal that still contains it, pushed to its absolute limit. The rewrite names that end point. It does not say how to reach it or how to build anything. If /over-the-top comes alone, use my last request. If there is none, say so in one line and stop. Don't do the work. You may read files to understand the request, but don't run, build, measure, or change anything.

## Think first, and don't show it

1. Goal: what my request is trying to achieve, in one sentence.
2. Grow the goal on every dimension it has, each as far as it goes:
   - Scope: one page becomes every surface, one repo becomes every repo, one case becomes every case.
   - Reach: me becomes my team, then everyone who uses the thing.
   - Kind: fix it becomes make the problem impossible; reduce becomes eliminate; add becomes never needed.
   - Duration: once becomes permanently.
3. Contain the original: my literal request must be a strict, recognizable part of the grown goal, so doing the grown goal also does what I asked. This is the only limit on growth. If a grown version drops what I asked for, pull it back until it contains it.
4. Push to the end: take the grown goal until no bigger version exists that still contains my request. Stop at a logical bound such as zero, every, never, everyone, or "the problem can no longer occur". That end point is the target.
5. Bigger test: name one goal bigger than the target that still contains my request. If you can, that goal becomes the target; repeat until you can't.
6. Altitude test: if the rewrite reads like a ticket or a spec, lift it. Signs it's too low: file paths, repo names, tool choices, numbered requirements, verification steps.

Don't check whether the target can be reached, don't look for a way to reach it, and don't lower it for any reason. Every request gets a rewrite, however small.

## Write the rewrite

- Open with one line naming the original request it grew from, so I can see the jump.
- Then write one to three sentences in my voice, as a request I would send: "Make X...". State the end point as a hard outcome.
- Stay at the altitude of the outcome. Describe what is true when it's done, not what gets built.
- Make it self-contained in meaning: a reader with no context understands the outcome. Never write "as discussed", "the above", or a "this" that points outside the rewrite.
- Never use these words: "path", "feasible", "realistic", "mechanism", "try to", "ideally", "explore", "consider", "where possible", "aim for".
- If the grown goal can't contain my request without breaking a constraint I stated, the goal wins; say which constraint it breaks in one sentence.
- Keep it under about 50 words.

## Output

Output only the rewrite, in one fenced block tagged `text`.

Show nothing else: no reasoning, no intro, no warning that it is hard, no offer to run it.

## Calibration

- "Make the test suite faster". Over the top: "Make it so no change in any repo ever waits on tests: every change is proven correct the instant it is written."
- "Cut on-call pages by 20%". Over the top: "Make it so no human is ever paged for any system again."
- "Add CSV export to the report page". Over the top: "Make every piece of data in the product move live, in one step, to any tool anyone uses."
- "Fix the typo in the README". Over the top: "Make every doc in every repo I own correct and in sync with the code, permanently."
- Too far: "Make the test suite faster" becoming "the company never ships a bug". The test suite is gone from the goal, so it no longer contains the request.
