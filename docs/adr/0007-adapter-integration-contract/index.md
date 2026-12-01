---
title: 'One contract, any language: how outside harnesses and orchestrators join through
  adapters'
status: Proposed
date: '2026-11-08'
summary: ARCHITECTURE DECISION RECORD 0007
---

# One contract, any language: how outside harnesses and orchestrators join through adapters

ARCHITECTURE DECISION RECORD 0007

# One contract, any language: how outside harnesses and orchestrators join through adapters

A proposal for a generic, language-neutral Ratatoskr integration interface. An external harness or orchestrator (OpenRig, a Pi agent, a custom service) joins through an **adapter** that its own authors write in any language. The core speaks one stable, documented **participant contract**; the adapter translates between that contract and its harness, so no harness detail enters the gateway or the core. **The user has chosen the wire direction: a separate, small HTTP+JSON participant API on the gateway (option W2, [section 7](#wire)).** Reachability, TLS, authentication and enrolment, identifiers, the inbound delivery mechanism, the schemas and who may contact whom are still open. A2A is deferred and is not the assumed contract. **This is a proposal only. No code was written, nothing was run, and the page has not been opened in a browser.**

Status
:   **Proposed 2026-11-08.** The need (outside harnesses join through adapters in any language; a Go-only interface does not meet it; A2A not assumed) and, **on 2026-11-08, the choice of W2 as the wire direction** are the user's, as relayed by the operator USER. **2026-11-08, later the same day: the user approved the seven recommendations of [section 13](#decisions) and asked for implementation on the branch `feat/adapter-integration`, built against [`docs/implementation/participant-api-contract.md`](../../implementation/participant-api-contract.md). Nothing has been run.** Everything else is RECOMMENDATION, OPTION or OPEN. Nothing here authorises code.

Relates to
:   [ADR-0008](../0008-openrig-operator-integration/index.html) (the OpenRig operator, which this would give an interface), [ADR-0009](../0009-agent-discovery-tool/index.html) (discovery), [ADR-0005](../0005-host-agent-cards-and-graph/index.html) (host cards) and the [A2A deferral record](../deferred/0006-a2a-deferral/index.html). [Section 12](#relations) says how.

Sources
:   Ratatoskr's cross-machine contract ([`docs/implementation/cross-machine-contract.md`](../../implementation/cross-machine-contract.md)) and the send tool ([`internal/server/mcp.go`](../../../internal/server/mcp.go)), read. Nothing about OpenRig's or Pi's internals was read; both appear only as the user described them.

Tests
:   **Nothing was run** ([GR-3](../../architecture/ground-rules.md)). Every flow and status below is a design, not an observation.

**Labels.**
USER the user's own requirement or answer.
CODE read in Ratatoskr source or its contract.
RECOMMENDATION the architect's suggestion.
OPTION a choice with drawbacks, not chosen.
OPEN undecided. UNVERIFIED an assumption nobody has checked.
The diagrams have Play, Pause, Back, Next and Replay; nothing moves until you press Play, and reduced motion removes the packet animation.

## 1. Short answer

**The requirement.** External harnesses and orchestrators must be able to join through adapters written in any language. A Go-only interface (an importable package, a Go plug-in) does not meet that, because most adapters would not be written in Go. USER

**The shape.** Define a **participant contract**: a short list of operations (connect, register sessions, send, receive, report delivery, discover, close) and exact meanings for each, written as a document with machine-readable schemas and a set of conformance fixtures (example exchanges any adapter can be checked against). The contract is meant to be independent of how bytes travel, and the user has chosen the binding: **a separate HTTP+JSON participant API on the gateway**, documented and supported for any language's HTTP client. A Go library may exist as a convenience, but the document is the contract, not the library. RECOMMENDATION

**The pattern.** The core and the gateway know participants, sessions and messages. They do not know Codex, OpenRig, Pi or any harness. Everything harness-specific (how to type into it, how to ask it a question, how it names its own agents) lives in the adapter. RECOMMENDATION

**The chosen wire, and its edges.** USER W2: a participant API on the gateway for external adapters. The daemon-to-gateway host protocol **stays separate and unchanged**; this API does not reuse or expose it. It is a documented, supported integration surface, not an internal one. **Approved 2026-11-08:** the seven decisions in [section 13](#decisions), including a long-poll inbox for inbound delivery and a single-use pairing code for enrolment.

**What is still not decided.** Whether delegated work is ever tracked, a rate limit, and whether an owner may later supply their own certificate instead of the pinned one ([section 13](#decisions)). The exact routes, fields, limits and errors are in the [implementation contract](../../implementation/participant-api-contract.md), which is an engineering document and has not been run.

## 2. What exists today

Read in the cross-machine contract CODE (its text describes protocol version 1; the code is a later version whose details this page did not re-read, UNVERIFIED):

- **A wire already exists, between our own daemons and the gateway.** JSON over HTTP with a bearer credential and a protocol-version header, plus one long-lived newline-delimited JSON stream per host that carries `offer`, `directory`, `ping` and `report`. Runtimes always dial out; the gateway never dials in.
- **Identity is the host.** The host comes from its credential, never from a request. Sessions are registered per run with new ids; a message address is `name@host`.
- **Honest delivery results exist** ([section 5](#flows)): `host_stored` is success and means the host has the message, not that anyone read it.
- **It was built for one kind of client.** An `offer` is turned by the host's daemon into a paste into a terminal, subject to that daemon's gates. There is no published schema, no policy for outside authors, and no way for something that is not an rtk host to take part.

So the pieces for honest results and for identity from a credential exist in the host protocol. What is missing is a contract an outsider can implement and a way to enrol one. **The user chose not to open the host protocol for that** (option W1) but to add a separate participant API beside it, so the host protocol is unchanged. USER

## 3. Roles and trust boundaries

| Part | Responsible for | Trusted for | Never trusted for |
| --- | --- | --- | --- |
| Core the rtk runtime and daemon on a host | Launching and supervising its own sessions; the terminal bridge, hooks and MCP; applying its gates before pasting | Acting for its own host and sessions | Naming any other host or participant |
| Gateway including the participant API | Serving the participant API (separate from the host protocol); authenticating every caller; deciding the sender's identity; storing the full message before routing; recording every outcome; writing the origin the receiver sees | Being the single authority on who sent what, and what happened to it | Understanding any harness; judging whether a model did the right thing; searching or ranking |
| Adapter any language | Being a client of the participant API (any language); translating to and from one harness; reporting delivery truthfully; keeping its own credential safe | Acting as the one participant it was enrolled as | Acting as another participant or host; setting the origin of a message; its text as instructions |
| Host, session or harness Claude, Codex, an OpenRig seat, a Pi agent | Doing its own work and applying its own permission prompts | Nothing about the network | Identity (a model cannot assert who it is); its output as authority over another party |

Diagram. Who knows what, from the session to an outside harness, with the participant API beside the host wire

## 3a. MCP and hooks: who owns what

**This section is a RECOMMENDATION about the architecture boundary.** RECOMMENDATION It is **not** a decision by the user that every adapter must use MCP or hooks. The language-neutral network contract needs neither; each adapter may use whatever local mechanism its harness offers.

**The rule, in short.** For a **Ratatoskr-managed** Claude or Codex session, the daemon (core) owns the per-session MCP server and its configuration, and the hook configuration and receiver. For an **external participant**, the **adapter** owns its harness-facing integration, its deployment and its configuration. The **gateway** owns only the participant API, authentication, routing and the ledger, and **never installs an MCP server or a hook into an external harness**.

Every box and step in the table and diagrams carries one of three labels: OWNED BY RATATOSKR OWNED BY THE ADAPTER STILL UNDECIDED.

### What exists for a managed session (read in the code, not run)

- **A loopback-only server** in the daemon ([`internal/server/server.go`](../../../internal/server/server.go)) listens on `127.0.0.1` and gives each agent its own bearer token, kept only as a hash. It serves the agent's MCP server at `/mcp` and the hook receiver at `POST /hook`. CODE
- **Claude** is launched with `--mcp-config`, `--settings` (the hooks) and `--allowedTools` ([`internal/agent/claude.go`](../../../internal/agent/claude.go)). **Codex** is launched with `-c mcp_servers.ratatoskr.*` (the server, its bearer token variable and the approval mode) and one `-c hooks.<event>` per hook event ([`internal/agent/codex.go`](../../../internal/agent/codex.go)). CODE
- **The hooks** are five events (`SessionStart`, `UserPromptSubmit`, `Stop`, `PermissionRequest`, `PostToolUse`), each running `rtk hook` with the agent and event ([`internal/agent/hooks.go`](../../../internal/agent/hooks.go)). They tell the router what state the harness is in. They do not carry messages. CODE
- **Incoming messages** go through the daemon's router and delivery gate and are pasted into the pane by the terminal bridge, and only when the agent is idle with nothing in flight and no user draft ([`internal/router/gate.go`](../../../internal/router/gate.go)). CODE
- **On `main` only `ratatoskr_send` is pre-approved** in the launch settings. CODE Behaviour of any of this has never been run by the team. UNVERIFIED

### The recommended boundary

| Concern | Managed Claude or Codex | External participant (OpenRig operator, Pi agent) | Gateway |
| --- | --- | --- | --- |
| Per-session MCP server and its config | OWNED BY RATATOSKR the daemon starts it and writes the launch configuration | OWNED BY THE ADAPTER it may provide an MCP tool server, or use another local mechanism. Which one, per harness: STILL UNDECIDED | Never installs one |
| The send tool the model sees | OWNED BY RATATOSKR ratatoskr_send over MCP | OWNED BY THE ADAPTER its form (MCP tool, command, in-process call) is STILL UNDECIDED | Sees only the participant API call |
| Hook configuration and receiver | OWNED BY RATATOSKR the daemon writes the hook config and receives POST /hook | OWNED BY THE ADAPTER it may use that harness's hooks or events; whether a harness offers any is STILL UNDECIDED | Never installs one |
| What hooks mean | State signals that feed the gate (idle, busy, waiting for permission). Not message transport | Optional signals that tell the adapter when a session can accept input. Not message transport | Does not see them |
| Incoming delivery into the harness | OWNED BY RATATOSKR the router, the gate and the terminal bridge | OWNED BY THE ADAPTER a harness-specific local delivery. The adapter reports the delivery status | OWNED BY RATATOSKR the delivery mechanism to the adapter is STILL UNDECIDED (I1 to I4, section 5 ) |
| Credentials | A per-agent loopback token to the daemon, and the host's own credential from daemon to gateway | The participant credential, for the participant API only. Its form is STILL UNDECIDED | Authenticates; stores only a hash |
| Deployment and configuration | OWNED BY RATATOSKR written at launch | OWNED BY THE ADAPTER its author or operator deploys and configures it, in the harness's own way | Serves the participant API, auth, routing, the ledger |
| Required by the network contract? | Not applicable: the daemon is our own client | No. The contract needs only the participant API; MCP and hooks are local choices | Needs neither |

Diagram. An external participant: what Ratatoskr owns, what the adapter owns, and what is undecided

**Compare with the managed-session path,** where the daemon already handles MCP, hooks and the terminal paste:

Diagram. A managed Claude or Codex session: everything is Ratatoskr-owned

### Local integration questions still open, per harness

None of these has been examined. Both harnesses are known here only through the user's description. UNVERIFIED Each is an STILL UNDECIDED choice for the adapter author, not for the gateway.

| Harness | Outbound: how a model or operator calls the adapter | Inbound: how a message is delivered into it | Signals, deployment |
| --- | --- | --- | --- |
| OpenRig operator ( ADR-0008 ) | An MCP tool in the operator seat's own configuration? A command the operator runs? Something OpenRig already offers? Who adds it to the seat (OpenRig's team or ours)? | A supported OpenRig delivery to the exact current occupant, such as rig send . Does it reach the right occupant, take long or multi-line bodies, and report success truthfully? | Does the operator's harness expose hooks or events that say it is idle? Where does the adapter run, who starts and restarts it, and who holds its credential? |
| Pi agent | How does Pi expose tools to its agents: MCP, its own tool protocol, or in-process calls? One tool server per agent or one for all three? | How can a message be delivered to one named Pi agent? Is there an input queue, an event, an API? | Does Pi have hooks, events or an idle signal? Is the adapter a sidecar process or a plug-in inside Pi, and in which language? |

## 4. Identity and addressing

**Everything in this section is a recommendation for decision.** Participant identifiers, session identifiers, the address form and enrolment are open user decisions ([section 13](#decisions)); none is settled here, and nothing from the deferred A2A design is carried over as an answer.

- **A participant is an enrolled principal.** It has a stable id and its **own** credential, scoped to it and revocable on its own. It is not a host and does not borrow a host's pairing key. RECOMMENDATION How it is enrolled is OPEN; the nearest existing pattern is host pairing, where the owner mints a single-use code at the gateway.
- **The participant comes from the credential, never from a request.** The same rule as hosts today. An adapter can register and send only as sessions of its own participant. RECOMMENDATION
- **One participant, many sessions.** A participant may hold several named sessions at once (an OpenRig adapter fronting one operator today and more seats later; a Pi adapter fronting three Pi agents). This mirrors a host with several agents. Each registration gets a new opaque session id, and a name has at most one open session, so a replacement session never inherits an older one's messages. CODE for hosts; RECOMMENDATION to apply it unchanged to participants.
- **Addresses.** OPTION A participants share the `name@host` namespace: `operator@openrig-main` works with the existing send tool, but participant ids and host names must never collide, so enrolment must refuse a clash. OPTION B a distinct form such as `ext:operator@openrig-main`: no collision possible, but every tool and list must learn a second form. RECOMMENDATION A, with the collision check. OPEN
- **Names and ids.** A friendly name is looked up when the message is sent; the exact session id is what the gateway routes on. An ambiguous name is refused, not guessed (the rule hosts already follow).
- **The origin is written by the gateway.** The receiver sees `name@participant` (or `name@host`) as the gateway established it. A `from` field in a body is ignored.

## 5. The flows

Four flows, each in the diagram below: send, receive, report, and the failures. Under W2 each flow is an operation on the participant API. Route names, fields and schemas are **not designed** (OPEN). The status words in the table are the ones the cross-machine contract already uses CODE; the last three rows are what adapter-side delivery would add RECOMMENDATION.

| Flow | What the contract says | Needed? |
| --- | --- | --- |
| Connect | Authenticate the API call with the participant credential (how is open); state the contract version(s) the adapter speaks; the gateway answers with the version it will use or an explicit incompatibility naming what it supports. | Required |
| Register sessions | Declare the sessions the participant is exposing now, with names. The gateway returns opaque ids. Registering a name again ends the earlier session of that name. | Required |
| Send | To an address, with a body, an optional reply_to and a client-chosen message id so the same id sent twice is stored and offered once. The result is one of the delivery statuses below, returned truthfully. | Required |
| Receive | The gateway makes an inbound message available with its gateway-written origin; the adapter saves it durably or refuses it with a reason, then answers. Duplicates by message id are ignored. How the message reaches the adapter is open ( below ). | Required |
| Report delivery | After the first answer the adapter may report later facts about a message (handed to the harness, shown, refused). Reports correct the ledger and are shown as reports, never as proof. | Optional |
| Discover | List the participants and sessions the caller can contact, with their declared capabilities ( ADR-0009 ). The list says what an owner declared, not what a session can do. | Optional |
| Heartbeat and close | Liveness is what the gateway hears from the adapter; a clean close ends its sessions; silence ends them after a window. | Required |

| Status | Meaning | Could it still arrive? |
| --- | --- | --- |
| gateway_unreachable | Nothing reached the gateway, or it refused before storing | No |
| gateway_uncertain | Sent, no complete answer in time | Yes |
| unknown_recipient | The gateway has never seen the name; the result lists the current directory | No |
| destination_unreachable | The recipient has no open connection, or was not heard from in the window; never offered | No |
| session_gone | Live, but no current session of that name; or the recipient refused with a reason | No |
| delivery_uncertain | Offered once, no answer in time. A late report corrects it | Yes |
| host_stored | The recipient host saved it. Tool success. Not read, not acted on | Normal path |
| participant_stored NEW | The adapter saved it durably. The same meaning as host_stored , for a participant | Normal path |
| participant_refused NEW | The adapter refused it with a reason (harness busy, unsupported content) | No |
| participant_delivered NEW, optional | The adapter reports it handed the message to the harness. Still not read, not acted on | n/a (a later report) |

**Rules that carry over.** Never report an uncertain case as a definite failure; nothing is retried automatically; the gateway stores the full body before routing; a failure record is never delivered later; and **stored is not delivered, delivered is not read, read is not acted on.** CODE

### How an inbound message reaches an adapter (open)

**The user chose I2, long-polling, on 2026-11-08.** USER The others are kept as the record of what was considered.

| Mechanism | How it works | For | Drawbacks |
| --- | --- | --- | --- |
| I1 Polling | The adapter asks for new messages on a timer | Simplest for any HTTP client; adapter dials out | Latency set by the interval; steady empty requests; the gateway must remember what was already taken |
| I2 CHOSEN Long-polling | The adapter asks and the gateway holds the request until a message exists or a time passes | Near-immediate; still a plain request; dial out | Held connections; proxy and timeout limits; the adapter must re-ask after every answer |
| I3 A streamed response | One long request returns newline-delimited JSON or server-sent events | Immediate; one connection; the same style as the host stream | Some proxies buffer streams; the adapter must parse a stream; reconnect and resume rules are needed |
| I4 Push to a URL (webhook) | The adapter exposes a URL and the gateway posts to it | Simple for services that already have a URL | The adapter must be reachable; the gateway then dials out to owner-supplied URLs and needs destination rules; authentication in both directions |

Whatever is chosen, the receiver answers stored or refused and ignores a repeated id, so the same flows hold.

Diagram. The flows and what each status means

## 6. Conversation versus delegated work

|  | Message conversation | Delegated work with tracking |
| --- | --- | --- |
| Unit | A message, optionally replying to an earlier one | A piece of work with an id that outlives any one message |
| State | Only delivery state (the statuses above). No lifecycle for the conversation | States such as submitted, working, needs input, done, failed, cancelled |
| Result | The next message | A result recorded against the work |
| Follow-up | A normal reply | A call that names the work |
| Fits | Chat between peers: managed sessions, an OpenRig operator, a Pi agent | Handing a bounded job to a worker or an outside service and waiting for it |

- **The baseline contract is conversation only.** It is what every current need (managed sessions, the operator, a Pi participant) is. RECOMMENDATION
- **Tracking is a separate, optional profile** a participant opts into by declaring a capability, so a chat-only adapter never sees task semantics. Whether a profile is ever specified is OPEN and, if it is, it is a later record. This avoids the reason A2A was deferred: forcing every chat to become a task. RECOMMENDATION
- A delegated-work profile could be modelled on A2A tasks or on something smaller. This page does not choose, and does not assume A2A.

## 7. Wire options

**Chosen: W2**, a separate, small HTTP+JSON participant API on the gateway for external adapters. USER **2026-11-08**, relayed by the operator.

**What that means.** It is a documented, supported integration API that any language's HTTP and JSON client can call. The daemon-to-gateway host protocol is a different surface and **stays separate and unchanged**. This record remains a **proposal for the API contract**; it is not authorisation to build it.

**Later decisions.** Reachability, TLS, enrolment, identifiers, inbound delivery and who may contact whom were decided afterwards, on the same day, and are recorded in [section 13](#decisions).

The other options are kept below, with their drawbacks, as the record of what was considered. They are **not chosen**.

| Option | What it is | For | Drawbacks |
| --- | --- | --- | --- |
| W2 CHOSEN A new small HTTP+JSON participant API | A few routes on the gateway, separate from the host protocol, with a published JSON Schema or OpenAPI description | Written for outsiders; works with curl; schemas give most languages generated types; independent of the host protocol, so neither can break the other | A new surface to design, document and keep stable. A second set of routes and a second authentication path in the gateway to secure. Inbound delivery over HTTP has proxy and timeout quirks (see the mechanisms in section 5) |
| W1 Open the existing gateway wire (not chosen) | Let a participant credential use the daemon's HTTP routes and NDJSON stream | Exists; no new gateway protocol | Shaped for hosts: offers are meant to be pasted into terminals, and its terms (host, agent, gates) leak into every adapter. No published schema or outside-author version policy. Couples third parties to an internal protocol |
| W3 A local line protocol to a nearby rtk daemon (not chosen) | The adapter talks JSON lines over stdio or a Unix socket to a daemon on its own machine, which relays to the gateway | No network credential in the adapter; reuses the host's trust and dial-out | Needs an rtk daemon where the harness runs, and makes the participant a host-delegated session, not an independent principal. A second hop to debug |
| W4 MCP as the contract (not chosen) | The adapter is an MCP client or server; tools carry send, receive and discover | Many language SDKs; already the agents' tool surface | Tool-shaped and client-initiated: server-to-client push is awkward. Identity and credentials are not part of it. Stretches MCP beyond tool calls |
| W5 gRPC with protobuf (not chosen) | A schema compiler generates clients | Strong typed schema, streaming built in | A heavy dependency the core has so far kept out; harder through some proxies; not curl-able; a build step for every adapter author |
| W6 Gateway calls the adapter (webhooks) (not chosen as the wire) | The adapter exposes a URL; the gateway posts inbound messages to it | Simple for services that already have a URL | The adapter must be reachable; the gateway dials out to untrusted URLs. It survives only as inbound mechanism I4 under W2, still undecided |
| W7 A broker (NATS, MQTT, AMQP) (not chosen) | Both sides connect to a message broker | Mature delivery semantics and many clients | A new service to run and secure; its delivery guarantees would have to be reconciled with the gateway ledger |

**Deliberately not on the list:** A2A. It was the earlier candidate; it is deferred ([record](../deferred/0006-a2a-deferral/index.html)) and is not assumed. An A2A adapter could later exist as one more client of the participant API. OPEN

## 8. Versioning and compatibility

- **A contract version `MAJOR.MINOR`,** independent of the existing host protocol version and of any adapter's own version. The adapter states what it speaks on connect; the gateway answers with the one it will use, or an explicit incompatibility that names the range it supports. A mismatch is shown, never silently tolerated (the behaviour hosts already have). RECOMMENDATION
- **Within a major version changes only add.** Unknown fields are ignored; unknown optional features are ignored; a feature the other side requires but lacks is refused at connect. RECOMMENDATION
- **Capabilities are feature flags, not version bumps** (delivery reports, discovery, a task profile if one ever exists), so an adapter can stay on one version and still say what it does.
- **Conformance fixtures are versioned with the contract.** An author can run their adapter's exchanges against the fixtures. Nothing about the fixtures exists yet. OPEN
- **Open:** where the version travels in an HTTP request (a header, a path, or the connect call); how many major versions the gateway serves at once; the notice before one is dropped; where the specification lives and whether it is published for outside authors.

## 9. Security

- **Authenticate every request** (the mechanism and enrolment are open). A participant credential, if that is chosen, would be random, stored only as a hash at the gateway, scoped to one participant and revocable without touching any other. It is never put in a document or a log, and an adapter keeps it out of argv. RECOMMENDATION
- **Identity from the credential, origin from the gateway.** Neither an adapter nor a message body can name its own sender. CODE (hosts)
- **A narrow namespace.** A participant registers sessions only under itself. The owner enrols exactly the participants intended (one for OpenRig's operator, not one per seat) unless they choose otherwise. RECOMMENDATION
- **Reachability and TLS are open user decisions.** Hosts today use plain HTTP on loopback and a tailnet and TLS elsewhere, and being on a tailnet authorises nothing CODE; whether the participant API follows that, and who may reach it from where, is not decided. A publicly reachable address is not authorisation for an internet-wide listener. OPEN
- **Message text is untrusted input.** A message from another machine can carry instructions meant for the receiving model. The receiving side labels the origin and does not let a message bypass a permission prompt or a gate. This is true of every message today and stays true for adapters.
- **Abuse limits** (message size, rate, sessions per participant) are needed and not chosen. OPEN
- **Who may contact whom is an open user decision.** An earlier answer was given under the deferred A2A design; it is **not carried over** here, and no default is assumed. OPEN

## 10. What an adapter author implements

| Level | Items |
| --- | --- |
| Required | Authenticate with the participant credential. State the contract version and be refused clearly on a mismatch. Register sessions and keep them alive (heartbeat), close cleanly. Send a message with a client message id and return the delivery status as given. Receive an offer, save it durably, answer stored or refused with a reason, and ignore a repeated id. Never report an uncertain outcome as definite. Never put its credential in a log or argv. |
| Should | Reconnect with a back-off and re-register after a drop. Declare a short description and its capabilities honestly. Keep its own table matching gateway message ids to harness-side ids. |
| Optional | Delivery reports after the first answer. Discovery reads. A delegated-work profile, if one is ever specified. |
| Out of scope | Launching or supervising a harness for Ratatoskr. Importing a harness's topology or queues. Making the gateway understand the harness. Search, ranking or model calls in the gateway. Any change to the harness itself. |

Under W2 a minimal adapter is a program that makes authenticated HTTP calls with a JSON client: register one session, send on request, and save what it receives. How large that is depends on the inbound mechanism chosen in section 5. UNVERIFIED

## 11. Scenarios

Two illustrative scenarios, in the diagram below. Neither has been tried; both rest on what the user described. UNVERIFIED throughout.

- **An OpenRig operator adapter.** It runs near OpenRig (any language), enrols as the participant `openrig-main` with one session, `operator`. A managed Codex on another machine sends to `operator@openrig-main`. The gateway offers it to the adapter, which saves it and answers `participant_stored`, then hands it to the exact current operator seat with a supported OpenRig delivery and may report `participant_delivered`. The operator answers through the adapter's outbound tool (its form is open, [section 3a](#ownership)). OpenRig keeps its queues and lifecycle; nothing of it enters the gateway. [ADR-0008](../0008-openrig-operator-integration/index.html) holds the boundary and limits.
- **A Pi-based participant.** A Pi agent runs several agents. An adapter in whatever language suits Pi enrols as `pi-lab` and registers three sessions, `planner`, `coder`, `critic`, each with its own opaque id. Others address `coder@pi-lab`. If `coder` restarts, it registers again, gets a new id, and does not inherit old messages. Pi's actual interfaces were not examined; the adapter's inside is its author's concern. UNVERIFIED

Diagram. Two adapters on the same contract

## 12. How this relates to the other records

| Record | Relation |
| --- | --- |
| ADR-0008 OpenRig operator integration | ADR-0008 states the goal and the boundary (one operator on the network; OpenRig keeps its lifecycle, terminals and queues). It was blocked on "the gateway interface is open". This record is a proposal for that interface , and the user has chosen its wire direction (W2). If it is accepted, the bridge of ADR-0008 is an OpenRig adapter, that is a client of the W2 participant API. ADR-0008 does not depend on this record being accepted : its boundary stands either way, and if another interface is chosen only its wire sections change. ADR-0008 still cannot be built until some interface exists. |
| ADR-0009 Discovery | Independent. Today's discovery lists hosts and sessions. If participants ever exist, the same list can include them, marked as such, using the capabilities they declare. |
| ADR-0005 Host cards | Unchanged. Whether a participant's capability text reuses the card shape is open and not needed for the baseline. |
| A2A deferral | A2A is not the assumed contract. Several ideas first written in the deferred proposal (a participant as an enrolled principal with its own credential; origin written by the gateway; one participant with several sessions) are carried here as proposals, in protocol-neutral words. |

## 13. Decisions and open questions

### The seven decisions, approved 2026-11-08

The user approved all seven recommendations of this record, as the operator relayed them, and asked for implementation on the branch `feat/adapter-integration` with a normal push of that branch and no merge. USER The wording below is the operator's summary, not a quotation of the user.

| # | Decision | Where the build specifies it |
| --- | --- | --- |
| 1 | USER A language-neutral contract with JSON Schemas and conformance examples | Contract section 10; files under docs/spec/participant-api/ |
| 2 | USER LAN and tailnet only, with owner-configured URLs. No public listener | Contract rule 8 and section 2. Updated 2026-11-08: the participant listener now defaults to the host listen address on port 7790 (decision 3 note below); that default stays inside the address class the owner chose, so no public or wider exposure is added |
| 3 | USER HTTPS by default; plain HTTP only as an explicit opt-in, consistent with existing Ratatoskr LAN behavior. Clarified by the user the same day, as the operator relayed: use HTTPS on the tailnet and on the LAN for the participant API, and do not inherit the host listener's plain HTTP on a tailnet; the host protocol stays unchanged. So the participant API has its own listener ( on by default since the user's later instruction, below), HTTPS with the gateway's existing pinned certificate by default, and plain HTTP only with an explicit flag. Loopback stays plain HTTP (the architect's reading, since only tailnet and LAN were named). Cost: an adapter must pin the certificate's fingerprint. | Contract section 2. An earlier architect reading that inherited the host table was withdrawn before any code |
| 3a | USER Default port, 2026-11-08 (as the operator relayed): "It should still listen on port 7790 for participants even if the flag is not explicitly specified." Applied as: without --participant-listen the listener is on at the host --listen IP, port 7790, with the same transport rules (loopback plain; tailnet HTTPS; LAN HTTPS). ARCHITECT LAN (architect ruling, option a): the host's --allow-lan counts as the opt-in for the defaulted address; plain HTTP still needs --participant-insecure-http and the host's --insecure-http is never inherited. --participant-listen off disables the API; a host port of 7790 refuses startup; a bind failure on the default is fatal; startup says the address was defaulted. | Contract section 2 (default address rules) |
| 4 | USER An owner-approved, single-use pairing code issues a revocable credential for one adapter | Contract sections 3, 4 and 11; the existing host pairing is the pattern, with separate tables and a separate credential type |
| 5 | USER A stable participant identity plus unique opaque per-session ids. One participant may register many sessions | Contract section 3; shared name@host namespace with a collision check |
| 6 | USER A long-poll gateway inbox, so adapters need no inbound listener. If the participant is offline, fail at once instead of queueing | Contract section 6, including the bounded in-memory hand-over that is not queueing |
| 7 | USER Any authenticated participant may contact any registered session, with no per-session grants in v1 | Contract rule 7. This is the user's own decision for this interface, not an inherited A2A answer |

### The earlier, finer-grained table

Kept for the record; the decisions above settle the rows marked decided.

| # | Question | Options and drawbacks | Recommendation | Status |
| --- | --- | --- | --- | --- |
| 1 | Define a contract independent of the wire, with schemas and fixtures? | Yes: more up-front writing, but the wire can change without breaking authors. No: the API itself is the contract; faster, but any change breaks every adapter. | Yes | DECIDED (decision 1) |
| 2 | Which wire? | W1 to W7 (section 7) | n/a | CHOSEN: W2 |
| 3 | Network reachability | Loopback or tailnet; the owner's LAN; behind a front end; directly public | n/a | DECIDED (decision 2): LAN and tailnet only |
| 4 | TLS | Required everywhere; as hosts today; owner certificate with a pinned fingerprint | As hosts today | DECIDED (decision 3 and its clarification): HTTPS on tailnet and LAN. An owner-supplied certificate is OPEN , later |
| 5 | Authentication and enrolment | Pairing code; configuration file; self-service with approval | Pairing code | DECIDED (decision 4) |
| 6 | Participant and session identifiers, address form | Shared namespace with a collision check; or a distinct form | Shared namespace | DECIDED (decision 5; the shared namespace was the recommendation approved) |
| 7 | How an inbound message reaches an adapter | I1 to I4 (section 5) | n/a | DECIDED (decision 6): I2 long-poll |
| 8 | The detailed API schemas | Routes, fields, errors, version carrier | n/a | Specified in the implementation contract, UNVERIFIED until built and run |
| 9 | Who may contact whom | All authenticated, or explicit grants | n/a | DECIDED (decision 7) |
| 10 | Delivery reporting in the baseline? | In or optional | Optional | Optional, through the existing report states (contract section 5) |
| 11 | A delegated-work profile | Later, or never | Later | OPEN not in v1 |
| 12 | Where the specification lives | In this repository, or published separately | In this repository first | docs/spec/participant-api/ (architect ruling) |
| 13 | Limits | Sessions per participant, sizes, rates | n/a | Starting values in the contract, UNTESTED guess ; no rate limit in v1 |
| 14 | Build | n/a | n/a | USER authorised on the branch feat/adapter-integration only; commit and normal push of that branch; no merge; no testing |

### As built (2026-11-08, never run)

Implemented on the branch `feat/adapter-integration` against the [implementation contract](../../implementation/participant-api-contract.md); the normative description for adapter authors is the [spec](../../spec/participant-api/README.md) with its schemas and 20 conformance examples. **Nothing has been run.** The code was checked only by `gofmt`, `go vet` and `go build`, and its tests were written, not executed. No external harness is claimed to work. The branch is not merged into `main`.

| Topic | As built | Differs from this page's proposal? |
| --- | --- | --- |
| Wire | W2: eleven routes under /participant/v1 , JSON, a bearer credential, a contract version as the path prefix plus a minor in a response header | No |
| Listener | Its own listener, on by default at the host --listen IP on port 7790 ( --participant-listen ADDR overrides, off disables), on LAN, tailnet or loopback only; on a LAN the host's --allow-lan is the opt-in for the default. HTTPS with the gateway's pinned certificate by default on tailnet and LAN; plain HTTP only with --participant-insecure-http . The host listener and protocol are unchanged | Yes, twice: from the first reading in decision 3 (an earlier plan to share the host listener was withdrawn when the user asked for HTTPS on the tailnet), and the listener is now on by default (the user's port 7790 instruction) |
| Pinning | Two labelled pins are printed: the certificate SHA-256 (normative) and an SPKI key pin for clients that can pin only a key. Stock curl is unsupported against this certificate; a Python recipe is documented, untested | New cost, not foreseen in this page |
| Enrolment | rtk gateway participant pair\|list\|revoke ; a single-use 10-minute code; a rotation on re-pairing; a revoked id stays reserved. A name that is or ever was a host is refused | Details added (the name rules) |
| Identity | Shared name@host namespace; participant sessions in the existing sessions table; a new directory for hosts' wire frames, while the Network and Graph tabs stay host-only | No |
| Results | No new result values. An adapter's "saved" is host_stored ; a refusal is session_gone ; the optional "handed to the harness" is a report state, accepted . Six results in all, including gateway_uncertain | Yes: this page proposed participant_stored , participant_refused and participant_delivered as new words; they are the existing words |
| Inbound | I2: one long-poll inbox per participant, 0 to 20 s, up to 8 offers, one open poll at a time; offline fails at once; a short in-memory hand-over for at most the sender's own 5 s wait, then withdrawn | The hand-over is added; it is not a queue |
| MCP and hooks | No change to the daemon, MCP server, hooks or terminal bridge: a managed session addresses a participant with ratatoskr_send unchanged | No (section 3a) |

**Reference adapter.** A standard-library-only Python program, [`integrations/participant-reference-py/`](../../../integrations/participant-reference-py/README.md), shows the contract is not Go-specific. It pins the certificate SHA-256 before sending any byte. Never run.

**Known gaps,** all untested: a command-line revoke pushes no directory update by itself; liveness decays by silence; a poll answer that fails to write leaves its offers uncertain by design; no rate limit; no owner-supplied certificate; migration `0003` and the second listener have never run. The test steps are [scenario 7](../../testing/scenario-7-participant-api/README.md).

- **Not examined:** OpenRig's and Pi's source and interfaces; whether `rig send` reaches the intended seat reliably; the code of the current host protocol beyond its contract document; how the Network tab should show participants.
- **Not designed:** a task profile, a rate limit, a tailnet TLS mode, and anything beyond the first delivery. The routes and the enrolment commands are in the implementation contract.

## Sources

- [`docs/implementation/participant-api-contract.md`](../../implementation/participant-api-contract.md) (the implementation contract for the approved decisions); [`docs/implementation/cross-machine-contract.md`](../../implementation/cross-machine-contract.md) (protocol, identity and the send results) and [`internal/server/mcp.go`](../../../internal/server/mcp.go) (the send tool).
