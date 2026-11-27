---
title: "7. Metrics"
parent: "The standard"
nav_order: 7
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# 7. Metrics

Pair every speed number with a stability number. Compare agent work against your own human baseline on the same codebase, **per change rather than per line**. The watch thresholds below are starting points to calibrate against your own history. They are not industry benchmarks.

## Delivery metrics

| Metric | Formula | Paired with | Watch threshold | Action |
|---|---|---|---|---|
| **Review load ratio** | Review minutes per agent change ÷ review minutes per human change | Agent changes merged per week | Above about 1.5 | Shrink change size and add deterministic gates before review, rather than adding reviewers. |
| **Change failure ratio** | Agent change failure rate ÷ human change failure rate. A failure is a change that needed a rollback, hotfix or revert. | Deployment frequency | Above 1.0 | Hold autonomy where it is. Above target for two periods, lower it. |
| **Net value per task** | (Human hours the task would take − review hours) × (1 − rework rate) × loaded hourly cost − (model cost + platform and licence share) | Task completion rate | Negative, or below the cost of running the task | Stop or redesign the workflow. This excludes the cost of incidents, so read it alongside the change failure ratio. |

## Governance metrics

| Metric | What it tells you | Direction |
|---|---|---|
| Control lag count | Workflows running above their registered or earned level | Zero |
| Unattributed agent actions | Actions with no agent identity or delegating person | Zero |
| Guardrail intercepts per 100 runs | How often agents hit a deny rule. Rising: drift or attack. Zero for a long time: the rule may not be firing. | Stable, investigated |
| Autonomy register coverage | Share of agent workflows with owner, level, tier and an in-date review | 100% |
| Time to stop all agents | Measured in a drill, including credential revocation | Within target, each quarter |
| Open exceptions past expiry | Governance debt | Zero |
| Median approval time on agent changes | Very short times on large changes signal rubber-stamping | Plausible for change size |
