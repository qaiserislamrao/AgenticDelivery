---
title: "Exception record"
parent: "Templates"
nav_order: 6
---
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright 2026 Composable Systems -->

# Exception record

Use when a workflow must temporarily run without a required guardrail, or above its allowed level. Every exception has an owner, compensating controls and an expiry date. Exceptions past expiry are reported as governance debt (see [metrics](../07-metrics.md)).

Exceptions cannot cover anything on the never-delegated list in the [guardrail catalogue](../03-guardrail-catalogue.md).

---

**Exception ID:**
**Workflow ID and name:**
**Requested by:** workflow owner
**Date raised:**

## What is being excepted

The guardrail ID or level requirement that will not be met, and exactly how the workflow will differ from the standard.

## Why

The business reason, and why the guardrail cannot be met now.

## Risk

What could go wrong, how likely it is, and the worst realistic impact.

## Compensating controls

What will be done instead to limit the risk, for example a narrower scope, extra human review, more frequent sampling or a reduced blast radius.

## Plan to close

The work that will make the exception unnecessary, with owner and date.

## Decision

| | |
|---|---|
| Decision | Approved / approved with conditions / declined |
| Approved by | Governance forum reference; risk acceptance by the executive sponsor where the risk exceeds appetite |
| Expiry date | No more than 90 days from approval |
| Review on expiry | Close, renew once with justification, or escalate |
