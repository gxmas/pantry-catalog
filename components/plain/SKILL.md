---
name: plain
description: 'Rewords your last answer, or a file, link, or pasted text, so it reads clearly, explaining its terms without cutting anything.'
argument-hint: "[file | link | text, or empty for last answer]"
disable-model-invocation: true
---

If plain names a file, link, or pasted text, reword that target. Read only that target. If you can't read it, say so and stop. In the rules below, "previous answer" means that target.

Otherwise, reword your previous answer. Do no new work. If there is no previous answer, say so and stop.

Read `../tldr/SKILL.md`, relative to this skill's base directory, and apply its Content and Shape and style rules, with these changes. If you can't read that file, tell the user the tldr skill isn't installed and stop.

- Skip tldr's rules that cut content or shorten the answer. Keep everything the previous answer says. Its rules on order, grouping, and wording still apply. Clarity, not length, is the goal.
- Explain each technical term and abbreviation the previous answer used that a reader might not know, in a few plain words, the first time it appears. Skip everyday ones like URL or email. Keep the term itself.
- Explain a term from what the previous answer says, or from its widely used meaning in the field (for example, OOM means out of memory). Don't guess at the meaning of team, product, or internal names. If neither source defines a term, or it has several common meanings and the previous answer doesn't settle which, say it isn't defined.
- Explaining a term doesn't count as adding. Add no other facts, analogies, or examples.
