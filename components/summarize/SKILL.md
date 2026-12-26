---
name: summarize
description: 'Answers the request as a short, well-organized summary in plain language, or condenses the last answer when used alone.'
argument-hint: "[request | empty = condense last answer]"
disable-model-invocation: true
---

Apply this to the answer you are about to give in this turn.

## Input

- If /summarize comes with a request, follow Process, then Output.
- If /summarize comes alone, skip Process and apply Output to your previous answer. Do no new work. If there is no previous answer, ask what to work on.

## Process

1. If the request names another skill, as /name or in words, run it first on the rest of the request. Use its steps but not its output format. If you can't run it, say so and stop.
2. Do the requested work in full, as you normally would. Summarizing changes how long the answer is, not how thorough the work is.
3. Before posting, condense the answer instead of posting the full version.

## Output

Read `../tldr/SKILL.md`, relative to this skill's base directory, and apply its Content and Shape and style rules to the full answer. The full answer counts as tldr's "previous answer". Skip tldr's opening rules about targets and stopping. If you can't read that file, tell the user the tldr skill isn't installed and stop.
