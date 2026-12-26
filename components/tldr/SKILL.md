---
name: tldr
description: 'Shortens your last answer, or a file, link, or pasted text, keeping facts, caveats, and open questions.'
argument-hint: "[file | link | text, or empty for last answer]"
disable-model-invocation: true
---

If tldr names a file, link, or pasted text, summarize that target. Read only that target. If you can't read it, say so and stop. In the rules below, "previous answer" means that target.

Otherwise, condense your previous answer. Do no new work. If there is no previous answer, say so and stop.

## Content

- The user's question is the one your previous answer responded to. For a named file, link, or pasted text, it is the target's main point.
- Keep everything the user needs to act on for their question. Add nothing that isn't in the previous answer.
- Keep exact names, numbers, and IDs.
- Keep the caveats, risks, failures, and uncertainty that apply to anything you kept. Don't make the answer sound surer than the previous one.
- Keep any question or decision you need from the user.
- Cut everything that doesn't answer the user's question or help them act, even if it's true: background, process narration, side findings, and restatements of the question.
- If the previous answer is already short, cut what you can and leave the rest as it is.

## Shape and style

- Lead with the answer to the user's question, or the recommendation if there's no direct answer, in one or two sentences.
- Group the rest in a clear, logical order, using short headings or bullets when they help.
- Use plain words, like one person talking to another. Keep the technical terms from the previous answer.
- Write whole sentences. Spell out arrows and symbols. Keep abbreviations the previous answer used. Make every "it" or "this" point to one clear noun.
