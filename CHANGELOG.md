---
title: "Changelog"
nav_order: 7
---
# Changelog

## v3.1, November 2026: full documentation

- Added the framework guide (purpose, principles, how the parts fit, reading paths by role), lifecycle phase guidance for seven delivery phases at each autonomy level, the assessment method, and a glossary and FAQ.
- Added seven templates: autonomy register, guardrail verification checklist, evidence request, assessment report, task gate record, exception record and agent incident postmortem.
- Clarified that the earned ceiling can be computed for a defined scope such as a pilot (scoring rule 7), resolving the conflict between the roadmap's L3 pilots and the organisation-wide ceiling.
- Published the documentation as a searchable site, linked from the assessment tool.

## v3.0, November 2026: NIST and US compliance review

- Added ten guardrails (44 in total): AI component supply chain (cod6), development environment monitoring (run8), structured logging of prompts, tool calls and outputs from L2 (ops8), agent configuration changes treated as releases (ops9), agent lifecycle and decommissioning (idn6), delegation chains between agents (idn5), vendor contract terms (gov7), impact assessment (gov8), approver training (gov9), and fine-tuning and retrieval data integrity (dat6).
- Every guardrail now lists its references: NIST SSDF and SP 800-218A tasks, SP 800-53 controls, CSF 2.0 categories, CISA risk categories and relevant OMB and regulator expectations.
- Added the NIST and US compliance crosswalk, covering 17 frameworks with status as of November 2026.
- Incident runbook guardrail (ops4) now includes regulatory notification deadlines and root cause analysis.

## v2.0, November 2026: structural redesign

- Scoring is gated rather than averaged: the lowest control dimension caps the stage and autonomy.
- Autonomy is no longer scored as maturity. It is an output capped by controls; running above the cap is reported as control lag.
- Twelve dimensions, including new ones for delivery foundations, verification, agent identity, data and IP, governance and accountability, and value management.
- Evidence is required: an unevidenced level counts one lower.
- Guardrails keyed to autonomy levels across six layers, a never-delegate list, a per-workflow autonomy gate, a governance operating model with automatic demotion triggers, and exit gates for every stage.
- Metrics replaced: review load ratio, change failure ratio and net value per task, each paired with a speed measure.
- Unsourced benchmarks and figures from models that did not fit a five-stage SDLC model were removed.

## v1.0

- Initial seven-phase framework and interactive maturity assessment.
