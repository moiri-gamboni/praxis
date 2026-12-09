---
name: implement
description: Use when a large task, or a /praxis:design plan, is ready to build. Not while scope is still unclear (praxis:design first) or for a small change (praxis:iterate).
argument-hint: "<task description or path to plan file>"
allowed-tools: Agent, SendMessage, Bash, Read, Write, Edit, Glob, Grep, Skill, AskUserQuestion, Task
---

# Parallel Implementation

Decompose work, dispatch sub-agents in worktrees, review each unit once as it lands, run the merged result for real, show the user, fix once, land.

**Instruction:** "$ARGUMENTS"

**Name resolution:** `praxis:`-prefixed skill and agent names are the plugin registrations; a local checkout registers them bare. If a referenced skill or agent resolves in neither form, tell the user what's missing instead of silently substituting a different one.

## When to use

Scope unclear → `/praxis:design` first. No tests in the codebase → judgment call: route through `/praxis:design` (Phase 2 covers tests) if they fit; ask when not clear-cut; otherwise proceed with what doesn't gate on tests.

## Phase 1: Research & Decomposition

1. **Understand the task.** Read the argument and any referenced plan/architecture doc. Use Glob/Grep/subagents to survey codebase, patterns, conventions, test infrastructure.

   **The user's statements**: collect what the user said about this work, verbatim with its hedges (the plan header's **User statements**, or from the request and conversation when there is no plan). They travel whole in every brief, the reviews and the PR, never as the ones that look relevant to a unit; a hedged statement ("maybe", "something like") is never built as a rule.

   **Suite baseline**: run the whole-suite command on the base once, in the background while you survey, with the runner's parallel option and its slowest-tests report; log its `suite` line when it returns. Over the project's or the user's stated budget → add a unit whose deliverable is the same tests and assertions running faster. No stated budget → the time and the slowest tests go in the batch summary.

   **Workspace root**: plan file at `plans/<slug>.md` → workspace at `plans/<slug>/.workspace/`. Otherwise derive a kebab-case slug from the task. Worker logs: `<workspace>/workers/<unit>.md`. Ledger: `<workspace>/progress.md`, one line per event, each starting with the time (`date +%H:%M`), in these formats: `start` (written before the survey), `integration: <branch> from <base>`, `suite <command> <wall time>` (the base's first), `dispatched <unit> (<agent id>, <branch>)`, `merged <unit> (<branch>, <merge-sha>)`, `swept <unit> (<reviews/ folder>)`, `note <what a worker found>`, `phase4 step <n> done`, `review <reviews/ folder>`, `waiting on user <for what>` and `user answered`, `Ruling: <what> — <why> — <cost if wrong>`, `pr <url>`. One ending in a `pr` line is a finished run: move it and `workers/` aside and start fresh. Any other is a run to resume from the ledger and the worker logs, never from recollection: a unit is merged only if the ledger says so, and a dispatched unit with a worker log is a return to process (Phase 3), not one to re-dispatch.

2. **Route based on what you found.** Before the first dispatch on any route, create the integration branch `batch/<batch-name>-integration` (the batch name is the workspace slug) from the base and append its `integration:` line to the ledger.
   - **Slice 0 first**: the plan's Task 1 is Slice 0, or (no plan) the task crosses a boundary whose shape nobody has observed. Dispatch it alone as one `praxis:implementer` (worktree) before decomposing and merge it into the integration branch; write the batch plan's integration contract from its captures; then route the widening units below. No boundary tagged `docs` or `assumed` → skip this. Slice 0 and the single-agent route get an E2E recipe too (step 4's rule).
   - **Parallel**: 2+ units, each with its own test surface, all buildable from a pinned contract. Continue with steps 3-5.
   - **Single agent**: no separable contract-able parts. Cases: wide-but-shallow refactors (rename, type change), structural reorganization, single dense file, whole-system invariant changes, or too small to orchestrate. Skip to Phase 2; spawn one `praxis:implementer` (`subagent_type: "praxis:implementer"`, `isolation: "worktree"`) with the Phase 2 prompt.

3. **Identify work units.** A unit is one or more consecutive plan Tasks sharing a test surface (with no plan, a separable slice of the task). Each unit needs:
   - Clear deliverable (files, behavior)
   - Own test surface (runs in isolation)
   - Minimal coupling (shared interfaces fine; shared mutable state not)

   Two units modifying same file → merge them or define a strict contract (one owns the interface, the other consumes; document direction).

4. **Write the batch plan to `<workspace>/batch-plan.md`.** Per unit: name, description, files, branch (`batch/<batch-name>/<unit-name>`), the command for its own tests, dependencies (units to merge first: they set merge order in Phase 3, never dispatch order). Plus:
   - **Integration contract**: what must hold post-merge (interfaces, naming, config shape)
   - **Integration tests** to run after merge
   - **Whole-suite command**, written out with its parallel and slowest-tests options, its wall time on the base and its slowest tests
   - **E2E recipe**: how a worker verifies its change works end-to-end, not just that unit tests pass: short concrete steps it can run alone, setup included (a browser-automation skill for a UI flow, a CLI or tmux driver, dev server + curl for an API, an existing e2e suite; surfaces per `${CLAUDE_SKILL_DIR}/../verification-before-completion/runtime.md`). None found → if the change has no runtime surface (per that file), record "skip e2e because …"; otherwise ask the user before dispatch, offering 2-3 concrete options; workers can't ask.
   - **Risks**: what could go wrong, what to check on failure

5. **Surface decisions, then proceed.** Present the batch summary inline (units, integration contract, key risks) and continue to Phase 2: the split is not a question for the user. Block for input only on genuine tradeoffs surfaced during research: decisions where no option is clearly better and the pick materially changes what gets built — present each with the options, the tradeoff, and a recommendation, before any workers dispatch. Decisions a `/praxis:design` plan already adjudicated are settled; don't re-ask them.

## Phase 2: Dispatch Workers

Launch all workers in parallel, in the background where the harness allows: a single message with multiple `Agent` tool calls. Each call: `subagent_type: "praxis:implementer"`, `isolation: "worktree"`, unique `name`; append a `dispatched` line to the ledger for each. Workers run independently and return when done — no inter-worker or back-channel communication.

The `praxis:implementer` agent owns the worker procedure (skill loop, commit, log, audit). Your dispatch prompt provides only the unit specifics, sized to the unit (a small one gets the lines it needs, not the batch's whole context) — it must be **fully self-contained** (workers can't see your conversation or peer workers):

- Project language, framework, test runner, conventions
- The flow sketch, its boundary list with shape sources, and the capture paths from Slice 0
- The plan path as an **absolute path**, with whether `plans/` is tracked — a gitignored plans directory isn't in the worker's worktree
- Base: the integration branch (a local ref every worktree sees; a worktree otherwise starts from the default branch and misses Slice 0 and earlier merges)
- Unit's goal, deliverable, files, branch (`batch/<batch-name>/<unit-name>`), acceptance criteria, and the skills the plan lists under **Skills to activate** for its tasks
- The plan's fixed outcomes + epistemic status (outcomes, acceptance criteria, and integration contract binding; internal machinery right-sizeable with a logged deviation)
- Test commands: the unit's own tests, for the loop; the whole suite with its parallel option, its wall time on the base and its slowest tests (the implementer runs it once and reports against these)
- The user's statements, verbatim, all of them
- The sentence "the caller reviews this unit" (the implementer then spawns no reviewer of its own)
- The E2E recipe from the batch plan, or why e2e is skipped
- Worker log path: `<workspace>/workers/<UNIT_NAME>.md` under the worker's own worktree (an isolated worker can't write into the shared checkout); copy it into the workspace when the worker returns
- Integration contract (interfaces, naming, types other units expect), pinned from Slice 0's captures where the plan marked them provisional
- Inline interface definitions for any cross-unit dependency the worker can't see in its own files

## Phase 3: Process Returns, Merge

Process each return as it arrives. If a worker returned blocked, partial or failed, diagnose and rule: re-dispatch with more context, re-scope, drop the unit, or keep it partial.

**Rulings, not stalls.** After dispatch you decide on the user's behalf: a blocked worker re-dispatched or re-scoped, a unit dropped or kept partial when no fixed outcome rides on it, a conflict the integration contract doesn't settle, a review finding, trim cut or spec gap declined. This holds inside the skills Phase 4 loads: their ask-the-user points become rulings. Log each as a `Ruling:` ledger line; Phase 5 lists every one. Stop for the user only before leaving a fixed outcome undelivered or partial, or before something that cannot be undone, spends beyond what the plan or the user allowed, or reaches other people or systems beyond the batch's branches and PR. The user's standing instructions on when to ask and how to lay out a decision govern. Never use a blocking question tool while workers are out: it freezes the thread their returns need.

**Context economy.** Yours is the only context that spans the batch; compacting mid-orchestration loses whatever the ledger doesn't hold. Spend it on coordination, not code: read worker logs, not merged diffs (Phase 4's reviewers and trimmer read the code themselves), and don't re-derive what a worker already reported. The fix split, for every phase: a few obvious lines → fix inline; anything more → an agent. For a unit-scoped fix, send the finding back to the owning worker via SendMessage — it still holds the unit's context, so it writes the fix and commits, and you re-merge (its tree predates peers' merges; fine for unit-scoped work). For cross-unit fixes, or once the worker's worktree is removed (Phase 4 step 7), dispatch a fresh `praxis:implementer` (worktree, fix branch off the integration branch, self-contained brief listing the findings and saying the caller reviews this unit) and merge its branch like any unit.

On worker done:

1. Merge their branch into the integration branch, after the units its dependencies name (hold an early return until they are merged); append a `merged` line to the ledger
2. Run the merged units' own tests; a failure the base already has is reported in the PR's test results as pre-existing, not fixed. Resolve conflicts per the integration contract. The whole suite waits for Phase 4.
3. **Sweep the unit now, while the others build.** Dispatch that unit's reviewers in the background, chosen and briefed as Step 4 of `${CLAUDE_SKILL_DIR}/../review/SKILL.md` says (read the whole step once; its paragraph **Size the sweep by what changed** decides which), on the range in the worker's return line, rooted in the worker's worktree, with the worker's recorded suite run as the green run and without `praxis:spec-reviewer` (Phase 4 step 1 checks completeness; brief `praxis:code-reviewer` so). Each writes to `reviews/<batch timestamp>/<unit>/<reviewer>.md`; append a `swept` line. Don't wait for them or resume the worker yet: every finding is ruled on once, in Phase 4.
4. **Keep the worktree + local branch** — the worker stays resumable for fixes; cleanup is one sweep at the end of Phase 4.
5. **Carry forward**: deviations, integration concerns and follow-ups from the worker log go into the ledger as `note` lines, for the check-in and the PR.

## Phase 4: Real Run, Check-In, One Fix Round

After every unit is merged or ruled on (append a `phase4 step <n> done` line as each step finishes). Invoke `Skill: "praxis:receiving-code-review"` once now; it governs every finding adjudicated below. The integration branch's range is `<base>...<integration branch>`, both from the ledger's `integration:` line.

1. **Run it for real; completeness check and trim beside it.** Dispatch in the background: `praxis:spec-reviewer` (with a plan file: plan as spec, on the merged branch) and `praxis:trimmer` (diff mode, the full diff, fixed outcomes, test command, report path `<workspace>/trim.md`), both given the merged commit and the user's statements. Meanwhile, yourself: the whole suite once on the merged state, measured like the baseline (`suite` ledger line); the plan's integration tests; then the thing itself, driven as the user would, per `${CLAUDE_SKILL_DIR}/../verification-before-completion/runtime.md`: each fixed outcome on real input, and that file's Rehearsal section when the batch crosses an external boundary or runs on infrastructure, on the target or, when it can't be reached before landing, a named stand-in (a container of the target image, a copy of the database). Write down what could not be run. Fix what the run shows now (routed per Phase 3's context economy), so those fixes sit inside the reviewed range.
2. **Apply the completeness and trim results.** Fix Missing, Misunderstood and Against-a-statement gaps, building any missing task first (routed per Phase 3's context economy); rule on the rest with a `Ruling:` line. A gap matching a worker-logged lean-out or a non-behavioral classification is adjudicated against the fixed outcomes, not auto-restored. Apply an L1 cut only when its outcome-trace and falsifier hold up — for guard removals, verify unreachability (validated one frame up, type-guaranteed, or caller-audited) before deleting; never one that cuts against a user statement. L2 findings (the plan clause itself questioned) are never auto-applied; they go to the user at the check-in. Each applied cut is its own commit (revivable via `git revert`). Then `Skill: "praxis:simplify"` with the range as args: it edits in place, so review its edits, revert any that change behavior or fall outside the merged diff, and commit the rest as one commit. Resolve conflicting doc edits from workers. Re-run the tests these edits touch.
3. **Check-in, with the review running.** Start the review first: `Skill: "praxis:review"` with the range as args, naming the unit sweeps' folder (its Units Already Swept) and that step 1 checked completeness against the plan (when it ran). Once every unit sweep is back and its verifier is dispatched (in the background where the harness allows), give the user the check-in as your reply while it works; its return resumes the run. Log `review <its reviews/ folder>` once its `verifier.md` is written: only then does a resumed run go straight to the fix round. A review that dispatches no verifier → give the check-in and go on to step 4 in the same turn. The check-in holds:
   - each fixed outcome and user statement, with what the real run showed for it (the output itself, not "tests pass")
   - every assumption and ruling made since the plan, numbered, each with the pick made (the completeness check's untraced choices among them), the plan's `[assumed, open]` constraints with the lean built, and the unapplied L2 trim findings
   - what was not built, and what could not be run
   - how to try it: the command, the URL, the branch

   It is a showing, not a gate: the run goes on when the verifier returns. It waits for the user's answer only where Phase 5's landing cannot be undone or reaches other people beyond the batch's branch and PR. Their corrections join the fix round if they arrive before it ends; later ones are `/praxis:iterate` items.
4. **One fix round.** The verifier has ruled on every sweep finding and checked the boundaries between units. Fix the Confirmed Critical and Important findings, any Confirmed Suggestion that costs a few lines and adds no machinery, and the user's corrections: a unit's findings go to its worker in one SendMessage, the rest per Phase 3's context economy. Re-run the tests the fixes touch. When the round changed logic, `Skill: "praxis:review"` once more as a Re-Review, its range the fix round's commits, the prior findings named. What the Re-Review still finds is not another round: a Critical or Important leftover is still fixed and re-tested, just not re-reviewed; the rest is declined with the reason as a ruling (Phase 3). Disputed findings are rulings too. The review's Not Worth Fixing list and the Suggestions not taken stay unfixed, logged as one `Ruling:` line naming the items with the verifier's reasons, so the PR shows them.
5. **Check nothing is left unmerged**: for each worker branch, `git log --oneline <integration>..<branch>`; commits on a unit not ruled dropped (a fix a resumed worker committed) are merged now.
6. **Verify the final state**: the whole suite on the final commit, measured (`suite` ledger line), or step 1's run cited when nothing was committed since; drive for real again whatever steps 2 and 4 changed; then `Skill: "praxis:verification-before-completion"`, before the PR and the sweep. Any change after it means running it again.
7. **Sweep worker worktrees + local branches**: `git worktree remove <path>` then `git branch -d <branch>` for each, once every capture path in the worker's log is on the integration branch (removal deletes gitignored files without asking). A capture missing, or either command refusing (uncommitted or unmerged work) → keep that worktree and branch and list them in the final message; never `--force` or `-D`.

## Phase 5: Land

Push the integration branch and create the PR from it, then append `pr <url>` to the ledger:
- Not delivered: each unit dropped or kept partial, and the outcome it leaves unmet (first, when any)
- Summary of what was built, against the user's statements
- List of units, what each did
- Test results: the whole suite's wall time on the base and on the final commit, and each added test over a second
- What the real run showed, and what could not be run
- Concerns/TODOs from workers, and unapplied L2 trim findings for the user's call
- Rulings: every `Ruling:` line from the ledger
- Where the time went, from the ledger's times: research, build, real run, review, fix round, waiting on the user
- Links to plan/design artifacts

Then carry it as far as the user's standing instructions for this repository say (its CI and review, the merge, a deploy), without asking whether to; with none, the PR is where the run ends. Present the PR URL with any not-delivered items and kept worktrees beside it.
