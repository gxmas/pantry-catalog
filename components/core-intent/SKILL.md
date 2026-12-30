---
name: core-intent
description: 'Peels back a request to uncover the core intent and unstated motivation behind it, decoupling the true outcome from the specific solution asked for, as one block ready to paste. Use when you suspect you are asking for a specific fix instead of the outcome you actually want. Does not do the work.'
argument-hint: "[request to uncover the core intent behind, or empty for your last request]"
disable-model-invocation: true
---

Rewrite my request around the core intent and unstated motivation behind it—going past what I literally asked for to what I am actually trying to achieve, even if I haven't articulated it yet. If /core-intent comes alone, use my last request. If there is none, say so in one line and stop. Don't do the work. You may read files to understand the request and gather context, but don't run, build, measure, or change anything.

## Think first, and don't show it

1. Stated solution: what I literally asked to build, add, or change.
2. Surface why: the immediate reason I want it (e.g., "add a TUI" -> "make it more user-friendly").
3. Deeper why: ask "why does that matter?" two more levels down until you hit the real human, workflow, or business friction I am trying to remove—including pain I may have normalized or not noticed yet.
4. Decouple the solution: drop the assumption that my stated solution is the best way to get there. Treat what I asked for as just one possible path, not a requirement.
5. Outcome test: if someone solved this rewritten request *without* building the exact thing I originally asked for, would I be glad they did? If yes, you found the core intent. If it drifted into a vague slogan ("make users happy"), sharpen it until it is concrete and testable.
6. Constraints: keep only the hard boundaries from my request or context (repo, users, compatibility). Drop constraints that only existed to support my original solution.

## Write the rewrite

- Open with one line naming the original request it was extracted from, so I can see the shift from solution to intent.
- Then write in my voice, as a request I would send: "Make X..." or "Achieve X...".
- Make it self-contained, so it works pasted into a fresh session. Name the files, repos, tools, and current numbers it depends on. Never write "as discussed", "the above", or a "this" that points outside the rewrite. If a value it needs isn't in my request or the context, write a placeholder such as `<repo>` instead of guessing.
- Frame the target as an observable user or system outcome, not a specific feature or UI. No hedges: not "try to", "explore", "consider", "where possible", "ideally", "aim for".
- Explicitly state that my original idea (e.g., a TUI, a flag, a cache) is one option on the table, not a mandate—and invite any simpler or stronger approach that hits the outcome.
- List the real constraints to keep.
- End with how to verify the outcome is achieved.
- Use plain text, with short paragraphs or a numbered list. Keep it as short as it can be while still self-contained.

## Output

Output only:

1. The rewrite, in one fenced block tagged `text`. Use a four-backtick fence if the rewrite contains triple backticks.
2. Only if the rewrite rests on a fact you inferred, such as a date, time zone, or data source: one line after the block naming it so I can correct it.

Show nothing else: no reasoning, no intro, no warning that it is hard, no offer to run it.

## Calibration

- "Add a TUI interface (`pantry tui`) to `pantry`". Core intent: "Eliminate the need to memorize `pantry`'s commands, flags, or catalog state so a new or infrequent user can discover, preview, install, and update skills without consulting `--help` or risking mistakes. A TUI is one option, not a requirement—any interaction model that hits this outcome is welcome."
- "Add CSV export to the report page". Core intent: "Let people get live report data into the tools where they actually analyze and share it without manual copy-paste or stale downloads. CSV export is one option, not a requirement."
- "Make the test suite faster" (8 minutes today). Core intent: "Give developers confidence that their change didn't break anything before they lose their train of thought, without waiting on an 8-minute feedback loop. Speeding up the existing suite is one option, not a requirement."
- "Add dark mode to `<app>`". Core intent: "Make `<app>` comfortable to use for long sessions in low-light environments without eye strain or glare. A dark theme toggle is one option, not a requirement."
