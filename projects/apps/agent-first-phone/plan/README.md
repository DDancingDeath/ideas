# Build plan — Agent-first phone

The plan answers **what to do next and in what order**, not what to build.

## Current status

Idea captured and researched on paper. No spec and no code. Nothing has been tested on a phone.

## Roadmap

- **M0 — Prove the actions**: a plain Android app with three buttons that place a call, start a video and send a text. This shows what Android and other apps really allow.
- **M1 — Talk to it**: press to talk, and the agent picks one of the three actions. It asks when it isn't sure who or what I mean.
- **M2 — Make it the home screen**: becomes the launcher, with a way back to the normal one and an emergency call button.
- **M3 — Live with it for a day**: use it as my only home screen, write down every time I had to leave it, and decide whether to go on.

## First prototype (proposed 2026-12-27)

A normal Android app comes before the launcher. It works hands-free: one master agent picks from a fixed list of phone actions, the screen stays dark while it works, and it learns who I mean by a name.

This refines M0 and M1 above. M2 and M3 stay as they are.

1. **Actions behind a dark screen**: call, text and WhatsApp, driven by typed commands. Use a test contact for the first WhatsApp messages.
2. **Voice**: a talk button first.
3. **Memory of people**: which "Swati" I mean, from call history, recent chats, time of day and my corrections. It asks when two people are close. Messages are read back before sending.
4. **Wake phrase, then YouTube.**

Before building, use Gemini on Android for a day and write down what it gets wrong. Build only what it lacks.

### What the research found

- Calls and texts have direct Android support.
- WhatsApp can be opened with the message filled in, but the app has to press Send through accessibility access. WhatsApp's terms restrict automation, so there is some ban risk. The phone must be unlocked.
- For the dark screen, a black accessibility overlay is the best option found. It looks off on OLED and glows slightly on LCD.
- Learning people is a small local database, not model training.
- Voice commands probably can't be heard during a call.

### Still to test or decide

- [ ] Phone model, Android version, and OLED or LCD
- [ ] WhatsApp working under the dark overlay
- [ ] Hinglish and Indian names, using about 40 real commands
- [ ] Which video app plays a film on request

### Research reports

- [Phone control and dark screen](./research/android-control.md)
- [Voice, language model, speed and cost](./research/voice-brain.md)
- [Existing tools, memory of people and safety](./research/prior-art-memory.md)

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
