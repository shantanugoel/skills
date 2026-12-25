---
name: do-fix
description: "Root-cause, plan, review, fix, test, and land one or more issues methodically in isolated worktrees with cross-model reviews. Use only when the owner explicitly invokes it, for example /do-fix, $do-fix, /skill:do-fix or \"do-fix 262-284\"."
disable-model-invocation: true
---

# do-fix

Syntax: `do-fix <issue #(s), range, or thread ref> [options]`

## Options

| Option | Effect |
| --- | --- |
| `--reviewer <model>` | Model for plan and code reviews. Default: a strong model on a different provider than the current agent. |
| `--pr-only` | Open PRs and wait for review/CI, but do not merge. |
| `--merge` | Default. Merge each PR once CI passes and close the issue before starting the next. |
| `--linux` / `--env <label>` | Also build/test on a linked remote environment (check `t3_environment_links` for a reachable Linux/matching host). |
| `--no-browser` | Skip real-browser end-user verification (use only for purely non-UI changes). |

Accept equivalent plain-English overrides in the prompt (e.g., `"review with fable"`, `"don't merge"`, `"test on linux"`).

## Workflow

1. **Read project rules.** Check `AGENTS.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, and any repo worktree/test scripts first. Never touch live user data; use throwaway data directories.
2. **Order the work.** Read every target issue (or referenced thread). Group tightly coupled issues only when splitting makes no sense; otherwise order them cleanly so each issue ships independently.
3. **Execute one issue at a time in an isolated worktree** (branched off latest `origin/<default-branch>`):
   - **Root cause & plan:** Inspect the code, identify the real root cause, and write a minimal, pragmatic fix plan. Keep user UX/UI simple and low-friction.
   - **Plan review:** Consult `--reviewer` pragmatically (via `delegate_task` in T3 Code after `orchestrator_capabilities`, or native subagents) before coding. Resolve real issues; skip scope creep.
   - **Implement:** Make the smallest clean change that fixes the root cause without regressions.
   - **Test thoroughly:**
     - Add tests only where they catch real regressions—no fluff or mock-only tests.
     - Run the repo's check/test suite.
     - Unless `--no-browser` or purely headless, verify the fix as a real end user (real browser/CLI/app against throwaway data).
     - If `--linux` or `--env <label>` is set, check `t3_environment_links`, push the branch so the remote host can fetch it, and delegate the remote verification pass via `delegate_task` with `target.environmentId`.
   - **Code review:** Get a final pragmatic diff review from `--reviewer` and address required findings.
   - **Ship:** Update `CHANGELOG.md` if user-facing (crediting external reporters when known), open a PR following the repo template, and wait for CI.
     - If `--merge` (default): merge once CI is green and verify the issue closes before starting the next issue.
     - If `--pr-only`: leave the PR open and report its URL and status.
4. **Clean up.** Remove finished temporary worktrees and merged branches once done, and summarize every issue's PR, verification, and anything not tested.
