# Build plan — Agent-first phone

The plan answers **what to do next and in what order**, not what to build.

## Current status

Idea captured. No spec and no code.

## Roadmap

- **M0 — Prove the actions**: a plain Android app with three buttons that place a call, start a video and send a text. This shows what Android and other apps really allow.
- **M1 — Talk to it**: press to talk, and the agent picks one of the three actions. It asks when it isn't sure who or what I mean.
- **M2 — Make it the home screen**: becomes the launcher, with a way back to the normal one and an emergency call button.
- **M3 — Live with it for a day**: use it as my only home screen, write down every time I had to leave it, and decide whether to go on.

## Backlog (unordered)

- Wake word, building on [`wake-word-poc`](../../wake-word-poc)
- Alarms, reminders, directions, camera
- Memory of people and habits ("the movie I was watching")
- Reading out notifications and replying by voice
- Payments, with strong confirmation

## Known issues / debt

- None yet (no code).

## Decision log

- 2026-12-26 · Prototype as an Android launcher, not a new OS · It tests the experience without months of system work · Considered: custom Android build, a new OS
