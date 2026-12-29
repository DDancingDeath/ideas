# Agent-first phone

> A phone with no home screen, app grid or menus. One agent lives on it, you talk to it like a person, and it does the thing: places the call, plays the movie, sends the message.

- **Status:** idea captured, no build yet. I want to try a prototype.
- **Audience:** me. This is a personal experiment.

---

## The idea

Today, doing anything on a phone means finding the right app, opening it and working through its screens. I want to skip all of that.

> **Me:** Hey, you there?
> **Phone:** Yes, tell me.
> **Me:** Call home.
> *The call is placed, and we're talking.*

> **Me:** Play the movie I was watching.
> *It plays.*

No navigation and no app switching. The agent is the way into the phone.

**What makes it different from a voice assistant:** an assistant is one feature on a phone built around apps. Here the agent *is* the home screen, and apps are tools it uses behind the scenes.

Users, success criteria and non-goals are in [`idea.md`](./idea.md).

---

## How it might work

A whole new operating system is the vision. The first prototype is an **Android launcher**: an app that replaces the home screen, so the phone opens to the agent.

```
You speak
   │
   ▼
Listen ──► Understand ──► Safe to just do? ──yes──► Do it with a phone action
(speech    (which action,        │                  (call, play, message)
 to text)   for whom)            no                          │
                                 │                           ▼
                                 ▼                    Say what happened
                          Ask me to confirm
```

- **A fixed list of actions.** The agent chooses from actions the app defines. It can't invent one.
- **Trust levels.** Harmless things happen at once. Anything that spends money, sends something to others or deletes needs a spoken yes.
- **The screen is for content.** It shows a movie, photo or map when that is the answer, not menus.

---

## What it does today (and what's next)

Nothing is built. The first step is three commands that feel effortless: **call someone, play something, send a message**. See [`plan/README.md`](./plan/README.md).

Related ideas:

- [`wake-word-poc`](../wake-word-poc): the "hey, you there?" part, on Android.
- [`reflective-friend`](../reflective-friend): a personal AI that listens and remembers. This idea is about *doing*, not reflecting.
- [`cross-device-personal-agent`](../cross-device-personal-agent): controls my computers from the phone. This one controls the phone itself.

---

## Tech stack

Suggested, not decided: a native Android app in Kotlin, set as the default home app. The speech and language model choices are open (see [`idea.md`](./idea.md)).

---

## Reading order for an agent

1. [`idea.md`](./idea.md): the vision, limits and open questions.
2. [`spec/README.md`](./spec/README.md): **placeholder.** Write it before building.
3. [`plan/README.md`](./plan/README.md): the order of work, and links to the research behind it.
4. [`prompts/build-from-spec.md`](./prompts/build-from-spec.md): **placeholder** until the spec exists.

## Recent changes

- _2026-12-29_ · Added feasibility research and a revised first prototype: a hands-free app with a dark screen, WhatsApp and a memory of people. See [`plan/README.md`](./plan/README.md). No code.
- _2026-12-26_ · Idea captured: problem, prototype approach, open questions. No code.
