# Praxis

A Claude Code plugin for software development. Skills teach Claude structured approaches to ideation, design, prototyping, implementation, and code review. They invoke as slash commands (`/praxis:design`, `/praxis:implement`, `/praxis:review`, etc.) and auto-trigger when relevant. Specialized agents handle parallel exploration, adversarial design review, multi-dimensional code review, and plan-document review.

Praxis incorporates material from [superpowers](https://github.com/obra/superpowers), Anthropic's [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) (feature-dev, pr-review-toolkit, frontend-design), and Claude Code's [built-in skills](https://github.com/anthropics/claude-code), picking the best version of each component and filling gaps between them.

## Installation

```bash
# Add the marketplace
/plugin marketplace add moiri-gamboni/praxis

# Install the plugin
/plugin install praxis@praxis-marketplace
```

Updates are applied automatically, or manually with `/plugin marketplace update`.

## Skills

Per Claude Code's unified skills/commands architecture, every skill is also a slash command. Auto-activating skills (no manual trigger needed) and slash-invoked skills are listed together.

| Skill | Trigger / Use |
|-------|-----------------|
| **ideate** | Auto-activates when in problem-space exploration: figuring out what to build, whether to build it, what existing solutions cover the problem, or how to improve something that already exists |
| **systematic-debugging** | Auto-activates on bugs, test failures, unexpected behavior |
| **test-driven-development** | Auto-activates when implementing a feature or bugfix |
| **verification-before-completion** | Auto-activates when about to claim work is complete or passing |
| **receiving-code-review** | Auto-activates when receiving code review or red-team feedback |
| **frontend-design** | Auto-activates when building web components, pages, or applications |
| **observe-before-model** | Auto-activates when code calls an external API, SDK, CLI, subprocess, file format, database, queue, or LLM, parses what comes back, or handles its errors |
| **`/praxis:prototype <what>`** | Build the first working version fast but sound: understand (codebase + prior art via parallel subagents) → judicious tech choices in a decision record → confirm gate → a first end-to-end run on real input, then the thin slice built to an extensible standard → independent verification → hand-over in the README and a minimal `plans/<slug>.md`. For MVPs, POCs, spikes, demos, timed tasks. Also auto-activates. |
| **`/praxis:design <feature>`** | Architecture design: flow sketch → goal restatement (the one stop: the user's statements, numbered assumptions, constraint audit) with exploration running behind it → competing architects → synthesis matrix → red-team fleet led by a fit check → plan with Slice 0 → trim → closing check. A small route skips the exploration wave and the architects. Reads `plans/<slug>-ideation.md` if present. Writes `plans/<slug>.md`, then continues into `/praxis:implement` when the user asked for the thing built. |
| **`/praxis:implement <task or plan>`** | Parallel work orchestration: suite baseline measured and Slice 0 first when the plan has one (units independent of it start beside it), then decompose, spawn sub-agents in worktrees (each observing its boundaries, then TDD + simplify + one measured whole-suite run), sweep each unit with reviewers as it returns, then on the merged result: a real run (rehearsal included) beside the completeness check and trim, simplify, a check-in to the user while one verifier rules on every finding, one fix round, verification, PR with a timing summary. |
| **`/praxis:review [git-range]`** | Code review by logical units: per-unit Sonnet sweep, sized by what the diff contains, that reports every finding with its confidence → one Opus verification pass (a verdict per finding, cross-unit check, gap sweep) when a finding claims wrong behavior or the diff spans units → at most one fix round. |
| **`/praxis:document [scope]`** | Corpus-scale documentation work: parallel Diátaxis classification → assessment table + approval gate → per-kind writers → kind-purity review. Requires the [diataxis](https://github.com/moiri-gamboni/diataxis-skill) plugin. For a single doc edit, the diataxis skill alone suffices. |
| **`/praxis:simplify [scope]`** | Simplification pass on recently modified code. |
| **`/praxis:iterate [items]`** | Small changes to existing work — fixes, follow-ups, scope adjustments, single or batched. Opens by saying each item back with its open assumptions, then works one item at a time, each routed to the right discipline skill, with decisions recorded into the plan artifacts (or a minimal `plans/<slug>.md` created lazily when none exist). Wraps with one whole-suite run, a run on real input, a review sized by what changed, a report against the say-back, and the landing. Also auto-activates. |

Skills chain naturally: each suggests a next step based on context. The intended pipeline is **ideate → /praxis:design → /praxis:implement → /praxis:review**; **/praxis:prototype** is the fast-path alternative when the goal is a working MVP or spike rather than a production-bar build; **/praxis:iterate** is the loop after either — it maintains the pipeline's artifacts as the work evolves, so later design or iterate sessions inherit the decisions instead of re-litigating them.

## Agents

| Agent | What it does | Invoked by |
|-------|---------|-------------|
| **code-explorer** | Traces execution paths, maps architecture, documents dependencies. Dimensional invocation in `/praxis:design` Phase 1.2 (architectural fit / touchpoints / risks-deps / constraints / failure modes). | `/praxis:design` Phase 1.2, `praxis:ideate`, manual |
| **code-architect** | Designs implementation blueprints. Dispatched in parallel with different philosophies (minimal / clean / pragmatic) from `/praxis:design` Phase 1.3. | `/praxis:design` Phase 1.3 |
| **red-team** | Adversarially challenges design. Dispatched as a fleet in `/praxis:design` Phase 1.5 (fit to the user's request, architectural soundness and failure modes always; operational / hidden complexity / security / doc-currency as the plan warrants). Per-finding confidence scores + anti-complexity bias. | `/praxis:design` Phase 1.5 |
| **plan-doc-reviewer** | Reads plan + ideation file, returns Approved or Issues. Independent second pair of eyes on plan completeness, spec alignment, buildability, whether the red-team resolutions and trim cuts left the text consistent, and whether it matches the user's statements. Calibrated to flag only real implementation problems. | `/praxis:design` Phase 3 closing check |
| **code-reviewer** | Reviews code against project guidelines and plans, with confidence scoring (every finding reported; those under 80 marked below the bar) and anti-complexity bias on proposed fixes. | `/praxis:review` Wave 1, standalone self-review |
| **spec-reviewer** | Verifies implementation matches a specification (which can be a `/praxis:design` plan file). Skeptical, independent reading. | `/praxis:implement` Phase 4 (when plan file present), `/praxis:review` Wave 1 (when a plan or spec is present and completeness wasn't already checked), manual |
| **code-simplifier** | Simplifies code while preserving functionality. Direct-modify in `/praxis:simplify`; advisory when a dispatcher asks for findings only. | `/praxis:simplify` (run by `/praxis:implement` Phase 4) |
| **implementer** | Single-unit worker for `/praxis:implement`. Bakes the worker procedure (skill loop, one measured whole-suite run, commit, log, audit) into its system prompt so compliance is structural. Has its diff reviewed by `praxis:code-reviewer` unless the dispatcher says it reviews the unit; its return line says which happened. | `/praxis:implement` Phase 2, manual single-unit builds |
| **trimmer** | Dedicated subtraction pass: proposes cuts (machinery no fixed outcome requires) as findings with outcome-traces, counted costs, risk + falsifier, and L1 (cut under current plan) / L2 (leaner plan justifiable) levels. Advisory only. | `/praxis:design` Phase 3 trim pass, `/praxis:implement` Phase 4, manual |
| **comment-analyzer** | Checks comment accuracy and long-term maintainability. Anti-complexity: removing bad comments preferred over adding obvious ones. | `/praxis:review` Wave 1 |
| **test-analyzer** | Reviews test coverage quality, prioritizing behavioral coverage. Each proposed test must articulate failure scenario + likelihood + consequence. | `/praxis:review` Wave 1 |
| **silent-failure-hunter** | Finds swallowed errors and inadequate error handling. Each finding must articulate the actual failure mode, not abstract concern. | `/praxis:review` Wave 1 |
| **type-analyzer** | Evaluates type design: encapsulation, invariants, enforcement. Each improvement must articulate specific bug class prevented vs cost. | `/praxis:review` Wave 1 |
| **finding-verifier** | Gives every finding from the review sweeps, at any confidence, one verdict from the code (Confirmed with a severity, Disputed, or Not worth fixing), then runs the cross-unit pass and a gap sweep for defects nobody listed. Can also reproduce a single claim. Advisory only. | `/praxis:review` Verification and Re-Review, manual single-claim checks |

Agents pin `model` + `effort` frontmatter to task shape: Opus for generative and judgment-heavy roles (architects, implementer, trimmer, finding-verifier, code-simplifier), Sonnet at xhigh effort for recall sweeps (code-reviewer, silent-failure-hunter, red-team), Sonnet at high effort for scoped single-dimension analysis (explorer, plan-doc-reviewer, spec/test/type/comment analyzers). No agent pins `tools`; each inherits every tool available to subagents. The six review sweep agents (code-reviewer, silent-failure-hunter, spec-reviewer, test-analyzer, type-analyzer, comment-analyzer) report every finding with its confidence and mark those under 80 as below the bar; the verifier decides what is worth fixing. red-team's findings go to design's own adjudication. Reviewers reject fabricating findings to look thorough.

## Design

**Ideation produces a file `/praxis:design` reads.** `praxis:ideate` covers problem-space exploration (whether to build, what already exists, build-vs-buy via prior-art search). It writes `plans/<slug>-ideation.md` with problem statement, prior art investigated, alternatives considered at concept level, and key constraints. When the work is improving something that exists, it first lists what the current design holds fixed (who does each step, in what order, what waits on what), because how a system works today is a fact about it and not a requirement on its replacement. `/praxis:design` reads this as foundational context; without it, design runs a bounded prior-art pass of its own rather than skipping the question.

**The user's words are the reference, and the one stop is about them.** `/praxis:design` restates the goal within minutes of starting (Phase 1.1.8): each outcome beside the user's own sentence, what they will see happen, every choice their words leave open as a numbered assumption with a lean, and the constraints tagged by where they come from. The turn ends there, because a wrong reading of the request is the costliest defect a pipeline can carry and no later reviewer can see it: reviewers grade the work against a plan an agent wrote. Nothing is confirmed by silence; an unanswered item stays open on its stated lean and comes back when findings are resolved and again after the build. Until the reply comes, nothing goes out as a change to an earlier message: while a check that could alter the restatement is running, the user gets a line saying so and which answers to hold, and once it is in, the restatement again, whole. A message that only makes sense beside an earlier one leaves them deciding without the context. The statements travel verbatim and whole in the plan header, the worker briefs, the reviews and the final report: design keeps them in one file, and a brief names that file or carries all of it, never the ones its author thinks relevant. A hedge ("maybe", "something like") is never built as a rule. `/praxis:iterate` opens the same way, and stops only where a wrong pick would be costly to undo.

**Flow first, then two axes, in `/praxis:design`.** Phase 1.1.5 writes the flow sketch — stages, boundaries, and where each boundary's shape is known from (`codebase`, `docs`, `capture`, `assumed`) — before any exploration; greenfield work designs against the sketch alone. Phase 1.2 dispatches `praxis:code-explorer` agents along the evaluation **dimensions** the job has (touchpoints and risks/dependencies always; architectural fit, constraints, failure modes when they apply) — exploration topics — while the user reads the restatement. A small job skips the wave and the architects. Phase 1.3 dispatches 2-3 `praxis:code-architect` agents along **approaches** (minimal-changes, clean, pragmatic) — strategic stances. Phase 1.4 synthesis builds a per-decision matrix over the decisions where the architects diverged (stakes, confidence and the crux that would flip each pick; what one architect names and the others leave out counts as a divergence) and writes the merged plan, with structured Alternatives Considered, to `.workspace/merged-plan.md` before the red team is briefed with it.

**Adversarial review fleet.** Phase 1.5 dispatches `praxis:red-team` agents in parallel along attack angles. Fit always runs and comes first: does the plan answer what the user asked, at a size in proportion to the request, and what does it build that nothing asked for. Architectural soundness and failure modes always run too; the others (operational concerns, hidden complexity, security, documentation currency with web-tool verification of named libraries) run as the plan warrants. Per-finding confidence scores; a costly Critical is reproduced before the plan changes for it. Resolution Log enforces explicit Fixed/Rejected/Deferred per finding — silent acceptance not allowed — and a fix that adds a mechanism names the outcome it serves when it is written. Questions only the user can settle go to them in one batch at this point. The fleet runs once: a second round mostly found defects its own first round's fixes had introduced, which the closing check now covers.

**Trim pass.** After Phase 3 self-review, a `praxis:trimmer` agent runs a dedicated subtraction pass over the plan: every task, guard, knob, field, and test either traces to a fixed outcome (or real external constraint) or becomes a cut-proposal, adjudicated into the Resolution Log. Raw request/response capture at an external boundary is never a cut: its reader is the next debugging session, and the named-reader test applies to derived instrumentation only. The same agent runs in `/praxis:implement` Phase 4 against the merged diff — the cheapest place to cut machinery is before it exists; the second cheapest is before it ships.

**Closing check.** After the trim pass, `praxis:plan-doc-reviewer` reads the final plan independently and returns Approved or Issues on three things: each red-team resolution still holds and no fix or cut contradicts another part, a builder can build from the text, and it matches the user's statements. Calibrated to only flag real implementation problems. The plan is then shown, not submitted for approval, and the build follows when the user asked for the thing built.

**Observe before model.** Code that depends on a shape outside the codebase is written from an observed instance of it. The `praxis:observe-before-model` skill has the writer fetch the vendor's current docs, make one real call and keep its raw capture as the test fixture, log raw request and response at the boundary permanently, and let reachable failures propagate — a catch block needs a named recovery that beats crashing. Plans make Task 1 a Slice 0 through every unobserved boundary so interface contracts are pinned from captures rather than guesses; `/praxis:implement` runs it first, and only the units that touch no unobserved boundary and build to no contract it pins start beside it; the implementer, `/praxis:iterate`, `/praxis:prototype`, TDD, and debugging load the skill at the boundary.

**Hybrid file-writing.** Explorer and architect agents write detailed outputs to `plans/<slug>/.workspace/exploration/<dimension>.md` and `plans/<slug>/.workspace/architects/<approach>.md`, returning summary + path. Coordinator context stays light.

**Parallel implementation.** `/praxis:implement` decomposes the work into independent units and spawns workers in isolated worktrees. When the plan has a Slice 0 it goes first: units that touch no unobserved boundary and build to no provisional contract start beside it, and the others wait until it is merged and the integration contract is pinned from its captures. Each worker observes its boundaries, then runs TDD, simplify and the verification gates. Workers write structured logs to `<workspace>/workers/<unit>.md` and, told that the caller reviews their unit, spawn no reviewer of their own: the team lead, which gets a completion notice where a worker would have to poll, sweeps each unit with reviewers as it returns, while the others are still building. Once everything is merged, the result is run for real (a rehearsal for changes that cross an external boundary or run on infrastructure) beside the completeness check (`praxis:spec-reviewer`) and the trim, so that what the run breaks is fixed before the review instead of after it. The user then gets a check-in — each outcome with its evidence, the assumptions and rulings made, what was not built, how to try it — while one verifier rules on every sweep finding (`/praxis:review`). It is a showing, not a gate; their corrections and the confirmed findings go into the one fix round. The team lead verifies (`praxis:verification-before-completion`), sweeps worker worktrees and branches, opens the PR with a summary of where the time went, and carries it as far as the user's standing instructions for the repository say.

**Each check once, and a price on tests.** The whole suite runs once per unit, once on the merged result and once on the final commit, each run measured against a baseline taken before dispatch; reviewers and the verifier take the last green run from their brief and run only the tests that settle a finding. A test's runtime is treated as part of its quality: plans give every test spec a size, simulation-size runs are kept as evidence outside the default command, and the test analyzer flags slow tests when given durations. Without a price, suites in real use grew tenfold in weeks and each commit was tested three to five times.

**Cheap sweeps, one verification.** `/praxis:review` identifies logical code-path units (not files) and dispatches the Sonnet reviewer fleet per unit (scaled to complexity); the fleet is chosen by what the diff contains and how risky it is, and the sweeps report everything with its confidence. One Opus `praxis:finding-verifier` pass then gives every finding a verdict (Confirmed with a severity, Disputed, or Not worth fixing), checks the boundaries between units, and sweeps for defects nobody listed. Every finding gets a verdict whatever its confidence; Not-worth-fixing and disputed ones stay visible as short lists, never auto-dropped. A unit crossing a trust boundary also gets a security reviewer, whose findings are each scored by a fresh false-positive filter; the score sets the finding's confidence and never drops it. Wording-only findings in a single unit are ruled on without the verifier. A fix round that changed logic gets one Re-Review, scoped to the fix diff and the prior findings, and what it still finds is decided (fixed without another review, or declined) instead of reviewed again.

**Living decision record.** `/praxis:iterate` keeps the plan artifacts current as work evolves post-pipeline: falsifier evidence lands against the Resolution Log entries it contradicts, scope changes amend the fixed outcomes, clarifications become provenance-tagged constraints. Sessions with no pipeline artifacts get a minimal `plans/<slug>.md` (header + constraints + Resolution Log, in the standard formats) created lazily on the first decision worth recording — so `/praxis:design` and later iterations read it like any other plan. Only decisions get recorded, never activity; git history stays the changelog.

**Documentation discipline.** Documentation updates route through the separate [diataxis](https://github.com/moiri-gamboni/diataxis-skill) plugin (the Diátaxis framework as verbatim reference text behind a routing skill): the implementer's docs step loads it before writing, `/praxis:design` doc tasks activate it and name the kind they serve (how-to, reference, explanation, tutorial), `/praxis:review` briefs reviewers of documentation units to check kind-purity, and `/praxis:document` orchestrates corpus-scale audits and restructures. Solo work outside these paths relies on the diataxis skill's own auto-activation. Praxis carries only the classification gates; the form rules live in the plugin, and praxis degrades gracefully when it isn't installed (the standard name-resolution guard surfaces the install command).

## Example Workflows

### Large feature (parallel)

1. Conversational ideation (ideate skill activates) — produces `plans/<slug>-ideation.md`
2. `/praxis:design` reads ideation, restates the goal and stops for the user's answers while exploration runs, then architect approaches + red-team fleet + trim + closing check, writes `plans/<slug>.md`
3. `/praxis:implement plans/<slug>.md` runs Slice 0 first (beside it, only units that touch no unobserved boundary and build to no contract it pins), then spawns the remaining sub-agents in worktrees: each observes its boundaries, then TDD + simplify + verification + commit + log (workers never push or review; the orchestrator sweeps each unit as it returns and pushes the integration branch for the PR)
4. Coordinator merges incrementally, then a real run beside the completeness check and trim, `/praxis:simplify`, a check-in to the user while `/praxis:review`'s verifier rules, one fix round, `praxis:verification-before-completion`, opens PR
5. PR feedback iteration via manual edits pushed to the PR branch

### Bug fix (solo)

1. iterate activates on the bug report (or `/praxis:iterate`) and routes it: systematic-debugging for the root cause, test-driven-development for the failing test
2. Fix the bug; verification-before-completion confirms tests pass. If the bug fired through a trimmed guard or a Rejected/Deferred finding, the falsifier evidence lands in the plan's Resolution Log
3. Commit (and open a PR if the project's workflow calls for one)

### Iterating on existing work

1. `/praxis:iterate` (or it auto-activates on follow-up work): say each item back with its open assumptions, then one item at a time — boundary-touching items through observe-before-model first, bugs through systematic-debugging + TDD, small features through TDD, scope changes amend the plan first
2. Decisions land in the plan's Resolution Log; solo sessions get a minimal `plans/<slug>.md` on the first recorded decision
3. Batch wrap: the whole suite once, a run on real input, review scoped to the batch and sized by what changed, a report against the say-back, landing

### Before opening a PR

1. `/praxis:simplify` (cross-cutting)
2. `/praxis:review` (Sonnet sweeps by logical unit, then one verification pass)
3. Fix the Confirmed Critical and Important findings; one Re-Review when the fixes change logic

## Upstream Tracking

Praxis tracks changes to its source plugins and can automatically incorporate improvements via PR.

```bash
# Sync upstream and analyze changes
scripts/analyze-upstream.sh

# Non-interactive (for cron)
scripts/analyze-upstream.sh --auto

# Sync only (no analysis)
scripts/sync-upstream.sh
```

The `upstream` branch stores verbatim copies of the source plugins. `upstream.json` maps each praxis file to its source(s) with adaptation level and tracks per-source commit hashes for incremental analysis. Prompts of Claude Code's built-in skills, which exist only inside the installed binary, are tracked the same way: a `builtin` source in `upstream.json` lists the skills to watch, the sync extracts them from the newest installed Claude Code (`scripts/extract-builtin-skills.py`) into `claude-code/<skill>.md`, and the Claude Code version takes the place of a commit hash.

## License

AGPL-3.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for details.

Incorporates MIT-licensed material from [superpowers](https://github.com/obra/superpowers) by Jesse Vincent. Components from Anthropic's [claude-plugins-official](https://github.com/anthropics/claude-plugins-official): frontend-design, feature-dev and pr-review-toolkit are Apache-2.0 licensed. `skills/review/security.md` adapts the MIT-licensed [claude-code-security-review](https://github.com/anthropics/claude-code-security-review). 
