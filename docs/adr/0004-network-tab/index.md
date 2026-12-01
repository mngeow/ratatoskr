---
title: 'A Network tab inside the attached window: see every host''s sessions and enter
  any of them'
status: Live
date: '2026-11-07'
summary: ARCHITECTURE DECISION RECORD 0004
---

# A Network tab inside the attached window: see every host's sessions and enter any of them

ARCHITECTURE DECISION RECORD 0004

# A Network tab inside the attached window: see every host's sessions and enter any of them

One extra tab in the window you already get from `rtk attach`. It lists the hosts and sessions on the network, and entering a session on another machine opens a direct SSH connection from your Mac. A gateway API supplies what the tab shows, and SSH, run from your own terminal, does the entering. The gateway never carries a terminal. **As of 2026-11-07 this is written but has never been run.**

Status
:   **Proposed 2026-11-06. Implemented in the working tree 2026-11-07 and never run.** The gateway API, the F5 tab and SSH entry are written and have passed only `gofmt`, `go vet` and `go build` (darwin and linux). Nothing is committed. [Section 1a](#built) says what was built and where it differs from the proposals below. USER chose the direction: "Ok, follow how agent-net does it. Also, this should not be a dashboard, it is an additional interface. It should be rendered as an additional tab when you attach to any sessions. In the ADR, draw some mockups on how it could look like". Later the user said: "Ok this means that my design makes sense. Build an api for the api gateway to expose all necessary information to populate the network tab, ssh will handle the interactive remote entry", then "Please also use chi framework for the api" and "Implement SSH entry as well please". Sections 2 to 10 keep the original proposals for the record, and where 1a differs, 1a wins. The [decisions table](#decisions) says which choices are still open.

Replaces
:   The first draft of this ADR, which proposed a separate `rtk dashboard` command. **That is withdrawn and is not the chosen design.** It was withdrawn before it was ever committed, and this page now lives at `docs/adr/0004-network-tab/`.

Source inspected
:   Ratatoskr at commit `f411629`. agent-net files under `~/Projects/compare/agent-net` (outside this repository), read, never run. Herdr 0.9.5 by its install files only.

Tests
:   **Nothing here has been run** ([GR-3](../../architecture/ground-rules.md)), neither Ratatoskr nor agent-net nor Herdr. The mockups are drawings with sample data. This page's scripts have been checked as source only and never opened in a browser.

**How to read the labels.**
USER the user decided or reported it.
CODE read in the source, not seen running.
PROPOSAL the architect's suggestion. It is not a user decision.
OPEN undecided.
UNVERIFIED an assumption nobody has checked.

With JavaScript off, every tab and step is shown in full, and the mockups show all their states one after another.

## 1. Short answer

**The Mac's attached window gets a third kind of view: a Network tab.** It sits beside the terminals and the message log you already have, and it lists local and remote sessions with their freshness. PROPOSAL

**Selecting a session on an Ubuntu VM and pressing Enter** asks that VM's own daemon, through the gateway, whether the session is still there and enterable. Then your Mac hands its terminal to `ssh -t`, using your own keys and config, and runs `rtk attach` on the VM for that exact session. F10 there brings you back to the tab. PROPOSAL

**The gateway can be anywhere.** It answers "who exists" and relays one short question and answer. The terminal travels over a separate SSH connection from your Mac to the VM, over the LAN or a tailnet. PROPOSAL

**This is not a dashboard.** There's no new command and no screen of its own. The tab exists only inside a window attached to a session, and its Enter action leaves the window. USER asked for an additional tab.

| What changed from the first draft | Why |
| --- | --- |
| No rtk dashboard . The interface is a tab in the attached window. | USER decision. |
| Discovery and the entry check go through the gateway, as in agent-net. SSH is for the terminal only. The first draft polled every host over SSH. | USER said to follow agent-net, and the operator's note says control and discovery use the gateway. |
| Correction: the first draft said the daemon's status lists each session's ID. It doesn't, and the section on gaps adds it. CODE internal/daemon/wire/types.go:319 type SessionStatus struct | Found while reading for this revision. Without an ID the "enter exactly this session" check has nothing to compare. |
| Hosts a gateway announces are never used as SSH destinations on their own. The first draft had the same rule, now spelled out against agent-net, which does the opposite for an unmapped host. | Section 7. |

## 1a. What was built (2026-11-07)

CODE Read from the working tree and the lead's static review. **No test, `rtk`, gateway, daemon or `ssh` has been run for any of it** ([GR-3](../../architecture/ground-rules.md)), so every line below is what the code is written to do. The authoritative field-by-field description is [the contract](../../implementation/network-api-contract.md).

**The central API direction replaced the relayed question.** Each host daemon reports its own sessions to the gateway, the gateway aggregates them in memory, and the owner's daemon reads the result and gives it to the window. **The gateway relays no question and no terminal, and nothing polls a host over SSH.** Enter builds its plan from that snapshot and the owner's `hosts.json`, and the *remote* `rtk attach --expect-session` makes the authoritative check.

| Section 5 / 6 / 11 proposed | As built |
| --- | --- |
| A relayed host question and answer through the gateway (decision 3, 9) | Dropped. Replaced by PUT /v1/report and GET /v1/network , on chi v5.5.0, protocol still 2, schema 1, no database change. Reports are kept in gateway memory only. |
| An id field in daemon status | Not done. rtk daemon status is unchanged. The ID is local_id in rtk daemon network --json . |
| Suspend the window and hand over the same terminal, then take it back (decision 4) | Quit and reopen. The window closes, the attach loop runs ssh -t -o ConnectTimeout=5 -- <ssh> <remote command> on the same terminal, and a fresh window opens on the Network tab at the same row. Chosen because a paused program might stop draining its window events. That risk is unverified. |
| F5 and the tab strip (decision 1) | Changed after the owner tested the first build ("it should be a clickable tab that is always on the TUI"). Every window draws [Terminals] [Network] on its top row, Network is clickable, and F5 is only an optional shortcut. The window fetches from attach, so nothing needs rtk daemon network first. Keys in the tab: arrows and PgUp/PgDn, Enter, R, F6, F10. |
| A window needs at least one session (decision 10) | Changed: a plain rtk attach with no agents, and the SSH return with none, now open on the Network tab, so the tab is always present. Attach still never starts a daemon, and starts agents only with --agents . --agents with every start failing still exits with the reasons. |
| Host map (decision 2) | <state dir>/hosts.json , version 1, read at each Enter, keyed by the gateway's host name, with ssh , absolute rtk and optional state_home . Refused if linked, not regular, writable by others, owned by someone else or over 64 KiB. No entry means a by-hand command, run by nothing. |
| Enter from inside a remote window (decision 5) | Blocked with "press F10 to return to the machine you came from, then choose from there". |
| Window with no sessions (decision 10) | See the row above: it now opens on the Network tab. Written, never run. |

**The new commands.** `rtk daemon network [--json] [--watch]` and `rtk attach --expect-session ID [--entered-via-ssh]`. Exit codes from the remote attach: 0 normal, 3 the expected session isn't running, 4 no daemon, 2 usage or too-old build, anything else is reported as is. SSH's own 255 can't distinguish unreachable, timeout, host key, auth or a dropped link.

**Terminal safety added during review.** ssh is stopped with SIGTERM and a kill only after 2 s, because a killed ssh can't restore the local terminal. After any ssh that didn't exit cleanly, the saved termios is restored and a targeted escape-sequence reset is written, never a full reset. SIGINT is caught, never ignored, so ssh stays interruptible while connecting. A failed restore ends `rtk` rather than opening a window on an unknown terminal.

### Known limits of what was built

- **Never run.** Whether the terminal comes back clean after every way ssh can end is the main thing the owner's first test has to answer.
- The 600 ms handover wait (drops typeahead during the handover) rests on reading Bubble Tea v2.1.1's source, not on observation. A late terminal reply may still leak, and nothing is flushed on return. UNVERIFIED
- **Same-user agents aren't isolated** from this data. They can read `pairing.json`, and any paired host can read every host's snapshot. The API grants no control, and entry still needs the owner's SSH keys.
- No cap on parked long-polls (paired hosts only). A poll parked when its host is unpaired can answer for up to 20 s.
- A stale report is history, not proof a process still runs. `unknown` is never shown as idle, and a host with no report reads "no report".
- chi differences: `HEAD` on a `GET` route is 405, and an unclean path is 404 rather than a redirect. The router change was first written by the backend without the supervised path and was reported to the owner rather than redone.
- **Round 2 (2026-11-07), after the owner's second look:** "The Network and Terminal tabs do not look or function like tabs, I want it to function like herdr tabs" and "I want more of a one dark color theme, like monokai"; later: "Terminals and Network should remain 2 tabs for now". The mockups below now draw contiguous tab blocks with centred labels, a filled active tab and muted inactive tabs, in a Monokai palette (`#272822` background, `#a6e22e` active tab, `#e6db74` headings, `#fd971f` stale, `#66d9ef` selection bar). Herdr's tab look was read from its install files only, never seen running, and Herdr's keyboard switching is prefix-based, which `rtk` doesn't have, so only click and F5 are offered.
- **The terminal does not match these mockups exactly.** The palette and hierarchy come from them (dark bar, bold white selected tab with an amber marker, state symbols with words), but the terminal uses ASCII bracket edges, has no rounded corners, pills, hover or host-count badge, and paints its dark bars on light themes too. Never drawn, so whether it reads as tabs is the owner's call.
- Unix only: darwin and linux. No HTTPS over a tailnet, no offline replay, no remote worker spawn, no Herdr dependency.
- **Compatibility:** either machine may be upgraded first, but the tab needs the gateway and each daemon on the new build, and a window must match its own daemon's build. An older gateway gives bare peer addresses with no live flag.

## 2. Mockups

Drawings of what each state could look like, with sample data. Each has controls you can use: click a tab, or focus one and use ← → Home End, and on the session list use ↑ ↓. All names, addresses and IDs are made up. PROPOSAL

### The window you get from `rtk attach`, with one extra tab

Today the window is up to two terminals side by side, a status line, and a message log on F3. CODE [`internal/tui/doc.go:30` `F3 toggles the log`](../../../internal/tui/doc.go#L30) The proposal adds a tab strip at the top and one more view. The terminals, the log and every key you use now stay as they are. Pick a tab below.

rtk attach · on mac

claude@mac · you hold input

Claude Code is running in this pane.

> refactor the retry loop

codex@mac · free

Codex is running in this pane.

> (idle)

Messages · the existing F3 log

14:02:11 claude@mac → codex@vmb · delivered

14:02:40 codex@vmb → claude@mac · delivered

Esc or F3 leaves. This view is unchanged by the proposal.

Network · gateway connected · directory 3s old

mac (this machine) 2 sessions · vmb 2 · vmc 1 stale · vmd 1 not enterable

Open the next mockup for the full list.

F1/F2 focus · F3 log · **click Network** (F5 optional) · F6 take input · F10 detach

- **F5 is now only an optional shortcut.** The tab strip, not F5, is how the tab is found. The code as read bound F1, F2, F3, F4, F6 and F10 and leaves F5, F7, F8 and F9 unused. CODE [`internal/tui/doc.go:31` `F10 quits`](../../../internal/tui/doc.go#L31) USER asked for a clickable tab that is always shown.
- **The tab is available in any attached window,** because a window can't open with no session at all. CODE [`internal/tui/daemon.go:119` `the daemon attached no sessions`](../../../internal/tui/daemon.go#L119) So there's no way to reach it without attaching to something first. OPEN Whether that's acceptable on a Mac with a daemon and no sessions.
- **The Network tab is read-only except for Enter.** It can't type into a session, answer a prompt or end one.

### Network tab: hosts, sessions and how fresh each fact is

Use ↑ ↓ on the list, or click a row. The detail line shows where each fact came from. Two columns have different sources on purpose: the gateway's directory (what the gateway believes) and the host's own answer (what that machine says about itself).

rtk attach · on mac

TerminalsMessagesNetwork

Gateway http://vma.lan:8443 · connected · directory 3s old

SESSIONGATEWAY SAYSHOST SAYSINPUTENTER

**claude@mac** · `0192f2a0-…-c1a4`

Source: this Mac's daemon, now. You hold its input. Enter switches to the Terminals tab.

**codex@mac** · `0192f2a0-…-77e0`

Source: this Mac's daemon, now. Nobody holds its input. Enter switches to the Terminals tab.

**codex@vmb** · `0192f2b4-…-9d31`

Gateway: live. Host: running 2h, build 9c1e, one window holds input, so you would be a viewer until you press F6. Enter opens it over SSH.

**claude@vmb** · `0192f2c8-…-1be2`

Gateway: live. Host: running 5m, nobody holds input, so you would hold it. Enter opens it over SSH.

**claude@vmc** · last seen 4 minutes ago

The gateway has no live stream from `vmc`, and the question to it timed out. The last facts are shown as old, not as current. Enter is off: there's nothing to ask.

**codex@vmd** · `0192f2d1-…-00aa`

Live, but `hosts.json` has no entry for `vmd`. The tab never guesses a destination from a name the gateway sent. Enter shows the command to run on `vmd` yourself.

↑↓ select · Enter open · R refresh · Esc back to Terminals · F10 detach

| Column | Source | Exists today? | If the source is gone |
| --- | --- | --- | --- |
| Session, host, live | The gateway's directory. It carries an address, a host and a live flag. CODE internal/protocol/wire.go:96 type DirectoryEntry struct | The gateway sends it and the daemon receives it. The window doesn't get it. CODE internal/protocol/protocol.go:115 type Snapshot struct | "gateway disconnected", with the age of the last list. |
| Host says | That host's own daemon, asked through the gateway. | No. This is the new relayed question (section 5). | "no answer", with the time it last did. |
| Input holder | The same host answer. Only held or free, never a window's identity. | The daemon knows it locally. CODE internal/daemon/wire/types.go:160 json:"holder,omitempty" | "unknown". |
| Enter | Computed locally from hosts.json and the answers above. | No. | Off, with the reason. |

### A selected remote session: details and what Enter will run

Choose how `hosts.json` names the machine. The command Enter builds is the same fixed template every time; only the destination you wrote changes. Nothing in it comes from the gateway except the session ID, which is checked first.

rtk attach · Network

codex@vmb

Session
:   `0192f2b4-…-9d31`, started 12:01, Codex

Gateway
:   live, directory 3s old

Host says
:   running · one window holds input · answered 2s ago

If you enter
:   you become a **viewer**. F6 takes input.

Your mapping
:   `"vmb": {"ssh": "me@192.168.1.23", "rtk": "/home/me/.local/bin/rtk"}`

```
ssh -t -o ConnectTimeout=5 -- me@192.168.1.23 \
  /home/me/.local/bin/rtk attach --expect-session 0192f2b4-…-9d31
```

**[Enter] open over SSH** · [C] copy the command · Esc back

rtk attach · Network

codex@vmb

Session
:   `0192f2b4-…-9d31`, started 12:01, Codex

Gateway
:   live, directory 3s old

Host says
:   running · one window holds input · answered 2s ago

If you enter
:   you become a **viewer**. F6 takes input.

Your mapping
:   `"vmb": {"ssh": "me@vmb.example-tailnet.ts.net", "rtk": "/home/me/.local/bin/rtk"}`

```
ssh -t -o ConnectTimeout=5 -- me@vmb.example-tailnet.ts.net \
  /home/me/.local/bin/rtk attach --expect-session 0192f2b4-…-9d31
```

**[Enter] open over SSH** · SSH itself may ask for a Tailscale check · Esc back

rtk attach · Network

codex@vmb

Session
:   `0192f2b4-…-9d31`, started 12:01, Codex

Gateway
:   live, directory 3s old

Host says
:   running · one window holds input · answered 2s ago

If you enter
:   you become a **viewer**. F6 takes input.

Your mapping
:   `"vmb": {"ssh": "build-vmb", "rtk": "/home/me/.local/bin/rtk"}` (an alias in your `~/.ssh/config`)

```
ssh -t -o ConnectTimeout=5 -- build-vmb \
  /home/me/.local/bin/rtk attach --expect-session 0192f2b4-…-9d31
```

**[Enter] open over SSH** · keys, jump hosts and ports come from your SSH config · Esc back

**Illustrative only.** The mapping file's name, location and fields are a proposal OPEN. A state directory that isn't the default would need a flag on `rtk attach` that doesn't exist. UNVERIFIED The line in the box wraps with a backslash only for reading; the real argument list has no shell in it on your Mac.

### Entering: what you see, including the ways it can fail

Choose an outcome. The wording from SSH is SSH's own and varies by version, so the boxes show its general shape. What Ratatoskr adds is the line before and the line after.

mac terminal

rtk · asked vmb: codex (0192f2b4…) is running and can be entered

rtk · opening codex@vmb over ssh. F10 inside the window detaches and brings you back here.

…the remote window draws over this terminal…

The local window has released this terminal and its connection to the Mac's daemon, and reconnects when SSH ends (section 6).

mac terminal

rtk · opening codex@vmb over ssh.

Enter passphrase for key '~/.ssh/id\_ed25519':

This is SSH asking you, in your terminal. `rtk` doesn't read it, store it or pass it on. Your agent or a Tailscale check can answer it for you.

mac terminal

The authenticity of host '192.168.1.23' can't be established.

ED25519 key fingerprint is SHA256:…

Are you sure you want to continue connecting (yes/no)?

SSH's own question about a machine your Mac hasn't met. `rtk` never answers it for you and never turns host-key checking off.

mac terminal

WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!

ssh exited with status 255

rtk · couldn't connect over ssh. To enter by hand, run this on vmb:

/home/me/.local/bin/rtk attach --expect-session 0192f2b4-…-9d31

Stopped by SSH. `rtk` doesn't edit `known_hosts` or retry. Exit status 255 is how SSH reports "couldn't connect or log in", the same signal agent-net uses.

rtk attach · Network

ssh: connect to host 192.168.1.23 port 22: Operation timed out

rtk · vmb isn't reachable over ssh from here (last answered 14:02:11). The session may be running fine.

To enter by hand, run this on vmb: /home/me/.local/bin/rtk attach --expect-session 0192f2b4-…-9d31

The row stays in the tab and is marked "ssh failed 14:05", separately from "gateway: live". Different networks fail differently.

mac terminal

rtk: session codex 0192f2b4-…-9d31 is no longer running on this machine. A different codex (0192f2e7-…-40c8) is. Not opened.

returning to the Network tab…

The remote `rtk attach` refused, not the Mac. You choose the new session on purpose, or leave it.

rtk attach · Network

vmd isn't in hosts.json, so rtk won't choose an ssh destination for it.

On vmd, run: rtk attach --expect-session 0192f2d1-…-00aa

Add "vmd" to hosts.json to enter from here.

This is where agent-net differs: it would try the host name itself as the destination.

### Input ownership, taking over, and returning to the tab

Entering uses the rules from [ADR-0003](../0003-per-host-daemon/index.html#input), unchanged: one holder per session, an attaching window takes an unheld session, and a held one is viewed until F6. CODE [`internal/daemon/gate.go:175` `func (g *gate) assign`](../../../internal/daemon/gate.go#L175)

rtk attach on vmb, through ssh

claude@vmb · you hold input

> the remote window is the ordinary one

F3 log · F5 network (view only here) · F6 take input · F10 detach and return to mac

rtk attach on vmb, through ssh

codex@vmb · viewing · held by another window

your typing is refused here; the first Ctrl+C detaches

F6 take input · F10 detach and return to mac

rtk attach on vmb, through ssh

codex@vmb · you hold input

the other window was told it is now a viewer

Whoever held it can take it back with F6. Nothing asks them first.

rtk attach · Network, on mac

Network · refreshed on return

codex@vmb · live · **free** (you let go on F10)

ssh ended, the remote window closed, and codex@vmb kept running

**Viewing is not peeking.** There's no view-only attach: entering an unheld session takes its input, which is why the tab says so before you press Enter. CODE A view-only attach is a separate decision (section 11).

## 3. The agent-net pattern: what is adopted, and what is not

USER said to follow how agent-net does it. These are agent-net's mechanics as read in `internal/daemon/enter.go` and the "Enter a session" section of `docs/reference.md`. The right-hand column is what Ratatoskr would do differently, and why. CODE

| agent-net does | Ratatoskr proposal |
| --- | --- |
| The TUI asks its local daemon to plan the entry; the TUI builds no command itself. agent-net internal/daemon/enter.go:20 | Adopted. The window asks its daemon. The daemon returns a plan the window runs. |
| A session on another machine is planned by that machine, with the question relayed by the gateway. agent-net internal/daemon/enter.go:31 | Adopted. The target host's daemon says whether its session can be entered. Its answer is data about the session, not a command (below). |
| The owner's machine opens the connection: herdr's remote client if available, otherwise ssh -t -o ConnectTimeout=5 . agent-net internal/daemon/enter.go:111 | Adopted for SSH. Herdr is not adopted now (section 8). |
| Owner config maps a host's name to an ssh target, which can be an alias; ssh uses your own keys and config. agent-net internal/daemon/enter.go:95 | Adopted, with tailnet names allowed as targets, and with a stricter rule when the entry is missing. |
| With no mapping, the host name from the gateway is used as the ssh target. agent-net internal/daemon/enter.go:94 | Not adopted. No entry means no destination. A name a gateway sent must never choose where your Mac connects. |
| The remote machine sends an argument list, and the asker wraps it as exec ARGV run by the remote shell. agent-net internal/daemon/enter.go:170 | Not adopted. The remote answers with identifiers and flags only. The Mac builds the command from a fixed template, so a compromised gateway has no command text to change. |
| A failed connection (exit 255) shows the command to run on the other machine. agent-net internal/daemon/enter.go:112 | Adopted. That's the "manual fallback". |
| A secret never crosses the gateway; the asker discards any environment in the plan. agent-net internal/daemon/enter.go:80 | Adopted, and simpler: Ratatoskr has no per-session secret to send. |
| Remote text is stripped of control codes before it is shown. agent-net internal/daemon/enter.go:77 | Adopted. Every remote string is cleaned like the existing labels. CODE internal/tui/doc.go:19 stripped |
| Only the owner's CLI or TUI may ask; never an agent session. agent-net internal/daemon/enter.go:37 | Adopted. Through the window protocol only, never through MCP or messaging. |
| Entering uses each harness's own resume: claude attach <id> , codex resume <thread> , opencode --session . agent-net internal/daemon/enter.go:370 | Not imported. Ratatoskr sessions are daemon-owned PTYs. Entering means attaching a window to that PTY by its exact session ID. It never resumes, launches a second harness, or picks a replacement. |
| It finds the session by walking process ancestry to a herdr or tmux pane. agent-net internal/daemon/enter.go:449 | Not imported. The daemon already owns the session and knows it. |
| A bar on the bottom terminal row says how to come back ( ctrl+] ). agent-net internal/daemon/enter.go:304 | Idea adopted, mechanism different. The remote window already has F10, and a one-line banner is printed on the Mac before the handover. Nothing reserves a row. |

## 4. What exists today

Traced in the code. This replaces the first draft's list: the gateway and the socket are as before, with the status-ID correction.

### It can

- Answer a paired machine's credential on its routes: connect, sessions, heartbeat, the stream, and messages. CODE [`internal/gateway/server.go:183` `mux.HandleFunc("GET /v1/stream"`](../../../internal/gateway/server.go#L183)
- Send a daemon the directory on the stream: an address, a host and a live flag per agent. CODE [`internal/protocol/wire.go:115` `type StreamFrame struct`](../../../internal/protocol/wire.go#L115)
- Count a host live while its stream is open and its heartbeat is under 15 seconds old. CODE [`internal/gateway/liveness.go:17` `liveWindow = 15 * time.Second`](../../../internal/gateway/liveness.go#L17)

### It can't

- Relay anything but messages today. Every route is auth, sessions, stream or messages; there is no request and answer between two daemons.
- Say what a session is doing, who holds it, or what build runs. It never sees that.
- Carry terminal bytes. ADR-0002 left that out on purpose.

### It can

- Answer a status request with PID, build, start time, log path, window count, link state, and each session's name, agent, address, start time, holder and drafting flag. CODE [`internal/daemon/wire/types.go:306` `type Status struct`](../../../internal/daemon/wire/types.go#L306)
- Name a session by a new ID for every session, never reused. CODE [`internal/daemon/sessions.go:290` `func (m *sessionManager) Add`](../../../internal/daemon/sessions.go#L290) and a UUIDv7. [`internal/store/store.go:54` `uuid.NewV7()`](../../../internal/store/store.go#L54)
- Serve status to a control connection from a different build. CODE [`internal/daemon/serve.go:355` `func helloDecision`](../../../internal/daemon/serve.go#L355)
- Refuse any other user, and a caller descended from one of its own harnesses as a best effort. CODE [`internal/daemon/serve.go:74` `peer.UID != uint32(os.Geteuid())`](../../../internal/daemon/serve.go#L74)

### It can't

- **Say a session's ID in status.** It isn't in the status type. CODE
- Be reached over a network. It's a Unix socket with no TCP listener.
- Give a window to a different build. A window must match its own daemon exactly.
- Tell its window what the gateway's directory holds. The router's snapshot has no directory field. CODE [`internal/protocol/protocol.go:115` `type Snapshot struct`](../../../internal/protocol/protocol.go#L115)

### It can

- Show up to two sessions side by side, a status line, and the F3 log, and take F1, F2, F3, F4, F6 and F10. CODE [`internal/tui/doc.go:13` `Two slots, no more`](../../../internal/tui/doc.go#L13)
- Take input for a session nobody holds, and view the rest; F6 takes over. CODE [`internal/daemon/gate.go:175` `func (g *gate) assign`](../../../internal/daemon/gate.go#L175)
- Be run by Bubble Tea with its terminal handed to another program, then taken back. CODE Bubble Tea v2.1.1, `exec.go`: `ExecProcess`.

### It can't

- Pick a daemon or a session. `rtk attach` uses the default state directory and shows that daemon's sessions, at most two. CODE [`internal/attach/attach.go:76` `stateDir, err := store.DefaultDir()`](../../../internal/attach/attach.go#L76)
- Open with no session. CODE [`internal/tui/daemon.go:119` `the daemon attached no sessions`](../../../internal/tui/daemon.go#L119)
- Refuse to open if a different session replaced the one you meant. It has no way to be told which.
- Attach without taking input, or run SSH. No code in the repo does either.
- Be sure its event channels keep draining while suspended. UNVERIFIED Section 6 says why this matters.

## 5. How entering a remote session works

PROPOSAL Three kinds of traffic, kept apart. Select a part of the map to see it, or step through below.

Your Mac

rtk windowTerminals, Messages and Network tabs

rtk daemonlocal socket, plans the entry

hosts.jsonwritten by you; only source of destinations

claude@maca session

question

directory

Mac's daemon dials the gateway

Ubuntu VM: gateway

Directory and routingrelays a short question; no terminals pass through

question

answer

VM-B's daemon dials the gateway

Ubuntu VM-B

rtk daemonanswers about its own sessions

codex@vmba session

SSH from the Mac straight to VM-B, over the LAN or a tailnet. It does not pass through the gateway.

1. **Discovery** is the gateway's existing directory, plus a short host question (below). Small, text, nothing durable.
2. **The entry question** goes from your Mac's daemon, through the gateway, to the target host's daemon, and the answer returns the same way. It's not a message: it isn't stored in the ledger, isn't shown to any agent, and can't be sent by an agent.
3. **The terminal** goes directly between your Mac and the VM, over SSH. The gateway isn't on this path, so where it runs doesn't matter, and a gateway outage doesn't drop an open session.

1. The window sends its own daemon a request: host `vmb`, session ID. It sends nothing else, and builds no command.
2. It looks up `vmb` in `hosts.json`. No entry means no plan and the by-hand command. An entry gives the ssh target and the `rtk` path, both checked against fixed patterns.
3. "Is session `0192f2b4…` running, and can it be attached?" The gateway relays it by host name, as it does messages, and stores nothing.
4. Found, replaced, ended or not attachable, with the name, agent, start time and whether it's held. It reads its own table, and sends no path, command or screen text.
5. The plan is built here from the fixed template and your mapping. The answer's strings are cleaned of control characters before display. A refusal comes back as a reason to show instead.
6. `ssh -t` runs the remote `rtk attach` with the expected session ID. The gateway is not involved from here.

### What each side needs that it lacks today

| Piece | Where | New |
| --- | --- | --- |
| Network view for the window | Mac daemon and window | The daemon passes the directory to the window, with ages. A window request for the host questions and the entry plan. |
| Relayed question and answer | Gateway and both daemons | A request and answer pair between two paired hosts, short-lived and not in the ledger. OPEN Whether it's a new route or a new stream frame. |
| The answer | Target daemon | A reply built from its own session table: found, ID, name, agent, started, held or free, attachable, a reason. |
| Exact-session attach | rtk attach | --expect-session ID : open only if that session is running, else refuse with a reason and exit non-zero. |
| ID in status | Daemon status | An add-only id field on each session. Older readers ignore it. |
| Host mapping | Mac, an owner-edited file | A reader and a validator for hosts.json . |

## 6. Handover, and how the tab differs locally and remotely

### Does the local window stay, or does a new view open?

PROPOSAL **The window suspends and hands the same terminal to SSH, then takes it back.** That's what agent-net does when Herdr isn't there, and what Bubble Tea supports through `ExecProcess`. A new terminal tab or window would depend on which terminal program you use, which Ratatoskr can't see.

### Why suspending is enough

- The sessions live in the daemon, so the local agents keep running while the window is away.
- You never have two windows drawing into one terminal.
- Nothing new has to be installed.

### What it costs, and one risk

- You can't watch the Mac's sessions while you're inside a remote one.
- **A suspended window may be dropped by its daemon.** The window delivers frames through channels, and a program that isn't reading may fall behind. CODE [`internal/windowclient/client.go:63` `windowEvents chan WindowEvent`](../../../internal/windowclient/client.go#L63) UNVERIFIED I haven't traced whether the daemon would then close it.
- So the proposal is to **release** the window before the handover (close its connection, letting go of the Mac's input as an ordinary close does), and **reconnect** when SSH ends. The agents never notice. PROPOSAL

### The two tabs are different, because they run on different machines

|  | The window on your Mac | The window inside the SSH session, on the VM |
| --- | --- | --- |
| It is | The Mac's rtk attach , talking to the Mac's daemon. | The VM's rtk attach , talking to the VM's daemon, drawn by your Mac's terminal. |
| Terminals tab | The Mac's sessions. | The VM's sessions, or just the one you chose. |
| Network tab | Everything the gateway lists. Enter on a remote row hands over to SSH. | The same list, seen from the VM. Enter is off for rows on other hosts with a note: "press F10 to return to mac, then choose from there". PROPOSAL OPEN |
| F10 | Detaches the Mac's window and leaves the program. | Detaches the VM's window, SSH ends, and you're back in the Mac's window on the Network tab. |
| Why different | A second SSH hop from the VM would need keys there (or your agent forwarded), and it makes "which F10 is this?" ambiguous. Going back to the Mac and choosing again is two keystrokes. |  |

### Detach semantics

- **F10 in a remote window** detaches only that window. The agent keeps running on the VM and the session is not ended. CODE [`internal/daemon/gate.go:202` `func (g *gate) releaseAll`](../../../internal/daemon/gate.go#L202)
- **If SSH drops,** the remote window ends the same way, and the Mac's window reconnects and shows the tab. Nothing is resent. A keystroke in flight may or may not have arrived.
- **On return,** the Mac's window refreshes the tab before showing it, because everything may have changed while you were away.
- **Ending a session** stays `rtk daemon stop --session NAME` on its machine. The tab doesn't offer it.

## 7. Trust boundary: what the gateway may tell the Mac

The owner's file says *where* and *how*. The gateway and the remote daemon say only *which* and *what state*.

| Item | Comes from | Checked how | Can it reach a shell? |
| --- | --- | --- | --- |
| SSH destination | hosts.json , written by you | A plain host name, user@host , or an alias: letters, digits and ._@:- , not starting with - , 253 characters at most | No. Passed after -- , as one argument. |
| Path to rtk on the VM | hosts.json | Absolute, letters, digits and ._/- only | Yes, it's part of the remote command line, so it's checked tightly. |
| Session ID | The gateway directory, then the host's answer | Must be a UUID in canonical form and equal what the host reported | Yes, same reason. |
| Host name | The gateway | Used only as a key into hosts.json , exact match | No. It is never an SSH destination. |
| Session names, notes, reasons | Gateway and remote daemon | Cleaned of control characters and cut by display width before drawing | No. Shown, never run. |
| Commands, paths, environment | Nobody remote | The remote answer has no such fields, and any that arrive are dropped | No. |

- **A hostile gateway can,** at worst, lie about which sessions exist, say a host is live or not, or stall a question. The result is a wrong row or a timeout. It can't make your Mac connect somewhere you didn't write down, or run something you didn't choose. PROPOSAL
- **A paired host can ask other hosts about their sessions.** The same hosts can already message each other. A host can switch off answering these questions in its own config. OPEN
- **Authority is your login.** Entering is exactly as strong as your SSH access to that machine. Prompts in the session are that agent's own, answered by you. The tab answers none.
- **No credential is added.** Not for the gateway, not for the daemon's socket, and not for SSH. The Mac's daemon uses its existing pairing only to relay the short question.
- **Agents can't reach any of it.** The questions are available through the window protocol only, behind the same user-ID and ancestry checks as the rest. They're not MCP tools and not messages. CODE [`internal/daemon/ancestry.go:78` `func ancestryCheck`](../../../internal/daemon/ancestry.go#L78)

## 8. Herdr: is it feasible, and is it needed?

### What was checked, without running anything

- Herdr 0.9.5 is installed on this Mac with Homebrew, from the install files in its Cellar. It's a version of Herdr, not something Ratatoskr depends on.
- Its README and the strings in its binary show `herdr --remote <ssh target>`, saved machines (`herdr machine add <ssh-target>`), and a need for Herdr on both machines. It connects over SSH.
- agent-net uses that remote client only for a session that runs in a Herdr pane on the other machine. `agent-net internal/daemon/enter.go:105`

### Why it doesn't fit today

- **Ratatoskr's sessions aren't Herdr panes.** They live in the daemon's own PTYs. Herdr's remote client would show Herdr's panes, not them.
- It could work by running `rtk attach` inside a Herdr pane on each VM. That's an extra layer to install and keep in step on every machine, and nobody has tried it. UNVERIFIED
- Whether the Ubuntu VMs have Herdr is not known. UNVERIFIED

**Proposal:** SSH only, now. Herdr could be offered later as an option for people who already use it, with clipboard image paste as the gain, and agent-net shows how. PROPOSAL **No dependency, install or setup change is made or proposed here.** Whether to ever add Herdr is your choice (section 11). OPEN

## 9. Scenarios

Each is the proposal at work, with the gateway on an Ubuntu VM and the Mac in a LAN or tailnet. None exists. The diagram lights the parts doing the work at each step.

### You attach on the Mac, and the gateway is on a VM

Your Mac

rtk windowTerminals, Messages and Network tabs

rtk daemonlocal socket, plans the entry

hosts.jsonwritten by you; only source of destinations

claude@maca session

question

directory

Mac's daemon dials the gateway

Ubuntu VM: gateway

Directory and routingrelays a short question; no terminals pass through

question

answer

VM-B's daemon dials the gateway

Ubuntu VM-B

rtk daemonanswers about its own sessions

codex@vmba session

SSH from the Mac straight to VM-B, over the LAN or a tailnet. It does not pass through the gateway.

1. The window opens on the Mac's sessions, as it does today. The tab strip shows Terminals, Messages and Network.
2. The gateway has been sending it on the stream. The daemon passes it to the window with its age. This needs no new gateway behaviour.
3. The tab lists the directory's sessions grouped by host, with "gateway says" and its age.
4. The daemon asks each live host's daemon the short status question through the gateway. Answers arrive row by row, and rows without one say "no answer" with the time.

### Mac to Ubuntu VM over the LAN, with plain HTTP on the gateway

Your Mac

rtk windowTerminals, Messages and Network tabs

rtk daemonlocal socket, plans the entry

hosts.jsonwritten by you; only source of destinations

claude@maca session

question

directory

Mac's daemon dials the gateway

Ubuntu VM: gateway

Directory and routingrelays a short question; no terminals pass through

question

answer

VM-B's daemon dials the gateway

Ubuntu VM-B

rtk daemonanswers about its own sessions

codex@vmba session

SSH from the Mac straight to VM-B, over the LAN or a tailnet. It does not pass through the gateway.

1. The detail line has already told you whether you'd hold input or view.
2. `hosts.json` maps `vmb` to `me@192.168.1.23` and the VM's `rtk` path.
3. Over the same plain-HTTP LAN link the daemons already use. This hop carries a UUID and a few words, not a terminal.
4. `ssh -t -o ConnectTimeout=5 -- me@192.168.1.23 /home/me/.local/bin/rtk attach --expect-session …`. The terminal is encrypted by SSH and doesn't use the gateway's transport.

### The same, over a tailnet

Your Mac

rtk windowTerminals, Messages and Network tabs

rtk daemonlocal socket, plans the entry

hosts.jsonwritten by you; only source of destinations

claude@maca session

question

directory

Mac's daemon dials the gateway

Ubuntu VM: gateway

Directory and routingrelays a short question; no terminals pass through

question

answer

VM-B's daemon dials the gateway

Ubuntu VM-B

rtk daemonanswers about its own sessions

codex@vmba session

SSH from the Mac straight to VM-B, over the LAN or a tailnet. It does not pass through the gateway.

1. `"vmb": {"ssh": "me@vmb.example-tailnet.ts.net"}`. The gateway still lists the host as `vmb`. Only your file connects the two names.
2. Tailscale carries the packets. SSH asks for what it asks for, which may include a Tailscale SSH check. That's SSH and Tailscale's, not `rtk`'s.
3. The tab works the same if the gateway is on the Mac, on a VM in the LAN, or on the tailnet. The gateway's own HTTPS limits are a separate gap, described in the [test guide](../../testing/index.html).

### SSH asks you something, or can't connect

Your Mac

rtk windowTerminals, Messages and Network tabs

rtk daemonlocal socket, plans the entry

hosts.jsonwritten by you; only source of destinations

claude@maca session

question

directory

Mac's daemon dials the gateway

Ubuntu VM: gateway

Directory and routingrelays a short question; no terminals pass through

question

answer

VM-B's daemon dials the gateway

Ubuntu VM-B

rtk daemonanswers about its own sessions

codex@vmba session

SSH from the Mac straight to VM-B, over the LAN or a tailnet. It does not pass through the gateway.

1. A passphrase, a host-key question or a Tailscale check appears in your terminal. You answer it. `rtk` sees none of it.
2. A changed host key, a refusal, or a 5-second connect timeout. The window reconnects to the Mac's daemon.
3. "To enter by hand, run this on vmb: …", the command from the plan's fallback. The row is marked "ssh failed" at that time, apart from the gateway's view.
4. The gateway may call `vmb` live while SSH can't reach it, such as on a different network or a closed port. Both facts stay on the row.

### You're a viewer, you take input, then you return

Your Mac

rtk windowTerminals, Messages and Network tabs

rtk daemonlocal socket, plans the entry

hosts.jsonwritten by you; only source of destinations

claude@maca session

question

directory

Mac's daemon dials the gateway

Ubuntu VM: gateway

Directory and routingrelays a short question; no terminals pass through

question

answer

VM-B's daemon dials the gateway

Ubuntu VM-B

rtk daemonanswers about its own sessions

codex@vmba session

SSH from the Mac straight to VM-B, over the LAN or a tailnet. It does not pass through the gateway.

1. Another window on the VM holds input, so you enter as a viewer. Your typing is refused, and the first Ctrl+C detaches.
2. The VM's daemon moves the hold to you and tells the other window it's now a viewer.
3. The remote window detaches, SSH ends, and the Mac's window reconnects on the Network tab.
4. The hold is released and the session isn't ended.

### The row is old, or the session is gone

Your Mac

rtk windowTerminals, Messages and Network tabs

rtk daemonlocal socket, plans the entry

hosts.jsonwritten by you; only source of destinations

claude@maca session

question

directory

Mac's daemon dials the gateway

Ubuntu VM: gateway

Directory and routingrelays a short question; no terminals pass through

question

answer

VM-B's daemon dials the gateway

Ubuntu VM-B

rtk daemonanswers about its own sessions

codex@vmba session

SSH from the Mac straight to VM-B, over the LAN or a tailnet. It does not pass through the gateway.

1. For up to 15 seconds the gateway still counts it live. CODE [`internal/gateway/liveness.go:17` `liveWindow = 15 * time.Second`](../../../internal/gateway/liveness.go#L17) The row shows the directory's age.
2. "Host says" turns to "no answer" with a time, and Enter is off. Old facts are shown as old.
3. The row held `0192f2b4…` and the host now has `0192f2e7…`. The host's answer says "replaced", and the tab refuses to enter. If you got past that, the remote `rtk attach` would refuse too.
4. The refreshed list shows the new session. Nothing is picked for you.

## 10. Current against proposed, and compatibility

| Capability | Today | Needs |
| --- | --- | --- |
| A tab beside the terminals | Not present. The window has terminals and the F3 log. CODE | A third view, a key, and a tab strip. |
| The directory in the window | The daemon receives it, and the window doesn't. CODE | A field in the snapshot or a window request, with an age. Add-only. |
| Remote host's own answer | Not present. The gateway relays only messages. | A request and answer between paired hosts. An older gateway would answer "not found", and the tab would show directory facts only. OPEN Whether to bump the protocol version. |
| Session ID in status | Not present. CODE | An add-only id field. |
| Attach for an exact session | Not present. | rtk attach --expect-session ID , refusing on mismatch. |
| SSH handover and return | Not present. Bubble Tea can do the handover. | A plan type, a runner, the 255 fallback, and release-and-reconnect. |
| Host mapping file | Not present. | A reader, a validator and a documented example. |
| View-only attach | Not present. Entering takes input for an unheld session. | A separate decision. |
| Several remote sessions at once | Not present, and not proposed. | Would need a forwarded socket and an exact build match. It is not in this ADR. |
| Terminals through the gateway | Not present, and not proposed. | Would change the gateway's job and add an owner credential. |
| Remote worker dispatch | Deferred. ADR-0003 | Unrelated to entering a session you already own. This ADR gives workers no route and takes none. |

### Compatibility

- **Builds.** A window must match its own daemon exactly, and the proposal never changes that. The Mac's window talks to the Mac's daemon, and the VM's window to the VM's daemon, so the Mac and the VM can run different builds, unlike a forwarded-socket design.
- **Remote build lacks `--expect-session`.** The remote `rtk attach` would reject the unknown flag, and the Mac would show the by-hand command. It must not fall back to attaching without the flag.
- **Older daemon on the target** doesn't answer the new question, which looks like "no answer". Entering is then off, not guessed.
- **Status gets a field.** Control messages already add fields without breaking older readers. CODE [`internal/daemon/serve.go:355` `func helloDecision`](../../../internal/daemon/serve.go#L355)

## 11. Decisions

The direction is the user's. The rows marked **built** were implemented as the architect's reading of the user's requests and are untested. The user has not confirmed any of them as decisions, so each stays open until they say so.

| # | Question | Status | Proposal |
| --- | --- | --- | --- |
| 0 | An additional tab in the attached window, following agent-net, not a dashboard. | USER decided | As drawn. |
| 1 | The key and the tab strip: F5, always shown? | USER decided after testing: always-visible, clickable. F5 optional. Built, never run | F5, with the strip always shown. Other keys are free. |
| 2 | The host mapping: file name, location and fields. Missing entry means by-hand command only? | OPEN built as hosts.json | hosts.json beside the other state, with ssh and rtk per host. No guessing. |
| 3 | Build the relayed host question, or start with the directory alone? | OPEN built differently: a central report and snapshot API, no relayed question (1a) | Two stages: first the tab with the directory and local sessions, then the relayed question, remote entry plan and SSH. Splitting is the lead's and your call. |
| 4 | Handover by suspending the same terminal, with release and reconnect? | OPEN built as quit and reopen on the same terminal | Yes. New terminal tabs and Herdr panes stay out. |
| 5 | Enter on other hosts' rows, from inside a remote window? | OPEN built as off | Off, with a note to return to the Mac. |
| 6 | View-only attach, so a row can be looked at without taking input? | OPEN | Defer. The tab says who would hold input before you enter. |
| 7 | Herdr as an optional way in? | OPEN | Not now. No install or dependency change. |
| 8 | Ending sessions, or message counts and text, from the tab? | OPEN | No. Ending stays a command on that machine, and message bodies stay out of the tab. |
| 9 | Hosts that don't answer the new question: can a host switch it off? | OPEN not built; there is no relayed question | Yes, in its own config. |
| 10 | A Mac daemon with no sessions: reach the tab how? | OPEN | Start one with rtk attach --agents NAME , as now. A tab with no terminal isn't proposed. |

## 12. Sources

- **Ratatoskr code:** the files cited above, at commit `f411629`, plus Bubble Tea v2.1.1 for `ExecProcess`. Read, not run.
- **agent-net:** `internal/daemon/enter.go` and the "Enter a session" section of `docs/reference.md`, in `~/Projects/compare/agent-net`. That is not part of this repository, so the line numbers beside its quotations are from the copy read on 2026-11-06 and can change. Read, not run.
- **Herdr:** its install files (`README.md`, `CHANGELOG.md`, receipt) and strings in its binary, read from the Homebrew Cellar. It was not run.
- **Context:** [ADR-0003](../0003-per-host-daemon/index.html), [ADR-0002](../0002-cross-machine-messaging/index.html), the [daemon contract](../../implementation/daemon-contract.md), the [daemon test guide](../../testing/index.html) and the [ground rules](../../architecture/ground-rules.md).
- **The request:** the user's words, relayed by the operator on 2026-11-06. Only the quoted words are the user's own.
- **Not consulted:** OpenSSH and Tailscale documentation, and Herdr's online docs. Claims about their behaviour are marked UNVERIFIED or described as typical.
