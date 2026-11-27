---
title: "2. Assessment dimensions"
parent: "The standard"
nav_order: 2
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# 2. Assessment dimensions

Twelve dimensions, each scored from L1 to L5. Pick the level that describes most teams today. A level counts only if the listed evidence exists and someone other than the assessor could inspect it; **a level without evidence counts one lower**. How to run the assessment is described in [Running an assessment](10-assessment-method.md).

Six dimensions are **controls**. The lowest control sets the assessed autonomy ceiling. The other six may trail the controls by one level before they hold the stage back.

## Scoring rules

1. Evidenced level = selected level, minus one if evidence is missing (minimum L1).
2. Stage = the lower of (lowest control dimension) and (lowest other dimension + 1).
3. Assessed ceiling = lowest control dimension.
4. Audited ceiling = highest autonomy level whose guardrails in [3. Guardrail catalogue](03-guardrail-catalogue.md) are all verified.
5. **Earned ceiling = the lower of assessed and audited.**
6. Control lag = highest autonomy any agent workflow runs at, minus the earned ceiling. Any positive value means autonomy must be capped or controls raised.
7. **Scope.** The ceiling can be computed for a defined scope, such as the whole organisation, one platform, one team or one pilot, using only the controls and guardrails that apply within it. A workflow may run up to the ceiling of the narrowest scope that contains it, and only with the governance forum's approval.

Reassess every 60 to 90 days, and after any agent-caused incident.

## Engineering capability

### Delivery foundations

| Level | Description |
|---|---|
| L1 | Manual builds and releases. Tests are sparse or flaky. Rollback is improvised. |
| L2 | CI on every change, a trusted core test suite, scripted deploys. |
| L3 | Trunk-based flow, automated deploys, infrastructure as code, rehearsed rollback. |
| L4 | Progressive delivery with flags and canaries, and automatic rollback on SLO breach. |
| L5 | Reliability targets and fitness functions tune the pipeline continuously. |

**Evidence to inspect:** Pipeline configuration, test flakiness report, record of the last rollback drill.

### Specification and context

| Level | Description |
|---|---|
| L1 | Requirements live in tickets and heads. Prompts are improvised. |
| L2 | Shared instruction files and prompt templates in each repository. |
| L3 | Machine-checkable specs with acceptance tests. Instruction files versioned and reviewed. |
| L4 | Curated organisational context (decisions, service catalogue, code index) served to agents with provenance. |
| L5 | Context is refreshed from delivery and incident outcomes, with staleness and poisoning checks. |

**Evidence to inspect:** Spec template, change history of instruction files, inventory of context sources.

### Agent platform and orchestration

| Level | Description |
|---|---|
| L1 | Personal assistants in an IDE or chat window. |
| L2 | Sanctioned enterprise tools with central configuration. |
| L3 | Agents triggered by events (issue, pull request, alert) across several lifecycle phases with defined handoffs. |
| L4 | A shared agent platform applies workspaces, model routing and policy uniformly from spec to deploy. |
| L5 | The platform reallocates work and models on measured outcome, cost and risk. |

**Evidence to inspect:** Tool and model inventory, platform architecture, list of agent-run workflows.

### Verification and quality

| Level | Description |
|---|---|
| L1 | Human review is the only check on AI-assisted code. |
| L2 | Automated tests and scanners gate every pull request. Reviewers are trained on AI failure patterns. |
| L3 | Agent changes pass deterministic gates before a human sees them. Change size is limited. Tests are independent of the implementing agent. |
| L4 | Review is risk-tiered: low-risk changes merge on evidence, high-risk changes get focused human review. |
| L5 | Verification capacity is planned like production capacity. Evaluations regress every agent or model change. |

**Evidence to inspect:** Branch protection rules, gate pass rates, agent versus human change failure data.

## Controls (set the autonomy ceiling)

### Agent identity and access

| Level | Description |
|---|---|
| L1 | Agents act with the developer's own credentials and permissions. |
| L2 | Agents are inventoried. Access is limited by repository and environment. |
| L3 | Each agent has its own identity with least-privilege, short-lived credentials and cannot approve its own work. |
| L4 | Credentials are issued per task, just in time. Every action is attributable to agent, delegating person and policy. |
| L5 | Access is verified continuously and revoked automatically on anomaly. |

**Evidence to inspect:** Agent identity inventory, credential lifetimes, one sampled action traced to its delegator.

### Runtime action guardrails

| Level | Description |
|---|---|
| L1 | None. Agents can run any command the user can. |
| L2 | Guidance in prompts and instruction files. Sessions are logged. |
| L3 | Enforcement outside the model: sandboxed workspaces, tool allowlists, deny rules, approval for irreversible actions. |
| L4 | Budget and blast-radius limits, egress control, and a kill switch that is drilled. |
| L5 | Continuous adversarial testing shows agents cannot bypass or edit their guardrails. |

**Evidence to inspect:** Policy-as-code repository, blocked-action log, kill-switch drill result.

### Code and supply-chain guardrails

| Level | Description |
|---|---|
| L1 | Peer review only. |
| L2 | Static analysis, secret, licence and dependency scanning on every pull request. |
| L3 | Dependencies, models and agent tools verified before install. Agents cannot alter tests or CI to pass. Agent-authored changes are labelled. |
| L4 | Signed builds with provenance from artifact back to agent run and approver. |
| L5 | Continuous attestation, with evidence exported automatically for audit. |

**Evidence to inspect:** Scanner coverage report, provenance attestation for a recent release.

### Data and IP protection

| Level | Description |
|---|---|
| L1 | No rules on what may be pasted into AI tools. |
| L2 | Acceptable-use policy and data classification. Approved models per data class. |
| L3 | Technical blocks on restricted data and secrets in context. Untrusted content is screened for injected instructions. |
| L4 | Memory and knowledge stores have provenance, retention and access control. Generated code is checked for licence and IP issues. |
| L5 | Data controls are tested continuously, including exfiltration through agent tools. |

**Evidence to inspect:** Acceptable-use policy, gateway or DLP logs, matrix of approved models per data class.

### Observability and incident response

| Level | Description |
|---|---|
| L1 | No visibility into AI usage. |
| L2 | Usage telemetry only. Incidents are handled ad hoc. |
| L3 | Outcome dashboards separate agent from human work. An agent incident runbook names who is on call. |
| L4 | Full, queryable session traces. Demotion triggers fire automatically. Postmortems update the autonomy register. |
| L5 | Anomaly detection across agents catches loops and cascades before impact. |

**Evidence to inspect:** Dashboard, one retrieved session trace, the last agent incident postmortem.

### Governance and accountability

| Level | Description |
|---|---|
| L1 | Nobody owns AI use in engineering. |
| L2 | Policy published. An executive sponsor and a named owner per tool. |
| L3 | A governance forum grants autonomy per workflow. The autonomy register records owner, risk tier and review date. |
| L4 | Leadership sets risk appetite. Exceptions expire. Controls get independent assurance. |
| L5 | Decisions run on live evidence. Controls are mapped to external standards and audited. |

**Evidence to inspect:** Forum charter, autonomy register, minutes of the last autonomy decision, audit report.

## Organisation

### People and operating model

| Level | Description |
|---|---|
| L1 | Individuals teach themselves. Roles are unchanged. |
| L2 | Training on approved tools and policy. Champions in each team. |
| L3 | Roles are redefined: who specifies, who supervises, who verifies. Review skills are trained and reviewer load is watched. |
| L4 | Career paths, incentives and team design reflect supervising agents. People still practise critical tasks so skills do not decay. |
| L5 | Teams redesign their own human and agent split from evidence. |

**Evidence to inspect:** Training records, role descriptions, reviewer workload data.

### Value and cost management

| Level | Description |
|---|---|
| L1 | Spend is invisible and benefits are anecdotes. |
| L2 | Licences and usage tracked centrally. Baseline delivery metrics recorded. |
| L3 | Cost per workflow tracked. Value measured as outcomes, each with a stability counterpart. |
| L4 | Budgets and model routing by cost, latency and risk. Investments that do not pay back are stopped. |
| L5 | The portfolio is rebalanced continuously on measured net value. |

**Evidence to inspect:** Cost report by workflow, before and after outcome metrics.
