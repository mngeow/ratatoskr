---
title: Terminal Approach Proposal
status: Accepted
date: '2026-11-04'
summary: Should Claude Code and Codex stay embedded inside Bubble Tea, or run in native
  tmux panes with Bubble Tea as a control pane?
---

# Terminal Approach Proposal

Should Claude Code and Codex stay embedded inside Bubble Tea, or run in native tmux panes with Bubble Tea as a control pane?

NOT ADOPTED: the user chose option B, keep embedded panes
Nothing here has been run
Testing is still not authorized (GR-3)
2026-11-04
Owner: design.architect

**Outcome, 2026-11-04: the user chose option B.** Panes stay embedded in Bubble Tea, and tmux isn't used. This document is kept as a record of the alternative. The rest of it is unchanged from when it was proposed, so it doesn't describe the current design. See [the design](mvp-two-pane-bridge.html).

**Recommendation at the time: switch to tmux panes, with Bubble Tea as a control pane.** Embedding means hosting two demanding terminal apps inside a young emulator, and most of the risk sits there. tmux removes that, and it also keeps agents alive when an SSH connection drops.

**This conflicts with your decision to embed the panes.** Bubble Tea would no longer be the whole window. tmux also becomes a required install, and `rtk` loses sight of your keystrokes, which weakens draft protection (section 4). Only you can make this change: the current design stays in force until you do.

**How to read the evidence.**
SEEN observed on this machine.
DOCS from man pages or source, read but not run.
MEMORY general knowledge, not checked for this proposal.
TEST unknown until tested. Unlabelled text is proposal.

## 1. Why reconsider now

No test has shown embedded panes failing. Reading the source shows how much has to go right. From `docs/implementation/pane-risks.md` DOCS:

- **Keyboard:** `x/vt` v0.1.0 has no Kitty, CSI-u or modifyOtherKeys support. Harnesses see a legacy terminal, and modified keys beyond the fallback don't work.
- **Scrollback:** currently bounded at one line, because the library's zero setting has no effect. Scrolling back through an agent's output would need separate work.
- **Terminal queries:** unsupported ones are ignored, so a harness that waits on one could hang or degrade.
- **Hard concurrency:** cancellation on macOS, emulator close and write ordering each need careful handling, and all of it is untested.
- **Lifetime:** agents live inside the TUI process, so a dropped SSH session to your Ubuntu server may kill them.

Each is fixable, but together they make the team responsible for a terminal host, which isn't the product. This is what frontend's first version already had to deal with.

## 2. What you would see

● Claude Code [focused]idle

The real harness, in a tmux pane

Sending the review request to Codex.

⏺ ratatoskr · send\_message

> \_

● Codexbusy · 1 held

The real harness, in a tmux pane

<ratatoskr-message from="claude" id="m3">

Please review internal/parser...

• Working (12s)

rtk control (Bubble Tea)relay budget 17/20

claude → codex m3 accepted Please review internal/parser...

claude → codex m4 held: codex busy Also check the error paths...

F1 Claude · F2 Codex · F3 log · F4 deliver held · F10 quit

Figure 1. Illustrative mock; the text is invented. It looks much like the embedded design. The difference is underneath: tmux draws the two agent panes, and Bubble Tea draws only the bottom strip.

### How it runs

`rtk` starts a private tmux server→
`rtk ui` in the control pane: Bubble Tea, router, SQLite, MCP server→
Harnesses in two sibling panes→
`rtk` attaches your terminal

Figure 2. Everything is still one Go binary, launched as `rtk`. Running `rtk` again while a session exists reattaches to it.

## 3. Your questions, answered

| Topic | With tmux | Compared with embedded |
| --- | --- | --- |
| rtk | Still the one command. It sets up and attaches the session, and runs the control pane. | Same command |
| Bubble Tea | Kept for the control pane: status, message log, history, warnings. GR-2 still holds. | No longer the whole window. Pane borders and layout are tmux's, though rtk can set their text. |
| Harness terminal behaviour | Harnesses talk to tmux, a mature terminal layer with its own scrollback and extended key support DOCS . Claude Code and Codex already run under tmux on this machine, in this team's own seats SEEN . This isn't fully native: tmux is still a layer, and Shift+Enter also depends on your outer terminal TEST . | Much stronger. It has real-world use with these harnesses, against no use at all for embedded. |
| Message delivery | tmux load-buffer , then paste-buffer -p -r -d , then send-keys Enter . OpenRig uses the same method, so it's known to work at least there. MCP sending is unchanged. | Same idea, same router. Exit codes replace direct write results, so partial writes are less visible. |
| Delivery gate | Unchanged: hook events, session ID binding, hold on uncertainty, F4 override. Still no screen reading for state. | Same, with the same open questions about hooks and Codex trust |
| Draft protection | rtk can't see your keys. It can only see when you last pressed one, using tmux's client_activity DOCS . See section 4. | Worse. This is the main cost. |
| Permission prompts | Exactly as you chose: the harness shows its own prompt in its pane, a "needs you" badge appears, and you answer there. | Same, and more likely to render properly |
| Terminal ownership | A private tmux server on its own socket ( -L ) with its own config ( -f ) DOCS . Your own tmux sessions and ~/.tmux.conf aren't touched. Starting rtk inside your own tmux nests it, so its keys need care TEST . | tmux owns the panes, not rtk |
| SSH drop | Agents and rtk keep running on the server. Reconnect and run rtk . | Clear win. It may also remove the need to wrap rtk in tmux or screen by hand. |
| rtk crash | The harnesses are no longer its children, so they'd keep running with no message server. Proposed: a small wrapper in the control pane shuts down the private tmux server when rtk ui exits TEST . Session ID binding stays as the backstop. | Different mechanism, similar result |
| Setup | tmux becomes a required install: brew install tmux on macOS, sudo apt install tmux on Ubuntu. rtk checks for it at startup and sets a minimum version. Here it's 3.8 SEEN ; older Ubuntu releases may have older versions, and the floor isn't set yet MEMORY . | One more thing to install. Windows, already deferred, gets harder. |
| Go and SQLite | All code stays Go, calling tmux as an external program. x/vt and creack/pty drop out. Message history doesn't change. | Two fewer risky dependencies |

## 4. What tmux does not fix

tmux removes emulator risk. It doesn't make delivery safe by itself:

- **Drafts can be merged, and this is the main loss.** Embedded could over-hold, but it knew you'd typed something. Under tmux, the proposed rule is: hold while any key was pressed in the last 10 seconds, then deliver when idle. **If you leave a half-written prompt and pause, an arriving message is pasted after it and both are submitted.** F4 still delivers immediately.
- **Typing races.** Your keystroke can land between the check and the paste, or between the paste and Enter. The window is small, but it's there. OpenRig documents the same race DOCS.
- **The gate still depends on hooks.** If a hook misreports, a paste can still reach a prompt. Codex's hook trust review and session ID behaviour are still unknown TEST.
- **Paste behaviour per harness is still untested.** Paste timing and how each harness treats a paste aren't verified on this design TEST.
- **New failure modes.** tmux version differences, terminal type settings, key bindings when nested, and a leftover private server after a crash.

**A possible later fix for drafts:** OpenRig reads the visible input box before pasting, and refuses if it holds text or can't be read DOCS. That's screen reading per harness, which breaks on updates, but its failure mode is to hold, so it's much safer than using the screen for agent state. I'd leave it out of the first version.

## 5. Alternatives considered

| Option | Verdict | Why |
| --- | --- | --- |
| A. tmux panes + Bubble Tea control pane | Recommended | Removes the largest risk, gains SSH survival and scrollback, and has real use with these harnesses. |
| B. Keep embedded, with x/vt | Viable, higher risk | The only way to make the whole window Bubble Tea, with full key visibility. Existing code stays useful. Its risks stay open until testing, and may need rework then. |
| C. Embedded with another Go emulator | Not recommended | Same type of risk with a different library. I didn't evaluate specific ones, and nothing suggests they'd fix the whole problem. |
| D. Bubble Tea drawing tmux panes through control mode | Rejected | Pane output still has to be emulated to draw it, so it has both sets of problems. |
| E. Other multiplexers, such as herdr or Zellij | Not for now | agent-net hosts sessions in herdr DOCS , but these are less commonly installed and I didn't evaluate them. Not simpler for you. |
| F. Separate terminal windows | Rejected | Simplest code, but it drops your requirement for panes in one window. |

## 6. Effect on the work so far

- **Kept as is:** `internal/store`, message states, MCP tool and SQLite history.
- **Small changes expected:** the router gets draft information from key timing, and sees your submissions through the `UserPromptSubmit` hook when the prompt has no message frame. Whether that hook carries the prompt on both harnesses is unverified TEST. `internal/agent` launches through tmux, and its terminal settings are redone. F4 moves to a tmux key binding, because rtk no longer receives your keys. Exit codes come from tmux (`pane_dead_status`) instead of a child process. A write's result becomes "tmux accepted the command", which is weaker than "every byte reached the PTY", so the status wording must say so. "Run ended" no longer proves the agents ended, unless the shutdown wrapper worked. Lead reviewed this by reading the code: store, server, hooks and session binding carry over.
- **Replaced:** `internal/pane` becomes a thin tmux driver behind the existing `PasteSubmit` boundary. The parts of `internal/tui` that render panes and forward keys go; its log, status and history stay.
- **Cost:** most of the recently written pane code would be retired. Nothing gets deleted until you decide. That's cheap now compared with later, which is your point in raising this.

## 7. Decision needed

**Replace decision 2, "panes embedded in Bubble Tea"?**

- **Option A (recommended):** native tmux panes with a Bubble Tea control pane. Accepts a required tmux install, Bubble Tea no longer being the whole window, and the draft risk in section 4.
- **Option B:** keep embedded and accept that its risks stay open until testing. Pause ends and pane work resumes.

If you choose A, one setting has a default you may want to change: the 10-second rule for drafts. The stricter alternative never auto-delivers to the pane you're focused on, which is safer but means pressing F4 whenever you're waiting in that pane for a reply.

Neither option authorizes testing, and [the current design](mvp-two-pane-bridge.html) stays in force until you choose. Neither proves the choice works: A has better evidence, but it hasn't been run on this design either.

## 8. Sources

- `docs/implementation/pane-risks.md` and `docs/implementation/interfaces.md` (frontend and lead, source reading).
- `man tmux`, version 3.8: `-L`, `-f`, `extended-keys`, `paste-buffer`, `remain-on-exit`, `client_activity`, `pane_dead_status`.
- OpenRig 0.7.7: `docs/reference/seat-delivery.md`; delivery method from `/Users/mngeow/Projects/compare/ratatoskr-design-consult/consult.md`.
- agent-net at `989e42bd`: `docs/antigravity.md`, for herdr.
- Observed here: `rig ps` shows Claude Code and Codex seats running on this Mac, and this session's `TMUX` variable is set. That shows the harnesses run under tmux here, not that this design works.
