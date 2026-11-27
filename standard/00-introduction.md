---
title: "Framework guide"
nav_order: 2
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# Framework guide

## Why this framework exists

AI agents can now plan work, write and test code, open pull requests, run pipelines and act on production systems. Organisations that adopt them quickly see real throughput gains, and also new failure modes: changes nobody fully reviewed, agents acting with a developer's full permissions, prompts treated as if they were controls, and review queues that grow faster than the people who clear them.

Most existing maturity models measure how much AI an organisation uses. This framework measures something different: **how much autonomy an organisation can safely give agents, based on controls it can prove**. It is written for organisations moving from traditional software delivery to agent-assisted and agent-run delivery, especially those in regulated sectors such as banking and the public sector.

## Who it is for

| Reader | Use it to | Start with |
|---|---|---|
| Executives and sponsors | Set risk appetite, fund the transition, read assessment results | This guide, [stages](01-stages-and-autonomy.md), [roadmap](08-roadmap.md) |
| Engineering and delivery leaders | Decide where agents may act, plan the transition, measure results | [Lifecycle phase guidance](09-lifecycle-phases.md), [task autonomy gate](04-task-autonomy-gate.md), [metrics](07-metrics.md) |
| Platform and security teams | Build and prove the guardrails | [Guardrail catalogue](03-guardrail-catalogue.md), [verification checklist](templates/guardrail-verification.md) |
| Risk, compliance and audit | Map controls to obligations, test that they work | [Governance](05-governance.md), [US compliance crosswalk](06-us-compliance-crosswalk.md), [running an assessment](10-assessment-method.md) |

## What it is, and what it is not

It **is** a maturity model, a catalogue of guardrails, a governance operating model and an assessment method for the software delivery lifecycle, with templates and a free assessment tool.

It is **not** a certification, a legal opinion, or a risk framework for the AI features in the products you ship. Product AI risk (bias, harmful content, misuse by end users) needs a product-level assessment, for example with the NIST AI Risk Management Framework.

## Design principles

1. **Autonomy is earned, not configured.** An agent may do only what the organisation's proven controls support. Capability is not permission.
2. **Evidence over assertion.** A maturity level counts only when someone other than the assessor can inspect the evidence. A level without evidence counts one lower.
3. **The weakest control sets the ceiling.** Strong tooling cannot compensate for missing identity, runtime, data or governance controls. Scores are gated, never averaged.
4. **Enforce outside the model.** Instructions in a prompt are guidance. A guardrail is enforced by a system the agent cannot talk its way past, and it is tested.
5. **Humans stay accountable.** Every agent, workflow and agent-authored change has a named human owner. Some decisions are never delegated.
6. **Reversibility governs autonomy.** The less reversible an action, the more human approval it needs, whatever the agent's track record.
7. **Pair speed with stability.** Every throughput measure is read alongside a quality or stability measure, against your own human baseline.
8. **Regress automatically.** Autonomy drops without a meeting when a guardrail fails, an action cannot be attributed, or quality slips.

## How the parts fit together

```mermaid
flowchart LR
  A[Assess 12 dimensions<br/>with evidence] --> C{Earned autonomy<br/>ceiling}
  B[Verify guardrails<br/>for each level] --> C
  C --> D[Task autonomy gate<br/>per workflow]
  D --> E[Autonomy register]
  E --> F[Governance forum<br/>grants, caps, revokes]
  F --> G[Paired metrics and<br/>demotion triggers]
  G -->|reassess every 60-90 days| A
```

1. **[Stages and autonomy levels](01-stages-and-autonomy.md)** define the path: five organisational stages, and five levels of agent autonomy from L1 Operator to L5 Observer.
2. **[Assessment dimensions](02-assessment-dimensions.md)** measure twelve capabilities with evidence. The six control dimensions set the assessed ceiling.
3. **[The guardrail catalogue](03-guardrail-catalogue.md)** lists 44 guardrails, each tied to the autonomy level that needs it. Verified guardrails set the audited ceiling. The lower of the two is the **earned ceiling**.
4. **[The task autonomy gate](04-task-autonomy-gate.md)** sets the level for one workflow from its own risk, never above the earned ceiling.
5. **[Governance](05-governance.md)** decides who grants, caps and revokes autonomy, and records it in the autonomy register.
6. **[Lifecycle phase guidance](09-lifecycle-phases.md)** describes what agents may do in each phase of delivery at each level.
7. **[Metrics](07-metrics.md)** and demotion triggers keep the ceiling honest over time. **[The roadmap](08-roadmap.md)** orders the work.
8. **[The US compliance crosswalk](06-us-compliance-crosswalk.md)** maps the guardrails to NIST publications and US regulatory expectations.

## Using it for the first time

1. Read this guide and the [stages](01-stages-and-autonomy.md).
2. Open the [assessment tool](https://qaiserislamrao.github.io/AgenticDelivery/tool/) and load the example profile to see how scoring works.
3. Follow [Running an assessment](10-assessment-method.md) with the [templates](templates/README.md) to assess one scope properly, with evidence.
4. Compare the earned ceiling with the autonomy your agents use today. If there is control lag, cap autonomy or close the gap first.
5. Plan the next phase from the [roadmap](08-roadmap.md) and set up the [governance forum](05-governance.md).

## Versioning

The framework uses major versions for changes to scoring, levels or the guardrail set, and minor versions for corrections and new references. Each assessment should record the version used. See the [changelog](../CHANGELOG.md).
