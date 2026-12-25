# Agent-first phone

> A phone you talk to like a person, with no apps or menus to work through.

## Problem

Phones are organised around apps, not around what I want. To call someone or play a film, I have to know which app does it, find it and work through its screens. Voice assistants help a little, but they sit on top of the same app-based phone and often hand me back to a screen.

## Target users

- **Primary**: me, as an experiment.
- **Secondary** (possible later): people who find app screens hard, such as older parents or people who don't read easily.
- **Anti-users**: anyone who needs dense screens, such as for games, photo editing or spreadsheets.

## What success looks like

Starting targets for the prototype, to be adjusted once it can be measured:

- "Call home" starts the call within 3 seconds of my finishing the sentence.
- Call, play and message work without touching the screen at least 9 times out of 10.
- It never calls or messages the wrong person without asking first.
- I use it as my home screen for one full day without switching back.

## Constraints

- **A launcher, not a new OS, for the prototype.** Android lets an app become the home screen. It doesn't let one replace the lock screen, permission prompts or other system screens, so some normal screens will still appear.
- **It can only do what other apps allow.** Calls and text messages have direct Android support once I grant permission. Playing a film depends on the video app accepting the request. Some messaging apps only let another app pre-fill a message, so I'd still tap Send.
- **Emergency calls must always work** without the agent, the internet or speech recognition.
- **There must be an easy way back** to the normal home screen.
- **Always listening costs battery and privacy.** The prototype can start with a press to talk.

## Non-goals

- Building an operating system from scratch.
- Payments in the first prototype.
- Running every app by reading and tapping its screen.
- Replacing the screen entirely. Films, photos and maps still need it.

## Inspiration / prior art

- Voice assistants on today's phones: good at single commands, but still an add-on to an app-based phone.
- Dedicated AI gadgets such as the Humane AI Pin and Rabbit R1. Look at why they struggled before building.

## Open questions

- [ ] **How does it start listening?** Press to talk, or a wake word? Default: press to talk first.
- [ ] **Where does the thinking happen?** On the phone, in the cloud, or both? Default: simple commands on the phone, the rest in the cloud.
- [ ] **What works without internet?** Default: at least calls to saved contacts.
- [ ] **What needs a spoken yes?** Default: messages, money and anything deleted. Calls go straight through only when one contact clearly matches.
- [ ] **How do I see what it did?** Default: a simple list of actions, with undo where possible.
- [ ] **What happens in noisy or quiet places?** Default: allow typing as a fallback.
- [ ] **Which languages?** English, Hindi, or a mix of both in one sentence?
- [ ] **Which video app plays the film?** Test which ones accept a play request.
