# The Prompt-to-PR Skill Pipeline

AI coding agents excel at **bounded execution** (small, verifiable diffs with clear guardrails) and struggle with **ambiguous or sprawling epics**. Conversely, humans often jump straight to a narrow implementation detail (an XY problem) before stepping back to ask whether they are solving the right problem at the right altitude.

This suite separates **thinking** from **building**. None of the planning skills modify code—each outputs a single, self-contained prompt block that you can inspect, edit, or chain into the next skill before handing off to a coding agent.

## The Skills

| Skill | Direction | What It Does | When to Use |
| :--- | :--- | :--- | :--- |
| **`/core-intent`** | Dig **down** | Peels back your stated solution to uncover the underlying outcome and friction. Treats your original idea as optional. | You suspect you're asking for a specific feature instead of the outcome you actually want. |
| **`/moonshot`** | Push **further** | Pushes 10x along the *same narrow axis* with a concrete starting mechanism. Keeps all constraints. | Your scope is right, but your target is too timid. |
| **`/higher-scope`** | Step **up** | Expands 1-2 adjacent dimensions (feature -> workflow, instance -> class of problem) into a bold, buildable bet. May relax one constraint. | A moonshot feels too narrow, but `over-the-top` feels detached from reality. |
| **`/over-the-top`** | Push **past** | Expands every dimension to its logical absolute ("every repo", "permanently", "zero") with no feasibility check. | You want to break out of incremental thinking and see the theoretical limit. |
| **`/pr-slices`** | Slice **down** | Decomposes an ambitious spec into a sequenced chain of small, independently mergeable PR prompts. | You have a great spec from the skills above and want to hand it to a coding agent safely. |

## Recommended Pipelines

### 1. The Standard Feature Upgrade (Most Common)
- Flow: `Raw idea -> /core-intent -> /higher-scope -> /pr-slices -> Coding Agent (PR by PR)`
1. **`/core-intent`** strips away premature solutions so you don't scale up the wrong idea.
2. **`/higher-scope`** elevates the real problem into a cohesive, buildable project.
3. **`/pr-slices`** breaks that project into 3-5 small PRs that each leave `main` green.
4. **Coding Agent** executes PR 1 in a fresh session -> you review and merge -> paste PR 2 into a fresh session.

### 2. The Architecture Stress-Test
- Flow: `Raw idea -> /higher-scope -> /core-intent -> Plan Mode`
Use this when you already have an ambitious plan and want to test whether you're over-investing in the wrong mechanism. `/higher-scope` shows the full weight of your current path; `/core-intent` then asks whether a simpler mechanism could hit the same outcome.

### 3. The Fast Optimization
- Flow: `Raw idea -> /moonshot -> Coding Agent (or /pr-slices if multi-PR)`
Use this when you *know* the feature or metric is right (e.g., test speed, export latency) and you just want to avoid settling for a minor tweak.

## Rules of Thumb for Coding Agents

- **Never paste `/core-intent`, `/higher-scope`, or `/over-the-top` straight into Build Mode.** They are architectural briefs, not tickets. Feed them to **Plan Mode** or **`/pr-slices`** first.
- **One PR slice = one fresh agent session.** Starting each PR with a clean context window prevents drift and keeps diffs small enough for a 5-minute human review.
- **Stop early when a slice is enough.** Because every PR from `/pr-slices` leaves `main` green and shippable, you can ship PR 1 and PR 2, learn from real usage, and skip or adjust PR 3.
