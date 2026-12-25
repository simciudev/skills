# Agent maintenance skills

[![10 skills on skills.sh](https://img.shields.io/badge/skills.sh-10%20skills-171717?style=flat)](https://skills.sh/simciudev/skills)

Ten [Agent Skills](https://agentskills.io) for finding out where engineering time goes. Measure slow builds, trace agent delays, or turn a recurring mistake into a regression test.

## Quick start

Choose skills interactively with the [skills CLI](https://skills.sh).

~~~sh
npx skills add simciudev/skills
~~~

To install just the CI workflow, run this instead.

~~~sh
npx skills add simciudev/skills --skill ci-speedup
~~~

Then ask your agent to try it.

> Use ci-speedup to find the slowest path through our pull request checks. Compare cold and warm builds. Limit experiments to 20 runner minutes and report findings only.

## Pick a skill

### Agent workflows

| Problem | Skill | What you get |
| --- | --- | --- |
| Sessions disappear too soon | [agent-history-retention](skills/agent-history-retention/SKILL.md) | Retention settings and gaps across machines, with a six-month target |
| Parallel agents slow each other down | [agent-compute-audit](skills/agent-compute-audit/SKILL.md) | A worker count tested against CPU and memory limits |
| Agents spend too long waiting | [tool-call-audit](skills/tool-call-audit/SKILL.md) | A breakdown of delays that accounts for overlapping calls |
| Agents repeat mistakes | [agent-history-evals](skills/agent-history-evals/SKILL.md) | Editable cases to replay failures and compare fixes |

### Performance and cost

| Problem | Skill | What you get |
| --- | --- | --- |
| Users wait for the app to respond | [runtime-win-hunt](skills/runtime-win-hunt/SKILL.md) | Profiles and before-and-after timings for real user journeys |
| Infrastructure bills keep growing | [app-cost-audit](skills/app-cost-audit/SKILL.md) | Cost drivers by route or job and estimated monthly savings |
| Pull requests wait on CI | [ci-speedup](skills/ci-speedup/SKILL.md) | Changes ranked by time saved, runner cost and risk |

### Repository cleanup

| Problem | Skill | What you get |
| --- | --- | --- |
| Redundant code piles up | [slop-audit](skills/slop-audit/SKILL.md) | A read-only review with line counts and reasons to keep or remove code |
| Old issues and PRs obscure active work | [backlog-triage](skills/backlog-triage/SKILL.md) | A proposed closure list for your approval |
| Tests take longer but catch fewer bugs | [test-suite-trim](skills/test-suite-trim/SKILL.md) | Evidence for which tests to keep, simplify or remove |

## Combine skills

**Slow agent sessions**

Start with tool-call-audit to identify the longest waits. If builds slow down when several agents run together, use agent-compute-audit to test different worker counts.

**Slow CI**

Start with ci-speedup. If tests dominate the critical path, use test-suite-trim to check which cases catch real regressions.

> [!NOTE]
> The skills default to a report unless you authorize changes. They use your agent's existing tools and permissions. Keep raw session history private and review findings before sharing them.

Inspired by [Theo's](https://x.com/theo) engineering prompts.
