---
title: "5. Governance operating model"
parent: "The standard"
nav_order: 5
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# 5. Governance operating model

An agent is never accountable. Every agent, workflow and agent-authored change has a named human owner, and autonomy moves up or down only through a recorded decision.

## Roles and decision rights

| Role | Decides | Answers for |
|---|---|---|
| **Executive sponsor** | Risk appetite: the highest autonomy allowed per criticality tier. Funding. | Outcomes and incidents at organisation level |
| **AI engineering governance forum** (engineering, security, risk, architecture, product) | Grants, caps and revokes autonomy per workflow. Approves exceptions with an expiry date. | The autonomy register and policy |
| **Workflow owner** | Proposes autonomy changes with evidence. Stops the workflow. | Everything the agent does in that workflow |
| **Agent platform team** | Approved tools, models, sandboxes, routing, tool allowlists. | Guardrails being enforced and unbypassable |
| **Security** | Threat model, identity and access standards, adversarial tests. | Detection and response for agent misuse |
| **Risk and compliance** | Risk tiering, mapping of controls to obligations. | Challenge of first-line decisions |
| **Internal audit** | Scope and frequency of independent testing. | Assurance that controls work as claimed |
| **Engineers** | Whether an agent's output is good enough to accept. | Changes they approve, whoever wrote them |

## The autonomy register

One entry per agent workflow, using the [autonomy register template](templates/autonomy-register.md), holding at least: workflow and owner, approved autonomy level, criticality tier, data class, the task gate result, guardrails verified (and by whom), impact assessment where required (gov8), applicable obligations (for example SOX, NYDFS, FedRAMP or CMMC scope), exceptions with expiry dates, and the next review date.

## Raising autonomy

1. The owner proposes the workflow, target level and stop conditions, using the [task gate record](templates/task-gate-record.md).
2. The [task autonomy gate](04-task-autonomy-gate.md) is run and recorded.
3. Guardrails for the target level are verified by someone other than the owner.
4. A time-boxed pilot runs on a limited scope with agreed metrics.
5. The forum's decision is entered in the register with a review date.
6. The workflow re-qualifies whenever the model, tools, prompts or scope change.

## Lowering autonomy, automatically

Autonomy drops one level, without waiting for a meeting, when:

- a guardrail is bypassed, disabled or found untested;
- an action cannot be attributed to an agent and a delegating person;
- an agent-caused incident exceeds the agreed severity;
- the agent change failure ratio stays above target for two periods running;
- review load exceeds reviewer capacity, or approvals are too fast to be real;
- a kill-switch drill fails, or the register entry passes its review date.

Exceptions to these rules are recorded with the [exception record](templates/exception-record.md) and expire within 90 days. Agent incidents are reviewed with the [agent incident postmortem](templates/agent-incident-postmortem.md).

## Related standards

[6. US compliance crosswalk](06-us-compliance-crosswalk.md) maps every guardrail and role to NIST publications and US regulatory expectations. Outside the US, ISO/IEC 42001 provides a certifiable AI management system, and the [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/) is a useful threat list for the runtime and identity layers.
