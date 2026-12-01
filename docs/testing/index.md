---
title: Testing Guides
summary: 'Three setups, simplest first, then the Network tab. Start with the first:
  if something fails there, the network isn''t the cause.'
---

# Ratatoskr Daemon Testing

Overview

## Testing the daemon by hand

Three setups, simplest first, then the Network tab. Start with the first: if something fails there, the network isn't the cause.

**Changed on this branch (ADR-0009 D14 to D20: implemented, untested).** `rtk gateway` now listens on `0.0.0.0` by default, and port 7777 (the host protocol and the new dashboard at `/ui/`) is **plain HTTP unless `--https`**. The participant API on 7790 stays HTTPS unless `--participant-insecure-http`. The retired flags (`rtk gateway --allow-lan` and `--insecure-http`, `--participant-allow-lan`, and `rtk runtime pair --insecure-http`) are still accepted for one release with a warning, and change nothing. So the commands on this page still work, but **a command that relied on `--allow-lan` alone for HTTPS is now plain HTTP: add `--https`**. Anything that can reach these ports can read them, and the dashboard has no login: firewalling is the exposure boundary.

**The owner reports that the daemon works, with one open bug:** text appears in the prompt box after an answer, and the cause is unknown. That report doesn't say which scenarios it covered, and the team may not run anything (`GR-3`). **Every expected result here comes from reading the code,** not from seeing it work, so tell the team when something differs.

[**1. One Mac**Gateway and two daemons on loopback, with two Claudes and two Codexes. Needs no VM.Supported](#s1)
[**2. LAN, plain HTTP**Gateway on an Ubuntu VM, daemons on another VM and your Mac.Supported](#s2)
[**3. Tailnet**The same machines over Tailscale. **HTTPS on a tailnet isn't supported,** and the page explains the alternatives.Without HTTPS](#s3)
[**4. Network tab and SSH**The Network tab in any attached window lists every host's sessions, and Enter opens one over your own SSH. **Never run.**Untested](#s4)
[**5. Host cards and Graph**A public card per host, polled by the gateway on a schedule and stored in its database, and a third Graph tab. **Includes a real database migration. Never run.**Untested](#s5)
[**7. Participant API**An external adapter, in any language, pairs to the gateway on its own HTTPS listener (port 7790 by default) and messages managed sessions both ways. **Includes a real database migration. Never run.**Untested](#s7)
[**8. OpenRig bridge**An OpenRig operator seat, joined to the gateway by a user-agent sidecar, messages a managed Claude on VM-B and receives its reply. **Skill activation is a walk, not an install. Never run.**Untested](#s8)

### The model

Windows: they come and go

rtk attachholds input

rtk attachviewer

keys

frames

local socket, your user only

Daemon: stays running

rtk daemonPTYs, gates, MCP, database

claude@hostone per daemon

codex@hostone per daemon

send

offer

dials out

Gateway: one

rtk gatewaypairing, routing, ledger

### Rules that apply to every scenario

- **State is per `XDG_STATE_HOME`.** One directory has one daemon, one pairing and at most one `claude` and one `codex`. Commands only find a daemon when that variable matches, so a surprising `no daemon is running` usually means a terminal is missing its `export` lines.
- **Starting is always explicit.** `rtk attach` and `rtk runtime` never start a daemon, and `--agents` is what starts agents. Without it, `rtk attach` only joins what's running.
- **Two separate version checks.** **Between machines:** the gateway checks only protocol 2, and refuses older runtimes, so a gateway and daemons from different builds can work together if they speak it. **On one machine:** a window must exactly match its own daemon's build. If it doesn't, stop the daemon with `rtk daemon stop`, which works across builds, and start it again.
- **Use one explicit build identifier.** Build with `-X main.version=` and a name you choose, and use a new name for each rebuild. Without one, every build is called `dev`, and the window check can't tell them apart.
- **In a window:** F10 detaches, Ctrl+C goes to the agent if you hold input (a second press within a second detaches, and for a viewer the first press does), F6 takes input, F1 and F2 change focus, F3 opens the log, and F4 delivers held messages.
- **The promise is limited.** Agents should survive a closed window or a dropped SSH connection. A reboot ends them, macOS logout is unknown, and after a crash nothing resumes. If a daemon crashes, check for leftover harness processes yourself.
- **The gateway also serves the participant API** (scenario 7) on port 7790 of its `--listen` IP, unless you add `--participant-listen off`. Pick a host port other than 7790.
- **Not included:** workers, a Pi agent, service setup, and attaching across the network. A window always runs on the machine with the daemon.
- **Please send the team:** what differed, the relevant lines of `daemon.log` (`rtk daemon status` names it), and whether Codex asked about hooks. Don't paste credentials or `pairing.json`.

1. One Mac

## Scenario 1: everything on one Mac

A gateway and two daemons on one Mac, with two copies of each harness. Each daemon pretends to be a machine, so this exercises real cross-machine messaging over loopback, with no network to go wrong.

### What this sets up

One Mac. Each `XDG_STATE_HOME` acts as a separate machine

Identity alpha: `~/rtk-test/s1/alpha`

rtk daemonits own socket, lock and database

claude@alphawork/alpha-claude

codex@alphawork/alpha-codex

send

offer

loopback

Gateway: `~/rtk-test/s1/gateway`

rtk gateway127.0.0.1:7791

Ledgerfull message text

offer

send

loopback

Identity beta: `~/rtk-test/s1/beta`

rtk daemonits own socket, lock and database

claude@betawork/beta-claude

codex@betawork/beta-codex

### One message, step by step

1. **Claude calls `ratatoskr_send`.** The call goes to its own daemon over loopback, using MCP. The agent sees only the result.
2. **The daemon sends to the gateway.** If there's no connection, it fails straight away with `gateway_unreachable`. Nothing is queued.
3. **The gateway records it.** The full text goes in the ledger, then it offers the message once on the recipient's stream. If that machine isn't connected, the result is `destination_unreachable`.
4. **The recipient's daemon stores it and acknowledges.** The sender gets `host_stored`. If the session has ended, it gets `session_gone`.
5. **The delivery gate pastes it when safe.** It waits while the agent is busy, at a prompt or has a draft, and it pastes with no window open. Only the daemon pastes, so more windows can't mean more pastes.
6. **The result flows back to the ledger.** `accepted` means the harness took the input, not that the model read it. Nothing is ever resent.

Fill these in

Your checkoutBuild identifier

Commands below update as you type, and Copy warns about anything still blank. The values stay in this browser only. Other placeholders, such as a pairing code, are printed by an earlier step.

### 1Open five terminals

Use ordinary terminal windows or tabs, not a pane that belongs to OpenRig or another tool. Name them so you can follow along. **Each one needs its own lines below, because the state directory is what makes it a separate machine.** A command run without them talks to your normal state directory.

T1 gatewayShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s1/gateway"
```

T2 gateway adminShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s1/gateway"
```

T3 alphaShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s1/alpha"
```

T4 betaShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s1/beta"
```

T5 spare window on alphaShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s1/alpha"
```

Your usual `~/.local/state/ratatoskr` and `~/.local/bin/rtk` stay untouched, because everything lives under `~/rtk-test`.

### 2Build, and make the working directories

Each agent gets its own directory, so that no two can overwrite each other's files. Replace `<BUILD_ID>` with one identifier you choose.

T1 gatewayShell

```
cd "<REPO>"
mkdir -p "$HOME/rtk-test/bin"
go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk" ./cmd/rtk
"$HOME/rtk-test/bin/rtk" --version
```

T1 gatewayShell

```
mkdir -p "$HOME/rtk-test/s1/gateway" "$HOME/rtk-test/s1/alpha" "$HOME/rtk-test/s1/beta"
mkdir -p "$HOME/rtk-test/s1/work/alpha-claude" "$HOME/rtk-test/s1/work/alpha-codex" "$HOME/rtk-test/s1/work/beta-claude" "$HOME/rtk-test/s1/work/beta-codex"
```

Expect

- `rtk --version` prints `rtk` and your build identifier, not `dev`.

**Choose a new identifier every time you rebuild,** such as `daemon-test-2`. It's how a window tells that a daemon came from a different build, and two builds with one identifier look identical.

### 3Start the gateway

Leave it running in T1.

T1 gatewayShell

```
rtk gateway --listen 127.0.0.1:7791
```

Expect

- `gateway listening on 127.0.0.1:7791 (state in ...)`
- `transport: plain HTTP; loopback only`

Port 7791 is only for this guide. If something else is using it, pick another and use it throughout.

### 4Pair the two identities

Each `pair` prints a one-time code that expires in 10 minutes. **Its last line starts with `on that machine:` . Copy only what follows that**, starting at `rtk runtime pair`, and run it in the terminal for that identity.

T2 gateway adminShell

```
rtk gateway pair alpha
```

T3 alphaShell

```
rtk runtime pair --gateway 127.0.0.1:7791 --code <ALPHA_CODE>
```

T2 gateway adminShell

```
rtk gateway pair beta
```

T4 betaShell

```
rtk runtime pair --gateway 127.0.0.1:7791 --code <BETA_CODE>
```

Expect

- `paired as alpha with gateway 127.0.0.1:7791`, and the same for beta.
- `credential saved in ...` names a path under `~/rtk-test`, not your usual state directory.

### 5Start both daemons

T3 alphaShell

```
rtk daemon
rtk daemon status
```

T4 betaShell

```
rtk daemon
rtk daemon status
```

T2 gateway adminShell

```
rtk gateway hosts
```

Expect

- `daemon started (pid N)`, the log path, and `harnesses will inherit the environment of this terminal`.
- `rtk daemon status` shows `link: connected`, `windows: 0` and `sessions: none`. If the link isn't connected yet, run it again.
- `rtk gateway hosts` shows `alpha` and `beta` as `live`.

### 6Start four agents

Start each one from its own directory. F10 detaches and leaves the agent running, so the last `rtk attach` shows both. Answer any trust or hook-review questions in the pane. **Each Codex launch costs one model turn, and these are real agents using your logins.**

T3 alphaShell

```
cd "$HOME/rtk-test/s1/work/alpha-claude"
rtk attach --agents claude
```

T3 alphaShell

```
cd "$HOME/rtk-test/s1/work/alpha-codex"
rtk attach --agents codex
```

T3 alphaShell

```
rtk attach
```

T4 betaShell

```
cd "$HOME/rtk-test/s1/work/beta-claude"
rtk attach --agents claude
```

T4 betaShell

```
cd "$HOME/rtk-test/s1/work/beta-codex"
rtk attach --agents codex
```

T4 betaShell

```
rtk attach
```

Expect

- Press F10 after each of the first two commands in each terminal. It prints `detached; the agents keep running (rtk attach returns to them, rtk daemon stop ends them)`.
- Both panes appear, with headers starting `INPUT HOLDER`. The title says `Gateway connected`.
- A window only shows sessions that existed when it attached, which is why the last `rtk attach` comes after both have started.

**You can't run two of one harness in a single daemon.** Names are fixed as `claude` and `codex`, and `--agents claude,claude` is refused as a duplicate. A second identity is the only way to get a second copy.

### 7Send messages between them

Type these into the panes. They're prompts for the agents, not shell commands.

claude pane in T3Prompt to type into the pane

```
Ask claude@beta which directory it is working in, using ratatoskr_send, and ask it to reply to you.
```

codex pane in T3Prompt to type into the pane

```
Ask codex@beta which directory it is working in, using ratatoskr_send, and ask it to reply to you.
```

claude pane in T4Prompt to type into the pane

```
Ask codex@alpha for a one-word greeting, using ratatoskr_send, and ask it to reply to you.
```

T2 gateway adminShell

```
rtk gateway log --limit 10
```

Expect

- The message appears in the recipient's pane, and the reply comes back. `accepted` means the harness took it, not that the model read it.
- F3 in a window shows received messages, and Tab shows what this identity sent.
- Each message appears in `rtk gateway log`. To see one in full, run `rtk gateway show ID`.
- A bare `codex` only means the agent on the sender's own identity. Other identities need the full `name@host`.

### 8Try several windows

T5 spare window on alphaShell

```
rtk attach
```

Expect

- Both headers in T5 say `VIEWER`. Typing doesn't reach the agent.
- F6 in T5 takes input for the focused pane. It becomes `INPUT HOLDER`, and the same pane in T3 becomes `VIEWER`.
- Ctrl+C in a `VIEWER` pane detaches that window at once, and the agents keep running.
- Press F10 in T5, then run `rtk daemon status` there. The session T5 held shows `no holder`, and T3 stays a viewer of it until you press F6 in T3.

### 9Close the window: the point of this work

Close the T3 terminal window while attached. Open a new one, and give it the T3 lines again.

new T3 alphaShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s1/alpha"
rtk daemon status
rtk attach
```

Expect

- `rtk daemon status` still lists `claude` and `codex`.
- `rtk attach` shows the same agents on their current screens.
- Detach, ask an agent in T4 to message `claude@alpha` while no alpha window is open, then attach again. The message arrived or is held, and F3 shows it.

### 10Check the failure cases

Keep T3 attached, so that you can type into its Claude pane. Detach T4 with F10. T5 should be at a shell prompt from the last step. Run these one at a time.

T4 betaShell

```
rtk daemon stop --session codex
```

claude pane in T3Prompt to type into the pane

```
Send codex@beta a short test message using ratatoskr_send, and tell me the exact result.
```

T4 betaShell

```
cd "$HOME/rtk-test/s1/work/beta-codex"
rtk attach --agents codex
```

claude pane in T3Prompt to type into the pane

```
Send nobody@beta a short test message using ratatoskr_send, and tell me the exact result.
```

T5 spare window on alphaShell

```
rtk attach --agents claude,claude
```

T5 spare window on alphaShell

```
rtk
```

Expect

- Stopping codex on beta prints `session ended: codex`, and `claude@beta` keeps running.
- The send to `codex@beta` gets `session_gone`.
- The new `codex@beta` is a new session and never gets the earlier message. **Note whether Codex asks to review its hooks again.** It may ask once for each state directory, and shouldn't ask on later starts.
- The send to `nobody@beta` gets `unknown_recipient`, with a list of known agents.
- `--agents claude,claude` is refused with `duplicate agent`.
- Plain `rtk` under alpha's state is refused: `another ratatoskr is already running`.

### 11Stop and restart the gateway

Press Ctrl+C in T1, watch a window, then start it again.

T1 gatewayShell

```
rtk gateway --listen 127.0.0.1:7791
```

Expect

- With the gateway down, the title says `Gateway reconnecting — sends unavailable`, the agents keep running, and a send returns `gateway_unreachable`.
- After the restart the title returns to `Gateway connected`. The failed message doesn't arrive, because nothing is resent.

### 12Stop, restart, clean up

Detach T3 and T4 first. Stop T1 with Ctrl+C before the last command. The `rm` removes only this scenario's folder, including its messages and test credentials, so leave it out if you want to look through them. The test binary stays in `~/rtk-test/bin`.

T3 alphaShell

```
rtk daemon stop
```

T3 alphaShell

```
rtk daemon stop --yes
rtk daemon
cd "$HOME/rtk-test/s1/work/alpha-claude"
rtk attach --agents claude
```

T3 alphaShell

```
rtk daemon stop --yes
```

T4 betaShell

```
rtk daemon stop --yes
```

T2 gateway adminShell

```
rm -rf "$HOME/rtk-test/s1"
```

Expect

- `rtk daemon stop` lists the agents and refuses without `--yes`.
- `--yes` prints `daemon stopped` once the process has gone, with no agent left running. If it says `still finishing its shutdown`, tell the team.
- The restarted Claude is a new session, with no memory of the last one and no old messages. If `rtk attach` says the gateway has not been reached yet, the daemon has only just started: run it again.
- Your Claude and Codex logins stay as they were. Codex may keep its records of trusted hooks for these paths.

2. LAN, plain HTTP

## Scenario 2: across machines on a LAN, plain HTTP

A gateway on one Ubuntu VM, a daemon on a second, and a daemon on your Mac, all talking in the clear over your LAN.

**Plain HTTP is readable on this network.** Anyone who can see the traffic can read messages, the pairing code and the credential, and anyone who can redirect it can inject messages into your agents. Use it only on a LAN you trust. If you take the Mac elsewhere, stop its daemon first, because it keeps trying to reach this address and would send its credential to whatever answers.

### What this sets up

Your Mac

rtk daemonpaired as `mac`

claude@macwork/claude

send

offer

LAN: plain HTTP, readable on the network

Ubuntu gateway VM

rtk gateway`--allow-lan --insecure-http`

Ledgerno agents here

offer

send

LAN: plain HTTP, readable on the network

Ubuntu VM-B

rtk daemonpaired as `vmb`

codex@vmbwork/codex

### One message, step by step

1. **Claude calls `ratatoskr_send`.** The call goes to its own daemon over loopback, using MCP. The agent sees only the result.
2. **The daemon sends to the gateway.** If there's no connection, it fails straight away with `gateway_unreachable`. Nothing is queued.
3. **The gateway records it.** The full text goes in the ledger, then it offers the message once on the recipient's stream. If that machine isn't connected, the result is `destination_unreachable`.
4. **The recipient's daemon stores it and acknowledges.** The sender gets `host_stored`. If the session has ended, it gets `session_gone`.
5. **The delivery gate pastes it when safe.** It waits while the agent is busy, at a prompt or has a draft, and it pastes with no window open. Only the daemon pastes, so more windows can't mean more pastes.
6. **The result flows back to the ledger.** `accepted` means the harness took the input, not that the model read it. Nothing is ever resent.

Fill these in

Your checkout on the MacBuild identifierGateway VM's LAN IPGateway VM over SSHVM-B over SSHVM architectureGateway port

Commands below update as you type, and Copy warns about anything still blank. The values stay in this browser only. Other placeholders, such as a pairing code, are printed by an earlier step.

### 1Before you start

Check these, on all three machines.

- **Same network:** the Mac and VM-B can reach the gateway VM, and you can SSH to both VMs with a key or password.
- **Harnesses:** Claude Code on the Mac, and Codex on VM-B, each signed in by running it once. The gateway VM needs neither.
- **Anything already running:** quit any old `rtk runtime` windows, and stop any old `rtk gateway` with Ctrl+C in its own terminal. A gateway still using this address and port makes the bind fail. The new protocol also refuses old runtimes.
- **Existing state:** this guide doesn't touch your old pairings or databases, because it uses its own folders under `~/rtk-test`.
- **Find the gateway's LAN IP** on that VM with `ip -4 addr`. Give it a fixed address with a router DHCP reservation, because hostnames aren't accepted, and a new address means pairing again.

### 2Build with one identifier on all three machines

**One identifier you choose, on all three machines,** set explicitly rather than generated on each. Your checkout should be up to date with `main`. Then use one of the two ways below. **The first is simpler, because the VMs don't need Go.** Run `uname -m` on a VM if you're unsure of its architecture: `x86_64` is `amd64`, and `aarch64` is `arm64`.

M1 MacShell

```
cd "<REPO>"
mkdir -p "$HOME/rtk-test/bin"
go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk" ./cmd/rtk
GOOS=linux GOARCH=<VM_ARCH> go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk-linux" ./cmd/rtk
ssh <GW_SSH> 'mkdir -p "$HOME/rtk-test/bin"'
scp "$HOME/rtk-test/bin/rtk-linux" <GW_SSH>:rtk-test/bin/rtk
ssh <VMB_SSH> 'mkdir -p "$HOME/rtk-test/bin"'
scp "$HOME/rtk-test/bin/rtk-linux" <VMB_SSH>:rtk-test/bin/rtk
```

Or, on each VM with Go 1.27.3: clone and buildShell

```
git clone https://github.com/mngeow/ratatoskr.git "$HOME/rtk-test/src"
cd "$HOME/rtk-test/src"
mkdir -p "$HOME/rtk-test/bin"
go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk" ./cmd/rtk
```

**Why the identifier matters, and what it doesn't do.** A window must match the daemon on its own machine exactly, so a rebuild needs a new identifier and a daemon restart there. The gateway doesn't compare builds: between machines, the only check is gateway protocol 2. Using one identifier everywhere is how you can tell that every machine has the same code. If you clone, build the Mac's copy from the same commit, using the first block's `go build` line.

### 3Open your terminals

Each one needs these lines, which keep this test apart from anything already on that machine. Run the gateway inside `tmux` on its VM, because a gateway stops when its terminal goes away. It isn't a daemon.

G1 gateway VMShell

```
ssh <GW_SSH>
```

G1 gateway VMShell

```
tmux new -s rtk-gateway
```

G1 and G2 on the gateway VMShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s2/gateway"
rtk --version
```

G2 gateway adminShell

```
ssh <GW_SSH>
```

B1 VM-BShell

```
ssh <VMB_SSH>
```

B1 VM-BShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s2/vmb"
mkdir -p "$HOME/rtk-test/s2/vmb" "$HOME/rtk-test/s2/work/codex"
rtk --version
```

M1 MacShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s2/mac"
mkdir -p "$HOME/rtk-test/s2/mac" "$HOME/rtk-test/s2/work/claude"
rtk --version
```

Expect

- `rtk --version` prints your build identifier on all three machines.

In G2, run the `ssh` line first and then the `export` lines. On the Mac, use an ordinary terminal rather than a pane belonging to OpenRig or another tool.

### 4Start the gateway

Leave it running. To leave `tmux` without stopping it, press Ctrl-b then d. To get back, run `tmux attach -t rtk-gateway`.

G1 gateway VMShell

```
mkdir -p "$HOME/rtk-test/s2/gateway"
rtk gateway --listen <GW_LAN_IP>:<GW_PORT> --allow-lan --insecure-http
```

Expect

- `gateway listening on ...`
- The `WARNING: plain HTTP on the LAN` line.
- A reminder to check the firewall if a machine can't reach this port.

**If a machine can't connect,** check that port is open. Only if `sudo ufw status` says active on the gateway VM, allow your LAN with `sudo ufw allow from <your LAN CIDR> to any port <port> proto tcp`. That changes the VM's firewall, so you may want to undo it afterwards. `rtk` never does this itself. `nc -vz <gateway IP> <port>` from the Mac checks that the port is reachable.

### 5Pair the Mac and VM-B

Each `pair` prints a one-time code that expires in 10 minutes. **Its last line starts with `on that machine:` . Copy only what follows that**, starting at `rtk runtime pair`, and run it on the machine named.

G2 gateway adminShell

```
rtk gateway pair mac
```

M1 MacShell

```
rtk runtime pair --gateway <GW_LAN_IP>:<GW_PORT> --code <MAC_CODE> --insecure-http
```

G2 gateway adminShell

```
rtk gateway pair vmb
```

B1 VM-BShell

```
rtk runtime pair --gateway <GW_LAN_IP>:<GW_PORT> --code <VMB_CODE> --insecure-http
```

Expect

- `paired as mac with gateway ...`, and the same for `vmb`.
- `credential saved in ...` names a path under `~/rtk-test`.
- Pairing prints the plain HTTP warning, on both machines.

### 6Start both daemons

M1 MacShell

```
rtk daemon
rtk daemon status
```

B1 VM-BShell

```
rtk daemon
rtk daemon status
```

G2 gateway adminShell

```
rtk gateway hosts
```

Expect

- `daemon started (pid N)`, the log path, and `harnesses will inherit the environment of this terminal`.
- `rtk daemon status` shows `link: connected` on both. If not, it shows `link error:` with the reason.
- `rtk gateway hosts` shows `mac` and `vmb` as `live`.

**VM-B's agents keep the environment of this SSH session,** including `SSH_AUTH_SOCK`, which stops working when the session ends. So `git` over SSH from an agent can start failing later.

### 7Start one agent on each

Sign in to each harness on its machine first, if you haven't. Answer any trust or hook-review questions in the pane. Each Codex launch costs one model turn.

M1 MacShell

```
cd "$HOME/rtk-test/s2/work/claude"
rtk attach --agents claude
```

B1 VM-BShell

```
cd "$HOME/rtk-test/s2/work/codex"
rtk attach --agents codex
```

Expect

- The pane's header starts with `INPUT HOLDER`.
- The title says `Gateway connected (plain HTTP)`.

Want a second copy of a harness across machines? Log in on VM-B, then run `rtk attach --agents claude` from another directory there. The Mac's is `claude@mac`, and that one is `claude@vmb`.

### 8Send a message each way

Type these into the panes.

claude pane on the MacPrompt to type into the pane

```
Ask codex@vmb what machine it is running on, using ratatoskr_send, and ask it to reply to you.
```

codex pane on VM-BPrompt to type into the pane

```
Ask claude@mac what machine it is running on, using ratatoskr_send, and ask it to reply to you.
```

G2 gateway adminShell

```
rtk gateway log --limit 10
```

Expect

- The message appears in the recipient's pane, and the reply comes back.
- A permission prompt appears only on that agent's own machine.
- Each message is in `rtk gateway log`. To see one in full, run `rtk gateway show ID`, which prints its text.

### 9Try a second window, and drop SSH

This is the point of the work on a server.

B2 second SSH to VM-BShell

```
ssh <VMB_SSH>
```

B2 second SSH to VM-BShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s2/vmb"
rtk attach
```

Expect

- B2's header says `VIEWER`, and typing doesn't reach Codex. F6 takes input, and B1 becomes `VIEWER`.
- Close the B1 terminal without detaching, then close B2 as well. Reconnect, repeat the lines above, and `rtk daemon status` still lists `codex`. `rtk attach` returns to it.
- Ask `claude@mac` to message `codex@vmb` while no window is open on VM-B. The message arrives or is held, and shows when you attach.

Whether the daemon survives a macOS logout or a VM reboot isn't promised. A reboot ends it.

### 10Check the failure cases

Detach on VM-B first, then run these one at a time. Ask `claude@mac` to send `codex@vmb` a short test message after each, and to tell you the exact result.

B1 VM-BShell

```
rtk daemon stop --session codex
```

B1 VM-BShell

```
cd "$HOME/rtk-test/s2/work/codex"
rtk attach --agents codex
```

B1 VM-BShell

```
rtk daemon stop --yes
```

B1 VM-BShell

```
rtk daemon
rtk attach --agents codex
```

G2 gateway adminShell

```
rtk gateway unpair vmb
```

Expect

- After `--session codex`: `session ended: codex`, and the send gets `session_gone`.
- After `--agents codex`: a new session, which never gets the earlier message. **Note whether Codex asks to review its hooks again.**
- After `stop --yes`: `daemon stopped`, and the send gets `destination_unreachable`, with the text in the gateway's log.
- After a restart, the earlier message doesn't arrive. If `rtk attach` says the gateway has not been reached yet, run it again.
- Stop the gateway with Ctrl+C in G1: the title says `Gateway reconnecting — sends unavailable`, the agents keep running, and a send gets `gateway_unreachable`. Start it again with the same command, and nothing is resent.
- Cut VM-B's network and send at once: `delivery_uncertain` for up to about 20 seconds, then `destination_unreachable`.
- After `unpair vmb`: within seconds VM-B's title says `Gateway refused — retrying`, and its sends fail with the reason. Do this last, because VM-B then needs pairing again.

All these time limits are guesses, so tell the team if one feels wrong.

### 11Stop and clean up

Each `rm` removes only this scenario's folder on that machine, including its messages and test credentials. Leave it out to keep them. Stop the gateway with Ctrl+C in G1, then type `exit` to close `tmux`.

M1 MacShell

```
rtk daemon stop --yes
rm -rf "$HOME/rtk-test/s2"
```

B1 VM-BShell

```
rtk daemon stop --yes
rm -rf "$HOME/rtk-test/s2"
```

G2 gateway adminShell

```
rm -rf "$HOME/rtk-test/s2"
```

Expect

- `daemon stopped` on each, or `no daemon is running` if you'd already stopped it. Plain `rtk` on the Mac then opens as usual.

3. Tailnet

## Scenario 3: across machines on a tailnet

The same three machines, connected by Tailscale instead of your LAN.

### This page can't test HTTPS on a tailnet, because `rtk` doesn't support it

You asked for tailnet and HTTPS. The code refuses that combination, so this page doesn't pretend otherwise.

| Address | Gateway flags | Traffic between rtk and the gateway | Status |
| --- | --- | --- | --- |
| Tailscale | none | Plain HTTP, inside Tailscale's WireGuard tunnel | Supported. The steps below |
| Tailscale | --allow-lan , or --fingerprint when pairing | Pinned HTTPS | Refused. PlanListen and planTransport allow these on LAN addresses only |
| Private LAN | --allow-lan | Pinned HTTPS | Supported. HTTPS on a LAN |

**What Tailscale gives you instead.** WireGuard encrypts traffic between tailnet devices, so this isn't readable on the network. But it isn't HTTPS: nothing checks the gateway's certificate, and encryption depends on that address really being Tailscale. Any device your tailnet policy allows can reach the port, though it can't do anything without pairing.

**What it would take to add.** A small product change: an explicit gateway opt-in for HTTPS on a Tailscale address, and letting `--fingerprint` through for that class in both flag tables. The pinning, certificate and pairing code already exist and don't depend on the address class. It also changes a recorded decision in ADR-0002, so **it's your decision, and nothing has been changed.**

Tailscale's own `tailscale serve` HTTPS doesn't help today: `rtk` accepts IP addresses only, not hostnames, and trusts only a pinned certificate. Reaching a LAN gateway through a subnet router should work with the LAN HTTPS mode, but it hasn't been checked, it needs tailnet settings this guide doesn't change, and on one LAN the traffic may bypass Tailscale altogether.

### What this sets up

Your Mac

rtk daemonpaired as `mac`

claude@macwork/claude

send

offer

Tailscale: plain HTTP inside WireGuard

Ubuntu gateway VM

rtk gatewayTailscale IP, no HTTPS

Ledgerno agents here

offer

send

Tailscale: plain HTTP inside WireGuard

Ubuntu VM-B

rtk daemonpaired as `vmb`

codex@vmbwork/codex

### One message, step by step

1. **Claude calls `ratatoskr_send`.** The call goes to its own daemon over loopback, using MCP. The agent sees only the result.
2. **The daemon sends to the gateway.** If there's no connection, it fails straight away with `gateway_unreachable`. Nothing is queued.
3. **The gateway records it.** The full text goes in the ledger, then it offers the message once on the recipient's stream. If that machine isn't connected, the result is `destination_unreachable`.
4. **The recipient's daemon stores it and acknowledges.** The sender gets `host_stored`. If the session has ended, it gets `session_gone`.
5. **The delivery gate pastes it when safe.** It waits while the agent is busy, at a prompt or has a draft, and it pastes with no window open. Only the daemon pastes, so more windows can't mean more pastes.
6. **The result flows back to the ledger.** `accepted` means the harness took the input, not that the model read it. Nothing is ever resent.

Fill these in

Your checkout on the MacBuild identifierGateway VM's Tailscale IPGateway VM over SSHVM-B over SSHVM architectureGateway port

Commands below update as you type, and Copy warns about anything still blank. The values stay in this browser only. Other placeholders, such as a pairing code, are printed by an earlier step.

### 1Before you start

Check these, on all three machines.

- **Tailscale:** the Mac and both VMs are on one tailnet with OS-level Tailscale, not userspace networking. Your tailnet policy lets the Mac and VM-B reach the gateway VM on your port. `rtk` never changes that policy.
- **SSH:** you can SSH to both VMs with a key or password.
- **Harnesses:** Claude Code on the Mac, and Codex on VM-B, each signed in by running it once. The gateway VM needs neither.
- **Anything already running:** quit any old `rtk runtime` windows, and stop any old `rtk gateway` with Ctrl+C in its own terminal. A gateway still using this address and port makes the bind fail. The new protocol also refuses old runtimes.
- **Existing state:** this guide doesn't touch your old pairings or databases, because it uses its own folders under `~/rtk-test`.
- **Find the gateway's Tailscale IP** on that VM with `tailscale ip -4`.

### 2Build with one identifier on all three machines

**One identifier you choose, on all three machines,** set explicitly rather than generated on each. Your checkout should be up to date with `main`. Then use one of the two ways below. **The first is simpler, because the VMs don't need Go.** Run `uname -m` on a VM if you're unsure of its architecture: `x86_64` is `amd64`, and `aarch64` is `arm64`.

M1 MacShell

```
cd "<REPO>"
mkdir -p "$HOME/rtk-test/bin"
go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk" ./cmd/rtk
GOOS=linux GOARCH=<VM_ARCH> go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk-linux" ./cmd/rtk
ssh <GW_SSH> 'mkdir -p "$HOME/rtk-test/bin"'
scp "$HOME/rtk-test/bin/rtk-linux" <GW_SSH>:rtk-test/bin/rtk
ssh <VMB_SSH> 'mkdir -p "$HOME/rtk-test/bin"'
scp "$HOME/rtk-test/bin/rtk-linux" <VMB_SSH>:rtk-test/bin/rtk
```

Or, on each VM with Go 1.27.3: clone and buildShell

```
git clone https://github.com/mngeow/ratatoskr.git "$HOME/rtk-test/src"
cd "$HOME/rtk-test/src"
mkdir -p "$HOME/rtk-test/bin"
go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk" ./cmd/rtk
```

**Why the identifier matters, and what it doesn't do.** A window must match the daemon on its own machine exactly, so a rebuild needs a new identifier and a daemon restart there. The gateway doesn't compare builds: between machines, the only check is gateway protocol 2. Using one identifier everywhere is how you can tell that every machine has the same code. If you clone, build the Mac's copy from the same commit, using the first block's `go build` line.

### 3Open your terminals

Each one needs these lines, which keep this test apart from anything already on that machine. Run the gateway inside `tmux` on its VM, because a gateway stops when its terminal goes away. It isn't a daemon.

G1 gateway VMShell

```
ssh <GW_SSH>
```

G1 gateway VMShell

```
tmux new -s rtk-gateway
```

G1 and G2 on the gateway VMShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s3/gateway"
rtk --version
```

G2 gateway adminShell

```
ssh <GW_SSH>
```

B1 VM-BShell

```
ssh <VMB_SSH>
```

B1 VM-BShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s3/vmb"
mkdir -p "$HOME/rtk-test/s3/vmb" "$HOME/rtk-test/s3/work/codex"
rtk --version
```

M1 MacShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s3/mac"
mkdir -p "$HOME/rtk-test/s3/mac" "$HOME/rtk-test/s3/work/claude"
rtk --version
```

Expect

- `rtk --version` prints your build identifier on all three machines.

In G2, run the `ssh` line first and then the `export` lines. On the Mac, use an ordinary terminal rather than a pane belonging to OpenRig or another tool.

### 4Confirm the HTTPS refusal yourself

This should be refused, and start nothing. It's the current behaviour this page describes.

G1 gateway VMShell

```
rtk gateway --listen <GW_TS_IP>:<GW_PORT> --allow-lan
```

Expect

- On this branch (ADR-0009), `--allow-lan` is retired: the gateway starts, prints the retired-flag warning, and ignores it.
- `rtk runtime pair --insecure-http` is likewise accepted with a warning and changes nothing; `--fingerprint` together with `--insecure-http` is refused as a contradiction.

### 5Start the gateway

Leave it running. To leave `tmux` without stopping it, press Ctrl-b then d. To get back, run `tmux attach -t rtk-gateway`.

G1 gateway VMShell

```
mkdir -p "$HOME/rtk-test/s3/gateway"
rtk gateway --listen <GW_TS_IP>:<GW_PORT>
```

Expect

- `gateway listening on ...`
- `transport: plain HTTP; encrypted only if this address really is Tailscale`. **This is the line to read: it isn't HTTPS.**

### 6Pair the Mac and VM-B

Each `pair` prints a one-time code that expires in 10 minutes. **Its last line starts with `on that machine:` . Copy only what follows that**, starting at `rtk runtime pair`, and run it on the machine named.

G2 gateway adminShell

```
rtk gateway pair mac
```

M1 MacShell

```
rtk runtime pair --gateway <GW_TS_IP>:<GW_PORT> --code <MAC_CODE>
```

G2 gateway adminShell

```
rtk gateway pair vmb
```

B1 VM-BShell

```
rtk runtime pair --gateway <GW_TS_IP>:<GW_PORT> --code <VMB_CODE>
```

Expect

- `paired as mac with gateway ...`, and the same for `vmb`.
- `credential saved in ...` names a path under `~/rtk-test`.

### 7Start both daemons

M1 MacShell

```
rtk daemon
rtk daemon status
```

B1 VM-BShell

```
rtk daemon
rtk daemon status
```

G2 gateway adminShell

```
rtk gateway hosts
```

Expect

- `daemon started (pid N)`, the log path, and `harnesses will inherit the environment of this terminal`.
- `rtk daemon status` shows `link: connected` on both. If not, it shows `link error:` with the reason.
- `rtk gateway hosts` shows `mac` and `vmb` as `live`.

**VM-B's agents keep the environment of this SSH session,** including `SSH_AUTH_SOCK`, which stops working when the session ends. So `git` over SSH from an agent can start failing later.

### 8Start one agent on each

Sign in to each harness on its machine first, if you haven't. Answer any trust or hook-review questions in the pane. Each Codex launch costs one model turn.

M1 MacShell

```
cd "$HOME/rtk-test/s3/work/claude"
rtk attach --agents claude
```

B1 VM-BShell

```
cd "$HOME/rtk-test/s3/work/codex"
rtk attach --agents codex
```

Expect

- The pane's header starts with `INPUT HOLDER`.
- The title says `Gateway connected`, without `(plain HTTP)`. That label only appears on a LAN, so **`Gateway connected` here doesn't mean HTTPS.**

Want a second copy of a harness across machines? Log in on VM-B, then run `rtk attach --agents claude` from another directory there. The Mac's is `claude@mac`, and that one is `claude@vmb`.

### 9Send a message each way

Type these into the panes.

claude pane on the MacPrompt to type into the pane

```
Ask codex@vmb what machine it is running on, using ratatoskr_send, and ask it to reply to you.
```

codex pane on VM-BPrompt to type into the pane

```
Ask claude@mac what machine it is running on, using ratatoskr_send, and ask it to reply to you.
```

G2 gateway adminShell

```
rtk gateway log --limit 10
```

Expect

- The message appears in the recipient's pane, and the reply comes back.
- A permission prompt appears only on that agent's own machine.
- Each message is in `rtk gateway log`. To see one in full, run `rtk gateway show ID`, which prints its text.

### 10Try a second window, and drop SSH

This is the point of the work on a server.

B2 second SSH to VM-BShell

```
ssh <VMB_SSH>
```

B2 second SSH to VM-BShell

```
export PATH="$HOME/rtk-test/bin:$PATH"
export XDG_STATE_HOME="$HOME/rtk-test/s3/vmb"
rtk attach
```

Expect

- B2's header says `VIEWER`, and typing doesn't reach Codex. F6 takes input, and B1 becomes `VIEWER`.
- Close the B1 terminal without detaching, then close B2 as well. Reconnect, repeat the lines above, and `rtk daemon status` still lists `codex`. `rtk attach` returns to it.
- Ask `claude@mac` to message `codex@vmb` while no window is open on VM-B. The message arrives or is held, and shows when you attach.

Whether the daemon survives a macOS logout or a VM reboot isn't promised. A reboot ends it.

### 11Check the failure cases

Detach on VM-B first, then run these one at a time. Ask `claude@mac` to send `codex@vmb` a short test message after each, and to tell you the exact result.

B1 VM-BShell

```
rtk daemon stop --session codex
```

B1 VM-BShell

```
cd "$HOME/rtk-test/s3/work/codex"
rtk attach --agents codex
```

B1 VM-BShell

```
rtk daemon stop --yes
```

B1 VM-BShell

```
rtk daemon
rtk attach --agents codex
```

G2 gateway adminShell

```
rtk gateway unpair vmb
```

Expect

- After `--session codex`: `session ended: codex`, and the send gets `session_gone`.
- After `--agents codex`: a new session, which never gets the earlier message. **Note whether Codex asks to review its hooks again.**
- After `stop --yes`: `daemon stopped`, and the send gets `destination_unreachable`, with the text in the gateway's log.
- After a restart, the earlier message doesn't arrive. If `rtk attach` says the gateway has not been reached yet, run it again.
- Stop the gateway with Ctrl+C in G1: the title says `Gateway reconnecting — sends unavailable`, the agents keep running, and a send gets `gateway_unreachable`. Start it again with the same command, and nothing is resent.
- Cut VM-B's network and send at once: `delivery_uncertain` for up to about 20 seconds, then `destination_unreachable`.
- After `unpair vmb`: within seconds VM-B's title says `Gateway refused — retrying`, and its sends fail with the reason. Do this last, because VM-B then needs pairing again.

All these time limits are guesses, so tell the team if one feels wrong.

### 12Stop and clean up

Each `rm` removes only this scenario's folder on that machine, including its messages and test credentials. Leave it out to keep them. Stop the gateway with Ctrl+C in G1, then type `exit` to close `tmux`.

M1 MacShell

```
rtk daemon stop --yes
rm -rf "$HOME/rtk-test/s3"
```

B1 VM-BShell

```
rtk daemon stop --yes
rm -rf "$HOME/rtk-test/s3"
```

G2 gateway adminShell

```
rm -rf "$HOME/rtk-test/s3"
```

Expect

- `daemon stopped` on each, or `no daemon is running` if you'd already stopped it. Plain `rtk` on the Mac then opens as usual.

### +HTTPS on a LAN: the supported way to test HTTPS

This is scenario 2's setup with one difference: the transport. Set it up with scenario 2's steps and placeholders, using these commands in its gateway and pairing steps. They aren't tailnet commands.

G1 gateway VMShell

```
mkdir -p "$HOME/rtk-test/s2/gateway"
rtk gateway --listen <GW_LAN_IP>:<GW_PORT> --https
```

M1 Mac and B1 VM-B, with their own codeShell

```
rtk runtime pair --gateway <GW_LAN_IP>:<GW_PORT> --code <CODE> --fingerprint <FINGERPRINT>
```

Expect

- The gateway prints `transport: HTTPS, self-signed certificate, fingerprint sha256:...`, and creates its certificate in `gateway/tls/` on its first start.
- `rtk gateway pair` prints the complete pairing line, with the fingerprint. Use that rather than typing it.
- Pairing prints `transport: HTTPS, certificate pinned to sha256:...`.
- A wrong fingerprint is refused with `does not match the pinned fingerprint`, and doesn't use up the code.
- The window title says `Gateway connected`.

4. Network tab and SSH

## Scenario 4: the Network tab and SSH entry

The Network tab shows every host's sessions inside an attached window, and Enter on a remote session opens it over your own SSH. This builds on a working scenario 2 or 3: the same gateway, the Mac and VM-B, each with a running agent.

**None of this has ever run.** The API, the tab and SSH entry were written and checked only by `gofmt`, `go vet` and `go build`. Expect defects, and tell the team what you see. The first runs are the point of this scenario. It uses your real SSH keys and config, and `rtk` adds no SSH policy of its own.

### What this sets up

Your Mac

rtk daemonpaired as `mac`

claude@macwork/claude

send

offer

reports up, snapshot down; SSH goes straight from the Mac to VM-B

Ubuntu gateway VM

rtk gatewayreports in memory only

Ledgerno agents here

offer

send

reports up, snapshot down; SSH goes straight from the Mac to VM-B

Ubuntu VM-B

rtk daemonpaired as `vmb`

codex@vmbwork/codex

Fill these in

Your checkout on the MacNew build identifierGateway VM over SSHVM-B over SSHWhat you type to SSH to VM-B (host, user@host or alias)Absolute path of rtk on VM-BVM-B state directory (absolute)VM architecture

Commands below update as you type, and Copy warns about anything still blank. The values stay in this browser only. Other placeholders, such as a pairing code, are printed by an earlier step.

### 1Before you start

Do scenario 2 or 3 up to its agents step first, then stop everything and rebuild. Every machine needs the new build, because the gateway, each daemon and each window must match.

- **Stop the old daemons and the gateway.** `rtk daemon stop --yes` on the Mac and on VM-B ends their agents. Ctrl+C the gateway.
- **SSH works by hand first.** From the Mac, `ssh <VMB_ADDR>` must log in with the key or agent you normally use, from that terminal, with any host-key or passphrase question answered. If it doesn't, SSH entry can't either.
- **The remote `rtk` is found by absolute path,** because a non-interactive SSH command often has no `~/.local/bin` on its path. Find it on VM-B with `command -v rtk` after the `export` lines.
- **Old `./rtk` in the repo:** any `./rtk` there predates the final code. Build fresh with a new identifier.

### 2Build and copy to all three machines

Use a **new** build identifier, because the window check can't tell two builds with one name apart.

M1 MacShell

```
cd "<REPO>"
mkdir -p "$HOME/rtk-test/bin"
go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk" ./cmd/rtk
GOOS=linux GOARCH=<VM_ARCH> go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk-linux" ./cmd/rtk
scp "$HOME/rtk-test/bin/rtk-linux" <GW_SSH>:rtk-test/bin/rtk
scp "$HOME/rtk-test/bin/rtk-linux" <VMB_SSH>:rtk-test/bin/rtk
```

Expect

- `rtk --version` prints your new identifier on all three machines.

### 3Start the gateway and both daemons, with agents

Repeat scenario 2 or 3 from "Start the gateway" through "Start one agent on each". Your earlier pairing is kept if you reuse the same state directories. Detach each window with F10 so both agents keep running.

M1 MacShell

```
rtk daemon network
```

B1 VM-BShell

```
rtk daemon network --json
```

Expect

- A table (Mac) and JSON (VM-B) with `schema: 1`, `local.sessions` listing that machine's agent with a `local_id`, `gateway.state` `connected`, and a `snapshot` listing both hosts.
- A session's `state` is one of `starting`, `idle`, `busy`, `needs_you`, `unknown` or `exited`. **An `unknown` must be shown as unknown, never as idle.**
- No `model` field appears anywhere.
- A host whose daemon has not reported yet reads `no report`, which is not the same as having no sessions.

### 4Watch it change

This checks the long poll and the time-driven flips.

M1 MacShell

```
rtk daemon network --watch
```

B1 VM-BShell

```
rtk attach
```

Expect

- `--watch` reprints when something changes. Typing into an agent on VM-B (a state going `busy` and back) shows up on the Mac within seconds.
- On a quiet network the ages keep moving and do not freeze.
- Stop VM-B's daemon (`rtk daemon stop --yes` on VM-B): within about 15 to 30 seconds its row goes not live, and its report goes stale. **A stale report is history, not proof anything is running.** Start it again and it recovers.
- Ctrl+C the gateway: `gateway.state` becomes `unreachable`, the last snapshot is kept with its age, and `local` is unaffected. Start the gateway again.

`--json` and the table are the same data. The README's "Network tab and SSH entry" section lists the fields.

### 5Open the tab

Every attached window shows a `[Terminals] [Network]` strip on its top row. Click Network with the mouse (F5 also works). You do **not** need `rtk daemon network` first: the window fetches from the moment it attaches.

M1 MacShell

```
rtk attach
```

Expect

- Clicking Network shows the tab at once or within a moment (`waiting for the first answer` first, then data): your Mac's sessions and VM-B's, each with state, how old the fact is, and whether input is held. F5 or Esc returns to the terminals, and the agents never noticed.
- Arrows and PgUp/PgDn move the selection. R refreshes. Your own host's session appears once, not twice.
- Stop the gateway: the tab says so, keeps what it had with its age, and never shows it as live.

### 6Check the strip, the colours, the clicks and the empty window

These are the checks for the always-visible tab and its styling. **Never run before, never drawn.** Rebuild with a new identifier and restart the daemon first, because a window must match its daemon. Tell the team what differs.

M1 MacShell

```
rtk daemon stop --session claude
rtk attach
```

Expect

- **Do they look like tabs?** The top row is a dark bar with two touching blocks,  `Terminals`  and  `Network` : the active one a filled green block with dark bold text, the other muted. Say whether they look and click like tabs (you asked for Herdr-style), and whether the Monokai colours are what you meant. Also try 40 columns, a narrow window, a light terminal theme (expect a seam against the panes), `NO_COLOR=1 rtk attach` (no colours; the active tab is bold and reverse with a `>`), a 256-colour terminal and a window over ssh (colours or symbols may differ there).
- On the Network tab each state has a symbol and a word (`● idle`, `◐ busy`, `▲ needs you`, `? unknown`, `○ exited`), stale facts are amber with an age, and the selected row is highlighted. Harness panes look exactly as before. Click the left and right padding of each tab, not just its name.
- The top row of every window reads `[Terminals] [Network]`, the active one marked with `>`. In a narrow terminal it shortens to `[T] [N]`.
- Click Terminals, then Network, then Terminals. Each click switches the tab and **types nothing into the agent**: the agent's prompt shows no stray text and the pane header does not change to drafting.
- Press the mouse on the strip and drag down into a pane: the click is not forwarded, and a drag that began in a pane still ends normally.
- With no agent running, plain `rtk attach` opens a window on the Network tab (it says `No sessions in this window`, and Terminals says `rtk attach --agents claude,codex`). It does not start a daemon or an agent. With no daemon at all it still exits with `no daemon`.
- `rtk attach --agents claude` when the start fails exits non-zero with the reason and opens no window.
- A session you start while a window is open appears only after you detach and attach again.

Detaching an empty window, or ending it with a signal, prints `detached; no agents were running`. Windows with agents are unchanged.

### 7Write the host map on the Mac

Enter needs `hosts.json` in the Mac's state directory. Use the names exactly as `rtk gateway hosts` lists them.

M1 MacShell

```
cat > "$XDG_STATE_HOME/ratatoskr/hosts.json" <<'EOF'
{
  "version": 1,
  "hosts": {
    "vmb": { "ssh": "<VMB_ADDR>", "rtk": "<VMB_RTK>", "state_home": "<VMB_STATE>" }
  }
}
EOF
chmod 600 "$XDG_STATE_HOME/ratatoskr/hosts.json"
ls -l "$XDG_STATE_HOME/ratatoskr/hosts.json"
```

Expect

- The file isn't group- or world-writable. `rtk` refuses a symlink, a non-regular file, a file owned by someone else, one writable by others, or one over 64 KiB, and says why.
- It is read at each Enter, so you can edit it without a restart.

If your state directory is laid out differently, `rtk daemon status` shows where the daemon keeps its files, and `hosts.json` sits beside `pairing.json`. Check that path first if Enter says there is no mapping.

### 8Enter a remote session over SSH

In the Mac's window click Network, select the `codex` row on `vmb`, and press Enter.

M1 MacShell

```
rtk attach
```

Expect

- The window closes and prints `opening codex@vmb over ssh. F10 inside returns here.`
- Your SSH config, host-key question, passphrase or Tailscale check shows in this same terminal, as with any `ssh`. `rtk` sets none of those.
- You land in a window on VM-B attached to **that exact session**. Its Network tab disables Enter for other hosts, saying to press F10 to return first.
- F10 returns to a fresh Mac window on the Network tab, on the same row, with the data refetched. The agents on both machines kept running.

The command run is `ssh -t -o ConnectTimeout=5 -- <ssh> '<rtk> attach --expect-session <id> --entered-via-ssh'`. Nothing from the gateway becomes a destination, a path or an option.

### 9Try the endings, and check the terminal each time

After each one, check the Mac terminal is normal: typed characters echo, the cursor is visible, the mouse doesn't print escape codes, and Enter and Ctrl+C behave. If it isn't normal, type `reset` and **tell the team which ending did it.**

B1 VM-BShell

```
rtk daemon stop --session codex
```

B1 VM-BShell

```
rtk daemon stop --yes
```

Expect

- **Ended or replaced session (exit 3):** stop codex on VM-B, then press Enter on its stale row on the Mac. It says the session ended or was replaced and opens nothing.
- **No daemon (exit 4):** stop VM-B's daemon, then Enter. It says there is no rtk daemon there.
- **Unreachable or wrong address (exit 255):** break the `ssh` value in `hosts.json`. `rtk` says ssh couldn't connect or the connection ended, and prints the command to type by hand. It can't tell unreachable, timeout, host key, auth and a dropped link apart, so read `ssh`'s own text above it.
- **Missing mapping:** remove the `vmb` entry. Enter shows the command to run on that machine, and runs nothing.
- **Too old remote (exit 2):** only if you put an older build on VM-B. It says to upgrade.

Each ending that exits non-zero should restore the terminal exactly and write a targeted reset, never a full clear. A clean exit needs neither.

### 10The harder cases

These are the ones most likely to expose the terminal handover. Do them last.

M1 MacShell

```
rtk attach
```

Expect

- **`kill` of `rtk`:** Enter a session, then from another terminal `kill` the Mac's `rtk` process (not `ssh`). `ssh` should stop, no new window should open, and the terminal should be normal.
- **`kill -9` of `ssh`:** Enter a session, then `kill -9` the `ssh` process. The terminal should be restored and you should land back on the tab with a message.
- **Ctrl+C while connecting:** Enter a session and press Ctrl+C before it connects. `ssh` should be interrupted, not ignored.
- **Typeahead at the handover:** type quickly while pressing Enter on a row. Anything typed during the 600 ms wait is dropped. A late terminal reply may still leak. **Tell the team if stray characters appear.**
- **Nothing left running:** detach and end every local session, then Enter on a remote row and F10 back. If no local session runs, `rtk` prints the usual no-sessions guidance and exits.

The 600 ms wait is based on reading Bubble Tea's source, not on any test, so these checks are real unknowns.

### 11Stop and clean up

Removes only this guide's folders, like the other scenarios.

M1 MacShell

```
rtk daemon stop --yes
```

B1 VM-BShell

```
rtk daemon stop --yes
```

Expect

- `daemon stopped` on each. Stop the gateway with Ctrl+C, and remove `hosts.json` if you no longer want it.

5. Host cards and Graph

## Scenario 5: host cards, scheduled polling and the Graph tab

Each daemon can publish a read-only card about its host, the gateway polls it on a schedule and keeps it in its database, and a third Graph tab draws the hosts. This builds on the machines of scenario 2 or 3: a gateway VM, the Mac and VM-B, each with a running agent.

**None of this has ever run, and one step changes a real database.** The code is written and was checked only by `gofmt`, `go vet` and `go build`. **The gateway migration has never run against any database.** Copy the gateway's whole state directory first, by hand, and try a copy before your real one. The built-in backup is also unproven. Everything below is "written", never "verified". Whether it looks right is your call.

### What this sets up

Your Mac

rtk daemonpaired as `mac`

claude@macwork/claude

send

offer

the gateway dials in on a schedule to read each public card

Ubuntu gateway VM

rtk gatewaycards and attempts in the gateway database

Ledgerno agents here

offer

send

the gateway dials in on a schedule to read each public card

Ubuntu VM-B

rtk daemonpaired as `vmb`

codex@vmbwork/codex

Fill these in

Your checkout on the MacNew build identifierGateway VM over SSHVM-B over SSHGateway XDG\_STATE\_HOME (absolute)The Mac's Tailscale or loopback IPVM-B's Tailscale or loopback IPThe Mac's rtk state directory (absolute)VM architecture

Commands below update as you type, and Copy warns about anything still blank. The values stay in this browser only. Other placeholders, such as a pairing code, are printed by an earlier step.

### 1Protect your data first

This is the only scenario step that can damage anything, so do it before you build.

G2 gateway adminShell

```
rtk gateway hosts
# then stop the gateway with Ctrl+C in its terminal
cp -a "<GW_STATE>" "<GW_STATE>.copy-before-cards"
ls -l "<GW_STATE>.copy-before-cards"
```

Expect

- A full copy of the gateway state directory exists, with its database file and pairing files, and the gateway is stopped.
- Do the migration steps below on a **copy** of the directory first if you can (set `XDG_STATE_HOME` to the copy in the gateway's terminal). Do not rely on the automatic backup alone.

- **Restarting a daemon ends its agents.** Rebuilding means stopping each daemon with `rtk daemon stop --yes`.
- **Skill scan:** a new daemon scans your user-scope Claude and Codex skill folders by itself at start, in the background, whether or not the card listener is on. It reads files and runs `<harness> --version`, and publishes nothing.

### 2Build and copy to all three machines

Use a **new** build identifier, because the window check cannot tell two builds with one name apart.

M1 MacShell

```
cd "<REPO>"
mkdir -p "$HOME/rtk-test/bin"
go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk" ./cmd/rtk
GOOS=linux GOARCH=<VM_ARCH> go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk-linux" ./cmd/rtk
scp "$HOME/rtk-test/bin/rtk-linux" <GW_SSH>:rtk-test/bin/rtk
scp "$HOME/rtk-test/bin/rtk-linux" <VMB_SSH>:rtk-test/bin/rtk
```

Expect

- `rtk --version` prints your new identifier on all three machines.

### 3Run the unit tests (the first time anything runs)

About 90 test functions were written and only type-checked. Run them before trusting anything else.

M1 MacShell

```
cd "<REPO>"
go test ./internal/gateway/ ./internal/card/ ./internal/skillscan/ ./internal/daemon/ ./internal/link/ ./internal/tui/ ./cmd/rtk/
go test -tags rtktest ./internal/gateway/ ./internal/daemon/ ./internal/tui/
go test -race ./internal/gateway/ ./internal/daemon/
```

Expect

- Everything passes. **Any failure is a defect to report**, with the output. These tests build temporary databases and never touch yours.

### 4An old database is refused by an admin command

Run an admin command with the new binary against the **old, still version 1** database.

G2 gateway adminShell

```
rtk gateway hosts
```

Expect

- A refusal that says the database needs upgrading by the gateway and to start it once. The database is unchanged (compare it with your copy). Admin commands never migrate an existing database.

### 5Start the gateway: the migration

Starting the gateway upgrades an existing database. **This is the step that has never run.** Use the copied state directory first if you can.

G1 gatewayShell

```
export XDG_STATE_HOME="<GW_STATE>"
rtk gateway --listen <the address you used before>
```

Expect

- The gateway prints that it migrated, from version 1 to 2, and the path of a backup next to the database, named `...bak-v1-<time>`.
- The backup is **not empty**, has mode 0600, and opens as version 1. **This tests the one assumption only a run can settle:** that `VACUUM INTO` accepts the empty file created first. If it fails, the gateway stops with a message naming the path, and the database is unchanged.
- Your hosts, pairings and message log match the copy: `rtk gateway hosts`, `rtk gateway log`. An **older** gateway binary now refuses the database as newer than itself. Rollback is: stop, put the `.bak` file back, run the older binary.

The migration runs before the gateway binds its address. A gateway that migrates and then cannot bind stays migrated, so an older binary then needs the backup.

### 6Start the daemons: the card listener is on by default

With no flag, each daemon serves its card on **`0.0.0.0:7778`**, so anyone who can reach that port can read it. `--card-listen ADDR` picks another address and `--card-listen off` turns it off. Changing it means stopping the daemon, which ends its agents.

M1 MacShell

```
rtk daemon
rtk daemon status
```

B1 VM-BShell

```
rtk daemon
rtk daemon status
```

Expect

- Each daemon starts as before. `rtk daemon status` has a `card listener:` line reading `listening on 0.0.0.0:7778, card at URL (readable by anyone who can reach this port)`. Start one agent on each as in scenario 2 or 3.
- **Bind failure:** with something already on 7778 (for example a second daemon under another state directory), the daemon still starts and says `NOT BOUND: the port is already in use (the daemon is running; the card is not served)`, in the log, in `rtk daemon status` and in the Graph tab. Nothing may say ready.
- `--card-listen off` gives `card listener: off`. `--allow-lan` and `--insecure-http` are refused on `rtk daemon` now.
- macOS may ask whether `rtk` may accept incoming connections, because it binds every interface. That has not been seen; note what happens.

### 7Write the Mac's card: edit card.yaml

There are no card commands. The card is the file `daemon/card.yaml` in the Mac's state directory, and the Graph tab shows its path.

M1 MacShell

```
ls -l "<MAC_STATE>/daemon/card.yaml"
"$EDITOR" "<MAC_STATE>/daemon/card.yaml"
```

Expect

- The file exists from the first start, mode 0600, as a commented template. **The card is served at once:** with `description` empty it carries `Ratatoskr host daemon on <name>. The owner has not written a description.`, and the status says **defaulted**. Check the file's bytes are unchanged (the default is never written to it).
- Fill in `description` and save. Within about 2 seconds the card is served. Add a skill with an id, name, description and at least one tag.
- Save something broken (an unknown key, a bad indent, a value that looks like a token, or a path in the description): the daemon keeps serving the **last good card**, and the Graph tab shows the error and its line, without repeating the value. The word "bearer" alone also blocks, which is a known false positive.

### 8Read the card as anyone could

The card is public: no login. Check what a stranger would see.

M1 MacShell

```
curl -i http://<MAC_IP>:7778/.well-known/agent-card.json
curl -i http://<MAC_IP>:7778/.well-known/agent.json
curl -i -X POST http://<MAC_IP>:7778/.well-known/agent-card.json
curl -i http://<MAC_IP>:7778/other
```

Expect

- GET returns the full card as **200** with `Cache-Control: no-store` and **no `ETag`**. Sending `If-None-Match: "anything"` still gives 200 with the full body, never 304. HEAD gives the same status and headers with no body. **POST gives 405** and any other path **404**. `agent.json` returns the same bytes as a compatibility alias.
- **A fresh daemon answers 200.** This is the case the user hit, which used to be a blank 503. To see a 503, save `card.yaml` broken (for example an unknown key), then restart the daemon so no good card has been served. A missing file doesn't do it, because the daemon writes the template at start. Expect `Content-Type: application/json`, `Retry-After: 5`, `Cache-Control: no-store` and `{"error":"card_unavailable","reason":"owner_file_invalid", ...}` with a fixed `action` sentence. It must contain no path, line number or anything from the file. HEAD gives the same status with no body.
- Read the JSON for anything that should not be public: no tokens, credentials, skill bodies, absolute paths, usernames or environment values, and **nothing from `drafting:`** (no preset, argv or pass\_env). Its one interface points at the card's own URL with binding `RATATOSKR-CARD`. The card document follows the v1.0.0 AgentCard field set; the host is not an A2A service.

### 9Tell the gateway where to poll

Only you, on the gateway host, decide where it polls. The target is never read from a card. Targets are IP literals only: a hostname, including a Tailscale MagicDNS name, is refused.

G2 gateway adminShell

```
rtk gateway card-target set mac http://<MAC_IP>:7778
rtk gateway card-target set vmb http://<VMB_IP>:7778
rtk gateway card-target show
```

Expect

- Both targets are listed. Plain http is accepted on loopback, Tailscale and private LAN (RFC 1918) addresses with no extra flag. These are refused with a reason: a hostname, a public address, `100.100.100.100`, a LAN https address without `--fingerprint`, and `--insecure-http`, which is no longer needed. (`100.100.100.200` is also on the deny list but that entry is unverified.)
- Changing a target clears that host's stored card, because the old card came from another endpoint.

### 10Polling with nothing watching

The gateway polls on a schedule (default **5 seconds**, `--card-poll-interval` from 2 seconds to 1 hour), whether or not any window is open. Every poll is a plain GET for the full card, with no `If-None-Match`.

G2 gateway adminShell

```
rtk gateway card-target show
```

Expect

- Within a few seconds, without opening any tab, each host shows a recent good poll and a stored card. Its "polled" age stays under about 5 s.
- **Hosts stay fresh and never read `redirect`.** The committed build showed `redirect` for every host after its first poll, which is the bug you hit. After rebuilding and restarting the gateway with this build, the next poll (within about 5 s) reads fresh. The stored cards are still in the database: nothing is rewritten and there's no migration.
- An unchanged card adds no new revision. Edit the Mac's `card.yaml` description and exactly one new revision appears within a poll or two.
- Stop VM-B's card listener (stop that daemon): the last good card is kept, and the card goes **stale** after about 15 s (the larger of two intervals and 15 s), then **offline** after the larger of 15 minutes and four intervals. **The connection signal (stream and heartbeat) must not change because of it.** And stopping VM-B's heartbeat must not change the card signal. A timeout means the poll failed. It does not prove the process died.

### 11Restart the gateway

A stored card is a record of what the gateway last saw. It is not proof that anything is up.

G1 gatewayShell

```
export XDG_STATE_HOME="<GW_STATE>"
rtk gateway --listen <the same address>
```

Expect

- No second migration. In the Graph tab each host reads as restored from the database, not yet polled, until its first poll. A host becomes fresh only from a new poll.
- Change a LAN certificate and polling for that host pauses until the identical `card-target set` is run again. Unpair a host: its card, revisions and attempts go and the message log stays.

### 12The Graph tab

Inside any attached window.

M1 MacShell

```
rtk attach
```

Expect

- The strip shows  `Terminals` ,  `Network`  and  `Graph`  as touching blocks (27 cells wide,  `T N G`  when narrow). Click Graph. **F7** is an optional shortcut and takes a key a pane received before. A window with no sessions still opens on Network; Graph is one click away.
- At 120 by 26 or more, up to 12 hosts show as a grid; smaller, or more hosts, show a list. Each host is marked `● fresh`, `… stale`, `○ offline`, `? no card` or `✗ rejected` (ASCII `X`). The mark is about the **card**, never about busy or idle. `rejected` means the newest poll was refused (invalid card, oversize body or changed certificate); the last good card is kept and the reason says which.
- Message lines are **sends the gateway decided**, including failed ones, never "delivered". Poll lines show the last poll result and link no two hosts together.
- Select a host: Card, Skills, Security, Capabilities and Raw JSON. A remote host says it is read-only and to edit on that host. The local host shows the `card.yaml` path, whether the file is valid (or needs a description, or has an error at a line), whether a last good card is being served, and the **listener state** with its own mark: `+ listening ADDR`, `- off` or `! not bound REASON`. File validity and listener state are separate, and while listening it says the card is readable by anyone who can reach the port. **r** reloads the file now. **e** only says to edit the file in your own editor. **c** copies the URL only while listening.
- Typing `g` alone runs nothing: it prepares a draft (step 13).
- Typing letters or pasting while in Graph reaches no pane. The URL panel lets you select the URL natively; the copy button says "request sent", never "copied".
- With colour off (`NO_COLOR=1`) the marks and the active tab keep their widths. An older gateway shows "gateway too old". If the graph is too large, card bodies are omitted and the view says so.

### 13Generate a card draft (calls a model: only with your go-ahead)

**This step runs your installed `claude` or `codex` and sends a payload to its model service.** Do it only if you choose to. The presets have never been run.

M1 MacShell

```
grep -A3 '^drafting:' "<MAC_STATE>/daemon/card.yaml"
cp "<MAC_STATE>/daemon/card.yaml" "$HOME/rtk-test/card.yaml.before-draft"
rtk attach
```

Expect

- A confirmation screen with the resolved binary, the exact argv, the exact payload and its byte count, the environment variable names passed, and caveats: for claude, managed-policy hooks still apply and `--permission-prompts` needs Claude Code 2.1.259+. For codex, it may load your skills, hooks and MCP servers. The payload has names, descriptions, harness names and versions only: no skill bodies, paths, usernames or environment. **Enter does nothing. Esc leaves** and nothing has run.
- **y** runs it (up to 120 s). Then a diff against `card.yaml` with generated fields marked, and notices that Accept writes `card.yaml.bak` first and rewrites the file without its comments. **d** discards. Nothing is written yet: compare the file with your copy.
- **a** accepts: `card.yaml.bak` matches your copy, and `card.yaml` holds the draft and is served within about 2 seconds. Edit `card.yaml` between **y** and **a**, and Accept is refused as a conflict, with nothing written.
- Closing the window during a run cancels it. A login failure or a refused flag shows as a failed draft with the file untouched.

In the Graph tab, select the local host and press **g**.

### 14Stop and clean up

Removes only this guide's folders. Keep the copy of the gateway state until you are happy with the migration.

M1 MacShell

```
rtk daemon stop --yes
```

B1 VM-BShell

```
rtk daemon stop --yes
```

Expect

- `daemon stopped` on each. Stop the gateway with Ctrl+C. To roll back the migration: stop the gateway, restore the `.bak` file (or your copy), and run the older binary.

7. Participant API

## Scenario 7: the participant API, for adapters in any language

A small HTTP+JSON API on the gateway lets an external **adapter** pair as a **participant**, register named sessions, send to any registered session and receive through a long-poll inbox. This builds on the machines of scenario 2 or 3: a gateway VM, the Mac and VM-B, each with a running managed agent. You add one participant and check the flows between it and a managed Claude or Codex.

**None of this has ever run, and one step changes a real database.** The gateway code and the Python reference adapter were checked only by `gofmt`, `go vet` and `go build`. **Migration `0003` has never run against any database.** No external harness is claimed to work. Everything below is "written", never "verified".

The authoritative description is the [participant API spec](../spec/participant-api/README.md) and the [implementation contract](../implementation/participant-api-contract.md). The same steps in plain text are in [the scenario 7 README](scenario-7-participant-api/README.md), for reading on a VM. The adapter is the [Python reference adapter](../../integrations/participant-reference-py/README.md), standard library only.

### What this sets up

Your Mac

rtk daemonpaired as `mac`

claude@maca managed session

send

offer

host protocol, unchanged

Ubuntu gateway VM

rtk gatewayhost listener, `:7777`

participant listenerlisten IP, port 7790 by default, HTTPS, `/participant/v1`

poll answer

poll, send, ack

the adapter always dials in; pinned to the certificate SHA-256

Adapter machine (any)

adapter.pyparticipant `pi-lab`, one inbox

coder@pi-laba participant session

### How a message reaches a participant

1. **The adapter parks one long poll.** One inbox per participant serves all its sessions. A poll waits up to 20 seconds, and the adapter asks again at once. A second poll replaces the first.
2. **Claude calls `ratatoskr_send` to `coder@pi-lab`.** Nothing changes on the managed side: the daemon sends to the gateway as usual.
3. **The gateway sees a participant.** If no poll has been seen for about 15 seconds, the answer is `destination_unreachable` at once. Nothing is queued.
4. **The offer answers the parked poll.** The gateway holds it in memory for at most 5 seconds, then takes it back if no poll claimed it.
5. **The adapter acknowledges it as saved.** Claude gets `host_stored`. A claimed offer with no acknowledgement gives `delivery_uncertain`, never a failure.
6. **The other way, the adapter sends.** It posts from `coder` to `claude@mac`, and the gateway routes it like any host send, with the same results.

Fill these in

Your checkout on the MacNew build identifierGateway VM over SSHVM-B over SSHGateway XDG\_STATE\_HOME (absolute)The gateway's Tailscale or LAN IPHost listener portParticipant URL (printed by participant pair)Certificate SHA-256 (printed by participant pair)Credential file on the adapter machinePath of adapter.py on the adapter machineVM architecture

Commands below update as you type, and Copy warns about anything still blank. The values stay in this browser only. The pairing code is printed by step 4 and is never kept here.

### 1Protect your data first

Migration `0003` adds two tables. It has never run against any database, and it runs when the gateway starts. Copy the state directory before you build.

G2 gateway adminShell

```
rtk gateway hosts
# then stop the gateway with Ctrl+C in its terminal
cp -a "<GW_STATE>" "<GW_STATE>.copy-before-participants"
ls -l "<GW_STATE>.copy-before-participants"
```

Expect

- A full copy of the gateway state directory exists, and the gateway is stopped.
- Do the migration on a **copy** if you can: set `XDG_STATE_HOME` to the copy in the gateway's terminal. The automatic backup is also unproven.
- Restarting a daemon ends its agents. You only need to restart the gateway for this scenario.

### 2Build and copy to all three machines

Use a **new** build identifier. Never leave a binary in the source tree.

M1 MacShell

```
cd "<REPO>"
mkdir -p "$HOME/rtk-test/bin"
go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk" ./cmd/rtk
GOOS=linux GOARCH=<VM_ARCH> go build -ldflags "-X main.version=<BUILD_ID>" -o "$HOME/rtk-test/bin/rtk-linux" ./cmd/rtk
scp "$HOME/rtk-test/bin/rtk-linux" <GW_SSH>:rtk-test/bin/rtk
scp "$HOME/rtk-test/bin/rtk-linux" <VMB_SSH>:rtk-test/bin/rtk
```

Expect

- `rtk --version` prints your new identifier on all three machines.
- The adapter needs only `python3` and its one file. Copy `integrations/participant-reference-py/adapter.py` to the adapter machine if that isn't the Mac.

### 3Start the gateway with the participant listener

The participant API has **its own listener**, **on by default** at the IP of `--listen` on **port 7790**, so the usual start command is enough. On a Tailscale or LAN address it is **HTTPS by default**, with the gateway's existing certificate. `--participant-listen ADDR` picks another address, and `--participant-listen off` turns it off.

G1 gatewayShell

```
export XDG_STATE_HOME="<GW_STATE>"
rtk gateway --listen <GW_IP>:<GW_PORT>
# the participant API is now at <GW_IP>:7790; a LAN address needs --allow-lan, as before
```

Expect

- The host lines first, unchanged. Then the participant lines: `participant API listening on ...:7790 (default; --participant-listen to change, --participant-listen off to disable)`, a statement that the transport is HTTPS, the **certificate SHA-256** and the **SPKI key pin**, each labelled as a different rule.
- That it migrated to version 3 (from 2, or from 1 if scenario 5's migration never ran), with the path of a backup next to the database, named `...bak-v<from>-<time>`.
- `participant-endpoint.json` in the gateway directory. The host `endpoint.json` is as before.
- The host side keeps working: `rtk gateway hosts` and your managed agents behave as in scenario 2 or 3.
- With `--participant-listen off` the gateway starts exactly as before this feature, and a stale `participant-endpoint.json` is removed.
- With `--participant-listen <GW_IP>:7795` the API moves there, and the status line no longer says default.
- **On a LAN address** the host's `--allow-lan` is enough for the default, which is HTTPS. With `--allow-lan --insecure-http` the host is plain but the participant API stays **HTTPS**: it is plain only with `--participant-insecure-http`, and then prints a warning. An explicit LAN `--participant-listen` needs `--participant-allow-lan`.
- **Refusals:** `--listen <GW_IP>:7790`, the host on the default port, naming `--participant-listen ADDR` and `off`; something else already on port 7790 (startup fails, with no fallback port); `--participant-listen off` with either participant flag; `--participant-insecure-http` on a loopback address; a public address.

Plain HTTP is only an explicit opt-in, `--participant-insecure-http`, and prints a warning. Loopback is plain without it. This default applies to every scenario: a gateway started as in scenarios 1 to 5 now also serves the participant API on port 7790.

### 4Pair a participant

Pairing works like host pairing: a single-use code, valid 10 minutes, issued by you on the gateway host.

G2 gateway adminShell

```
rtk gateway participant pair pi-lab
rtk gateway participant list
```

Expect

- The code on the first line, `participant: pi-lab`, the API address, and over HTTPS both pins with labels. Copy the URL and the **certificate SHA-256** into the fields above.
- `list` shows `pi-lab` as enrolled, no last poll, not live, 0 sessions.
- **Names:** `rtk gateway participant pair <a host name>` is refused; `rtk gateway pair pi-lab` is refused once `pi-lab` exists; a name that was once a host (even after `unpair`) is refused.
- With the participant listener **off** or the gateway stopped, `participant pair` says so and prints no code.

### 5The adapter pairs, registers and polls

On the adapter machine. `<CODE>` is the code from step 4. Every adapter command runs discovery first.

P1 adapterShell

```
printf '%s' "<CODE>" > "$HOME/pi-lab.code"   # keeps the code out of argv and shell history
python3 "<ADAPTER_PY>" pair --url "<P_URL>" --pin "<P_PIN>" --credential-file "<CRED_FILE>" --pair-code-file "$HOME/pi-lab.code" --participant pi-lab
rm "$HOME/pi-lab.code"
python3 "<ADAPTER_PY>" register coder --url "<P_URL>" --pin "<P_PIN>" --credential-file "<CRED_FILE>"
python3 "<ADAPTER_PY>" poll --url "<P_URL>" --pin "<P_PIN>" --credential-file "<CRED_FILE>"
```

Leave `poll` running in this terminal. It is the long poll: it prints each offer it receives, then acknowledges it as saved.

Expect

- `pair` writes the credential file with mode 0600 and **refuses to overwrite an existing file**. To rotate a credential, move the old file away first. Redeeming the same code again fails with `bad_pairing_code` (400).
- The adapter checks the certificate SHA-256 against the pin **before sending anything**, on every new connection. A wrong pin stops it with a pin failure, having sent nothing. It refuses the SPKI pin: use the certificate SHA-256.
- `participant list` shows a last poll, `live` within 15 seconds, and 1 session.
- A managed Claude or Codex sees `coder@pi-lab` among its peers, with no restart: the gateway pushes the directory.
- The Network and Graph tabs show **no** participant. They show hosts only, by design.
- `poll` exits with code 4 if another poll replaced it, and 5 if the participant was revoked.

The environment variables `RATATOSKR_URL`, `RATATOSKR_PIN` and `RATATOSKR_CREDENTIAL_FILE` can stand in for the three flags. A plain-HTTP listener also needs `--insecure-http` on the adapter.

### 6A managed session sends to the participant

In a managed Claude on the Mac, ask:

M1 MacClaude prompt

```
Use ratatoskr_send to message coder@pi-lab: "hello from Claude".
```

Expect

- The poll terminal prints one offer whose origin is `claude@mac`, written by the gateway, and acknowledges it within 5 seconds. Claude's tool result is `host_stored`.
- `host_stored` means the adapter saved it, not that anyone read it.

### 7The participant sends to a managed session

In a second terminal on the adapter machine. The body is one line from standard input.

P2 adapter, second terminalShell

```
printf 'Is the build green?\n' | python3 "<ADAPTER_PY>" send --from coder --to claude@mac --url "<P_URL>" --pin "<P_PIN>" --credential-file "<CRED_FILE>"
echo "exit: $?"
```

Expect

- The command prints the message id it generated. Exit `0` means `host_stored`: saved, not read.
- The managed session receives the message with the origin `coder@pi-lab`, pasted when its gate allows, like any other message.
- A reply by `ratatoskr_send` to `coder@pi-lab` appears in the poll terminal.
- **Other exit codes, if you provoke them:** `1` for `session_gone`, `unknown_recipient`, `destination_unreachable`, a 4xx refusal, or **not sent** (a connect or pin failure); `3` for anything uncertain (`delivery_uncertain`, `gateway_uncertain`, an unknown result, a 5xx, an ambiguous transport error); `5` for a 401.

### 8Offline fails at once

Stop `poll` with Ctrl+C. Wait about 20 seconds. Then send from a managed Claude to `coder@pi-lab` again.

Expect

- `destination_unreachable`, quickly, with no 5-second wait.
- Start `poll` again: **nothing arrives**. A failure is never replayed.
- The session stays open but not live until you register the same name again.

### 9An uncertain result is never a failure (skipped)

**This step is skipped.** The reference adapter has no way to withhold an acknowledgement: `poll` acknowledges each offer right after printing it. Only an adapter that can hold back its acknowledgement can produce this case.

What you can try instead is a race you may not win: `kill -9` the `poll` process (not Ctrl+C) the instant after a message is printed.

Expect

- If the acknowledgement was lost, the sender sees `delivery_uncertain` after about 5 seconds, not a failure, and `rtk gateway show <ID>` may show it corrected later.
- **Don't report it as a pass unless you saw it.**

### 10Refusals

Each of these should be refused with the stated answer.

Expect

- A send with a bare `to` (no `@`): `400 bad_request`.
- A host credential used on a participant route: `401 unauthorized`, identical to an unknown credential.
- A request with `X-Ratatoskr-Contract: 2`: `400 unsupported_contract`.
- A ninth open session: `409 too_many_sessions`.
- A send from a session name the participant hasn't registered: refused.
- `/participant/v1/...` sent to the **host** address: refused (`400 version_mismatch` or `404`), never served.

Stock `curl` can't check the certificate SHA-256 pin, so use the adapter or a client that can. Never use `curl -k`.

### 11Revoke

G2 gateway adminShell

```
rtk gateway participant revoke pi-lab
rtk gateway participant list
```

Expect

- The command says what it ended (sessions, unused codes), and that a parked poll notices within about 2 seconds.
- The adapter's parked poll is answered `401` within a few seconds and `poll` exits with code 5. Its next call is `401` too.
- `pi-lab` is shown revoked, and the name stays reserved: a host can't take it.
- **Known gap:** managed sessions may keep listing `coder@pi-lab` until the gateway's next directory push.

### 12Clean shutdown

Stop the gateway with Ctrl+C while an adapter's `poll` is parked, then start it again with the participant API off.

G1 gatewayShell

```
export XDG_STATE_HOME="<GW_STATE>"
rtk gateway --listen <GW_IP>:<GW_PORT> --participant-listen off
```

Expect

- The gateway exits within about 5 seconds: the parked poll is cancelled and answered empty, and no listener is left bound.
- Restarting with `--participant-listen off` removes the stale `participant-endpoint.json`.
- To roll back the migration: stop the gateway, restore the `.bak` file (or your copy), and run the older binary.

### 13What to report

The build identifier; which steps you ran; for each, what you saw against the Expect lines; any surprise in the gateway output; and the adapter's own output. Keep the gateway state copy until you are satisfied. **Don't say a step passed unless you ran it.** Don't paste the credential file or a pairing code.

8. OpenRig bridge

## Scenario 8: an OpenRig operator messaging a managed Claude

A user-agent sidecar on your Mac joins the existing OpenRig operator seat to a Ratatoskr gateway as a participant, so the operator can message a managed Claude on VM-B and receive its reply. This builds on a working scenario 2 or 3: the same gateway, the same `vmb` pairing, VM-B's daemon and its Claude.

**Nothing here has been run.** The bridge client, the sidecar and its launchd agent were checked only by `gofmt`, `go vet` and `go build`. **The team has run no command, no SSH, no live-seat action and no message.** No harness is claimed to work, and the skill activation below is a walk, not an install. Everything is **PENDING USER EXECUTION**.

The authoritative description is the [OpenRig bridge contract](../implementation/openrig-bridge-contract.md). The launchd steps live in the [launchd README](../../integrations/openrig/launchd/README.md); this page does not repeat its commands. The same steps in plain text are in [the scenario 8 README](scenario-8-openrig-bridge/README.md). For a first install, the [setup guide](../guides/openrig-setup/README.md) walks the three machines end to end, and [How the OpenRig integration works](../guides/openrig-integration/index.html) explains the pieces.

### What this sets up

Your Mac

kernel operatorseat `operator-agent@kernel`

ratatoskr-openrig serveparticipant `openrig-main`, session `operator`

poll

send, ack

outbound only, HTTPS, pinned to the certificate SHA-256

Ubuntu gateway VM-A

rtk gatewayhost listener `:7777`

participant listener`:7790`, HTTPS

offer

send

the gateway never dials VM-B either

Ubuntu VM-B

rtk daemonpaired as `vmb`

claude@vmbthe managed Claude

### One message, step by step

1. **The sidecar parks one long poll.** It is the only thing that dials: outbound HTTPS, pinned to VM-A's certificate, checked on every new connection.
2. **The operator sends to `claude@vmb`.** `ratatoskr-openrig send` talks to the sidecar's Unix socket, the body on standard input. The operator never holds the credential.
3. **The gateway offers it once.** VM-B's daemon receives it as any managed message, and its Claude is pasted the text.
4. **The daemon's Claude replies to `operator@openrig-main`.** The gateway routes it to the participant's inbox like any other send.
5. **The sidecar acknowledges `saved:true`.** The sender sees `host_stored`, which means saved, never delivered or read.
6. **The text reaches the seat, fenced and labelled.** Every body line is prefixed `|` , a provenance block follows, and OpenRig shows `From: <unknown sender>`.

Fill these in

Your checkout on the MacWhere the bridge binary goes (absolute)Gateway VM-A Tailscale IPGateway VM-A LAN IP (only for the LAN form)Gateway state directory on VM-A (absolute)The certificate SHA-256 value from the `certificate SHA-256 (...)` line, including the `sha256:` prefix (64 lowercase hex) — not the `sha256//` key pinBridge config file on the Mac (absolute)Bridge state directory on the Mac (absolute, preexisting)Pairing code file on the Mac (absolute)Absolute path of rigThe PATH rig needs (must include node)OPENRIG\_HOME

Commands below update as you type, and Copy warns about anything still blank. The values stay in this browser only. The pairing code is never kept here: it is written to the code file by an earlier step and deleted or kept by you.

### 1Before you start

Do this on top of a working scenario 2 or 3. **Reuse** VM-A's gateway state, the `vmb` pairing and VM-B's Claude; do not build a second gateway and do not change `XDG_STATE_HOME` without meaning to. Use **your own** approved way to reach the VMs: this page gives no SSH commands.

- **Networking:** your Mac must reach VM-A on **TCP 7790**, and VM-B must reach VM-A on **TCP 7777**. Allow exactly those flows from those sources (tailnet ACL/grants, or the VM's firewall for the selected address). Do not bind `0.0.0.0` and do not open rules automatically. Permission for 7777 does not imply 7790.
- **HTTPS is the primary path for the participant API**, and a plain-LAN host connection does not change that. An unencrypted participant listener is an optional, deliberately insecure variant for a trusted private network; it needs its own gateway flag and an explicit consent in setup, described in step 3.
- **Pairing rotates a credential.** Pair `vmb` and the participant only if they are not already paired to this gateway, and remember that restarting the gateway can affect live runtimes.
- **The Mac side is not another `rtk` runtime.** It is the OpenRig kernel plus the sidecar. Do not start a Mac runtime for this.

### 2Start the gateway on VM-A

Tailnet form. The participant API is HTTPS on port 7790 of the same IP, by default.

G1 gatewayShell

```
export XDG_STATE_HOME="<S8_GW_STATE>"
rtk gateway --listen <S8_TAILNET_IP>:7777
```

Private LAN instead: the **host** protocol is plain HTTP, and the participant API is still HTTPS.

G1 gatewayShell

```
export XDG_STATE_HOME="<S8_GW_STATE>"
rtk gateway --listen <S8_LAN_IP>:7777 --allow-lan --insecure-http
```

Expect

- The host lines as in scenario 2 or 3, then a participant line naming the address, port 7790, and that the transport is HTTPS.
- Both pin lines printed for the participant listener: the **certificate SHA-256** (the pin a client uses when its TLS library can pin a certificate) and, separately labelled, the **key pin** (a different rule, for clients that can pin only a public key). They are different rules; the bridge uses the certificate.
- No warning about plain HTTP on the **participant** listener on this primary path. If you deliberately took the optional plain-HTTP variant in step 3, the warning is printed instead and the participant lines say the transport is plain.

### 3Pair VM-B and the participant

A second owner terminal on VM-A.

G2 gateway adminShell

```
rtk gateway pair vmb
rtk gateway participant pair openrig-main
```

Expect the `vmb` pairing line, exactly as in scenario 2 or 3. For the participant, the command prints one block; over HTTPS it looks like this (everything in angle brackets is a placeholder — the only real values are the ones your terminal prints):

G2 gateway adminSample output

```
<CODE>
participant: openrig-main
expires in 10 minutes; single use
participant API: https://<VM_A_IP>:7790
certificate SHA-256 (the pin to use when your TLS library can pin a certificate): sha256:<64 lowercase hex>
key pin (a different rule, for clients that can pin only a public key): sha256//<BASE64>
the address above was recorded by the running gateway at its start; if the gateway has stopped or moved, it is stale (checked: <file>)
```

The first line is the one-time code, alone on its line. **Copy the certificate value whole, including the `sha256:` prefix**. The value on the line labelled `certificate SHA-256 (the pin to use when your TLS library can pin a certificate)` takes the form `sha256:` followed by 64 lowercase hex characters: it is the certificate's DER SHA-256 fingerprint. That whole value — prefix included — is what `S8_CERT_PIN` above and the config's `certificate_sha256` take, and it is the pin the bridge compares against the peer certificate. The parser also accepts 64 bare hex digits, but the value to copy and use is the prefixed one from this line.

The next line is a **different rule** and is not that value. The line labelled `key pin (a different rule, for clients that can pin only a public key)` carries `sha256//` and base64: it is a **key** pin, it is not the config value, and the bridge **refuses** it if you put it in `certificate_sha256`. Use the certificate SHA-256 for the config; the key pin is for clients that can pin only a public key, and this bridge is not one of those.

Expect

- A `vmb` pairing line, exactly as in scenario 2 or 3.
- For the participant: the block above, with a single-use code valid 10 minutes, the participant API URL (`https://` and port 7790) and the two pins.
- **The certificate value must come from this terminal**, not from a remote tool or a preflight request.
- The code is shown once. Write it to the code file on the Mac in step 7; it never goes in `argv` or the environment.
- **On a re-pair** (the participant already exists and is not revoked) the command adds one line, between the expiry line and the API line: `this is a rotation: redeeming the code replaces the credential and ends this participant's open sessions`. The old credential stops working when the new code is redeemed.
- **Over plain HTTP there is no certificate pin at all.** The two pin lines are not printed; where the listener needed the explicit opt-in, the gateway's own warning takes their place, so there is nothing to copy: `WARNING: the participant API is served over plain HTTP. The bearer credential, the pairing code and message bodies are readable by anything on the network path, and messages can be injected.` A loopback listener, where plain HTTP needs no opt-in, prints nothing in their place. Either way `certificate_sha256` must be **unset**: no certificate pin may be set for a plain-HTTP URL.
- **The participant API may be `http://` as well as `https://`.** Paste whichever address the gateway prints on its `participant API:` line; nothing asks you to type a flag into a field. This scenario's primary path stays HTTPS, and an `http://` gateway needs one explicit consent in setup: on the review screen, directly above **Use these values?**, **Accept plain HTTP for this gateway? (not encrypted)** starts at **No** and lists the reason - nothing is encrypted, so anything on the network path can read the pairing code, the credential and every message. Continuing with it at No does not fail the step: the wizard stays on the review with the gateway's explanation and applies nothing. Choosing Yes lets setup use the address, the bridge must then run with `--insecure-http`, and the launchd step is skipped. `setup --insecure-http` remains an optional way to accept plain HTTP for the whole run in advance. Leave the certificate pin empty for `http://`: there is nothing to pin, and a pin typed by mistake is refused.

### Optional: a plain-HTTP participant listener

Not the primary path, not recommended, and not exercised by anyone. Two different flags are involved and they are not interchangeable: `--insecure-http` on `rtk gateway` makes the **host** protocol plain and does not touch the participant API; `--participant-insecure-http` is the one that changes the pairing block, and the gateway then warns that the credential and every message are readable on the network path.

G1 gatewayShell

```
export XDG_STATE_HOME="<S8_GW_STATE>"
rtk gateway --listen <S8_TAILNET_IP>:7777 --participant-insecure-http
```

Expect

- The participant listener line says the transport is plain, followed by the gateway's plain-HTTP warning.
- Pair with the flag that asks for a plain block: `rtk gateway participant pair openrig-main --insecure-http`. The block then carries an `http://` address and **no certificate pin lines**, because there is no certificate to pin.
- Setup stages that address normally and, on the review screen, asks **Accept plain HTTP for this gateway? (not encrypted)**, which starts at **No** and says the pairing code, the credential and every message are readable on the path. Accept it only on a network you trust; `certificate_sha256` stays unset.
- The bridge then runs with `--insecure-http` in the foreground, and the launchd step is skipped.

### 4VM-B: one daemon, one Claude

Reuse the existing `vmb` pairing, daemon and Claude if they are already right. Pair only when the pairing must change.

B1 VM-BShell

```
rtk runtime pair --gateway <S8_TAILNET_IP>:7777 --code <VMB_CODE>
rtk daemon
rtk attach --agents claude
```

Expect

- Pairing prints the transport and certificate pin line, as in scenario 3.
- `rtk attach --agents claude` starts **Claude** and not the default Codex. A bare `rtk attach` joins what runs; it does not start an agent.
- The session is `claude@vmb`, which is the address the operator will use.

For the plain-LAN host protocol only, add `--insecure-http` to `rtk runtime pair` and use the LAN IP. Keep Claude signed in as in scenario 2 or 3.

### 5Build the bridge on the Mac

Build **outside** the repository, with the contract's own command. It is a separate Go module.

M1 MacShell

```
cd "<S8_REPO>/integrations/openrig"
go build -o "<S8_USER_BIN>/ratatoskr-openrig" .
"<S8_USER_BIN>/ratatoskr-openrig" --version
```

Expect

- A version line, and **no binary in the source tree**.
- If this exact build command does not match what the module accepts, **stop and report that**: the flags come from the contract, not from a guess.

### RecommendedGuided setup TUI

After building the binary, run setup from an ordinary Mac terminal. It requires terminal stdin and stdout. The setup wizard guides you through all nine steps; it does not start an OpenRig seat.

M1 MacShell

```
"<S8_USER_BIN>/ratatoskr-openrig" setup --config "<S8_CONFIG>"
```

Screens and controls

1. Preflight.
2. Local OpenRig settings and a read-only readiness check.
3. VM-A pairing material: paste the complete masked output block, or use typed URL, certificate pin and code fields. The pin is the full `sha256:`-prefixed certificate SHA-256 value from the VM-A terminal, never the `sha256//` key pin.
4. Review and write the config.
5. Pair only when no credential already exists.
6. Prepare the service and separately consent to install, replace, start or restart.
7. Check readiness.
8. Write the packaged skill and optionally tell the current operator conversation about it.
9. Show the final checklist.

Tab / Shift+Tab move focus; Up / Down move between controls, except in the pairing-method list where they choose Paste or typed fields. Left / Right edit a field, switch a Yes/No answer, or choose a focused button. Home / End, Backspace and Delete edit ordinary fields. Enter advances from a field or question and activates the selected button. PageUp / PageDown scroll; `?` opens full help (in a text field or the paste area it is typed instead). In the masked paste area, bracketed paste is read as one block; Enter adds a newline when typing line by line. The block parses automatically when a line begins with `the address above was recorded`, or use **Read pasted text**; **Clear** wipes it. Parse errors keep content masked for retry or clearing. The typed fallback has URL, certificate pin and masked code fields; Enter advances and Continue stages them. A pasted URL may include the gateway's `participant API:` label and one trailing LF or CRLF; setup trims those before validation. Real interior line breaks are refused without changing the field. No Ctrl+D, Ctrl+F or Ctrl+U shortcuts are used. Esc backs out of a pairing subview and discards that input; from review it returns to the source without discarding the staged review. Esc at a step top level opens **Quit setup?**, with **Stay** focused by default. Ctrl+C uses the same quit path; choosing Quit during an engine operation waits for it to finish. The final checklist exits with Enter or `q`.

Back and Continue remain visible; Back is disabled when it would reopen an already-applied step, and Continue shows its blocking reason when validation or a required field needs attention. The TUI has a progress header, a step sidebar at 80 columns or wider, folded step marks below that width, and a scrolling pane; below 40x12 it asks you to resize. Consent defaults: `check`, `keep`, `use`, and `write` start at Yes. For a staged plain-HTTP address, `allow_http` is shown on review and starts at No. Service `prepare` and `install` start at Yes. Service `replace`, `start` and `restart`, and skill `run` and `checkout`, start at No. Read each proposed change before confirming.

**Errors appear in a dialog** over the screen you are on, carrying the engine's own text and never the pairing code or a credential: **OK** dismisses it, **Retry** re-reads the retained pasted block where that is offered, and **Back** returns to the previous screen. Inline field errors stay on the form, and Continue on a blocked step explains itself in the same dialog. Ctrl+C opens the quit confirmation above it, and **Stay** closes only that.

The launchd path is skipped outside macOS, inside a managed OpenRig seat, and for a plain-HTTP participant API. On the plain-HTTP path setup prints the foreground `serve --insecure-http` command instead, and that process must stay running in a terminal you control. A temporary `go run` binary cannot be installed as the persistent service; install a stable binary and rerun setup. Systemd is outside v1.

The skill walk is user-run and applies to the current conversation only; rerun it after relaunch or compaction. Persistent skill installation through the OpenRig catalog remains a known gap. See the [launchd guide](../../integrations/openrig/launchd/README.md) for service management.

The next steps are the manual config/pair/service fallback. Do not run that route as well as the guided setup.

### 6Manual fallback: write the config

One JSON file, written by you, holding **no secret**. It must be a regular file you own that group and others cannot write, and every path in it must be absolute. Fields are the contract's, §5.

M1 MacShell

```
mkdir -p "<S8_STATE_DIR>" && chmod 0700 "<S8_STATE_DIR>"
mkdir -p "$(dirname "<S8_CONFIG>")"
cat > "<S8_CONFIG>" <<'JSON'
{
  "config_version": 1,
  "participant_url": "https://<S8_TAILNET_IP>:7790",
  "certificate_sha256": "<S8_CERT_PIN>",
  "participant": "openrig-main",
  "session": "operator",
  "operator_seat": "operator-agent@kernel",
  "rig_path": "<S8_RIG_PATH>",
  "rig_env_path": "<S8_RIG_ENV_PATH>",
  "openrig_home": "<S8_OPENRIG_HOME>",
  "state_dir": "<S8_STATE_DIR>"
}
JSON
chmod 0600 "<S8_CONFIG>"
```

Expect

- `rig_path` is the stable global `rig` install (for example under `~/.nvm/.../bin/rig`), **not** a `~/.openrig/run/seat-bin/<hash>/rig` path, whose directory changes.
- `rig_env_path` is the `PATH` given to `rig`, and `rig` is a Node script: that `PATH` must include the directory holding `node`.
- No `OPENRIG_*` variable is ever passed to the job. The child's environment is built from this config only.
- `certificate_sha256` takes the **certificate SHA-256 including the `sha256:` prefix**, copied whole from the `certificate SHA-256 (...)` line in step 3, so the finished line reads `"certificate_sha256": "sha256:<64 lowercase hex>"` — the `sha256:` is part of the value you paste, which is why this example does not add one of its own. It is not the `sha256//` key pin, which the bridge refuses.
- For a plain-HTTP `participant_url` the field must be **unset**: no certificate pin may be set. This scenario is HTTPS.

### 7Manual fallback: pair the sidecar

Create a private empty file first, then paste the code into it with a local editor. Do not put the code in a command, shell history, argv or environment. The client requires mode 0600 and reads at most 4096 bytes of UTF-8.

M1 MacShell

```
(umask 077; set -C; : > "<S8_CODE_FILE>") && chmod 0600 "<S8_CODE_FILE>"
"<S8_USER_BIN>/ratatoskr-openrig" pair --pair-code-file "<S8_CODE_FILE>" --config "<S8_CONFIG>"
```

Expect

- Discovery first: a gateway that does not serve contract major `1` stops the command before the code is redeemed.
- The participant id and the credential path printed; **never the credential**.
- The credential file created `O_EXCL` at mode 0600 **before** the code is redeemed. An existing credential file is refused, not overwritten: move the old one aside deliberately.
- A wrong pin or an unreachable gateway refuses **before** any credential, code or HTTP byte is sent, and never falls back to an unpinned connection.
- Exit `2` means your arguments, config or files are wrong. The code is single-use; delete the code file only if you decide to.

### 8Manual fallback: run the sidecar and install the agent

Run the sidecar from an ordinary shell, not a managed seat. It runs in the foreground and blocks terminal 1:

M1 Mac, terminal 1Shell

```
"<S8_USER_BIN>/ratatoskr-openrig" serve --config "<S8_CONFIG>"
```

While it remains running, use a second terminal for status:

M1 Mac, terminal 2Shell

```
"<S8_USER_BIN>/ratatoskr-openrig" status --config "<S8_CONFIG>"
```

Status reports bridge, gateway, participant API, session, poll, operator seat, rig, counters and limits. It exits `0` only when the gateway is reachable, polling is parked or between polls, and the operator seat is ready; `1` otherwise, `5` if a running bridge reports a revoked credential, and `6` if the sidecar socket is down (no network call). Status shows only the first eight hexadecimal pin digits followed by an ellipsis, and never prints the credential. `status --json` prints structured status. These outputs are source-checked, not observed.

Stop the foreground sidecar cleanly before bootstrapping launchd; never run two sidecars at once. Then follow the [launchd README](../../integrations/openrig/launchd/README.md). Its constraints are untested:

- **A config error exits `2`; the job's `KeepAlive` uses `SuccessfulExit: false` and a 30 s throttle**, so a bad config may cause a restart loop. Check `serve.err.log`.
- The job environment is only `HOME` and `PATH=/usr/bin:/bin`; the child `rig` environment comes from config, with no `OPENRIG_*` variables in the job.
- **`WorkingDirectory` must already exist**, and the socket path must be at most 103 UTF-8 bytes including `/bridge.sock`.
- Logs are `~/Library/Logs/ratatoskr-openrig/serve.out.log` and `serve.err.log`.
- Revocation/replacement writes `stopped.json` and exits `5`/`4`; next start reports it and exits `0`. Pair again or use `serve --resume` only after checking why it stopped.

### 9Manual fallback: tell the operator conversation about the skill

This is **you** running one command from an ordinary terminal, as yourself, never from inside a managed seat. It is a **walk**, not an install.

M1 MacShell

```
rig walk operator-agent@kernel --through "<S8_REPO>/integrations/openrig/skill/ratatoskr-openrig/SKILL.md"
```

Expect

- The file path must point at the reviewed skill in your checkout, and the live operator must have that address before you send. **Check both before running.**
- It tells the **current conversation** the skill text. It is **not** a persistent or native install: re-run it after a relaunch or a compaction, and nothing survives replacement of the conversation.
- Delivery or turn-completion receipts do **not** show comprehension or a working exchange.
- **Known gap:** persistent custom-skill catalog registration for an already-running kernel is unresolved. Do not use `rig skill loadout --apply` as a shortcut, and do not edit OpenRig-owned catalog or state to work around it.

Read-only check if you want to see the seat's existing loadout: `rig skill loadout --seat operator-agent@kernel --json`. Do not add `--apply`.

### 10The round trip

In the operator conversation, ask it to message `claude@vmb`. The client it runs is `ratatoskr-openrig directory` first (to choose an address), then a send with the body on standard input:

M1 MacOperator client

```
"<S8_USER_BIN>/ratatoskr-openrig" directory --config "<S8_CONFIG>"
"<S8_USER_BIN>/ratatoskr-openrig" send --to claude@vmb --config "<S8_CONFIG>" <<'MSG'
Hello from the operator. Which commit are you testing?
MSG
echo "exit: $?"
```

Expect

- `directory` prints one address per line, with `(not live)` where it applies.
- For `host_stored`, stdout prints `host_stored: the other side saved it; delivery and read are not confirmed`, then `id: ID` (and an optional detail line). The exit is `0`; saved is not delivered or read.
- An `unknown_recipient` result prints the directory entries as well as its result and id lines.
- On VM-B, the managed Claude is pasted the text like any managed message.
- The reply goes back to `operator@openrig-main`, and the operator sees it in its own conversation, fenced and labelled.
- The operator's inbox text shows its own `From:` line, which OpenRig renders as `From: <unknown sender>`.

On VM-B, ask the managed Claude to answer in its own pane using the existing MCP tool. Do not run the Mac-only sidecar client there:

B1 VM-B Claude panePrompt to Claude

```
Reply to the operator at operator@openrig-main using ratatoskr_send(to="operator@openrig-main", body="Got it. The build is green here.", reply_to="<INBOUND_ID>").
```

Expect

- The operator receives the text with a provenance block after the body, saying it is untrusted correspondence, not policy and not approval.
- Any local process could imitate that block; the `From:` line proves nothing on its own, which is why OpenRig shows `From: <unknown sender>`.
- **Pasted or `unconfirmed` is not `accepted` or read.**

### 11When it refuses, stops or is uncertain

Expect

- **Exit `0`:** stored by the other side. Say "it was stored", not "it arrived".
- **Exit `1`:** definitely not done. The gateway refused it or decided it was not delivered, or it was provably not sent. Say so.
- **Exit `2`:** your own arguments, config or files. Nothing was sent.
- **Exit `3`:** **uncertain**: it may have been stored. Do not resend under a new id; check first, and only ever retry with the same `--id`.
- **Exit `4`:** another poll replaced this one. This is the **sidecar's** result, not a send's; the sidecar records `stopped.json` and stops.
- **Exit `5`:** the credential is revoked or unknown. The sidecar records `stopped.json` and stops; sends cannot arrive.
- **Exit `6`:** the sidecar is not reachable on its socket. Nothing was sent. Tell the owner; do not start or repair it from a seat.
- **An offer refused** (the operator side reports a refusal) means the seat was not ready, the bridge was busy, the journal was unavailable, or a size or rate limit was hit. Nothing was pasted. The sender sees it as a refusal, never as delivery.

The sidecar survives transient failures by backing off (1, 2, 4, 8, 16, then 30 seconds, capping at 30); a pin mismatch backs off much longer and is logged loudly. A sidecar that exits `4` or `5` stays stopped by design: the marker makes the next start exit `0`.

### 12What to record, and cleanup

Record, and redact anything private:

- the exact text the operator saw, **including its `From:` line** and the provenance block;
- `ratatoskr-openrig status` output (and `--json` if you can);
- the message ids and result words on both sides;
- the last lines of `~/Library/Logs/ratatoskr-openrig/serve.err.log`;
- what differed from the Expect lines above.

**Never paste** the credential, the pairing code, the message bodies, or the config's private paths. **Don't say a step passed unless you ran it.**

Cleanup is yours and deliberate: stop the launchd agent and remove its plist exactly as the [launchd README](../../integrations/openrig/launchd/README.md) says, and revoke the participant with `rtk gateway participant revoke openrig-main` only if you no longer want it. Do not stop OpenRig, the kernel, the operator seat or VM-B's sessions for this, and do not delete the credential, the journal or the logs to tidy up.

**Known gaps.** Nothing here has been run: not the build, pairing, the sidecar, the pin check, launchd, the walk, or one message. The walk's effect on a running Codex conversation is unverified, and persistent skill registration is unresolved. `rig`'s output shapes are unverified, so the seat-ready check may not read what the code expects. The gateway has no rate limiting; the sidecar's limits are guesses. **PENDING USER EXECUTION.**
