---
title: How agents on different machines should message each other
status: Accepted
date: '2026-11-05'
summary: ARCHITECTURE DECISION RECORD 0002
---

# How agents on different machines should message each other

ARCHITECTURE DECISION RECORD 0002

# How agents on different machines should message each other

The options for connecting Claude Code on a Mac to Codex on a server, what each one costs, and the choices that only the user can make.

Status
:   **Accepted for implementation, 2026-11-05. Direct LAN opt-ins added 2026-11-06. The user reports successful testing by hand, 2026-11-06.** USER "Ok please begin implementation now, remember to update the main readme with testing instructions". The [implementation contract](../../implementation/cross-machine-contract.md) sets defaults for the open items below, which the user can overrule.

Written
:   2026-11-05, by the architect, at the user's request. Updated the same day as the user made decisions.

Source inspected
:   Commit `79ee72a`. Line numbers refer to that commit.

Tests
:   **Nothing here has been run.** No link, tailnet or SSH connection was tried ([GR-3](../../architecture/ground-rules.md)).

**How to read the labels.**
USER the user decided or reported it.
CODE read in the source, not seen running.
DOCS read in a vendor's public docs on 2026-11-05.
PROPOSAL the architect's suggestion or reasoning.
UNVERIFIED an assumption nobody has checked.

The interactive parts of this page have been reviewed as source only and have never been opened in a browser. All the content is plain HTML, so with JavaScript off every panel and step is simply shown in full.

## 1. Where this stands

**The selected direction:** agents message through a central gateway on your tailnet, and a send fails straight away if the other host can't be reached. Each machine's runtime still decides when a message is safe to paste. The user authorized building it on 2026-11-05. It's now built, and **the user reports that it works in their own testing.** The [README](../../../README.md#cross-machine-messaging) has the commands and test steps.

| Evidence, 2026-11-06 | What it doesn't establish |
| --- | --- |
| USER "Ok, I tested the cross-machine functionality of ratatoskr and it all works as expected." This is the user's own testing by hand. The team ran nothing. | Which setup, platforms or transport were used. Whether each failure result , a certificate mismatch or a machine really sleeping was tried. That any automated test passes: none has run. So the failure results and timeouts below remain design until someone confirms them. |

| The user's decision, 2026-11-05 unless dated | What it selects | What it doesn't mean |
| --- | --- | --- |
| USER "Central view of all messages required, yes." | Every Ratatoskr-routed message goes through the gateway in a connected deployment, including messages between two agents on one host. No hidden local bypass. | Visibility into reasoning, file access, other tools or channels outside Ratatoskr. |
| USER "Tailnet and pairing is enough." | The network and trust approach for this phase. Pairing binds a runtime's identity. Being on the tailnet doesn't by itself authorize anything. | A public gateway, multi-user enrolment, a custom PKI or a separate identity service. It also doesn't change any tailnet policy or promise isolation between processes on a machine. |
| USER 2026-11-06: "Ok please add the opt-in option, add an additional opt-in to use only in http" | Two separate opt-ins for reaching a gateway directly on a LAN, without Tailscale: --allow-lan , which uses HTTPS, and --insecure-http on top of it. See Direct LAN . | A public gateway, or plaintext by default. Tailscale stays the default path. |
| USER "If other host is unreachable, fail immediately." | No waiting for reconnect, no retry window and no store-and-forward delivery. No queued message is kept for a later session. | That an online agent never waits. A busy, drafting or approval-blocked agent on a reachable host still uses its local hold. |
| USER "Full message bodies please, I will work on optimising space storage later." | The gateway stores full bodies with routing and delivery details, for each request that reaches it. | A retention period or deletion policy. Those are undecided, and the hosts' local 30-day limit doesn't carry over. |
| USER "for this ADR, I think it is worthwhile to propose the runtime and gateway be different." | Gateway and runtime are proposed as separately deployable components. | A rule that they're always on separate machines or in separate OS processes. |
| USER "Ok let's go with one binary with different startup commands" | Ratatoskr ships one Go binary, rtk , with separate gateway and runtime startup commands. The two can run on different machines. The intended forms are rtk gateway and rtk runtime . | That every command and failure case has been checked. See the evidence above for what the user's testing does and doesn't establish. |

### What this gives you

- One place to read every message that reached the gateway, including ones that failed.
- A clear answer at send time in the common cases, so a model isn't left assuming a message will arrive.
- No queued message landing later in a session that has moved on.
- Less retry and reconnect code than the earlier design.

### What it costs you

- **If the gateway is unreachable, no connected agent can message another,** even on the same machine, and those attempts stay out of the central view.
- **Closing your laptop makes replies to it fail.** Their text stays readable at the gateway, but they aren't delivered when you return.
- A brief network drop shows up as a failed or uncertain message, and someone has to send again.
- The gateway is a new, sensitive service to run. A compromised one can read stored messages and inject prompts into connected agents.

**Still open:** see [section 5](#questions).

## 1a. The selected direction: a central gateway

USER On 2026-11-05 the user said: "I am thinking that it would make more sense to have a central gateway, claude and codex sessions talk to each other through that gateway. That way, the gateway sees all communication between sessions/agents."

The user then confirmed the central view is required. PROPOSAL The shape proposed here is the small form of option B: one owner, one self-hosted gateway and no broker. [Section 1b](#separation) covers how it's deployed and packaged.

**Decided requirement.** USER 2026-11-05: "Full message bodies please, I will work on optimising space storage later."

A gateway stores full message bodies plus routing and delivery metadata, not metadata only. Storage optimization is deferred. **How long the gateway keeps messages, and whether it ever deletes them, is not decided.** This doesn't select the gateway itself or any other proposal here.

Mac: runtime

Claude

rtkMCP, hooks, gate, paste, local history

Gateway

Directory and routing

Message ledgerand the central view

Another host: runtime

rtkMCP, hooks, gate, paste, local history

Codex

Hosts dial out to the gateway. Every Ratatoskr message goes through it, including messages between two agents on one host.

### Visibility and authority

### Sees

- Messages sent through `ratatoskr_send`, stored with full bodies USER
- Sender, recipient, route and time
- Delivery status reported by each host, including failures recorded at the gateway

### Doesn't see

- Model reasoning
- Local tool calls, their output, and files
- Terminal contents and approval prompts
- Agents talking some other way, such as a shared file, a shell command or SSH
- A send that never reached it. That stays in the sending host's local record.
- Hook data, which can carry your prompt CODE [`internal/server/server.go:41` `hook payload`](../../../internal/server/server.go#L41)

| Level | What it means | Proposed |
| --- | --- | --- |
| Observe | See messages | Yes. This is the purpose. |
| Route | Decide where messages go | Yes. It's how the gateway sees everything. |
| Control | Pause, block, apply a loop budget | Later, if wanted. A shared budget would fix the per-host reset problem in section 9. |
| Approve | Answer permission prompts | Never. Prompts stay in the agent's own window. |

### Gateway and host responsibilities

|  | Gateway | Runtime on each host |
| --- | --- | --- |
| Owns | Agent directory, routing, order per recipient, durable ledger, central view, pairing and revocation | MCP endpoints, hooks, busy/approval/draft gate, the paste, local delivery history, a local record of each send |
| Never does | Paste, read hooks, decide an agent is ready, answer prompts, infer that a model acted | Decide routing, or accept a message from anywhere but the gateway |
| Its records | The authority on acceptance, order and route. A host's delivery report is stored as that host's report. | The authority on what it wrote to the PTY. Recorded before the write, so the same ID can't be pasted twice after a crash. |
| Credential | Holds the paired runtime list | One gateway credential, held in rtk and never given to the harnesses. MCP tokens stay local. |

**The database files aren't synced.** Hosts and the gateway exchange individual messages and events. For this phase the network is the tailnet, and pairing is what identifies a runtime.

### Each confirmation means something different

Sender records the attempt**Gateway stored**
in the ledger**Host stored**
at the recipientRecipient's gate may hold it**Pasted****Accepted**
by the harnessModel acted?
Never proven

It's **not exactly-once.** Nothing is retried automatically, and message IDs only stop the same network attempt being applied twice. They can't catch a model that decides to send again, because that's a new message with a new ID. [Section 7](#failures) walks through each failure.

### The gateway is unreachable

Agents keep workingSends fail at once: `gateway_unreachable`Recorded on the sending host only

This includes two agents on the same machine in a connected deployment. Using a local shortcut instead would make the central view incomplete, so there isn't one.

Nothing is resent when the gateway returns. If the gateway's disk is lost, its ledger is gone, but each host still has its own history.

If the gateway shares a machine with an agent, an outage there takes both down together. On its own machine, its outages are independent of either agent, so it adds a failure the agents wouldn't otherwise have. [Section 1b](#sep-costs) compares these.

### What it costs compared with option A

- **Bigger target.** A compromised gateway can read all stored messages and inject prompts into every connected agent. It still can't answer prompts or bypass a host's gate.
- **Plaintext on the gateway.** Reading messages there is the purpose, so end-to-end encryption would defeat it. Any secret an agent sends is stored centrally, which needs file permissions and backup rules. With full bodies and no deletion policy yet, the ledger keeps growing, and any secret stays in it until a policy or a person removes it.
- **A single point of failure** for all connected messaging, and a service to update and monitor.
- **Largest code change.** `send` checks recipient, budget and `reply_to` against local state, and that has to split between host and gateway. CODE [`internal/router/send.go:75` `send`](../../../internal/router/send.go#L75)
- **Same-host messages gain a dependency** on something that works locally today.
- **One view of messages, not one terminal.** Prompts stay in each host's window. Streaming terminals through the gateway would give it your keystrokes, and the architect would keep that out.

**With immediate failure, the gateway's main benefit is the central view.** A gateway could also have held messages while a host was away, but that was not selected.

### Unresolved

The full list is in [section 5](#questions).

## 1b. Proposed: gateway and runtime as separate components

USER 2026-11-05, after discussing Codex on a third Ubuntu server: "Ok in the case, for this ADR, I think it is worthwhile to propose the runtime and gateway be different."

**What this sets:** the proposal treats them as distinct components that can be deployed independently, and the gateway needn't share a machine with any harness or runtime. **What it doesn't set:** authority to build, or a rule that they must always be separate processes or machines. The user later chose one binary with separate startup commands.

### Who does what

|  | Gateway | Runtime |
| --- | --- | --- |
| Owns | Runtime pairing and authentication, session directory, routing, the central ledger of full messages, delivery reports | Harness lifecycle, PTYs, MCP endpoint, hooks, busy/draft/permission gate, local inbox, send record and duplicate check, the actual delivery |
| Credentials | Knows paired runtimes. Never holds harness logins or MCP tokens. | Holds its gateway credential, which is separate from each agent's local MCP token. Agents never get the gateway credential. |
| Can't | Write to a PTY, read hooks, decide an agent is ready, or approve a prompt | Claim to be another host, or route around the gateway in a connected run |
| Stays local | Hook payloads, MCP tokens, approval prompts and terminal contents never reach the gateway. |  |

### Scenario: Claude on a Mac, gateway on Ubuntu A, Codex on Ubuntu B

**None of this exists.** Each dashed box is one machine. Everything inside a box is local, and only the arrows between boxes cross the network. Step through to see which parts are involved.

Mac

Claudelocal MCP token, local hooks

RuntimePTY, gate, inbox, send record

to gateway

from gateway

Mac dials out

Ubuntu A

Gatewaydirectory, routing, ledgerno harness, no PTY

to Ubuntu B

to gateway

Ubuntu B dials out

Ubuntu B

RuntimePTY, gate, inbox, send record

Codexlocal MCP token, local hooks

1. All three machines are on your tailnet. You start `rtk gateway` on Ubuntu A and `rtk runtime` on the other two, using the same binary. You create a one-time code on the gateway and use it on each machine. The gateway records `mac` and `ubuntu-b`, and each runtime keeps its credential outside the repo. Ubuntu A needs no harness, and neither harness needs a login there.
2. The runtime launches the harness in a PTY it owns, with a local MCP token and hooks.

   **A Codex you started separately can't simply join.** Delivery needs the PTY, and the MCP and hook setup, that the launcher provides. Attaching to one would be its own feature. CODE [`internal/pane/pane.go:188` `exec.Command`](../../../internal/pane/pane.go#L188)
3. Directory: **claude@mac** · **codex@ubuntu-b**

   Each runtime opens a long-lived connection **outward** across the tailnet. The gateway never dials a runtime, and runtimes need no listening port. The gateway takes the host name from the pairing, so `ubuntu-b` can't register as `mac`. It gives each session its own ID, so a later restart counts as a new session under the same name.
4. Mac: **sending** · Gateway: **no row** · Ubuntu B: **no row**

   Claude calls `ratatoskr_send` with `to: codex@ubuntu-b`. It's authenticated by Claude's local token, and that token never leaves the Mac. The runtime records the attempt, then forwards it. The tool call waits for a short, bounded time for the result. That's a change from today, when it returns as soon as the message is accepted locally.
5. Mac: **sending** · Gateway: **gateway\_stored** · Ubuntu B: **no row**

   The gateway stores the full body with its routing details, then looks up the session. If the host isn't connected, or the session has ended, the send fails here, and the failure stays in the ledger. [Section 7](#failures) shows those cases.
6. Mac: **host\_stored** · Gateway: **host\_stored** · Ubuntu B: **queued**

   The gateway offers it once, over the connection Ubuntu B already opened. It has no way to write to Codex's terminal. Ubuntu B saves the message, ignoring any ID it already has, and confirms. Only now does the tool call return success, meaning "the recipient's host has it", not "delivered".
7. Ubuntu B: **held, pasted, accepted** · Gateway and Mac: **accepted (reported)**

   Codex's own hooks decide when it's safe. **Holding here isn't an offline queue.** The host is reachable, and the agent is busy, waiting on approval or has your draft in progress. The gateway and the Mac record each state as Ubuntu B's report. Hook payloads stay on Ubuntu B. `accepted` still doesn't mean the model acted.
8. Ubuntu B agent: **needs\_you**

   You answer in Ubuntu B's window. The gateway could show a status, but nothing it sends can answer the prompt. Whether it shows that status is still open, and so is one window versus one per host.
9. Ubuntu B: **host\_stored** · Gateway: **host\_stored** · Mac: **held, pasted, accepted**

   Codex sends to `claude@mac` with a `reply_to`. Ubuntu B and the Mac never connect directly. They don't even need to reach each other.
10. Ubuntu B: **destination\_unreachable** · Gateway: **destination\_unreachable**, body kept · Mac: **no row**

    The gateway records the reply and tells Codex straight away that it failed. **It isn't delivered when the Mac wakes.** The Mac's runtime reconnects for future messages. You can read the reply at the gateway, or Codex can send it again.

    **Unavoidable ambiguity:** just after the Mac sleeps, its connection can still look alive. The offer then gets no confirmation, and the result is `delivery_uncertain`, not a clean failure. UNVERIFIED Sleep behaviour hasn't been tested.

### Deployment options and packaging

These are separate choices. **Where components run** is still proposed. **How they're packaged** is decided: one binary.

### Gateway on its own machine

The scenario above. The ledger stays up if either agent's machine goes down, and no harness runs beside the stored messages. **Drawback:** one more machine to keep running, and its outage is unrelated to the agents' machines.

### Gateway beside a runtime

For example, gateway and Codex both on one Ubuntu server, and Claude on the Mac. Still two components, and the runtime connects to its gateway the same way. **Benefit:** no extra machine. **Drawback:** agents on that machine run beside the ledger, so a compromised agent there is close to all stored messages. Separate OS users would reduce that.

### Everything on one machine

Two choices. **Local mode:** no gateway, working as `rtk` does today. **Connected mode with a gateway on the same machine:** gives the central view, with the same contract as the other deployments. Connected versus local mode remains an open choice.

### One binary, with separate startup commands SELECTED

USER "Ok let's go with one binary with different startup commands". Install the same `rtk` on each machine, and the command decides its role:

```
rtk gateway    # intended form: directory, routing, ledger
rtk runtime    # intended form: harnesses, PTYs, gate, delivery
```

**Written since this record's inspected commit.** The user has since reported successful testing by hand. CODE At that commit, `rtk` only started the two-agent TUI, or printed its version or help. [`cmd/rtk/main.go:32` `--version`](../../../cmd/rtk/main.go#L32) [`cmd/rtk/main.go:43` `app.Run`](../../../cmd/rtk/main.go#L43)

**Drawbacks:** a gateway-only machine carries TUI and harness code it never runs. One binary reduces version mixes but doesn't remove them, because machines can still be upgraded at different times, so the version check stays necessary.

**The comparison, kept as history:**

| Packaging | Benefit | Drawback |
| --- | --- | --- |
| One binary, with a subcommand such as rtk gateway SELECTED | One thing to build and install, and fewer version mixes | A gateway-only machine carries TUI and harness code it never runs |
| Two binaries from one Go module | Smaller gateway install, and a clearer boundary | Two release artifacts; more chance of mismatched versions |
| Separate repositories | Fully independent release schedules | Not worth it for one owner: the protocol would change across repos |

PROPOSAL Gateway code shouldn't import the pane, TUI or harness packages. That keeps the two components independent inside one binary, and it makes a later split possible.

### What separation costs and gains

| Concern | Cost | Gain |
| --- | --- | --- |
| Availability | Every send needs the sender, the gateway and the recipient's host all up at that moment, because nothing is held for later. A dedicated gateway adds an outage unrelated to either agent. | Restarting the gateway doesn't stop agents, which just reconnect. Sends during the restart fail. |
| Privacy | Another machine holds every body in plaintext, with its own admins and backups. A message can exist on three machines. | The ledger can sit apart from agents that run tools. The gateway holds no harness logins. |
| Storage | The gateway's disk grows with full bodies. Retention is undecided, so the gateway can outlive the hosts' 30-day local history. | Storage planning affects only one machine. Storage optimization is deferred, as decided. |
| Upgrades and versions | Gateway and runtimes will sometimes run different versions, so they need a version check and a defined overlap. Upgrading a runtime ends its agents today, because they live in its process. | A gateway can be upgraded on its own. |
| Protocol maintenance | The runtime-to-gateway link becomes a contract to version, document and test against older versions. It's a permanent cost. | A clear contract, which later permits other runtimes or deployments. |
| Setup | Pairing, hostnames and tailnet access on every machine. | Runtimes only dial out, so they need no inbound ports. Only the gateway listens, and only on the tailnet. |

One window versus one per host is still separate. A gateway gives one view of messages, not one terminal.

## 2. What is already true

| Fact | Why it matters here | Basis |
| --- | --- | --- |
| Single machine first, then cross-machine as the next step. macOS and Ubuntu. | This is the work the record plans. | USER Design decisions 4 and 5 |
| The Mac and server reach each other over Tailscale. A direct link was recorded as "the likely starting point". | The network exists. No link design was selected. The team hasn't confirmed reachability or read the tailnet's policy. | USER reported; UNVERIFIED this round |
| Each host has one database, and they aren't synced. Prompts stay on the machine running the agent. | Every option must keep message history per host and leave approvals local, unless the user decides otherwise. | Design section 9, decision 3 and section 14 |
| The server listens only on loopback, and also receives hook events on that same port. | It can't be exposed as it is. A remote peer could forge an agent's readiness. | CODE internal/server/server.go:46 loopbackAddr :193 routes |
| A paste writes to a local PTY. | Only a process on the same host can type into an agent. Each host needs its own Ratatoskr process. | CODE internal/pane/pane.go:402 Paste |
| After a crash or quit, unfinished messages become interrupted and nothing is resent. | A pasted message mustn't be sent again automatically. | CODE internal/store/recover.go:25 never resends |

## 3. Message delivery and terminal hosting are separate problems

**Message delivery** gets a message to the `rtk` on the other host, which applies its own gate and pastes. **Terminal hosting** decides where you see and type into the remote agent. Options A, B and C below all answer the first. The choice below answers the second, and it can change the first.

### Native terminal on the server

Mac: your terminal

Claude panertk on the Mac

messages only

Server: your SSH + tmux terminal

Codex panertk on the server

You run `ssh`, then `tmux`, then `rtk`. Prompts appear in that window, and you answer them there. No new terminal code is needed, and the link never carries keystrokes.

**Drawback:** two windows, and you have to notice what's happening in each.

### Remote PTY streamed into one local UI

Mac: one rtk window

Claude pane

Codex panea local view of a remote PTY

messages

PTY output

your keystrokes

Server: worker, no window

Codex PTYheld by a new rtk worker

A worker on the server holds Codex's PTY and streams output, input and resize events. This looks the most like today's `rtk`.

**Drawbacks:** the link carries keystrokes, including answers to approval prompts, so a compromised link means commands run on the server. You'd need a worker that outlives disconnects, screen resync on reconnect, and keyboard behaviour that stays correct over latency. It can be added after message delivery works.

### Local UI controls a remote worker, with no terminal

Mac

Status viewno Codex screen

commands

Server

Codex, unattended

**Not recommended.** PROPOSAL Approval prompts would have nowhere to appear, unless the harness is run with approvals turned down or prompts are relayed. Both change the rule that you approve in the agent's own window.

## 4. The options

**History.** This comparison came before the user's decisions, so where it mentions retries or holding messages, those aren't the selected behaviour. B's routing role is the direction selected. The first preliminary recommendation was A, and it would still be the smallest choice if a central view weren't needed.

SSH and Tailscale are transports, not delivery designs. A could run through an SSH tunnel, and B could run over a tailnet. The real difference is **who routes messages**.

### A. Each host runs rtk, and the two talk directly NOT SELECTED: NO CENTRAL VIEW

Mac

Claude

rtkgate, outbox, database

message

confirm + status

tailnet, either side can start

Server

rtkgate, outbox, database

Codex

**Good for:** one person's two or three machines. No third party, and no service to keep running.

**Drawbacks:**

- We own reconnect, retries, duplicate handling and ordering, permanently.
- Nothing moves while either `rtk` is down.
- Peer configuration grows with each host. Past a few hosts it's the wrong shape.
- Each host gets a new listening port, which needs careful authentication.
- Until `rtk` is split into a daemon and a TUI, the server's agent relies on tmux to survive an SSH drop.

### B. Each host connects to a central router SELECTED DIRECTION

Section 1a describes this option in more detail, as a gateway.

Mac

Claude

rtkgate stays here

Always-on router

Directory, enrolmentoptional message storage

Server

rtkgate stays here

Codex

**Good for:** many hosts, several owners, or holding messages while a host is away. Hosts only dial out, so NAT needs no special handling.

**Drawbacks:**

- A service to deploy, update, back up and monitor. It's the biggest build here.
- Router down means all cross-host messaging is down.
- The router sees message bodies, unless we add end-to-end encryption.
- Enrolment and revocation have to be built before it's safe.
- It adds nothing NAT-related for you, because Tailscale already connects these hosts.

**On two hosts,** B mostly becomes A with the server acting as hub, and the server's outage takes the link with it.

**A broker such as NATS** is a form of B. DOCS JetStream describes at-least-once delivery and a two-minute default duplicate window, with a retry after that window stored as a second copy. It could replace our transport retries. It can't replace the recipient's gate or its report of what happened, and it's one more service. I wouldn't add it for two hosts.

### C. The local rtk starts a remote companion over SSH NOT SELECTED

Mac: main rtk

Claude

rtkstarts and supervises

one SSH connection

only the Mac can start it

Server: companion

rtk companiongate stays here

Codex

**Good for:** one command on the Mac, no new port, and existing SSH access. It's the natural base for the one-window design in section 3.

**Drawbacks:**

- Only the Mac can start the connection, so the server can't reach a Mac that hasn't connected.
- DOCS The OpenSSH manual pages read describe no automatic reconnect for a dropped tunnel, so `rtk` must supervise and restart it. `ExitOnForwardFailure` defaults to `no`.
- The companion must survive that drop, or Codex dies with it. That needs a detached process, which is a bigger change to today's `rtk` than it sounds.
- The credential is shell access to the server. That's simple, but it's far more power than sending a message needs.
- Where is Codex's terminal? Without PTY streaming, you'd still need a second window to answer its prompts.

### Full comparison

Effort is a rough estimate from reading the code, not a measurement. All behaviour here is proposed and untested.

|  | A. Peer rtks | B. Central router | C. SSH companion |
| --- | --- | --- | --- |
| Experience | One window per host | One window per host, plus a service | One command; one window only if PTY streaming is added |
| Setup | Install on both, pair once, name the peer | All of A, plus deploy and enrol | Install on the server, name the SSH host |
| Single host or coordinated | Coordinated hosts: start each | Coordinated, through the router | Single controlling host |
| Connections, ports, NAT | One listener on the tailnet; Tailscale handles NAT UNVERIFIED | Outbound from hosts; router needs an open port | Only SSH; Mac must reach the server |
| Who can start a connection | Either side | Each host, to the router | Only the Mac |
| Authentication | Pairing, per pair of hosts | Enrolment at the router | SSH login |
| Addressing and discovery | Peer list, codex@server | Router directory | Implicit: the one companion |
| Offline and restarts | Sender keeps and retries | Router can hold, if it has storage | Sends fail until rtk reconnects |
| Storage, dedup, confirmations | Outbox on sender, dedup on recipient | The same, plus router storage to reason about | Same as A, with an ordered stream |
| Order | Per sender and recipient | Per sender and recipient, if the router keeps it | Stream order, until a reconnect |
| Network partition | Each host keeps working; messaging pauses | A host cut from the router is isolated, even if the other host is reachable | The Mac loses the server; the companion must keep Codex alive |
| Encryption and trust | WireGuard, plus pairing inside it | TLS to the router, and the router itself is trusted | SSH's encryption and host keys |
| Privacy | Only the two hosts hold bodies | Router may hold bodies | Only the two hosts hold bodies |
| Failure isolation | Good | Single shared point of failure | Depends on the companion's lifetime |
| Permission prompts | In that host's window | In that host's window | In a second window, or over streaming, which raises the link's risk |
| Scale | 2 or 3 hosts | Many hosts or owners | One controller, a few workers |
| Code changed | Medium | Largest | Medium for messages; large with streaming |

## 5. Decisions and what's still open

Packaging is also decided: [one binary](#deploy). The first three questions below are **answered**, and the chooser starts on those answers. Change them only to see what a different choice would have meant. It records nothing.

Central view of all messages Needed (selected)Not needed
Network and trust Tailnet and pairing (selected)Other people's agents too
When the other host is unreachable Fail immediately (selected)Retry briefly, then reportHold for hours
Windows Not answeredA terminal per hostOne rtk window on the Mac

**A central gateway on the tailnet, with pairing.** Sends fail immediately. Windows are still open.

| Question | Answer | What follows |
| --- | --- | --- |
| Central view of all messages? | SELECTED Needed | A central gateway, including for same-host messages in a connected deployment. |
| Whose machines, and what's the trust model? | SELECTED Tailnet and pairing | No public gateway, multi-user enrolment, custom PKI or identity service in this phase. Direct LAN was added later as an opt-in. |
| What if the other host is unreachable? | SELECTED Fail immediately | No retry window or later delivery. Section 7 defines the results. |
| One window or one per host? | A terminal per host | Open. Smallest, and the link carries only messages. |
| Both agents in one rtk window | Open. Needs PTY streaming, a much larger and riskier build, because the link carries keystrokes. |  |

### Still open

To let work continue, the architect set a default for several of these in the [implementation contract](../../implementation/cross-machine-contract.md). They aren't the user's decisions, and the user can overrule them.

| Question | Architect's suggestion, not decided |
| --- | --- |
| One window or one per host | One per host first. |
| What plain rtk does once rtk runtime exists, and how connected and local modes are chosen | Plain rtk stays the local two-agent mode, outside the central view. rtk runtime is always connected. Nothing is ever mixed within a run. |
| How long the gateway keeps messages, and when they're deleted | Deferred by the user. Neither automatic deletion nor keeping everything forever is authorized. Today's 30-day limit applies only to each host's local database. CODE internal/app/app.go:30 retention |
| Where the gateway runs | Any always-on machine on the tailnet. It needn't host a runtime. Whether the user's machines are always on hasn't been checked. |
| Whether attempts that never reached the gateway are uploaded later, as records only | Not at first. See "Gateway unreachable" in section 7 . |
| Whether the gateway shows that an agent needs approval | A status only, if wanted. It can't answer the prompt. |
| How long a send waits for its result, and how quickly a dead connection is noticed | Short and fixed. The values need real measurements, which GR-3 currently blocks. |
| How a sending model learns of failures after its tool call returned | Show them in the central view and the TUI first. |
| Whether the loop budget moves to the gateway | Possibly later. See section 9 . |

UNVERIFIED The team still hasn't read the tailnet's policy or confirmed that the machines can reach each other. Selecting "tailnet and pairing" doesn't change that policy.

## 6. History: option A walkthrough, not selected

This shows the earlier peer-to-peer design with retries. It's kept for comparison and **doesn't describe the selected direction.** The current walkthrough is in [section 1b](#three).

Show the option A walkthrough

This walks through option A as proposed. **None of this exists.** The existing parts are the local MCP call, the gate and the paste, described in [ADR-0001](../0001-mcp-agent-messaging/index.html). The state names `outbound`, `peer_stored` and `link_unknown` are new proposals.

Mac: your terminal

Claude

rtk on the Macrouter, outbox, gate, database

message to server

message to Mac

each confirmed by the receiver, over the tailnet

Server: SSH + tmux terminal

rtk on the serverrouter, outbox, gate, database

Codex

1. You run `rtk` on each host. They've paired once, so each trusts the other's key. Each announces its current run and agents, so the Mac knows `codex@server` exists.

   Today `rtk` always starts both harnesses, and an agent's list of peers is fixed at launch, so both need to change.
   CODE [`internal/app/app.go:42` `"claude"`](../../../internal/app/app.go#L42) [`internal/server/mcp.go:95` `instructions`](../../../internal/server/mcp.go#L95)
2. Mac: **outbound** · Server: **no row**

   Claude calls `ratatoskr_send` with `to: codex@server`. That's still a local MCP call with a local token. The Mac saves the message before anything crosses the network, then returns its ID to Claude. That return means "accepted for sending", not "delivered".
3. Mac: **outbound** · Server: **no row**

   The Mac sends the oldest unconfirmed message for that peer, one at a time, which keeps the order simple. The server checks that the caller holds a paired key and that the message is meant for its current run. A new listener handles this. It has no route to `/mcp` or `/hook`.
4. Mac: **peer\_stored** · Server: **queued**

   The server inserts the row, then confirms. If the same ID arrives again, it confirms again and does nothing else. `messages.id` is already unique, which suits this.
   CODE [`internal/store/migrations/0001_init.sql:22` `UNIQUE`](../../../internal/store/migrations/0001_init.sql#L22)
5. Mac: **peer\_stored** · Server: **held, then pasted**

   The server's existing gate looks at Codex's own hooks. If Codex is busy, or you're typing in its pane, the message waits. The Mac can't tell the server that Codex is ready. When it's safe, the server pastes the message, with `claude@mac` named as the sender.
6. Mac: **accepted** (reported) · Server: **accepted**

   The server reports each state change to the Mac, and resends the latest state after a reconnect. On the Mac this is only a display of what the server reported. `accepted` still doesn't mean the model acted on it.
7. Server agent: **needs\_you**

   The prompt appears in the server's window, and you answer it there. The link never carries the answer. Whether the Mac should show "Codex needs you on server" is an open question. Nothing on the link could answer it.
8. Server: **outbound** · Mac: **no row for the reply**

   Codex calls `ratatoskr_send` with `to: claude@mac` and a `reply_to`. Today `send` refuses a `reply_to` it can't find in this run. It passes here because the server now holds its own copy of Claude's message.
   CODE [`internal/router/send.go:110` `MessageExists`](../../../internal/router/send.go#L110)
9. Server: **accepted** (reported) · Mac: **accepted**

   The same steps run in reverse, and the Mac's gate uses Claude's hooks. If you're typing in Claude's pane, the reply waits. Round trip complete, with a copy of each message on both hosts and no shared database.

## 7. Scenarios: what happens when something can't be reached

**The rule:** nothing is retried automatically, and nothing is held for a host that's away. **Certain failures say so, and uncertain ones say that instead,** because after a timeout nobody can honestly say a message didn't arrive. All of this is proposed and untested. The status names are proposals.

| Status | What it means | Could it still be delivered? | In the central view? |
| --- | --- | --- | --- |
| gateway_unreachable | The runtime had no connection to the gateway, so it sent nothing | No | No, sending host only |
| gateway_uncertain | The runtime sent it, and the gateway didn't answer in time | Yes | Possibly |
| destination_unreachable | The gateway has it, and the destination host had no live connection. It was never offered | No | Yes, as a failure with its full body |
| session_gone | The destination host is connected, but that session has ended. It isn't given to a new session | No | Yes, as a failure with its full body |
| delivery_uncertain | The gateway offered it, and the host didn't confirm in time | Yes | Yes. A late report can correct it |
| host_stored , then held | The host has it, and its gate is waiting for a safe moment. Not a failure | Yes, that's the normal path | Yes |

After that, today's states still apply: `pasted`, `accepted`, `unconfirmed`, `failed` and `interrupted`.

### The gateway is unreachable when Claude sends

No gateway connectionTool returns `gateway_unreachable`Local record only

This also applies between two agents on one machine.

**Where two decisions meet:** a message that never reached the gateway can't be in its view. So the central view covers every message that reached the gateway, not every attempt. These attempts are local records, and they're never delivered. Uploading them later as records only is an open choice.

### The gateway doesn't answer in time

Sent to the gatewayNo answerTool returns `gateway_uncertain`

The gateway may have stored it and may still deliver it, so the result can't say "failed". The runtime doesn't resend it. When it reconnects it can ask about that ID and correct its record.

### The destination host is away

Gateway stores the bodyNo live connection for that host`destination_unreachable`, returned to the sender

The stored copy is a **failure record, not a queued delivery.** When the host returns, nothing is delivered. This covers a closed laptop, a stopped `rtk`, and a dropped SSH connection if `rtk` wasn't in tmux. With tmux, `rtk` keeps running and messages still flow, though a prompt can sit unwatched.

### The session has ended

Host connected, in a new runName matches, session ID doesn't`session_gone`

A sender that addressed the old session gets this result, because a new session has none of the earlier conversation. PROPOSAL A new message to `codex@ubuntu-b` reaches the current session, as a deliberate new send. A `reply_to` doesn't carry over to the new session.

### The host is fine, but the agent can't take it yet

Tool returns success: `host_stored``held`: busy, approval or draft`pasted` when safe

This isn't "unreachable", so immediate failure doesn't apply. It can take a long time if a prompt is waiting for you. The message belongs to that session, and it ends `interrupted` if the session ends first.

### The offer gets no confirmation: the ambiguity that can't be removed

Gateway offers the messageNo confirmation in timeTool returns `delivery_uncertain`

Host did save itGate pastes itLate report corrects the ledger

The gateway can't tell a host that never received it from one whose confirmation was lost. So it says it doesn't know, and it doesn't offer again.

**The duplicate IDs can't catch:** if Claude sends again after seeing `delivery_uncertain`, that's a new message with a new ID, and Codex can receive both. The wording of the result can warn the model, but it can't prevent this.

### The host loses the gateway while holding a message

`held` on the hostGateway connection lost`pasted` when safeStatus sent on reconnect

PROPOSAL The host already has the message, so its gate carries on. Status reports are resent after a reconnect, but messages never are. So the gateway has the body straight away, and it learns the delivery state late.

### The recipient's runtime crashes during a paste

Saved as `delivering` before the writeCrashRestart: `interrupted`Report reaches the gateway

It isn't re-pasted, because nobody knows whether Codex got it. **Immediate failure doesn't remove this record.** The inbox, its duplicate check and the record made before writing are what prevent a double paste, and today's code already has the unique ID and this state.
CODE [`internal/store/migrations/0001_init.sql:22` `UNIQUE`](../../../internal/store/migrations/0001_init.sql#L22) [`internal/store/recover.go:25` `never resends`](../../../internal/store/recover.go#L25)

Codex died with the runtime, so messages for that session now return `session_gone`.

## 8. Trust boundaries and threats

An incoming message becomes typed input to an agent that can run tools. So the link is a sensitive interface, even though it never carries approvals.

Trust: this host only

MCP tokens, hooks, gate, panes, promptsnever exposed to a peer

untrusted peer input

checked at the receiver

Crosses the link

Message, confirmation, statusnothing else

| What Tailscale can establish | What Ratatoskr must still establish |
| --- | --- |
| DOCS Which node, and which user or tags own it, through WhoIs . Which sources may reach which destinations and ports, through grants. Traffic is end-to-end encrypted, and relays handle only encrypted packets. | That the caller is a paired rtk , not another process on that node. Which agent it speaks for. What it's allowed to send. Tagged devices lose their user identity, so "same user" isn't always available. |

### Another device on the tailnet connects to the gateway

**What stops it:** the gateway refuses anything without a paired credential. Tailnet policy could also limit that port to your machines, but this design doesn't change your policy. UNVERIFIED Your tailnet's current policy hasn't been read, so it could allow any of your devices.

### Another process on a paired host connects

**What stops it:** the pairing credential. Tailscale sees only the node, which is why tailnet access isn't enough. **What doesn't:** a process running as you can read the credential file. This design doesn't promise isolation between processes on a machine.

### A pairing credential is stolen

**What it allows:** sending messages that get pasted into the other host's agents, which is prompt injection. It doesn't allow answering prompts, forging hooks or reading panes, because the link has no route for those. The thief also needs tailnet access. **Needed:** a way to remove a runtime at the gateway, and pairing again to replace its credential. Earlier research found that agent-net has no node revocation, so this mustn't be left out.

### A valid peer sends a hostile message

For example, the sending agent has itself read a malicious web page. The frame sanitises the body and names the sender, and the receiving model decides what to do. **This isn't solved.** The harness's own permissions are what stop a harmful action, and only when it asks. Cross-host messaging makes this more serious, because the server may hold different credentials from the Mac.

### A peer lies about readiness or status

It can't affect the recipient's gate, because the gate reads only local hooks and local input. It can lie about what happened to messages you sent, so status from a peer is always labelled as reported. The receiver takes the host name from the paired key, so a peer can't pose as another host. It can still name any agent on its own host, so the agent part of the sender's name is only that peer's claim.

### Secrets and privacy

- PROPOSAL Keys stay in the per-machine state directory, never in the repo. MCP tokens never cross the link.
- Message bodies are stored at the gateway and on the hosts involved, so anything an agent sends can be on three machines. The hosts have a 30-day limit today, and the gateway's retention is undecided.
- Agents can paste secrets into messages. Nothing scans for that today.
- Choosing the tailnet includes trusting its coordination service for this phase. Pairing is a second check, but it isn't a full defence if that trust fails.

### Direct LAN: two opt-ins, added 2026-11-06

**Superseded by [ADR-0009 D18 to D20](../0009-agent-discovery-tool/index.html#sec) (decided 2026-11-11, not built).** The gateway flags `--allow-lan` and `--insecure-http` in this table are to be retired: plain HTTP becomes the default on the shared 7777, and HTTPS with fingerprint pairing stays as an opt-in whose flag name is not yet chosen. The address refusals above are also removed (D16). What is written here describes the code as built; it is not the future behaviour.

USER "Ok please add the opt-in option, add an additional opt-in to use only in http". Everything above assumes Tailscale carries the traffic and encrypts it. On a LAN nothing does that for you, so **allowing a LAN listener and giving up encryption are separate choices.** The user's report of 2026-11-06 doesn't say whether either LAN mode was used, so this section isn't confirmed separately.

| Gateway command | Runtime pairs with | Transport |
| --- | --- | --- |
| --listen 100.x.y.z:7777 or loopback | No extra flag | Plain HTTP, as before. Encrypted only if that address really is Tailscale, which the address check can't prove. Both new flags are refused here. |
| --listen 192.168.50.217:7777 --allow-lan | --fingerprint sha256:... | HTTPS. One self-signed certificate per gateway, pinned by each runtime and checked on every connection before the pairing code or credential is sent. |
| --listen 192.168.50.217:7777 --allow-lan --insecure-http | --insecure-http | Plain HTTP, with a warning from both commands and Gateway connected (plain HTTP) in the TUI title. |

**Why the runtime has its own flag:** if a gateway announced its transport, an attacker on the network could announce plain HTTP. So each runtime uses only what the user typed, saved in its pairing, with no fallback between the two.

**Why a pinned certificate and not a CA:** it needs no new dependency and no certificate authority, and it doesn't depend on the gateway's address. Its cost is a manual step: the fingerprint has to get from the gateway machine to each runtime, and regenerating the certificate means pairing every runtime again.

### What pinned HTTPS protects

- Messages, the pairing code and the credential, from anyone watching the LAN.
- Against something else answering at that address: the handshake fails before anything is sent.

### What plain HTTP gives up

- Anyone who can read the traffic gets every message, the code and the credential. A stolen credential works until `rtk gateway unpair`.
- Anyone who can redirect the traffic can pose as the gateway and inject messages that get pasted into an agent, which is prompt injection.
- A laptop that changes networks keeps reconnecting, so it sends its credential to whatever answers at that address.

**Both modes** expose the port to every device on the LAN, including the unauthenticated `/v1/pair` route. A device can't do anything without pairing. KNOWN GAP A device can hold a connection open by sending a slow body to that route. It gains no access, and it isn't fixed. rtk configures no firewall. Public, link-local and unspecified addresses stay refused, so there's still no public gateway mode.

## 9. What would change in the current code

For the selected direction. "Today" is commit `79ee72a`. This work has since been built, and the contract is the current detail.

| Area | Today | Proposed change |
| --- | --- | --- |
| Which agents start | Always Claude and Codex. internal/app/app.go:42 "claude" | Choose per runtime, for example Claude only on the Mac. |
| Addressing | Local display names, unique per router. internal/router/send.go:89 byName | codex@ubuntu-b , resolved by the gateway to a session ID. |
| Peer list | Fixed in the tool instructions at launch. internal/server/mcp.go:95 instructions | Remote agents come and go, so agents need a way to find out. |
| Send result | Returns once accepted locally. | Waits briefly for the gateway and the destination host, and returns one of the results in section 7. |
| reply_to | Must exist in this run's rows. internal/router/send.go:110 MessageExists | The recipient's own copy makes this pass within a session. |
| Message states | Local only. | Add the section 7 states. Mirror other hosts' reports, labelled as reports. |
| Loop budget | Default 20 per router, reset only by input on that host. internal/router/router.go:71 defaultBudgetLimit internal/router/deliver.go:45 r.used = 0 | Stays per host at first. A shared budget at the gateway is possible later, and how it resets needs care. |
| Commands | Plain rtk , --version and --help . cmd/rtk/main.go:32 --version | Add rtk gateway and rtk runtime to the same binary (selected form, details undesigned). |
| Network | Runtime listens on loopback only. | That stays for MCP and hooks. Runtimes also dial the gateway, which listens on a Tailscale or loopback address, or a private LAN address by opt-in . |
| Pairing | None. | PROPOSAL A one-time code gives each runtime a random credential. The gateway stores only a hash, as the MCP server does for its tokens, and tailnet encryption carries it. It can be removed at the gateway. No certificates or PKI, apart from the one pinned certificate in Direct LAN . Drawback: it's a reusable secret if stolen, so a thief with tailnet access can use it until you remove it. This replaces the earlier mutual-TLS idea, which fitted a transport-independent design. |
| Central view | None. | A way to read the ledger. Its form isn't designed yet. |
| Reused unchanged | The MCP tool name, the gate, the paste, hook handling and the "never re-paste" rule. |  |

## 10. Possible build order

The user authorized building on 2026-11-05. Testing and pushing remain under GR-3. The team's actual order is set by the lead.

1. Separate routing from delivery, and choose which agents start. **Done when:** local mode behaves as it does today.
2. The gateway, ledger, pairing and session directory. **Done when:** two agents on one machine message through a gateway, and each message appears in the ledger.
3. Runtimes on separate machines. **Done when:** the round trip in section 1b runs by hand.
4. Each result in section 7, and the timeouts behind them. **Done when:** each scenario has been forced and observed, not just reasoned about. This depends on the user lifting GR-3 for it.
5. A central-view UI beyond the basics, retention, a daemon split or PTY streaming. Each is a separate decision.

## 11. Sources

- **Code:** the files cited above, at commit `79ee72a`. [ADR-0001](../0001-mcp-agent-messaging/index.html) covers the local path.
- **Design:** [Two-Pane Bridge](../../architecture/mvp-two-pane-bridge.html) decisions 3 to 5 and section 14. [Ground rules](../../architecture/ground-rules.md).
- **Tailscale:** [grants](https://tailscale.com/kb/1324/grants), [Serve](https://tailscale.com/kb/1312/serve), [tsnet](https://tailscale.com/kb/1244/tsnet), [tags](https://tailscale.com/docs/features/tags), [identity](https://tailscale.com/docs/concepts/tailscale-identity), [encryption](https://tailscale.com/docs/concepts/tailscale-encryption), [local client](https://pkg.go.dev/tailscale.com/client/local). What the default policy allows wasn't confirmed.
- **OpenSSH:** [ssh(1)](https://man.openbsd.org/ssh), [ssh\_config(5)](https://man.openbsd.org/ssh_config).
- **NATS:** JetStream [publishing](https://docs.nats.io/learn/jetstream/publishing), [delivery and acknowledgment](https://docs.nats.io/learn/jetstream/delivery-and-acknowledgment).
