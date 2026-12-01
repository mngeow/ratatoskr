---
title: 'A2A routing and identity: deferred'
date: '2026-11-08'
summary: ARCHITECTURE DECISION RECORD 0006 · DEFERRED
---

# A2A routing and identity: deferred

ARCHITECTURE DECISION RECORD 0006 · DEFERRED

# A2A routing and identity: deferred

This record has no active decision. A2A implementation is deferred, **because it does not fit the current requirements**, and the proposal that used to be on this page now lives in the Deferred ADRs section. The number and this address are kept so existing links still work.

Disposition
:   **Deferred 2026-11-08** at the user's request, as relayed by the operator USER. Not accepted, not rejected, not superseded. It is not a requirement, and no active record depends on it.

Why
:   Fit. A2A's task semantics do not match the main current need, direct conversational peer messaging. This is not a claim that A2A cannot carry messages.

Where the rest is
:   [**The deferral record**](../deferred/0006-a2a-deferral/index.html) (reasons, what was built, findings, when to reopen) and [the preserved proposal](../deferred/0006-a2a-proposal/index.html) (the former text of this page). Index: [Deferred ADRs](../index.html).

Tests
:   **Nothing was run** ([GR-3](../../architecture/ground-rules.md)).

## What is left here

- **Nothing to build.** No A2A endpoint, task store, participant enrolment or task tool is planned. The sessions keep messaging through `ratatoskr_send`, MCP, hooks and the daemon's terminal bridge.
- **Records that touched it.** [ADR-0008](../0008-openrig-operator-integration/index.html) and [ADR-0009](../0009-agent-discovery-tool/index.html) were revised so neither prescribes or assumes A2A; [ADR-0005](../0005-host-agent-cards-and-graph/index.html) host cards are unchanged metadata.
- **Preserved, not active.** The proposal text, and the never-run implementation on the branch `feat/a2a-participants` at `29cccad` (not on `main`).
- **Reopening** is the user's decision. See the [conditions in the record](../deferred/0006-a2a-deferral/index.html#revisit).
