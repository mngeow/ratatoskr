---
title: 'A2A for Ratatoskr: where a message goes, who is really asking, and who may
  take part (deferred)'
status: Deferred
date: '2026-11-08'
summary: DEFERRED PROPOSAL · formerly the body of ADR-0006
---

# A2A for Ratatoskr: where a message goes, who is really asking, and who may take part (deferred)

DEFERRED PROPOSAL · formerly the body of ADR-0006

# A2A for Ratatoskr: where a message goes, who is really asking, and who may take part (deferred)

**Reduced first delivery, 2026-11-08.** The user accepted a smaller first phase: standard A2A message exchange with a clarification and a result, on one proven round trip, with the foundations (exact destination, authentication, session replacement) kept. [Section 1a](#scope) is the scope and the technical compliance qualification. **Goal, clarified 2026-11-08:** Ratatoskr is a modular network that external orchestrators and services (OpenRig, an independent Pi, a custom service) can join, not only terminals Ratatoskr launches. A **participant** is an authenticated, addressable agent or service; a managed session is one kind. [Section 5a](#participants) covers that. OpenRig operator integration and the discovery tool are separate records: [ADR-0008](../../0008-openrig-operator-integration/index.html) and [ADR-0009](../../0009-agent-discovery-tool/index.html).

A deferred proposal (see the notice above), with animated diagrams, for replacing the custom message contract with the standard A2A protocol served by the gateway. The hard part is not the message format. It is two questions the current system answers by convention and A2A answers not at all: **which exact session is this for**, and **who is the sender, provably**. **This is a proposal only. No code was written, nothing was run, and the page has not been opened in a browser.** It is separate from [ADR-0005](../../0005-host-agent-cards-and-graph/index.html), which publishes host cards and is not an A2A implementation.

**DEFERRED 2026-11-08. This is the preserved A2A proposal, moved here from [ADR-0006](../../0006-a2a-routing-and-identity/index.html), which is now a short disposition page. Do not read this page as a requirement.** At the user's request A2A implementation is deferred, **because A2A does not fit the current requirements**, not because it cannot carry messages. The disposition of this record is **deferred**: it is not accepted, not rejected and not superseded. Nothing below is an active decision, and no other active record depends on it. Read [the deferral record](../0006-a2a-deferral/index.html) for the reasons, what was built, and what is preserved.

The proposal is kept unchanged below (only its relative links were adjusted for its new folder, and its references to the OpenRig and discovery records follow their new numbers, ADR-0008 and ADR-0009) as a historical proposal, so that a later decision can start from it. Its words such as "recommendation" and "the first delivery" describe the proposal as it stood, not current plans. The implementation exists only on the branch `feat/a2a-participants` at `29cccad`; it is not on `main`, and none of it was ever run.

Status
:   **DEFERRED 2026-11-08** at the user's request, for fit ([record](../0006-a2a-deferral/index.html)). Previously: proposed 2026-11-07; first delivery reduced 2026-11-08. Nothing here is authorised to be built. Nothing here is decided. PROPOSAL items are the architect's recommendations; OPEN items need you.

Scope
:   **As proposed (historical), phase 1 only:** send, clarify, result and task retrieval by polling between participants (managed sessions, plus the contract and one reference adapter for an externally managed service) through the gateway ([section 1a](#scope)). Outside clients, streaming and push are later; OpenRig integration (ADR-0008) and discovery (ADR-0009) are separate records. The Graph tab stays host-based. SSH entry, the Network tab, workers and remote dispatch are not touched.

Sources
:   Ratatoskr source at the working tree on `2f65bf0`, read. The A2A v1.0.0 specification page and `specification/a2a.proto` at the `v1.0.0` tag, read 2026-11-07 ([section 13](#sources)).

Tests
:   **Nothing was run** ([GR-3](../../../architecture/ground-rules.md)). The JSON on this page is schematic unless it says otherwise, and no wire example was checked against a reference implementation.

**Labels.**
USER the user's own requirement.
CODE read in Ratatoskr source, not seen running.
SPEC read in the A2A specification or proto.
PROPOSAL the architect's suggestion.
OPEN undecided. UNVERIFIED an assumption nobody has checked.

The diagrams have Play, Pause, Back, Next and Replay, and nothing moves until you press Play. If your system asks for reduced motion, Play steps through without animation and more slowly. With JavaScript off the diagrams are not drawn; the prose of each section says the same.

## 1. Short answer

**One example runs through the whole page.** Claude on the Mac asks Codex on Ubuntu to review a retry loop. Codex needs one clarification. Claude answers. Codex returns the review. That is today a message, a reply message, and a human reading two terminals. With A2A it is one task with a question, an answer and a result.

**Three things answer three different questions, and they must never be mixed up.** The **endpoint** says where the message is going. The **credential** says who is asking. The gateway's **policy** says whether that asker may use that route. The public **card** only describes an endpoint; it authorizes nothing. And A2A's `ROLE_USER` or `ROLE_AGENT` says which side of one exchange wrote a message, not who anyone is.

**Recommendation for destination.** The gateway serves one A2A endpoint per exact session, such as `https://gateway/a2a/agents/SESSION_ID` (illustrative), using the standard JSON-RPC binding. A friendly name like `codex@ubuntu` is looked up once, at send time. A conversation never moves to a replacement session. PROPOSAL

**Recommendation for identity.** Start with **host-delegated identity validated by the gateway**: the daemon names the acting session, the gateway checks it is the current session of the authenticated host, and the gateway, not the sender, writes the origin that the target sees. Outside clients get their own gateway-issued credentials. Add gateway-issued, memory-only **session credentials** later if you want a stolen pairing file to stop being enough to impersonate sessions. PROPOSAL

**What this costs.** Phase 1 is the smaller part of: an A2A server in the gateway, a task store and migrations, agent-facing tools for questions and results, an asynchronous wake path, a credential system, and adapters. [Section 1a](#scope) says exactly what is in it. [Section 9](#work) sizes the whole design. Nothing here must be built now.

## 1a. Reduced first delivery (user-accepted 2026-11-08)

The operator recommended shrinking the first A2A phase, and the user accepted that for this ADR (USER accepted; the exact list below is my wording of it, PROPOSAL). **No build is authorised.**

**The one acceptance story.** Claude on the Mac asks Codex on Ubuntu to review a retry loop, through the gateway. Codex asks one clarification (`INPUT_REQUIRED`). Claude answers, correlated to that task. Codex returns the result explicitly. Either side can read the status and result by polling. That round trip is the first delivery. Diagrams 2 to 5 show it; diagram 6 is a later phase.

### Phase 1: what is in

- **Standard A2A message exchange** in the standard JSON-RPC binding, from the A2A v1.0.0 proto: a direct reply where no task is needed, and a tracked task where one is.
- **Task, context and session kept distinct.** The task id is the unit of work, the context id groups related tasks, and neither is a Ratatoskr session id.
- **Participants, not only managed sessions.** A destination is a participant: a managed Ratatoskr session, or an externally managed service that enrols, registers and speaks A2A ([section 5a](#participants)). Phase 1 specifies that contract and one reference adapter; it builds no marketplace, no NAT tunnel, no federation and no SDK suite.
- **Exact destination binding.** One endpoint per exact session, and a session replacement is rejected, never followed ([section 5](#destination)). A configured list of destinations with plain name-to-endpoint resolution is enough; there is no discovery.
- **Essential authentication and ownership.** The gateway authenticates the caller, writes the origin the target sees, and checks that a caller may only read tasks it owns or is party to ([section 6](#identity)). These are foundations, not deferred.
- **Clarification and answer.** `INPUT_REQUIRED`, then a correlated answer on the same task.
- **Explicit completion and results.** `COMPLETED`, `FAILED` and `REJECTED` only from an explicit report or a system event. A turn ending is never completion.
- **Task retrieval by polling:** `GetTask`, and `ListTasks` scoped to the caller.
- **Kept as they are:** the harness MCP, hooks, PTY and readiness adapters and the internal delivery receipts stay separate from A2A task state. Fail immediately when the target is offline, no replay, and an uncertain dispatch is reported as uncertain.

### Deferred, and kept out of phase 1

| Item | Where it goes |
| --- | --- |
| Streaming ( SendStreamingMessage ), SubscribeToTask , push notifications | Not in phase 1. Declared off in the capabilities and answered with the standard errors (below). |
| Cancellation as a user workflow | Not a first workflow. The protocol obligations and the error handling are documented below instead of deleted. |
| External marketplace, federation across organisations, public-internet exposure; several protocol bindings; a Ratatoskr-run connector for services behind NAT | Later. The design leaves room for them; nothing builds them. |
| Standard A2A clients calling in (ingress) with their own credentials | Selected direction (2026-11-08), built after the participant contract; the same enrolment applies. Not the same role as a destination service ( section 5a ). |
| Workers and remote dispatch | Not in this ADR. |
| Other harness adapters (Pi, OpenCode) | After Claude and Codex work. |
| The Graph tab and host cards ( ADR-0005 ) | Unchanged and separate: host-level metadata, not a claim of A2A task support. |

### Compliance qualification (technical obligations, not user features)

Shrinking the product list does not shrink what a standard server owes. These rows are what the specification requires of an interoperable server; they are **not** product scope the user asked for. What I found in the specification (read 2026-11-08; the section numbers are the page's). This is a reading, not a conformance test: **no reference implementation or conformance suite was run, and the spec has no conformance section.**

| Obligation | What the spec says | Phase 1 consequence |
| --- | --- | --- |
| Operations | SPEC 3.1: the eleven operations are "the fundamental capabilities that all A2A implementations must support". The spec labels none of them optional, but 3.1.7, 3.1.11 and 3.5.1 gate streaming, SubscribeToTask , the push-notification operations and the extended card behind capability flags. | Serve SendMessage , GetTask , ListTasks and CancelTask , which have no capability gate. ListTasks is a compliance duty, not a wish: it "MUST return only tasks visible to the authenticated client and MUST use cursor-based pagination" (3.1.4). |
| Capabilities must not overclaim | SPEC 3.3.4: if streaming is false or absent, SendStreamingMessage and SubscribeToTask "MUST return UnsupportedOperationError"; if pushNotifications is false or absent, the push-config operations "MUST return PushNotificationNotSupportedError"; if extendedAgentCard is false or absent, GetExtendedAgentCard "MUST return UnsupportedOperationError". | Declare streaming, push and extended card false and return exactly those errors. Phase 1 therefore implements the refusals of seven operations, not their features. |
| Cancellation | SPEC 3.1.5: "the server will attempt to cancel the task, but success is not guaranteed", including where "cancellation might not be supported at its current stage". The stated errors are TaskNotCancelableError and TaskNotFoundError . The spec does not say a server may refuse the operation as a whole. | The operation exists. OPEN whether phase 1 always answers TaskNotCancelableError for a working task (simple and honest) or implements the honest "stays working until the worker confirms" behaviour of section 8 . I recommend the first, and I mark the choice as needing the user. |
| Version | SPEC 3.6.2: servers "MUST process requests using the semantics of the requested A2A-Version (matching Major.Minor)", and "MUST return a VersionNotSupportedError" otherwise; an empty value is read as 0.3. | Read the A2A-Version header, serve 1.0, refuse others with that error. Decide what an empty header means for a server that only speaks 1.0. |
| Authentication and authorization | SPEC 3.3.2: servers "MUST reject requests with invalid or missing authentication credentials" and "MUST return an authorization error when the authenticated client lacks required permissions", and "MUST NOT reveal the existence of resources the client is not authorized to access". No JSON-RPC code for unauthenticated is given. | A denied target looks the same as a missing one. Choose and document the unauthenticated JSON-RPC error, since the spec does not give one. |
| Errors | SPEC 3.3.2 names the A2A errors, and 5.4 requires them to be mapped to the binding. The numeric JSON-RPC codes (-32001 to -32009) came from a model-written summary of 5.4, not verbatim text. UNVERIFIED | Check the code table against the proto and the spec text before writing any server. |
| Immediate return | SPEC 3.1.1 says SendMessage "MUST return immediately" while 3.2.2 describes blocking and non-blocking modes (the spec disagrees with itself, section 12 ). | Decide the behaviour with the user before building; the page follows the proto. |

**The qualification in one sentence.** A server that claims A2A must implement four operations fully and refuse the other seven by the standard's own errors; it may not claim streaming, push or an extended card it does not have, and it must not invent a private subset while saying it is interoperable. If the user prefers not to carry those obligations, the honest alternative is to call the first delivery "A2A-shaped" and not claim interoperability, which is a different decision from this one.

### Related records

In the user's order, the A2A first delivery comes first. [ADR-0008](../../0008-openrig-operator-integration/index.html) (OpenRig operator integration) and [ADR-0009](../../0009-agent-discovery-tool/index.html) (agent discovery tool) depend on it and are separate proposals; nothing in this ADR builds or authorises either.

## 2. What exists today

The current contract is a small custom protocol. Every statement below was read in the source. CODE

| Piece | What it does | Where |
| --- | --- | --- |
| The agent's tool | One MCP tool, ratatoskr_send , with to , body and optional reply_to . There is no tool for a question, a status or a result. | internal/server/mcp.go:35 |
| Who the sender is | Each session has its own MCP bearer token. The token resolves to that session, and the tool takes the sender from that, never from the arguments: "the one thing this tool must never do is send as somebody else". | internal/server/server.go:249 and internal/server/mcp.go:90 |
| Daemon to gateway | A host bearer credential (the gateway keeps only its hash). The request body is {id, from, to, reply_to, body} with from a bare local name. | internal/protocol/wire.go:126 |
| What the gateway checks | It takes the host from the credential and looks the sender up as a current session of that host ; it builds name@host itself; it will not let one sender take over another's message id. | internal/gateway/send.go:66 , internal/gateway/send.go:94 |
| Results the sender sees | host_stored , session_gone , destination_unreachable , delivery_uncertain and others. "Host stored" means the host has it, not that it was delivered. | internal/protocol/connected.go:39 |
| Delivery into the model | The daemon pastes the text into the harness's terminal when it is free, and tracks queued, held, pasted, accepted. Hooks (SessionStart, UserPromptSubmit, Stop, PermissionRequest, PostToolUse) tell it what the harness is doing. | internal/protocol/protocol.go:30 |
| What is missing | No task, no lifecycle, no "I need input", no result object, no ownership of a conversation, no way for a non-Ratatoskr client to call it, and no policy about who may message whom. | not present |

**The trust today, stated plainly.** The host credential authenticates the *host*. The daemon on that host is trusted to name the right session, and the gateway checks only that the name is a current session of that host. Any process of the owner on that host that can read the host credential can send as any session there. CODE the network contract's same-user note. A2A does not change that by itself.

## 3. Four questions, four answers

| Question | What answers it | What does not answer it |
| --- | --- | --- |
| Where is this going? | The endpoint : the URL of one exact session. | A friendly name, the card, the message body, the tenant field, a context id. |
| Who is asking? | The credential on the request, validated by the gateway, plus the gateway's check that the named session is current. | ROLE_USER , body.from , a name in the text, the public card. |
| May they? | The gateway's policy for that requester and that target. | Having the URL, having a valid credential, or the card listing a skill. |
| What did the target receive and do? | Explicit task states and artifacts that the target reports through tools. | A delivery receipt, a hook firing, a turn ending, or silence. |

- **An A2A role is not an identity.** SPEC The proto: `ROLE_USER` means "the message is from the client to the server" and `ROLE_AGENT` "from the server to the client". It marks direction inside one exchange. The spec says "Identity information is handled at the protocol layer, not within A2A semantics" (section 7).
- **A public card does not authorize calls.** The card is information that anyone may fetch. The spec expects the server to "authenticate every incoming request" (7.4) and to authorize on "the authenticated identity and its own policies" (7.5).
- **Message, task and context ids are not session ids.** SPEC `messageId` "is created by the message creator"; `Task.id` is "generated by the server"; `contextId` is "the contextual collection of interactions (tasks and messages)". A session id names a running terminal session. Three different things, kept in three different columns of any table that records them.

## 4. Animated diagrams

Press **Play**, or step with **Next**. Each step lights the parts involved and lists what is **verified** at that point and what is **not proven**. Labels such as `Bearer <session token>` are illustrative; no real credential appears on this page.

Diagram 1. The custom contract today, and the same send as A2A (background)

Diagram 2. From a friendly name to the exact endpoint

Diagram 3. Who is asking: the proof chain, hop by hop

Diagram 4. The whole round trip: ask, clarify, answer, result

Diagram 5. A replaced session is rejected, not silently followed

Diagram 6. A standard A2A client calling in, with its own credential (ingress role; built after the participant contract)

## 5. Destination: which session is this for

This section describes **managed sessions**. [Section 5a](#participants) generalises it to participants; the exact-session rules below are the session-bound case of it.

A2A's model is one agent per endpoint URL. A card describes an agent and lists its interface URL(s). SPEC The proto's `AgentInterface` has a required `url`, `protocol_binding` and `protocol_version`, and an optional `tenant` described only as the "Tenant ID to be used in the request when calling the agent". A standard client sends to the URL it is given, with no knowledge of Ratatoskr.

### The proposal: one endpoint per exact session

- **The gateway serves the endpoints.** `https://gateway/a2a/agents/SESSION_ID` is illustrative. The session id is the gateway's session id (a UUID, new for every registration), so the URL names exactly one running session and no other. CODE [`internal/protocol/wire.go:61`](../../../../internal/protocol/wire.go#L61) PROPOSAL
- **Standard binding, standard fields.** The card says binding `JSONRPC`, protocol version `1.0`, and that URL. A generic client needs no custom required field, no `tenant` and no proprietary routing header. SPEC `JSONRPC` is one of the three core binding values.
- **The friendly name is a lookup, once.** `codex@ubuntu` resolves through the gateway's existing directory to the current session id when the send happens. The model never sees a URL.
- **Existing work never moves.** A task and its context are bound to the session they started in. If that session ends, they end (diagram 5). A new send to the same friendly name starts new work in the new session, visibly.
- **Gateway-centred by your choice, not by A2A.** The spec does not require a gateway. USER chose a central gateway for Ratatoskr; every endpoint here lives on it.
- **Do not misuse `tenant`.** It is a path or field the server may or may not interpret. Using it to select a session would work only for clients that know to fill it in, which is the proprietary routing this design avoids.

### One host, many sessions

A host is not a session. One host can run many sessions, of the same harness or different ones, and each is its own destination. The design above already routes by session, so this is a clarification, not a new mechanism. Example (invented ids): Host `mac` has three sessions.

|  | S1: claude | S2: codex | S3: codex-review |
| --- | --- | --- | --- |
| Session id (opaque) | ...c1a4 | ...b208 | ...e55a |
| Endpoint | its own URL | its own URL | its own URL |
| Lifecycle | ends when S1 ends | ends when S2 ends | ends when S3 ends |
| Tasks | bound to S1 | bound to S2 | bound to S3 |
| Credential binding | host credential plus S1 named by the daemon, checked as current for host mac | the same host credential plus S2 | the same host credential plus S3 |
| If it ends | S2 and S3 and the host are unaffected | S1 and S3 are unaffected; S2's open tasks end as "session ended" | S1 and S2 are unaffected; S3's open tasks end |

- **The host stays connected when one session ends.** The host's stream, heartbeat and host card (ADR-0005) belong to the host, not to any session. A host card describes the host and is not one session's card.
- **Never redirected.** A message or reply for S2 after S2 ends is refused. It is not forwarded to S3 even though S3 is also a Codex on the same host.
- **The session id.** It must be globally unique and opaque, never reused, and mean one thing: one registration of one session on one host. CODE today the gateway issues a new id for every registration and stores it with the host and the session's local name; the previous session of that name is ended when a new one registers, and a daemon connecting ends that host's earlier sessions [`internal/gateway/sessions.go:6`](../../../../internal/gateway/sessions.go#L6). The id does not carry the daemon instance as a column that I found, and the exact local session (the terminal or pane) is the daemon's own mapping, which the gateway never sees. Whether the id should also encode the daemon instance is OPEN; I do not claim either way.

Diagram 9. One host, three sessions: independent routes, one ends

### Friendly names and ambiguity

- **Today (code).** The gateway's directory is keyed by host and local name, with one open session per name and at most 8 open sessions per host. [`internal/gateway/sessions.go:29`](../../../../internal/gateway/sessions.go#L29) So `codex@mac` is unambiguous only because registering a second session with the same name replaces the first. Names must match `^[a-z0-9_-]{1,32}$`. Which names the daemon will actually hand out to a second Codex on the same host I did not check. This is a property of the current directory and its naming, **not** a limit of the proposed A2A routing.
- **Proposal.** Routing is by exact session id and does not depend on there being one session per harness. `codex@mac` is a display alias and a lookup key, never an identity. Two Codex sessions on one host are addressed unambiguously only by **distinct registered names** (`codex`, `codex-review`) or by the exact endpoint selected from the list.
- **Ambiguity is refused.** If a lookup could match more than one live session (for example an alias that is not unique, or a harness kind rather than a name), the gateway refuses the resolution and returns the exact candidates. It never picks one. A model or person then chooses an exact endpoint. PROPOSAL

### Where the per-session card lives

The spec's well-known location is the domain root, `https://{server_domain}/.well-known/agent-card.json` (8.2); it also lists registries and catalogs and "direct configuration" as ways to find a card. SPEC It does not define a path-scoped well-known location. This design serves each session's card at `.../a2a/agents/SESSION_ID/.well-known/agent-card.json` (a choice, not a spec rule) and hands the URL to clients by direct configuration or through Ratatoskr's own directory. UNVERIFIED Whether third-party clients accept a card at such a path; they would if given its URL. A listing endpoint for humans is a Ratatoskr feature, not an A2A one.

A schematic per-session card (not schema-validated against a reference implementation; the security field shapes were derived from the proto's field names by the protobuf JSON mapping):

```
{
  "name": "codex@ubuntu",
  "description": "Codex session on Ubuntu.",
  "supportedInterfaces": [{ "url": "https://gateway/a2a/agents/0192...9d31",
                            "protocolBinding": "JSONRPC", "protocolVersion": "1.0" }],
  "version": "1",
  "capabilities": { "streaming": false, "pushNotifications": false },
  "securitySchemes": { "gatewayBearer": { "httpAuthSecurityScheme": { "scheme": "Bearer" } } },
  "securityRequirements": [ { "schemes": { "gatewayBearer": { "list": [] } } } ],
  "defaultInputModes": ["text/plain"], "defaultOutputModes": ["text/plain"],
  "skills": [ ... ]
}
```

SPEC In the proto, `SecurityScheme` is a oneof of API key, HTTP auth, OAuth2, OpenID Connect and mutual TLS; `HTTPAuthSecurityScheme` has a required `scheme` ("Bearer") and an optional `bearer_format`; `SecurityRequirement` is `map<string, StringList> schemes`. The card **declares** that a Bearer credential is needed. It does not grant one.

### Routing the other operations

| Operation | How it is routed |
| --- | --- |
| SendMessage | Phase 1. To the exact-session URL. Without a task id: a new task in a new or given context. With a task id: it must belong to this endpoint and to the caller. |
| GetTask | Phase 1 (this is the polling path). Looked up in the gateway's task store by id, scoped to this endpoint and the caller . Answered from the store, so it works while the target is busy or offline. |
| ListTasks | Phase 1. Only this endpoint's tasks that the caller owns. SPEC 3.1.4: it "MUST return only tasks visible to the authenticated client". |
| CancelTask | Phase 1 obligation, not a user workflow. Same lookup. Phase 1 answer is an open choice in section 1a ; honest semantics in section 8 . |
| SubscribeToTask | Later, not phase 1. In phase 1 the capability is off and the call returns UnsupportedOperationError . Later design: server-sent events from the gateway, fed by the same store and live updates. SPEC A terminal task returns UnsupportedOperationError . |

The host Graph tab of ADR-0005 is unchanged: nodes remain hosts, built from host cards and message counts. Per-session A2A cards are a different surface and do not become graph nodes.

## 5a. Participants: managed sessions and externally managed services

Section 5 assumed every destination is a terminal session Ratatoskr launched. The goal is wider: OpenRig, an independent Pi, or a custom service should be able to join. A **participant** is an authenticated, addressable agent or service. A managed session is one implementation of it; an externally managed service is another. USER direction, clarified 2026-11-08; the mechanics are PROPOSAL.

### Two kinds, one destination model

|  | Managed session | Externally managed participant |
| --- | --- | --- |
| Who launches, stops and restores it | Ratatoskr ( rtk and its daemon) | Its owner's own system (OpenRig, Pi, a service). Ratatoskr never does. |
| Needs from Ratatoskr | A daemon-owned process and terminal, hooks, local MCP, readiness adapters | None of those. No required daemon, PTY, hooks or local MCP. Its queues and internal structure stay its own. |
| Identity that stays fixed | The session id. A replacement is a new participant. | A stable participant id issued at enrolment. It survives reconnects and restarts if the owner declares it should. |
| Lifecycle binding | session : ends with the session; work is never moved to a replacement. | service : lasts while the enrolment is valid; the owner's declared policy says what a restart does to open tasks. |
| How it authenticates | Host delegation ( section 6 ): the host credential plus a named session | Its own scoped, independently revocable credential from enrolment |
| How the gateway reaches it | The daemon's outbound stream | See the transport options below |
| Appears as a host node in the Graph tab? | Yes, through its host (ADR-0005) | Not forced. The Graph stays host-based and this page does not change it. |

**Four ids that must never be mixed up:** the *participant id* (who, stable per its lifecycle binding), the *connection id* (one live link, changes on every reconnect and must not rotate the participant), the *session id* (a managed session only), and the *task id* (one unit of work). A reconnect of an external service keeps its participant id; a managed session that restarts gets a new one.

### Two roles that look alike

- **An external service as destination:** something other participants send work to. It is registered at an endpoint and gets tasks.
- **A standard A2A client as ingress:** something that calls in to ask for work, with its own credential, and is never a destination. Diagram 6 shows this role. Both use the same enrolment but have different policies.

### Who builds what, and where adapters live

| Piece | Owner and location | Note |
| --- | --- | --- |
| Standard network API, schemas, a worked example and a conformance contract for participants | Ratatoskr, in this repository | The thing external authors build against. Its form (documents, an SDK, a test harness) is not chosen. |
| Enrolment, registration, authentication, routing, task interoperability | Ratatoskr (gateway) | Needed even for a service that already speaks the selected A2A: it needs no harness-specific bridge but still has to be enrolled, registered and routed. |
| Built-in adapters for harnesses Ratatoskr manages (Claude, Codex, and Pi when rtk launches it) | Ratatoskr, internal | They stay internal. A Pi that rtk manages is not an independent Pi participant. |
| An adapter for a system that does not speak the selected A2A | A separate process or package, maintained near the source system (an optional integrations/openrig folder is acceptable) | The gateway never depends on OpenRig or Pi internals. ADR-0008 is the OpenRig-specific case. |
| Launch, stop, restore, queues and internal structure of an external system | The owner's system | Not Ratatoskr's, and nothing here changes that. |

### Endpoint, card and catalog for both kinds

- **Endpoint.** Each participant has one endpoint on the gateway, shown in this page as `.../agents/ID` (illustrative): for a managed session the id is the session id; for an external participant it is the stable participant id. The destination rules of section 5 hold for both: the endpoint fixes the destination, and a friendly name is resolved once at send time.
- **Card.** Each endpoint has its own card. A *public card confers no write or send authority*. For an external participant the card content is supplied by its owner at registration and checked by the same strict rules as ADR-0005's host card.
- **Catalog.** The gateway's directory lists participants of both kinds with their lifecycle binding. This is what [ADR-0009](../../0009-agent-discovery-tool/index.html) would show a model later; it is a consumer, not a requirement here.

### Transport to an external service: two options

|  | A. Gateway calls a registered URL | B. A connector dials out to the gateway |
| --- | --- | --- |
| How it works | The owner registers the service's A2A URL. The gateway sends standard A2A to it. | An adapter or connector on the owner's side opens an outbound stream to the gateway, as the daemon does. |
| What the service must do | Be a standard A2A server reachable from the gateway. | Run the connector and speak a Ratatoskr-specific stream. |
| Behind NAT or an opaque orchestrator | No, unless something makes it reachable. | Yes. |
| Core impact | No custom persistent stream is demanded of a standard service. | A custom protocol to specify, secure and version. |
| Standard or Ratatoskr-specific | Standard A2A plus Ratatoskr's registration | Ratatoskr-specific |

**Recommendation.** Make A the baseline for phase 1's reference adapter, because it asks nothing non-standard of the service. Treat B as an optional future connector. OPEN The user has **not authorised building both**, and nothing is built.

**Registration rules for A (owner-controlled).** Only the owner, with an admin credential, registers an endpoint. The gateway then makes outbound requests to a URL it was given, which is the same class of risk as ADR-0005's card poller, so the same rules apply: an IP address, not a name; a dial-time check of the address against a deny list; no redirects followed; no proxy; size and time caps. CODE [`internal/gateway/carddial.go:6`](../../../../internal/gateway/carddial.go#L6) **TLS is never silently bypassed.** The standard says production interface URLs must use HTTPS; today ADR-0005's polling accepts plain HTTP on loopback and Tailscale addresses and HTTPS with a pinned certificate on a LAN, and a task carries content and a bearer credential, so the registration must say plainly which of those it allows (OPEN). Public-internet destinations are not enabled. The gateway itself has no public mode and no HTTPS on a tailnet address, so a service that must call the gateway back is limited to the networks the gateway already listens on.

### Enrolment and credentials

- **Scoped and independently revocable.** The owner enrols a participant and gets a credential naming *that participant only*: what it may send to, and what it may read. Revoking it affects nothing else. The host pairing key is **not** reused as a universal owner credential. The credential is shown once and stored as a hash, like the pairing secrets.
- **Source attribution.** The gateway knows the participant from its credential and writes the origin; the message body's `from` is never trusted. A registered external service answering a task is authenticated the same way when it reports back.
- **Standard or Ratatoskr-specific.** A2A defines how a server *declares* authentication schemes (the card's security fields) and requires servers to reject bad credentials; I did not find in what I read a standard for enrolling a participant or issuing its credential. So enrolment and registration are **Ratatoskr-specific admin operations**; the authentication on A2A calls stays standard. UNVERIFIED beyond the sections read.

### Enrolment, registration, send, reply, revoke

Diagram 7. The life of an external participant: enrol, register, send, reply, revoke

### Managed Claude to an externally managed service

The ownership boundary is the point: on the external side there is no `rtk` terminal, no hooks and no local MCP, and the owner's system keeps its own queues.

Diagram 8. A managed Claude, the gateway, and an externally managed service

Diagrams 2 and 3 above each gain a second scene for an external participant. Version, error, task-ownership and cancellation obligations in [section 1a](#scope) apply to every participant. Offline targets fail immediately, there is no replay, and no new permission, nested worker or offline policy is introduced here.

## 6. Identity: who is really asking

Host delegation (option H below) is a trust boundary for **managed sessions on a paired host**. It is not a universal proof of identity and does not apply to external participants, which have their own credentials ([section 5a](#participants)).

### What the target can actually rely on

The target daemon cannot check the requester itself. It can check that the frame came over its own authenticated link to the gateway. So the chain is: the gateway authenticates and authorizes the requester; the gateway writes an **origin** record (requester kind, host, session, task id, policy decision) into the internal frame; the target trusts the origin because of *who sent the frame*, not because of anything in the message body. `body.from` proves nothing. PROPOSAL

### Two ways to authenticate a Ratatoskr session to the gateway

|  | H. Restricted host delegation | S. Gateway-issued session credentials |
| --- | --- | --- |
| What is presented | The existing host credential, plus the name of the acting session. | A per-session credential the gateway issued when that session registered. |
| What the gateway verifies | Host is authentic; the named session is a current session of that host (it already does this); policy allows requester to target. | The session credential maps to exactly one current session; policy applies. |
| Stolen pairing.json (the host credential) | Can act as any current session on that host. This is today's behaviour. | Cannot act as a session: the file does not hold session credentials. |
| Compromised or malicious daemon | Can act as any session on its host. | Can act as any session on its host: it holds the credentials in memory. |
| Other process of the same user | Can read the host credential file. Equal to a stolen file. | Must read the daemon's memory, which is harder but not impossible (OS-dependent, UNVERIFIED here). |
| New machinery | None for sessions. | Issue on session registration, keep only a hash, send to the daemon, hold in memory, revoke on end, restart and unpair. A schema change. |
| External A2A clients | Not applicable. | Not applicable: they need their own principal credentials either way. |

**Recommendation (minimal and practical).** Start with **H**. It is what the system already trusts, it adds no credential storage for sessions, and it makes the gateway, not the sender, the source of the origin the target sees. Add **S** only if you want a stolen pairing file to stop being enough. **Principal credentials for outside clients are needed in either case**, so a credential table is part of the first phase anyway. PROPOSAL OPEN Your choice of H first, or S from the start.

### Credentials: issued, stored, revoked

| Credential | Issued | Stored | Revoked |
| --- | --- | --- | --- |
| MCP session token (exists) | When the daemon starts a session | In the daemon, and in the harness's hook file for that session CODE internal/server/hookfile.go:36 | When the session ends or the daemon stops |
| Host credential (exists) | At pairing, once | Gateway: hash only. Host: pairing.json , mode 0600 | Unpair; re-pair replaces |
| Session credential (option S) | In the answer to a session registration | Gateway: hash only. Daemon: memory only, never written, never shown to the model | Session end, host reconnect (which ends earlier sessions), unpair |
| External principal (new) | By the owner with a gateway admin command, shown once, like a pairing code | Gateway: hash only, with a name and an allowed-target list | An admin command; optional expiry |

On **unpair**, the host's credential and every credential derived from it are removed, and its non-final tasks end as failed. On **daemon restart**, earlier sessions end (as today) and their tasks end with them.

### Terminating A2A is not proxying it

|  | Gateway terminates A2A (recommended) | Gateway proxies A2A to the target |
| --- | --- | --- |
| Who is the A2A server | The gateway | The target daemon |
| Task state lives | In the gateway's database | On the target host |
| Target offline | GetTask still answers from the store | No answer |
| Daemon needs a listener | No, it keeps dialing out | Yes, with the reachability problems ADR-0005 already met |
| Where identity is checked | Once, at the gateway | Forwarded identity the target must trust |

### Trust limits, stated plainly

- **The gateway is the root of trust.** If it is compromised, every origin, ownership and policy decision can be forged. Signed assertions would not fix this: they only prove the gateway signed, and the gateway holds the key.
- **The same-user limit stays.** Agents run as the owner and can read files and, depending on the OS, process memory. Neither H nor S isolates them from a compromised host.
- **Authentication is not worker permission.** It says who may ask. What Codex then does is governed by its own permission prompts, hooks and gates, unchanged.
- **The existing HTTP risks remain.** The gateway may run plain HTTP on loopback, a Tailscale address, or a LAN with an explicit flag, and refuses a public address. CODE [`internal/gateway/listen.go:3`](../../../../internal/gateway/listen.go#L3) A bearer token over plain LAN HTTP is readable on that LAN. A2A says production use "MUST" be encrypted (7.1) and an interface URL "must be a valid absolute HTTPS URL in production". SPEC Outside clients are therefore only as safe as the transport you give them. OPEN No tailnet HTTPS support exists or is claimed.
- **A label shown to a model is not a gate.** Codex is told who asked; it can still be persuaded by the text.

## 7. Tasks, questions and results

The task layer is what the current system lacks, and what makes "ask, clarify, result" a thing the system knows instead of two terminals a human reads.

### A schematic send

```
# Schematic. Not validated against a reference implementation.
POST /a2a/agents/0192...9d31
A2A-Version: 1.0
Authorization: Bearer <illustrative token>
Content-Type: application/json

{ "jsonrpc": "2.0", "id": "1", "method": "SendMessage",
  "params": { "message": { "messageId": "m-01", "role": "ROLE_USER",
                            "parts": [ { "text": "Review the retry loop in client.go." } ] },
              "configuration": { "returnImmediately": true } } }
```

What the spec and proto say about these pieces: `A2A-Version` is sent "with each request" (3.6.1). JSON-RPC uses PascalCase method names such as `SendMessage` and `GetTask` (9.1). `returnImmediately` true "returns immediately after creating the task"; false, the default, makes the call wait until the task is final or needs input. SPEC The response is a Task or a Message (a proto `oneof`); how JSON-RPC wraps that, the exact enum spelling in JSON, and the endpoint path were UNVERIFIED: the spec page's own examples disagree with the proto in places (section 12).

### How task states mean something in Ratatoskr

| A2A state | Means here | Set by |
| --- | --- | --- |
| SUBMITTED | The gateway accepted the request and dispatched it to the target host. Not that the model has read it. | Gateway |
| WORKING | The target's harness took the prompt (today's accepted receipt). | Target daemon, through the adapter |
| INPUT_REQUIRED | The worker explicitly asked a question. The question is the status message. | The worker, by a tool call |
| COMPLETED , FAILED , REJECTED | The worker explicitly reported that, or the system ended it (the session ended: FAILED ). | The worker by tool, or the gateway |
| CANCELED | Cancellation actually took effect (section 8). | Gateway, on confirmation |
| AUTH_REQUIRED | Not used in the first version. | none |

- **No "Stop means completed".** A harness hook such as Stop says a model turn ended. It is evidence the model went quiet, nothing more. A task finishes only by an explicit report. If a turn ends with no report, the task stays `WORKING` and carries a metadata flag, "turn ended without a report", that a person or the sender can see. PROPOSAL
- **Delivery receipts stay separate.** `host_stored`, `pasted`, `accepted` and the uncertain results are adapter facts about getting text into a terminal. They are recorded on the task's delivery record, not mistaken for task states. CODE they exist today as message states.
- **New agent-facing tools** are needed, because the worker must be able to say "I need input" and "here is the result": one to report a state with a message and optional artifact, one for the sender to reply to a task, and one to read a task. The existing send tool stays and returns the task id. Tool names are an OPEN detail.
- **Results are artifacts.** SPEC `Artifact` needs an id and at least one `Part` (text, bytes, a URL or structured data). First version: text artifacts.

### The asynchronous wake

When Codex asks a question, the gateway knows at once and can tell the Mac daemon over its stream. But a daemon holding an event is not a model reading it. The daemon must put the question in front of Claude's model, which means **injecting it as a prompt when Claude is free**, the same adapter path ratatoskr messages use now: held while busy, pasted when idle, tracked as pasted and accepted. CODE That path can hold, miss, or be ignored by the model. Nothing in A2A makes a model attentive. For an external client, "the wake" is simply polling or a subscription.

**MCP, hooks and the terminal remain adapter mechanics.** They are how a task reaches and leaves a particular harness. A harness that later offers a native session API could replace hooks as the detector of turn boundaries. It would not replace A2A as the way outside parties and Ratatoskr sessions talk. PROPOSAL Pi and OpenCode would each need their own adapter; nothing about them is examined here.

## 8. Failure, uncertainty and honesty

| Case | What happens |
| --- | --- |
| Target host not live, or its session gone | Fail immediately ; no task is created and nothing is queued for later. USER policy: no offline replay. The error says which. |
| Offered to the host, no acknowledgement in time | The task is SUBMITTED with the delivery marked uncertain , as delivery_uncertain is today. It is not retried and not reported as failed: it may have arrived. CODE internal/protocol/connected.go:36 |
| Duplicate request | The spec says only that Send Message "MAY be idempotent" and a server "may utilize the messageId to detect duplicate messages" (3.3.1). SPEC This design dedupes on (caller, messageId) from the task store, and the ledger already refuses to let another sender reuse an id. CODE No exactly-once claim is made across a crash. OPEN |
| CancelTask before delivery | The task becomes CANCELED at once. |
| CancelTask after delivery | The worker is told to stop (a notice in its terminal). The task stays WORKING with a "cancel requested" flag until the worker reports, or the session ends. A2A has no "cancelling" state, so this is honest rather than neat. If it is already final: TaskNotCancelableError . |
| Wrong caller or wrong endpoint | A plain not-found. SPEC Servers "SHOULD NOT distinguish between 'does not exist' and 'not authorized'" (3.3.2). |
| Session replaced | Non-final tasks end FAILED with "session ended". Replies to them are refused (diagram 5). |
| Auth failures | The spec names no A2A error type or JSON-RPC code for authentication or authorization, only "HTTP 401", "HTTP 403" or "JSON-RPC custom error". SPEC 3.3.2. The Ratatoskr codes would be our own, kept outside the reserved A2A range. |

## 9. The extra work

Rough, relative sizes, my estimates, not measurements, for the **whole** design. **Phase 1 is the subset in [section 1a](#scope):** in the first row only `SendMessage`, `GetTask`, `ListTasks` and the refusal of the rest are in, streaming is later, and outside principals are later. Nothing is committed to.

| Area | What it takes | Size |
| --- | --- | --- |
| Protocol and server | A JSON-RPC A2A server in the gateway: SendMessage, GetTask, ListTasks, CancelTask, SubscribeToTask, with the required headers and errors; request and response types validated against the proto. Phase 1 stops at the four operations plus the standard refusals; streaming and subscribe are later. | L (phase 1 is the smaller part) |
| Client side for Ratatoskr | The daemon speaks A2A to the gateway for its own sessions (and keeps the old route working during migration). | M |
| Discovery and routing | Per-session endpoints and cards, name-to-session resolution, replacement handling, a listing for humans. | M |
| External participants | Enrolment and scoped, revocable credentials; owner-controlled endpoint registration with the dial rules above; the participant contract and one reference adapter. A connector (option B), a marketplace and an SDK suite are not in phase 1. | M |
| Identity and policy | Option H wiring and origin records; principal credentials and admin commands; a policy table (who may reach which target; default for your own sessions, deny for outsiders); optionally option S. | M to L |
| Task store | New gateway tables for tasks, messages, artifacts and events; migration; ownership; retention; the lifecycle rules above. | L |
| Agent-facing tools and results | The report, reply and read tools; artifacts; the "turn ended without a report" flag. | M |
| Wake and adapters | Injecting questions and results into Claude and Codex, per harness; Pi and OpenCode adapters from scratch. | M per harness |
| Compatibility and rollout | The old route and tool keep working until the A2A path is trusted; wire version and schema versions; docs and a test guide. | M |

**Phases (proposed, none authorised).** **0** policy and credential tables, the task schema, nothing exposed. **1** the reduced first delivery of [section 1a](#scope): one endpoint per exact session, `SendMessage`, `GetTask`, `ListTasks`, `CancelTask` handling and the standard refusals, text only, the report, reply and read tools and the wake for Claude and Codex, proved by one round trip on configured destinations. **2** streaming and subscribe. **3** outside principals and their credentials. **4** other harness adapters. Each phase is shippable alone and unverified until you let it be run. OpenRig integration and discovery are not phases of this ADR ([ADR-0008](../../0008-openrig-operator-integration/index.html), [ADR-0009](../../0009-agent-discovery-tool/index.html)).

## 10. Alternatives for the destination

| Option | How a standard client picks a session | Problem |
| --- | --- | --- |
| Per-session card and endpoint (recommended) | It is given the session's URL. | One card per live session, so cards come and go with sessions. Session names are visible to whoever holds a URL. |
| Host aggregate card (ADR-0005) as the A2A endpoint | It cannot. One host, many sessions. | Needs a routing hint the client does not know to send. Misuses tenant or a proprietary field, which is what the request ruled out. |
| A catalog of per-session cards | It reads a list and chooses. | The spec mentions catalogs but defines none, so the catalog would be Ratatoskr's. Useful for humans; not required for the standard path. |
| Routed host service (the gateway keeps one host agent and picks the session from the message) | It must put a session hint in the message or a header. | Hidden routing in the text; ambiguity; a wrong guess goes to the wrong terminal. |

## 11. Recommendations and choices

| # | Question | Recommendation | Status |
| --- | --- | --- | --- |
| 1 | Destination model | Per-session endpoint on the gateway, standard JSON-RPC binding | PROPOSAL OPEN |
| 2 | Gateway terminates A2A | Yes, not a transparent proxy | PROPOSAL |
| 3 | Session identity | Restricted host delegation first; session credentials later if wanted | OPEN your call |
| 4 | Outside A2A clients in scope | Built after the participant contract (phase 3); the user selected this direction | OPEN |
| 5 | Default policy among your own sessions | Allowed, as today; outsiders denied by default | OPEN |
| 6 | Completion | Only by explicit report, never by a turn ending | PROPOSAL |
| 7 | Offline target | Fail immediately, no replay | USER standing policy |
| 8 | Cancellation | Honest: stays working until confirmed | PROPOSAL |
| 9 | Transport for outside clients | Not decided. The gateway has no public mode and no tailnet HTTPS | OPEN |
| 10 | Task retention | Not proposed | OPEN |
| 11 | Push notifications | Out of scope: they would need the gateway to call out to client URLs (SSRF) | PROPOSAL |
| 17 | Participant model | A destination is a participant; a managed session is one kind with a session-bound lifetime, an external service another with a service-bound lifetime | USER direction; PROPOSAL mechanics |
| 18 | Transport to an external service | Baseline: the gateway calls a registered URL (option A). A connector is a future option | OPEN not authorised to build both |
| 19 | TLS and address classes for registered URLs | Reuse ADR-0005's dial rules; say which of loopback, Tailscale and pinned-LAN are allowed; no silent bypass; no public destinations yet | OPEN |
| 20 | Enrolment API and credential form | Ratatoskr-specific admin operations; per-participant, scoped, revocable, shown once | OPEN shape not chosen |
| 21 | What a service restart does to open tasks | Declared by the owner; the gateway records only what it observed | OPEN |
| 22 | Form of the contract for external authors (documents, SDK, conformance tests) | Documents and one worked example first | OPEN |
| 23 | Ambiguous friendly names | Refuse and return the exact candidates; never choose. A name resolves only when unique | PROPOSAL OPEN whether to encode the daemon instance in the session id |
| 13 | Phase 1 scope | The reduced list in section 1a, proved by one round trip | USER accepted the reduction; PROPOSAL the exact list |
| 14 | Claim of interoperability | Only with the four operations and the standard refusals; otherwise call it A2A-shaped | OPEN |
| 15 | Phase 1 cancel answer | TaskNotCancelableError for a working task | OPEN |
| 12 | Build now? | No requirement to. ADR-0005 stays card-only. | USER |

## 12. Gaps and spec inconsistencies

- **Wire examples are schematic.** No example was validated against a reference implementation. Enum spelling in JSON, the JSON-RPC result wrapper and the endpoint path (the spec shows `/rpc` only as an example) were not verified.
- **The spec disagrees with itself in places.** It says SendMessage "MUST return immediately" (3.1.1) while also making the call block by default (3.2.2); it requires PascalCase JSON-RPC method names (9.1) but shows `category/action` (9.3); it says `application/json` for JSON-RPC (9.1) and uses `application/a2a+json` elsewhere (14.1.1); it shows lowercase task states in examples while the proto uses `TASK_STATE_*`. The proto is the stated normative source (1.4), so this page follows the proto and flags the rest.
- **Not found in the spec:** a path-scoped well-known location; any A2A error name for authentication or authorization; a rule on `messageId` uniqueness scope; a section named "task immutability" (the closest text is in 3.4.2 and 3.4.3).
- **Read 2026-11-08 for the compliance table (section 1a):** 3.1, 3.2.6, 3.3.1 to 3.3.4, 3.5.1, 3.6 and 4.4.3, mostly verbatim; the numeric error codes of 5.4 and section 5.1 came from summaries only. The spec has no conformance section. UNVERIFIED
- **External participants:** the enrolment and credential mechanics, the allowed address and TLS classes for registered URLs, and the lifetime of tasks across a service restart are proposals without source evidence. I did not find a standard enrolment API for A2A in the sections read.
- **Not read verbatim:** section 7.6 (in-task authorization), the push-notification config tables, and the OAuth flow messages. Section 7.6 might matter for `AUTH_REQUIRED`, which this design does not use.
- **Not examined:** Pi and OpenCode, native harness session APIs, and whether Claude and Codex can be woken reliably by a prompt injected at an arbitrary time. Today's pasting works only on the cases that have been observed; much of it has not been run since the daemon change.
- **Unchanged:** MCP, hooks and gates for managed sessions, the SSH entry, the Network and Graph tabs (hosts stay the Graph's nodes), workers and remote dispatch.

## 13. Sources

- **Ratatoskr** (working tree on `2f65bf0`; line numbers move as the code does): the files cited above, read, not run.
- **A2A:** [the v1.0.0 specification page](https://a2a-protocol.org/v1.0.0/specification/) and the normative [`specification/a2a.proto` at the v1.0.0 tag](https://raw.githubusercontent.com/a2aproject/A2A/v1.0.0/specification/a2a.proto), both read 2026-11-07. Sections quoted: 3.1, 3.2, 3.3, 3.4, 3.6, 4.4, 5.4, 7, 8.2, 9, 13. Some page sections were summarised, not read verbatim (listed in section 12). The tag was not resolved to a commit hash.
- **Context:** [ADR-0005](../../0005-host-agent-cards-and-graph/index.html), [ADR-0002](../../0002-cross-machine-messaging/index.html), [ADR-0003](../../0003-per-host-daemon/index.html), [ADR-0001](../../0001-mcp-agent-messaging/index.html) and [GR-3](../../../architecture/ground-rules.md).
- **The request:** the user's words as relayed by the operator on 2026-11-07.
