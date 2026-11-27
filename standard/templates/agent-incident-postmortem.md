---
title: "Agent incident postmortem"
parent: "Templates"
nav_order: 7
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# Agent incident postmortem

For any incident or near miss in which an agent's action contributed. Blameless in tone: the question is which control failed or was missing, not who made the mistake. The outcome feeds the autonomy register (guardrail ops4) and may fire a demotion trigger.

---

**Incident ID:**
**Date and duration:**
**Severity:**
**Workflow ID, agent, model and version:**
**Autonomy level at the time:**
**Incident commander:**
**Author:**

## Summary

What happened and what the impact was, in three or four sentences.

## Timeline

Times in a single time zone, from the triggering event to full recovery. Mark which steps were taken by an agent and which by a person.

## Attribution

- Could every agent action be traced to the agent identity, the delegating person and the policy version? (guardrail idn4)
- Which session logs or traces were used? (guardrails ops5, ops8)
- Were any actions taken that the logs do not explain?

## What the agent did and why

The instructions, context and inputs the agent had. Note any untrusted content it read, such as an issue, a web page or a package description, and whether it carried injected instructions.

## Controls

| Guardrail | Expected to | What happened |
|---|---|---|
| | Prevent / detect / correct | Worked, failed, bypassed or missing |

## Detection and response

How the incident was noticed, how long the agent kept acting after it started, and whether the kill switch or a rollback was used and how long it took.

## Regulatory and customer notification

Which notifications were required, their deadlines, and when they were made. Not delegated to an agent.

## Root causes

The underlying causes, not only the triggering event. Consider missing guardrails, guardrails that existed only as guidance, scope that was wider than needed, and review that did not happen in practice.

## Decisions

- **Autonomy change:** keep, lower or pause the workflow, and for how long.
- **Register update:** reference.
- **Does this change the earned ceiling for the scope?** Yes or no, and why.

## Actions

| Action | Guardrail or dimension | Owner | Due |
|---|---|---|---|
