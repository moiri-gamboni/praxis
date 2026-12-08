---
name: iterate
description: Use when making small changes to something that already exists — a bug fix, a follow-up feature, a scope adjustment, a goal clarification — one item or a batch, whether or not the work came through /praxis:design or /praxis:implement. Not for building something new (that's /praxis:design or /praxis:prototype).
argument-hint: "[items to work through, or source of the list]"
---

# Iterate

Work through small changes to existing work: one item at a time, each routed to the right discipline, decisions recorded in the same artifacts the other workflows read.

**Items:** "$ARGUMENTS"

**Name resolution:** `praxis:`-prefixed skill and agent names are the plugin registrations; a local checkout registers them bare. If a referenced skill or agent resolves in neither form, tell the user what's missing instead of silently substituting a different one.

## Context (once per session)

Detect what exists for the work area:

- Plan file `plans/<slug>.md` (from `/praxis:design`, or a minimal one left by a prior iterate session) and ideation file `plans/<slug>-ideation.md`
- Open PR (`gh pr view`), integration branch
- An older prototype hand-over (`plans/<slug>-handoff.md`): read it as context; new entries go in the plan file

Artifacts present → changes land on their branch and the artifact-effects table applies to the existing files. Nothing present → solo mode: same table, file created lazily (below).

## Say it back first

Your first output, before any work: each item in one line in the user's own terms, and one or two plain sentences on what they will see happen once it is done (what sets it off, what it does, what it leaves out). Check each line against what they already said in this conversation, corrections included; where they disagree, your reading is the wrong one.

Then every behavior-defining choice their words don't settle, as a numbered assumption with the pick you will build. Build on the picks without waiting. Stop for an answer only where a wrong pick changes what gets built and is costly to undo, or an item reads two ways. A hedge of theirs ("maybe", "something like") stays a hedge: never build it as a rule.

Without a plan file these lines are the only requirements record; the Wrap reports against them.

An item that creates a new standalone tool or capability, instead of changing an existing one, gets one bounded search for something that already does it (WebSearch and Exa, a few minutes) before any building, reported with the say-back. The user can skip it in a word.

## Triage (more than one item)

Items that read two ways are clarified before working any (they may be related; partial understanding = wrong implementation); the rest proceed on the say-back's picks. Order: blocking → simple → complex. One item at a time, one semantic commit each.

Items from a review or red-team round → invoke `Skill: "praxis:receiving-code-review"` first; findings verified wrong are pushed back on, not implemented.

## Route each item

Any item that touches an external boundary (API, SDK, CLI/subprocess, file format, database, queue, LLM) → `Skill: "praxis:observe-before-model"` first — docs, one captured call, raw logging — then its route below.

- **Bug / regression / test failure** → `Skill: "praxis:systematic-debugging"` (root cause before any fix; its 3-failed-fixes rule escalates here to a `/praxis:design` conversation, not fix #4), then `Skill: "praxis:test-driven-development"` (failing test reproducing the bug). The fix covers every place the cause lives (that skill's Phase 4, step 2); a place left unfixed is named in the report with the reason.
- **Small new behavior** → `Skill: "praxis:test-driven-development"`. If the "small" feature turns out to need contract decisions across components, stop: that's `/praxis:design` (or `/praxis:implement` if already designed).
- **Non-behavioral item** (docs, config, rename, cleanup) → no new test (the TDD gate: a test pinning source text or shape isn't behavior); the existing suite stays green; verify by running or rendering it.
- **Scope change** → amend the artifacts first (table below), then implement via the matching route above. A user-initiated change needs no confirmation; stop only when it collides with a prior `[user]` decision or sticky rejection — surface the collision in one line and let the user pick.
- **Goal clarification** → record it: a constraint with a provenance tag, or an `[assumed]` → `[user]` upgrade quoting their words. No code unless something now contradicts the clarified goal.

Per item, `praxis:verification-before-completion` gates on the tests the item touches and the typecheck; the whole suite and the end-to-end row are met once for the whole batch, at the Wrap.

Per item, before its commit: `Skill: "praxis:verification-before-completion"`. Delete the processed diagnostics added while investigating (prints of intermediate state), or demote the essential piece into the regression test; the raw capture at a boundary stays. Documented behavior changed → `Skill: "diataxis:diataxis"` (bare: `diataxis`; separate plugin — if it resolves in neither form, surface `/plugin marketplace add moiri-gamboni/diataxis-skill`), classify the kind(s) touched, update those docs.

## Artifact effects

Record only what a future session would otherwise re-litigate: decisions with rationale, rejections with stickiness, fixed-outcome amendments, constraints with provenance, falsifier evidence against prior entries. Everything else lives in commits — the file is not a changelog.

| Item outcome | Effect |
|---|---|
| A bug whose cause is machinery the plan trimmed or leaned out, or a Rejected/Deferred item | Falsifier evidence logged against that Resolution Log entry (angle: iterate) |
| Fix with no decision content | Commit only — nothing recorded |
| Design decision made along the way | Resolution Log entry (angle: iterate); new deliverable → Scope "Actually new" line |
| Scope change | **Fixed outcomes** amended, dated; check whether the new scope unsticks prior sticky rejections — the user contradicting their earlier self is the one legitimate unsticking event |
| Constraint / clarification | Key Constraints entry with provenance tag (`[user]` quoting their words / `[fact]` citing / `[assumed]`) |

**Lazy file (solo mode).** On the first entry-worthy event — not before — create `plans/<slug>.md` with only the sections other workflows consume, in the formats of `${CLAUDE_SKILL_DIR}/../design/plan-format.md` (read it; don't invoke `/praxis:design`): Plan Header (Goal, User statements, Fixed outcomes), Key Constraints (provenance-tagged), Resolution Log. No matrix, no tasks, no architect sections — those coordinate a pipeline that didn't run. A session with no entry-worthy events creates nothing; that is the correct outcome, not a gap.

## Wrap (after the batch, not per item)

1. **Whole suite once, then real input.** Run the whole suite on the batch's final commit, with the runner's parallel option and its slowest-tests report; note its wall time and each test this batch added that takes over a second. Then check the batch against the say-back lines on real input, not only tests (how: `${CLAUDE_SKILL_DIR}/../verification-before-completion/runtime.md`): drive the changed behavior, don't watch for it to happen. A batch that crosses an external boundary or runs on infrastructure is rehearsed per that file's Rehearsal section, now, so what it breaks is fixed before the review.
2. **Review, sized by what changed.** The sizing rule is the paragraph **Size the sweep by what changed** in `${CLAUDE_SKILL_DIR}/../review/SKILL.md` (read that paragraph; this skill keeps no rule of its own). Trivial → read the diff inline beside the verification evidence. One logical thread → dispatch the reviewers the rule names via Agent on the batch diff, briefed with the suite's green run (commit, command, result); they report every finding with its confidence: fix those at or above 80, list the ones marked below the bar in the report. Multi-file or risky → `Skill: "praxis:review"` scoped to the batch range, in its Re-Review mode when the batch answers prior review findings.

   Fixing what a Wrap `praxis:review` found is one fix round. When it changed logic it gets one Re-Review (`Skill: "praxis:review"` on the fix diff plus the prior findings), not a fresh review. What the Re-Review still finds is not reviewed again: a Critical or Important leftover is still fixed and re-tested; the rest is declined with the reason, or put to the user when it collides with a `[user]` decision or a fixed outcome. After fixes, re-run the tests they touch and drive again what they changed.

   A delegated build (a `praxis:implementer` or any other agent wrote the code) doesn't move the Wrap: brief the delegate that "the caller reviews this unit", then run steps 1-2 on its diff before the work lands, citing its recorded whole-suite run instead of repeating it when `HEAD` is still that commit. A CI review check is an input, never a substitute.
3. **Report against the say-back.** The done report is the user's check-in: each say-back line with what the real run showed for it (the output, not "tests pass"); each assumption with the pick built, and any made along the way; what was not done or could not be run; the suite's time; how to try it.
4. **Land**, without asking whether to. Open PR → push to its branch. Otherwise follow the user's standing instructions for this repository (push, pull request, merge, deploy). With none, the commits stay local and the report says where they are and the command that pushes them. Only a landing that cannot be undone or reaches other people waits for a yes.
