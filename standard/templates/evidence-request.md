---
title: "Evidence request"
parent: "Templates"
nav_order: 3
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# Evidence request

Send this to each team or evidence owner at the start of an assessment. For each dimension, the team states the level it claims and supplies the listed evidence. Evidence must be inspectable by someone other than the assessor and drawn from real systems, not demonstrations.

**Organisation or scope:**
**Assessment lead:**
**Evidence due by:**

## Engineering capability

| Dimension | Level claimed | Evidence requested | Location or link | Owner |
|---|---|---|---|---|
| Delivery foundations | | Pipeline configuration, test flakiness report, record of the last rollback drill. | | |
| Specification and context | | Spec template, change history of instruction files, inventory of context sources. | | |
| Agent platform and orchestration | | Tool and model inventory, platform architecture, list of agent-run workflows. | | |
| Verification and quality | | Branch protection rules, gate pass rates, agent versus human change failure data. | | |

## Controls

| Dimension | Level claimed | Evidence requested | Location or link | Owner |
|---|---|---|---|---|
| Agent identity and access | | Agent identity inventory, credential lifetimes, one sampled action traced to its delegator. | | |
| Runtime action guardrails | | Policy-as-code repository, blocked-action log, kill-switch drill result. | | |
| Code and supply-chain guardrails | | Scanner coverage report, provenance attestation for a recent release. | | |
| Data and IP protection | | Acceptable-use policy, gateway or DLP logs, matrix of approved models per data class. | | |
| Observability and incident response | | Dashboard, one retrieved session trace, the last agent incident postmortem. | | |
| Governance and accountability | | Forum charter, autonomy register, minutes of the last autonomy decision, audit report. | | |

## Organisation

| Dimension | Level claimed | Evidence requested | Location or link | Owner |
|---|---|---|---|---|
| People and operating model | | Training records, role descriptions, reviewer workload data. | | |
| Value and cost management | | Cost report by workflow, before and after outcome metrics. | | |

## Also provide

- A list of every agent workflow in scope, with its owner and the autonomy level it runs at today.
- Delivery baselines for the last 90 days: lead time, deployment frequency, change failure rate and time to restore, split by agent-authored and human-authored changes where possible.
- The most recent agent-related incident or near miss, and its postmortem if one exists.
