---
title: Host Agent Cards, local editing, gateway polling and a Graph tab
status: Proposed
date: '2026-11-07'
summary: ARCHITECTURE DECISION RECORD 0005
---

# Host Agent Cards, local editing, gateway polling and a Graph tab

ARCHITECTURE DECISION RECORD 0005

# Host Agent Cards, local editing, gateway polling and a Graph tab

Every host's daemon publishes one A2A-style Agent Card that describes the host as a whole. The owner writes or edits that card on the host itself, optionally starting from an LLM draft built from the Claude and Codex skills found there. The gateway polls the cards of the hosts paired with it and draws them as a graph in a new third tab, **Graph**, beside Terminals and Network. **The code is written and has passed only `gofmt`, `go vet` and `go build` (darwin and linux). Nothing has been run, no migration has touched any database, and this page has not been opened in a browser. The mockups below are drawings with sample data, not screenshots.**

Status
:   **Proposed 2026-11-07; revised with the user's decisions the same day. Implementation was authorised and is written in the working tree but never run.** [Section 1a](#built) says what was built and where it differs from the proposals below. Items marked PROPOSAL are the architect's suggestions, not decisions. Items marked USER are the user's own decisions as relayed by the operator. The second batch (see [section 1](#decided)) **supersedes** the first draft's proposals for an authenticated-only card, a secret poll key, backoff-driven polling and an in-memory cache.

Corrects
:   The request named the discovery path `/.well-known/agent.json`. The current A2A specification names `/.well-known/agent-card.json`. [Section 1](#correction) shows the evidence and proposes the canonical path plus an optional legacy alias.

Source inspected
:   The A2A v1.0.0 specification page, read on 2026-11-07. Ratatoskr at `2f65bf0` through its authoritative docs and tab code. agent-net under `~/Projects/compare/agent-net`, read only.

Tests
:   **Nothing was run** ([GR-3](../../architecture/ground-rules.md)): not Ratatoskr, not agent-net, no model, no network fetch of any card, no migration, no browser. About 90 new test functions were written and only type-checked. The mockups use invented sample data.

**Labels.**
USER the user's own requirement.
CODE read in source, never seen running.
SPEC read in the A2A specification page.
PROPOSAL the architect's suggestion.
OPEN undecided.
UNVERIFIED an assumption nobody has checked.

With JavaScript off, every tab and step is shown in full and the graph mockup falls back to a table.

## 1. Short answer

**A host card describes the host, not a session.** One card per daemon, covering the host's agent service as a whole: its name, which harnesses and skills its owner declares, how to reach it, and how it must be authenticated. USER wants the node to be the host. PROPOSAL for the card shape.

**The owner edits the card on the host that owns it, and nowhere else.** There is no remote write path. The gateway and every other host see the card read-only. USER

**The gateway polls each paired host's card on a preset schedule**, whether or not anyone is looking at a tab, from an address the owner controls. It stores the cards and the consolidated graph in its own SQLite database. USER This is the first time a Ratatoskr daemon would listen on a network, and the first time the gateway database gets a new migration for this purpose, so [section 5](#polling) designs both honestly.

**The card is public.** The canonical well-known card is an unauthenticated, read-only endpoint, readable by anyone who can reach the address. USER So it carries no secrets ([section 3](#a2a)).

**Publishing a card is not an A2A implementation.** The spec requires a set of operations (SendMessage, GetTask and others) that Ratatoskr does not have. The card therefore declares only the interface that exists. [Section 3](#a2a).

### Decisions from the user, second batch

Quoted as relayed by the operator on 2026-11-07: "I still prefer the gateway to poll on some preset schedule, this is because the gateway needs to check that the daemon is alive anyway. So we will keep that. well-known agent card will be an unauthenticated endpoint. The consolidate graph and each agents agent-card info will be stored in the gateways sql-lite db."

| The user decided USER | What it replaces in the first draft |
| --- | --- |
| The gateway polls on a preset schedule, not only when a tab is open | The first draft proposed a 60 s default with exponential backoff and a card cache that lived in memory. The user's decision makes a preset schedule the mechanism, and failures keep the schedule (section 5). |
| The well-known card is an unauthenticated, read-only endpoint | The authenticated-only card and the separate secret poll key are withdrawn . |
| The consolidated graph and each host's card are stored in the gateway's SQLite database | The in-memory cache and the owner-edited file are withdrawn . A new migration is required (section 5). |

**Not decided, and not changed by this batch:** the exact polling interval (a default is proposed and labelled not selected); the graph edge meanings; whether and which model drafts cards; the discovery-path alias; the Graph key. The node stays the **host**. The phrase "each agents agent-card" is read as **each host daemon's card**, as in the first draft. OPEN If you meant a card per agent session, that is a different design (many more nodes, privacy and churn consequences) and I have not drawn it.

### Correction: the discovery path

|  | Path | Where it comes from |
| --- | --- | --- |
| As requested | /.well-known/agent.json | USER as relayed. |
| A2A v1.0.0 | /.well-known/agent-card.json | SPEC Section 8.2: "Accessing https://{server_domain}/.well-known/agent-card.json ". The operator read sections 8.2 and 14.3 and found the same. My own read of the page agrees: 8.2 verbatim, and 14.3 (well-known URI registration) only as a model summary of the page, so 14.3 is not independently confirmed. |
| Proposed here | /.well-known/agent-card.json as the canonical path, plus an optional alias at /.well-known/agent.json that returns the same bytes | PROPOSAL The alias exists only because the request used that name. Earlier A2A releases may have used it; the page I read lists versions 0.3.0, 0.2.6 and 0.1.0 but I did not read those, so that history is UNVERIFIED . Nothing in this design calls the old path current. |

The spec page carries small inconsistencies (its table says `securityRequirements`, a sample and one operation description say `security`). **Resolved 2026-11-07 by reading the normative source,** `specification/a2a.proto` at the `v1.0.0` tag of the official repository: there is no `security` field and no `preferred_transport`; the fields are `security_schemes` and `security_requirements` (lowerCamel in JSON). The proto marks these AgentCard fields REQUIRED: `name`, `description`, `supported_interfaces`, `version`, `capabilities`, `default_input_modes`, `default_output_modes` and `skills`; and these on a skill: `id`, `name`, `description`, `tags`. SPEC I did not resolve the tag to a commit hash.

| What the user asked | What this design does |
| --- | --- |
| Each daemon has a well-known endpoint following A2A USER | Yes, at the canonical path, with the shape of the A2A card and only the interface Ratatoskr really has (section 3). |
| Generate with an LLM from autodetected Claude and Codex skills, or edit by hand USER (the model choice itself is still open) | Both, but the model call is explicit, previewed and never publishes by itself (section 7). |
| Edit only on the host that owns the daemon USER | A local-socket operation reached from the window on that host. No gateway write route (section 6). |
| Gateway polls across paired hosts to build an interactive graph, following agent-net USER | Poll only paired hosts on a preset schedule at owner-controlled addresses; store cards and graph in the gateway database; build the graph from the cards plus observed messages (sections 5 and 8). |
| New Graph tab beside Terminals and Network USER | Three touching tab blocks, click-first (section 9). |
| Each node is a host; selecting it shows a nicely formatted card USER | Yes. The card view has Card, Skills, Security, Capabilities and Raw JSON (mockups 1 and 2). |

## 1a. What was built (2026-11-07, written, never run)

Source: [the contract](../../implementation/host-cards-contract.md), where the exact names and rules live. The review was static only. The lead read the migrator, the card server, the poller, the dialer, the graph route and the tab code in full and relied on the owning seniors' review for the rest; I spot-read the migrator, its SQL and the dialer and found no defect.

| Piece | As built |
| --- | --- |
| Card listener | Off by default. rtk daemon --card-listen ADDR turns it on at start (the address classes and --allow-lan / --insecure-http rules follow the gateway's). Serves GET and HEAD of /.well-known/agent-card.json and the agent.json alias, with ETag and 304. Turning it on later means rtk daemon stop , which ends every session. |
| Card | Strict when published, tolerant when polled (unknown fields are ignored and counted). The interface is the card's own URL with binding RATATOSKR-CARD . No securitySchemes : the endpoint is unauthenticated, so there is no scheme to declare. Checked against the proto on 2026-11-07: every REQUIRED field is emitted and the JSON names match, and three gaps found by that check (the card description , each skill's description and each skill's tags are REQUIRED by the proto) are now required at publish in the code, still never run. The published revision on disk has no URL by design; the served card gets its own URL when it is served. protocolVersion means "the A2A version this interface exposes", and this interface exposes none, so "1" is our own card-interface version. Even then the host is not an A2A service, so the card never claims one. |
| Editing | Local socket operations and rtk daemon card show\|validate\|publish\|history\|rollback , plus the editor in the Graph tab. The CLI cannot declare skills; only the editor can. No remote write path. The same-user limit stands. |
| Skills | User-scope directories only, read never executed. The scan runs by itself at daemon start , whether or not the listener is on, and runs the existing <harness> --version for a harness with something found. Nothing is published by it. Checked against the official docs on 2026-11-07: ~/.claude/skills is documented as Claude Code's personal (user) location. ~/.agents/skills is documented as Codex's user location (from the tail of the page, which was summarised, so lower confidence). $CODEX_HOME/skills and ~/.codex/skills are not documented as skill directories on any page read; the environment-variable page says CODEX_HOME is the root for "config, auth, logs, sessions, skills", which is an inference, not a statement. They stay as location_verified: false . Both harnesses follow symlinked skill folders; the scanner does not, and lists them as "symlink not followed", so the inventory can be shorter than what a harness loads. |
| Drafting | Not implemented. The only thing built is a fixed status "not configured", a source label for a future model draft and an editor screen that says so. There is no provider, no payload builder, no confirmation step, no model call and no draft parser or diff. The first report called this "plumbing"; that overstated it. A concrete minimal design and the choice it needs from you are in section 7 . |
| Gateway database | A real versioned migrator and four additive tables ( host_card_targets , host_cards , card_revisions , poll_attempts ). Only rtk gateway --listen migrates an existing database, after a VACUUM INTO backup at mode 0600; admin commands refuse and say to start the gateway. The migration runs before the gateway binds, so a gateway that migrates and then fails to bind stays migrated, and an older binary then needs the backup. |
| Targets and poller | rtk gateway card-target set\|show\|clear . IP literals only (no DNS, so a Tailscale MagicDNS name does not work). http on loopback and Tailscale; a LAN target needs https with --fingerprint , or --insecure-http . A deny list refuses metadata and Tailscale service addresses; 100.100.100.200 is on it but unverified . Poll default 60 s ( --card-poll-interval , 10 s to 1 h), jitter, no overlap, no redirects, no proxy, no credentials. Fresh within 2 intervals; offline after max(15 minutes, 4 intervals). Changing a target clears that host's stored card. |
| Graph route | GET /v1/graph (long poll, like /v1/network ). Connection (stream and heartbeat) and card (poll) are separate objects with their own source and age. 768 KiB limit; over it, card bodies are dropped largest first and card_omitted and truncated say so. An older gateway answers 404 and the window says "gateway too old". |
| Edges | messages_seen only, computed from the message ledger ; there is no edges table. A count is sends the gateway decided (failed ones included), never "delivered"; host_stored is the subset that reached a host. |
| Graph tab | A third touching block, 27 cells wide or T N G narrow, click first, F7 optional. A 3 by 4 grid needs 120 by 26; smaller, or more than 12 hosts, shows a list. A fifth mark ✗ rejected (ASCII X ). rejected is wider than first worded: the newest poll was refused for an invalid card, an oversize body or a changed certificate, the last good card is kept, and the reason says which. The curves in this page's mockup are simplified. |

### Known limits

- The public-content check is a block-list of shapes, not a guarantee. It has false positives (the word "bearer" alone blocks a publish) and no username check beyond home-path shapes.
- Not built: an `rtk daemon graph` command, a cap on parked long polls, retention settings.
- The migration, `VACUUM INTO` on a pre-created empty file, the poller, the listener, the graph route and every screen are **unrun**. The user chose to test first, so every check in the [test guide](../../testing/index.html) is marked written, not verified.
- Light themes, mouse on real terminals, narrow widths and the 256/16-colour mapping for the new tab are undrawn, as for the other tabs.

## 1b. Corrections from the user (2026-11-08, ordered, not yet built)

These supersede the matching statements in 1a, sections 3, 6, 7, 9 and 12, which are left as written so the history stays readable. Authoritative text: [the contract, section 13](../../implementation/host-cards-contract.md). Quoted words are the user's as relayed by the operator.

| The user said | What changes |
| --- | --- |
| "The default for the daemon is to start and listen on 0.0.0.0 on a default port, this can be changed if CLI args are provided" USER | The card listener is on by default at 0.0.0.0:7778 (the port is my default). --card-listen ADDR overrides it and off disables it. The --allow-lan / --insecure-http rule is dropped for the card, which is public by this decision, so nothing sensitive may be in it. A failed bind never stops the daemon and is shown as not bound: reason ; the card is never called ready unless it is listening . The gateway accepts plain-http card targets on loopback, Tailscale and private LAN addresses. |
| "Why is the LLM generated card not implemented? I asked for it" USER | I left it unbuilt waiting for a provider choice instead of building a default. That was my error. It is now ordered: Graph tab key g , a confirmation showing the exact payload, a diff, and Accept (which backs up card.yaml first), through claude or codex presets set in card.yaml . Flags must come from official documentation; untested until the user allows a run. |
| "cards should be stored as yaml file, there is no need to have cli commands to publish, show, bla bla bla, just edit a static file" USER | The card is card.yaml in the daemon state directory. The owner edits it; the daemon reloads on change and keeps the last good card when an edit is invalid. The daemon card commands, publish, history, rollback and the revision store are removed. The gateway's storage of polled cards is unchanged. |
| "The card is not that huge anyway. [...] default polling interval is 5 seconds" USER | No conditional polling: the daemon always returns a full 200 and the gateway validates and stores the latest card every poll (an unchanged card adds no revision and does not wake the graph). Default 5 s , range 2 s to 1 h. This also removes a bug in which a 304 was recorded as a redirect. Written, never run. |
| Operator requirement NOT A USER QUOTE | Drafting settings ( preset , argv , pass_env ) are private and can never appear in the served card, which is built by an explicit field projection. No keys in the YAML. |

**As built (2026-11-08, written, never run).** The listener, the YAML file, the field projection and model generation are all in the working tree; details and the riskiest assumptions are in [contract section 14](../../implementation/host-cards-contract.md). Points worth knowing here: the listener has three visible states (`listening`, `off`, `not bound`) and a bind failure never stops the daemon; an invalid edit keeps the last good card; accepting a model draft **rewrites `card.yaml` and keeps comments only in `card.yaml.bak`**; the `claude` and `codex` presets were taken from the vendors' pages and have never been run, and Codex may load the owner's skills, hooks and MCP servers, which the confirmation screen says. Every daemon now opens a read-only port on all interfaces by default, so nothing sensitive may be in a card. **Fresh start (2026-11-08):** my first design wrote a template whose empty description made the card invalid, so a new daemon answered a blank 503. That was my error. An empty description now serves a valid default one-sentence card, in memory, and the file is never rewritten; with no card at all the endpoint returns 503 with a short JSON reason and no file details ([contract section 15](../../implementation/host-cards-contract.md)). Written, never run. The mockups below still show the earlier editor, publish and history screens; they are kept as the record of the first design.

## 2. Mockups

**Superseded details in the mockups (2026-11-08).** The mockups were drawn before three decisions and still show a 60 s schedule, ETags and "304 unchanged", the publish/history editor, and an off-by-default listener. Read them as layout only. Current behaviour: a 5 s schedule, a full 200 on every poll with no ETag or 304, a `card.yaml` file, and a listener on by default ([section 1b](#corrections)).

Sample data throughout: five invented hosts. Nothing here was drawn by the real program. A terminal cannot reproduce the rounded boxes, hover colours or smooth lines of this page; the real tab would use box-drawing characters in the same Monokai palette as the existing tabs. PROPOSAL

### The strip grows from two blocks to three

The existing strip is two touching blocks on the title row. CODE committed in `d6d100d`, never run; see [the styling spec](../../implementation/tui-styling-spec.md). This adds  `Graph`  as a third block. Pick a width.

rtk attach · tab strip

TerminalsNetworkGraph

27 cells: ` Terminals ` (11) + ` Network ` (9) + ` Graph ` (7). Click any block. The whole block is the hit box, padding included.

TNG

9 cells: ` T N G `. Under 9 cells the strip is clipped, as today.

TerminalsNetworkGraph

A window with no sessions still opens on Network, as built. Graph is one click away. The Graph tab needs no session, because it reads the gateway, not a terminal.

Click a block · **F5** Network (existing) · **F7** Graph *proposed* · Esc leaves a tab

- **Rows do not change.** The strip stays on the title row, so the chrome stays seven rows. CODE from the contract; the tab code was never run.
- **No prefix mode and no per-agent tabs.** Same as the two-tab decision. A new key is only a shortcut, never the only way. PROPOSAL F7. OPEN F6 and F10 are taken; F7 to F9 were unused when last read.
- **Colour off:** the active block is bold and reverse with a leading `>`, as for the existing tabs.

### Graph overview

Each box is a **host**. Lines are explicit: two layers you can switch. Click or press Enter on a host; arrow keys move to the nearest host in that direction; Tab cycles; Esc clears. Try the freshness filter.

rtk attach · mac

TerminalsNetworkGraph

Graph · gateway on vma · 5 hosts paired · polled on a schedule (default proposed: every 60 s, not selected) · loaded from the database, then live

messages seen (last 24h)
 gateway polling state
show all hostsfresh onlyhide stale and offline

mac and vmb: 23 messages, last 14:02
mac to vmc: 2 messages, last 11:20
vmb to vma: 3 messages, last 13:48
vma● live · gateway
mac● live · this host
vmd? no card
vmb● live · 12s
vmc… stale 4m

**Node** = one host. Its mark is card freshness only: ● fresh … stale ? no card ○ offline. It says nothing about whether agents there are busy or idle.

**—>** messages the gateway routed between two hosts in 24h. Arrow = direction. Faint = nothing in the last hour.

**spoke** (polling layer) = the gateway's last poll of that host: solid ok, dashed stale, red failed. It links no two hosts to each other, and a good poll proves only that the card endpoint answered.

No edge is inferred from skills, names or card text.

No host selected. Click a host or press Tab then Enter.

**Tab** next · **arrows** nearest · **Enter** select · **r** raw JSON · **e** edit (this host only) · Esc clear

Without JavaScript: hosts are vma (gateway), mac, vmb, vmc, vmd. Edges seen: mac and vmb exchange messages (23), vmb to vma (3), mac to vmc (2, old). vmc is stale (last good card 4 minutes ago). vmd has no card.

### A host's card, formatted

What opening a node shows. Pick a host, then a section. The sample data is the same as in the overview.

rtk attach · mac · Graph · host card

TerminalsNetworkGraph

**c** copy card URL · **r** raw · **e** edit (only where the card is owned) · Esc back to the graph

Without JavaScript the card view is not drawn. The same fields are in sections 3 and 7, and the mac sample card is printed in full in section 3.

### The local editor and its validation

Only on the host that owns the daemon, opened from that host's own window. Three states.

rtk attach · mac · Graph · edit card

Edit the card of mac · you own this host · published rev 7 · working copy differs by 2 fields

name
:   mac

description
:   Ratatoskr host daemon on mac. Review and ADR drafting agents.

skills
:   3 declared (4 detected, 1 not declared)

interface
:   https://mac.example.ts.net:7443/ratatoskr/v1 *derived, not editable*

version
:   8 *set on publish*

✓ **Valid.** 0 errors, 1 note: "description is 71 characters; cards are shown cut at 120."

Fields marked *derived* come from the running daemon and cannot be typed over, so a card cannot advertise an endpoint that is not listening.

The hint line: **Ctrl-S** validate and save the working copy · **P** publish rev 8 (shows the diff first) · **D** discard working copy · Esc close.

rtk attach · mac · Graph · edit card

Edit the card of mac · published rev 7 stays live

✗ **Cannot publish: 2 errors.** Nothing was changed. Rev 7 is still what the gateway sees.

1. `skills[2].tags` is required and empty. Add at least one tag, for example `detected`.

2. `supportedInterfaces[0].url` is derived and was edited by hand. Reset it with **U**.

Errors are shown with the field and the fix, never as a raw schema dump. The checks run on this host; there is no model in the loop.

rtk attach · mac · Graph · edit card

Another editor changed the working copy

▲ The card on this host moved from rev 7 to rev 8 while you were editing (a second window on this host published at 14:09, source `window`). Your base was rev 7.

Choose: **M** merge by field (you decide each conflict) · **V** view theirs · **K** keep yours and publish as rev 9 · Esc keep editing.

Same user, same host, two windows is the only way this happens. It is stated so the editor never silently overwrites a revision.

### Detect, optionally draft with a model, diff, publish

Five screens, one per step. The model call is step 2 and happens only if you press the key. Steps 1, 4 and 5 involve no model.

rtk attach · mac · Graph · skills found

Found on this host at 14:05 (scan took 40 ms, nothing was executed)

SKILLHARNESSSCOPEEVIDENCEDECLARE

review-diffClaude Code 2.xuserSKILL.md, hash 3f9a…[x]

write-adrClaude Code 2.xuserSKILL.md, hash b71c…[x]

summarizeCodex 0.xuserSKILL.md, hash 9d02…[x]

release-notesClaude Code 2.xproject: ratatoskrSKILL.md, hash 51e8…[ ] not host-wide

A skill found is a candidate, not a claim. Project skills are listed but are not declared host-wide unless you choose to. **D** draft with a model · **M** write by hand · **Space** toggle.

rtk attach · mac · Graph · draft with a model

This will call a model. Review exactly what leaves this host.

provider
:   Claude Code, headless *chosen by you; none is pre-selected*

model
:   claude-sonnet-5-5 *your choice*

sends
:   host name · 3 skill names · 3 front-matter descriptions · harness names and versions · scope words (user/project)

never sends
:   skill bodies · file paths · usernames · environment · credentials · session text · your existing card unless you tick "improve my current card"

size
:   1.2 KB, shown below

may cost
:   tokens on your account with that provider

```
{"host":"mac","skills":[{"name":"review-diff","description":"Review a diff for…","harness":"Claude Code 2.x","scope":"user"}, … 2 more]}
```

**Y** send · **N** cancel. Nothing has been sent yet.

rtk attach · mac · Graph · draft

Draft received · 11 s · source: model · not yet your card

The draft is a suggestion in a working copy. It does not replace anything. Edit it, or go on to the diff. Fields you edited by hand earlier are kept, and the draft cannot overwrite them without your say.

The model returned text. It was parsed as a card; the endpoint, security and version fields in it were ignored because those are derived from the running daemon.

rtk attach · mac · Graph · publish rev 8

Changes against published rev 7

```
  "name": "mac",
- "description": "Ratatoskr host daemon on mac.",
+ "description": "Ratatoskr host daemon on mac. Review and ADR drafting agents.",
  "skills": [
+   {"id": "codex:user:summarize", "name": "summarize", …, "tags": ["codex","user","detected"]},
    … 2 unchanged
  ]
```

✓ Valid · 1 source note: description came from the **model draft**, skills from **detection**, name from **you**.

**P** publish rev 8 · Esc back

rtk attach · mac · Graph · published

Published rev 8 at 14:09 by window on mac

Served now, to anyone who can reach it. The gateway still shows rev 7 until its next scheduled poll (default proposed 60 s, not selected); the graph says "polled 14 s ago, rev 7" until then. **Before publishing, the editor checked the card for token-like strings, absolute paths and skill bodies and found none**, because the published card is public.

Revisions 1 to 8 are kept with who or what changed each field (you, detection, model draft) and when. **H** history · **B** roll back to rev 7 as rev 9.

### A remote host's card: read-only, with a way to the owner

rtk attach · mac · Graph · vmb

TerminalsNetworkGraph

vmb · rev 5 · fetched by the gateway 12 s ago · READ-ONLY HERE

The owner of this card is the daemon on vmb. **There is no edit key on this screen.** The gateway has no write route, and neither does your Mac.

to change it
:   Open a session on vmb from the Network tab (Enter starts `ssh -t …` as ADR-0004 designs), then use vmb's own window, Graph tab, key **e**.

or
:   Run the same on the machine itself.

This is the SSH entry of ADR-0004 and stays separate. This design adds no new way to reach vmb.

### Scheduled polling: fresh, stale, offline and the failures

Graph · polling

HOSTLAST POLLRESULTCARDNEXT

vmb12 s ago200 changedrev 5in 48 s

mac20 s ago304 unchangedrev 7in 40 s

A 200 means the endpoint answered at that time. A 304 confirms the endpoint is reachable and the card has not changed. Neither says a single session is active.

Graph · polling

HOSTLAST GOODLAST TRYCARDNEXT

vmc4 min agotimeout after 5 srev 3 (last good)next on schedule

… **Stale:** no good poll for more than 2 intervals. The last good card stays visible, labelled with its age. A timeout means **the poll failed**. It does not prove the daemon process died, and it says nothing about the agents. The graph never infers idle or down.

Graph · polling

HOSTLAST GOODLAST TRYCARDNEXT

vme3 h agoconnection refusedrev 2 (3 h old)next on schedule

○ **Offline** after 15 minutes without a good poll (proposed, not selected). Kept, dimmed, with the age. Unpairing deletes it at once. The existing heartbeat and stream are what say whether the host is connected to the gateway; this view adds a second, separate signal.

Graph · polling errors

✗ **vmx:** the certificate does not match the fingerprint the owner pinned for this host. Polling for it stops and is reported, never retried silently. (Only if pinning is configured for that host.)

✗ **vmy:** it answered with a redirect to another address. Redirects are not followed. Polling continues at the old address and the redirect is reported.

✗ **vmz:** the card is larger than the 256 KiB cap. The poll is rejected, the last good card is kept, and nothing is stored from the oversized body.

✗ **vmw:** the card failed validation (`skills[0].id` missing). The last good card is kept and marked "newer card rejected, 2 min ago".

? **vmd:** 404. The host is paired but has published no card. This is shown as "no card", not as an error.

### What the gateway keeps in SQLite, and what a restart shows

A view of the stored rows, plus the same Graph tab right after a gateway restart. Sample data. The table names are proposals, not a schema. PROPOSAL

gateway database · host\_cards and the ledger

host\_cards · one current row per paired host

HOSTREV · ETAGLAST OKLAST TRYRESULT

mac7 · a73f…14:09:0214:09:02304

vmb5 · 5d20…14:08:5014:08:50200

vmc3 · 0b6e…14:05:1114:09:00timeout

vmdnonenever14:09:01404

edges · computed from the message ledger, not stored twice

FROMTOKIND24 H · DECIDED / HOST\_STOREDSOURCE

macvmbmessages\_seen23 / 21gateway ledger

vmbvmamessages\_seen3 / 3gateway ledger

The nodes are not stored separately. A count means sends the gateway decided, including failed ones; `host_stored` is the subset that reached a host. No message bodies in the graph, no session text, no skill bodies.

gateway database · card\_revisions, poll\_attempts

card\_revisions · vmb · only when the card changed, newest 20 kept

rev 5fetched 14:02etag 5d20…4,812 bytesvalid

rev 4fetched 11:40etag 2c91…4,700 bytesvalid

poll\_attempts · vmc · newest first, last 7 days or 1,000 rows

14:09:00timeout5,000 msno card changelast good kept

14:08:00timeout5,000 msno card changelast good kept

14:05:1120084 msrev 3valid

A rejected card is recorded as a failed poll with the reason. It never replaces the last good revision.

rtk attach · mac · Graph · gateway just restarted

TerminalsNetworkGraph

Graph · gateway on vma restarted 8 s ago · showing the stored graph

? Every host reads **"from the database, not yet polled"** with the time the row was last confirmed: mac 14:09:02, vmb 14:08:50, vmc 14:05:11 (last good).

The first scheduled poll runs within one interval, and each host changes to fresh, stale or offline **only from that poll**. Nothing is shown as live from a row alone.

A stored row is a record of what the gateway saw, not proof that anything is up now. The heartbeat and stream remain what say whether a host is connected.

## 3. What the card is, and what it is not

### It is a host's aggregate service card, not a session card

One card per daemon. The node in the graph is the host, so the card says what the host's Ratatoskr service offers. It does not describe one session, and a session does not get a card. USER node = host. Session detail stays in the Network tab.

### Publishing a card is not implementing A2A

The spec's operations table lists, among others, `SendMessage`, `SendStreamingMessage`, `GetTask`, `ListTasks`, `CancelTask` and `SubscribeToTask`, and says all implementations must support them independent of binding. SPEC Section 3.1, 5.3. The spec does not define "complete implementation" as a phrase; the list above is its closest statement. Ratatoskr has none of these operations: it has its own gateway wire protocol (version 2) for messages. So:

- **No fake endpoint.** The card lists only an interface that is really listening. It does not point at a SendMessage URL that does not exist.
- **An honest custom binding.** `protocolBinding` is an "open form" string whose core values are `JSONRPC`, `GRPC` and `HTTP+JSON`. SPEC 4.4.6. **As built:** `RATATOSKR-CARD` with `protocolVersion` `1`, and the interface's `url` is **the card's own URL**, the one thing that really exists. It means "discovery metadata only; no task operations". (The first draft showed `RATATOSKR-GATEWAY` and a `/ratatoskr/v1` URL; that advertised an endpoint the daemon does not have and was dropped.) UNVERIFIED How third-party A2A clients treat an unknown binding; they may ignore the interface, which is the intent.
- **The card is public and read-only.** USER It answers GET at the canonical path without authentication. Any party that can reach the address can read it, so it is written as a public document (below). SPEC 8.1 says a server MUST make an Agent Card available, which a public card satisfies; it still does not make the host an A2A server.
- **Capabilities say false.** `streaming`, `pushNotifications` and `extendedAgentCard` are `false`, because none exists.
- **Future A2A service.** A real A2A server (SendMessage and the rest, mapped onto the existing message ledger) is a separate ADR. It would add a `JSONRPC` or `HTTP+JSON` interface to the same card. This design leaves room for it and does not authorize it. **Update 2026-11-08:** that A2A service (ADR-0006) is [deferred](../deferred/0006-a2a-deferral/index.html); host cards are unchanged and remain metadata, not a service.
- **It does not replace the current transport.** MCP, hooks, gates, pairing, TLS pinning and the gateway's message routes are untouched. USER / existing constraints.

### The card fields we would publish

From the spec's AgentCard table (4.4.1), with required marks as the page gave them. SPEC

| Field | Req. | Source in this design | State |
| --- | --- | --- | --- |
| name | Yes | The host name the gateway lists (from pairing), editable label | owner-written |
| description | Yes | Owner text, or an explicitly accepted draft | owner or draft |
| supportedInterfaces | Yes | Derived : the card's own URL, binding RATATOSKR-CARD , version 1 . Not editable. | discovered at run time |
| version | Yes | The published revision number, as a string | set on publish |
| capabilities | Yes | Honest booleans (all false today) plus one extension, urn:ratatoskr:host-card:v1 , carrying evidence per skill | derived plus extension |
| defaultInputModes , defaultOutputModes | Yes | text/plain | fixed |
| skills | Yes | Owner-declared entries chosen from detected candidates (section 7) | owner-declared |
| securitySchemes , securityRequirements | No | Not emitted. Their shapes were not verified against the A2A source, so they are left out rather than guessed. Nothing in the card grants or describes access. | absent |
| provider , documentationUrl , iconUrl , signatures | No | Not used at first. Signing is possible later; the TLS pin covers the channel. | absent |

Per-skill provenance has no home in `AgentSkill` (its fields are `id`, `name`, `description`, `tags`, `examples`, modes and `securityRequirements`), so it lives in the extension's `params`, keyed by skill id. PROPOSAL The shapes of `SecurityScheme` and `SecurityRequirement` were not read in full; the Raw JSON in the mockups shows them only as an illustration. UNVERIFIED

### A public card must contain no secrets

Because anyone with network reachability can read the card, the daemon builds it from an allow-list and refuses to publish anything else. PROPOSAL

- **Never in the card:** tokens, keys, pairing credentials, poll or session secrets, full skill bodies, absolute file paths or usernames, environment values, session text, prompts, working directories, or the contents of any config file.
- **In the card, deliberately public:** host name, a description the owner wrote, skill names and the short descriptions the owner chose to declare, harness names and versions, the interface URL. The owner sees this list in the editor and a "this card is public" notice before publishing.
- **A best-effort check at publish time** looks for token-like strings, path-like strings and oversized skill text and blocks the publish with a readable reason. It is a safety net, not a guarantee; the allow-list is the real control.
- **Honest cost.** A public card reveals which hosts run Ratatoskr, what they call themselves and which skills they declare, to anyone who can reach the port. That is reconnaissance value on a shared network. The listener is therefore off until the owner turns it on, and it should be bound to an address the owner picked.

### Four different things that all get called a "skill"

| Thing | What it proves | What it does not prove |
| --- | --- | --- |
| A SKILL.md found on disk | A file with that name existed at a scan time, in a scope, with a content hash | That any session loads it, that it works, or that anyone approved it |
| An A2A skill in the card | The owner declared this capability to others | That a SKILL.md exists, or that the capability works |
| An enforced permission | (Nothing here. The card grants no permission.) | The card is information, not a gate. Hooks and gates are unchanged. |
| A verified ability | (Nothing here. No test or probe is run by this feature.) | Nothing in the graph says an agent can do it |

The Graph UI uses these four words separately and never merges them: "found", "declared", "allowed", "verified". Only the first two exist in this design.

## 4. What exists today

### It can

- Pair a host with the gateway and authenticate it with a credential. Every daemon dials the gateway; the gateway never dials a daemon. CODE ADR-0002 and the network contract.
- Hold each host's network report in memory with a revision, long-polled by `GET /v1/network`, and drop it on unpair. Reports are not in the database; cards will be. CODE [network contract](../../implementation/network-api-contract.md) (committed 2f65bf0).
- Route messages between paired hosts through the gateway.

### It can't

- **Listen on a network.** A daemon serves a local Unix socket only. CODE the ADR-0004 section "what exists today".
- Be reached by the gateway. Reachability today runs outward only; a host behind NAT works because it dials out.
- Detect or list skills, or store a card. No such code exists.
- Say which host messaged which, beyond routing each message. Whether the gateway keeps a per-pair count is UNVERIFIED.

Same-user limit, unchanged: agents run as the owner's OS user, so any of them can read credential files or call the daemon socket. This design does not claim to isolate them. CODE contract, "Honest limit".

## 5. Scheduled polling, liveness and storage

Polling reverses the direction of every connection in the system. Today hosts dial out. With polling, **the gateway dials in**, on a schedule. That is a new network listener on every polled daemon, with its own address, TLS and firewall story, and none of it exists today. USER chose a preset schedule because the gateway needs to check that a daemon is alive anyway.

| Question | Answer |
| --- | --- |
| Who decides to poll? | USER The gateway, on a preset schedule, for every paired host that has the card listener enabled. Not only while a Graph tab is open. |
| What interval? | USER Superseded 2026-11-08: the user chose a default of 5 seconds . The flag range is 2 seconds to 1 hour, the request timeout is 4/5 of the interval, and a host is fresh within the larger of 2 intervals or 15 seconds ( contract section 16 ). Earlier proposal: 60 seconds, 10 seconds to 1 hour. |
| Overlap, jitter, deadlines? | PROPOSAL At most one poll in flight per host (no overlap). Start times jittered by up to 10 percent so hosts are not all hit together. Connect deadline 3 s and total deadline 5 s. A body above 256 KiB is rejected. UNVERIFIED These numbers have never been tried. |
| Failure handling? | PROPOSAL A failed poll is recorded and the schedule continues at the same interval, because a regular liveness check is the point. Hammering is prevented by the interval floor and no-overlap rule, not by exponential backoff. OPEN Whether a long-dead host should drop to a slower schedule. |
| Redirects? | None are followed. A 3xx is a failed poll that is reported. |
| Who listens? | The daemon, only when the owner turns the card listener on. It serves GET on the canonical path (and the optional alias) and nothing else: no sessions, no control, no writes. PROPOSAL Off by default. |
| Authentication? | USER None. The card endpoint is unauthenticated and read-only. The first draft's separate secret poll key is withdrawn, so polling needs no secret and there is no credential to rotate or leak. |
| Which address is polled? | PROPOSAL Only an address the owner entered on the gateway side for that paired host. It is never read from a card, a message, a skill or the host's own report, so a host cannot make the gateway poll somewhere new by editing its card. Only paired hosts are polled; there are no arbitrary URLs. |
| SSRF and reachability policy? | PROPOSAL The stored address is checked when entered: the resolved IP must be in a range the owner allowed for that host (LAN, tailnet or an explicit address). Loopback, link-local and cloud-metadata addresses are refused unless that exact host is set so. The gateway sends no credential to it. |
| Transport security? | PROPOSAL HTTPS with an owner-controlled certificate fingerprint pinned for that host, as the recommendation. SPEC A2A says an interface URL must be absolute HTTPS in production (4.4.6) and production traffic must be encrypted (7.1). Because the card is public, the confidentiality of the body matters less than its integrity : without TLS a network attacker could alter the card on the way to the gateway. OPEN Whether plain HTTP is allowed on a trusted LAN. No tailnet HTTPS support exists today and none is claimed. |
| Cache and revalidation? | USER Superseded 2026-11-08: none. The card is small, so every poll is a full GET and the daemon always answers 200 with the complete card, ignoring If-None-Match ; the gateway validates and stores the latest card each time, makes no new revision for an unchanged one, and does not wake the graph. A 304 is now only an error from an unexpected daemon. Earlier proposal: conditional requests with If-None-Match and the card's ETag, a hash of the canonical card. SPEC 8.6: servers SHOULD send ETag, clients SHOULD use conditional requests. |
| Revocation? | Unpair removes the host's card, revisions and edges from the database in the same transaction. A changed certificate stops polling for that host and is reported, never retried silently. |

### Four kinds of evidence, kept apart

The user's reason for polling is liveness, so the page is exact about what each poll result proves. USER / standing rule: never infer idle or alive from the wrong thing.

| What the gateway saw | What it shows | What it does not show |
| --- | --- | --- |
| 200 with a valid card | The card endpoint answered at that time, and the card is that content | That the daemon is healthy beyond answering, or that any session is active |
| 304 Not Modified (superseded: no longer used) | Formerly: the endpoint is reachable and the card has not changed. Now an unexpected response, recorded as an HTTP-status error, never success and never a redirect | Anything about sessions; it also refreshes no card content |
| Timeout, refusal, 4xx/5xx, redirect, invalid card | That poll failed, with the reason | That the daemon process died. A sleeping laptop, a closed port, a firewall or a route can all look the same. |
| Endpoint alive | The listener is up | That harness sessions are running, busy or idle. Session state stays in the existing report and the Network tab. |

### The existing heartbeat and stream stay authoritative

The user's rationale does not delete or replace any health mechanism. Today the gateway counts a host live while its stream is open and its heartbeat is under 15 seconds old. CODE `internal/gateway/liveness.go` as cited in ADR-0004. That mechanism is **unchanged** and remains what says whether a host is connected. The scheduled poll adds a second signal about the card endpoint. The Graph tab shows the two separately; where they disagree (stream alive, card endpoint down, for example) it says so rather than picking one. Replacing the heartbeat with polling would need its own reviewed design. OPEN Whether poll results should ever feed the "live" flag; this ADR does not propose it.

### Gateway database: what is stored

USER The consolidated graph and each host's card are stored in the gateway's SQLite database. This **replaces** the first draft's in-memory cache and its "no migration" position. **A new schema migration is required.** The earlier network report stays in memory and is not stored. Names below are proposals, not a schema. PROPOSAL

| Proposed table | One row per | Holds | Retention |
| --- | --- | --- | --- |
| host_cards | paired host | The last good card (JSON text), revision, ETag, content hash, last_ok_at , last_attempt_at , last result and a short error. The current projection. | Deleted with the host on unpair |
| card_revisions | changed card | Older good cards, the revision number, ETag, hash, fetched time, size | Newest 20 per host (proposed) |
| poll_attempts | poll | Time, outcome (200, 304, timeout, refused, redirect, invalid, oversize, certificate), status, duration, and a short reason | 7 days or 1,000 rows per host, whichever is smaller (proposed) |
| no edges table | host pair | Edges are a query over the existing messages table: one rolling 24-hour count per ordered host pair, count (sends the gateway decided, failed ones included) and host_stored (the subset that reached a host). Durable because the ledger is. | The ledger has no retention code today |

- **Never stored:** message bodies, session text, skill bodies, environment, credentials. Only what the public card already contains, plus metadata about polling.
- **Integrity.** A card is validated and size-checked before it is written. An invalid or oversized card is recorded as a failed poll and **never replaces** the last good row. Updates of the current row and the new revision go in one transaction. Rows reference the paired host and are removed with it. Total size is bounded by the caps above.
- **Migration.** New tables are additive, but a gateway that has run the migration cannot be opened by an older gateway build. Downgrade is not supported by this design. ADR-0004 and the first draft of this ADR said "no DB change". That does not carry over to this feature. OPEN Which schema number, and how a failed migration is reported, are for the backend to propose.
- **Backup and privacy.** The database already holds pairing data. Card rows are public information, but the file also holds credentials, so it stays as protected as before. OPEN Whether graph-edge counts are sensitive enough to prune sooner.
- **Not live proof.** After a restart, the Graph tab shows the stored projection labelled "from the database, not yet polled". A host becomes fresh only from a new poll. Stored rows say what the gateway last saw, never that anything is up now (mockup 7).
- **Edges come from the ledger.** As built there is no edges table. Counts assume the ledger's `created_at` follows its sequence, so a clock set backwards can undercount.

### Poll, push or relay

USER chose polling and the reason holds: a push that stops is silent, while a missed scheduled poll is itself a signal. The comparison stays so the cost is visible.

|  | Poll (chosen) | Push over the existing link | Relay through the gateway |
| --- | --- | --- | --- |
| New listener on each host | Yes | No | No |
| Works behind NAT | No, needs LAN or tailnet reach | Yes | Yes |
| Direction | Gateway to host (new) | Host to gateway (as today) | Both over the existing link |
| Generic A2A discovery | Yes, the card is public | No URL to fetch | No URL to fetch |
| A missing signal | Visible: a poll fails | Silent unless a timer is added | Silent unless a timer is added |

**Consequence to accept:** a host that has the listener on but cannot be reached from the gateway shows as stale or offline for the card even while its stream is connected. The card format does not depend on how it is delivered, so a later push variant would not change cards. PROPOSAL

## 6. Who may edit, and the honest limit

1. **One owner per card.** The card is a file on the host plus its revisions, written only by the daemon on that host, on request from a window on that host over the local socket. USER
2. **No remote write path.** The gateway has no route to change a card; the polling listener serves GET only; a window attached remotely does not edit. Reading is the only thing that crosses the network.
3. **To edit a remote card**, you go to that host the way you already would: SSH from the Network tab (ADR-0004), then its window. This design adds no other way in.
4. **Honest limit.** The editing request travels over the same local socket every same-user process can reach, and the "not a descendant of an agent" check is best effort. CODE An agent running as the owner could edit the card. What the design does: every revision records who made it (window, or a socket client), the field and the time; the diff is shown before publish; the previous revision can be restored. It does not claim the card is tamper-proof against same-user agents.
5. **Trust of what you read.** The gateway and other hosts treat a polled card as untrusted text. It is escaped for display, bounded, and its skills never become permissions or instructions to another agent.

## 7. Skills, evidence, and draft generation

### Detecting skills

The daemon scans known locations on its own host only. agent-net's research table lists Claude Code user skills at `~/.claude/skills/<name>/SKILL.md` and project skills at `.claude/skills`, and Codex at `~/.agents/skills` and `$CODEX_HOME/skills` with project `.agents/skills`. CODE agent-net docs/decisions/0027-skills-and-mcp-management.md, "Research: native sources". It says those were checked against particular versions (Claude Code 2.1.314, Codex 0.163.0) on 2026-10-30 and warns not to infer another release's behaviour. UNVERIFIED Nothing in this ADR confirms what the Claude and Codex versions on any Ratatoskr host actually load. That needs a scan on the real hosts, which is a future run, not done here.

| Evidence kept per detected skill | Why |
| --- | --- |
| harness name and version (from the harness itself, run by the daemon at scan time) | Discovery rules differ by release |
| scope: user, project or plugin, and the project's name if any | A project skill works only in that project |
| source kind and a relative label, not a path with a username | Provenance without leaking the account name |
| content hash of SKILL.md only | Tell variants apart; equal hash means equal bytes, nothing more |
| scan time and any "could not read" notes | An incomplete scan is shown as incomplete |

- **Never executed.** Detection reads files. It does not run a skill or a server.
- **Host inventory versus project inventory.** The host card lists user-scope skills. Project-scope skills are listed in the editor but are not declared host-wide by default. The card never says that every detected skill is usable in every session.
- **Plugin, managed and unreadable sources** are shown read-only with an "incomplete scan" note rather than hidden.

### Generating a draft with a model (designed, not built)

- **Explicit.** A key press, then a confirmation screen naming the provider and model and showing the exact payload and its size (mockup 4, step 2). No default provider. No call on scan, on open, on a timer or in the background.
- **What is sent:** host name, skill names and front-matter descriptions, harness names and versions, scope words. **Not sent by default:** skill bodies, paths, usernames, environment, credentials, session text, or the current card. Sending the current card (to "improve" it) is a separate tick.
- **What comes back is a suggestion.** It is parsed, schema-checked, and shown as a diff. Endpoint, security and version fields in a draft are ignored because they are derived. A draft never overwrites a field the owner edited by hand unless they choose it in the diff.
- **Records.** Each revision keeps its source per field: you, detection, or model draft (provider, model, time). The prompt and the reply are not kept unless the owner asks.
- **Failure.** A model error, an invalid draft or no answer leaves the published card untouched, with a plain message. The last good card keeps being served.
- **Cost and consent.** A call may cost money on the owner's account; the screen says so. OPEN Which provider is offered: the installed Claude Code or Codex in headless mode, or a configured API. Running either is a future decision and was not tried here.

### Drafting as it stands, and a minimal design that needs your choice

**Today:** drafting is **unimplemented**. A fixed "not configured" status, a source label and an editor screen exist; nothing can call a model or turn an answer into a draft. Manual editing is complete without it. CODE `internal/daemon/cardsvc.go`, `internal/tui/card_editor.go`.

**Proposed minimal design** PROPOSAL, not built, no provider chosen: a small **drafter adapter** and a **command adapter** as the one built-in, so the daemon never needs to know a vendor.

- **Configuration** is an owner-edited file in the daemon's card directory (mode 0600), absent means "not configured": a display `provider` and `model` label (for the confirmation screen only) and an `argv` list. No shell, no API key in the file.
- **The command contract:** the daemon writes the payload to the command's stdin and reads one JSON object from stdout. It runs in an empty temporary directory with a minimal environment (only variables the file names), a 120 s limit and a 64 KiB output cap. The payload is host name, skill names, owner-visible descriptions, harness versions and scope words, never skill bodies, paths, usernames, environment or the current card unless ticked.
- **Flow:** key, confirmation screen (resolved binary, provider and model labels, the exact payload and size, a cost warning), explicit yes, run, parse, validate, diff, per-field attribution as `model-draft`, nothing published until you publish. Errors keep the published card.
- **What this avoids:** choosing a vendor or a paid model for you, storing a key, and running a harness that would load your own skills, hooks and MCP servers. A recipe for a specific provider can be added later as a documented command line.

| Your choice | What it means |
| --- | --- |
| A. Command adapter only (recommended) | You supply the command. Ratatoskr chooses no provider or model. Works with any CLI or a local model. |
| B. A built-in call to an installed harness ( claude -p or codex exec ) | Uses your existing login and quota. The headless flags that keep it from loading your skills, hooks and tools were not verified ; I would not build this until they are. |
| C. A built-in direct API call | Needs you to name the provider and model, pays per token, and needs a key read from an environment variable you name. |
| D. None for now | Drafting stays "not configured". |

## 8. What an edge means

Hosts as nodes do not determine edges. agent-net's graph has **repository and service nodes with charters**, and edges the owner sets: *depends*, *governs* (with advisor, arbiter or owner mode) and *deploys*. CODE agent-net docs/decisions/0022-component-graph-and-cto.md and internal/protocol/graph.go. Those edges say how work and authority flow between projects, and an owner edits them through a CTO agent. The requested graph is different: nodes are machines. Copying agent-net's edge kinds onto hosts would be wrong, since a host has no "depends" relationship to another host.

| agent-net | This design |
| --- | --- |
| Node = repository, service or architect, with a charter | Node = host, with an Agent Card |
| Edges are declared by the owner (depends, governs, deploys) | Edges are observed or structural , not declared |
| Edits go through a CTO agent in the TUI | Card edits are made by the owner, on the host, in the window |

**Proposal for the first edges.** PROPOSAL Two layers, both with a visible legend, and nothing inferred:

1. **Messages seen.** A directed line from host A to host B means: in the last 24 hours the gateway routed at least one message from an agent on A to an agent on B. Width or label shows the count; faint means none in the last hour. Source: the gateway's routing. UNVERIFIED The gateway may not keep per-pair counts today; if not, a small in-memory counter is new work.
2. **Gateway polling.** A spoke from the gateway's host to each paired host, coloured by the last poll result. It means "the gateway can or cannot read that card". It is not a relationship between two hosts.

Not drawn: edges inferred from skill overlap, naming, charters or card text. Not claimed: that a line means trust, permission or that anything is up. Each layer can be switched off. Filters: freshness (all, fresh only, hide stale and offline). Every node and line states its source and age in its detail. No idle inference: the only state a node shows is the card's freshness. USER the standing rule: never infer idle from unknown.

OPEN Whether the owner should be able to declare edges later (an agent-net-style "depends"). Not proposed now.

## 9. The Graph tab

- **A third block, always present.**  `Graph`  after Network, same style, click first. USER tabs persistent and clickable. The Terminals and Network tabs stay two categories of content; Graph is the third. PROPOSAL F7 as an optional shortcut.
- **Consumes gateway data** the way the Network tab does (a long poll on a gateway route). PROPOSAL a read route, something like `GET /v1/graph` returning hosts, per-host card summaries with ETag and age, and edges with counts. The window never polls a daemon itself; only the gateway does.
- **Layout.** With up to about 12 hosts, positions are fixed from a stable order, not animated, so nothing jitters. Above that the tab falls back to a list. Narrow terminals use the list too.
- **Mouse.** Click a block to switch; click a host box to select it; the hit box is the whole box, like the tab blocks. UNVERIFIED On real terminals.
- **Keyboard.** Tab cycles hosts, arrows move to the nearest host in that direction, Enter selects, r raw JSON, e edit (shown only on the host that owns the card), c copy URL, Esc clears or leaves.
- **Zero-session mode.** A window with no sessions still opens on Network. Graph works there too.
- **Copy URL.** Terminals may not allow clipboard writes. The URL is always shown selectable and copy is a convenience. UNVERIFIED

## 10. Scenarios and data flow

Four scenarios as steps. The diagram lights the parts involved.

Your Mac

rtk windowTerminals, Network, Graph

rtk daemonowns the Mac card

card storeworking copy and revisions

your chosen modelonly when you press D

poll (new)

reports, heartbeat, messages

gateway dials in on a schedule to read the public card; the daemon still dials out for everything else

Ubuntu VM: gateway

Poller and graph buildercards and graph in SQLite

poll (new)

owner-set address, scheduled, no redirects

Ubuntu VM-B

rtk daemonowns the VM-B card

card listenerGET only

1. The window asks its own daemon over the local socket. A scan finds skills; nothing is executed.
2. A confirmation shows provider, model and the exact payload. Nothing leaves the host until you confirm.
3. The draft is a working copy. Errors are readable and the published card is untouched.
4. The daemon writes the revision with who or what made each field, then serves it at the next poll.

1. A conditional GET, no credential, to the address the owner set for this host. A 200 shows the endpoint answered; a 304 shows it answered and nothing changed.
2. Same, to VM-B's own stored address. Each host is polled independently.
3. An invalid card is rejected and the last good row kept. The card, the poll attempt and the edge counts are written to SQLite in one transaction.
4. The window reads the graph from the gateway, as the Network tab reads its data.

1. The laptop sleeps or the port is closed. Polls time out after 5 s and back off.
2. The last good card stays, labelled with its age. Each missed poll is recorded. The node is marked stale, not idle or down, and the stream and heartbeat still say separately whether it is connected.
3. The node is dimmed and kept. A failed poll does not prove the process died, and agents there may still be working: the card cannot say.

1. The card is read-only here. There is no edit key.
2. ADR-0004's entry, unchanged. It runs from your own terminal with your own keys.
3. VM-B's daemon owns the card. The edit is a local-socket request on that host.

1. Its in-memory network reports are gone and refill as hosts reconnect, as today.
2. Every host reads "from the database, not yet polled", with the time its row was last confirmed. Nothing is shown as live.
3. Each host becomes fresh, stale or offline only from its new poll.

## 11. Gaps, limits and compatibility

- **New network surface and public data.** A listener per host and a card readable by anyone who can reach it are the biggest changes. The card is built from an allow-list so it holds no secrets, but it does disclose that Ratatoskr runs there and what the owner declared.
- **Not a complete A2A implementation, on purpose.** The card is public and read-only, so card discovery works, but the host offers none of A2A's required operations and uses a custom binding. A generic A2A client can find and read the card and can do nothing else.
- **Spec validation.** The normative proto was read for the AgentCard messages (section 1a). Not read: the OAuth flow messages, section 13 and 12.8 of the page in full, and earlier versions. The 14.3 registration is only a page summary. The tag was not resolved to a commit hash. Card JSON in the mockups is illustrative sample data.
- **Gateway data.** Whether per-pair message counts exist is unverified. Table names, the migration number and retention numbers are proposals.
- **Address entry.** How the owner records each host's card address and optional certificate fingerprint on the gateway side is not designed here. It is not a pairing secret exchange any more, since nothing secret is needed to poll.
- **Wire and schema.** Wire protocol 2 is unchanged. **The gateway database needs a new migration** (section 5); this replaces the earlier no-migration position. A graph read route is additive. Older gateway builds cannot open a migrated database.
- **Unchanged.** MCP, hooks, gates, pairing, the existing heartbeat and stream (still the authority on connection), the 15 s liveness window, SSH entry (ADR-0004), local-only editing with no remote write, no worker dispatch, no Herdr dependency, no HTTPS-over-tailnet claim, no offline replay.
- **Not verified.** Terminal rendering of the graph, mouse on real terminals, clipboard, narrow widths, any harness's skill loading, any model call, any poll.

## 12. Decisions and recommendations

| # | Question | Recommendation | Status |
| --- | --- | --- | --- |
| 1 | Discovery path | Canonical /.well-known/agent-card.json ; optional legacy agent.json alias | PROPOSAL user to confirm |
| 2 | Card public or authenticated | Public, unauthenticated, read-only, allow-listed contents | USER decided |
| 3 | Interface binding | Custom RATATOSKR-CARD pointing at the card's own URL, no A2A operations claimed | PROPOSAL , built |
| 4 | Poll authentication and TLS | No secret needed. HTTPS with an owner-controlled fingerprint recommended; no redirects; plain HTTP on a LAN is open | PROPOSAL / OPEN |
| 5 | Where cards and the graph are stored | Gateway SQLite, new migration; poll address as an owner-entered gateway-side field | USER decided the SQLite storage |
| 5a | Polling schedule and interval | Preset schedule, regardless of tab viewing (decided). Default 5 s , 2 s to 1 h, start jitter, no overlap, no redirects, full 200 each poll | USER schedule and 5 s default (2026-11-08); range and timeouts are my proposal |
| 5b | Heartbeat and stream | Unchanged and authoritative; polling adds a separate card-endpoint signal | PROPOSAL |
| 6 | Model provider for drafts | Explicit, none pre-selected; installed harness headless or API | OPEN |
| 7 | First edge meanings | Messages seen and gateway polling, no inferred edges | PROPOSAL |
| 8 | Graph shortcut key | F7, click first | PROPOSAL , built; takes a key a pane received before |
| 9 | Project skills on the host card | Listed in the editor, not declared host-wide by default | PROPOSAL |
| 10 | Polling vs push | Polling decided; the cost is hosts behind NAT showing stale for the card | USER decided |

Decisions the user already made: cards at each daemon, editing only on the owning host, scheduled polling by the gateway, an unauthenticated read-only card, storage in the gateway SQLite database, a Graph tab, node = host, a formatted card on selection. USER Everything else above is the architect's recommendation.

## 13. Sources

- **A2A:** [the v1.0.0 specification page](https://a2a-protocol.org/v1.0.0/specification/), read 2026-11-07, and the normative [`specification/a2a.proto` at the v1.0.0 tag](https://raw.githubusercontent.com/a2aproject/A2A/v1.0.0/specification/a2a.proto), read 2026-11-07 (AgentCard, AgentInterface, AgentCapabilities, AgentExtension, AgentSkill, AgentCardSignature, SecurityScheme, SecurityRequirement). Not read: the OAuth flow messages, section 13 and 12.8 in full, earlier versions.
- **Skill locations:** Claude Code `https://code.claude.com/docs/en/skills`; Codex skills and configuration pages (the old `developers.openai.com` addresses now redirect to `learn.chatgpt.com/docs/...`), read 2026-11-07. Some Codex page tails were summarised, not read verbatim, and neither page gives a date.
- **agent-net:** `docs/decisions/0022-component-graph-and-cto.md`, `0027-skills-and-mcp-management.md`, `internal/protocol/graph.go` and `internal/tui/map_view.go`, in `~/Projects/compare/agent-net`. Read, not run.
- **Ratatoskr:** [ADR-0004](../0004-network-tab/index.html), [ADR-0003](../0003-per-host-daemon/index.html), [ADR-0002](../0002-cross-machine-messaging/index.html), the [network contract](../../implementation/network-api-contract.md), the [styling spec](../../implementation/tui-styling-spec.md) and [GR-3](../../architecture/ground-rules.md).
- **The request:** the user's words as relayed by the operator on 2026-11-07, including its note on the corrected path.
