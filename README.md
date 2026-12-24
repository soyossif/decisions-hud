# Decisions HUD

**Answer Claude Code from your smart glasses.**

Decisions HUD puts Claude Code's questions, approvals and finished work on MemoMind One smart glasses. When a coding session needs a decision and you're away from the PC, it appears in your line of sight, and a button press, a nod or your voice answers it. Work keeps moving while you make coffee.

<p>
  <img src="images/prompt-risky.png" width="49%" alt="An approval for a git push, marked risky, with a suggested answer">
  <img src="images/question.png" width="49%" alt="A multiple-choice question about which database to use">
</p>
<p>
  <img src="images/sessions.png" width="49%" alt="The session list: New chat on top, then two sessions working and one done">
  <img src="images/last-reply.png" width="49%" alt="The last reply of a session, ready to read or hear">
</p>
<p>
  <img src="images/new-chat.png" width="49%" alt="A new chat: already listening, with a list of project folders to pick from">
  <img src="images/new-chat-sending.png" width="49%" alt="The spoken request as text, with the folder it will start in, about to send">
</p>
<p>
  <img src="images/voice-listening.png" width="49%" alt="Recording a voice reply to a session">
  <img src="images/voice-sending.png" width="49%" alt="The spoken reply as text, about to send unless changed">
</p>

*Screens as drawn for the MemoMind One display (600×350, green monochrome), captured in MemoMind's simulator with example data.*

## What it does

- **Approvals.** Nod to allow, shake to deny, or pick from the list.
- **Risky actions take two steps.** Deleting, pushing, installing and similar need a nod *and* a double press.
- **Questions.** Multiple-choice questions show one at a time, each with its options.
- **Suggested answers.** A small, fast decision model suggests an answer and shows how sure it is. You decide.
- **New chat by voice.** Start a Claude Code chat from the top of the session list. It listens right away; name a project and it starts in that folder, or pick one from the list. Without either, it starts from scratch.
- **Reply by voice.** Say what you want to a question, a finished session or one that's still working. The text shows for 5 to 15 seconds, depending on its length, then sends itself. Say it again, send it right away or cancel. On an approval, a voice reply means "no, do this instead".
- **Answers out loud.** Ask by voice and the answer comes back as a short spoken one, read to you as soon as it's ready.
- **All your sessions at a glance.** See which are working, waiting or done, open one to read its last reply, or stop it.
- **What next?** When a session finishes, pick one of its suggested follow-ups or let it rest.
- **Reads aloud.** Hold the button and it reads the chat to you, turning pages as it goes. A switch in the phone app makes it start by itself.
- **Pictures.** Images from a chat are shown in shades of green.
- **AI usage left.** One page shows what remains of each AI plan and when it resets.
- **Always-on top bar.** The glasses' battery and a clock, even while the rest of the display is hidden.

## Controls

| Move | What it does |
|---|---|
| Press | Next |
| Double press | Select; on the main screen, switch between away and at the PC |
| Nod / shake | Yes / no when something is asked; on other screens, a shake goes back |
| Hold | Read aloud; on the main screen, hide or show the display |
| Quick look up / down | Move through the session list |
| Quick look left / right | Switch screens |

While a spoken message waits to send: press says it again, double press sends it now, shake cancels.

A quick look is a glance out and straight back. Looking around normally does nothing.

## Phone app

<p>
  <img src="images/phone-main.png" width="32%" alt="Phone app: away switch, reading aloud, permissions for new chats, live preview of the glasses">
  <img src="images/phone-connect.png" width="32%" alt="Phone app: pairing with the PC and connection state">
</p>

- **Where am I?** Send prompts to the glasses now, only when the PC has been idle for 2 minutes, or keep them on the PC.
- **Reading aloud:** choose whether chats and questions are read out by themselves. Answers to something you said always are.
- **New chats by voice:** let them work without asking, or have Claude check each step.
- **Live preview** of the glasses, with buttons that do the same as each press, nod or shake.
- **Pairing** with a 6-digit code shown on the PC.

## It stays out of the way

- **Only when you're away.** At the PC, Claude Code's normal dialogs appear as usual, except for chats you're talking to by voice. Come back while something is waiting and it returns to the PC.
- **Nothing gets stuck.** If the glasses or the PC program are off, Claude Code carries on as normal.
- **No accidental answers.** A nod or double press only counts once the glasses have really shown that screen.

## How it works

```mermaid
flowchart LR
    C[Claude Code<br/>sessions] <--> S
    subgraph PC [My PC]
        S[Decision queue<br/>and risk check] <--> V[Local speech-to-text<br/>for voice replies]
    end
    S <-- private encrypted link --> P[Phone app<br/>inside MemoMind]
    P <--> G[MemoMind One<br/>glasses]
```

The PC program accepts connections only from the PC itself and, through a private network, from the paired phone.

## Status

A personal project, running and tested on real MemoMind One glasses.

The source code isn't public. This page describes what the app does.
