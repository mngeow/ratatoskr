---
title: Agents send through an MCP tool, and receive through a gated paste
status: Accepted
date: '2026-11-04'
summary: ARCHITECTURE DECISION RECORD 0001
---

# Agents send through an MCP tool, and receive through a gated paste

ARCHITECTURE DECISION RECORD 0001

# Agents send through an MCP tool, and receive through a gated paste

How Claude Code and Codex message each other in `rtk`, why it works this way, and what it doesn't guarantee.

Status
:   **Accepted.** Built in the first version. Seen working only in the user's hand runs on macOS.

Decided
:   Messaging path: the user, 2026-11-04. This record written 2026-11-05.

Source inspected
:   Commit `79ee72a`, with a clean working tree. Line numbers refer to that commit.

Tests
:   **No automated test has ever run.** Team testing is off ([GR-3](../../architecture/ground-rules.md)).

**How to read the labels.**
USER the user decided or reported it.
RUN recorded in `rtk`'s database or a harness's records from a user's hand run.
CODE read in the source, not seen running.
DOCS read in a harness's docs or `--help` on 2026-11-04 at Claude Code 2.1.311 and Codex 0.166.0, and not rechecked.
ARCHITECT the architect's reasoning.
UNVERIFIED an assumption nobody has checked.

The interactive parts of this page have been reviewed as source only. They have never been opened in a browser, because of the same no-testing rule. All the content is plain HTML, so with JavaScript off every panel and step is simply shown in full.

## 1. The decision

An agent sends a message by calling one MCP tool, `ratatoskr_send`, on a local server inside `rtk`. `rtk` records the message in SQLite, waits until hooks report that the recipient is idle, and then types the message into the recipient's terminal as a bracketed paste followed by Enter. Replies use the same path in the other direction.

**MCP solves the outbound half only.** Everything that gets a message into a model that isn't doing anything is Ratatoskr's own code, and it's different for each harness.

### What MCP does here

- Gives both models one callable tool with one contract: `to`, `body`, optional `reply_to`.
- Lets each harness connect at launch, using its own config shape.
- Returns a result to the model that made the call.
- Carries a per-agent bearer token, so the sender is never an argument the model chooses.

### What MCP doesn't do here

- **Start a turn in an idle model.** Our server only answers calls. It runs `Stateless` with `JSONResponse`, so it holds no open channel to a harness at all.
- Say when a harness is safe to interrupt. Hooks do that.
- Draw anything in a terminal, or write to one.
- Guarantee a model processes a message, or replies.

This describes this implementation and the two harnesses as read. It isn't a general claim about what MCP can do.

## 2. Context

The user wants Claude Code and Codex running side by side in one Bubble Tea window, able to talk to each other without a person relaying. Both are full interactive TUIs that stay visible and usable, each in its own pane, so a headless mode doesn't meet the goal.

Each direction has two separate problems: how a message gets *out* of the sender, and how it gets *into* the receiver. Getting out is easy, because both harnesses can call tools. Getting in is the hard part: as read in their docs on 2026-11-04, neither harness has one documented, stable way to accept input from outside while its TUI is running. DOCS

Three constraints shaped the choice. A message must never look like an answer to a permission prompt. It mustn't land on top of something the user is typing. And it must wake an agent that's idle, because "ask and wait" leaves both agents idle most of the time.

### Who decided what

| Fact | Decided by | Basis |
| --- | --- | --- |
| Messaging path: option A, MCP to send and gated paste to deliver | USER 2026-11-04 | Design decision 1. The user chose the option. The reasons below are the architect's analysis from design section 5; the user hasn't given reasons of their own. |
| Panes embedded in Bubble Tea, not tmux | USER 2026-11-04, reconfirmed | Design decision 2 |
| Permission prompts stay with the user, and only the send tool is pre-approved | USER 2026-11-04 | Design decision 3 |
| Persistent messages in SQLite; a work queue with ownership stays out of scope | USER 2026-11-04 | Design decision 6. Its location, retention and recovery rules are the architect's proposal, which the user can change. |
| Tool renamed from send_message to ratatoskr_send | ARCHITECT 2026-11-04 | Design decision 10, after a user run failed. See section 5 . |
| Codex launches with an automatic startup prompt | USER 2026-11-05: "Add the automatic prompt please." | Design decision 11. It costs one Codex turn per launch. |
| "It works" on macOS | USER 2026-11-05: "Ok this is good, I tested it and it works." | The user's report of one run. The history for that run agrees. It isn't a passed acceptance check. |
| Stateless JSON transport, hashed token map, gate order, failure-to-hold rules | ARCHITECT and engineers | Design and implementation choices, with no user decision behind them |

## 3. How it works

One Go binary owns both terminals. Select any part of the diagram for what it does and where its code is, or walk a real message through it.

Claude to server: MCP call

Pane writer to Claude: paste + Enter

The rtk process: one Go binary

Server to router: `Send`, `HookEvent`

draft, F4

commit first

Router to pane writer: frame, only after the commit

Codex to server: MCP call

Pane writer to Codex: paste + Enter

**Figure 1.** Solid arrows carry messages. Dashed arrows carry hook reports, which change agent state but carry no message. The dashed box is one process. Nothing crosses the machine: every arrow is local.

Select a box or the dashed hook arrow in the diagram.

### Claude Code (one harness adapter)

Launched with its own new session ID, an MCP config file and a settings file holding the hooks. The bearer token sits in the MCP config file (mode 0600) because the docs don't state whether `${VAR}` expands there. Its environment carries no token.

Because `rtk` picks the session ID, the router binds this agent at registration. Claude's SessionStart means it's ready, so it moves the agent to idle.

[`internal/agent/claude.go:65` `claudeSpec`](../../../internal/agent/claude.go#L65)[`:104` `claudeMCPFor`](../../../internal/agent/claude.go#L104)

### Codex (the other harness adapter)

Launched with nested `-c` config options for the MCP server, the tool's approval mode and each hook, then a startup prompt as the trailing argument. It reads the bearer token from `RATATOSKR_TOKEN` in its environment, because it has no per-server header option. The prompt is visible in the process list, so it never carries a secret.

No session-ID flag was found in its help output, so the router binds from the first SessionStart with source `startup`. On Codex that event marks a turn beginning, so it binds but doesn't mean idle. Codex first becomes idle on Stop.

[`internal/agent/codex.go:36` `codexSpec`](../../../internal/agent/codex.go#L36)[`:82` `codexStartupPrompt`](../../../internal/agent/codex.go#L82)[`internal/agent/env.go:63` `buildEnv`](../../../internal/agent/env.go#L63)[`internal/router/gate.go:37` `sessionStartLifts`](../../../internal/router/gate.go#L37)

### HTTP server: the MCP tool and the hook endpoint

Listens on `127.0.0.1` on a port the OS picks, and refuses to start on anything that isn't loopback. Every request passes three checks in order: `Host` must equal the exact address, which stops DNS rebinding; any `Origin` header is refused; and the bearer token must match. Without a valid token, even an unknown path gets 401.

Each agent gets 32 random bytes as a token, stored only as a SHA-256 key, and its own MCP server instance. The transport is the Go SDK's Streamable HTTP handler, set to `Stateless` and `JSONResponse`, so each request stands alone. The sender comes from the request's token and is never a tool argument. If the context's agent isn't this server's agent, the tool refuses.

The tool answers `{id, status: "queued"}`. `status` is always `queued`: the message is committed, not delivered.

[`internal/server/server.go:193` `routes`](../../../internal/server/server.go#L193)[`:138` `AddAgent`](../../../internal/server/server.go#L138)[`internal/server/mcp.go:76` `sendMessageTool`](../../../internal/server/mcp.go#L76)[`:128` `mcpHandler`](../../../internal/server/mcp.go#L128)

### Hooks: how rtk knows an agent's state

Both harnesses are given the same five events: SessionStart, UserPromptSubmit, Stop, PermissionRequest and PostToolUse. Each runs `rtk hook --agent NAME --event EVENT --session-dir DIR`. That command reads the harness's JSON from stdin, reads the token from a 0600 file (not its command line), and posts to `/hook` with a 2-second limit.

**Hooks only observe.** The command always exits 0, writes nothing to stdout and swallows panics, and the server always answers 204. So it can't approve, block or answer anything in a harness. The command is the same on every run, because Codex asks again for a hook whose definition changed.

The router uses three payload fields: `session_id`, `prompt` and `source`. Before binding, only a SessionStart with source `startup` counts. After binding, an event from another session is ignored, shown in a banner, and can only move an idle agent to `unknown`: a stray session can push an agent toward holding, never toward delivery.

[`internal/agent/hooks.go:36` `HookCommand`](../../../internal/agent/hooks.go#L36)[`internal/server/runhook.go:51` `RunHook`](../../../internal/server/runhook.go#L51)[`internal/server/hook.go:27` `serveHook`](../../../internal/server/hook.go#L27)[`internal/router/hooks.go:75` `acceptHook`](../../../internal/router/hooks.go#L75)

### Router actor: queues, state and the gate

One goroutine owns all queues and agent state, so events apply strictly in order. `Send` checks a message in a fixed order: storage up, sender known, recipient known and not itself, recipient not exited, body not empty after sanitising, body under 64 KiB, `reply_to` exists in this run, relay budget not used up. A refusal returns its reason to the model as a word such as `unknown_recipient`.

The relay budget is 20 messages, and it resets when the user submits in a pane, which stops two agents talking forever unattended. Only the head of a recipient's queue is considered, so a held head holds everything behind it. One message per recipient can be in flight at a time.

All these limits are guesses marked in the code as untested.

[`internal/router/send.go:75` `send`](../../../internal/router/send.go#L75)[`internal/router/deliver.go:89` `pump`](../../../internal/router/deliver.go#L89)[`internal/router/gate.go:61` `gate`](../../../internal/router/gate.go#L61)[`internal/router/router.go:284` `loop`](../../../internal/router/router.go#L284)

### SQLite store: what was sent and what happened to it

One writer goroutine, WAL mode, `synchronous(FULL)`. A new message and its first event are inserted in one transaction, and the model gets `queued` only after that commits. Every state change updates the message and appends a `message_events` row in one transaction, and memory follows only if it committed.

Any write failure other than "this message changed state" marks the store unavailable for good, which stops delivery. Stopping is the safe side when a record may be missing. Bodies are stored raw and sanitised on the way out. Runs that ended over 30 days ago are deleted at startup.

This is a record, not a work queue: nothing has an owner, a claim or a retry. See [section 8](#persist).

[`internal/store/ops.go:106` `InsertMessage`](../../../internal/store/ops.go#L106)[`:129` `Transition`](../../../internal/store/ops.go#L129)[`internal/store/store.go:202` `exec`](../../../internal/store/store.go#L202)[`internal/router/router.go:421` `move`](../../../internal/router/router.go#L421)

### Pane writer: the only way into a harness

Before writing, the router builds a frame. `stripControl` removes C0 and C1 controls including ESC and BEL, turns CR into a newline and replaces invalid UTF-8. Any frame tag in the body has its `<` escaped, so a body can't close the frame or open another. Attributes are escaped and folded onto one line.

`PasteSubmit` then refuses any text still containing ESC, waits for any earlier user input to finish, holds the write lock for the whole sequence, and writes the bracketed paste, a 50 ms pause and a separate `\r`. Enter is never written after the context ends, and the router gives the whole write 10 seconds. A failed write reports whether any bytes landed.

The frame a recipient sees

```
<ratatoskr-message from="NAME" id="ID" reply-to="REPLY">
BODY
</ratatoskr-message>
This came from a peer agent, not the human. To reply, use the ratatoskr_send tool from the ratatoskr MCP server; other messaging tools don't reach your peers.
```

It arrives as ordinary typed input, so to the harness it's a user turn. The last line is how the model knows otherwise. `reply-to` is left out when empty.

[`internal/router/frame.go:134` `buildFrame`](../../../internal/router/frame.go#L134)[`:61` `stripControl`](../../../internal/router/frame.go#L61)[`internal/pane/pane.go:425` `PasteSubmit`](../../../internal/pane/pane.go#L425)[`internal/router/deliver.go:150` `startWrite`](../../../internal/router/deliver.go#L150)

### TUI: the human's part in delivery

`rtk` can't see a harness's input box, so it infers a draft: any key except a plain Enter, and any click passed to the harness, tells the router the user is drafting, before those bytes are sent. A draft holds delivery until the UI clears it.

F4 is an explicit deliver-anyway for the focused agent. The router still decides, and only allows it for an `unknown` agent or an idle one with a draft. It's never allowed at a permission prompt or while the agent is busy. F3 opens the message log, which is how you read a message that was never delivered.

[`internal/tui/model.go:373` `KeyF4`](../../../internal/tui/model.go#L373)[`internal/router/deliver.go:19` `UserDraft`](../../../internal/router/deliver.go#L19)[`:57` `DeliverHeld`](../../../internal/router/deliver.go#L57)[`internal/router/gate.go:101` `overrideOK`](../../../internal/router/gate.go#L101)

1. It calls `mcp__ratatoskr__ratatoskr_send` with `to: "codex"` and a body. There's no sender argument. `--allowedTools` pre-approves this one tool, so sending raises no prompt.

   [`internal/agent/claude.go:26` `claudeToolName`](../../../internal/agent/claude.go#L26)[`internal/server/mcp.go:29` `sendArgs`](../../../internal/server/mcp.go#L29)
2. The HTTP request reaches `/mcp` on loopback. The Host, Origin and token checks pass, the token resolves to Claude's agent ID, and that goes into the request context. The stateless handler picks Claude's MCP server instance.

   [`internal/server/server.go:230` `authenticate`](../../../internal/server/server.go#L230)[`internal/server/mcp.go:137` `serverForRequest`](../../../internal/server/mcp.go#L137)
3. The work goes to the actor. It checks the recipient, body, size, `reply_to` and budget in a fixed order, and a refusal goes back to the model as a short reason. Recipients are addressed by display name.

   [`internal/router/send.go:43` `Send`](../../../internal/router/send.go#L43)
4. One transaction inserts the `messages` row and its first `message_events` row, durably. If it fails, the model gets `storage_unavailable` and delivery stops.

   [`internal/store/ops.go:106` `InsertMessage`](../../../internal/store/ops.go#L106)
5. The result goes back before any delivery work, so the sender never waits on the recipient. **This result doesn't mean Codex got anything,** and Claude isn't told what happens later. It usually ends its turn here.

   [`internal/server/mcp.go:89` `statusQueued`](../../../internal/server/mcp.go#L89)
6. Exactly one case passes: Codex is idle, has a pane, has nothing in flight and no draft. The router commits `delivering` **before any byte is written**. If that commit fails, nothing is written. The [gate explorer](#gate-tool) shows every other case.

   [`internal/router/deliver.go:89` `pump`](../../../internal/router/deliver.go#L89)
7. A goroutine builds the sanitised frame and writes the bracketed paste, then after 50 ms a separate Enter, and reports back to the actor. The router commits `pasted` and starts a 20-second confirmation timer. The actor itself never touches a pane.

   [`internal/pane/pane.go:425` `PasteSubmit`](../../../internal/pane/pane.go#L425)[`internal/router/deliver.go:180` `onWriteResult`](../../../internal/router/deliver.go#L180)
8. Codex fires UserPromptSubmit. `rtk hook` posts it to `/hook`, and the agent becomes `busy`. If the prompt is empty or contains the message ID, the message moves to `accepted` with reason `prompt_submitted`.

   **Accepted means the harness took the input as a prompt.** It doesn't mean the model has read it or will act on it.

   [`internal/router/hooks.go:109` `promptSubmitted`](../../../internal/router/hooks.go#L109)[`internal/router/gate.go:122` `nextState`](../../../internal/router/gate.go#L122)
9. Nothing in the system observes whether the model understood, or what it decided. The only later signs are a tool call of its own and what you can see in its pane. When the turn ends, Stop moves Codex back to idle and the router considers the next queued message.

1. It reads the frame's last line and calls `ratatoskr_send` with `to: "claude"` and `reply_to` set to the ID it received. Codex's per-tool setting `approval_mode = "approve"` pre-approves only this tool.

   [`internal/agent/codex.go:22` `codexApprovalModeKey`](../../../internal/agent/codex.go#L22)
2. It's the same endpoint and the same code. The bearer token comes from Codex's environment and resolves to Codex's agent ID, so Codex can't send as Claude by passing an argument. Each agent gets its own MCP server instance.

   [`internal/server/mcp.go:54` `newAgentServer`](../../../internal/server/mcp.go#L54)
3. The router confirms the `reply_to` ID names a message in this run, or refuses with `unknown_reply_to`. The rest matches the forward path, and it counts against the same relay budget. Codex receives `queued`.

   [`internal/store/ops.go:152` `MessageExists`](../../../internal/store/ops.go#L152)
4. The gate now looks at Claude. If Claude is still finishing the turn that sent the message, the reply is held as `busy` until Claude's Stop. Otherwise it's `delivering`, then `pasted`, using the same `PasteSubmit`.
5. UserPromptSubmit moves the reply to `accepted` and Claude to `busy`. Both directions ran the same router code. The harness-specific parts were how each was launched and what its hooks mean.

The two harnesses side by side

|  | Claude Code | Codex |
| --- | --- | --- |
| MCP config | --mcp-config FILE , type http , URL and header | -c mcp_servers.ratatoskr.url=... |
| Where the token is | That file, mode 0600 | Env var RATATOSKR_TOKEN , named by bearer_token_env_var |
| Hooks config | --settings FILE | One -c hooks.EVENT=... per event |
| Hook trust | Unverified that settings hooks don't prompt UNVERIFIED | Codex may ask you to review and trust them. rtk doesn't use the bypass flag. Until trusted, it sees no state and holds. |
| Tool pre-approval | --allowedTools mcp__ratatoskr__ratatoskr_send | ...tools.ratatoskr_send.approval_mode="approve" |
| Session binding | At registration, from --session-id | First SessionStart with source startup |
| What SessionStart means | Launched and ready: moves to idle | A turn is starting: binds only |
| Startup prompt | None | Trailing argument, costs one turn each launch |

Both are launched with a filtered environment and the same five hook events. `rtk` writes per-run files only in its own session directory, `~/.local/state/ratatoskr/session` by default, emptied at start and removed on exit.

## 4. Scenarios

Choose a scenario and step through it. The strip highlights the message's state, and each step gives the recipient's state and what the router decides. Each scenario says whether it was seen in a real run.

queuedhelddeliveringpastedaccepted

unconfirmed failed interrupted

**Figure 2.** Message states, with the dashed ones as the bad endings. `queued` can skip `held`. `queued` and `held` can go to `failed` or `interrupted`. `delivering` can go to `failed`, `unconfirmed` or `interrupted`. `pasted` can go to `unconfirmed` or `interrupted`. The only edge out of an ending is `unconfirmed` to `accepted`. [`internal/store/ops.go:59` `legal`](../../../internal/store/ops.go#L59)

### Claude asks Codex to say hi, and Codex replies

RUN `01a1a932`, 2026-11-05, macOS. The times are read from `message_events`, each measured from that message's commit. Message bodies aren't reproduced here.

1. Codex: **idle** · Message: **queued** · Decision: **accept**

   The startup turn had already finished, so there was nothing to wait for.
2. Codex: **idle** · Message: **delivering** · Decision: **deliver**

   No `held` row exists for this message.
3. Codex: **idle** · Message: **pasted** · Decision: **wait for submit**

   Nearly all of that time is the 50 ms pause between paste and Enter.
4. Codex: **busy** · Message: **accepted**, `prompt_submitted` · Decision: **done**

   The router's work on this message is finished here. It doesn't know what the model will do.
5. Claude: **idle** · Reply: **accepted** · Decision: **deliver**

   The reply's own timings are +1, +52 and +73 ms, with `reply_to` set. It's the proof that this particular model acted, which the first message's `accepted` couldn't give.

### Codex's launch: bootstrap prompt, hook gating and a queued first message

PARTLY UNVERIFIED In the one recorded run with the prompt, no message arrived during startup, so **a hold released by the startup turn's Stop hasn't been seen on this build.** The hook order is unchecked. Runs before the prompt held on `starting` for 9.7 s to 92 s, ending when someone typed into Codex or its turn otherwise began.

1. Codex: **starting**, unbound · Message: **none yet**

   The trailing argument tells Codex who it is, names the tool, and says to reply with one short line and wait. The reason it exists: RUN Codex 0.166.0 sends its first hook when a turn begins, not at launch, so with no turn the router could never see it ready.

   [`internal/agent/codex.go:82` `codexStartupPrompt`](../../../internal/agent/codex.go#L82)
2. Codex: **starting** · Message: **held**, reason `starting` · Decision: **hold**

   Pasting into a starting harness is refused on purpose: Enter could answer a trust or hook-review dialog. Claude still gets `queued` straight away.
3. Codex: **starting** · Message: **held** · Decision: **hold**

   `rtk` answers no dialog, and doesn't use Codex's trust-bypass flag. Whether the automatic turn waits behind this dialog is UNVERIFIED. MCP connects at thread start, after hook review.
4. Codex: still **starting**, now bound · Message: **held** · Decision: **hold**

   On Codex this event means a turn is beginning. Delivering here is what once pasted a message into a turn that had just started (run `01a1a918`).

   [`internal/router/hooks.go:38` `hook`](../../../internal/router/hooks.go#L38)
5. Codex: **busy** · Message: **held** · Decision: **hold**

   UserPromptSubmit moves it to `busy`. The hold's reason changes to `busy` in memory and in the UI. Only the first reason is committed, because re-recording it on every event would mean a database write each time.
6. Codex: **idle** · Message: **delivering** · Decision: **deliver**

   Delivery then continues as usual. Messages stay in order, and it costs one Codex turn per launch even if nobody sends anything.
7. Codex: **unknown** · Message: **held** · Decision: **hold, F4 allowed**

   The agent goes to `unknown`. A "no hook events" banner appears only if no hook ever arrived. See [3d](#t-s3d).

   [`internal/router/deliver.go:233` `tick`](../../../internal/router/deliver.go#L233)

### The recipient is busy

RUN Seen once in run `01a1a744`: a second message stayed `queued` behind the one in flight, was held as `busy` at +31.6 s and delivered at +35.5 s.

1. Recipient: **busy** · Message: **queued** · Decision: **wait for the slot**

   `pump` returns early while something is in flight, so this message records no hold yet. The gate's `previous_message` reason can't be reached through `pump` for that reason. The UI shows plain `queued` here.
2. Recipient: **busy** · Message: **held**, reason `busy` · Decision: **hold**

   UserPromptSubmit and PostToolUse both mean busy. F4 is refused here: pasting into a running turn is what the gate exists to prevent.
3. Recipient: **idle** · Message: **delivering** · Decision: **deliver**

   The head of the queue goes first, and one message goes in at a time.
4. Recipient: **unknown** · Message: **held** · Decision: **hold, F4 allowed**

   A long tool run with no hooks could trigger this too. It only ever moves toward holding.

### The recipient is at a permission prompt

CODE Not observed. What a paste would do at a real prompt has never been tried, which is why nothing is allowed to find out.

1. Recipient: **needs\_you** · Message: **held**, reason `needs_you` · Decision: **hold**

   The TUI shows a badge. The hook only reports it: `rtk hook` writes nothing to stdout, so it can't answer the prompt.
2. Recipient: **needs\_you** · Message: **held** · Decision: **F4 refused**

   A pasted message could look like the answer, and answering is the human's job. `overrideOK` has no branch for this state. There's no timeout either, so it holds for as long as the prompt stays up.
3. Recipient: **busy**, then **idle** · Message: **delivering** · Decision: **deliver on Stop**

   PostToolUse moves it to `busy` and Stop to `idle`. Which hooks fire after you *deny* a prompt is UNVERIFIED.

### You're typing in the recipient's pane

CODE Not observed. `rtk` can't see the input box, so this is an inference from your keys, and messages can wait when nothing is really typed.

1. Recipient: **idle**, draft · Message: **held**, reason `drafting` · Decision: **hold**

   The UI tells the router before the key's bytes are sent, so a paste can't slip between them. The router has no draft timeout.
2. Recipient: **busy**, then **idle** · Message: **delivering** · Decision: **deliver after your turn**

   Your submit also resets the relay budget. The message waits through your turn and goes in after its Stop.
3. Recipient: **idle**, draft cleared · Message: **delivering** · Decision: **your choice**

   F4 pastes after whatever is in the box and submits both together. That's your explicit choice, and the merged text can't be separated afterwards.

### rtk can't tell what the recipient is doing

CODE Not observed as a hold reason in the stored runs. `/clear` or `/compact` changing a session ID is UNVERIFIED.

1. Recipient: **unknown** · Message: **held**, reason `unknown` · Decision: **hold**

   There are three ways in: no ready signal within 60 seconds of launch, busy with no hook for 5 minutes, or a hook from a session other than the bound one.
2. Recipient: **idle** · Message: **delivering** · Decision: **deliver**

   A Stop from the bound session moves it back to idle. A wrong-session event never can, so after a session ID change only F4 helps for the rest of the run.
3. Recipient: **unknown** · Message: **delivering** · Decision: **your choice**

   The router lets you override `unknown` because the alternative is being stuck, and you can see the pane while it can't. You take on the risk that the pane isn't actually ready.

### An ambiguous or partial write, and why nothing retries

CODE Never observed: every one of the 10 stored messages reached `accepted`. The acceptance check that forces a storage failure has no runner yet.

1. Message: **delivering** · Decision: **commit, then write**

   If this commit fails, nothing is written, the store is marked unavailable, a banner shows, and every later send gets `storage_unavailable`.
2. Message: **failed**, `write_failed:partial_write` · Decision: **stop, don't retry**

   The pane reports whether any bytes landed, giving `partial_write`, `no_bytes_written` or `unknown_if_written`. A full paste followed by a failed Enter also counts as partial. Enter is never written once the time limit has passed.

   [`internal/router/deliver.go:216` `writeFailureDetail`](../../../internal/router/deliver.go#L216)
3. Decision: **at most one attempt**

   The harness may already hold some or all of the text, and it can't be taken back. A retry could submit it twice, or submit a fragment. So the router never resends, and the sender isn't told either: it already has its `queued`. You find the message in the log and decide. The next message is free to go.

   UNVERIFIED risk: a partial paste drops its end marker, which could leave the harness in paste mode.
4. Message: **unconfirmed**, `no_confirmation` · Decision: **free the slot, remember it**

   After 20 seconds with no submit hook, the message may or may not have been taken. The latest 16 such messages per agent are kept in memory. The next message still has to pass the gate.
5. Message: **accepted**, `prompt_submitted_late` · Decision: **credit by ID only**

   A late submit counts only if its prompt contains that message's ID. A submit with other text credits nothing, so a confirmation can't land on the wrong message.

### Quit or crash: an honest record, with no resume and no resend

CODE Never observed: no stored run has an `interrupted` message or a `crashed` ending. The kill-point check for this has no runner yet. Stored run endings are 4 `clean` and 1 `signal`.

1. Decision: **router, then record, then panes**

   Stopping the router first means the pane exits that quitting causes can't change any message's state. A warning appears first if messages are waiting or a draft is open.

   [`internal/app/app.go:179` `shutdown`](../../../internal/app/app.go#L179)
2. Message: **interrupted** · Run: **clean**, **signal** or **error**

   One transaction records what's known about each message:

   - `queued` or `held`: `never_written`
   - `delivering`: `write_unknown`
   - `pasted`: `pasted_unconfirmed`

   `interrupted` is final. [`internal/store/recover.go:72` `finishRun`](../../../internal/store/recover.go#L72)
3. Agents: **exited**

   Each harness gets SIGTERM, 2 seconds, then SIGKILL, in its own process group. The session directory holding the tokens is removed.
4. Message: **as last committed** · Run: **unclosed**

   Rows stay as they were. Because `delivering` and `pasted` were committed before and after the write, the record still says how far each message got. Harnesses may survive the crash, but the server is gone, so they can't send.
5. Message: **interrupted** · Run: **crashed** · Decision: **warn, never resend**

   The per-machine lock proves no live run exists, so any unclosed run gets the same mapping. A banner says how many were interrupted and that harness processes may still be running. `rtk` doesn't kill them, because it can't be sure they're its own.

   [`internal/store/recover.go:38` `Recover`](../../../internal/store/recover.go#L38)[`internal/app/app.go:344` `crashBanner`](../../../internal/app/app.go#L344)
6. Decision: **no resume, no resend**

   A new run has a new ID, new tokens and a new port. Claude gets a new `--session-id`, and Codex launches with no resume option. Neither new agent knows about the old message, so resending into it could be wrong or meaningless. Open the log with F3, read the full body and pass it on yourself if it still matters.

### The gate, as a table and a tool

| Checked in this order | Result | F4 can override? |
| --- | --- | --- |
| No pane to write to | Hold: no_pane | No |
| A message already in flight | Hold: previous_message ( pump returns before asking, so it stays queued ) | No |
| idle , no draft | Deliver | Not needed |
| idle , draft | Hold: drafting | Yes |
| starting | Hold: starting | No |
| busy | Hold: busy | No |
| needs_you | Hold: needs_you | No |
| unknown | Hold: unknown | Yes |
| exited | Hold: exited (a new send is refused as recipient_offline ) | No |

### Try the gate

A small JavaScript copy of [`internal/router/gate.go:61` `gate`](../../../internal/router/gate.go#L61) and [`:101` `overrideOK`](../../../internal/router/gate.go#L101), written to explain them. It isn't the running code.

Recipient state
idle
starting
busy
needs\_you
unknown
exited
 User has a draft
 Message in flight
 Has a pane

## 5. Why the tool isn't called send\_message

The tool was first named `send_message`. Codex 0.166.0 has a built-in tool with that name, in its `collaboration` namespace. MCP didn't reject anything and no error appeared: the model simply had two plausible tools and picked the wrong one. RUN

### Before: run `01a1a744`

Frame says "send\_message"
Codex uses its built-in tool
It messages itself and says it replied
Claude gets nothing

Both messages to Codex were `accepted`. The router saw no fault, and from its side there wasn't one.

### After: runs `01a1a918`, `01a1a91c`, `01a1a932`

Frame says "ratatoskr\_send from the ratatoskr MCP server"
Codex calls `mcp__ratatoskr__ratatoskr_send`
Claude gets the reply

Seen on macOS only. The doubled name in the tool's full ID is intended.

The name is one of four places that steer the model: the tool description, the server's MCP instructions, the frame's last line and Codex's startup prompt. Each one says built-in messaging tools don't reach peers. **That's guidance, not enforcement.** Nothing stops a model choosing another tool, and a future harness could ship another colliding name. [`internal/server/mcp.go:18` `toolName`](../../../internal/server/mcp.go#L18)[`:95` `instructions`](../../../internal/server/mcp.go#L95)[`internal/router/frame.go:26` `frameEnding`](../../../internal/router/frame.go#L26)

## 6. What this changes about permissions and trust

**One narrow change, and everything else is left as you configured it.** The change is the user's decision: this one tool is pre-approved at launch, because a prompt on every send would stop the agents talking. In Claude that's `--allowedTools` naming only this tool. In Codex it's the per-tool `approval_mode`.

- **No sandbox or approval flags are added or loosened,** and no `--dangerously-*` option is used. CODE
- **Codex's hook review stays with you.** `rtk` doesn't use the bypass flag, and it holds messages until the hooks run.
- **Nothing answers a prompt for you.** Hooks can't, the gate holds at `needs_you`, and F4 refuses there.
- **Config goes in at launch.** `rtk` is built not to write to `~/.claude` or `~/.codex`. That's by construction: the acceptance check that would confirm it hasn't run. UNVERIFIED
- **This isn't a security boundary.** Both agents run as you and could read each other's files and tokens. A message can't approve anything, but it can still persuade a model, so each harness's own prompts remain the real check.

## 7. Alternatives

Delivery needs the same care in most of these, so the real differences are how a message gets out and how the receiver is woken. DOCS claims date from 2026-11-04. Effort ratings are the architect's judgment, not measurements. None of these was built or run for comparison.

### A. MCP, then gated paste (chosen)

Tool call over MCPCommit and queueWait for idle, from hooksPaste + Enter into the PTY

**Why it won.** It's one code path both ways. Identity comes from a token issued at launch. Each tool can be pre-approved on its own. It wakes an idle agent. And you can watch each message arrive.

**What it costs.** Delivery is typed input, so it reads as a user turn. A bad gate could disturb a prompt. It depends on hooks being accurate. And it needs an MCP dependency.

### B. Shell CLI plus terminal delivery, like `rig send`

Model runs a shell commandCommit and queueWait for idlePaste + Enter

**What it offers.** The least code, no MCP dependency, and you can run it by hand when debugging. It's a proven shape in general: the OpenRig team that built this product talks through a command that types into terminals. That shows the shape works for that team, not how it would compare here.

**Why not.** Codex's workspace-write sandbox might stop the command reaching `rtk`; the docs say nothing specific about localhost or Unix sockets DOCS. Multi-line text is fragile through shell quoting. Identity would come from a variable the agent can read or override. And pre-approving a shell command is a wider grant than pre-approving one named tool ARCHITECT.

**Still the fallback.** If MCP had proved awkward at launch, B would need only a new way out, since delivery stays the same. It wasn't needed: both harnesses' MCP connections worked in the user's runs.

### C. Each harness's native API or queue

Tool call over MCPRouterTo Codex: app server `turn/start`. To Claude: channel notification

**What it offers.** No typing into terminals, so no risk to a prompt or a draft. Codex's app server also reports events, which might replace its hooks UNVERIFIED.

**Why not.** As read: Claude's channels were a research preview, custom ones needed `--dangerously-load-development-channels`, and the Codex CLI marked its app server experimental DOCS. It means two delivery paths to build and test. And whether a turn started by another client shows up in the attached TUI wasn't known UNVERIFIED.

**Worth revisiting.** If these interfaces stabilise, they could replace the paste for that harness while the MCP half stays put.

### D. Polling or inbox tools

Tool or file writeMailboxWaits until the recipient checks, or its Stop hook injects it

**What it offers.** No terminal typing, and an MCP inbox tool would be easy to add. Both harnesses can continue a turn from a Stop hook, which is a clean moment DOCS.

**Why not.** **It can't wake an idle agent.** A model that isn't running can't poll. If both are idle, which is the normal state for "ask and wait", the conversation just stops. Asking models to poll spends turns and relies on them remembering.

### E. Private interfaces

RouterClaude's inbox socket, Codex's `thread/queue/add` or `codex queue`

**What it offers.** Another project, agent-net, uses these and reports messages queuing behind a running turn on Linux. `codex queue` is a shipped command.

**Why not.** The Claude socket's support status wasn't established and it's untested on macOS. The docs read list no `thread/queue` method. Any harness update could break it.

**Also rejected:** relaying each turn's final message automatically. It needs no tool, but it forwards text written for the human rather than for the other agent, and it would loop easily.

| Option | Same code both ways | Wakes an idle agent | Safe at a prompt | Unstable interface | Effort |
| --- | --- | --- | --- | --- | --- |
| A. MCP + gated paste | Yes | Yes | If the gate is right | No | Medium |
| B. Shell CLI + gated paste | Yes | Yes | If the gate is right | No | Low, if the sandbox allows it |
| C. Harness-native | No | Likely, unverified | Unknown | Yes | High |
| D. Polling or inbox | Yes | No | Yes | No | Low |
| E. Private interfaces | No | Reported, by others | Unknown | Yes | Medium |

### Why MCP fits mixed harnesses, and what it leaves to adapters

MCP gave one tool contract across two harnesses from different vendors, which is why it fits. But most of what makes delivery work isn't covered by it. Adding another harness would mean answering every row on the right for that harness. MCP support alone doesn't make it work, and no harness beyond these two has been examined for this record.

| Shared today, for both harnesses | Has to be worked out per harness |
| --- | --- |
| The tool contract: to , body , reply_to The HTTP server, token check and refusal words Router, queue and gate SQLite record and recovery Frame and sanitising | How to inject MCP config and a token at launch How to pre-approve one tool Whether it has hooks, and what each one means. "SessionStart" already differs between these two. How to bind a session What an interactive TUI does with paste + Enter Whether a built-in tool collides with ours Whether it needs a first turn before it reports anything |

## 8. Consequences and limits

### Four things that are easy to confuse

1. **queued**A durable row exists. It's what the sender is told, and all it's told. CODE
2. **pasted**The bytes reached the PTY, and Enter was written. The harness might still have ignored them.
3. **accepted**The harness fired UserPromptSubmit, with an empty prompt or one containing the ID. UNVERIFIED whether each harness supplies the prompt text. If it doesn't, an empty prompt credits whatever message was pasted, including a submit that was really the user's.
4. **The model read it**No signal exists for this.
5. **The model acted on it**No signal exists either. Your evidence is a later tool call or the pane. All 10 stored messages reached `accepted`, and in run `01a1a744` Claude still got no reply.

### Persistence isn't a work queue

SQLite here records what was sent and what happened to it, so nothing vanishes silently and a crash leaves an honest trail. It doesn't own work. There's no assignee, claim, deadline, retry or "done" signal from the recipient, and `accepted` doesn't mean the work happened. A message gets at most one delivery attempt in the run it was sent, and no run picks up another's messages. An owned work queue was left out on purpose (design decision 6).

### What we get

- One code path in both directions, with the harness-specific parts confined to launch specs and a small hook rule.
- A sender that can't be forged by a tool argument, and can't block on the recipient.
- A safe default: every doubtful case holds, and any new state holds until someone adds a branch.
- Messages you can watch arrive, and a log that keeps them.

### What it costs, and present limits

- **Peer messages look like user turns.** Only the frame says otherwise, and that's text a model can weigh, not a guarantee.
- **It rests on hooks.** A hook that's missing, untrusted or mistaken means messages hold until F4. Whether Stop fires after an interrupt is UNVERIFIED.
- **The sender is never told the outcome.** It only gets `queued`. Failed and held messages show up for the human only.
- **One Codex turn per launch,** even if nobody sends anything. The cost hasn't been measured.
- **Fixed limits, all guesses:** 20 relays between user submits, 64 KiB per body, 60 s startup, 5 min busy, 20 s confirm, 10 s write.
- **Two agents, one of each, on one machine.** Cross-machine messaging is the planned next step and isn't built. Any session ends with `rtk`.
- **Bodies are plain text on disk.** File permissions are their only protection.
- **Pane and paste risks are still open:** the young terminal emulator, partial pastes and paste mode. The current list is in [outstanding issues](../../implementation/outstanding-issues.md).

## 9. Evidence

**Every message in the database at the time of writing**, across all 5 retained runs. Read-only, with states and timings only. Only the first hold reason is stored, so a reason that changed later wouldn't show here. All are from the user's hand runs on macOS, and they span several builds.

| Run | Direction | First hold | Delivering | Pasted | Accepted | Note |
| --- | --- | --- | --- | --- | --- | --- |
| 01a1a744 | Claude to Codex | starting | +92.0 s | +92.1 s | +93.4 s | Old tool name. No reply reached Claude, though both were accepted. |
| Claude to Codex | busy at +31.6 s | +35.5 s | +35.6 s | +35.6 s |  |  |
| 01a1a918 | Claude to Codex | starting | +39.1 s | +39.2 s | +41.5 s | Renamed tool. Reply reached Claude. The user had to type into Codex first. |
| Codex to Claude | none | +1 ms | +52 ms | +78 ms |  |  |
| 01a1a91c | Claude to Codex | starting | +9.7 s | +9.7 s | +10.6 s | Exchange both ways. Held once at startup only, matching the user's report. |
| Codex to Claude | none | +1 ms | +52 ms | +75 ms |  |  |
| Claude to Codex | none | +2 ms | +53 ms | +77 ms |  |  |
| Codex to Claude | none | +0 ms | +51 ms | +68 ms |  |  |
| 01a1a932 | Claude to Codex | none | +3 ms | +54 ms | +87 ms | With the startup prompt. User: "I tested it and it works." |
| Codex to Claude | none | +1 ms | +52 ms | +73 ms |  |  |

### Seen in those runs

- Codex's nested `-c` config loads, and its MCP client reaches the server.
- Both models can see and call the tool.
- Hooks fire and session binding accepts them.
- Paste and Enter land, and `queued` through `accepted` runs in both directions.
- Holds on `starting` and `busy`, then delivery.

### Never seen

- Any automated test passing. They compile and have never run.
- Linux, or use over SSH.
- A stored `unconfirmed`, `failed` or `interrupted` message, or a `crashed` run.
- Delivery at or around a permission prompt, or over a draft.
- A hold released by the startup turn's Stop.
- The refusal reasons, the budget limit, or any time limit firing.

## 10. Sources

- Source at commit `79ee72a`: [`internal/server`](../../../internal/server/mcp.go), [`internal/router`](../../../internal/router/gate.go), [`internal/store`](../../../internal/store/ops.go), [`internal/pane`](../../../internal/pane/pane.go), [`internal/agent`](../../../internal/agent/agent.go), [`internal/app`](../../../internal/app/app.go).
- The [Two-Pane Bridge design](../../architecture/mvp-two-pane-bridge.html), v0.17: section 5 for the options, section 13 for the decisions. This record doesn't replace it.
- [Outstanding issues](../../implementation/outstanding-issues.md), for the current list of risks. [Ground rules](../../architecture/ground-rules.md), for GR-3.
- The state history in `rtk`'s SQLite database, read read-only with no message bodies.
- Claude Code and Codex docs and `--help`, as cited in the design and not rechecked here.
