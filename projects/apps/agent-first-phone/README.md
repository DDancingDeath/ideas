# Agent-first phone

> A phone with no home screen, app grid or menus. One agent lives on it, you talk to it like a person, and it does the thing: places the call, plays the movie, sends the message.

- **Status:** spec written for the first prototype. Not tested on a phone yet.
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

A whole new operating system is the vision. The first prototype is a **normal Android app**. If that works, it becomes an **Android launcher**, so the phone opens to the agent.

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
- **Trust levels.** A video search happens at once. A call is announced and can be cancelled. A message needs a yes.
- **The screen is for content.** It shows a movie, photo or map when that is the answer, not menus.

---

## What it does today (and what's next)

The spec covers three commands: **call someone, send a message, search for a video**. The next step is trying them on a real phone in practice mode. See [`plan/README.md`](./plan/README.md).

Related ideas:

- [`wake-word-poc`](../wake-word-poc): the "hey, you there?" part, on Android.
- [`reflective-friend`](../reflective-friend): a personal AI that listens and remembers. This idea is about *doing*, not reflecting.
- [`cross-device-personal-agent`](../cross-device-personal-agent): controls my computers from the phone. This one controls the phone itself.

---

## Tech stack

A native Android app in Kotlin (suggested). It uses the phone's own speech service, and fixed rules to understand commands. An AI model for that step comes next.

---

## Reading order for an agent

1. [`idea.md`](./idea.md): the vision, limits and open questions.
2. [`spec/README.md`](./spec/README.md): what to build, with every limit and rule.
3. [`plan/README.md`](./plan/README.md): the order of work, decisions, a checklist for testing on a phone, and the research.
4. [`prompts/build-from-spec.md`](./prompts/build-from-spec.md): a prompt to continue the work.

## Recent changes

- _2026-12-31_ · Spec: safer rules for unclear names, spoken yeses, calls it can't listen during and emergency words. Next stage is an AI model for understanding.
- _2026-12-31_ · Wrote the functional spec, phone test checklist and build prompt, and recorded the decisions behind them.
- _2026-12-29_ · Added feasibility research and a revised first prototype: a hands-free app with a dark screen, WhatsApp and a memory of people. See [`plan/README.md`](./plan/README.md). No code.
- _2026-12-26_ · Idea captured: problem, prototype approach, open questions. No code.
