---
title: "Glossary and FAQ"
nav_order: 6
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# Glossary and FAQ

## Glossary

| Term | Meaning in this framework |
|---|---|
| **Agent** | An AI system that can plan and take actions through tools (editing files, running commands, calling APIs), not only suggest text. |
| **Agent workflow** | A defined, repeatable piece of delivery work that an agent performs, such as "dependency updates for internal services" or "triage of failed builds". Autonomy is granted per workflow. |
| **Agent-authored change** | Any change to code, configuration, infrastructure or documentation produced mainly by an agent, whoever approved it. |
| **Autonomy level** | How much an agent may do without a human approving it, from L1 Operator to L5 Observer. See [stages and autonomy levels](01-stages-and-autonomy.md). |
| **Stage** | The organisation's overall maturity, from 1 Ad hoc to 5 Self-optimising. A stage sets a ceiling on autonomy. |
| **Dimension** | One of twelve capabilities scored in an assessment. Six are **control dimensions**, which set the assessed ceiling. |
| **Evidenced level** | The level a dimension counts at after evidence is checked: the claimed level, minus one if evidence is missing. |
| **Assessed ceiling** | The lowest evidenced level among the control dimensions. |
| **Audited ceiling** | The highest autonomy level whose guardrails are all verified. |
| **Earned ceiling** | The lower of the assessed and audited ceilings. No workflow may run above it. |
| **Control lag** | The highest autonomy level any agent workflow runs at, minus the earned ceiling. Any positive value needs action. |
| **Guardrail** | A control that is enforced by a system and tested. A rule that exists only in a policy or a prompt is guidance, not a guardrail. |
| **Prevent, Detect, Correct** | Guardrail types: stop the bad action, notice it, or undo and contain it. |
| **Task autonomy gate** | The rule that sets one workflow's level from its own risk factors. See [the gate](04-task-autonomy-gate.md). |
| **Autonomy register** | The record of every agent workflow, its owner, approved level, risk tier, review date and exceptions. |
| **Governance forum** | The cross-functional group that grants, caps and revokes autonomy. |
| **Workflow owner** | The named person accountable for everything an agent does in a workflow. |
| **Delegating person** | The human on whose authority an agent acts in a given run. Every action must trace back to one. |
| **Demotion trigger** | An event that lowers a workflow's autonomy automatically, such as a guardrail bypass or an unattributed action. |
| **Kill switch** | A tested way to stop all agents and revoke their credentials within a set time. |
| **Blast radius** | The maximum harm one agent run can cause, limited by permissions, budgets and scope. |
| **Criticality tier** | Tier 1: core, regulated or safety-relevant systems. Tier 2: customer-facing, recoverable. Tier 3: internal tools, low impact. |
| **Reversible** | An action that can be undone quickly by a rollback that has actually been tested. |
| **Provenance** | A signed record linking a released artifact to its source commits, build, agent run and approver. |
| **AI component inventory** | The list of models, adapters, MCP servers, agent skills and other AI components in use, with source and integrity checks. |
| **MCP server** | A Model Context Protocol server: a common way to give agents access to tools and data. Each one widens what an agent can do. |
| **Prompt injection** | Instructions hidden in content an agent reads (an issue, a web page, a document) that try to make it act against its instructions. "Indirect" when it arrives through data rather than from the user. |
| **Memory poisoning** | Planting false or malicious content in an agent's memory or knowledge store so it misbehaves later. |
| **Review load ratio** | Review effort per agent change divided by review effort per human change. |
| **Change failure ratio** | Agent change failure rate divided by human change failure rate. |

## Frequently asked questions

**Is Stage 5 the goal?**
No. Stage 5 suits only workloads that are low-risk and quickly reversible. Most regulated systems should settle at Stage 3 or 4 by choice. The goal is to have no control lag at whatever level you run.

**Why does one weak control cap everything?**
Because agent failures route around strong areas to weak ones. Excellent test automation does not help if an agent holds a developer's production credentials. Averaging would hide exactly the gap that causes the incident.

**Can a pilot run above the organisation's ceiling?**
Only within a defined scope. The earned ceiling can be computed for one platform, team or pilot using the controls and guardrails that apply there (scoring rule 7 in [Assessment dimensions](02-assessment-dimensions.md)). A pilot at L3 needs all L3 guardrails verified for the pilot's scope and the governance forum's approval.

**Can we skip a stage?**
You can move quickly, but not skip the exit evidence. Each stage's exit gate lists controls the next stage depends on.

**Do the guardrails replace our existing secure development controls?**
No. They add what agents need on top of them. Most organisations will find many guardrails already partly in place, especially in code scanning and release management.

**How does this relate to DORA metrics?**
Use DORA's delivery measures (lead time, deployment frequency, change failure rate, time to restore) as your baseline, split by agent-authored and human-authored changes. The [metrics](07-metrics.md) compare the two.

**Our developers only use coding assistants in the IDE. Does this apply?**
Yes, at L1 and L2. The L1 and L2 guardrails cover inventory, acceptable use, data classification, review and labelling of AI-assisted changes. Assistants with agent modes that run commands or edit many files are L2 or higher.

**Is this a certification?**
No. Organisations may say they have assessed themselves against the framework, naming the version. Claims of certification or compliance are not permitted; see the [naming policy](../NAMING.md).

**Does it cover regulations outside the US?**
The current crosswalk covers NIST and US requirements. The guardrails are written to be regulator-neutral, and further crosswalks can be added as separate documents. Contributions are welcome.

**How long does it take to reach Stage 3?**
Indicatively six to nine months for a mid-sized engineering organisation starting from Stage 1, but the exit evidence, not the calendar, decides. See the [roadmap](08-roadmap.md).
