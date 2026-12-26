# Skills

Agent skills that I use in my projects. They work with Claude Code, Codex, pi, OpenCode and other agents that read
skills.

| Skill | What it does |
| --- | --- |
| [do-plan](skills/do-plan/SKILL.md) | Turn a new idea, major feature, or milestone into an owner-approved design, concise docs, and ordered umbrella/sub-issues with a cross-model pre-mortem. |
| [do-pr](skills/do-pr/SKILL.md) | Decide whether a PR is safe, useful, and correct, then act: scan external code before running it, get a cross-model second opinion, and merge, take over, ask for changes or a split, or close it. |
| [do-triage](skills/do-triage/SKILL.md) | Read-only investigation of an issue, plan, user report, or screenshot with a second opinion; optionally drafts a human reply, files a bug, or splits into sub-issues. |
| [do-issue](skills/do-issue/SKILL.md) | Plan, review, build, test, and land a single issue (bug or feature), a batch of issues, or an umbrella/epic issue with sub-issues in isolated worktrees with cross-model reviews. |
| [do-audit](skills/do-audit/SKILL.md) | Deep codebase (`slop`), `tests-ci`, `agent-docs`, or `workflow` audit in a fresh worktree into reviewed stacked PRs (never auto-merged). |
| [do-qa](skills/do-qa/SKILL.md) | End-user QA sweep across browsers, CLI, apps, Docker, plugins, and linked OS environments with a severity-ranked bug table. |
| [do-release](skills/do-release/SKILL.md) | Verify changelog and contributor credits, bump version, tag and watch CI/release workflows, and optionally draft a launch post. |

## Install

Install all skills for your user, for the agents that you use:

```bash
npx skills@latest add shantanugoel/skills -g -a claude-code -a codex -a pi -a opencode
```

The command puts the skills in `~/.agents/skills/` and links them into the directory of each agent.

Update them:

```bash
npx skills@latest update -g
```

To install one skill only, add `-s <skill>`.

## do-*

Explicitly invoked maintainer workflow skills (`disable-model-invocation: true`). Type `/do` in T3 Code or Claude Code
(or `$do` in Codex, `/skill:do` in pi) to pick one:

| Command | Common options |
| --- | --- |
| `do-plan <idea, feature, or milestone>` | `--reviewer <model>`, `--kickoff`, `--ui`, `--no-issues` |
| `do-pr <PR>` | `--reviewer <model>`, `--report-only`, `--deep`, `--takeover`, `--no-watch` |
| `do-triage <issue or report>` | `--reviewer <model>`, `--draft-reply`, `--file-issue`, `--split` |
| `do-issue <issue(s) or epic>` | `--reviewer <model>`, `--subagents`, `--pr-only`, `--merge`, `--linux`, `--no-browser`, `--final-qa` |
| `do-audit <slop\|tests-ci\|agent-docs\|workflow>` | `--reviewer <model>`, `--stacked`, `--report-only` |
| `do-qa [version or scope]` | `--surfaces <list>`, `--linux`, `--reviewer <model>`, `--fix-blockers` |
| `do-release <version>` | `--dry-run`, `--tweet`, `--cleanup` |

All seven respect the active repository's `AGENTS.md`, `CONTRIBUTING.md`, and `CHANGELOG.md` conventions, default to a
pragmatic second opinion from a different provider, and use `t3_environment_links` automatically when `--linux` or
`--env <label>` is passed.
