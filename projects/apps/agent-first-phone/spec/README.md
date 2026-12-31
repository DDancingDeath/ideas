# Functional spec — Agent-first phone

This is the **source of truth for what to build**: a normal Android app that takes a typed or spoken command and calls, texts, sends a WhatsApp message or searches YouTube.

Names and numbers in examples are invented. The example phone book is Asha Verma, Asha Rao, Ravi, Neha Kapoor, Papa, Meena Office and Dev Zutshi. Words in `code style` such as `callCancelWindow` are keys in [Constants](#constants-single-home).

## Scope

| Item | Rule |
|---|---|
| User | One owner, on their own unlocked phone |
| Platform | `minAndroid` or newer; Kotlin (suggested) |
| Input | Typing, or a talk button: hold to talk, or tap to listen until a pause |
| Command languages | English, Hinglish, and Hindi in Devanagari. Replies are in English |
| Understanding | Turning words into a command. Fixed rules on the phone, until an AI model takes over this step in M1 |
| Safety | Confirmation, choosing the person, emergency and WhatsApp checks are always fixed rules |
| Actions | Only those under [Commands](#commands). Anything else does nothing and says so |

## Glossary

| Term | Meaning |
|---|---|
| Announce | Say aloud who is about to be called |
| Read back | Show and say the person, app, number ending and exact text of a message |
| Pick | The owner's choice of a person when asked |
| Name rule | The owner's statement that a name means one contact |
| Dark screen | A black cover over the whole phone. The phone stays on and unlocked |
| Practice mode | Everything works except the final call or send |

## Commands

| Command | Example phrases | Result |
|---|---|---|
| Call | "call Ravi", "Ravi ko call karo", "रवि को कॉल करो", "call 98765 43210" | Announce, then call on speaker |
| Message | "text Ravi I'm late", "Ravi ko SMS bhejo ki main late hoon", "WhatsApp Ravi on my way" | Ask for anything missing, read back, wait for a yes |
| Play | "play old Hindi songs", "purane gaane chalao" | Open a YouTube search at once. The owner taps a result |
| Set a name rule | "when I say Asha, I mean Asha Verma", "Asha ka matlab Asha Verma hai" | Save it and say so |
| Yes | "yes", "haan", "send it" | Accept what is waiting |
| No | "no", "cancel", "nahi", "ruko" | Drop what is waiting |
| Emergency | "call police", "ambulance bulao", "call 112" | Open the phone dialler. See [Emergency](#emergency) |

- "Text" and "SMS" mean a text message, and "WhatsApp" means WhatsApp. "Tell Ravi I'm late" names no app, so the last app used for that person is used, or else it asks.
- The message text is kept exactly as heard or typed.
- An unsaved number works for calls and messages.

## Conversation states

Only one request is open at a time.

| State | Waiting for | Time limit | At the limit |
|---|---|---|---|
| `Idle` | A command | None | |
| `ChoosePerson` | Which contact | `questionExpiry` | Drop it |
| `ChooseNumber` | Which of the contact's numbers | `questionExpiry` | Drop it |
| `AskText` | The message | `questionExpiry` | Drop it |
| `ChooseApp` | Text message or WhatsApp | `questionExpiry` | Drop it |
| `ChooseSim` | Which SIM | `questionExpiry` | Drop it |
| `ConfirmMessage` | A yes to the read-back | `confirmExpiry` | Drop it |
| `CallAnnouncing` | The announcement to end | `announceCap` | `CallNeedsTap` |
| `CallWindow` | A chance to cancel | `callCancelWindow` | Call, if it could be stopped. See [Stopping a call](#stopping-a-call) |
| `CallNeedsTap` | A tap on Call now, or a yes | `confirmExpiry` | Drop it |
| `Working` | The result of a call or send | `callResultLimit`, `smsResultLimit`, `whatsAppResultLimit` | Say the result is unknown. Never retry |

### Allowed transitions

A step is skipped when its answer is already known.

| From | To |
|---|---|
| `Idle`, call | `ChoosePerson` → `ChooseNumber` → `ChooseSim` → `CallAnnouncing` |
| `Idle`, message | `ChoosePerson` → `ChooseNumber` → `AskText` → `ChooseApp` → `ChooseSim` (text messages only) → `ConfirmMessage` |
| `Idle`, name rule | `ChoosePerson` → `Idle` |
| `CallAnnouncing` | `CallWindow` if it was heard; `CallNeedsTap` if it could not be spoken or was cut short; `Working` on a yes |
| `CallWindow` | `Working`; `CallNeedsTap` if it can't be stopped |
| `CallNeedsTap` | `Working` |
| `ConfirmMessage` | `Working` on a yes; back to an earlier step or a new read-back after a change |
| `Working` | `Idle` |
| Any waiting state | `Idle` on a no; the start of a new command, which replaces the old one (not in `AskText`) |
| Any state | `Idle` with the dialler open, on an emergency request |

- In practice mode, calls and texts go to `Idle` instead of `Working`.
- An answer counts only for the question that was open when the owner began to speak or type. A late yes never confirms a newer question.
- In `AskText`, the words are the message, even "yes" or "call Neha". Emergency requests and clear refusals such as "don't send it" are the exceptions. If the words may be a refusal, such as "no", ask "Cancel, or send those words?". A bare emergency word has its own question. See [Emergency](#emergency).
- In `Working`, new commands are refused, except an emergency request. "Stop" stops a WhatsApp send that has not been pressed. A text or call can't be stopped.

## Confirmation rules

| | Calls | Messages |
|---|---|---|
| Before acting | Announce the person, plus the number ending if they have several and the SIM if one was chosen | Read back in full |
| Silence | The call starts when `CallWindow` ends | Nothing is sent |
| Yes | Call now | Send once |
| No | Cancel | Cancel |
| Unclear words | Cancel | Ask again |
| Owner still talking at the limit | Wait up to `lateSpeechGrace`, then cancel | Not applicable |
| Speech heard but the words were lost | Cancel | Say so and keep waiting |
| Correction | "no, call Neha" or "not Ravi, Neha": announce again with a new window | "send it to Neha instead", "WhatsApp pe bhejo", "change it to I'm here": read back again and wait for a new yes |
| "Wrong person" | Offer other matches. Never assume the next one | Same |

### Stopping a call

A call starts by itself only if the owner could have stopped it.

| Command was | Cancel button | Listening | Result |
|---|---|---|---|
| Typed | In view | Any | Call when `CallWindow` ends |
| Spoken, or button not in view | Any | Ready for at least `cancelReadyTime` when `CallWindow` ends | Call |
| Spoken, or button not in view | Any | Not ready for that long | Wait up to `cancelReadyCap` more, then `CallNeedsTap` |
| Spoken, or button not in view | Any | Not possible: no microphone access, no speech service, or it failed | `CallNeedsTap` at once |

`CallNeedsTap` says why, and lifts the dark screen so the button can be seen.

### What counts as a yes

| Question is | A spoken or typed yes counts |
|---|---|
| In view | At any time |
| Not in view: dark screen, or another app in front | Only after the whole read-back or announcement was spoken. Otherwise it is spoken again |

A no always counts. A tap on a button always counts. A question such as "yes?" is never a yes. Words that hold both a yes and a no are never a yes.

Outcomes are reported only as known: sent, partly sent, not sent, or can't tell.

## Refusals

| Request | Example | Response |
|---|---|---|
| Negated | "don't call Ravi" | Do nothing |
| Later | "call Ravi tomorrow" | Do nothing |
| Several people | "call Ravi and Neha" | Do nothing |
| WhatsApp or video call | "call Ravi on WhatsApp" | Do nothing |
| Money, photos, files | "send Ravi money" | Do nothing |
| Contacts can't be read just now | | Say so. Don't say the person is missing |
| Person not in contacts | "call Zubin" | Say they can't be found |
| Contact without a number | | Say so |
| Missing permission | | Say what is missing or that it did not happen |

## Choosing the person

First match wins. "Same name" means the same words, or the same words in the other script.

| # | Situation | Act or ask |
|---|---|---|
| 1 | A name rule fits one contact | Act |
| 2 | Name rules with the same name point to different people | Ask |
| 3 | Only one contact has the name, and any words left out are common surnames or initials, such as "Neha" for Neha Kapoor | Act |
| 4 | A role word was left out, such as "Meena" for Meena Office | Ask. Only a name rule stops it asking |
| 5 | The name has `picksToAct` picks in a row for one contact, who is the only match or leads by at least `clearLead` | Act |
| 6 | Several share the name, or another unusual word was left out, such as "Dev" for Dev Zutshi | Ask |
| 7 | The name only sounds or looks similar, such as "Raavi" for Ravi | Always ask |
| 8 | Nothing is close | Say so |

- A fuller match beats a partial one: "Asha Verma" beats "Asha Verma Office".
- Role words are family words ("papa", "didi"), titles ("sir", "Dr"), jobs ("driver", "electrician"), places ("office", "gym"), and tags such as "friend", "new" and SIM names.
- A role said alone needs the whole saved name. "Papa" and "dad" call a contact saved as Papa. One saved as "Ravi Papa" is only offered.
- "Ji" is ignored in names.
- Someone picked before for a similar-sounding name is offered too.
- One person saved twice, with the same name and overlapping numbers, counts once.
- Offer at most `maxPeopleOffered`. The owner may answer by position, by surname, or with the full name of someone not listed.
- A choice must be the whole answer. "The second bus is late" chooses nobody.
- Picks in a row restart when the owner picks someone else for that name.

### Ranking

`score = 4 × match + 2 × closeness + 1.5 × current + picks`. The lead is the top score minus the next.

| Part | Value |
|---|---|
| match | Same name 1.0; same words within a longer name 0.95; sounds the same 0.85; close spelling 0.6; only the first name fits 0.5 |
| closeness | `min(1, ln(1 + contact) / ln 21)`, where contact adds 1 per call and 0.7 per message, each halving every `contactHalfLife` |
| current | 1 up to 10 minutes after the last contact, falling evenly to 0 at 60 minutes |
| picks | +1 for each pick of them, −1 for each time they were turned down, each halving every `pickHalfLife`; total kept between −2 and 2 |

## What is learned, and when

| Learned | When it is saved | In practice mode | Used for |
|---|---|---|---|
| Name rule | At once | Saved | Choosing the person |
| Pick, and who was turned down | When the call or send goes ahead | Not saved | Choosing the person |
| Contact history: person, time, call or message | When a call starts or a message is known to be sent | Not saved | Ranking |
| Last app per person | When a message is confirmed | Saved | Skipping `ChooseApp` |
| SIM to use | Only on "always use Airtel" or its button | Saved | Skipping `ChooseSim` |

Nothing is learned about unsaved numbers. The **Learned** screen lists every item with a delete button, and can delete everything after a check.

## Numbers and SIM

| Case | Rule |
|---|---|
| One number | Use it |
| Several | Ask each time. Accept a position or the last two or more digits |
| Number given that belongs to one contact | Treat it as that contact |
| Number shared by several contacts | Ask whose it is |
| No country code | Add the SIM's country, else the network's, else India's |
| Phone has a default SIM, or only one SIM | Use it without asking |
| Several SIMs and no default | Use the SIM saved for calls or for texts, else ask. "Airtel" is for once; "always use Airtel" is saved |

Calls and texts keep separate SIM choices. WhatsApp never asks for a SIM.

## Sending on WhatsApp

Only the ordinary WhatsApp app is supported, not WhatsApp Business. After the yes, open the chat for the person's number with the text filled in. Press Send once, and only when **every** check passes on two looks in a row, within `whatsAppCheckLimit`:

| Check | Pass |
|---|---|
| Phone | Screen on and unlocked |
| App | WhatsApp is in front, and its chat opened after the yes |
| Person | The chat title is the contact's name, or the full number if WhatsApp shows a number |
| Shared name | No other contact with a different number has the same name |
| Group | The line under the title is about one person, or is missing. WhatsApp hides it for some people. A group or an unrecognised line fails |
| Text | The message box holds exactly the confirmed text |
| Send button | Exactly one, visible and enabled |
| Speed | The look took no longer than `slowReadLimit` |

| After | Do |
|---|---|
| A check fails | Don't press. Show WhatsApp and say why |
| Pressed; the box is empty and the last message is the same text | Say it is in the chat. Return to the app |
| Pressed; not proved within `whatsAppAfterPressLimit` | Say it can't tell. Never press again |
| Accessibility access is off | Open the chat with the text filled in. The owner presses Send |

WhatsApp's screen is read only while a confirmed message is being sent.

## Dark screen

| Rule | Detail |
|---|---|
| Start | The Dark screen button, or by itself while a WhatsApp message is sent (a setting, on by default) |
| Needs | Accessibility and phone access, and no call or alarm in progress. If it can't start, a WhatsApp send goes on in view |
| Talk | Hold anywhere |
| Questions | Stay on the dark screen, because they are spoken. This includes choosing a person, number, app or SIM |
| Leave | Double tap, a volume key, or the power button |
| Hint | Show how to leave when it starts and on each touch |
| Time limit | `darkScreenLimit` after the last command |
| Lifts by itself | For a call, an alarm, the dialler, YouTube, when replies can't be spoken, when a call needs a tap, when a WhatsApp send isn't proved, and on any error |
| Frozen app | Ends itself after `darkHangLimit`, which removes the cover |
| Leaving during a WhatsApp send | Stops the send if Send has not been pressed |

## Emergency

| Rule | Detail |
|---|---|
| Never call or message | Only open the dialler with the number filled in. The owner presses call. Say so |
| What counts | The numbers below, any number the phone says is an emergency number, and requests for police, ambulance, fire or emergency help |
| Numbers | 112, 100, 101, 102, 103, 108, 181, 1033, 1077, 1078, 1090, 1091, 1098, 911, 999, 000 |
| Number shown | The one asked for, else 112 |
| Priority | Works from every state, drops what was waiting, and stops a WhatsApp send if it can |
| Saved contact with an emergency number | Same: dialler only |
| Mixed with a stop | "stop, call an ambulance" is a request. "Don't call the police" is not |
| Inside a message | "text Ravi the ambulance has arrived" is a message |
| Bare word, such as "ambulance" or "112", in `AskText` | Ask "Open the emergency dialler, or send that word?". "Yes" or the same word again opens it. "Send that word" makes it the message |
| Bare word at any other question | A request, unless it is exactly a saved contact's name or a number on offer |
| "Call an ambulance" at any question | A request |
| Practice mode | No change |

## Practice mode

On when first installed. Turning it off asks first.

| Action | In practice mode |
|---|---|
| Call | Announce and run the window, then say who would have been called |
| Text message | Read back and take the yes, then say nothing was sent |
| WhatsApp | Open and check the chat, never press Send, leave the draft |
| Play, name rules, emergency | Work normally |

A message read back in practice mode stays practice, even if the mode is turned off before the yes.

## Privacy and storage

| Data | Rule |
|---|---|
| Internet | The app has no internet permission |
| Learned data | Private app storage, left out of backups, never logged. At most `historyLimit` picks and `historyLimit` contact events |
| Contacts | Read when needed, not copied to storage |
| Texts being sent | The number only, until the result is known. If the app was closed first, say at the next start that the result is unknown |
| Conversation | Last `conversationLines` lines, in memory only |
| Voice | Never recorded by the app. Recognised on the phone when supported; otherwise the phone's speech service, which may send it to its provider |

## Permissions

| Access | For | Without it |
|---|---|---|
| Contacts | Finding people | Only numbers work |
| Make calls | Calls | Calls fail and say so |
| Phone state | Noticing calls, listing SIMs | No dark screen |
| Send SMS | Texts. The app can't read texts | Texts fail and say so |
| Microphone | Talking | Typing works |
| Accessibility | Pressing Send in WhatsApp, the dark screen | The owner presses Send; no dark screen |

The main screen lists what is missing, why it is needed, and how to allow it.

## Constants (single home)

None can be changed by the owner.

| Key | Value | Meaning |
|---|---|---|
| `minAndroid` | Android 10 | Oldest supported version |
| `callCancelWindow` | 6 seconds | From the end of the announcement to the call |
| `announceCap` | 15 seconds | Longest wait for the announcement to end |
| `lateSpeechGrace` | 10 seconds | Most extra time for someone still talking when the window ends |
| `cancelReadyTime` | 1 second | How long listening must have been ready before a spoken call starts |
| `cancelReadyCap` | 4 seconds | Longest wait for that after the window ends |
| `confirmExpiry` | 60 seconds | Waiting for a yes or a tap |
| `questionExpiry` | 120 seconds | Waiting for any other answer |
| `callResultLimit` | 10 seconds | Waiting to hear that a call started |
| `smsResultLimit` | 60 seconds | Waiting to hear that a text went |
| `whatsAppResultLimit` | 40 seconds | Whole WhatsApp send |
| `whatsAppCheckLimit` | 20 seconds | Time for the checks to pass |
| `whatsAppAfterPressLimit` | 10 seconds | Time to prove it was sent |
| `slowReadLimit` | 1 second | Longest a look at WhatsApp may take |
| `darkScreenLimit` | 10 minutes | Dark screen after the last command |
| `darkHangLimit` | 8 seconds | Frozen app before it ends itself |
| `picksToAct` | 3 picks | In a row, before choosing without asking |
| `clearLead` | 1.5 points | Lead needed as well |
| `maxPeopleOffered` | 3 people | In one question |
| `contactHalfLife` | 30 days | Fading of contact history |
| `pickHalfLife` | 90 days | Fading of picks |
| `historyLimit` | 500 entries | Kept per kind; the oldest go first |
| `conversationLines` | 40 lines | Kept on screen |

## Worked example

Practice mode is off. There is one SIM and nothing has been learned.

| Owner | App | State after |
|---|---|---|
| "call Asha" | "2 contacts match Asha. Which one? 1, Asha Rao. 2, Asha Verma." | `ChoosePerson` |
| "the second one" | "Calling Asha Verma. Say cancel to stop." | `CallAnnouncing` |
| (listens) | Announcement ends | `CallWindow` |
| (silence for `callCancelWindow`) | Places the call on speaker. Saves the pick | `Working` |
| | Call starts. Saves the contact event | `Idle` |

"Ruko" at any point before the call would have cancelled it and saved nothing. The next "call Asha" still asks, because one pick is fewer than `picksToAct`.

## Open questions

Milestones are in [`../plan/README.md`](../plan/README.md).

- `TODO(spec, blocks: M1)` — Where does the AI model run, and what may it see? **Default:** on the phone, with only the words of the command.
- `TODO(spec, blocks: M1)` — Should it remember which number to use for a person with several? **Default:** no, ask each time.
- `TODO(spec, blocks: M3)` — [`../idea.md`](../idea.md) wants a call to start within 3 seconds, which `callCancelWindow` rules out. What should be measured? **Default:** the announcement starts within 3 seconds.
- `TODO(spec, blocks: M3)` — Which app plays a named film? **Default:** YouTube search only.

## Out of scope

- Replacing the home screen, until M2.
- Wake word, and use while the phone is locked.
- Reading or replying to incoming messages.
- WhatsApp calls, group messages and WhatsApp Business.
- Payments, photos, files, alarms and reminders.
- Play Store release.
