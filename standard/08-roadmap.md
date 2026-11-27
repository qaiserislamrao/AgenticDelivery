---
title: "8. Transition roadmap"
parent: "The standard"
nav_order: 8
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# 8. Transition roadmap

From traditional delivery, in order. Durations are indicative for a mid-sized engineering organisation. **The exit evidence, not the calendar, decides when to move on.**

## Phase 0: Baseline

*Weeks 1 to 4.* **Know where you start.**

- Inventory tools, models and shadow use
- Run this assessment with evidence
- Record baseline lead time, change failure rate, restore time
- Name the sponsor and an owner
- Fix gaps in delivery foundations first: agents amplify a weak pipeline

- **Exit evidence:** Evidence pack and baseline metrics signed off.
- **Not yet:** Granting any agent autonomy above L1.

## Phase 1: Contain and standardise

*To Stage 2 · months 2 to 3.* **Make AI use visible and sanctioned.**

- Enterprise tools, acceptable-use policy, data classification
- Training on tools, policy and AI failure patterns
- Label agent-authored changes; scanners on every pull request
- Agents off personal credentials, into isolated workspaces

- **Exit evidence:** All L1 and L2 guardrails verified.
- **Not yet:** Multi-step agents with write access outside a branch.

## Phase 2: Enforce and verify

*To Stage 3 · months 3 to 9.* **Move rules out of prompts into systems, and protect reviewers.**

- Agent identities, allowlists, deny rules, approval steps
- Deterministic gates before human review; change size limits
- Governance forum and autonomy register
- Pilot one or two low-risk workflows at L3
- Agent incident runbook and first drill

- **Exit evidence:** L3 guardrails verified on the pilot. Review load and change failure ratio within target for eight weeks.
- **Not yet:** Scaling beyond the pilot, or L3 on Tier 1 systems.

## Phase 3: Platform and scale

*To Stage 4 · months 9 to 18.* **One governed path from spec to deploy.**

- Shared agent platform with uniform policy
- Signed provenance and queryable traces
- Kill-switch drills; automatic demotion triggers
- Risk-tiered release policy as code
- Role redesign; independent assurance

- **Exit evidence:** L4 guardrails verified and an independent review completed.
- **Not yet:** Management by exception on Tier 1 systems without executive risk acceptance.

## Phase 4: Optimise selectively

*Stage 5 · by workload.* **Remove approvals only where reversibility is proven.**

- Choose workload classes that are low-risk and quickly reversible
- Continuous adversarial testing
- Monitoring across agents
- Continuous attestation for audit

- **Exit evidence:** Evidence stays current; any lapse returns the workload to Stage 4.
- **Not yet:** Treating Stage 5 as an organisation-wide target.
