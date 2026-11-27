---
title: "9. Lifecycle phase guidance"
parent: "The standard"
nav_order: 9
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# 9. Lifecycle phase guidance

This document turns the autonomy levels into practice for each phase of software delivery. The phases follow the reference model used by the NIST NCCoE DevSecOps project: plan, develop, build, test, release, deploy and operate.

For each phase it sets out what an agent may do at each level, where the human checkpoint sits, the guardrails that matter most, the typical risks, and the evidence an assessor should look for.

Two rules apply throughout:

- A workflow's level comes from the [task autonomy gate](04-task-autonomy-gate.md) and never exceeds the [earned ceiling](02-assessment-dimensions.md). The tables below describe what each level **permits**, not what every team should aim for.
- One workflow can span several phases. It runs at the **lowest** level allowed in any phase it touches, unless the workflow is split with a human checkpoint between phases.

## Summary

| Phase | L1 Operator | L2 Collaborator | L3 Consultant | L4 Approver | L5 Observer |
|---|---|---|---|---|---|
| **Plan and design** | Suggests on request | Drafts specs for review | Decomposes epics, proposes designs | Maintains backlog and specs | Keeps low-risk specs in sync |
| **Develop** | Inline suggestions | Implements bounded tasks on a branch | Ticket to pull request | Merges low-risk changes under policy | Handles defined change classes end to end |
| **Build** | Explains failures | Proposes pipeline fixes | Triages failures, opens fix PRs | Maintains dependencies and build config | Continuous attested rebuilds |
| **Test and verify** | Suggests test cases | Writes tests for review | Generates and runs suites; independent gating tests | Risk-tiered evidence replaces review for low risk | Continuous evaluation and adversarial gates |
| **Release** | Explains release steps | Drafts notes and change records | Assembles release candidate | Releases low-risk tiers under policy | Continuous delivery for reversible work |
| **Deploy** | Explains runbooks | Prepares deployment changes | Deploys to non-production | Deploys to production behind canaries | Runs progressive rollout end to end |
| **Operate and respond** | Summarises alerts on request | Drafts timelines and remediations | Runs diagnostics and pre-approved read-only steps | Executes pre-approved remediations | Self-heals defined failure classes |

---

## Plan and design

Turning needs into requirements, designs, acceptance criteria and threat models.

| Level | What the agent may do | Human checkpoint |
|---|---|---|
| L1 | Summarise inputs and suggest options when asked. | Humans write and own all requirements and designs. |
| L2 | Draft user stories, acceptance criteria, architecture decision records and threat-model starters from tickets and notes. | A human reviews and edits each draft before it enters the backlog. |
| L3 | Break epics into stories with acceptance tests, propose designs and check them against architecture standards. | Backlog acceptance and design approval. |
| L4 | Keep the backlog and specifications current from incidents, feedback and delivery data. | Exceptions only: new services, data flows that cross a classification boundary, deviations from architecture standards. |
| L5 | Keep specifications for low-risk internal tooling and documentation in sync with the code. | Humans own product direction and set policy. Rarely appropriate beyond Tier 3. |

- **Never delegated:** approving designs for Tier 1 or regulated systems, accepting risk, changing data classification.
- **Key guardrails:** dat1 (data classification), dat3 (untrusted content in tickets and documents), dat4 (versioned instruction files), gov8 (impact assessment).
- **Typical risks:** requirements that look complete but encode a wrong assumption; prompt injection through ticket text; designs that quietly widen data access.
- **Evidence:** specification template in use, acceptance tests linked to stories, design review records showing human approval.

## Develop

Writing and changing code, configuration and infrastructure as code.

| Level | What the agent may do | Human checkpoint |
|---|---|---|
| L1 | Inline completion and chat suggestions. | The developer writes, reviews and commits everything. |
| L2 | Implement bounded tasks on a branch in an isolated workspace. | A developer reviews every diff before merge. |
| L3 | Take a ticket to a pull request across several files, run tests and iterate. No write access outside its branch. | Pull request review. |
| L4 | Merge low-risk changes that pass every gate under the release policy. | Focused human review of high-risk tiers and exceptions. |
| L5 | Handle defined change classes end to end, such as dependency bumps, lint fixes and documentation, with monitoring. | Humans monitor and sample. |

- **Never delegated:** editing its own tests, CI configuration, guardrails or permissions; approving its own pull request.
- **Key guardrails:** idn1, idn3 (own identity, separation of duties), run1 to run4 (isolation, allowlists, deny rules, approvals), dat2 (secrets), cod1 and cod4 (review and independent tests), ops1 and ops8 (labelling and logging).
- **Typical risks:** invented or look-alike dependencies; tests weakened to make a change pass; secrets copied into context; changes too large to review properly.
- **Evidence:** branch protection settings, labelled agent commits, a sampled session log tied to its pull request, review load and change failure data.

## Build

Compiling, packaging, dependency resolution and the CI pipeline itself.

| Level | What the agent may do | Human checkpoint |
|---|---|---|
| L1 | Explain build failures when asked. | Humans own the pipeline. |
| L2 | Propose pipeline and build fixes as pull requests. | Human approval of each change. |
| L3 | Triage build failures, re-run known flaky steps, open fix pull requests. Cannot change pipeline configuration, signing or protected branches. | Review of every fix. |
| L4 | Maintain dependency updates and build configuration within policy. Builds are signed with provenance. | Approval of pipeline policy changes. |
| L5 | Rebuild and patch low-risk components continuously with attested builds. | Monitoring and periodic sampling. |

- **Never delegated:** changing signing keys, build policy, or the checks that gate its own work.
- **Key guardrails:** cod2, cod3, cod5, cod6 (scanning, package verification, provenance, AI component integrity), idn3.
- **Typical risks:** dependency confusion and invented packages; pipeline changes that disable a check; unsigned or untraceable artifacts.
- **Evidence:** scanner coverage, a provenance attestation for a recent release, the AI component inventory, pipeline change history showing approvals.

## Test and verify

Creating and running tests, evaluations and security checks.

| Level | What the agent may do | Human checkpoint |
|---|---|---|
| L1 | Suggest test cases and edge cases. | Humans write and run tests. |
| L2 | Write tests for its own or others' code. | Tests are reviewed separately from the implementation. |
| L3 | Generate and run test suites. Tests that gate merge must be independent of the implementing agent. Cannot skip, delete or loosen failing tests. | Review of new gating tests and any change to existing ones. |
| L4 | Risk-tiered: for low-risk changes, passing evidence replaces line-by-line review. Agent configuration changes pass evaluation and prompt-injection tests before release. | Humans focus review on high-risk changes and test-suite changes. |
| L5 | Continuous evaluation, mutation and adversarial testing gate every change to agents and code. | Humans set test policy and review results. |

- **Never delegated:** deciding that a failing test may be ignored, or changing coverage and quality thresholds.
- **Key guardrails:** cod4 (independent tests), ops9 (agent configuration changes tested before release), run7 (continuous adversarial testing).
- **Typical risks:** tests that mirror the implementation's mistake; coverage numbers without meaningful assertions; evaluation sets that leak into prompts.
- **Evidence:** test ownership records, gate pass rates, mutation or adversarial test results, the evaluation set used for the last model or prompt change.

## Release

Deciding what goes out, recording the change and approving it.

| Level | What the agent may do | Human checkpoint |
|---|---|---|
| L1 | Explain release steps. | Humans prepare and approve releases. |
| L2 | Draft release notes and change records. | Human release approval. |
| L3 | Assemble the release candidate, change record and evidence pack under a release policy written as code. | Release approver signs off. |
| L4 | Release low-risk tiers automatically under policy, with change-control evidence generated for audit. | Human approval for Tier 1 releases and exceptions. |
| L5 | Continuous delivery for reversible, low-risk workloads. | Monitoring and policy. |

- **Never delegated:** approving its own release where separation of duties is required, for example under SOX change control.
- **Key guardrails:** ops2 (risk-tiered release policy), idn3 (separation of duties), cod5 (provenance), gov4 (register entry for the workflow).
- **Typical risks:** releases that bundle unreviewed changes; change records that describe intent rather than what shipped.
- **Evidence:** release policy code, a recent change record linked to commits and approvals, separation-of-duties report.

## Deploy

Moving a release into environments, including production.

| Level | What the agent may do | Human checkpoint |
|---|---|---|
| L1 | Explain runbooks and deployment steps. | Humans deploy. |
| L2 | Prepare deployment plans and infrastructure changes. | A human executes or approves each deployment. |
| L3 | Deploy to non-production environments. Production deploys need named approval. | Production approval. |
| L4 | Deploy to production behind feature flags or canaries, with automatic rollback on SLO breach. | Named approval for irreversible actions: data migrations, deletions, production configuration. |
| L5 | Run progressive rollout end to end for reversible workloads. | Monitoring and kill switch. |

- **Never delegated:** irreversible production actions without a named approver for that specific action.
- **Key guardrails:** run4 (approval for irreversible actions), ops2 and ops3 (canaries, rehearsed rollback), run5 and run6 (limits and kill switch), idn2 (short-lived, task-scoped credentials).
- **Typical risks:** a migration that cannot be rolled back; standing production credentials; rollbacks that were never tested.
- **Evidence:** deployment logs with approver identity, the last rollback drill and its time to restore, credential lifetime settings.

## Operate and respond

Running services, handling alerts and incidents, and learning from them.

| Level | What the agent may do | Human checkpoint |
|---|---|---|
| L1 | Summarise alerts and logs on request. | Humans run operations. |
| L2 | Draft incident timelines, likely causes and suggested remediations. | A human executes every action. |
| L3 | Run read-only diagnostics and pre-approved runbook steps that change nothing. | Any change needs approval. |
| L4 | Execute pre-approved remediations such as restart, scale or rollback. A human incident commander stays in charge. | Anything outside the runbook. |
| L5 | Self-heal defined failure classes, with monitoring across agents for loops and conflicts. | Humans set policy and review. |

- **Never delegated:** closing incidents, regulatory or customer notifications, and changes to the monitoring that watches agents.
- **Key guardrails:** ops4 (incident runbook with notification deadlines), ops5 and ops8 (traces and logs), ops6 (demotion triggers), ops7 (cross-agent monitoring), run6 (kill switch).
- **Typical risks:** an agent remediation that masks the real fault; loops between agents; actions that cannot be attributed afterwards.
- **Evidence:** the last agent-related postmortem, a sampled remediation traced to its runbook and approver, kill-switch drill results.
