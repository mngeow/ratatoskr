---
title: 'A2A is deferred: it does not fit what the sessions need today'
status: Deferred
date: '2026-11-08'
summary: DEFERRED ADR RECORD · A2A (ADR-0006)
---

# A2A is deferred: it does not fit what the sessions need today

DEFERRED ADR RECORD · A2A (ADR-0006)

# A2A is deferred: it does not fit what the sessions need today

A short record of why the A2A implementation is set aside for now, what was built before the decision, what is kept, and what would make it worth reopening. **This is a deferral for fit, not a finding that A2A cannot carry messages.**

Status
:   **Deferred 2026-11-08** at the user's request, as relayed by the operator USER. A deferral, not a rejection and not a supersession; it can be reopened by the user.

Reason
:   **Fit.** A2A's task semantics do not match the main current need (direct conversational peer messaging between managed Claude and Codex sessions). It is not a claim that A2A cannot carry messages.

Concerns
:   [ADR-0006](../../0006-a2a-routing-and-identity/index.html) (the deferred proposal). Affects [ADR-0008](../../0008-openrig-operator-integration/index.html) and [ADR-0009](../../0009-agent-discovery-tool/index.html), revised so neither depends on A2A.

Preserved
:   Branch `feat/a2a-participants` at `29cccad`, local and on origin. Not merged, not deleted.

Tests
:   **Nothing was run** ([GR-3](../../../architecture/ground-rules.md)). Everything on the branch is untested, and no A2A conformance is claimed.

**Labels.** USER the user's decision. CODE read in source. PROPOSAL the architect's reading. UNVERIFIED nobody has checked it.

## 1. The decision

**A2A is not being implemented for now.** The user asked to abandon it for the time being, with documentation changes only. USER

**Why, in one sentence.** A2A can carry direct messages as well as tracked tasks, but the current integration models a Claude or Codex conversation as a long-lived *task* with an id, states and follow-up calls, while what managed sessions mostly need today is plain peer messaging, which `ratatoskr_send` already does through MCP, hooks and the terminal bridge. PROPOSAL

**What this is not.** It is not a finding that A2A is unsuitable, unsafe or unable to carry messages, and not a judgement on the team's code. It is a decision about fit with present requirements.

## 2. Why it does not fit now

| The need | What serves it today | What A2A adds or changes |
| --- | --- | --- |
| A session sends a conversational message to a peer and gets a reply later | ratatoskr_send , the MCP server, hooks and harness delivery through the daemon's terminal bridge CODE | A2A has a direct Message form that could carry this. The branch did not use it for chat; every exchange became a task with a lifecycle. |
| Track a unit of delegated work to a result, across organisations or vendors | Nothing specific; a human reads two terminals | This is where A2A tasks fit well: ids, states, polled retrieval, a result artifact. It is not the primary need today. |
| Reach the managed Claude or Codex | The daemon's own bridge: MCP, hooks and a terminal paste | A2A does not replace it. Every A2A message to a managed session still ends in that bridge, so A2A would be an added layer on top of it. |

- **Task semantics for every chat.** Treating each conversation as a task adds states (submitted, working, input required, completed), a rule that a stop is not completion, an answer-on-the-same-task path and a cancel rule. That cost buys little if the sessions only need to talk.
- **No local simplification.** The local MCP, hook and terminal bridge stays required for managed sessions either way.
- **Where A2A may still suit.** Delegating bounded work, and interoperating with other A2A systems or an external orchestrator. Those are later and unrequested. PROPOSAL

## 3. What changes in the other records

| Record | Disposition now | What was done on this page's date |
| --- | --- | --- |
| ADR-0006 A2A routing and identity | Deferred | Reduced to a short disposition page at the same address, so links keep working. The full proposal moved, unchanged, to the preserved proposal . No coherent active decision remained once A2A was removed, so the record is deferred, not edited into something else. |
| ADR-0007 Adapter integration contract (new) | Proposed; wire direction chosen by the user (a separate HTTP+JSON participant API), the rest open | Written after the deferral: a language-neutral participant contract for outside harnesses and orchestrators. It does not assume A2A, and says A2A could at most appear later as one adapter. |
| ADR-0008 OpenRig operator integration | Proposed, blocked | Revised so it names no A2A requirement. The goal (only the main operator on the network, through a bridge) and the boundary (OpenRig keeps its lifecycle and queues) stand. The contract between the gateway and the bridge is still open (the user later chose a direction, a separate HTTP+JSON participant API, in ADR-0007): it needs a gateway interface for external participants that does not exist, and this page does not choose one. |
| ADR-0009 Agent discovery tool | Proposed, independent | Revised to say it never needed A2A: it joins data the gateway already serves and sends with the existing tool. The earlier sequence (A2A first) no longer applies. |
| ADR-0005 Host cards | Unchanged | One pointer added. A host card is still public metadata in the shape of an A2A card; it is not an A2A service and implies no task support. |

**One thing cannot be represented consistently.** The README and the design index called the host card "A2A-style" and listed ADR-0006 as the next step. The README already said the card is metadata and not an A2A service; the README and the design index now also mark ADR-0006 deferred. If the user would rather not keep the A2A card shape at all, that is a change to ADR-0005, not made here. OPEN

## 4. What is preserved

- **The implementation.** Branch `feat/a2a-participants` at `29cccad` (local and `origin`). It holds the A2A server on the official `a2a-go/v2` v2.8.0 handler with an own SQLite task store, migration 0003, participant commands, the MCP task tools, outbound bearer authentication, `ListTasks` with the spec's `totalSize`, and a reference adapter. CODE **Never run**, and not on `main`.
- **The contract.** `docs/implementation/a2a-participants-contract.md` exists on that branch only. Read it without switching branches: `git show feat/a2a-participants:docs/implementation/a2a-participants-contract.md`. The scenario 6 guide is on the branch too (`docs/testing/scenario-6-a2a-participants/`).
- **The proposal text.** [The preserved proposal](../0006-a2a-proposal/index.html), moved out of ADR-0006 unchanged. [ADR-0006](../../0006-a2a-routing-and-identity/index.html) itself is now a short disposition page.

## 5. Findings from the first runs

The user began testing scenario 6 before the decision. These are the results reported to the architect, and what was found. They are written down so a later start is not lost.

| Finding | What is known | State |
| --- | --- | --- |
| VM-B did not show ratatoskr_task_report | Static source review: a daemon-managed Codex always lists the three task tools, even with no gateway link CODE . The likeliest cause was an older daemon still running on VM-B (an old binary, or a new one copied without restarting the daemon), or Codex not started through rtk attach . Evidence asked of the user (build string, how Codex was started, /mcp output) was not received . | UNVERIFIED and unresolved |
| -32004 "execution already in progress" on a same-task reply | The submit-and-return executor never ended the SDK execution, so its per-task lock stayed held. Fixed on the branch by replacing the SDK's SendMessage with the gateway's own ( internal/a2a/send.go ). Contract 14.2: a SendMessage without returnImmediately returns the task at once instead of blocking, a documented deviation from the spec. | Fix written and committed on the branch; never run |
| Task tools not pre-approved | Only ratatoskr_send was pre-approved in the Codex and Claude launch settings, so the first use of a task tool would prompt. The branch commit adds the three names. | On the branch only; never run . main still pre-approves only ratatoskr_send |

## 6. When to reopen it

- Delegated, tracked work is wanted between sessions or with an outside orchestrator, and plain messaging is no longer enough.
- Interoperability with other A2A systems is a stated requirement, not an assumption.
- Then start from the branch and the contract, and settle first the engineering unknowns it left open: the SDK's real result shapes, dispatch and wake against a live stream, the polling mirror against a real service, the MCP tool closures, migration 0003 on a real database, and the VM-B tool question above. Reopening is the user's decision; this page does not authorise any of it.

## 7. What is not claimed

- No A2A conformance, and no claim that the branch works. It was compile-checked and vetted only.
- No claim about the user's own test results beyond the reports quoted above.
- This page has not been opened in a browser.

## Sources

- The user's request as relayed by the operator and the lead on 2026-11-08, and the lead's brief for this change.
- [The preserved proposal](../0006-a2a-proposal/index.html); [ADR-0006](../../0006-a2a-routing-and-identity/index.html); [Deferred ADRs](../../index.html); the branch contract (see section 4).
