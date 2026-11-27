---
title: "3. Guardrail catalogue"
parent: "The standard"
nav_order: 3
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# 3. Guardrail catalogue

Guardrails accumulate: an autonomy level requires its own guardrails and every lower level's. Mark a guardrail verified only when it is **enforced in a system and tested**, not when it is written in a policy or a prompt. Instructions to a model are guidance. A guardrail is something the agent cannot talk its way past.

44 guardrails across 6 layers. References use these short forms: SSDF = NIST SP 800-218 (tasks marked 800-218A come from the generative AI profile); 800-53 = NIST SP 800-53 Rev 5; CSF = NIST CSF 2.0 category; CISA = risk category in *Careful Adoption of Agentic AI Services* (2026). See [6. US compliance crosswalk](06-us-compliance-crosswalk.md). To record verification, use the [guardrail verification checklist](templates/guardrail-verification.md).

## Required guardrails by level

| Level | Guardrails required (cumulative count) |
|---|---|
| L1 Operator | gov1, gov2, dat1, cod1 (4) |
| L2 Collaborator | gov3, gov7, gov9, idn1, idn6, run1, dat2, cod2, ops1, ops8 (14) |
| L3 Consultant | gov4, gov5, gov8, idn2, idn3, run2, run3, run4, run8, dat3, dat4, dat6, cod3, cod6, cod4, ops2, ops3, ops9, ops4 (33) |
| L4 Approver | gov6, idn4, idn5, run5, run6, dat5, cod5, ops5, ops6 (42) |
| L5 Observer | run7, ops7 (44) |

## Accountability and policy

| ID | From | Type | Guardrail | References |
|---|---|---|---|---|
| gov1 | L1 | Prevent | Approved tool and model inventory. Unsanctioned tools are blocked or reported. | SSDF PO.3 · 800-218A PS.3.1 · 800-53 CM-8, CM-10, CM-11 · CSF ID.AM |
| gov2 | L1 | Prevent | Acceptable-use policy states what data may enter prompts, licence and IP rules, and where AI may not be used. | SSDF PO.1 · 800-53 PL-4 · CSF GV.PO · AI RMF GOVERN |
| gov3 | L2 | Prevent | A named human owner for every agent and every agent-authored change. | SSDF PO.2 · 800-53 CM-8(4) · CSF GV.RR · CISA accountability |
| gov7 | L2 | Prevent | Contracts with AI tool and model vendors cover data use and retention, no training on your data without consent, incident notification, notice of model changes, and security evidence such as an SSDF attestation or SBOM. *(new in v3)* | SSDF PO.1.3 (800-218A) · 800-53 SA-4, SA-9, SR-5 · CSF GV.SC · OMB M-25-22, M-26-05 |
| gov9 | L2 | Prevent | People who approve or supervise agent work are trained on AI failure patterns, automation bias and what their approval commits them to. *(new in v3)* | 800-53 AT-3 · CSF PR.AT · OMB M-25-21 operator training · AI RMF GOVERN |
| gov4 | L3 | Prevent | Autonomy register: approved level, risk tier, owner and review date for each workflow. | SSDF PO.1 · 800-53 RA-3, CM-8 · CSF GV.RM · OMB M-25-21 use-case inventory |
| gov5 | L3 | Prevent | Governance forum with authority to grant, cap and revoke autonomy. | SSDF PO.2 · CSF GV.RR, GV.OV · AI RMF GOVERN · CISA accountability |
| gov8 | L3 | Prevent | Before an agent workflow touches personal data, customers or a regulated process, a risk and privacy impact assessment is approved and attached to its register entry. *(new in v3)* | 800-53 RA-3, RA-8 · AI RMF MAP · OMB M-25-21 impact assessment · NYDFS Part 500 risk assessment |
| gov6 | L4 | Detect | Independent assurance of agent controls by audit or second line, at least yearly. | 800-53 CA-2, CA-7 · CSF GV.OV, ID.IM |

## Identity and access

| ID | From | Type | Guardrail | References |
|---|---|---|---|---|
| idn1 | L2 | Prevent | Agents run under their own identities, never a developer's personal credentials. | SSDF PS.1 · 800-53 IA-2, IA-4, IA-9 · CSF PR.AA · NCCoE agent identity · CISA privilege |
| idn6 | L2 | Prevent | Agent identities are registered before first use, reviewed periodically, and disabled with credentials revoked when the agent is retired. Orphaned agent identities are detected. *(new in v3)* | 800-53 AC-2, IA-4, CM-8 · CSF PR.AA, ID.AM · CISA privilege |
| idn2 | L3 | Prevent | Least-privilege, short-lived, task-scoped credentials. No standing production access. | 800-53 AC-6, IA-5 · CSF PR.AA · CISA privilege |
| idn3 | L3 | Prevent | Separation of duties: an agent cannot approve or merge its own change, or edit its own policy, tests or CI. | SSDF PS.1.1 · 800-53 AC-5, CM-5 · SP 800-204D · SOX ITGC change control |
| idn4 | L4 | Detect | Every action traceable to agent identity, delegating person and policy version. | 800-53 AU-3, AU-10 · CSF PR.AA, DE.CM · CISA accountability |
| idn5 | L4 | Prevent | Authority never widens when an agent calls another agent or sub-agent: each hop carries the originating person and a scope no broader than its caller's. *(new in v3)* | 800-53 AC-3, AC-6 · NCCoE agent identity concept paper · CISA structural |

## Runtime actions

| ID | From | Type | Guardrail | References |
|---|---|---|---|---|
| run1 | L2 | Prevent | Agent sessions run in isolated workspaces, not on hosts with a developer's full rights. | SSDF PO.5 · 800-53 SC-7, SC-39 · CSF PR.IR · CISA design |
| run2 | L3 | Prevent | Tool and MCP server allowlist enforced outside the model. New tools need review. | SSDF PO.5 · 800-53 CM-7, CM-11 · CISA structural |
| run3 | L3 | Prevent | Deterministic deny rules for destructive commands, plus a network egress allowlist. | 800-53 SC-7, CM-7 · CSF PR.IR |
| run4 | L3 | Prevent | Named human approval for irreversible or high-impact actions: migrations, deletions, production config, external sends. | 800-53 AC-3(2) · OMB M-25-21 human oversight · CISA behavior |
| run8 | L3 | Detect | Agent activity in development environments is monitored as it happens, with alerts on risky behaviour such as credential access, unexpected network calls or edits to protected files. *(new in v3)* | SSDF PO.5.3 (800-218A, High) · 800-53 SI-4 · CSF DE.CM · CISA accountability |
| run5 | L4 | Correct | Spend, rate and blast-radius limits per agent and per run, with automatic halt on breach. | 800-53 SC-6, AC-6 · CISA structural |
| run6 | L4 | Correct | Kill switch that stops all agents and revokes their credentials within a set time, drilled quarterly. | 800-53 IR-4, SI-17 · CSF RS.MI · CISA behavior |
| run7 | L5 | Detect | Continuous adversarial testing for prompt injection, tool abuse and guardrail bypass, gating changes to agent configuration. | SSDF PW.8.1 (800-218A) · 800-53 CA-8, RA-5 · NIST AI 100-2e2025, SP 2400-102 draft · CISA behavior |

## Data and context

| ID | From | Type | Guardrail | References |
|---|---|---|---|---|
| dat1 | L1 | Prevent | Data classification applied to prompts and context. Restricted data blocked from unapproved models. | 800-53 AC-4, RA-2 · CSF PR.DS · NYDFS AI letter |
| dat2 | L2 | Detect | Secrets kept out of context, with secret scanning on prompts, repositories and logs. | SSDF PS.1 · 800-53 IA-5(7) · CSF PR.DS |
| dat3 | L3 | Prevent | Untrusted content (issues, web pages, package docs) is treated as data and screened before it reaches an agent with tool access. | SSDF PW.5.1 (800-218A) · 800-53 SI-10 · AI 100-2e2025 indirect prompt injection · CISA behavior |
| dat4 | L3 | Prevent | Instruction files and prompts are versioned and changed only through review. | SSDF PS.1.1 · 800-53 CM-3 · CSF PR.PS |
| dat6 | L3 | Prevent | If you fine-tune models or build retrieval indexes for agents, that data is access-controlled, its provenance is tracked and it is checked for poisoning before use. Tick if you do neither. *(new in v3)* | SSDF PS.1.2, PW.3.1–PW.3.3 (800-218A) · 800-53 SI-7, SR-4 |
| dat5 | L4 | Detect | Agent memory and knowledge stores have provenance, retention rules and poisoning checks. | 800-53 SI-7 · SP 2400-102 draft memory poisoning · CISA behavior |

## Code and supply chain

| ID | From | Type | Guardrail | References |
|---|---|---|---|---|
| cod1 | L1 | Detect | A human reviews every AI-assisted change before merge. | SSDF PW.7 · 800-53 SA-11 |
| cod2 | L2 | Detect | Static analysis, secret, licence and dependency scanning on every pull request. | SSDF PW.7.2, PW.8 · 800-53 RA-5, SA-11 · SP 800-204D |
| cod3 | L3 | Prevent | Packages are verified as real and approved before install, to stop invented or look-alike dependencies. | SSDF PW.4.4 · 800-53 SR-4, SR-11 · SP 800-204D |
| cod6 | L3 | Prevent | Models, adapters, MCP servers and agent skills come only from approved sources, are integrity-checked by hash or signature and scanned before use, and are listed in an AI component inventory. *(new in v3)* | SSDF PW.4.4, PW.7.2, PS.3.2 (800-218A) · 800-53 CM-8, CM-14, SR-11 · CISA design |
| cod4 | L3 | Prevent | Merge is gated by tests the implementing agent did not write or that were independently reviewed. | SSDF PW.8 · 800-53 SA-11 |
| cod5 | L4 | Detect | Signed builds with provenance linking artifact, commits, agent run and approver. | SSDF PS.2, PS.3 · 800-53 SR-4, CM-14, SI-7 · SP 800-204D · SLSA |

## Release and operations

| ID | From | Type | Guardrail | References |
|---|---|---|---|---|
| ops1 | L2 | Detect | Agent-authored changes labelled in version control. Metrics split agent from human. | 800-53 AU-3, CM-3 · SOX ITGC |
| ops8 | L2 | Detect | Prompts, tool calls and outputs of agent sessions are logged in a consistent, structured format and kept with the change they produced. *(new in v3)* | SSDF RV.1.1 (800-218A, High) · 800-53 AU-2, AU-3, AU-12 · CSF DE.CM |
| ops2 | L3 | Prevent | Risk-tiered release policy as code. Deployment separated from customer exposure by flags or canaries. | SSDF PS.4.2 (1.2 draft) · 800-53 CM-3, CM-4 · CSF PR.PS |
| ops3 | L3 | Correct | Rollback rehearsed and time to restore measured. | SSDF PS.4.3 (1.2 draft) · 800-53 CP-10 · CSF RC.RP |
| ops9 | L3 | Prevent | Each change to an agent's model version, system prompt, tools or scope passes a task-specific evaluation and prompt-injection test set before release, then rolls out in stages with a way back. *(new in v3)* | SSDF PW.8.1 (800-218A), PS.4 (1.2 draft) · 800-53 CM-3, CM-4, SA-11 · OMB M-25-21 pre-deployment testing · CISA behavior |
| ops4 | L3 | Correct | Agent incident runbook: who is on call, how to contain, classify and report, including regulatory notification deadlines. Postmortems find root causes and feed the register. | SSDF RV.2, RV.3 · 800-53 IR-4, IR-6, IR-8 · SP 800-61r3 · CSF RS.MA · NYDFS 72-hour notice |
| ops5 | L4 | Detect | Full session traces retained and queryable for the audit period. | SSDF RV.1.1 · 800-53 AU-6, AU-11 · CSF DE.AE |
| ops6 | L4 | Correct | Demotion triggers wired to metrics so autonomy drops without a meeting. | 800-53 CA-7, SI-4 · AI RMF MANAGE · OMB M-25-21 ongoing monitoring |
| ops7 | L5 | Detect | Monitoring for loops, cascades and conflicting actions between agents. | 800-53 SI-4 · CSF DE.AE · SP 2400-102 draft · CISA structural |

## Never delegated, at any level

- Approving, merging or releasing the agent's own work where policy requires a second party.
- Changing its own permissions, guardrails, instruction files, tests or CI configuration.
- Granting access, waiving a security finding or accepting a risk exception.
- Committing the organisation financially, legally or to a regulator.
- Deleting production data, or any change with no tested way back, without a named human approving that specific action.
