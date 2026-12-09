# Plan Format

The sections of `plans/<slug>.md`, in order: Plan Header, Key Constraints, Decision Record, then the tasks. `/praxis:design` Phase 3 writes them all; `/praxis:iterate` seeds a minimal file with the Plan Header (Goal, User statements and Fixed outcomes), Key Constraints and Resolution Log only.

**The reader** of the tasks is new to this codebase and design, writes idiomatic code given the exact interface and test, and chooses reasonably wherever the plan leaves room. The plan records what they can't know: your decisions (files, signatures, the design's values, the tests proving each task).

## Plan Header

```markdown
# [Feature] Implementation Plan

**Goal:** [One sentence]
**User statements:** [Everything the user said that defines this work, verbatim, one per line, hedges kept: the whole of `.workspace/statements.md` when design wrote one]
**Fixed outcomes:** [From 1.1.8; everything else is means]
**Flow:** [1.1.5 sketch, boundaries tagged codebase | docs | capture | assumed]
**Architecture:** [2-3 sentences]
**Failure mode targeted:** [from 1.1.8]
**Tech Stack:** [Key technologies]
**Tests:** [the whole-suite command with its parallel option; which specs are slow and where they are kept]
```

The user's statements are the reference the plan, the briefs, the reviews and the final report are checked against. A brief carries all of them or names where they are, never a selection. A hedged one ("maybe", "something like") is an open item, never a rule.

## Key Constraints

The 1.1.8 constraint audit, plus constraints carried forward from the ideation file or an earlier plan file. Every item carries a provenance tag:

- `[user]`: the user decided it; quote their words.
- `[fact]`: verified against code or docs; cite where. A code comment, a docstring or an earlier plan's sentence that gives a reason is `[assumed]` until the code it describes has been read. How the existing system works is a `[fact]` about it; that it must keep working that way is `[assumed]` unless the user said so.
- `[assumed]`: an inference or conservative default; later phases treat it as challengeable. `[assumed, open]`: put to the user and not yet answered; the plan builds on the stated lean, and the item goes back to them at the build's check-in.

## Decision Record

Canonical source for the final presentation. A plan written without architects (design's small route) omits the matrix, Architect approaches, Alternatives Considered and Synthesis shape:

- **Chosen approach**: what won and why, one paragraph.
- **Scope**: **Already implemented** (skip if empty), **Actually new**, **Departures from brief** (drops and additions: `brief asked X → plan delivers Y → why`), **Left out (deliberately)**, skip if empty: machinery considered and not built, each with the trigger that would justify it.
- **Per-decision matrix**: `| Dimension (stakes) | Decides | M | P | C | Pick (conf). Rationale |`, over the decisions where architects diverged. Cells `✓✓` / `✓` / `✗`, relative within the row. **Stakes** (high/med/low): cost of a wrong pick in feature impact, reversibility, visibility. **Confidence** (high/med/low): one `✓✓` = clear, two = close call, all `✓` = doesn't matter. The rationale names the **crux to flip**: what would justify the heavier pick. Sort by stakes (high first), then confidence (low first).
- **Worth your input**: Net statements for medium-or-lower-confidence, material-stakes decisions; skip if none. One per adjustment (base + borrow, hybrid) or per high-stakes medium-confidence deep dive (pick-per-dimension); drop any you can't fill: `### <decision>` with **In tension** (dim A ↔ dim B), **Architect positions** (M=…, P=…, C=…), **Net** (direction + specific reason), **Crux to flip**.
- **Architect approaches** (a paragraph each, chosen one marked).
- **Alternatives Considered**, per non-chosen architect: package in 2-3 sentences, the matrix decisions it diverges on, why rejected (tied to those), bits salvaged.
- **Synthesis shape** (label + coupling paragraph): **pick-per-dimension** (independent decisions; take the matrix winners), **base + borrow** (picks cluster on one architect), or **true hybrid** (orthogonal picks).
- **Resolution Log**, one entry per finding from 1.5 and the trim pass:
  ```
  - **<finding title>** (severity: Critical | Important | Suggestion; angle: <attack angle>)
    - Confidence: <0-100>
    - Resolution: Fixed (code | doc | framing | scope) | Deferred | Rejected (by analysis | by user direction; sticky)
    - Detail: <what was done; for "by user direction" quote the user's actual words>
    - Cost (if Fixed code): <LoC / complexity / perf>
    - Revisit trigger (if Deferred): <signal>
  ```
  Every finding gets a logged resolution; sticky rejections are never re-litigated, reframed or not. A re-run treats entries `/praxis:iterate` appended later (angle: iterate) as record, not corruption.

## Task structure

A task is the smallest unit carrying its own test cycle and worth a fresh reviewer's gate: fold setup, config, scaffolding and doc steps into the task whose deliverable needs them; split only where a reviewer could reject one task while approving its neighbor.

**Task 1 is Slice 0** whenever any boundary is `docs` or `assumed`: the thinnest end-to-end path through every boundary with one real input, raw capture committed at each. Its acceptance criterion is the captures plus one real output checked against the fixed outcome, never a unit test against an invented response. Contracts later tasks build to come from its captures, marked `provisional until Slice 0`; `/praxis:implement` runs Slice 0 first and pins them before dispatching any task that touches an unobserved boundary or builds to such a contract; a task that does neither may start beside it.

For documentation deliverables: list `diataxis:diataxis` under **Skills to activate** (ships as a separate plugin; the name-resolution rule applies — if it resolves in neither namespaced nor bare form, surface `/plugin marketplace add moiri-gamboni/diataxis-skill` as what's missing), and name the kind(s) the deliverable serves in the task title and acceptance criteria — "update the how-to for X", "extend the Y reference" — never a bare "update docs". Feature work almost always touches how-to guides and reference, sometimes explanation, almost never tutorials. The kind classification belongs in the plan; the form rules stay in the skill.

## Quality rules

**A step is done when the implementer can write exactly one reasonable thing from it**: unambiguous, not complete. A test step gives the test's name and assertions with the design's exact values; a code step the signature, file and pinned values, with a body only for an algorithm those don't determine or exact user-facing text the design fixes; a verification step the command and its passing output; a reference to another task goes through its Interfaces block. Lines that decide nothing ("TBD", "handle edge cases", "similar to Task N", an undefined type) are the opposite failure to transcribing code.

**Plan vocabulary stays in the plan**: task numbers, finding IDs, matrix dimensions, mode labels and architect names never reach code, comments, commit messages or docs, which say the reason in the domain's words.

## Self-review

After writing, check and fix inline: (1) every user statement and requirement maps to a task, and no task hardens a hedge into a rule; (2) every step meets the Quality rules: no gap, and no body the signature and tests already determine; (3) names match across tasks; (4) each task touches ≤2-3 files; (5) no requirement reads two ways; (6) reverse outcome trace: every task, guard, knob, field and test serves a fixed outcome or named external constraint, else cut it or move it to Left out; (7) Slice 0 captures every `docs`/`assumed` boundary before any task parses it; (8) code blocks dominating the plan → swap bodies for signatures and assertions; (9) every test spec has a size, and no slow one sits in the default command.

## Task template

````markdown
### Task N: [Component]

**Skills to activate:** [only skills the implementer would not load by itself, e.g. `diataxis:diataxis`, `praxis:frontend-design`; omit the line otherwise]
**Files:** Create `exact/path/file.py` · Modify `exact/path/existing.py` · Test `tests/exact/path/test.py`
**Interfaces** (only when other tasks depend on this one):
- Consumes: [exact signatures from earlier tasks]
- Produces: [exact names, parameter and return types later tasks rely on]

**Acceptance criteria:** [behavior]: [expected outcome]

- [ ] Write failing test `test_name` (fast | slow, kept at …): [assertions, with the design's exact values]
- [ ] Run `<this task's test command>`; verify red
- [ ] Implement `function(arg: Type) -> Result` in `exact/path/file.py`
- [ ] Run `<this task's test command>`; verify green
- [ ] Commit
````

Non-behavioral tasks (docs, config, wiring, cosmetics) swap the red-green steps for `- [ ] Verify: <command / render / check + expected result>`.

The red and green runs are the task's own tests; the whole suite runs once per unit and on the merged result, never per step.

Tasks that cross an external boundary or run on infrastructure are rehearsed once the batch is integrated and before its review (`/praxis:implement` Phase 4, or iterate's Wrap), not by the task's own worker: no per-task rehearsal criterion.

Tasks building web UI list `praxis:frontend-design` under **Skills to activate**.
