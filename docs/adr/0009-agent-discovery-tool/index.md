---
title: Agent discovery for models, and a gateway dashboard for people
status: Proposed
date: '2026-11-11'
summary: ARCHITECTURE DECISION RECORD 0009
---

# Agent discovery for models, and a gateway dashboard for people

**Open access, no login, no TLS (v1).** Anyone who can reach `http://…:7777` (listening on every interface, shared with the host protocol) and open this URL can see this page, and it travels in cleartext. The URL is not a password. Read-only.

Synthetic data. Not from a real gateway.proposed

#### Network

Updated 5 s ago · refreshes every 5 s (proposal)

+−FitReset layout
LiveStaleOfflineMessages seen (24 h)

Synthetic network graph: gateway hub with four host spokes

Gateway
the hub

mac: live; card fresh 4 s

mac
live · card fresh 4 s

vmb: live; card stale 4 m (selected)

vmb
live · card stale 4 m

vmc: not live; card offline

vmc
not live · card offline

vmd: never seen; no card

vmd
never seen · no card

Spoke: solid = host livedashed = not livedotted = never seenCard age shown on each host

`Tab` move between hosts   `Enter` open card   `+` `−` zoom   `0` fit   arrows pan   **The host list below does the same without the graph.**

##### Agent Card · vmb

Connection: live Card: stale

Heartbeat
:   5 s agosource: gateway stream

Card fetched
:   4 m ago (last good poll)source: gateway poll of the host's card listener

Card version
:   1.0 · revision 7f3a (synthetic)

Description (declared by the host owner)

Ubuntu build box with a GPU. Runs builds and long tests.

Declared skills (not verified)

code-reviewgpu-build

Sessions on this host

| Address | Id | State |
| --- | --- | --- |
| codex@vmb | ses_9d31a7 | connected idle |

##### Hosts (the same selection, without the graph)

| Host | Connection | Card | Sessions |
| --- | --- | --- | --- |
| mac | live | fresh 4 s | 2 |
| vmb (selected) | live | stale 4 m | 1 |
| vmc | not live | offline | unknown |
| vmd | never seen | none | unknown |
