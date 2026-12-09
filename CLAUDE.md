## What This Is

Praxis is a Claude Code plugin: a collection of Markdown files (agents, commands, skills) that extend Claude Code's behavior. There is no compiled code, no build system, no tests, and no dependencies. The content *is* the product.

It was created by merging five upstream plugins (superpowers, feature-dev, pr-review-toolkit, commit-commands, frontend-design) plus content from Claude Code's bundled skills. `upstream.json` tracks the provenance and adaptation level of each file.

## Repository Layout

- `agents/*.md` -- Agent definitions (YAML frontmatter: `name`, `description`, `model`, `effort`, `color`; no `tools` — agents inherit every tool)
- `skills/*/SKILL.md` -- Auto-activating skills (YAML frontmatter: `name`, `description`; skills invocable as slash commands add `argument-hint` when they take arguments and `allowed-tools` when their tool needs are bounded), with optional supporting `.md` files in the same directory
- `.claude-plugin/plugin.json` -- Plugin identity and version
- `.claude-plugin/marketplace.json` -- Marketplace distribution config
- `upstream.json` -- Maps each praxis file to its upstream source(s) and adaptation level (`near-copy`, `moderate`, `significant`, `new`)
- `scripts/` -- Upstream tracking: `sync-upstream.sh` and `analyze-upstream.sh` (Bash), `extract-builtin-skills.py` (Python, needs the `zstd` CLI)

## Conventions

- Every agent pins `model` and `effort` in frontmatter, matched to task shape (model = how hard the task is; effort = how far the agent travels — files read, verification depth). Current tiers: opus+high for generative full tracks (code-architect, implementer, trimmer) and for verification and judgment of scoped input (finding-verifier, code-simplifier); sonnet+xhigh for recall sweeps (code-reviewer, silent-failure-hunter, red-team; the review sweeps report every finding with its confidence and leave worth to the verifier, red-team's go to design's adjudication); sonnet+high for scoped single-dimension legs where travel is the job (code-explorer, spec-reviewer, test-analyzer, type-analyzer, plan-doc-reviewer) and for near-mechanical checks (comment-analyzer). There are currently 14 agents.
- Agents don't pin `tools`: with the field omitted, an agent inherits every tool available to subagents, MCP included. Advisory agents never edit code — they report findings; source is modified only by implementer and by code-simplifier in direct mode.
- `allowed-tools` on a slash-invoked skill pre-approves the listed tools for the invoking turn so they don't prompt; it never restricts — every tool stays callable under the user's permission settings. List what the workflow's own instructions call (a skill that says "invoke `Skill:`" or "spawn via Agent" lists `Skill` / `Agent, Task`). `prototype` and `iterate` omit it: open-ended work has no bounded list worth pre-approving. `/praxis:implement` is the parallel orchestration command. There is no shipping or branch-cleanup command: commits, PRs, and stale-branch sweeps are handled directly.
- **Cross-plugin diataxis reference:** documentation work routes through the external `diataxis` plugin (`diataxis:diataxis`, repo `moiri-gamboni/diataxis-skill`) at four points — implementer step 7 (orchestrated path), design's doc-deliverable task template, review's documentation-unit briefing, and the `/praxis:document` command (corpus-scale: parallel classification → approval gate → per-kind writers → kind-purity review; the one component that hard-requires the plugin rather than degrading). Solo work outside these paths relies on the diataxis skill's own auto-activation. Praxis carries only the classification (which kind the change touches; the feature-work prior: how-to + reference, sometimes explanation, rarely tutorials); every rule about a kind's form lives in that skill, loaded fresh — mirroring how TDD rules live in `praxis:test-driven-development`, not inline. The name-resolution guard applies: unresolvable in namespaced or bare form → surface the plugin install, never substitute. Praxis stays functional without it (the docs steps still run, unguided).
- **Namespaced references:** praxis content refers to its own skills and agents with the `praxis:` prefix — `Skill: "praxis:review"`, `subagent_type: "praxis:implementer"`, `/praxis:design` — because that's the name they register under when the plugin is installed; a local checkout registers them bare. Dispatching skills and the implementer agent carry a name-resolution line: a reference that resolves in neither form is surfaced (to the user, or to the worker log), never silently replaced with a different skill or agent. Dispatch prose says "via Agent" (the current tool name); `allowed-tools` lists both `Agent, Task` so older builds still resolve.
- Skills activate automatically based on their `description` field; that description is effectively the trigger condition. Skills include ideate, prototype, iterate, and observe-before-model alongside the original set.
- **Living decision record:** `/praxis:iterate` maintains the plan artifacts post-pipeline — Resolution Log entries (angle: iterate) for falsifier evidence and decisions, fixed-outcome amendments for scope changes, provenance-tagged constraints for clarifications — and lazily seeds a minimal `plans/<slug>.md` (header + constraints + Resolution Log, in the formats of design's `plan-format.md`) when no artifacts exist. Entry bar: only what a future session would re-litigate; never a changelog. `/praxis:design` 1.1 reads such files and carries sticky rejections and `[user]` constraints forward.
- **CSO (Claude Search Optimization):** Skill descriptions should state WHEN to use the skill (trigger conditions), not WHAT the skill does or how the workflow works. When descriptions summarize the workflow, Claude follows the description shortcut instead of reading the full skill content.
- **Lean mandate:** user-stated outcomes are fixed, machinery is variable; minimum competent implementation; crash-loud for impossible states; defensive code needs scenario/likelihood/consequence; cut-proposals are first-class review findings (raw boundary capture excepted — see Observe before model); tests assert behavior (inputs/state → observable output/effect), never source text or shape. Both pipelines carry an explicit trim pass (the `praxis:trimmer` agent): `/praxis:design` Phase 3 on the plan, `/praxis:implement` Phase 4 on the merged diff. Canonical statement in `skills/design/SKILL.md`; rationale in `plans/lean-mandate.md` (a local, untracked design note).
- **Observe before model:** boundary shapes come from the vendor's current docs plus one captured real call, never memory; raw request/response capture at a boundary is permanent and never a trim target (the named-reader test applies to derived instrumentation); reachable failures propagate with raw context, and a catch needs a named recovery beyond scenario/likelihood/consequence; design's flow sketch tags each boundary's shape source and Task 1 is a Slice 0 through the unobserved ones, which `/praxis:implement` runs and merges before dispatching any unit that touches one or builds to a contract it pins (units that do neither may start beside it); plan vocabulary never reaches code or comments (that rule lives in `skills/design/plan-format.md`'s Quality rules, which design's Phase 3 reads before writing the plan). Canonical statement for the boundary discipline in `skills/observe-before-model/SKILL.md`; rationale in `plans/observe-before-model.md` (a local, untracked design note).
- **One pipeline shape for every route:** say the request back and stop on what only the user can settle; build; run it on real input; show the user the result against their statements while one review runs; one fix round; land. Design with implement, and iterate, differ in how much sits in each moment, not in the order; prototype keeps the order up to its own verification and hands over without a review round, since what it lands is a first version. Three rules hold throughout: each check happens once, at the depth that can see what it checks, and its record (commit, command, result) travels forward instead of being redone; what costs time carries a price and a measurement (tests have a size, the whole suite is timed against a baseline, the implement ledger carries times); the user's statements, verbatim with their hedges, are the reference for plans, briefs, reviews and reports, and travel whole: design keeps them in one file that briefs name, and no brief carries a selection. Praxis says what must be put in front of the user and when; the user's own standing instructions say how a question is laid out, whether work waits on it, and how finished work lands. The one exception is design's restatement, which ends the turn whatever those instructions say about not waiting: a wrong reading of the request is the defect no later step can see. A rule about asking, stopping or landing added to any skill is checked against that division first. Rationale and the measurements behind it: `plans/usage-analysis-2026-12.md` (a local, untracked note).
- **Where a rule lives decides whether it runs:** a step that is one sentence in a long procedure gets skipped, and long sessions stop loading the orchestration skills while still spawning the agents. A rule every session must follow goes in the agent definition that every spawn reads (the implementer's review step, which runs unless the dispatcher says it reviews the unit, and its return line saying which happened; the review agents' line on not running the whole suite), in a required field of an output format, or at the top of a skill as its first output (iterate's say-back, design's restatement), before it goes anywhere else.
- **Token efficiency:** Keep skill content concise. Frequently activated skills: < 200 words getting-started section. Other skills: < 500 words for core content. Supporting files can be longer. Hard ceiling: every SKILL.md under 19,000 characters, because after auto-compaction Claude Code re-attaches only the first 5,000 tokens (~20,000 characters) of each invoked skill, base path and substituted arguments included, and the tail past that is lost.
- A unit is reviewed once: by whoever dispatched the implementer when the brief says "the caller reviews this unit" (`/praxis:implement` and iterate's delegated builds do), otherwise by a `praxis:code-reviewer` the implementer spawns itself, so a session that never loaded an orchestration skill still gets a reviewed diff. The code-reviewer agent merges what were originally three upstream variants (one has since been deleted upstream; two remain tracked). It auto-detects plan context, scores every finding's confidence (marking those under 80 as below the bar), and ends with a "Ready to merge?" verdict.

## Upstream Tracking

Files with `near-copy` adaptation in `upstream.json` should stay close to their source. Be conservative when editing them; prefer changes that the upstream would also benefit from.

Files with `new` adaptation have no upstream counterpart and can be freely modified.

```bash
# Sync upstream, analyze changes, apply improvements, open a PR
scripts/analyze-upstream.sh

# Non-interactive (for cron)
scripts/analyze-upstream.sh --auto

# Sync only (no analysis)
scripts/sync-upstream.sh
```

The `upstream` branch stores verbatim copies. Synced commit hashes are recorded per-source in `_source_commits.json` on that branch. The last reviewed sync is `last_analyzed_upstream_commit` in `upstream.json` (per source: `sources.<name>.last_analyzed`); update both after every review, scripted or by hand.

The `claude-code` source (`"builtin": true`) is not a GitHub repo: it tracks the prompts of Claude Code built-in skills, which are compiled into the installed binary. The sync runs `scripts/extract-builtin-skills.py` (needs `zstd`) on the newest version under `~/.local/share/claude/versions` (override with `CLAUDE_VERSIONS_DIR`), writes one normalised `claude-code/<skill>.md` per name in the source's `skills` list, and records the version string where other sources record a commit hash. To watch another built-in skill, add its name to that list: skills shipped as markdown files (or loaded from one by their registration) are extracted verbatim, prompts that live in JS string literals are recovered heuristically by their registered name. A listed skill the extractor cannot find fails the sync before anything is committed; if Claude Code really dropped it, remove the name from the list and the next sync shows the deletion in the diff.

### Adding a New Upstream Plugin

When incorporating a new source plugin into praxis:

1. Add an entry under `sources` in `upstream.json` (format: `{"repo": "owner/repo", "path": "subpath"}`)
2. Add mapping entries in `upstream.json` for each file taken from the plugin
3. Add attribution to `NOTICE` (include license text and list of derived files)
4. Update `README.md` (plugin count, skills/commands/agents tables, license section)
5. Copy the actual content files into the appropriate directories

A source tracked only for comparison (nothing derives from it yet) needs step 1 alone.

## Versioning

The patch version in `plugin.json` is auto-bumped by a pre-commit git hook (a local `.git/hooks/pre-commit`, not tracked; a fresh clone bumps by hand). `marketplace.json` carries no version: Claude Code reads `plugin.json`'s, and setting both is what its docs warn against. Claude Code uses the version string to detect plugin updates; without a bump, new content won't reach users.

Bump MAJOR or MINOR manually when appropriate:
- **MINOR**: new skills, commands, or agents; significant behavior changes to existing ones
- **MAJOR**: breaking changes (renamed/removed skills or commands, changed trigger conditions)

When bumping manually, edit `.claude-plugin/plugin.json`. The hook will still increment patch on top of whatever you set.

## License

AGPL-3.0. Incorporates MIT-licensed material from superpowers and claude-code-security-review, and Apache-2.0-licensed material from frontend-design, feature-dev and pr-review-toolkit. See NOTICE for attribution.
