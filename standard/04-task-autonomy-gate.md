---
title: "4. Task autonomy gate"
parent: "The standard"
nav_order: 4
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# 4. Task autonomy gate

Capability is not permission. Each agent workflow gets the **lowest** level allowed by its own risk factors, and never more than the organisation's earned ceiling from [2. Assessment dimensions](02-assessment-dimensions.md). Record the result with the [task gate record](templates/task-gate-record.md) and in the [autonomy register](templates/autonomy-register.md) (guardrail gov4).

## Risk factors and the highest level each allows

| Factor | Answer | Highest level allowed |
|---|---|---|
| Commits money, contracts or regulatory filings | Yes | L2 |
| | No | no cap |
| System criticality | Tier 1: core, regulated or safety-relevant | L3 |
| | Tier 2: customer-facing, recoverable | L4 |
| | Tier 3: internal tools, low impact | L5 |
| Most sensitive data the agent can reach | Personal, financial or secret | L3 |
| | Internal | L4 |
| | Public or synthetic | L5 |
| Where the action lands, and whether it can be undone quickly (tested) | Production, no tested way back | L2 |
| | Production, reversible | L4 |
| | Branch, sandbox or staging, hard to undo | L3 |
| | Branch, sandbox or staging, reversible | L5 |
| Track record of this workflow | New, or model, tool or prompt changed | L2 |
| | Time-boxed pilot met its targets | L4 |
| | Sustained record, independently reviewed | L5 |

## Decision

1. Task level = the lowest cap across all factors.
2. Allowed level = the lower of the task level and the organisation's earned ceiling.
3. All guardrails marked for the allowed level and below in [3. Guardrail catalogue](03-guardrail-catalogue.md) must be verified for this workflow.
4. Any change to the model, tools, prompts or scope resets the track record to "new" and re-runs this gate.

## Example

A customer-facing (Tier 2) service, internal data only, deploys to production behind a tested rollback, after a pilot that met its targets. The factors allow L4, L4, L4 and L4. If the organisation's earned ceiling is L3, the workflow runs at **L3: human approves at checkpoints**.
