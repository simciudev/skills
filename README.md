# Agent maintenance skills

Ten independent [Agent Skills](https://agentskills.io) for investigating slow workflows, improving reliability and cleaning up a repository. Inspired by [Theo's](https://x.com/theo) engineering prompts. Written for use with the [skills CLI](https://skills.sh).

## Install

Browse the collection, install one skill, or open the interactive installer.

```sh
npx skills add simciudev/skills --list
npx skills add simciudev/skills --skill ci-speedup
npx skills add simciudev/skills
```

## Choose a workflow

| Skill | When to use it |
| --- | --- |
| [agent-history-retention](skills/agent-history-retention/SKILL.md) | Audit coding agent history retention across machines and configure a minimum retention window when requested. |
| [agent-compute-audit](skills/agent-compute-audit/SKILL.md) | Find CPU, RAM and worker contention in coding agent sessions and tune local builds, tests and parallel workflows. |
| [tool-call-audit](skills/tool-call-audit/SKILL.md) | Measure coding agent tool wait times from traces, identify repeated calls and test opportunities for tenfold speedups. |
| [runtime-win-hunt](skills/runtime-win-hunt/SKILL.md) | Profile application runtime across startup, rendering, network, storage and background work to find and verify large speedups. |
| [agent-history-evals](skills/agent-history-evals/SKILL.md) | Turn recurring coding agent failures in local session history into reproducible, editable regression evaluations. |
| [slop-audit](skills/slop-audit/SKILL.md) | Perform a read-only, file-by-file audit of redundant code, vacuous tests, needless abstractions and misleading comments. |
| [app-cost-audit](skills/app-cost-audit/SKILL.md) | Investigate infrastructure spend and user latency from database queries, payloads, caches, logging and background jobs. |
| [backlog-triage](skills/backlog-triage/SKILL.md) | Review all open GitHub issues and pull requests against current code and history, then prepare an approval-gated closure batch. |
| [test-suite-trim](skills/test-suite-trim/SKILL.md) | Identify low-value or flaky tests using repeated runs, historical regression evidence and mutation checks before trimming a suite. |
| [ci-speedup](skills/ci-speedup/SKILL.md) | Benchmark and accelerate CI workflows by reducing critical-path time and billed runner usage while preserving required checks. |

## Try it

> Use tool-call-audit on the last week of sessions for this repo. Show the top three sources of blocked time. Keep raw logs local.

> Use ci-speedup to compare cold and warm builds. You have 20 runner minutes for experiments. Report findings only.

> Use slop-audit on packages/editor. Show me which wrappers are public contracts and which can safely go.

Start with retention if your agents regularly lose history. Use compute and tool traces to decide where to optimize. Turn recurring mistakes into evals before changing instructions.

These skills provide instructions. They do not bundle credentials, launch background services or grant access. Available evidence depends on your agent, connected tools and permissions. Specify the repository, time window, budget and whether you want a report, patch or PR. Review sensitive findings privately before publishing.
