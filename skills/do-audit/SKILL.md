---
name: do-audit
description: "Run a focused codebase, test/CI, agent-docs, or agent-workflow audit in a fresh worktree using parallel subagents, cross-model review, and stacked PRs without auto-merging. Use only when the owner explicitly invokes it, for example /do-audit, $do-audit, /skill:do-audit or \"do-audit slop\"."
disable-model-invocation: true
---

# do-audit

Syntax: `do-audit <slop | tests-ci | agent-docs | workflow | custom focus> [options]`

## Targets

| Target | Focus |
| --- | --- |
| `slop` | Hunt dead code, duplicated logic, over-abstracted wrappers, unused exports, and AI-generated cruft. Delete or simplify while preserving behavior. |
| `tests-ci` | Purge slow, flaky, low-value fluff tests; keep and fix real regression tests. Profile CI and make it faster/cheaper via caching, parallelism, splitting, and removing redundant work without losing real coverage. |
| `agent-docs` | Audit agent instruction files (`AGENTS.md`, `CLAUDE.md`, rules, templates; plus global ones only if asked). Delete wrong, outdated, contradictory, or bloated rules and bring them into sync. |
| `workflow` | Audit recent agent usage history and repo tooling for serial bottlenecks, collisions, and slow or repeated manual steps. Fix tooling and structure so parallel agents run cleanly and fast. |

If a custom focus is given instead, apply the same audit process to that scope.

## Options

| Option | Effect |
| --- | --- |
| `--reviewer <model>` | Model for reviewing findings and final PRs. Default: a strong model on a different provider than the current agent. |
| `--stacked` | Group changes into logical, reviewable stacked PRs (default when an audit spans distinct subsystems). |
| `--report-only` | Audit and present prioritized findings without editing files or opening PRs. |
| `--pr-only` | Default. Raise PR(s) and stop—**never auto-merge audits** unless explicitly instructed. |

Accept equivalent plain-English overrides in the prompt (e.g., `"review with astra"`, `"report only"`).

## Workflow

1. **Isolate.** Start from a fresh git worktree off latest `origin/<default-branch>` (unless `--report-only`). Read `AGENTS.md` and repo check scripts first.
2. **Fan out read-only exploration.** Spawn parallel read-only subagents to audit independent areas of the codebase, tests, CI, or history. Require concrete evidence (`path:line`, timings, call sites) for every finding.
3. **Prune & validate findings.** Drop speculative or risky refactors. Consult `--reviewer` pragmatically (via `delegate_task` in T3 Code after `orchestrator_capabilities`, or native subagents) to challenge the plan before editing.
   - If `--report-only`, return a concise prioritized table of findings and stop.
4. **Apply cleanly in logical groups.**
   - Keep behavior intact; do not mix unrelated cleanups into one giant PR.
   - Run the full relevant test/check suite after each group (never weaken real test coverage to make tests faster).
5. **Cross-model review & PRs.**
   - Get a pragmatic review of the changes from `--reviewer` and fix required findings.
   - Open clean PR(s) (stacked if dependent) with concrete before/after metrics (lines removed, CI/test timings, bottlenecks fixed).
   - **Do not merge** unless the owner explicitly asks. Report PR URLs, check status, and anything not verified.
