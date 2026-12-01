---
title: Moving from rtk runtime to a daemon on each host
status: Accepted
date: '2026-11-06'
summary: ARCHITECTURE DECISION RECORD 0003
---

# Moving from rtk runtime to a daemon on each host

ARCHITECTURE DECISION RECORD 0003

# Moving from `rtk runtime` to a daemon on each host

Why agents should stop living inside a terminal window, what that gives you, what it costs, and which choices are still yours.

Status
:   **Accepted, 2026-11-06. The daemon transition is built, with no worker features, and the user reports that it works, with one open bug.** USER "Yes, adopt the daemon". "Begin the implementation for daemon". The [implementation contract](../../implementation/daemon-contract.md) has the current detail. The record was requested with: "Ok, create a new ADR for me, where we transition from the rtk runtime to a daemon based approach, clearly highlighting the benefits that you just told me about."

Written
:   2026-11-06, by the architect, at the user's request. Updated the same day as the user made decisions.

Source inspected
:   Commit `65aa2bf`, from before the daemon. Citations and their line numbers refer to that commit, and some of that code has since moved or gone. `internal/app/runtime.go`, which the daemon replaces, is cited without a link for that reason. The daemon itself came after that commit.

Tests
:   **The user's report, 2026-11-06:** "Ok I tested it and it all works! There is a small bug though: Whenever I type something in claude code / codex chat and get an answer, some text is auto pasted into the prompt box". That bug is open and its cause unknown. The report doesn't say which scenarios, machines or failure cases it covered. The team hasn't run the daemon, and its tests are written but not run ([GR-3](../../architecture/ground-rules.md)). The only run behind this record is the user's own test of [ADR-0002](../0002-cross-machine-messaging/index.html), which used the in-process `rtk runtime` that this work removes, so it doesn't carry over.

**How to read the labels.**
USER the user decided or reported it.
CODE read in the source, not seen running.
PROPOSAL the architect's suggestion or reasoning.
OPEN undecided. Any recommendation beside it is only a recommendation.
UNVERIFIED an assumption nobody has checked.

The interactive parts of this page have been reviewed as source only and have never been opened in a browser. All the content is plain HTML, so with JavaScript off every panel and step is simply shown in full.

## 1. Where this stands

**The proposal:** one long-lived `rtk` daemon on each machine owns the agents. The terminal window becomes something you attach to and close at will. The central gateway keeps its job from ADR-0002.

**Why now:** the goal, relayed from the user, is that each independent session should eventually spawn workers on its own to finish tasks. Today every agent lives and dies with one terminal window, which is a poor home for work that's meant to outlast your attention.

| Who decides what | In the proposal |
| --- | --- |
| Parent agents | Plan the work, delegate it, review the results and integrate them. |
| The daemon | Enforces the permissions and capacity limits you chose. It makes no product decisions: it doesn't decide what work to do, or whether a result is good. |
| You | Set the limits and the permissions agents start with, and answer permission prompts, within the ceiling on workers. Nothing in this design answers a prompt for you. |

**Decided:** your answers are in [section 11](#decisions), in your words. **Still open:** how to establish worker permissions, the loop budget and time limits, worktrees, how the daemon holds its processes, and a few smaller items, all listed in the same section. **Remote dispatch is deferred.** Building is authorized for the daemon transition only, and workers aren't part of it. [Section 12](#built) says what has been written so far.

## 2. The benefits

These five are the reason for the change. Each one is a design intent, and none has been built. Your decisions narrow the last three, and each panel says how. Select one to see today's behaviour beside the proposal.

### Close the TUI without stopping your agents

### Today

The TUI process owns the agents. Quitting it, or losing the terminal to a hangup, stops them all. That's why the README suggests `tmux` on a server. CODE [`internal/tui/model.go:19` `App owns the processes`](../../../internal/tui/model.go#L19) `internal/app/runtime.go:86` `syscall.SIGHUP` `internal/app/runtime.go:284` `closeAll(closeGrace, panes)`

### With a daemon

PROPOSAL Closing a window, or an SSH connection dropping, ends only that window. Agents keep running, and messages keep arriving through the same gate. You attach later and see the current screen.

### Several windows share one host service

### Today

One run per state directory. A second `rtk` is refused, and a run's panes appear only in its own window. CODE [`internal/store/store.go:77` `acquireLock(filepath.Join`](../../../internal/store/store.go#L77)

### With a daemon

PROPOSAL Any number of windows can attach to one daemon, and each can show different sessions. Several can view one session, but only one may type into it at a time ([section 7](#input)).

### Workers stay tracked when their parent's window goes away

### Today

There are no workers. A harness can start its own sub-processes, but `rtk` can't see them, and nothing records who started what.

### With a daemon

PROPOSAL The daemon starts each worker and keeps its record: owner, task, working directory and outcome. If the parent's **window** closes, the parent and its workers carry on. USER If the parent's **session** ends, its workers are stopped, and the records stay readable. [Section 5](#identity) has the details.

### One place to limit how many workers run

### Today

Nothing coordinates agents on a machine. If several sessions each spawned workers from separate foreground processes, none would see the others' load, or know that a worktree was already in use.

### With a daemon

PROPOSAL All sessions on a host ask one daemon, so one limit applies to all of them. USER The first limit is a maximum worker count. This is an admission check rather than a scheduler: at the limit, the request is refused and the parent decides what to do. A single daemon is also where CPU, memory and worktree coordination could live later, but none of those is decided.

### Dispatch work to another machine through the gateway

### Today

An agent can message `codex@ubuntu-b`, but only if you've already started a runtime there, and it can't start anything new on that machine.

### With a daemon

PROPOSAL A parent asks the gateway to pass a request to the target machine's daemon, which is always there to receive it. That daemon applies its own limits, and starts a worker or refuses. USER "Remote dispatch, will come back to it later". So this isn't part of the current design. It's kept here because a daemon is what would make it possible, and it [carries a real risk](#truth).

## 3. The shape of the change

Host A: one terminal, one `rtk runtime`

TUIdraws the panes, takes your keys

Router, gate, MCP and hook serveron loopback

claude@a

codex@a

send

offer

dial-out stream

Gateway

Directory, routing, ledger

CODE One process does it all, so everything in that box ends together. The PTY's controlling side is held there too. [`internal/pane/pane.go:192` `pty.StartWithSize`](../../../internal/pane/pane.go#L192) [`internal/server/server.go:97` `net.Listen("tcp", loopbackAddr)`](../../../internal/server/server.go#L97)

Windows on host A: they come and go

Window 1holds input

Window 2viewer

keys

frames

local socket

Host A: stays running

rtk daemonPTYs, gates, MCP, records

claude@aparent session

codex@aparent session

worker-7@aworker

send

offer

dial-out stream

Gateway

Directory, routing, ledger

Host B: stays running

rtk daemon

worker-2@bworker

PROPOSAL The middle box stays running when the windows close. Messages still go through the gateway, and windows talk only to their own machine's daemon. To see another machine's agents, you SSH there and attach, as you open a terminal there today.

### Who owns what

|  | Owns | Must not |
| --- | --- | --- |
| Gateway (unchanged role) | Directory, routing, the central ledger with full bodies, pairing | Write to a PTY, read hooks, decide an agent is ready, answer prompts, start a process itself |
| Host daemon (new) | Harness PTYs, session and worker supervision, MCP and hook server, delivery gates, local history, lifecycle and capacity records, the gateway credential | Decide what work to do, judge a result, answer a prompt, retry a message or a task on its own |
| Window (the TUI, now a client) | Drawing, your keys, which sessions you're looking at | Hold any agent, paste a peer's message, hold the gateway credential, open the database |
| Parent agent | Planning, delegating, choosing each worker's harness, reviewing, integrating | Approve a worker's prompt, exceed the daemon's limits, give a worker more permissions than it has itself |

## 4. What stays from ADR-0002, and what changes

ADR-0002 remains the record of its decisions, and this page doesn't rewrite them. It did leave this open: it lists a daemon split under "later, only if wanted", as a separate decision, and the [contract](../../implementation/cross-machine-contract.md) lists it as out of scope.

### Retained

- A central gateway sees every Ratatoskr message, including between two agents on one machine. USER
- **If the other host is unreachable, the send fails immediately.** No retry window, store-and-forward or replay. USER
- Full message bodies in the ledger. USER
- One `rtk` binary with different startup commands. USER
- Tailnet or opt-in LAN, with pairing. No public gateway. USER
- The result names, including the uncertain ones.
- A new session never gets an older session's message.
- The MCP and hook server stays on loopback.
- Hosts dial out, and no PTY bytes cross the network.
- The receiving host's gate decides when to paste.

### Proposed to change

- **`rtk runtime` stops owning agents.** It becomes an alias for `rtk attach` for a while. USER
- **"One host has one live run."** A host would register and end sessions one at a time, rather than replacing them all. CODE [`internal/gateway/sessions.go:87` `one host has one live run`](../../../internal/gateway/sessions.go#L87)
- **The cap of 8 agents per host** would become a daemon limit. CODE [`internal/gateway/sessions.go:29` `maxAgentsPerHost = 8`](../../../internal/gateway/sessions.go#L29)
- **"One terminal per host"** becomes any number of windows per host.
- **The protocol changes** for per-session registration, as a new version. Dispatch across machines is deferred, so it isn't part of this.
- **A new local socket** between windows and the daemon, the first new local control surface since ADR-0001.

## 5. Names for the things that come and go

Most of the confusion in this design comes from treating these as one thing. All of this is PROPOSAL, including the names.

| Thing | What it is | Lives until | Can you message it? |
| --- | --- | --- | --- |
| Host | A paired machine, such as ubuntu-b | Unpaired | No |
| Daemon instance | One running daemon. Takes today's per-machine lock, and replaces today's "run" | It stops or crashes | No |
| Session | One harness conversation, with a name@host address and a session ID | Its harness ends. Not when a window closes | Yes |
| Worker | A session started for an owner session, to do a task. It adds a worker ID, owner, task and outcome | As a session, with its record kept afterwards | Yes, as any session |
| Dispatch | One request to start a worker, with its own ID, so that the same request can't start two | Its outcome is recorded | No |
| Process | The operating system's harness process and its children. A PID is never an identity | It exits. Children in another process group may outlive it | No |
| Window | One attached TUI. It has no network name | You close it, or its connection drops | No |

### What a worker can end as

dispatch requestedadmitted, or refusedrunningone final outcome

| Outcome | Means | Doesn't mean |
| --- | --- | --- |
| refused | Never started, with a reason: capacity, permissions, harness unavailable, or the caller being a worker | Queued. It won't start later |
| completed | The worker itself reported that it finished | That the work is right. The parent reviews it |
| failed | The worker itself reported that it couldn't finish | Nothing changed. It may have left partial work |
| cancelled | You or its owner stopped it, or its owner session ended. The reason is recorded | That its changes were undone |
| exited_no_report | The process ended without reporting. The exit code is recorded | Success, even with exit code 0 |
| lost | The daemon stopped while this was running, so nobody saw the end | That it stopped, failed or did nothing. It's never rerun automatically |

`needs_approval` is a status while running, not an outcome. It shows that a prompt is waiting.

### Who owns a worker

- **The owner session** asked for it, receives its result by ordinary message, and may cancel it.
- **You** can see and cancel any worker, and you answer its prompts. An answer doesn't lift its permissions above its parent's.
- **If the owner ends, its workers are stopped.** USER "If owner ends, stop workers too". Ownership is never passed on. Any result already on its way ends `session_gone`, and isn't given to a new session, as ADR-0002 requires. The records stay readable.
- **What counts as the owner ending:** its harness process ending, for any reason, or the daemon stopping it. **What doesn't:** closing a window, an SSH drop, or anything else that leaves the process running. PROPOSAL Nor does `/clear` or `/compact`, because the harness process continues.
- **Workers can't start workers.** USER So the tree is one level deep.

## 6. What each event stops, and what it doesn't

These are easy to run together, and they have very different consequences. PROPOSAL

Pick an event

| Event | Sessions and workers | Messages | Watch out |
| --- | --- | --- | --- |
| A window closes, or its SSH drops | Keep running, including workers. This isn't the owner ending | Keep arriving and being gated | If you left text half-typed, that session stays held as drafting, because rtk can't see the input box. It's shown when you attach again |
| One of several windows closes | Keep running | Unaffected | If it held input for a session, input is released, and no other window gets it until it asks. Workers aren't stopped |
| A parent session exits | Its workers are stopped, and recorded as cancelled , reason owner ended USER | Worker results sent to it end session_gone | Partial work stays where it is. Tools in another process group may outlive the stop. Nothing is delivered to a new session |
| A worker exits | Outcome recorded, and its capacity freed | The owner is told by an ordinary message, through the gate | The owner may be busy, so the news may be held |
| You stop the daemon | All of them stop, and it warns you first if workers are running | Unfinished ones are marked interrupted . Gateway sessions end | Same for an upgrade, unless a handover is built. None is proposed |
| The daemon crashes | Agents don't survive by default, and workers become lost | Marked interrupted on next start, never pasted again | Some child processes may still be running, and partial work may remain. See the crash scenario in section 8 |
| The machine reboots | As a crash | As a crash | The daemon starts again only if you've set it up as a service |
| The machine sleeps, or its network drops | Paused or still running, and the daemon remains | To this host: delivery_uncertain briefly, then destination_unreachable , with no replay on return | Same as ADR-0002. A daemon doesn't add waiting |
| The gateway is unreachable | Keep running. New workers are refused PROPOSAL | All sends fail with gateway_unreachable , even on one host | Same as ADR-0002. Workers keep working, but can't report back until it returns |

## 7. Input: one writer, no double delivery, no automatic approval

Once several windows can see one session, "who is typing?" needs a real answer. Today the question can't come up, because only one TUI exists. This part is built. The user's report doesn't say whether they tried several windows. BUILT

### One input owner per session

- Any window may view a session. A window that attaches takes input for any session nobody holds, and views the rest. **This changed during building:** the first version of this record said new windows start as viewers, which would have made one window on its own press a key per session on every attach.
- One window at a time holds input, and the daemon refuses viewers' keys, paste and mouse input.
- Taking over is an explicit action, F6, and the previous holder sees that it happened.
- The input holder's size sets the PTY's size, since a PTY has only one. Others show it as it is, cropped if needed.
- A window closing releases its input, and nothing else gets it automatically.
- The daemon, and only the daemon, applies today's draft rule to the holder's keys. CODE [`internal/router/deliver.go:19` `func (r *Router) UserDraft`](../../../internal/router/deliver.go#L19)

### Only the daemon pastes

- Delivery stays in the daemon: one gate, one record before each write. Windows never receive a message to paste, so ten windows can't paste it ten times. CODE [`internal/router/gate.go:61` `func gate(in gateInput)`](../../../internal/router/gate.go#L61)
- Windows get screen frames and status, as the TUI reads cached frames today. CODE [`internal/pane/pane.go:377` `func (p *Pane) Snapshot()`](../../../internal/pane/pane.go#L377)
- A window reconnecting asks for the current frame. It isn't sent any messages again.

### Permission prompts

- **The daemon never answers a prompt,** and neither does the gateway or a parent agent. A worker can't get approval from its parent. No message or request type means "approve".
- A waiting prompt appears as `needs_approval` in every window and in the worker list, so that a detached worker doesn't wait unseen. You attach, take input and answer, within the [permission ceiling](#permissions).
- **The cost:** a worker that hits a prompt stops until you come. See [section 7a](#permissions).

## 7a. Worker permissions, and who may spawn

USER "A workers permissions will always be a subset of the parents permissions. Can be less, equal, but never more than the parent."

USER "Yes a parent should be able to spawn without asking". USER "Workers cannot start workers".

USER "A parent can decide what type of harness to launch. E.g. A claude code parent can launch a codex worker or a pi worker".

### What these mean

- **Spawning needs no per-spawn approval.** The spawn tool would be pre-approved for top-level sessions, as sending is today.
- **That approves the act of starting a worker, and nothing else.** It raises no permission, answers no prompt, and doesn't allow nested spawning.
- **Workers don't get the tool,** and the daemon refuses a spawn request from a worker's token, whatever its text says. PROPOSAL
- **The parent chooses the worker's harness,** and it isn't limited to its own. The daemon starts the harness named, or refuses. **It never substitutes another one.**
- **Permissions can only narrow.** A parent may start a worker with the same permissions or fewer.
- **The ceiling has no exceptions.** That includes approvals at a worker's native permission prompt, even when you give them by hand. USER "never more than the parent".

### What `rtk` can't honestly promise yet

- **It doesn't know a parent's effective permissions.** They come mostly from your own harness settings, project settings and any "always allow" answers during the session. `rtk` adds only its hooks and its one tool. CODE [`internal/agent/claude.go:98` `"--settings", settingsPath,`](../../../internal/agent/claude.go#L98) [`internal/agent/codex.go:22` `codexApprovalModeKey =`](../../../internal/agent/codex.go#L22)
- **Each harness has its own permission model,** so a parent's permissions don't carry over to a different harness by themselves. Each parent and worker pairing needs a reviewed mapping before "equal or less" means anything for it. A pairing without one is refused. OPEN
- **Pi isn't supported by `rtk` yet.** Only Claude Code and Codex can be launched today, and Pi's permission model, MCP and hooks haven't been checked. UNVERIFIED CODE [`internal/agent/agent.go:39` `exactly "claude" or "codex"`](../../../internal/agent/agent.go#L39)
- **A different directory can mean different permissions,** because project settings differ. Worktrees are undecided, so this is too.
- **Native prompts could exceed the ceiling.** A harness's own prompt can offer more than the parent has, and `rtk` can't read what it asks or stop the answer. The ceiling already forbids this. The problem is only how to prevent or detect it. OPEN
- **Prompt text isn't enforcement.** Telling a worker to stay within limits in its task limits nothing.

**So the rule needs a mechanism, and it should fail closed:** PROPOSAL if the daemon can't establish that a worker's permissions are within its parent's, it refuses the spawn with reason permissions. It doesn't start the worker and hope. That includes a configuration where a native prompt could approve more than the parent has and nothing can prevent or detect it. If no harness configuration can meet this, workers stay unavailable rather than the rule being relaxed. Until a mechanism exists, the rule is a requirement, not a property of the system. [Section 11](#open) has the open questions.

**Choosing a harness is only that.** This decision doesn't cover which model or provider a worker uses, which remains undecided. It also doesn't make a harness available: one that isn't installed or logged in on that host fails with a clear reason. PROPOSAL The daemon can check that a harness is installed before starting it. A login problem may only show after it starts, and that's recorded as the worker's outcome. UNVERIFIED

**A limit that remains:** agents run as you. A worker allowed to use a shell could also run a harness or reach the daemon's socket directly, which no tool list can prevent. The same goes for a harness's own built-in subagents, which `rtk` doesn't see. "Workers cannot start workers" is enforced for Ratatoskr's own route. Beyond that, it relies on the worker's permissions.

## 8. Scenarios

All of these describe the proposal. None exists. Step through each one, and the diagram shows where the work is happening.

### You close your laptop's terminal, and come back later

Windows on host A: they come and go

Window 1holds input

Window 2viewer

keys

frames

local socket

Host A: stays running

rtk daemonPTYs, gates, MCP, records

claude@aparent session

codex@aparent session

worker-7@aworker

send

offer

dial-out stream

Gateway

Directory, routing, ledger

Host B: stays running

rtk daemon

worker-2@bworker

1. Window 1 shows `claude@a` and holds its input.
2. The daemon sees the connection end, and releases input. Claude keeps working. Nothing is sent to the gateway, because nothing about the session changed.
3. The gateway offers it, the daemon stores it and acknowledges, and the gate pastes when it's safe, exactly as in ADR-0002. If you'd left text half-typed, it's held as drafting instead.
4. A new window gets the current screen and the message history. Earlier screen contents beyond what the harness redraws aren't available, because panes keep no scrollback today. It asks for input explicitly.

### A parent hands off a task, and gets the result back

Windows on host A: they come and go

Window 1holds input

Window 2viewer

keys

frames

local socket

Host A: stays running

rtk daemonPTYs, gates, MCP, records

claude@aparent session

codex@aparent session

worker-7@aworker

send

offer

dial-out stream

Gateway

Directory, routing, ledger

Host B: stays running

rtk daemon

worker-2@bworker

1. Claude calls a new tool with a task and the harness it wants, such as Codex or Pi. USER No per-spawn approval is needed, so the tool would be pre-approved, as sending is today. The working directory depends on the worktree decision. OPEN CODE [`internal/agent/claude.go:99` `"--allowedTools", claudeToolName`](../../../internal/agent/claude.go#L99) [`internal/agent/codex.go:22` `mcp_servers.ratatoskr.tools.ratatoskr_send.approval_mode`](../../../internal/agent/codex.go#L22)
2. Is the caller a top-level session, not a worker? Is it under the maximum worker count? Is that harness supported and installed here? Can the worker's permissions be established as within the parent's, for this pairing of harnesses? If not, the parent gets `refused` with the reason at once. The daemon doesn't queue the task, or choose another plan.
3. The daemon registers a session such as `worker-7@a` with the gateway, records it, and starts the harness with its task. If the gateway can't be reached, it refuses instead, because a worker nobody can message and the ledger can't see is worse than none.
4. The parent can carry on with something else. You can attach to the worker to watch it. A prompt shows `needs_approval`, and it waits for you. It can't start a worker of its own.
5. It sends its result as an ordinary message to its owner, through the gateway, so it's in the ledger. It also reports `completed` or `failed`, and its process ending records the final outcome.
6. `completed` is the worker's own claim. The parent reads the result and the work, and decides whether to integrate it. The daemon has no opinion.

### Two sessions want workers at the same time

Windows on host A: they come and go

Window 1holds input

Window 2viewer

keys

frames

local socket

Host A: stays running

rtk daemonPTYs, gates, MCP, records

claude@aparent session

codex@aparent session

worker-7@aworker

send

offer

dial-out stream

Gateway

Directory, routing, ledger

Host B: stays running

rtk daemon

worker-2@bworker

1. `claude@a` and `codex@a` each ask for workers. Suppose `RTK_MAX_WORKERS` is 4, the proposed default, and three are running across the whole host.
2. The daemon handles admissions one at a time, so the count can't be overrun by two arriving together.
3. `codex@a` gets `refused`, reason capacity. It decides for itself: do the work itself, wait and ask again, or tell you. **There's no queue,** so no task starts later on a session that has moved on.
4. Two workers may still collide in one directory. USER "Do not decide on worktrees yet." This has to be settled before workers are built, because a worker has to start somewhere.

### A parent on one machine asks for a worker on another

**Deferred, and not part of the current design.** USER "Remote dispatch, will come back to it later". This shows how it could fit ADR-0002 when you return to it.

Windows on host A: they come and go

Window 1holds input

Window 2viewer

keys

frames

local socket

Host A: stays running

rtk daemonPTYs, gates, MCP, records

claude@aparent session

codex@aparent session

worker-7@aworker

send

offer

dial-out stream

Gateway

Directory, routing, ledger

Host B: stays running

rtk daemon

worker-2@bworker

1. It's stored in the ledger first, with a dispatch ID, as a message is. The gateway routes it, and starts nothing itself.
2. If host B isn't connected, the parent gets `destination_unreachable` straight away. **The request isn't held for when B returns.** This is the ADR-0002 rule, unchanged.
3. Host B's daemon applies its own opt-in, limits and worktree check. It may refuse. Remote dispatch is off unless you've turned it on for that machine.
4. Normally the parent gets the worker's address. If no answer arrives in time, the result is uncertain: the worker may be running. The parent looks up the dispatch ID. If it does send the same dispatch again, the same ID can't start a second worker. A new dispatch ID could.
5. From `worker-2@b` to its owner. If the parent's host is now away, that send fails immediately, and the result stays readable at host B and in the gateway's ledger. It's never delivered later.

### A window closing isn't the same as its session ending

Windows on host A: they come and go

Window 1holds input

Window 2viewer

keys

frames

local socket

Host A: stays running

rtk daemonPTYs, gates, MCP, records

claude@aparent session

codex@aparent session

worker-7@aworker

send

offer

dial-out stream

Gateway

Directory, routing, ledger

Host B: stays running

rtk daemon

worker-2@bworker

1. `claude@a` owns `worker-7@a`, and window 1 shows the parent.
2. The parent's process is still running, so its session hasn't ended. The worker carries on, and reports to its parent as usual.
3. You quit Claude, or it crashes. The daemon sees the process end, and ends that session at the gateway. Which of these it was doesn't matter.
4. USER "If owner ends, stop workers too". It sends the same signals as today's shutdown, and records `cancelled`, reason owner ended. If a worker had already finished, its own outcome stands.
5. Partial work stays in place, with nothing undone. A tool the worker moved to another process group may outlive the stop. The record shows the task and where it ran, for you to inspect.
6. A new parent is a new session with a new ID. It doesn't inherit the workers or their results.

### The daemon crashes while a worker is running

Windows on host A: they come and go

Window 1holds input

Window 2viewer

keys

frames

local socket

Host A: stays running

rtk daemonPTYs, gates, MCP, records

claude@aparent session

codex@aparent session

worker-7@aworker

send

offer

dial-out stream

Gateway

Directory, routing, ledger

Host B: stays running

rtk daemon

worker-2@bworker

1. It holds the controlling side of each PTY, so those close with it. Windows lose their connection and say so.
2. A process normally gets a hangup when its terminal goes away. UNVERIFIED How each harness responds hasn't been checked. Tools in another process group may keep running, as the current code already notes. CODE [`internal/pane/doc.go:47` `in another process group, may outlive it`](../../../internal/pane/doc.go#L47)
3. Heartbeats stop. For up to about 15 seconds a send may end `delivery_uncertain`, and after that `destination_unreachable`, as in ADR-0002.
4. Recovery closes the old instance. Messages left unfinished become `interrupted`, and are never pasted again, as today. Running workers become `lost`. CODE [`internal/store/recover.go:83` `UPDATE messages SET state='interrupted'`](../../../internal/store/recover.go#L83)
5. The old sessions are over. Any new session gets a new ID, and old messages don't go to it. Tasks aren't rerun, because the first attempt may have changed files or pushed something. Its directory may contain partial work.
6. The daemon shows what was lost, with its task and where it ran. You, or a new parent you've started, inspect that and choose what to do.

## 9. The alternative: keep workers under the foreground runtime

**You chose the daemon.** This comparison is what that choice was weighed against. USER "Yes, adopt the daemon".

**This option would work,** and it's smaller today. A foreground `rtk runtime` could start workers as extra panes. The argument for the daemon is about lifetime and later migration, not possibility. PROPOSAL

|  | Workers under the foreground runtime | Daemon on each host | Workers started by the gateway |
| --- | --- | --- | --- |
| Size of first step | Smallest | Large: split the process first | Large |
| Close the window | All workers stop, or the window can't be closed while they run | Workers carry on | Needs an agent on each host anyway |
| Parent disconnects | Same process, so a TUI crash takes everything | Tracked | Tracked centrally, but only at a distance |
| Limits across sessions | One process per terminal, and today only one per machine | One place | Possible, but it can't see local load directly |
| Remote dispatch | Only if someone left a runtime open there | Always something to receive it | Yes |
| New service to run | None | One per host | Gateway becomes a process starter |
| Later migration | Worker IDs, ownership and lifetimes would be defined around one window, then moved | None for this reason | Conflicts with ADR-0002 |
| Fit with ADR-0002 | Fits | Fits, with the changes in section 4 | Breaks it: the gateway must not reach into a host's agents |

## 10. Costs and truth boundaries

**A daemon crash doesn't preserve your agents.** The daemon makes agents independent of the *window*, not of the daemon. Moving the processes into a service moves the single point of failure. It doesn't remove it.

### New power means new ways to misuse it

- **The local socket is the main new risk.** Whatever a window can do, anything running as you could do if it reaches that socket. That includes an agent with shell access, which could take input on another session and **answer its permission prompt.** That isn't possible through `rtk` today, because no such socket exists. File permissions keep out other users, but not your own agents. OPEN Hardening could include refusing connections from the daemon's own harness process trees and keeping risky actions out of the socket. Neither would be a real security boundary against an agent running as you.
- **If remote dispatch is built later,** it raises the stakes of a compromised gateway. ADR-0002 accepts that one could inject prompts. With dispatch it could also start processes on a host. A list of allowed source hosts doesn't help here, because the gateway is what vouches for the source. So **the real protection is the host's own opt-in, off by default.** PROPOSAL
- **The same would apply to plain LAN HTTP.** Anyone who can redirect that traffic could pose as the gateway. PROPOSAL Refuse remote dispatch on a plain HTTP pairing, with no override.
- **A hostile message could now lead to workers,** not only persuade one agent, and because spawning needs no approval, no person sees it happen. The worker count limits how many start, and the parent's permissions limit what they can do. Those permissions are the real check, as they are today.
- **Not a boundary, as before:** agents run as you, and can read each other's files. Separate directories would prevent accidents, not intent.

### A service has to be installed, started and upgraded

- **Installation:** something must start it. Running it by hand is simplest, but doesn't survive a reboot. `launchd` and `systemd --user` differ, and on a server a user service may need lingering enabled. UNVERIFIED
- **Environment:** agents inherit the runtime's environment today. A service has a different `PATH` and environment, which could break finding or logging in to a harness. UNVERIFIED CODE `internal/app/runtime.go:177` `env: os.Environ()`
- **Working directory:** today it's wherever you ran the command, so each new session must now say where it runs. CODE `internal/app/runtime.go:60` `dir, err := os.Getwd()`
- **Upgrading:** restarting the daemon ends every agent on that machine, unless a handover is built. It should warn you, and it should refuse a window from a different build rather than guess.
- **Logs and a way to see what's wrong,** because errors no longer appear in your terminal.

### Agents that nobody is watching

- **Stopping with the owner has a price:** when a parent crashes, its workers' unfinished work stops too, and is left partial. That's what you chose over leaving workers running with nobody responsible for them.
- **Cancelling is imperfect:** stopping a worker sends the same signals as today, to its process group. Tools it moved to another group may survive, and its partial work stays.
- **The loop budget doesn't fit:** today it resets only when a person presses Enter. Unattended workers would hit 20 and be held. It stays until you decide otherwise, because "no spending limits" doesn't remove it. CODE [`internal/router/deliver.go:45` `r.used = 0`](../../../internal/router/deliver.go#L45) OPEN
- **Draft holds can last:** if you detach with text half-typed, that session waits until you return.
- **Spending:** USER "No spending limits at first". A worker limit bounds how many run, not what they cost, and a parent can start replacements as workers finish.

### More states to recover from

- **Windows reconnecting:** a new client protocol, version checks, slow clients that must not hold up the daemon, and frames that are dropped rather than queued.
- **Storage:** worker and dispatch records need a schema change, and a backup, as ADR-0002's did.
- **Retention:** the 30-day clean-up runs only at startup, and a daemon rarely starts. It would need a timer. CODE `internal/app/runtime.go:102` `st.Retain(ctx, now.Add(-retention))`
- **Recovery:** today's recovery assumes the whole run has ended, which stays true only while agents can't outlive the daemon. [Crash survival](#decisions) would change that assumption.

### What a daemon must not quietly change

- **No replay.** Because a daemon is always running, it's tempting to hold messages for a session or a host. That would reverse a decision you made. USER "If other host is unreachable, fail immediately."
- **No dispatch queue,** for the same reason. A task doesn't start later without a fresh request.
- **No inferred success.** `accepted` still means only that the harness took the input, and `completed` is only the worker's claim.
- **No automatic retries** of messages or tasks.
- **Plain `rtk`** stays local only. USER It doesn't use the daemon or the gateway.

## 11. Decisions

Your answers of 2026-11-06, in your words, including one given later while working through the open questions. **They settle the design.** Building was authorized separately, for the daemon transition. Where you chose differently from the earlier recommendation, it's noted, so that the reasoning stays on record.

| Your words | What it means here | What it doesn't mean |
| --- | --- | --- |
| USER "Yes, adopt the daemon" | The daemon is the direction, ahead of workers | That it's built. USER "Begin the implementation for daemon" authorized the transition. Worker features aren't part of that |
| USER "A workers permissions will always be a subset of the parents permissions. Can be less, equal, but never more than the parent." | A worker's permissions are at or below its parent's effective permissions, across harnesses too | That rtk can prove this today. See section 7a |
| USER "Yes a parent should be able to spawn without asking" | No approval for each spawn. Earlier recommendation: don't pre-approve at first | Raising permissions, answering other prompts, or nested spawning |
| USER "A parent can decide what type of harness to launch. E.g. A claude code parent can launch a codex worker or a pi worker" | The parent chooses the worker's harness, and may choose a different one from its own | A choice of model or provider. That a harness is installed, logged in or supported. An exception to the permission ceiling |
| USER "Workers cannot start workers" | One level deep | That a harness's own subagents or a shell are blocked |
| USER "No spending limits at first" | No cost or token limits in the first version | Removing the loop budget or ruling out time limits. Those are still open, below |
| USER "Maximum worker count, have it set by an environment variable, with a default value" | A count limit, set by environment variable. See the name and default below. CPU and memory thresholds aren't part of this | A queue or scheduler. At the limit, the request is refused |
| USER "Do not decide on worktrees yet." | Undecided on purpose | That it can stay undecided once workers are being built |
| USER "If owner ends, stop workers too" | When the owner's session ends, its workers are stopped. Earlier recommendation: keep them running | Stopping workers when a window closes or SSH drops |
| USER "Remote dispatch, will come back to it later" | Deferred. Nothing about it is included | Rejected. The recommendations in section 10 wait for your return to it |
| USER "Starting the daemon will be an explicit command first" | You run rtk daemon yourself | A service setup, which can come later |
| USER "Command names wise, go with the recommendation" | The names below |  |
| USER "plain rtk is local only, yes" | Plain rtk uses neither daemon nor gateway |  |

### Commands and the worker limit

| Form | What it does | Source |
| --- | --- | --- |
| rtk daemon | Starts this machine's daemon | USER |
| rtk attach | Opens a window on the running daemon | USER |
| rtk runtime | An alias for rtk attach for a while. With no daemon running, it says so and exits, and doesn't start one, because starting is explicit. BUILT | USER alias |
| rtk | Local only, unchanged | USER |
| rtk gateway ... , rtk runtime pair ... | Unchanged. PROPOSAL The daemon uses the saved pairing | PROPOSAL |
| RTK_MAX_WORKERS | Maximum live workers on this host, across all its sessions. Read when the daemon starts, so changing it needs a restart. Default 4 . 0 turns spawning off. Anything that isn't a whole number stops the daemon from starting, with a clear error | USER a variable with a default. PROPOSAL its name, the value 4 and the host-wide scope are the architect's. You didn't pick a number, and 4 is a starting guess, not a measurement |

### Still open

These don't reopen your answers. The first three are engineering problems in carrying out what you chose, and the policy itself isn't in question. The rest are what your answers leave to be settled. **The first five must be settled before workers are built.** The last two, and the process strategy below, had to be settled before the daemon could be built. **The user asked the team to use reasonable documented engineering choices, so the daemon follows the recommendations below.** They're marked, and the user can still change them.

| Question | Recommendation | Why it matters |
| --- | --- | --- |
| How to carry the parent's ceiling to a worker's harness OPEN | Engineering, not policy. Work out the parent's effective permissions, and for each parent and worker pairing write a reviewed mapping that narrows when in doubt. A pairing without one is refused explicitly, and never given broader permissions or a different harness | Without this, the ceiling is only a stated intent, and your cross-harness choice can't be used |
| What Pi needs OPEN | Engineering. An adapter for launching it, connecting it to the MCP server, and feeding the gate from hooks or an equivalent, plus its permission mapping. Until then, a request for a Pi worker is refused as unsupported | rtk 's delivery gate relies on harness hooks. Whether Pi offers these hasn't been checked UNVERIFIED |
| How to keep native prompt approvals under the ceiling OPEN | An engineering question, not a policy one: the ceiling already says no. Look for a way to prevent these, such as a harness mode that denies rather than asks, or to detect them through harness hooks, and refuse any configuration that can do neither. UNVERIFIED Whether either harness supports this hasn't been checked | Until this is solved, a worker that could prompt can't honestly be said to stay under its parent |
| Loop budget and time limits OPEN | Count the budget per session tree, with a person able to reset it, and give each worker a time limit. Until you decide, the existing budget stays as it is | Today's budget would stall unattended work at 20 messages |
| Worktrees OPEN | Not offered, as you asked. You said not to decide yet | A worker needs a directory before workers can be built, and its project settings depend on that directory |
| Who can reach the local socket BUILT AS RECOMMENDED | Your user only, checked with OS peer credentials. Connections from the daemon's own harness process trees are refused as a best effort, which a double-forking process gets past. It stays a known limit | An agent could otherwise answer another's prompt or start workers. See section 10 |
| Starting top-level sessions BUILT AS RECOMMENDED | rtk attach --agents claude,codex starts any missing sessions, in the directory you ran it from | Today's rtk runtime --agents does this as part of owning agents |

### How the daemon holds its processes, and whether agents survive a crash

Your answers didn't cover this, and these are one decision. BUILT AS RECOMMENDED **The daemon uses A,** because it reuses today's code, and it's honest about what a crash means. Move to B only if crashes turn out to matter in practice. It's still yours to change.

**How:** today's `pane` code moves into the daemon, largely as it is. **Crash:** agents end or become unknown. **For:** the smallest change, with one process to reason about. **Against:** a daemon bug or an upgrade stops everything on the machine.

**How:** one tiny process per session holds the PTY, and the daemon reconnects to it. **Crash:** agents could survive. **For:** upgrades and crashes needn't stop agents. **Against:** a lot more to build, including re-adopting sessions, hooks and tokens. Messages being written during a crash stay uncertain. Today's recovery rules would need redesigning.

**How:** sessions live in tmux, and the daemon drives it. **Crash:** agents survive. **For:** proven and small. **Against:** the user chose embedded panes in Bubble Tea over tmux, in the [earlier proposal](../../architecture/terminal-approach-proposal.html), and this adds an external dependency, so it would reopen that choice.

## 12. What changes in the code, and in what order

The first three steps below are the authorized daemon transition, and they're now written. The later ones aren't authorized. The [contract](../../implementation/daemon-contract.md) has the detail, and the [README](../../../README.md#the-daemon-and-its-windows) has the commands, keys and test steps. "Today" is commit `65aa2bf`.

### Written so far, and what isn't

### Built USER reported working, with one open bug

- `rtk daemon`, its status and stop forms, and `rtk attach`, with `rtk runtime` as an alias. Plain `rtk` stays local.
- The daemon owns PTYs, gates, MCP and hooks, the store and the gateway link.
- Several windows, with one input holder per session.
- Gateway protocol version 2, which starts and ends sessions individually, with no schema change. All machines upgrade together.

### Not written, or proposed only

- **All worker features:** the spawn tool, worker records, `RTK_MAX_WORKERS`, permission mappings and a Pi adapter.
- Worktrees and remote dispatch.
- Crash survival, resume, and `launchd` or `systemd` setup.

**Limits found while building.** The promise is only that a closed window or a dropped SSH connection leaves agents running, because the daemon detaches itself but isn't a service, and whether it survives a macOS logout is unverified. Agents get the environment of the terminal that started the daemon. The daemon needs a pairing, so running without a gateway is still plain `rtk`'s job. A window shows the sessions that exist when it attaches. A viewer's first Ctrl+C detaches at once. A session's directory has one fixed path per name, because the path is part of the hook command, and Codex asks for trust again when that command changes. CODE [`internal/agent/hooks.go:36` `func HookCommand`](../../../internal/agent/hooks.go#L36)

### Then and now

| Area | Today | Would become |
| --- | --- | --- |
| Process owner | app runs the TUI and stops agents when it ends. internal/app/runtime.go:188 runUI(ctx, tea.NewProgram | A daemon entry point without Bubble Tea, and a separate client |
| TUI | Reads panes directly. internal/tui/model.go:19 App owns the processes | Reads frames and status over a socket. The largest single change |
| Agents | Fixed at launch, with one working directory. internal/app/runtime.go:204 func startRuntimeAgents | Started and stopped at any time, each with its own directory |
| MCP server | One tool, and tokens added per agent. internal/server/mcp.go:73 mcp.AddTool(srv internal/app/runtime.go:216 srv.AddConnectedAgent | Stays on loopback. Gains worker tools, and removes tokens as sessions end |
| Peer list | Taken at launch, already described to agents as possibly stale. internal/app/runtime.go:215 peersFor(directory | Same, with workers coming and going far more often. It may need a lookup |
| Gateway sessions | Registered and ended for a whole host. internal/gateway/sessions.go:87 one host has one live run | Registered and ended per session, in protocol version 2 |
| Gateway stream | One per host. internal/gateway/hub.go:68 attach installs a stream for a host | Unchanged, and now held by the daemon |
| Database | Held by the one process, under a lock. internal/store/store.go:77 acquireLock(filepath.Join | Held by the daemon. Windows never open it |
| Session files | One directory, removed on exit. internal/app/runtime.go:109 os.RemoveAll(sessionDir) | One fixed path per session name, removed as each one ends |

1. A daemon runs today's two agents, and one window attaches. If you close the window, the agents carry on. This alone delivers the first benefit, and it's the point to stop and test.
2. Input ownership, viewers and reconnecting.
3. Start and end sessions individually, with the gateway protocol change, and with a choice of directory.
4. Dispatch records, owner and outcomes, stopping workers with their owner, the tool, and the worker count limit. This needs the permissions mechanism, the budget and the worktree decision first. Each harness pairing becomes available once its mapping is reviewed, so they needn't all arrive together.
5. Not planned. You'll come back to it. If built, it comes last, because it has the highest risk, and it depends on all of the above.

## 13. Sources

- **Code:** the files cited above, at commit `65aa2bf`, and the daemon candidate as committed after it. Read, not run.
- **Decisions:** [ADR-0002](../0002-cross-machine-messaging/index.html), [ADR-0001](../0001-mcp-agent-messaging/index.html), the [cross-machine contract](../../implementation/cross-machine-contract.md), the [ground rules](../../architecture/ground-rules.md).
- **Benefits, direction and decisions:** the user's request and answers, relayed by the operator on 2026-11-06. Only the words in quotes are the user's own.
- **Not consulted:** vendor documentation for `launchd`, `systemd` or harness resume features. Claims about them are marked UNVERIFIED.
