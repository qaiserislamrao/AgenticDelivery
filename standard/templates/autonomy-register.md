---
title: "Autonomy register"
parent: "Templates"
nav_order: 1
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# Autonomy register

One row per agent workflow. The register is the governance forum's record of who may let agents do what, and it is the first thing an auditor will ask for. Download the spreadsheet version: [autonomy-register.csv](https://github.com/qaiserislamrao/AgenticDelivery/blob/main/standard/templates/autonomy-register.csv).

## Fields

| Field | What to record |
|---|---|
| Workflow ID | A stable identifier, for example `WF-012`. |
| Workflow | What the agent does, in one line. For example: "Dependency updates for internal Tier 3 services". |
| Lifecycle phases | Which of plan, develop, build, test, release, deploy and operate it touches. |
| Owner | The named person accountable for everything the agent does in this workflow. |
| Agent and model | The agent product or platform, the model and version, and the agent identity it runs under. |
| Criticality tier | 1, 2 or 3. |
| Data class | The most sensitive data the agent can reach. |
| Reaches production | Yes or no. |
| Tested rollback | Yes or no, with the date of the last test. |
| Task gate result | The level the [task autonomy gate](../04-task-autonomy-gate.md) allows. |
| Approved level | The level the governance forum approved. Never above the task gate result or the earned ceiling. |
| Level in use | The level the workflow actually runs at. Any difference from the approved level is control lag. |
| Guardrails verified | Reference to the completed verification checklist for this workflow's scope. |
| Impact assessment | Reference, where guardrail gov8 requires one. |
| Obligations | Regulations or contracts that apply, for example SOX change control, NYDFS Part 500, FedRAMP or CMMC scope. |
| Exceptions | Open exception IDs and their expiry dates. |
| Approved by and date | The forum decision reference. |
| Next review | No more than 90 days ahead. |
| Status | Active, paused, demoted or retired. On retirement, record when the agent's credentials were revoked (guardrail idn6). |

## Example

| Workflow ID | Workflow | Owner | Tier | Data class | Task gate | Approved | In use | Next review | Status |
|---|---|---|---|---|---|---|---|---|---|
| WF-001 | Dependency updates, internal Tier 3 services | Platform lead | 3 | Internal | L4 | L3 | L3 | 2027-02-15 | Active |
| WF-002 | Ticket to pull request, customer portal | Portal engineering manager | 2 | Personal | L3 | L3 | L3 | 2027-01-30 | Active |
| WF-003 | Build failure triage | DevOps lead | 3 | Internal | L4 | L3 | L4 | 2027-01-10 | Control lag: cap to L3 |
