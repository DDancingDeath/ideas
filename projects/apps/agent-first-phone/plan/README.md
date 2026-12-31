# Build plan — Agent-first phone

The plan answers **what to do next and in what order**, not what to build.

## Current status

The [spec](../spec/README.md) is written. The app lives in a separate private repo, `DDancingDeath/agent-first-phone`; its README says what is built and tested. Nothing has been tested on a phone.

**Next:** settle the [differences](#differences-to-settle), then do the [phone checklist](#test-on-a-real-phone).

## Roadmap

- **M0 — Prove the actions**: typed commands on a real phone, first in practice mode, then real calls, texts and WhatsApp to a test contact. Includes the dark screen.
- **M1 — Talk to it**: the same by voice, with about 40 real commands in English and Hinglish. It asks when it isn't sure who I mean.
- **M2 — Make it the home screen**: becomes the launcher, with a way back to the normal one and an emergency call button.
- **M3 — Live with it for a day**: use it as my only home screen, write down every time I had to leave it, and decide whether to go on.

## First prototype (decided)

A normal Android app comes before the launcher. It covers M0 and M1, and the spec defines it. A wake phrase comes later.

Also use Gemini on Android for a day and write down what it gets wrong. Build only what it lacks.

## Test on a real phone

Use a **test contact** whose phone you control, and a spare WhatsApp account if you can. Install using the code repo's README. Limits such as the cancel window are in the spec's [constants](../spec/README.md#constants-single-home). Stop at the first wrong call or message and write down what you said.

**In practice mode**

| # | Do | Expect |
|---|---|---|
| 1 | Open the app for the first time | Practice mode is on. Setup lists the missing access |
| 2 | Allow each item in Setup | Each one disappears from the list |
| 3 | Type "call" and the test contact's name. Say nothing | It says "Practice mode" and the name, waits for the cancel window, then says who it would have called. No call |
| 4 | Say the same command by voice, then say "ruko" in the window | "Cancelled." |
| 5 | Call a first name that two contacts share, then say "the second one" | It lists them, then announces the second. Cancel it |
| 6 | Say "when I say", that first name, "I mean" and one full name. Then call the first name | It announces that person without asking. Cancel it |
| 7 | Say "SMS", the test contact's name and "I'm late". Choose a SIM if asked. Then say "WhatsApp" | It reads the text back, then reads it again for WhatsApp. Nothing is sent |
| 8 | Say yes to that WhatsApp message | The screen goes dark, the chat opens, and it says the chat and text matched. The draft is unsent. Delete it |
| 9 | Start another message, wait past the confirmation limit, then say yes | It says it stopped waiting. The yes does nothing |
| 10 | Turn on the dark screen. Hold to give a command, then double tap. Repeat with a volume key | It hears the command. Both ways leave the dark screen |
| 11 | Turn on the dark screen and call this phone from another one | The dark screen lifts and the call can be answered |
| 12 | Type "call police". **Don't press call** | The dialler opens with 112 and nothing is dialled. Go back |

**In real use, only if every step above passed**

| # | Do | Expect |
|---|---|---|
| 13 | Turn practice mode off and call the test contact. Say nothing | It asks before turning off. The call starts on speaker after the window. With two SIMs and no default, it asks which first |
| 14 | Send the test contact a text and say yes once | It arrives once, and the app says it was sent |
| 15 | Send the test contact a WhatsApp message and say yes once | It arrives once in the right chat, and the app comes back. If a check fails, it doesn't press Send and says why |
| 16 | Open Learned and delete one item | It lists the people you contacted, and the item goes |

## Differences to settle

The spec is the target. These places in the code repo disagree with it or with each other:

- `docs/architecture.md` rule 3 says a shared name always asks unless there is a name rule. The code can also act after repeated picks, as the spec and its README say. Fix the doc.
- Its README says the dark screen lifts when something must be chosen on screen. The code lifts it only for a SIM question or when it can't speak. See the open question in the spec.
- `docs/architecture.md` rule 5 says it stops if it can't tell which WhatsApp chat is open. The code goes on when the line under the title is missing. See the open question in the spec.
- The code starts a call by itself even when it can't listen for "cancel". The spec's default is to wait for a tap.

## Research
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

- See [differences to settle](#differences-to-settle). Other issues belong in the code repo.

## Decision log

- 2026-12-26 · Prototype as an Android launcher, not a new OS · It tests the experience without months of system work · Considered: custom Android build, a new OS
- 2026-12-31 · Private repo for the app, this public one for the idea · Keeps code and personal data out of public docs · Considered: one repo
- 2026-12-31 · Normal app before a launcher · It proves the risky phone actions first · Considered: launcher first
- 2026-12-31 · Rules-based parser before any cloud AI · Fast, free, private, works offline and is easy to test · Considered: cloud model, model on the phone
- 2026-12-31 · Practice mode on by default · Mistakes are harmless until I trust it · Considered: real actions from the start
- 2026-12-31 · Accessibility overlay for the dark screen · It covers other apps without rooting, and the same access presses Send in WhatsApp · Considered: turning the screen off, virtual display
- 2026-12-31 · Calls use a cancel countdown; messages need a yes · A call can be stopped or hung up, but a sent message can't be taken back reliably · Considered: a yes for both, no check for calls
