---
title: "Running an assessment"
nav_order: 4
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# Running an assessment

This is the method for assessing an organisation, platform or team against the framework. A first assessment typically takes two to four weeks of elapsed time. Later reassessments, every 60 to 90 days, are shorter because evidence is already organised.

## Outputs

- The **evidenced stage** and the **earned autonomy ceiling** for the scope.
- **Control lag**, if any, with the workflows affected.
- A completed **guardrail verification checklist** and **autonomy register**.
- An **assessment report** with the top gaps and a plan for the next 90 days.

## Roles

| Role | Responsibility |
|---|---|
| **Sponsor** | Commissions the assessment, agrees the scope and receives the report. |
| **Lead assessor** | Runs the method and makes the final call on levels. Should not belong to the teams being assessed; for claims of L4 or above, use internal audit or an external assessor. |
| **Evidence owners** | One per dimension, usually from engineering, platform, security, risk and finance. Supply evidence and arrange tests and drills. |
| **Team representatives** | Describe how work is actually done, and rate their own practice before evidence review. |
| **Risk and compliance observer** | Confirms which obligations apply and that the register captures them. |

## Steps

### 1. Prepare (week 1)

- Agree the **scope**: the whole organisation, a platform, a business unit or a pilot. Scoring rule 7 in [Assessment dimensions](02-assessment-dimensions.md) allows a ceiling per scope.
- Inventory every **agent workflow** in scope, with its owner and the autonomy level it runs at today. Include tools used without approval if you find them.
- If the scope has many teams, **sample** teams so that every criticality tier and every agent platform in use is covered.
- Send the [evidence request](templates/evidence-request.md) with a due date.

### 2. Self-rating (week 1)

Teams rate each of the twelve dimensions themselves, using the level descriptions. Record these as **claimed levels**. The gap between claimed and evidenced levels is itself a useful finding.

### 3. Evidence review (weeks 2 to 3)

For each dimension, the assessor checks the evidence against the claimed level and applies the evidence rules below. A level without acceptable evidence counts one lower.

### 4. Guardrail verification (weeks 2 to 3)

Work through the [guardrail verification checklist](templates/guardrail-verification.md) for every level up to the one being claimed, using the verification method each guardrail requires:

| Method | Applies to | Example |
|---|---|---|
| **Test** | Prevent guardrails | Have an agent in a sandbox attempt a denied command, an unapproved package install and a merge of its own pull request. Record that each was blocked. |
| **Sample** | Detect guardrails | Pull ten recent agent sessions and trace one from prompt to merged commit to release, checking labels, logs and approvals. |
| **Drill** | Correct guardrails | Trigger the kill switch in a rehearsal and time how long it takes to stop agents and revoke credentials. |
| **Inspect** | Accountability and policy | Read the autonomy register, vendor contracts and training records, and confirm they are current and owned. |

### 5. Calibration workshop (week 3)

One session with evidence owners and team representatives to agree final levels. Disputes are settled by evidence: **the lower level stands until evidence for the higher one is produced.**

### 6. Task autonomy gate (week 3)

Run the [task autonomy gate](04-task-autonomy-gate.md) for each workflow in the inventory, record the result with the [task gate record](templates/task-gate-record.md), and update the [autonomy register](templates/autonomy-register.md). Any workflow above its allowed level is control lag: cap it, or record a time-limited [exception](templates/exception-record.md) approved by the governance forum.

### 7. Report and plan (week 4)

Write the [assessment report](templates/assessment-report.md). Pick the three to five gaps that most limit the earned ceiling, usually the lowest control dimension and the missing guardrails for the next level, and plan them for the next 90 days using the [roadmap](08-roadmap.md).

### 8. Follow up

Reassess every 60 to 90 days, and also after any agent-caused incident, a change of agent platform or model provider, or a demotion trigger firing.

## Evidence rules

1. **Inspectable by someone else.** Evidence must be something a person other than the assessor can open and check. A verbal description is not evidence.
2. **From real systems.** Use production or production-like systems, not demonstrations or slides.
3. **Current.** Operational evidence must be less than 90 days old. Drills must have run within the last quarter.
4. **Policy is not enforcement.** A written policy is evidence only for policy guardrails. For any Prevent, Detect or Correct guardrail, you need a test, a sample or a drill.
5. **Independent verification.** The person who verifies a guardrail must not be its owner. Claims of L3 or above need a verifier outside the team; claims of L4 or above need independent assurance (guardrail gov6).
6. **Recorded.** Each piece of evidence gets a location, an owner and a date in the checklist, so the next assessment can reuse it.

## Common findings

- Agents running on developers' personal credentials, which caps the identity dimension at L1 whatever else is in place.
- Guardrails written into prompts or instruction files and counted as controls.
- No split between agent-authored and human-authored changes, so the metrics cannot be computed.
- A kill switch that exists on paper but has never been drilled.
- Review load rising quietly while approval times fall, a sign of rubber-stamping.

## Using the assessment tool

The [assessment tool](https://qaiserislamrao.github.io/AgenticDelivery/tool/) applies the same scoring rules. Enter the calibrated levels, tick evidence and guardrails only once verified, and use **Copy summary** to paste the result into the report. The tool keeps answers in the assessor's browser only.
