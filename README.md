# Decisions HUD

**Answer Claude Code from your smart glasses.**

Decisions HUD puts Claude Code's questions, approvals and finished work on MemoMind One smart glasses. When a coding session needs a decision and you're away from the PC, it appears in your line of sight, and a button press or a nod answers it. Work keeps moving while you make coffee.

<p>
  <img src="images/prompt-risky.png" width="49%" alt="An approval for a git push, marked risky, with a suggested answer">
  <img src="images/question.png" width="49%" alt="A multiple-choice question about which database to use">
</p>
<p>
  <img src="images/sessions.png" width="49%" alt="List of coding sessions: two working, two done">
  <img src="images/last-reply.png" width="49%" alt="The last reply of a session, ready to read or hear">
</p>

*Screens as drawn for the MemoMind One display (600×350, green monochrome), captured in MemoMind's simulator with example data.*

## What it does

- **Approvals.** Nod to allow, shake to deny, or pick from the list.
- **Risky actions take two steps.** Deleting, pushing, installing and similar need a nod *and* a double press.
- **Questions.** Multiple-choice questions show one at a time, each with its options.
- **Suggested answers.** A small, fast decision model suggests an answer and shows how sure it is. You decide.
- **All your sessions at a glance.** See which are working, waiting or done, open one to read its last reply, or stop it.
- **What next?** When a session finishes, pick one of its suggested follow-ups or let it rest.
- **Reads aloud.** Hold the button and it reads the chat to you, turning pages as it goes.
- **Pictures.** Images from a chat are shown in shades of green.
- **AI usage left.** One page shows what remains of each AI plan and when it resets.
- **Always-on corner bar.** Phone battery, glasses battery and a clock, even while the rest of the display is hidden.

## Controls

| | |
|---|---|
| Press | Next |
| Double press | Select |
| Nod / shake | Yes / no |
| Hold | Read aloud; on the main screen, hide or show the display |

## It stays out of the way

- **Only when you're away.** At the PC, Claude Code's normal dialogs appear as usual. Come back while something is waiting and it returns to the PC.
- **Nothing gets stuck.** If the glasses or the PC program are off, Claude Code carries on as normal.
- **No accidental answers.** A nod or double press only counts once the glasses have really shown that screen.

## How it works

```mermaid
flowchart LR
    C[Claude Code<br/>sessions] <--> S
    subgraph PC [My PC]
        S[Decision queue<br/>and risk check]
    end
    S <-- private encrypted link --> P[Phone app<br/>inside MemoMind]
    P <--> G[MemoMind One<br/>glasses]
```

The PC program accepts connections only from the PC itself and, through a private network, from the paired phone.

## Status

A personal project, running on real MemoMind One glasses. The newest features (reading aloud, pictures and the battery bar) have been tested in MemoMind's simulator and are next up for the glasses.

The source code isn't public. This page describes what the app does.
