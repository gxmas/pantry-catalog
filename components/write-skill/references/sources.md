# Sources and evidence for write-skill rules

## Hard constraints (verified)

- Anthropic, Skill authoring best practices:
  https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
  - `name`: max 64 chars, lowercase letters/numbers/hyphens, no XML tags, no
    reserved words "anthropic", "claude".
  - `description`: non-empty, max 1,024 chars, no XML tags.
  - Metadata preloaded at startup; SKILL.md and other files read on demand.
- Codex, Build skills: https://learn.chatgpt.com/docs/build-skills
  - Skill names and locations share up to 2% of the context window, 8,000
    chars if unknown. Over the limit, descriptions are shortened first.
    The limit does not apply to SKILL.md read after selection.
- Repo `README.md` (Develop): skills at `skills/<name>/SKILL.md`;
  `scripts/release.sh` packages only Git-tracked files.

## Vendor guidance (unmeasured)

Neither vendor cites measurements for these.

- Anthropic: concise, assume the model is capable; match degrees of freedom to
  fragility; one default with an escape hatch; description in third person,
  what and when; consistent terminology; concrete examples; body under 500
  lines; references one level deep; evaluations before extensive docs; test on
  every target model.
- Codex: one job per skill; instructions over scripts unless deterministic
  behavior is needed; imperative steps with explicit inputs and outputs; test
  prompts that should select the skill and similar ones that should skip it.

## Local evidence (ai-kit)

- `docs/frame-task-benchmark/README.md`: a prose rewrite of plan-scope (then named frame-task) scored
  120/120 vs 119/120 (1 win, 11 ties); no demonstrated quality gain. 17.1%
  fewer total input tokens, almost all cached input; not a stable cost claim.
- `docs/frame-task-refinements-benchmark/terminal-run/README.md`: 159/160 vs
  160/160 over 32 completed trials; 8 multi-turn trials failed from a runner bug.
- Limits: one model (`gpt-6.1-sol`), self-authored cases, ceiling effect, no
  no-skill control, LLM grading.

## Implication

Content choices, description quality, and evaluation have stated or observed
effects. Surface style (bullets vs prose, emphasis, punctuation) has no
measured effect in any source above. The terse imperative prose rule is a user
requirement, not a demonstrated performance gain.
