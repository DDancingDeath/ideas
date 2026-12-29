# Agent-first phone: prior art, person memory and safety

Research date: 27 December 2026. Web and GitHub reading only. Nothing was installed, built or tested on a phone.

How to read the claims:

- A linked claim comes from the linked page. Project READMEs describe their own product, so their feature claims are the author's, not tested here.
- **[Inference]** is my reasoning. **[Unverified]** means I found no reliable source or it needs a test on your phone.
- I don't know your phone model or Android version. Several answers depend on them.

## 1. Verdict

**Don't build a general assistant. Try Gemini for a day, then build only the part it lacks.**

Gemini already covers most of "call Swati", "text Swati I'm late" and "send it on WhatsApp":

- It makes calls and sends texts [on a locked phone, once you allow it](https://support.google.com/gemini/answer/14576209?hl=en).
- It [calls and messages on WhatsApp](https://support.google.com/gemini/answer/15574928?hl=en).
- It [reuses the last app it used for the same contact](https://support.google.com/gemini/answer/15574928?hl=en), so a basic form of "which app with which person" exists.
- It can use [call logs "to help Gemini connect you to the right person"](https://support.google.com/gemini/answer/15575143?hl=en).
- It is [available in India, in Hindi and English](https://support.google.com/gemini/answer/14579026?hl=en).

What is still worth building:

1. A person memory you can see, correct and trust, which says why it chose a Swati.
2. Your own rules for when to ask and when to act.
3. Your own wake phrase and Hindi-English commands.
4. A log of what was done, held on the phone.

If a day with Gemini shows these don't bother you, stop there. If they do, build a thin app around them and borrow the rest.

**Four findings that change the existing plan**

| Finding | Effect |
|---|---|
| Picovoice disabled free Porcupine keys on 30 June 2026 and [plans no non-commercial tier](https://github.com/Picovoice/porcupine/issues/1574) | The engine `wake-word-poc` recommends no longer works for free. Replace it. |
| Calling other apps' AppFunctions needs a permission [granted only to authorised system assistants](https://developer.android.com/ai/appfunctions) | Your app can't use the clean tool route Gemini has. Use intents, notification replies and, last, screen control. |
| An app that provides the `VoiceInteractionService` is [exempt from the background microphone limit](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start) | Make the app your default digital assistant, not only a launcher. |
| A small MIT project, [friday-mobile](https://github.com/n1dlee/friday-mobile), already has most of the voice, person and app-choice structure | Port parts of it before writing your own. |

## 2. What exists today

### 2.1 Products

**Gemini on Android**

- Calls and texts: works while locked with the setting on. Some requests that touch personal content [still need an unlock](https://support.google.com/gemini/answer/14576209?hl=en). The page says "text messages"; whether WhatsApp sends also work while locked is **[Unverified]**. Test it.
- WhatsApp limits: it can't read your WhatsApp history or send media. It can [read and reply through notifications](https://support.google.com/gemini/answer/15574928?hl=en).
- Relationships: "call my sister" works [if the relationship is saved in your instructions](https://support.google.com/gemini/answer/15575143?hl=en).
- Same-name contacts: one how-to site reports that Gemini [gets confused when a name appears twice](https://goodroid.mediadoma.com/gemini-wont-call-a-contact-how-to-fix-your-contacts). This is a single secondary source. I found no Google page explaining how it chooses, or a way to inspect or correct the choice.
- Multi-step app control ("screen automation"): a beta, [available in India](https://support.google.com/gemini/answer/16940971?hl=en). It is limited to:
  - Pixel 10 and 11 models, Galaxy S26, Z Flip 8, Z Fold 8, Tab S12 and Motorola Signature 27
  - selected apps
  - English, Japanese, Korean and Spanish, so not Hindi
- It runs apps in an on-device virtual phone and [asks you to finish steps such as payment](https://support.google.com/gemini/answer/16940971?hl=en).
- "Play the movie": Gemini controls media, but starting a named film in your chosen app is **[Unverified]**.

**Google Assistant**

Google said it would start removing Assistant from phones on [4 September 2026](https://arstechnica.com/ai/2026/08/google-plans-to-kill-assistant-on-your-phone-on-september-4/), over several weeks. Don't build on it. Gemini's help still says [Assistant powers some quick voice actions](https://support.google.com/gemini/answer/14579631?hl=en) behind the scenes.

**Samsung Bixby and Perplexity**

- New Bixby in One UI 8.5 is mainly for [controlling the phone's settings in plain language, with web search from Perplexity](https://www.samsungmobilepress.com/articles/bixby-one-ui-8-5-conversational-device-agent).
- Its supported list includes English (India) but [not Hindi](https://www.samsungmobilepress.com/articles/bixby-one-ui-8-5-conversational-device-agent).
- Perplexity can be opened with ["Hey Plex"](https://economictimes.indiatimes.com/news/new-updates/samsung-galaxy-s26-perplexity-ai-assistant-hey-plex-feature-laucnh-details/articleshow/128701002.cms) on Galaxy S26. Calls, messages and locked use through it in India are **[Unverified]**.
- Neither is a reason to skip the project, and neither can be reused in your app.

**Tasker**

- Its AI generator [writes automations from a description](https://sites.google.com/view/taskerpedia/features/ai-generator). It helps you build automations; it is not a live agent.
- WhatsApp sending normally uses the AutoInput add-on to [tap WhatsApp's Send button](https://forum.joaoapps.com/index.php?resources/automatically-send-messages-or-files-images-videos-documents-etc-via-whatsapp.370/).
- Good for proving an action on your phone before writing code. Paid and closed source **[Unverified: from general knowledge]**.

### 2.2 Open source

Licence and last-push dates come from the GitHub API on 27 December 2026. Star counts are left out of the judgement: several projects are only weeks old and gained stars very fast.

**Runs on the phone without a PC**

| Project | Licence | Last push | What it does | Worth reusing |
|---|---|---|---|---|
| [friday-mobile](https://github.com/n1dlee/friday-mobile) | MIT | 26 Dec | Hands-free voice assistant: offline wake word, owner's voice check, calls, SMS, WhatsApp, Telegram. Tuned for Russian and English. Uses Groq in the cloud. Preview quality, very small project. | **Best match.** `ChannelChooser`, `PeopleResolver`, `LockPolicy`, `SmsConfirmation`, `SpeakerGate`, notification replies |
| [jarvis](https://github.com/judejulius/jarvis) | GPL-3.0 | 21 Dec | Wake word by sherpa-onnx, Hinglish and Hindi instant commands, screen control. When the phone is locked it wakes the screen and asks you to unlock. | [`ContactMatcher`](https://github.com/judejulius/jarvis/blob/HEAD/app/src/main/java/com/jarvis/assistant/contacts/ContactMatcher.kt): Hindi-to-Roman names, family words, "pehla/doosra" answers |
| [Mika](https://github.com/wangzan101/Mika) | Apache-2.0 | 26 Dec | Controls apps on a hidden background screen, reads contacts, SMS and call logs, places calls. Needs a [one-time wireless debugging setup](https://github.com/wangzan101/Mika/blob/main/docs/setup-guide.en.md). Repository created 29 Oct 2026. | Best screen-control fallback for a dark-screen design. Turn off its default ["Autonomous" mode](https://github.com/wangzan101/Mika/blob/main/docs/modes.en.md); SMS and in-app sends aren't confirmed in either mode. |
| [Sovervox](https://github.com/JCKGH/Sovervox) | GPL-3.0 | 27 Dec | Private assistant for GrapheneOS. Marks notification and web text as untrusted and asks before acting on it. Calls and texts wait for unlock. | Safety design |
| [OpenUltron](https://github.com/codeWithNitish01/OpenUltron) | Apache-2.0 | 26 Dec | Windows and Android assistant. The phone version is a test release and is tap-to-talk only. | Instant commands without a model |
| [Dicio](https://github.com/DicioTeam/dicio-android) | GPL-3.0 | 26 Dec | Mature offline voice assistant with calls, media, timers and wake word. Hindi isn't in its language list. | Skill structure. Its [call flow confirms before dialling](https://github.com/DicioTeam/dicio-android/blob/HEAD/app/src/main/kotlin/org/stypox/dicio/skills/telephone/TelephoneSkill.kt). |
| [Home Assistant app](https://github.com/home-assistant/android) | Apache-2.0 | 26 Dec | Smart-home voice client, needs a Home Assistant server. | Its [on-device microWakeWord code](https://github.com/home-assistant/android/tree/HEAD/app/src/main/kotlin/io/homeassistant/companion/android/assist/wakeword) |
| [Panda / blurr](https://github.com/Ayush0Chaudhary/blurr) | [Personal use only](https://github.com/Ayush0Chaudhary/blurr/blob/main/LICENSE) | 13 Jan | Kotlin agent that taps through apps. Needs a cloud model. Its README says memory is turned off. | Little. Quiet for 11 months. |

**Needs a PC or server**

| Project | Licence | Last push | Notes |
|---|---|---|---|
| [mobilerun, formerly DroidRun](https://github.com/droidrun/mobilerun) | MIT | 26 Dec | The agent is Python 3.11+ and drives the phone over USB or the cloud. The phone part, [Portal](https://github.com/droidrun/mobilerun-portal), is AGPL-3.0. Useful for testing, not as your app's base. |
| [Open-AutoGLM](https://github.com/zai-org/Open-AutoGLM) | Apache-2.0 | 6 Mar | [Controls the phone through ADB from Python](https://github.com/zai-org/Open-AutoGLM/blob/main/README_en.md). Has a multilingual 9B model. |
| [Mobile-Agent](https://github.com/X-PLUG/MobileAgent) | MIT | 14 Dec | Research family of screen-driving models and agents. |
| [AppAgent](https://github.com/TencentQQGYLab/AppAgent) | MIT | 19 Mar 2025 | [Needs a PC and ADB](https://github.com/TencentQQGYLab/AppAgent). Not active. |
| [OpenClaw Android](https://github.com/openclaw/openclaw/blob/main/docs/platforms/android.md) | MIT | 27 Dec | A companion that [needs a Gateway on macOS, Linux or Windows](https://github.com/openclaw/openclaw/blob/main/docs/platforms/android.md). It searches contacts, call logs and SMS, but that page lists no command to place a call or send an SMS. Its warning about forwarded notifications is worth copying. |

GPL and AGPL code is fine in an app only you use. If you ever share the app, the whole app takes on those terms **[Inference; not legal advice]**. MIT and Apache code avoids this.

## 3. Lessons from Humane and Rabbit

**Humane AI Pin**

- Every request went through Humane's servers, ["at best quite slow and at worst a total failure"](https://www.theverge.com/24126502/humane-ai-pin-review). The reviewer estimated that half his calls simply didn't go through.
- It launched without [timers, alarms or calendar](https://www.theverge.com/24126502/humane-ai-pin-review), and ran warm with poor battery life.
- Between May and August 2024, [more were returned than bought](https://www.theverge.com/2024/8/7/24211339/humane-ai-pin-more-daily-returns-than-sales).
- When the servers closed on 28 February 2025, [the AI features stopped](https://www.layer3labs.io/gear/reviews/humane-ai-pin).

**Rabbit R1**

- A security test of its app-control service found [Playwright browser scripts, and no source for the promised action model](https://www.obscuritylabs.com/resources/blog/rabbit_pentest). Playwright is an ordinary web automation tool.
- Third-party service keys leaked. Rabbit [confirmed it had to replace them](https://hole.rabbit.tech/security-investigation-062524).
- The often-quoted "5,000 daily users" is wrong. The Verge [corrected it](https://www.theverge.com/2024/10/7/24264275/correction-only-5000-people-are-using-the-rabbit-r1-at-any-given-time-not-in-a-day): about 20,000 a day, with 5,000 at any one time.

**What to take from this [Inference]**

1. Being on your existing phone, number and contacts already avoids Humane's biggest handicap.
2. Calls must work reliably before anything clever is added. Calls to saved contacts should work without internet.
3. Keep the screen as a fallback. Dark by default is good; no screen at all is not.
4. Say plainly what isn't supported instead of failing after ten seconds.
5. Keep model keys out of the APK and the repo. Enter them on the phone and encrypt them with Android Keystore.

## 4. Tools first, or driving the screen?

**Tools should be the main path. Screen driving should be a labelled fallback.**

### What the numbers say

| Source | Result | Caution |
|---|---|---|
| [AndroidWorld paper](https://arxiv.org/abs/2405.14573) | Best original agent completed 30.6% of 116 tasks | 2024 baseline |
| [AndroidWorld, December 2026](https://benchlm.ai/benchmarks/androidworld) | Up to 87.1% | Reported by the model's maker |
| [Another tracker](https://alloevil.github.io/llm-benchmarks-tracker/b/androidworld/) | One entry claims 100%; human score 80% | Self-reported. The tracker says the test no longer separates top systems. |
| [MobileWorld, ACL 2026](https://aclanthology.org/2026.acl-long.278/) | Best agent 51.7%, best single model 20.9% | Longer tasks across several apps, closer to real use |
| [BlinkAgent, December 2026](https://arxiv.org/pdf/2612.26032v1) | 49.3% success and 2.05 s of model time per step, on a Galaxy S26 Ultra | Model runs on the phone. Other on-device agents took 26 to 32 s for two-step tasks. |
| [V-Droid, 2025](https://arxiv.org/pdf/2503.15937v1) | 59.5%, 3.8 s per full step | Used two desktop GPUs |

AndroidWorld tasks average [14.3 steps](https://aclanthology.org/2026.acl-long.278/). At BlinkAgent's 2.05 s, that is about 29 s of model time **[my arithmetic]**. Your target for "call home" is 3 seconds.

### The honest counterpoint

I found **no published test comparing Android intents with screen driving on the same phone tasks**. The closest evidence is mixed:

- In a desktop test, tool-only agents did *worse* (53%) than screen-only (71%), and a mix did best (75%). About half the tool-only failures were because [the tools didn't cover the task](https://arxiv.org/pdf/2506.07672v1).
- Another study found a mix raised success and [cut steps by up to 58.5%](https://www.modelscope.cn/papers/126771/summary).

So tools win only where a tool exists. Your list is short and fixed (call, text, WhatsApp, play), so coverage is achievable **[Inference]**.

### Suggested route for each action

| Action | First choice | Fallback | Limits |
|---|---|---|---|
| Phone call | [`TelecomManager.placeCall`](https://learn.microsoft.com/en-us/dotnet/api/android.telecom.telecommanager.placecall?view=net-android-37.0) with `CALL_PHONE` | Open the dialler with the number filled in | An ordinary app can't place emergency calls this way. Leave those to the system dialler. |
| SMS | `SmsManager` with `SEND_SMS` | Open the SMS app with text filled in | Always read back first |
| WhatsApp message | Reply through an existing notification | `wa.me` link, which only [fills in the text; you tap Send](https://androidsender.com/blog/wa-me-click-to-chat-whatsapp-links/en/) | See below |
| WhatsApp call | The contact's [WhatsApp call entry in the phone book](https://stackoverflow.com/questions/38655458/android-make-a-whatsapp-call-via-app-link-intent) | Open the chat | A community method, not an official API. Locked and dark-screen use **[Unverified]** |
| Play a film | A link or play request the video app accepts | Open the app at search | Varies by app **[Unverified; test yours]** |

**WhatsApp is the hardest part.** I found no official way for a personal app to start a new WhatsApp message silently.

- A notification reply works only while that person has a live notification.
- Tapping Send through accessibility needs a usable screen, and could break the "dark screen" goal.
- WhatsApp's terms list ["auto-messaging" and "auto-dialing"](https://www.whatsapp.com/legal/terms-of-service) as not allowed, and restrict unauthorised automated use. One message you asked for is not bulk messaging, but WhatsApp doesn't say it's exempt. The account risk is **[Unverified]**.

Gemini already sends WhatsApp messages through an official route. It may stay the better tool for this one job.

### Android limits that shape the design

- Android [blocks starting screens from the background](https://developer.android.com/guide/components/activities/secure-bal), with exceptions such as the draw-over-other-apps permission. This affects WhatsApp and video, which open an app.
- A microphone service [can't be started from boot](https://developer.android.com/about/versions/15/behavior-changes-15). The assistant role should avoid relying on that; test it on your phone.
- Sideloaded apps face ["restricted settings"](https://support.google.com/android/answer/12623953?hl=en). You allow them once in App info. SMS and call-log access also depend on [the installer allowing it](https://source.android.com/docs/core/permissions/runtime_perms).
- With Advanced Protection on, Android 17 [removes accessibility access from assistants and automation apps](https://thehackernews.com/2026/03/android-17-blocks-non-accessibility.html).
- Developer verification [expands globally in 2027](https://developer.android.com/developer-verification). [Installing by ADB stays exempt](https://developer.android.com/developer-verification/guides/faq), so your prototype isn't blocked.

## 5. Knowing which Swati you mean

### 5.1 The rule that matters

The language model works out *what you said*. Ordinary code works out *who it is*.

The model returns something like `{action: message, person: "Swati", text: "I'm late", app: none}`. It never supplies a phone number. The resolver picks a contact from your phone book, and the phone action accepts only that contact's ID.

### 5.2 Why this is memory, not training

- The facts are small and specific: "Swati at work means Swati Rao". A database row stores that exactly.
- A correction takes effect on the next command. You can read it, edit it and delete it.
- Training would need many examples, couldn't show its reason, and could forget or blur people. Your contacts also change.
- Published work on voice assistants takes the same route. One study [retrieved similar-sounding names from the user's own list](https://arxiv.org/pdf/2409.15353v1) at the time of the request and cut name errors by up to 73.6%.

What "learning" means here is counting, remembering corrections and looking them up. The weights below can later be adjusted from your own log, without training a language model.

### 5.3 Step 1: hear the name

Speech recognition is the first place it can go wrong.

- Give the recogniser your likely contact names through [`EXTRA_BIASING_STRINGS`](https://developer.android.com/reference/android/speech/RecognizerIntent) (Android 13+). Whether your phone's recogniser uses the hint is **[Unverified]**.
- For Hindi and English together, use [language switching](https://developer.android.com/reference/android/speech/RecognizerIntent) (Android 14+). One developer found "dizzy" came back as "डीसी" until he chose the [high-precision setting](https://hackernoon.com/testing-androids-on-device-speech-recognition-with-hindi-english-code-switching), which is slower.
- Keep the top few guesses, not only the first. Match all of them.

### 5.4 Step 2: find candidates

1. Clean up: lower case, drop "ji", "aunty", "bhai" as titles, but keep the original.
2. Turn Hindi script into Roman letters: स्वाति becomes `svati`.
3. Make a sound key by folding spellings that sound alike: `w→v`, `th→t`, `dh→d`, `ee→i`, `oo→u`, `ph→f`, `sh→s`, and double letters to one.
4. Look up aliases, then exact names, then sound keys, then near spellings.

A quick check of that key:

| Name | Key | Letters away from स्वाति |
|---|---|---|
| Swati, Swathi, Svati, Swaati, Swatee | `svati` | 0 |
| Sweety | `sviti` | **1** |
| Shweta | `sveta` | 2 |
| Shruti | `sruti` | 2 |
| Smriti, Jyoti | `smriti`, `jyoti` | 3 |

So one letter off is not safe. "Sweety" would be confused with "Swati". **A near-spelling match must always ask.**

Soundex and Metaphone alone miss Indian spellings. Combining spelling clean-up, two sound keys and edit distance [raised matches found by about 18 points](https://zenodo.org/records/19329566/files/research_p.pdf?download=1) in one small paper. Amazon's [IndicSoundex](https://cdn.amazon.science/86/4e/ebc49f01492d89307dbb45d0faf2/indicsoundex-algorithm-for-text-matching.pdf) covers Hindi and English across scripts, with uneven results. For harder names, [IndicXlit](https://github.com/AI4Bharat/IndicXlit) (MIT) is a transliteration model, but start with the simple table.

Name strength, `N`:

| Match | N |
|---|---|
| Alias you confirmed, or full name | 1.0 |
| One whole word of the name | 0.95 |
| Same sound key | 0.85 |
| Near spelling | 0.6, always ask |

Family words need your own aliases. "Nani" and "dadi" are different people, though jarvis's table puts them together.

### 5.5 Step 3: score

```
score = 4.0 × N   name match
      + 2.0 × A   how often and how recently you talk
      + 1.5 × C   the current conversation is about this person
      + 1.0 × F   fits the action (you usually call this one, or text that one)
      + 0.5 × T   fits this time of day and day of week
      + L         corrections, between -2 and +2
```

- **A (closeness).** Add up past contacts, each fading by half every 30 days. A call you made that lasted over 30 seconds counts 1.0, a message you sent 0.7, an answered incoming call 0.7, a missed call 0.2. Then `A = min(1, log(1+x) / log(21))`. This stops one very busy contact from winning everything.
- **C (context).** 1 if you mentioned them, spoke to them or got their message in the last 10 minutes, fading to 0 over an hour.
- **T (time).** Use only after five past contacts. Otherwise 0.
- **L (corrections).** "No, the other Swati" adds 1 to the right person and takes 1 from the wrong one, for that spoken name and action. It fades over months.

These weights are my starting guesses, not measured values. Log each decision and adjust after two to four weeks.

**Worked example.** Three saved contacts, each matching "Swati" with N = 0.95:

| Contact | x | A | C | F | T | Score |
|---|---|---|---|---|---|---|
| Swati Sharma (you call often) | 12 | 0.84 | 0 | 1 | 0.6 | **6.78** |
| Swati Rao (work) | 2 | 0.36 | 0 | 0.5 | 0.1 | **5.07** |
| Swati Tailor | 0.1 | 0.03 | 0 | 0 | 0 | **3.86** |

Swati Sharma leads by 1.71. But if Swati Rao messaged you five minutes ago, her score becomes 6.57. The lead is only 0.21, so the agent asks. That is the behaviour you want.

### 5.6 Step 4: ask or act

| Situation | Call | Message |
|---|---|---|
| One contact fits, strong name match | Say the name, then call | Read back name, app and text; wait for yes |
| You set a rule: "Swati means Swati Sharma" | Say the name, then call | Same |
| Several fit, lead of 1.5 or more, **and** you have confirmed this choice at least 3 times | Say the name, then call | Same |
| Several fit, anything else | Ask | Ask, then read back |
| Near spelling only, or unclear speech | Ask | Ask |
| Late night, foreign number, or never contacted before | Ask | Ask |

- Score alone never unlocks acting on a shared name. It takes your rule or three confirmed picks. This keeps your goal that it "never calls or messages the wrong person without asking first".
- Say a useful difference, not only the name: "Swati Sharma, or Swati Rao from work?" Offer two or three at most.
- When it acts, say "Calling Swati Sharma" and leave about 1.5 seconds for "stop". A call can't be undone.
- "Why her?" should answer from the score: "You call her most, and you usually call in the evening."

**Choosing the app.** In order: the app you named; the app you usually use with this person for this action; the app the current conversation is on; your general default. friday-mobile's [`ChannelChooser`](https://github.com/n1dlee/friday-mobile/blob/main/app/src/main/java/com/friday/ai/core/people/ChannelChooser.kt) does nearly this and records its reasons. Change one thing: it defaults to SMS for numbers in your own country, while you may prefer WhatsApp.

### 5.7 What it can really see

- Android's own "times contacted" fields [always return 0 since Android 10](https://source.android.com/docs/core/permissions/contacts-affinities). Count from the call log and your own action log.
- WhatsApp history isn't available. You see only notifications that arrive after access is granted, plus messages the agent sends. **WhatsApp closeness starts at zero.** A two-minute setup asking about your top ten people fixes much of this.
- Don't let incoming messages raise closeness much. Otherwise someone could push themselves up by messaging you repeatedly.

### 5.8 What to store

A local SQLite (Room) database:

| Table | Holds |
|---|---|
| `person` | Contact ID, label ("work"), pinned default |
| `alias` | Spoken form, sound key, person, source (you said it, or guessed), times confirmed |
| `interaction` | Person, app, direction, type, time, length. **No message text.** |
| `app_preference` | Person, action, app, count |
| `correction` | Spoken form, action, chosen, rejected, time |
| `decision_log` | What was heard, candidates, scores, reason, result. Delete after 30 days. |

- Store the contact's `lookupKey`, not only its ID, because IDs can change after sync or merging.
- Only what you say or confirm can create an alias or default. Text from messages must never write to memory.
- Turn off Android backup. The wake-word app currently has [`allowBackup="true"`](https://github.com/DDancingDeath/wake-word-poc-app/blob/HEAD/app/src/main/AndroidManifest.xml) (private repo).
- Commands you must have: "what do you know about Swati?", "forget that", "Swati means Swati Sharma".

You don't need a vector database or a memory service such as [mem0](https://github.com/mem0ai/mem0). A few hundred contacts fit in a simple table.

### 5.9 Permissions

| Permission | For | Needed? |
|---|---|---|
| `RECORD_AUDIO`, microphone foreground service, `POST_NOTIFICATIONS` | Listening | Yes |
| `READ_CONTACTS` | Names and numbers | Yes |
| `CALL_PHONE` | Calls | Yes |
| `SEND_SMS` | Texts | Yes |
| `READ_CALL_LOG` | Closeness, time of day | Strongly useful |
| Default assistant role | Background microphone, launch by button | Recommended |
| Notification access | WhatsApp replies, recent conversation | Later, opt in |
| `READ_SMS` | SMS closeness | Skip at first |
| Accessibility | Tapping Send, screen fallback | Avoid until needed |
| Draw over other apps | Opening apps from the background | Only if tests show it's needed |

## 6. Safety

| Risk | Evidence | Design answer |
|---|---|---|
| **Wrong person** | Near spellings such as Sweety and Swati are one letter apart (section 5.4) | Rules in 5.6. Confirm by name, not "shall I send it?" |
| **Misheard message** | On-device recognition can return [plausible but wrong words](https://hackernoon.com/testing-androids-on-device-speech-recognition-with-hindi-english-code-switching) | Read the exact text back. "Change it" re-records. |
| **Hidden instructions in messages** | Researchers used calendar invites to make Gemini [open apps, start video and control a home](https://arxiv.org/abs/2508.12175). In another test, outside content misled phone agents [42% of the time](https://agenthazard.github.io/) on average. | See below |
| **Someone else's voice, a recording or a clone** | A voice match [doesn't show the speech is live](https://cs-match.com/guides/voice-anti-spoofing-deepfakes) | Treat voice ID as a noise filter, never as a password |
| **False wake-ups** | openWakeWord aims for [under 0.5 false triggers an hour](https://github.com/dscripka/openWakeWord). That could still be several a day. | A chime on waking, a short listening window, no action on silence |
| **Lost control** | | "Stop" always works; notification with a Stop button; plain activity log |
| **Emergency calls** | Gemini itself says [not to use it for these](https://support.google.com/gemini/answer/15575143?hl=en) | Never route them through the agent. Keep the system button. |

**Keeping message text from giving orders**

1. Only your speech after the wake word can start an action.
2. When reading out a notification, use a model call that has *no tools*. Its output is spoken, never executed.
3. If any outside text is in the conversation, every action needs a fresh yes that names the person and action. Mika already [forces its asking mode when notification text is present](https://github.com/wangzan101/Mika/blob/main/docs/modes.en.md).
4. The app checks each action in code: allowed action, real contact ID, confirmation still valid.

This follows the published idea of [keeping the planner away from untrusted data](https://arxiv.org/abs/2503.18813). It lowers the risk; it doesn't remove it.

**Confirmations that work by voice**

- Say what will happen: "WhatsApp to Swati Rao: I'm late. Send?"
- Accept a small set of answers: yes, haan, bhej do; no, nahi, ruko.
- Silence, noise or anything else means no. The question expires after about 10 seconds.
- A yes applies to that exact person, app and text. Any change asks again.
- Don't confirm harmless things such as volume or timers. Too many questions teach you to say yes without listening.

**When locked.** Allow calls and message sends only if you've opted in. Don't read private messages aloud. friday-mobile's [`LockPolicy`](https://github.com/n1dlee/friday-mobile/blob/main/app/src/main/java/com/friday/ai/command/LockPolicy.kt) is a clear model, though its default trusts a voice match. I'd start with its stricter "unlock" setting for messages.

**OTP codes.** Android 15 and later [hides these from ordinary notification listeners](https://www.androidauthority.com/android-15-two-factor-authentication-codes-3492585/). Don't work around it.

## 7. What your existing ideas already give you

### wake-word-poc

This is more than an idea. The private repo [wake-word-poc-app](https://github.com/DDancingDeath/wake-word-poc-app) has working Kotlin code. Its README reports 24 passing tests; I read the code but didn't run them.

| Reuse | Change |
|---|---|
| `WakeWordDetector` interface, so engines can be swapped | Add a sherpa-onnx detector. Remove Porcupine. |
| `WakeWordService`: foreground microphone service, wake lock, Stop button | Start it through the assistant role. Automatic restart from the background may be refused by Android. The wake lock ends after 12 hours. |
| `TtsController`, Indian English voice | Add Hindi, and stop listening while it speaks |
| `WakeWordResponder` and its tests | The 5-second pause would block quick follow-ups. Shorten it and add a "listening for command" state. |
| `PhraseMatcher` | Don't use it for names. It deletes every non-English letter, so Hindi text disappears. |
| Manual test button | Keep it for testing without a microphone |

**Replacement wake-word engine: [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)** (Apache-2.0, active). You can set [any phrase without training](https://github.com/k2-fsa/sherpa/blob/master/docs/source/onnx/kws/index.rst). It can also do speech recognition and speaker checks. How well it catches "Hey Laddu" in your voice, and its battery use, are **[Unverified]**.

Alternatives: [openWakeWord](https://github.com/dscripka/openWakeWord) needs training for a new phrase, and its ready-made models are for non-commercial use. [microWakeWord](https://github.com/OHF-Voice/micro-wake-word) also needs training.

Starting with press-to-talk, as your plan says, is still right.

### cross-device-personal-agent

There is no code, only a design. It targets iOS and controls computers, so the app stack doesn't carry over. These [ideas](https://github.com/DDancingDeath/ideas/tree/main/projects/apps/cross-device-personal-agent) do:

- **A fixed list of allowed actions**, not a general shell. This is the right safety base.
- **The command record**: `commandId`, `kind`, `args`, `status`, `result`. Use it for phone actions and the activity log.
- **Repeat protection** by `commandId`, so a retry never sends a message twice.
- **Clarifying question as a normal reply type.** This fits "Which Swati?".
- **Approve and deny actions**, which map to a spoken yes or no.

Leave out Entra sign-in, the cloud control plane and push. A phone-only prototype doesn't need them. Later, "check my build" can be one more tool that calls that system.

### agent-first-phone

The plan holds up well: fixed actions, trust levels, press-to-talk first. I'd change three things:

1. Add the assistant role to the plan; a launcher alone doesn't solve background listening.
2. Move person memory from the backlog into the first voice milestone. It is the main reason to build.
3. Add a "Gemini for a day" step before M0.

## 8. Suggested order

1. **Gemini day.** Turn on locked calls and messages. Try 20 real commands, including both Swatis, Hindi-English and WhatsApp while locked. Write down each failure.
2. **Action test.** Plain buttons for a call, SMS, WhatsApp reply, WhatsApp call and film. Test each with the screen on, off and locked.
3. **Person memory.** Build the resolver as plain Kotlin with tests. No voice or model needed. Port friday-mobile's structure and write your own Hindi-English name matching.
4. **Press-to-talk**, with fixed command patterns first and a model only when they don't match.
5. **Wake word**, using sherpa-onnx in the existing service.
6. **Screen control**, only if step 2 shows a gap you care about. Try Mika before writing any.

**Stop if** Gemini handles 18 of the 20 commands and you don't mind the misses.

**Suggested targets:** no wrong-person actions in 100 test commands; 95% correct first choice after two weeks; under 20% of commands needing a "which one?" question. These are proposals, not published standards.

## 9. Still open

- Your phone model and Android version. They decide whether Gemini screen automation is available.
- Whether Gemini sends WhatsApp messages while locked, and what it does with two Swatis.
- Whether WhatsApp calls start with the screen off.
- Which video app you use, and whether it accepts a play request.
- "Hey Laddu" accuracy and overnight battery use.
- WhatsApp's attitude to one-off automated taps on a personal account.
