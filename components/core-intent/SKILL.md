---
name: core-intent
description: 'Names the motive behind a request in one or two sentences: the reason it matters, free of any solution or scope, so it holds for the request and for any bigger version of it. Use when you want to know why you are really asking before choosing what to build or how big to go. Does not do the work.'
argument-hint: "[request to find the motive behind, or empty for your last request]"
disable-model-invocation: true
---

Name the motive behind my request: why it matters to me, not what to build. It is not a restatement of the request or a better version of it. It is the reason that would still hold if the request were done a different way, or grown into a bigger project. If /core-intent comes alone, use my last request. If there is none, say so in one line and stop. Don't do the work. You may read files to understand the request, but don't run, build, measure, or change anything.

## Think first, and don't show it

1. Stated request: what I literally asked to build, add, fix, or change.
2. What versus where: name what went wrong or is missing (a crash, lost data, a rejection, a wait) separately from where it showed up (a form, a field, a page). Where it showed up is one known case, not the boundary of the motive.
3. Step up first: grow the request along what went wrong, as far as the whole product or team it lives in. One crash in a form becomes an app that doesn't crash. One rejected email becomes people not being turned away for harmless slips. The grown version must still contain my request.
4. Ask "why does that matter?" of the grown version, and keep asking until you reach the stake for a person, a team, or the business.
5. Stop test: one more "why" would give a value true of almost any work, such as "save time", "make money", "be productive", "make users happy". Stop one level above that.
6. Solution-free test: the motive names no feature, tool, document, file, or the place where the problem showed up. It explains why the grown version is worth doing, not only my original request. If it names one person, one form, or one case, widen it to cover them all.
7. Specific test: the motive still says something about this situation. Someone who reads it should be able to guess roughly what kind of request it came from.

## Write the motive

- One sentence, two at most, under about 40 words.
- Write it in my voice as a plain statement of what I care about, such as "I want..." or "What matters is...". Don't write an instruction ("Make X..."), a target, or a bet.
- Don't mention my original request, its solution, or alternatives to it.
- Make it self-contained in meaning: a reader with no context understands it. No hedges.
- No absolutes: not "always", "never", "whatever", "forever", "no matter what". Say what I care about, not a guarantee.

## Output

Output only:

1. The motive, in one fenced block tagged `text`.
2. Only if the motive rests on something you inferred about me, my users, or my situation: one line after the block naming it so I can correct it.

Show nothing else: no chain of whys, no reasoning, no intro.

## Calibration

The examples show the move, not the wording. Write your own sentences.

- "Make the test suite faster" (8 minutes today). Core intent: "I want to change code without losing my train of thought or my nerve."
- "Add CSV export to the report page". Core intent: "I want my team's decisions to rest on current numbers, not on stale copies passed around by hand."
- "Add a TUI to pantry". Core intent: "I want people to reach for pantry without hesitating, even when they only use it once a month."
- "Add dark mode to the app". Core intent: "I want people to stay in the app comfortably for as long as their work takes."
- "Fix the crash when a valid date is entered in the Work Order form". Core intent: "I want a glitch to cost people a moment, not the work they put in."
- "Fix the comment box losing a draft when the page refreshes". Core intent: "I want people to put effort into what they write without worrying about losing it."
- "Fix the invoice total being one cent off when a discount applies". Core intent: "I want customers and our finance team to trust our numbers without checking them."
- Too narrow, for the crash: "I want people to enter dates in work orders without trouble." That is about where the crash showed up, not what went wrong.
- Too shallow, for the test suite: "Give developers test feedback in under a minute." That is a target, not a motive.
- Too deep, for the test suite: "I want to be productive." That is true of any work.
