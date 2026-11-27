---
title: "1. Stages and autonomy levels"
parent: "The standard"
nav_order: 1
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# 1. Stages and autonomy levels

A **stage** describes what the organisation can safely run, and sets a ceiling on agent autonomy. Individual workflows sit at or below that ceiling (see [4. Task autonomy gate](04-task-autonomy-gate.md)). Stage 5 is a destination for low-risk, reversible workloads only. Most regulated systems should stop at Stage 3 or 4 by choice.

## Autonomy levels

| Level | Who does what | Human oversight |
|---|---|---|
| **L1 Operator** | Human directs every step. AI suggests. | In the loop at each step |
| **L2 Collaborator** | Agent completes bounded tasks. Human reviews every output before it lands. | Approval of every change |
| **L3 Consultant** | Agent leads multi-step work and stops at defined checkpoints. | Approval at checkpoints |
| **L4 Approver** | Agent acts end to end. Human approves exceptions and high-impact actions. | Management by exception |
| **L5 Observer** | Agent acts without approval. Human monitors and can stop it. | Monitoring plus kill switch |

Level names follow Feng, McDonald and Zhang, *Levels of Autonomy for AI Agents* (2025), which defines levels by the role the human keeps. What each level means in practice for each phase of delivery is set out in [9. Lifecycle phase guidance](09-lifecycle-phases.md).

## Stages

### Stage 1: Ad hoc (autonomy ceiling L1 Operator)

Traditional delivery with unmanaged, individual AI use. Humans write the code and AI suggests.

- **Main risk at this stage:** Shadow tools, data leaving the organisation, no baseline to measure against.
- **Exit gate, evidence to move on:** Tool and model inventory. Acceptable-use policy and data classification. Baseline delivery metrics. A named sponsor and owner.
- **Drop back a stage when:** Unsanctioned tools reappear, or policy is not followed in practice.

### Stage 2: Embedded (autonomy ceiling L2 Collaborator)

Sanctioned tools inside team workflows. Agents complete bounded tasks and a human reviews every change.

- **Main risk at this stage:** Review overload and rubber-stamping as change volume rises faster than verification capacity.
- **Exit gate, evidence to move on:** Agents on their own identities in sandboxes. Deterministic gates before human review. Agent and human metrics separated. Autonomy register and governance forum running.
- **Drop back a stage when:** Agents found running on developer credentials, or review load beyond capacity.

### Stage 3: Coordinated (autonomy ceiling L3 Consultant)

Agents work across lifecycle phases under enforced guardrails. Humans approve at checkpoints.

- **Main risk at this stage:** Coding gains absorbed by manual release steps and security silos. Guardrails that exist on paper only.
- **Exit gate, evidence to move on:** Signed provenance. Kill switch drilled. Risk-tiered release policy as code. Queryable traces. Independent assurance completed.
- **Drop back a stage when:** A guardrail bypass, an unattributed action, or a failed kill-switch drill.

### Stage 4: Orchestrated (autonomy ceiling L4 Approver)

A shared agent platform runs spec-to-deploy workflows. Humans manage by exception on lower-risk tiers.

- **Main risk at this stage:** Governance debt from controls retrofitted after scaling. Skill decay in the people who supervise.
- **Exit gate, evidence to move on:** Continuous adversarial testing. Multi-agent anomaly monitoring. Automatic demotion wired to metrics. Continuous attestation.
- **Drop back a stage when:** Exceptions pile up past expiry, or change failure ratio stays above target.

### Stage 5: Self-optimising (autonomy ceiling L5 Observer)

Continuously verified delivery for workloads that are low-risk and quickly reversible. Humans monitor and set policy.

- **Main risk at this stage:** Emergent failures between agents, cascades, and slow erosion of human understanding of the system.
- **Exit gate, evidence to move on:** No further stage. Hold this level only where evidence stays current.
- **Drop back a stage when:** Any lapse in continuous testing or attestation returns the workload to Stage 4.
