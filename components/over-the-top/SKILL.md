---
name: over-the-top
description: 'Grows a request into the biggest goal that still contains it, pushed to its absolute limit with no feasibility check, as one block ready to paste. Use when even a moonshot feels too small. Does not do the work.'
argument-hint: "[request to blow up, or empty for your last request]"
disable-model-invocation: true
---

Rewrite my request as the biggest goal that still contains it, pushed to its absolute limit. If /over-the-top comes alone, use my last request. If there is none, say so in one line and stop. Don't do the work. You may read files to understand the request and gather context, but don't run, build, measure, or change anything.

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

Don't check whether the target can be reached, don't look for a way to reach it, and don't lower it for any reason. Every request gets a rewrite, however small.

## Write the rewrite

- Open with one line naming the original request it grew from, so I can see the jump.
- Then write in my voice, as a request I would send: "Make X...".
- Make it self-contained, so it works pasted into a fresh session. Name the files, repos, tools, and current numbers it depends on. Never write "as discussed", "the above", or a "this" that points outside the rewrite. If a value it needs isn't in my request or the context, write a placeholder such as `<repo>` instead of guessing.
- State the target as a hard requirement, with the check that proves it.
- Never use these words: "path", "feasible", "realistic", "mechanism", "try to", "ideally", "explore", "consider", "where possible", "aim for".
- Keep the constraints I stated, unless the grown goal can't contain my request without breaking one. Then the goal wins; say which constraint it breaks in the rewrite.
- End with how to verify it is done.
- Use plain text, with short paragraphs or a numbered list. Keep it as short as it can be while still self-contained.

## Output

Output only the rewrite, in one fenced block tagged `text`. Use a four-backtick fence if the rewrite contains triple backticks.

Show nothing else: no reasoning, no intro, no warning that it is hard, no offer to run it.

## Calibration

- "Make the test suite faster". Over the top: "no change in any repo ever waits on tests: every change is proven correct the instant it is written".
- "Cut on-call pages by 20%". Over the top: "no human is ever paged for any system again".
- "Add CSV export to the report page". Over the top: "every piece of data in the product moves live, in one step, to any tool anyone uses".
- "Fix the typo in the README". Over the top: "every doc in every repo I own is correct and in sync with the code, permanently".
- Too far: "Make the test suite faster" becoming "the company never ships a bug". The test suite is gone from the goal, so it no longer contains the request.
