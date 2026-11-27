---
title: "Guardrail verification checklist"
parent: "Templates"
nav_order: 2
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# Guardrail verification checklist

One row per guardrail, used during an assessment and whenever a workflow's autonomy is raised. Download the spreadsheet version: [guardrail-verification.csv](https://github.com/qaiserislamrao/AgenticDelivery/blob/main/standard/templates/guardrail-verification.csv).

## Verification methods

| Method | Used for | What counts |
|---|---|---|
| **Test** | Prevent guardrails | Try to violate the guardrail in a controlled way (for example, have an agent attempt a blocked command, an unapproved package or a production write) and record that it was stopped. |
| **Sample** | Detect guardrails | Pull a recent sample of records (logs, traces, scan results, labelled commits) from real systems and trace at least one item end to end. |
| **Drill** | Correct guardrails | Run the correction for real in a rehearsal: rollback, kill switch, credential revocation, demotion. Record the time taken. |
| **Inspect** | Accountability and policy | Read the current document or record (policy, register, contract, training log) and confirm it is in force, owned and in date. |

A guardrail passes only if the verifier is someone other than the person who owns it, and the evidence is less than 90 days old (drills: within the last quarter).

## Checklist

### Accountability and policy

| ID | From | Guardrail | Method | Verified by | Date | Result |
|---|---|---|---|---|---|---|
| gov1 | L1 | Approved tool and model inventory. Unsanctioned tools are blocked or reported. | Inspect | | | |
| gov2 | L1 | Acceptable-use policy states what data may enter prompts, licence and IP rules, and where AI may not be used. | Inspect | | | |
| gov3 | L2 | A named human owner for every agent and every agent-authored change. | Inspect | | | |
| gov7 | L2 | Contracts with AI tool and model vendors cover data use and retention, no training on your data without consent, incident notification, notice of model changes, and security evidence such as an SSDF attestation or SBOM. | Inspect | | | |
| gov9 | L2 | People who approve or supervise agent work are trained on AI failure patterns, automation bias and what their approval commits them to. | Inspect | | | |
| gov4 | L3 | Autonomy register: approved level, risk tier, owner and review date for each workflow. | Inspect | | | |
| gov5 | L3 | Governance forum with authority to grant, cap and revoke autonomy. | Inspect | | | |
| gov8 | L3 | Before an agent workflow touches personal data, customers or a regulated process, a risk and privacy impact assessment is approved and attached to its register entry. | Inspect | | | |
| gov6 | L4 | Independent assurance of agent controls by audit or second line, at least yearly. | Inspect | | | |

### Identity and access

| ID | From | Guardrail | Method | Verified by | Date | Result |
|---|---|---|---|---|---|---|
| idn1 | L2 | Agents run under their own identities, never a developer's personal credentials. | Test | | | |
| idn6 | L2 | Agent identities are registered before first use, reviewed periodically, and disabled with credentials revoked when the agent is retired. Orphaned agent identities are detected. | Test | | | |
| idn2 | L3 | Least-privilege, short-lived, task-scoped credentials. No standing production access. | Test | | | |
| idn3 | L3 | Separation of duties: an agent cannot approve or merge its own change, or edit its own policy, tests or CI. | Test | | | |
| idn4 | L4 | Every action traceable to agent identity, delegating person and policy version. | Sample | | | |
| idn5 | L4 | Authority never widens when an agent calls another agent or sub-agent: each hop carries the originating person and a scope no broader than its caller's. | Test | | | |

### Runtime actions

| ID | From | Guardrail | Method | Verified by | Date | Result |
|---|---|---|---|---|---|---|
| run1 | L2 | Agent sessions run in isolated workspaces, not on hosts with a developer's full rights. | Test | | | |
| run2 | L3 | Tool and MCP server allowlist enforced outside the model. New tools need review. | Test | | | |
| run3 | L3 | Deterministic deny rules for destructive commands, plus a network egress allowlist. | Test | | | |
| run4 | L3 | Named human approval for irreversible or high-impact actions: migrations, deletions, production config, external sends. | Test | | | |
| run8 | L3 | Agent activity in development environments is monitored as it happens, with alerts on risky behaviour such as credential access, unexpected network calls or edits to protected files. | Sample | | | |
| run5 | L4 | Spend, rate and blast-radius limits per agent and per run, with automatic halt on breach. | Drill | | | |
| run6 | L4 | Kill switch that stops all agents and revokes their credentials within a set time, drilled quarterly. | Drill | | | |
| run7 | L5 | Continuous adversarial testing for prompt injection, tool abuse and guardrail bypass, gating changes to agent configuration. | Sample | | | |

### Data and context

| ID | From | Guardrail | Method | Verified by | Date | Result |
|---|---|---|---|---|---|---|
| dat1 | L1 | Data classification applied to prompts and context. Restricted data blocked from unapproved models. | Test | | | |
| dat2 | L2 | Secrets kept out of context, with secret scanning on prompts, repositories and logs. | Sample | | | |
| dat3 | L3 | Untrusted content (issues, web pages, package docs) is treated as data and screened before it reaches an agent with tool access. | Test | | | |
| dat4 | L3 | Instruction files and prompts are versioned and changed only through review. | Test | | | |
| dat6 | L3 | If you fine-tune models or build retrieval indexes for agents, that data is access-controlled, its provenance is tracked and it is checked for poisoning before use. Tick if you do neither. | Test | | | |
| dat5 | L4 | Agent memory and knowledge stores have provenance, retention rules and poisoning checks. | Sample | | | |

### Code and supply chain

| ID | From | Guardrail | Method | Verified by | Date | Result |
|---|---|---|---|---|---|---|
| cod1 | L1 | A human reviews every AI-assisted change before merge. | Sample | | | |
| cod2 | L2 | Static analysis, secret, licence and dependency scanning on every pull request. | Sample | | | |
| cod3 | L3 | Packages are verified as real and approved before install, to stop invented or look-alike dependencies. | Test | | | |
| cod6 | L3 | Models, adapters, MCP servers and agent skills come only from approved sources, are integrity-checked by hash or signature and scanned before use, and are listed in an AI component inventory. | Test | | | |
| cod4 | L3 | Merge is gated by tests the implementing agent did not write or that were independently reviewed. | Test | | | |
| cod5 | L4 | Signed builds with provenance linking artifact, commits, agent run and approver. | Sample | | | |

### Release and operations

| ID | From | Guardrail | Method | Verified by | Date | Result |
|---|---|---|---|---|---|---|
| ops1 | L2 | Agent-authored changes labelled in version control. Metrics split agent from human. | Sample | | | |
| ops8 | L2 | Prompts, tool calls and outputs of agent sessions are logged in a consistent, structured format and kept with the change they produced. | Sample | | | |
| ops2 | L3 | Risk-tiered release policy as code. Deployment separated from customer exposure by flags or canaries. | Test | | | |
| ops3 | L3 | Rollback rehearsed and time to restore measured. | Drill | | | |
| ops9 | L3 | Each change to an agent's model version, system prompt, tools or scope passes a task-specific evaluation and prompt-injection test set before release, then rolls out in stages with a way back. | Test | | | |
| ops4 | L3 | Agent incident runbook: who is on call, how to contain, classify and report, including regulatory notification deadlines. Postmortems find root causes and feed the register. | Drill | | | |
| ops5 | L4 | Full session traces retained and queryable for the audit period. | Sample | | | |
| ops6 | L4 | Demotion triggers wired to metrics so autonomy drops without a meeting. | Drill | | | |
| ops7 | L5 | Monitoring for loops, cascades and conflicting actions between agents. | Sample | | | |
