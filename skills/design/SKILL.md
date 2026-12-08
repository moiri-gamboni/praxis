---
name: design
description: Use when a new feature or multi-component change needs an architecture and an implementation plan before any code is written. Not for problem-space exploration (praxis:ideate), a fast first version (praxis:prototype), or small changes to existing work (praxis:iterate).
argument-hint: "<feature description>"
allowed-tools: Read, Write, Edit, Glob, Grep, Agent, Task, Skill, AskUserQuestion
---

# Design

**Feature:** "$ARGUMENTS"

**Name resolution:** `praxis:`-prefixed skill and agent names are the plugin registrations; a local checkout registers them bare. If a referenced skill or agent resolves in neither form, tell the user what's missing instead of silently substituting a different one.

## Working Principle

**Fixed outcomes vs variable means.** The features/results the user asked for are fixed; all machinery delivering them is variable. Design the minimum that delivers them competently (sensible performance included); the floor is real: tests for reachable behavior, surfaced errors for reachable failures, the seams extension needs.

**Code is a liability.** Every guard, knob, fallback, abstraction, instrument and test carries permanent cost. A requirement tracing only to "the spec/design doc says so" is challengeable; one tracing to a fixed outcome or a real external constraint (law, data loss, PII, money) is not.

**Crash-loud for impossible states.** If a state can't happen, let it raise: don't catch, wrap, default, or re-validate what was validated one frame up. Defensive code needs all three: specific failure scenario, realistic likelihood, consequence if unhandled.

**Reachable failures propagate; boundaries capture raw.** A failure that can happen still raises by default, raw request, response and input attached; a catch also needs a named recovery that beats crashing. Raw boundary capture is permanent, never a cut target; the named-reader test applies to *derived* instrumentation. Rules: `praxis:observe-before-model`.

**Where it stops.** Design stops for the user once, at the 1.1.8 restatement: end the turn there, with the exploration already running behind it. That stop holds even where their standing instructions say not to wait on a question; only the architects wait on it. It asks again at 1.6, in one batch, for what only the user can settle. Every other presentation is a showing and the run continues. Their standing instructions govern how a decision is laid out, and every other question. Run inside a subagent, your brief must carry the user's statements verbatim (say so if it doesn't), and the stops are returns to the session that holds the user: the restatement, and any later question that could change the architecture, end "Paused at <step>; resume me with the user's answers verbatim" (resumed, read the exploration files from disk); everything else rides on its lean into the final presentation, your last return.

**Size the run to the job**, and say which route you took in the restatement, so the user can change it in a word. *Small* (a handful of tasks in code this session has already read, no boundary tagged `docs` or `assumed`, no decision with real stakes): 1.1, 1.1.5 and 1.1.8, whose restatement ends the turn only when it has numbered items; then Phase 2 and the plan written directly, with no explorer wave and no architects; one `praxis:red-team` pass covering fit, soundness and failure modes, resolved as 1.6 says, where the prior-art findings and the batch for the user go too; trim; closing check. *Full*: everything below. Work that `/praxis:iterate` fits doesn't get a design the user didn't ask for: say so instead.

## Phase 1: Architecture

### 1.1 Validate Input + Read Ideation

Require a feature description; ask if missing. Fix the kebab-case `<slug>` now (an existing `plans/*-ideation.md` for this feature supplies it; otherwise derive it from the description, the user can override); every `plans/<slug>…` path below uses it. Read `plans/<slug>-ideation.md` if present. If absent, or its Prior Art Investigated section is empty, start a bounded prior-art pass in the background (one subagent via Agent, WebSearch + Exa: canonical implementations, reference repos, documented pitfalls, libraries to adopt); it goes into the restatement if back in time, else into the 1.2.5 synthesis. Don't offer to skip it. An existing `plans/<slug>.md` from `/praxis:iterate` (fixed outcomes, tagged constraints, Resolution Log): carry its sticky rejections and `[user]` constraints forward; the new plan supersedes the file, never the user's recorded decisions.

**Collect the user's statements** about the feature (the request, the ideation file's quotes, their earlier messages here), verbatim, hedges kept. They are the reference for every step below and become the plan header's **User statements**.

### 1.1.5 Flow Sketch

Write the system as stages and boundaries: what enters, each transformation, what leaves. For each boundary (data crossing into or out of something this codebase doesn't own: HTTP API, SDK, CLI/subprocess, file format, database, queue, LLM), record what crosses and where its shape is known from: `codebase` (exercised here, on the target the feature runs on, `file:line`), `docs` (vendor's current reference, URL, unobserved), `capture` (raw response on disk, path), `assumed` (unchecked, or exercised only on another target). Slice 0 goes first through every `docs` and `assumed` boundary. With no codebase to explore (greenfield, pipelines), the sketch replaces 1.2.

### 1.1.8 Goal Restatement (the stop)

Written within minutes, from the user's statements, the ideation file and a quick look, not after the exploration. On the full route dispatch 1.2's wave first, so it runs while they read; then restate and end the turn:

1. **What you asked.** Each fixed outcome (a result they asked for, not a mechanism) beside the sentence of theirs it comes from, quoted with its hedges; a hedge ("maybe", "something like 12h") is an open item, never a rule. Then one or two plain sentences on what they will see happen: what sets it off, what it does, where its data ends up, what it leaves out. Then the dominant failure mode.
2. **Assumptions.** Every behavior-defining choice that traces to none of their statements, numbered, each with your lean and what the other answer would change. To find them: is there something that already does this; which parts are being treated as fixed that they only mused about; what would they rather buy than build; what happens in the cases they didn't mention. An item earns a number only if its answer changes what gets built: reversible defaults are stated, not asked. Check each against their earlier messages first: never ask what they already said, never contradict it.
3. **Constraint audit**, shown to them, not only filed: each constraint the architecture bends around, tagged `[user]` (quote), `[fact]` (cite) or `[assumed]`; anything not traceable to their words or a cited fact is `[assumed]`. It becomes the plan's Key Constraints.
4. **The route** (small or full), and for each `docs` or `assumed` boundary the observation that will pin it.

Nothing is confirmed by silence. An item the reply leaves unanswered stays open: the design proceeds on its stated lean, marked `[assumed, open]` in Key Constraints, and comes back in the 1.6 batch and the build's check-in. The architects wait for the reply; the wave, the prior-art pass and read-only probes of unobserved boundaries don't. Until they reply, no deltas: while a check that could change it runs, a line saying so and which answers to hold; once it is in, the restatement again, whole.

### 1.2 Shared Exploration Wave (runs during the stop)

Dispatch `praxis:code-explorer` agents in parallel, one per dimension the job has: **touchpoints** (files, modules, integration points, data-flow boundaries) and **risks & dependencies** (breakage, coupling, sequencing) always; **architectural fit** (patterns, abstractions, conventions) when the feature adds components; **constraints** (performance, security, backward compat, observability) when one is in play; **failure modes** (how the user-facing problem manifests: completion / abort / drop / crash; per mode trigger, state and what the user sees, from logs, not just code paths) when there are logs or reports of the problem to read. Each writes `plans/<slug>/.workspace/exploration/<dimension>.md` and returns an overview, the path, top 3 headlines and 5-10 essential files.

### 1.2.5 Synthesize Shared Context

Merge into 1-2 pages: per-dimension highlights, deduped essential files (~15-20), cross-dimension findings, the prior-art findings, and a **failure-mode coverage table** (per mode: covered today? if not, what's needed). An explorer fact that asks something of the user, or contradicts the restatement or something they said, goes to them verbatim: at once, ending the turn, when it would change the architecture's shape, otherwise in the 1.6 batch.

### 1.2.7 Second Wave

Materially new context from the user's reply (a constraint outside scope, an unexamined system) → run at most one focused re-exploration and say you did; don't ask first.

### 1.3 Per-Architect Exploration + Design

Spawn 2-3 `praxis:code-architect` agents in parallel, one philosophy each: **Minimal** (smallest change set, maximum reuse), **Clean** (best design, extensibility), **Pragmatic** (between). Each gets the shared context, flow sketch, ideation file, the user's statements, fixed outcomes, the 1.1.8 constraint audit with its tags and the user's answers, and its philosophy, and explores only what its approach touches. Shared floor (tested, sound seams) and ceiling (nothing untraced to a fixed outcome or real constraint): clean means better factored, not more machinery.

**Bindingness follows provenance.** `[user]` decisions bind: flag a conflict, never silently obey it into a worse design or silently violate it. `[assumed]` constraints are challengeable once honoring one needs compensating machinery or a worse architecture (e.g. a byte-identical-output contract invented for an assumed "never change this component"): escalate instead of paying. Never brief architects that "the ideation doc is binding".

Each writes `plans/<slug>/.workspace/architects/<approach>.md` (patterns with `file:line`, decision and rationale, component design with paths and interfaces, data flow, build sequence, Critical Files in priority order, uncapped) and returns an overview, the path, top 3 trade-offs and the top Critical Files.

### 1.4 Synthesis (Merged Plan)

Coordinator-level, no agents, in the forms `plan-format.md` gives (read it now):

1. **Per-decision matrix** over the decisions where architects diverged, each row tagged with stakes, confidence and the crux to flip. Close calls and doesn't-matter rows take the leaner pick. High stakes + medium-or-lower confidence = user input matters.
2. **Coupling check**: picks only sensible given another.
3. **Synthesis shape**: pick-per-dimension, base + borrow, or true hybrid.
4. **Net statement** per adjustment or high-stakes medium-confidence decision; **Alternatives Considered** per non-chosen architect.

### 1.5 Red-Team Fleet

Spawn `praxis:red-team` agents in parallel, one per angle, each given the user's statements. **Fit** comes first and always runs: does the plan answer what the user asked, at a size that fits the job? It reports each fixed outcome with the part of the plan that serves it, each statement the plan bends, drops or hardens, and everything the plan builds that no statement or fixed outcome needs (impossible-state guards, single-value knobs, fallbacks for committed siblings, readerless derived instrumentation, duplication; never raw capture). Cut-proposals are first-class findings, and this angle hunts **invented constraints**: one the design pays for that traces to no user statement, code fact or external reality is a finding against the premise. **Architectural soundness** (abstraction violations, hidden coupling, pattern fit) and **failure modes** (error paths, silent swallowing, partial failures) always run too. Then, as the plan warrants: **operational** (deploy, rollback, observability, scale) when it deploys or migrates; **hidden complexity** (deferred decisions, magic) for a plan of many tasks; **security & abuse** (user input, auth, data exposure, privilege boundaries, external integrations) when it crosses a trust boundary; **documentation currency** when the plan rests on a `docs`/`assumed` boundary or a third-party API (check each with WebSearch/WebFetch: exists, usage current, not deprecated; given the boundary list).

Findings carry confidence (0-100 + justification). Dedupe across angles (overlap strengthens evidence); rank Critical / Important / Suggestion. A finding reintroducing scope the Resolution Log marks "Rejected (by user direction; sticky)" under a new framing is Rejected, citing the user's direction. A Critical on a high-stakes decision, or one whose fix is costly, is reproduced before the plan changes for it (run it, or read the code it names); one you can't reproduce is disputed, and the user decides it at 1.6.

### 1.6 Decision + Final Validation

Resolve every finding, each with a severity and a separate resolution (the funnel of counts is the point): **Fixed (code | doc | framing | scope)** with change and cost; **Deferred** with why and revisit trigger; **Rejected** with evidence. A fix that adds a mechanism names, as it is written, the fixed outcome it serves and passes the three-part articulation; else it's Rejected or Deferred. Rejected by analysis is healthy. A finding that only names a narrow add the architects missed is applied, not a new decision point.

**Traceability check**: for every failure mode from 1.1.8 and 1.2, "User does X. Today: Y. After plan: Z." Any not reaching a closed gap or explicit deferral goes back to architects or red-team.

**One batch for the user**, here and not at the presentation: the questions only they can settle (a disputed Critical, a fit finding against one of their statements, a pick that gives up something they asked for, the items still open from 1.1.8), each with its full context in plain words and your lean. Everything else you rule on. Show the merged plan, matrix and resolutions with it and continue to Phase 2 on the leans; a question whose answer could change the architecture ends the turn instead.

The fleet does not run twice: Phase 3's closing check verifies that each resolution held. Re-run it once only when this round replaced the base architecture.

## Phase 2: Test Design

Invoke `Skill: "praxis:test-driven-development"`. For the chosen architecture:

1. Test specs per component's key behaviors (inputs, expected outputs, edge cases)
2. **Unexercised inputs**: up to five inputs or conditions the fixed outcomes imply, that a reasonable user will hit and no spec covers yet, most likely first; each gets a spec in the component owning the code. None found means checked, not skipped.
3. Each task with a behavioral deliverable starts with a failing test; docs, config, wiring and cosmetic tasks get a **verification line** (run / render / review it), never a test asserting source text or code shape
4. Integration tests across components
5. Specs for `docs`/`assumed` boundaries stay provisional until Slice 0's capture replaces the invented fixture; never mock a response nobody has seen
6. **Every spec has a size**: *fast* (the default command, well under a second) or *slow* (a simulation, soak, many-seed or production-size run). A slow one is evidence: the plan keeps it as an artifact or behind the runner's slow marker, outside the default command, with one small case left in. The plan names the command for a task's own tests and the whole-suite command with its parallel option.

**Behavior-only**: a test asserts a code path's output or effect, in volume proportional to the risk retired, never locking implementation shape or constants meant to change. These tests become the acceptance criteria.

## Phase 3: Implementation Plan

Write `plans/<slug>.md` (the 1.1 slug) and no source files. Read `${CLAUDE_SKILL_DIR}/plan-format.md` before writing the plan: it holds the Plan Header (with the user's statements), Key Constraints, Decision Record, the task template, and the rules for task structure, step quality and the self-review to run after writing.

**Epistemic status**: fixed outcomes, acceptance criteria and integration contracts bind. The rest is current best operationalization: implementers right-size internal machinery against crash-loud and log each deviation; nothing silently dropped or gold-plated.

### Trim Pass

After the self-review: dispatch `praxis:trimmer` via Agent (plan mode) with the plan path, fixed outcomes, the user's statements, ideation file if any, and report path `plans/<slug>/.workspace/trim.md`. Its cut-proposals, L1 (same delivery with less) and L2 (a plan clause not earning its cost), carry outcome-trace, cost, falsifier and confidence. Log each (angle: trim): **L1 accepted** → edit the plan, unbuilt machinery to Left out with its re-add trigger; **L2** → judge against the fixed outcomes, material ones to Worth your input; **Rejected** → cite the outcome or constraint served (three-part articulation for defensive code). Nothing a user statement asks for is cut.

### Closing Check

Only after the trim pass's cuts are applied (beside the trimmer it would verdict a stale plan): dispatch `praxis:plan-doc-reviewer` via Agent with the plan and ideation paths, the user's statements, and the Resolution Log's Fixed entries and applied trim cuts. It checks three things on the final text: each resolution still holds and no fix or cut contradicts another part of the plan; a builder can build from it; the plan matches the user's statements. On Issues, fix and re-run it once with the prior issues, so it verdicts each and reviews only the edits. Recommendations are advisory. Report its last verdict as given, never as "approved" when it wasn't; Issues Found on the re-run holds the build.

### Present, Then Build

A showing, not a request for approval. Render the Decision Record inline in its order, opening with what and why (Goal, failure mode, Architecture; 3-5 intent-level sentences) set against the user's statements, then what was cut, what is still open with the lean it was built on, the closing check's verdict, and the Resolution Log ordered **Deferred → Rejected → Fixed** (Fixed by severity, Critical in full, the rest collapsed). No code blocks, file lists, task numbers or walkthroughs.

Then, only when the user's words ask for the thing built (a bare `/praxis:design` asks for a plan): continue in the same turn with `Skill: "praxis:implement"` on the plan path. `[assumed, open]` items don't hold it. A closing check that ended on Issues Found does, and so does an open question whose answer would change the architecture. Otherwise end with the plan path and `/praxis:implement`.
