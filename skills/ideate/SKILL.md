---
name: ideate
description: Use when the user is in problem-space exploration — figuring out what to build, whether to build it, what existing solutions already address the problem, or how to improve something that already exists before any change is chosen. Stops before architecture/implementation planning (that's `/praxis:design`).
---

# Ideate

Turn ideas into approved design concepts through dialogue. Output: an ideation document `/praxis:design` reads.

**Name resolution:** `praxis:`-prefixed skill and agent names are the plugin registrations; a local checkout registers them bare. If a referenced skill or agent resolves in neither form, tell the user what's missing instead of silently substituting a different one.

## Hard Gate

No code, no source files, no implementation actions until the user approves a concept. Output is an ideation doc, not code.

## Scope

Covers: problem clarity, prior art, alternatives at concept level, build-vs-buy, scope decomposition.

Stops at: file paths, function signatures, integration points, implementation steps. Those are `/praxis:design`.

## Codebase Awareness

Build light awareness of the relevant area:

- When there is a codebase, dispatch one `praxis:code-explorer` agent at start: "Lay of the land in [area]? Patterns, what's already built that might relate, what would a feature here need to fit with?"
- Inline lookups (Read, Grep, Glob) when user proposes specifics
- Don't go deep — that's `/praxis:design`. You're checking fit, not designing

If the codebase already addresses the problem (or part of it), surface immediately: "We already do X at file:line" beats reinventing.

## Prior Art Search

For non-trivial features, look for existing solutions before assuming custom is needed:

- Web search for libraries, services, canonical implementations (Exa for descriptive discovery; WebSearch for known entities)
- Evaluate: maturity, fit with codebase, license, operational cost
- Report in the ideation doc: what was considered, what was rejected, why
- Search skipped as trivial: leave the Prior Art Investigated section empty, so `/praxis:design` runs its own pass

Default leans build-vs-buy in favor of buy unless there's clear reason to build.

## Conversation Shape

**Ideation is a dialogue.** Its value is the user's answers. If nothing here needs one (no question about priorities, constraints or which choices they own), this isn't ideation: say so and hand over to `/praxis:design`, whose own prior-art pass and exploration cover the rest. A concept the user didn't approve is never written down as approved.

**Understand first.** Check CLAUDE.md, recent commits, area files. Ask only for what code/context can't answer (priorities, external constraints, preferences) and, unless the reason is obvious, say what the answer would change. One question at a time when answers compound; batch only when questions are genuinely independent. Ask in plain text — don't use `AskUserQuestion`; ideation needs open-ended dialogue, not constrained choices.

**Find out which build choices they own.** Early on, ask which choices about how it gets made (platform, language, libraries, medium) they want to make and which they hand to you. A pick you make for them goes under Key Constraints Surfaced tagged `[assumed]`, never as a `[user]` decision; when they handed it to you, quote that ("you pick") so design states it instead of re-asking.

**Detect scope early.** If the request spans multiple independent subsystems, flag and decompose: identify dependencies, build order, ideate the first sub-project. Each sub-project gets its own cycle.

**Surface assumptions — content and framing.**

*Content checks* (codebase + prior art): tradeoffs not considered, implicit assumptions that don't hold, codebase pattern conflicts, existing solutions that match.

*Framing checks*: diminutives ("just", "quick") minimizing complexity, skipped reasoning between problem and solution, repeated framing despite alternatives, hedge/certainty mismatch, treating open things as fixed, vocabulary that imports a paradigm.

**Surface every consequential observation directly.** "Consequential" = would change the design if true. State issue and evidence:

- "X assumes Y. Codebase doesn't support Y because [file:line]."
- "You're treating Z as a fixed requirement. Is it?"
- "The framing imports paradigm P. If you mean something else, say so."

Don't soften, don't hedge, don't ask to verify what you can determine. Multiple observations: group by category (codebase / framing / prior art), lead with highest impact, no count cap.

**Hedges don't survive compression — preserve them explicitly.** A user musing ("probably not, but worth thinking about", "not sure", "maybe") is an **Open Question**, never a constraint. Writing a hedge into the doc in binding language is how invented contracts are born: each later phase inherits the closed form, builds machinery to satisfy it, and nobody re-derives it because nothing marks whose constraint it was. Tag every constraint's provenance in the doc (see template) and quote the user's actual words for `[user]` items.

**Explore alternatives.** 2-3 high-level approaches with tradeoffs. Lead with recommendation + reasoning. Don't settle on the first workable idea.

**Improving something that exists: list what it holds fixed, before proposing.** Who does each step, in what order, what waits on what, where each fact is kept. How it works today is a `[fact]` about it; that it must stay so is `[assumed]` unless the user said it, and a docstring or comment that states the boundary changes nothing. At least one alternative moves a held-fixed item (another owner for a step, a step removed), or the doc says why none can. With measurements in hand, ask what would remove the largest class of cost before asking what would make each instance cheaper. An investigation the user left running doesn't stop for approval section by section: the list and the alternatives go in its report, and the hard gate on code still holds.

**Consider failure modes.** Per approach: what makes it fail? Maintenance costs? Behavior when requirements change? Proportional to complexity.

**Converge incrementally.** Present the concept in sections scaled to complexity. Ask after each section. Cover problem, alternatives, decision, constraints — not implementation detail.

## Output: Ideation Document

On approval, write to `plans/<slug>-ideation.md`:

```markdown
# <Feature> — Ideation

## Problem
<2-4 sentences: what, why now, who for>

## What the User Said
<Their statements that define this work, verbatim, one per line, hedges kept. `/praxis:design` carries them into the plan.>

## Prior Art Investigated
- **<Name>** — <2-line description>. <Maturity / fit / cost>. **Decision:** rejected / kept / adopted (reason)

## Alternatives Considered
- **<Approach>** — <description>. **Tradeoffs:** <wins/losses>. **Decision:** rejected / chosen / hybridized (reason)

## Concept
<1-3 paragraphs at concept level. NOT file paths, NOT signatures.>

## Key Constraints Surfaced
<From dialogue: perf, security/compliance, compat, integration boundaries, platform/stack choices.
Every item carries a provenance tag:
`[user]` — the user decided it; quote their words.
`[fact]` — verified against code/docs; cite where.
`[assumed]` — your inference or a conservative default; downstream phases treat it as challengeable.>

## Open Questions
<Unresolved items for /praxis:design or implementation>
```

Slug: kebab-case, descriptive. Propose; user can override.

## After Approval

Suggest `/praxis:design`. It reads the ideation file and skips its prior-art search when the Prior Art Investigated section is non-empty.
