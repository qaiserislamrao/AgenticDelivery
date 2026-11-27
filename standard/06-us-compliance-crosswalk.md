---
title: "6. NIST and US compliance crosswalk"
parent: "The standard"
nav_order: 6
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# 6. NIST and US compliance crosswalk

*Status as of November 2026.* Each guardrail in [3. Guardrail catalogue](03-guardrail-catalogue.md) carries its own references. This document shows coverage by framework, the gaps closed in version 3, and what a crosswalk of this kind cannot settle. Several key NIST documents are still drafts: revisit this crosswalk when they are finalised.

Coverage key: **Covered** · **Covered after v3** (closed by guardrails added in version 3) · **Partly** · **Scope flag only** (outside this framework).

| Framework | Status | What it expects for agent-driven delivery | Where it lands here | Coverage |
|---|---|---|---|---|
| **SSDF, NIST SP 800-218 v1.1** | Final. v1.2 draft (SP 800-218r1) published Dec 2025 | Secure development practices in four groups: prepare the organisation (PO), protect software (PS), produce well-secured software (PW), respond to vulnerabilities (RV). The 1.2 draft adds continuous improvement (PO.6) and robust, reliable updates with staged rollout and rollback. | All four groups map to guardrails (table below). Staged rollout and rollback: ops2, ops3, ops9. | Covered |
| **NIST SP 800-218A**, SSDF profile for generative AI | Final, Jul 2024 | Written mainly for model producers. Tasks that apply to teams using models and agents: verify acquired models and components, monitor development environments for risky AI activity (PO.5.3), log model inputs and outputs (RV.1.1), validate inputs and outputs (PW.5.1), test and red-team AI (PW.8.1). Training-data tasks apply if you fine-tune. | cod6, run8, ops8, dat3, ops9, run7, dat6 | Covered after v3 |
| **NCCoE DevSecOps**, SP 1800-44 and its [SSDF mapping](https://pages.nist.gov/nccoe-devsecops/example-implementation-1-2/mapping-ssdf.html) | Preliminary drafts, released in parts | Maps SSDF practices to reference-model phases (plan, develop, build, test, release, deploy, operate) and to components such as SAST, artifact signing, SBOM and isolated environments. The mapping does not yet address AI. NCCoE has said its agent identity work will be demonstrated inside this project. | Roadmap phases and guardrail layers follow the same lifecycle. The identity layer anticipates the agent identity use case. | Covered |
| **NIST SP 800-53 Rev 5**, Release 5.2.0 | Final, Aug 2025 | Control catalogue. Release 5.2.0 added controls on software updates, logging syntax, root cause analysis and design for cyber resiliency. | Control IDs on each guardrail. Structured logging: ops8. Root cause: ops4. | Covered |
| **COSAiS**, SP 800-53 control overlays for AI | In development. Single-agent and multi-agent overlays not yet published | Will tailor 800-53 controls for generative AI, predictive AI, single-agent and multi-agent systems. | Replace the 800-53 references here with the agent overlays once published. | Partly (pending NIST) |
| **NIST SP 800-204D**, supply chain in CI/CD | Final, Feb 2024 | Secure builds, provenance, attestations, SBOMs, protected pipelines. | cod2, cod3, cod5, idn3, run1 | Covered |
| **NIST CSF 2.0** and the **Cyber AI Profile** (NIST IR 8596) | CSF final. Cyber AI Profile preliminary draft, Dec 2025 | Organisation-level outcomes (Govern, Identify, Protect, Detect, Respond, Recover) applied to securing AI, defending with AI and countering AI-enabled attacks. | CSF categories on each guardrail. Governance maps to GV. | Covered |
| **NIST AI RMF 1.0** and **Generative AI Profile** (AI 600-1) | Final, voluntary | Govern, map, measure and manage AI risk. AI 600-1 names 12 generative AI risks with suggested actions. | Govern: [5](05-governance.md). Map: [4](04-task-autonomy-gate.md) and gov8. Measure: [7](07-metrics.md). Manage: demotion triggers and incident runbook. Of the 12 risks, information security, confabulation, data privacy, IP, human-AI configuration and value chain integration are covered. Risks in content your products generate are outside an SDLC framework. | Partly, by design |
| **Adversarial ML taxonomy**, NIST AI 100-2e2025 and SP 2400-102e2026 | 2025 edition final. 2026 draft open for comment until 18 Dec 2026 | Shared vocabulary for attacks. The 2026 draft gives agentic systems their own attack index, including agent hijacking, indirect prompt injection, memory poisoning and malicious tools. | Use as the test catalogue for ops9 and run7. Defences: dat3, dat5, cod6, run2. | Covered |
| **NIST AI Agent Standards Initiative** and NCCoE agent identity project | In development. Concept paper Feb 2026 | Identifying, authenticating and authorising agents, including delegation from people to agents without privilege escalation. | idn1 to idn6 | Covered in principle |
| **CISA, NSA and partners**, *Careful Adoption of Agentic AI Services* | Published May 2026 | Five risk categories with controls: agent identity, least privilege, human approval for high-impact actions, independent monitoring, isolation, phased rollout from low-risk tasks. | Mapping table below. | Covered after v3 |
| **OMB M-26-05** | Issued Jan 2026 | Rescinds M-22-18 and M-23-16. The secure software attestation form becomes optional; agencies set their own risk-based terms, which may include SBOMs. | If you sell to US agencies, expect contract-specific requests. cod5 and gov7 produce the evidence. | Covered |
| **OMB M-25-21 and M-25-22** | In force for federal agencies | For high-impact AI: pre-deployment testing, impact assessment, ongoing monitoring, human oversight, operator training. Acquisition terms for AI. | ops9, gov8, ops6, run4, gov9, gov7. Applies directly only when you build or run AI for an agency. | Covered after v3 |
| **Bank model risk**: Federal Reserve SR 26-2 / OCC Bulletin 2026-13 | Issued Apr 2026, replacing SR 11-7 | Generative and agentic AI are explicitly out of scope. The agencies plan a request for information on AI. | Banks cannot route agent governance through model risk management. Documents 3 and 5 fill that gap until regulators act. | Covered |
| **NYDFS Part 500** and AI industry letters | Regulation in force. Letters Oct 2024 and May 2026 | No new rules, but AI risk must appear in risk assessments, third-party controls and incident response. | gov8, gov7, dat1, ops4 | Covered after v3 |
| **SOX IT general controls** | In force for US-listed companies | Change management, separation of duties and access control over financially relevant systems, regardless of who or what wrote the change. | idn3, ops1, ops8, gov3 | Covered |
| **FedRAMP and CMMC** | In force where applicable | Authorisation boundaries for federal cloud services; NIST SP 800-171 controls for defence contract data. | Not a guardrail set. Record in the autonomy register whether an agent or AI tool touches federal data or controlled unclassified information, since that brings it into scope. | Scope flag only |

## SSDF practice groups

| Group | Guardrails |
|---|---|
| **PO** Prepare the organisation | gov1 to gov9, run1, run2, run8. 800-218A PO.5.3 is run8. Draft PO.6 (continuous improvement) is the 60 to 90 day reassessment. |
| **PS** Protect the software | idn1, idn3, dat2, dat4, dat6, cod5, ops2, ops3. 800-218A PS.1.3 (model weights) applies only if you host your own models. |
| **PW** Produce well-secured software | cod1 to cod6, dat3, ops9, run7 |
| **RV** Respond to vulnerabilities | ops4, ops5, ops6, ops8 |

## CISA agentic risk categories

| Risk | Guardrails |
|---|---|
| **Privilege**: more access than the task needs | idn1, idn2, idn6, run4 |
| **Design and configuration**: untested third-party parts, poor segmentation | run1, cod6, gov7, ops9 |
| **Behaviour**: prompt injection, jailbreaks, poisoning | dat3, dat5, run4, run6, run7, ops9 |
| **Structural**: wide, interconnected tool access | run2, run3, run5, idn5, ops7 |
| **Accountability**: cannot tell why an action happened | gov3, gov5, idn4, run8, ops5, ops8 |

The guidance also asks for monitoring that cross-checks what an agent reports against system logs. ops8 and run8 provide the two sources to compare.

## Gaps closed in version 3

- **AI component supply chain** (cod6): models, adapters, MCP servers and skills were not covered by package checks.
- **Development environment monitoring** (run8): rated High in 800-218A.
- **Input, tool call and output logging from L2** (ops8): full traces were previously required only at L4.
- **Agent configuration changes treated as releases** (ops9).
- **Agent lifecycle and decommissioning** (idn6).
- **Delegation chains between agents** (idn5).
- **Vendor contract terms** (gov7).
- **Impact assessment and approver training** (gov8, gov9).
- **Fine-tuning and retrieval data integrity** (dat6), conditional on use.
- **Regulatory notification deadlines** in the incident runbook (ops4).

## What this crosswalk cannot settle

- It is not a certification. Coverage means a guardrail addresses the expectation; an assessor still tests whether it works.
- SSDF 1.2, the Cyber AI Profile, the COSAiS agent overlays, SP 2400-102e2026 and the agent identity guidance are drafts or unpublished. Recheck when they are final.
- Which regulations apply depends on your sector, customers and where you operate. Confirm with counsel.
- Risks in what your products generate for end users (bias, harmful content, misinformation) need a product-level AI RMF assessment, separate from this SDLC framework.
- Non-US requirements are not mapped here.

## Sources

- [NCCoE DevSecOps SSDF mapping](https://pages.nist.gov/nccoe-devsecops/example-implementation-1-2/mapping-ssdf.html)
- [NIST SP 800-218 Rev 1 (SSDF 1.2) initial public draft](https://csrc.nist.gov/pubs/sp/800/218/r1/ipd)
- [NIST SP 800-218A](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218A.pdf)
- [NIST SP 800-53 and Release 5.2.0](https://csrc.nist.gov/projects/risk-management)
- [COSAiS](https://csrc.nist.gov/projects/cosais)
- [NIST SP 800-204D](https://csrc.nist.gov/pubs/sp/800/204/d/final)
- [NIST Cyber AI Profile](https://www.nist.gov/node/1901136)
- [NIST SP 2400-102e2026 draft](https://csrc.nist.gov/News/2026/adversarial-machine-learning-taxonomy-2026-draft)
- [NCCoE software and AI agent identity concept paper](https://www.nist.gov/news-events/news/2026/02/new-concept-paper-identity-and-authority-software-agents)
- [OMB M-26-05](https://www.whitehouse.gov/wp-content/uploads/2026/01/M-26-05-Adopting-a-Risk-based-Approach-to-Software-and-Hardware-Security.pdf)
- [OCC Bulletin 2026-13](https://www.occ.gov/news-issuances/bulletins/2026/bulletin-2026-13.html)
