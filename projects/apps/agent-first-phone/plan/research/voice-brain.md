# Voice and brain for the agent-first phone: research report

Date: 27 December 2026. Scope: personal, sideloaded Kotlin app on the user's own phone in India, speaking English, Hindi and Hinglish. Web research only. Nothing was built or measured on a phone.

How to read the claims:

- A claim with a URL was read in that source on 27 Dec 2026.
- **[Estimate]** means my arithmetic or judgement, with the inputs shown.
- **[Unverified]** means I found no reliable source, or only a weak one. Test it before relying on it.

---

## 0. Recommendation

**First prototype: Gemini 4 Live, called from Kotlin through Firebase AI Logic, on the paid tier. sherpa-onnx detects the wake phrase on the phone.**

```
sherpa-onnx wake phrase (on device, microphone foreground service)
   or a button / notification action as the always-works fallback
        |  release the wake-word microphone, open a session, play a beep
        v
Gemini 4 Live session (speech in -> tool call -> spoken reply)
        |  functionCallHandler
        v
Kotlin tool dispatcher: fixed allow-list, local contact matching, confirmation rules
        |  result returned to the session, which speaks it
        v
close the session, resume wake-word listening
```

| Question | Answer |
|---|---|
| Why this one | One service does listening, deciding and speaking. The Kotlin SDK already handles microphone capture, playback and tool callbacks. |
| End of speech to action | About 1.2 to 2.4 s **[Estimate]**, section 5.2 |
| Cost at 50 commands a day | About $8 a month, plausible range $5 to $12 **[Estimate]**, section 3.3 |
| Biggest unknown | How well it hears Hinglish and Indian names. No source tested this model on that. |
| Fallback if names fail | ElevenLabs Scribe v3 Live -> Gemini 3.5 Flash-Lite -> Android TextToSpeech. The tool dispatcher stays the same. |

Three findings that change the obvious plan:

1. **Porcupine is out.** Its free tier ended on 30 June 2026, keys stopped working, and no non-commercial tier is planned.
2. **An ordinary app cannot start microphone listening after a reboot by itself.** The user must open the app or tap a notification, unless the app is the default assistant.
3. **On-device Gemini Nano is a poor base for a screen-off agent today.** Google says calls made while the app's UI is in the background may be blocked, even from a foreground service.

---

## 1. Hands-free listening

### 1.1 Wake word engines

| Engine | Licence and cost | Custom phrase | Android fit | Verdict |
|---|---|---|---|---|
| **sherpa-onnx keyword spotting** | Apache-2.0 ([repo](https://github.com/k2-fsa/sherpa-onnx)) | Yes, as text, with no retraining. Each phrase has its own boost and threshold ([docs](https://k2-fsa.github.io/sherpa/onnx/kws/index.html)) | Pre-built Android APKs. English and Chinese+English models of about 3M parameters. The int8 encoder is 4.4 MB, with 160 or 320 ms model latency ([models](https://k2-fsa.github.io/sherpa/onnx/kws/pretrained_models/index.html)) | **Use first** |
| **openWakeWord** | Code Apache-2.0. Bundled models are CC BY-NC-SA 4.0, fine for personal use only ([README](https://github.com/dscripka/openWakeWord)) | Yes. A Colab notebook trains one in under an hour, but the README warns quality may be low in some settings | Python project. Community Kotlin ports exist: [msnilsen](https://github.com/msnilsen/openwakeword-android) (includes "Hey Jarvis") and [Suxsem](https://github.com/Suxsem/AndroidWakeWord). Both are tiny projects with under 10 stars | Second choice, or if sherpa-onnx triggers falsely too often |
| **microWakeWord** | Apache-2.0 | Yes, but the authors say training a good model "is still very difficult" ([repo](https://github.com/OHF-Voice/micro-wake-word)) | Built for microcontrollers | Skip |
| **Vosk** | Apache-2.0 ([repo](https://github.com/alphacep/vosk-api)) | Yes, through a fixed phrase list ([Android API](https://github.com/alphacep/vosk-api/blob/master/android/lib/src/main/java/org/vosk/Recognizer.java)) | It is a full recogniser. Small models are about 50 MB and use about 300 MB of memory ([models](https://alphacephei.com/vosk/models)) | Too heavy just for a wake word |
| **Porcupine** | Commercial only. A Picovoice maintainer confirmed free keys were disabled on 30 June 2026, the SDK will not run without a valid key, and no non-commercial tier is planned ([issue 1574](https://github.com/Picovoice/porcupine/issues/1574)) | Yes | Mature | **Ruled out** |

Notes:

- openWakeWord targets under 5% missed activations and under 0.5 false activations per hour, and says its models are English only ([README](https://github.com/dscripka/openWakeWord)).
- I found no published accuracy for sherpa-onnx keyword spotting with Indian accents. **[Unverified]**
- Choose a phrase of three or more syllables that is rare in daily talk. Avoid "Swati" or a family name. **[Judgement]**

**Battery.** I found no trustworthy phone measurement for either open engine. **[Unverified]** The nearest figure is a device maker reporting openWakeWord at 3 to 5% of one core on an RK3566 board, not a phone ([Jinn](https://get.jinn.today/blog/jinn-wake-word-system)). A phone also pays to keep the CPU and microphone path awake. Measure it overnight: one night with the service on, one with it off.

A third-party app should not plan on the low-power hotword chip that Google Assistant uses. AOSP marks `CAPTURE_AUDIO_HOTWORD` "not for use by third-party applications" and describes `MANAGE_HOTWORD_DETECTION` as intended for OEMs and system apps ([AOSP manifest](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/res/AndroidManifest.xml)).

### 1.2 Android rules for the microphone service

| Situation | What happens | Source |
|---|---|---|
| Declaring the service | Needs type `microphone`, `FOREGROUND_SERVICE_MICROPHONE`, and granted `RECORD_AUDIO` | [service types](https://developer.android.com/develop/background-work/services/fgs/service-types) |
| Starting while the app is visible | Allowed | [start rules](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start) |
| Starting from the background (target Android 14+) | `SecurityException`, because microphone access is "while in use" only | same |
| Starting from `BOOT_COMPLETED` | Not allowed for `microphone` since Android 14 | [Android 15 changes](https://developer.android.com/about/versions/15/behavior-changes-15) |
| Exemptions | Tapping a notification or widget; being the app that provides the `VoiceInteractionService` (default assistant) | [start rules](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start) |
| Turning off battery optimisation | Lifts the general background-start limit, but is not listed as an exemption for microphone access | same |
| Screen off | The service type exists to continue capture from the background. A service started while visible should keep the microphone. Screen-off reliability on the user's phone is **[Unverified]** | [service types](https://developer.android.com/develop/background-work/services/fgs/service-types) |
| Speaking replies on Android 17 | Background playback needs a foreground service. If the app targets API 37, that service must also have while-in-use capability. Otherwise audio is **silenced with no error** | [background audio](https://developer.android.com/about/versions/17/changes/bg-audio) |

Practical consequences:

- Start the service from a visible screen, once after each reboot. A boot receiver can post a "Tap to start listening" notification.
- Phone makers may still kill the service. Don't Kill My App lists Xiaomi, OnePlus, Samsung, Oppo, Vivo and realme among the affected brands ([list](https://dontkillmyapp.com/)). Set the app's battery mode to unrestricted.
- Expect the system microphone indicator to stay on while listening. **[Unverified for this phone]**

### 1.3 Alternatives to a wake word

| Trigger | Hands-free? | Battery | Complexity | Notes |
|---|---|---|---|---|
| On-screen button or notification action | No | None while idle | Lowest | Build first. It is also the recovery path when the wake word fails |
| Headset or Bluetooth button | Nearly | None while idle | Medium | Media keys reach an app through [`MediaSession`](https://developer.android.com/reference/android/media/session/MediaSession). Android also has [`ACTION_VOICE_COMMAND`](https://developer.android.com/reference/android/content/Intent#ACTION_VOICE_COMMAND). Music apps compete for the button, and headset behaviour varies **[Unverified]** |
| Default assistant, long-press | No, one press | None while idle | Medium to high | Needs a [`VoiceInteractionService`](https://developer.android.com/reference/android/service/voice/VoiceInteractionService), which the system keeps running. It also lifts the microphone start restriction. It replaces Gemini or Google Assistant as the default |
| Wake phrase | Yes | Continuous | Medium | The only fully hands-free option here |

**Decision:** button first, then the wake phrase in the same prototype. Add the default assistant role as the first upgrade, because it fixes the reboot problem and adds long-press.

---

## 2. Speech to text for Hinglish and Indian names

The recommended prototype has no separate transcription step. This section matters for the fallback and for the upgrade path.

### 2.1 Options

Monthly cost assumes 50 commands a day, 30 days, 8 s of audio each: 200 minutes a month. **[Estimate from the listed prices]**

| Option | Hinglish | Contact-name biasing | Price | Cost per month |
|---|---|---|---|---|
| **ElevenLabs Scribe v3 Live** | Multilingual mode for switches within a sentence ([docs](https://elevenlabs.io/docs/overview/capabilities/speech-to-text)) | Keyterm library up to 10,000 terms (same) | $0.22 an hour ([pricing](https://elevenlabs.io/pricing/api)) | about $0.73, before any keyterm surcharge |
| **Deepgram Nova-3 Multilingual** | `language=multi`, with language hints ([docs](https://developers.deepgram.com/docs/multilingual-code-switching)); Hindi listed ([models](https://developers.deepgram.com/docs/models-languages-overview)) | Up to 100 keyterms ([docs](https://developers.deepgram.com/docs/keyterm)) | $0.0058 + $0.0013 a minute; $200 free credit ([pricing](https://deepgram.com/pricing)) | about $1.42 |
| **Gemini Transcribe Live 1** | 88 languages with code-switching, including `hi-IN` and `en-IN` ([model](https://aistudio.google.com/docs/models/gemini-transcribe-live-1)) | Up to 1,000 terms (same); Google says up to 100 usually works best ([guide](https://aistudio.google.com/docs/live-api/capabilities)) | about $0.0064 a minute | about $1.28 |
| **Sarvam Saaras v4** | Dedicated `codemix` and `translit` (Roman script) modes ([API](https://docs.sarvam.ai/api-reference/speech-to-text/transcribe)) | Up to 50 keyterms (same) | ₹0.49 a minute, ₹100 free ([pricing](https://www.sarvam.ai/api-pricing)) | about ₹98 plus GST |
| **OpenAI gpt-transcribe / gpt-live-transcribe** | Accepts several expected languages ([guide](https://developers.openai.com/api/docs/guides/transcription)) | `keywords` and `prompt` (same) | $0.0045 / $0.017 a minute ([pricing](https://developers.openai.com/api/docs/pricing)) | about $0.90 / $3.40 |
| **Google Cloud Chirp 3** | `hi-IN` supported ([languages](https://docs.cloud.google.com/speech-to-text/docs/speech-to-text-supported-languages)). The docs say it transcribes "in the most prevalent language", a weak promise for mixed speech | Phrase hints, generally available ([Chirp 3](https://docs.cloud.google.com/speech-to-text/docs/models/chirp-3)) | $0.016 a minute, standard V2 rate ([pricing](https://cloud.google.com/speech-to-text/pricing)) | about $3.20 |
| **Android SpeechRecognizer** | Android 14+ language switching, which may have no effect on some recognisers ([reference](https://developer.android.com/reference/android/speech/RecognizerIntent)) | `EXTRA_BIASING_STRINGS`, API 33+ (same) | No per-use fee | $0 |
| **ML Kit speech recognition** (beta) | `hi-IN` is beta. `en-IN` is not in the published list. One locale is set per client ([docs](https://developers.google.com/ml-kit/genai/speech-recognition/android)) | None found in the docs | Free, on device | $0 |
| **Whisper Hinglish fine-tunes in sherpa-onnx** | Trained for Hinglish, Roman output. Published word error rates are roughly 30 to 65%, for a model of about 150 MB or 1 GB ([model card](https://huggingface.co/NiranjanYadavIN/indicconformer-sherpa-onnx)) | None. sherpa-onnx hotwords work only with transducer models ([docs](https://k2-fsa.github.io/sherpa/onnx/hotwords/index.html)) | Free, on device | $0 |
| **whisper.cpp** (MIT, [repo](https://github.com/ggml-org/whisper.cpp)) | Stock Whisper did badly on Hinglish, see 2.2 | Prompt text only **[Unverified for names]** | Free, on device | $0 |
| **Vosk small models** | 20.9 to 24.7% error for Hindi and 49% for Indian English on the project's own tests ([models](https://alphacephei.com/vosk/models)) | Fixed phrase list | Free, on device | $0 |

### 2.2 Accuracy evidence is thin and contradictory

**Specific Labs, June 2026**, natural Hinglish family conversation ([benchmark](https://realswe.withspecific.com/benchmarks/speech-to-text)):

| Model | Word error rate |
|---|---|
| ElevenLabs Scribe v2 | 8.1% |
| Deepgram Nova-3 | 19.3% |
| Gemini 3.5 Flash | 35.0% |
| Sarvam Saarika v2.5 | 63.6% |
| Whisper large-v3 | 75.7% |
| gpt-4o-transcribe | 91.3% |

Do not read this as a verdict on today's options:

- It tests **older models**. Scribe v3, Saaras v4, gpt-transcribe, Gemini Transcribe 1 and Gemini 4 Live are not in it.
- It is one kind of recording, with overlapping talk. Short commands to a phone are easier.
- Models that write English words in Devanagari are penalised for script, not only for hearing.
- A different site ranks Sarvam first at 9.2% ([AutoInterviewAI](https://www.autointerviewai.com/blog/best-stt-models-indian-accents-hinglish-2026)). I found no reproducible method behind it, so I give it little weight.

**Android on-device recogniser.** One developer tested it with a real Hindi speaker mixing in English. "Dizzy" became डीसी until he set `LANGUAGE_SWITCH_HIGH_PRECISION` with `hi-IN` and `en-IN`, which was slower. The recogniser was missing on a OnePlus 9R with Android 12 ([HackerNoon, Oct 2026](https://hackernoon.com/testing-androids-on-device-speech-recognition-with-hindi-english-code-switching)). This is one person's test.

Google also says `SpeechRecognizer` is not intended for continuous recognition ([reference](https://developer.android.com/reference/android/speech/SpeechRecognizer)). Use it only after a trigger, never as the wake listener.

### 2.3 Handling names: match locally, whatever the recogniser

Biasing is a hint, not a guarantee. Sarvam and OpenAI both say so in their docs. So:

1. The tool takes the name **as heard**: `call_contact(spoken_name, script)`.
2. Kotlin matches it against contacts on the phone: exact, then nickname, then transliterated and phonetic match. "Swati", "Swathi" and "स्वाति" should meet at the same key.
3. One clear match proceeds. Two or more matches produce a question: "Swati Sharma or Swati office?"
4. Send at most the 50 to 100 most-used names as hints. This improves recognition and keeps the full address book on the phone.

**SDK limit found in source:** Gemini's own API accepts `custom_vocabulary`, but the Kotlin SDK's `AudioTranscriptionConfig` has no field for it ([source](https://github.com/firebase/firebase-android-sdk/blob/main/ai-logic/firebase-ai/src/main/kotlin/com/google/firebase/ai/type/AudioTranscriptionConfig.kt)). In the prototype, put the frequent names in the system instruction. How much that helps is **[Unverified]**.

---

## 3. The brain

### 3.1 Three architectures

| | Realtime speech-to-speech | STT -> LLM -> TTS | On device |
|---|---|---|---|
| Moving parts | One session | Three services, plus end-of-speech detection | Model download, device support, plus speech parts |
| Latency | Best | Good when each step streams | Good on flagships |
| Hinglish and names | Unknown for this use | You can choose the best recogniser and see its transcript | Weakest |
| Debugging | Harder: no single text input to replay | Easy: replay text | Easy |
| Follow-up questions | Natural | You build it | You build it |
| Offline | No | No, if any step is cloud | Yes |
| Audio leaves phone | Yes, after the wake phrase | Yes, if STT is cloud | No |

### 3.2 Models

**Gemini Live (recommended)**

- `gemini-live-1` is Google's newest stable Live model: 70+ languages, function calling, $3 per 1M audio input tokens (about $0.005 a minute) and $12 per 1M audio output tokens (about $0.018 a minute) ([model page](https://aistudio.google.com/docs/models/gemini-live-1)).
- Firebase's Live API page lists `gemini-4-live` and `gemini-3.8-live` for the Gemini Developer API, **not** `gemini-live-1` ([Firebase](https://firebase.google.com/docs/ai-logic/live-api)). So use `gemini-4-live`. It has the same list prices ([pricing](https://aistudio.google.com/docs/pricing)).
- Android's own guide shows this exact pattern, with tool calls passed to `startAudioConversation(::functionCallHandler)` ([guide](https://developer.android.com/ai/gemini/live)).
- The Firebase integration is a **preview** and may break compatibility.
- Do not use `gemini-live-duplex-1`: it is tuned for English and "not intended for always-on applications" ([overview](https://aistudio.google.com/docs/live-api)).

**OpenAI Realtime**

- `gpt-realtime-2.1-mini`: $10 / $20 per 1M audio tokens in / out. `gpt-realtime-2.1`: $32 / $64. `gpt-live-1.2`: $0.05 a minute plus backend model charges ([pricing](https://developers.openai.com/api/docs/pricing)).
- A credible second choice. I found no equally direct official Kotlin path, and measured time to first audio was slower (section 3.4).

**Small cloud LLM for the pipeline**

- `gemini-3.5-flash-lite`: $0.30 in / $2.50 out per 1M tokens, with function calling. It also accepts audio input directly, so one request can go from an audio clip to a tool call ([model page](https://aistudio.google.com/docs/models/gemini-3.5-flash-lite)).
- `gpt-6-luna`: $0.10 in / $0.50 out ([pricing](https://developers.openai.com/api/docs/pricing)).

**On device**

- **Gemini Nano through ML Kit.** Function calling is experimental and needs Gemini Nano 4 ([docs](https://developers.google.com/ml-kit/genai/prompt/android/function-calling)). The higher-level agent API is a preview that needs the AICore Developer Preview ([docs](https://developers.google.com/ml-kit/genai/agent/android)). Supported phones are mostly flagships such as the Pixel 10, Galaxy S25 and OnePlus 13 ([device list](https://developers.google.com/ml-kit/genai)).
  **Blocker:** calls from a foreground service while the UI is in the background "may be blocked", and there is a per-app battery quota (same page).
- **Gemma 4 E2B through LiteRT-LM.** 2.58 GB. On a Galaxy S26 Ultra GPU: 0.3 s to first token and 52 tokens a second ([benchmarks](https://developers.google.com/edge/litert-lm/overview)). Expect a mid-range phone to be slower.
- **FunctionGemma 270M.** 289 MB and 154 tokens a second on a Galaxy S25 Ultra CPU (same). Google positions it for people "ready to fine-tune", not zero-shot use ([overview](https://gemma.ai/models/functiongemma/)). It is a good later fit for a fixed tool list, once there are logged examples to train on. Hinglish ability is **[Unverified]**.

### 3.3 Monthly cost at 50 commands a day

**[Estimate]** Inputs: 1,500 commands a month. Each uses 1,500 text tokens of instructions and tools, 8 s of audio in and 5 s of speech out. Each command takes two model turns (tool call, then spoken result), and I assume input is billed again on the second turn. That assumption is conservative, and I did not confirm Live billing at that level.

| Stack | Per command | Per month | Main driver |
|---|---|---|---|
| **Gemini 4 Live** | about $0.0053 | **about $8** | Resent instructions $0.0023, speech out $0.0015, audio in $0.0013 |
| gpt-realtime-2.1-mini | about $0.0055 | about $8 | Similar split |
| gpt-realtime-2.1 | about $0.025 | about $37 | Text and audio rates |
| gpt-live-1.2, 20 s session | about $0.017 plus backend | $25 or more | Per-minute billing |
| Scribe v3 Live + Flash-Lite + Android TTS | about $0.0011 | about $2 | Split between STT and LLM |
| Flash-Lite with direct audio + Android TTS | about $0.0007 | about $1 | One model turn; fixed reply text |
| Fully on device | $0 | $0 | Battery and storage instead |

- Confirmation turns and longer chats push Gemini Live towards $12. A shorter prompt pushes it towards $5.
- **Never leave a Live session open while idle.** Google bills streamed silence as audio input ([session guide](https://aistudio.google.com/docs/live-api/session-management)).
- The paid tier usually needs a minimum prepayment of $5 or local equivalent, and new accounts in India are billed in INR ([billing](https://aistudio.google.com/docs/billing)).

OpenAI audio is counted at 1 token per 100 ms in and 1 per 50 ms out ([cost guide](https://developers.openai.com/api/docs/guides/voice-latency-cost)).

### 3.4 Latency evidence

| Measurement | Value | Quality of evidence |
|---|---|---|
| Gemini 4 Live (high), time to first audio | 0.39 s | Artificial Analysis data in a Google chart, read by a third party ([AgentsPulse](https://agentspulse.github.io/tutorials/gemini-4-live-benchmarks/)). It may be a spoken acknowledgement, so the **tool call can arrive later** |
| Gemini 3.8 Live | 1.18 s | same |
| GPT-Realtime-2.1 (high) | 1.21 s | same |
| Gemini 3.5 Flash-Lite, first token | 0.87 s | Only two runs ([llm-benchmarks](https://llm-benchmarks.com/models/google/googlegemini35flashlite)). Another site reports 4.5 s including thinking ([TrustTheBench](https://trustthebench.com/models/gemini-3-5-flash-lite)). Keep thinking at its lowest level |

None of these were measured from India over mobile data. **[Unverified]**

### 3.5 Offline behaviour

The recommended stack does not work offline, except for the wake phrase. The app should detect this and say so with the on-device Android voice: "No internet, I can't do that." A small offline command set (call, play, pause) is an upgrade.

### 3.6 Privacy

- **Use the paid tier.** On unpaid Gemini services, Google uses submitted content to improve products, human reviewers may read it, and the terms say not to submit sensitive, confidential or personal information ([terms](https://ai.google.dev/gemini-api/terms)). Messages to family are exactly that. The paid tier's content is not used to improve products ([pricing](https://aistudio.google.com/docs/pricing)).
- The free tier is also too small for the newer model: `gemini-live-1` allows 20 requests a day ([limits](https://aistudio.google.com/docs/rate-limits)). `gemini-4-live` shows no daily figure there.
- Audio before the wake phrase stays on the phone. Audio after it goes to Google.
- Send only the names needed. Never send phone numbers: the model returns a name, and Kotlin finds the number.

### 3.7 API key handling

| Option | Fit |
|---|---|
| **Firebase AI Logic** (recommended) | The app calls Gemini with no backend of your own ([Android guide](https://developer.android.com/ai/gemini/live)). The Gemini key does not go in the APK. App Check protects access, and a sideloaded personal build can use the **debug provider** with a registered token. Keep that build and token private ([App Check](https://firebase.google.com/docs/ai-logic/app-check)) |
| Key typed into the app, held with Android Keystore encryption | Acceptable for one person's phone when a provider has no Firebase route. Never commit it, and set a spending cap **[Judgement]** |
| Ephemeral tokens | Google's preferred method for direct client connections, but they need a small backend to issue them ([docs](https://aistudio.google.com/docs/live-api/ephemeral-tokens)). Worth it only if others use the app |

### 3.8 Safety rules belong in Kotlin, not in the prompt

Google warns that tool-calling models may pick the wrong tool or arguments ([ML Kit agent caution](https://developers.google.com/ml-kit/genai/agent/android)). So the dispatcher should enforce these: **[Judgement]**

- Only listed tools run. Unknown tools and invalid arguments are rejected.
- Calls: go ahead on one clear match, with a two-second spoken "Calling Swati" and a cancel option.
- Messages: read back the recipient and text, and wait for "yes" or "haan". Do not let the model declare the confirmation itself.
- Log each heard phrase, tool call and result on the phone. This becomes the test set, and later the fine-tuning set.

---

## 4. Speaking, echo and phone calls

### 4.1 Voices

| Option | Hindi / Indian English | Where | Cost |
|---|---|---|---|
| **Gemini Live built-in voice** | Hindi among 70+ languages ([capabilities](https://aistudio.google.com/docs/live-api/capabilities)). Indian-English accent quality **[Unverified]** | Cloud | Included in section 3.3 |
| **Android TextToSpeech** | Google lists both English (India) and Hindi for TalkBack speech ([support page](https://support.google.com/accessibility/android/answer/11101402?hl=hi-in)). Check the phone with [`isLanguageAvailable`](https://developer.android.com/reference/android/speech/tts/TextToSpeech) | Usually on device once the voice is downloaded | Free |
| **ML Kit TTS** (alpha) | `hi-IN` yes, `en-IN` no. Only Pixel 8 to 11, Galaxy S25/S26 and recent foldables ([docs](https://developers.google.com/ml-kit/genai/text-to-speech/android)). Google claims about 100 ms to first sound ([blog](https://developers.googleblog.com/en/on-device-speech-recognition-and-text-to-speech-in-google-ai-edge-gallery/)) | On device | Free |
| **Sarvam Bulbul v4 Flash** | 11 Indian languages including `hi-IN` and `en-IN`, 200+ voices ([docs](https://docs.sarvam.ai/api/api-guides-tutorials/text-to-speech/overview)) | Cloud | ₹2 per 1,000 characters ([pricing](https://www.sarvam.ai/api-pricing)). At 60 characters a reply, about ₹180 a month **[Estimate]** |
| **Gemini 3.8 Flash-Lite TTS** | Hindi quality not checked **[Unverified]** | Cloud | $0.0015 per 10 s, doubling to $0.003 on 1 January 2027 ([pricing](https://aistudio.google.com/docs/pricing)) |

Use Android TextToSpeech for errors and offline messages even in the prototype. It works when the cloud does not.

### 4.2 Echo and interrupting the agent

- `VOICE_COMMUNICATION` is the Android microphone source tuned for calls. It uses echo cancellation if the phone provides it ([reference](https://developer.android.com/reference/android/media/MediaRecorder.AudioSource)). Check [`AcousticEchoCanceler.isAvailable()`](https://developer.android.com/reference/android/media/audiofx/AcousticEchoCanceler).
- The Firebase SDK already uses that source and turns the canceller on when present ([AudioHelper source](https://github.com/firebase/firebase-android-sdk/blob/main/ai-logic/firebase-ai/src/main/kotlin/com/google/firebase/ai/type/AudioHelper.kt)).
- By default the SDK **pauses the microphone while the agent speaks**. Interruptions are off, and the SDK warns that the feature depends on the device ([LiveSession source](https://github.com/firebase/firebase-android-sdk/blob/main/ai-logic/firebase-ai/src/main/kotlin/com/google/firebase/ai/type/LiveSession.kt)).

**Decision:** leave interruptions off in the first version and keep replies under about five words. Add barge-in later, first with a headset, where echo is small.

While a film or music plays on the speaker, the wake phrase will be harder to hear. The canceller is designed around voice-call echo, so do not count on it here. **[Unverified]** The notification button covers this case.

### 4.3 Sharing the microphone

From Android's [audio input sharing rules](https://developer.android.com/media/platform/sharing-audio-input):

| Event | Effect on this app |
|---|---|
| **Phone call, or a call that sets communication mode** | The call always gets the microphone. An ordinary app is not granted capture and should expect silence, usually with no exception |
| Another ordinary app records | Only one of the two gets audio. The app with visible UI normally wins |
| This app records with `VOICE_COMMUNICATION` | It counts as privacy-sensitive, so other ordinary apps get silence |

What to build:

- Register an `AudioRecordingCallback` and check `isClientSilenced()`.
- When the audio mode becomes `MODE_IN_CALL` or `MODE_IN_COMMUNICATION`, stop wake listening and close any Live session. Resume when the mode returns to normal.
- After `call_contact` succeeds, close the session **before** the call connects.
- "Hang up" by voice during a call will not work in this design. An accessibility service is allowed to capture during calls, but that is a much larger permission. Leave it out.

---

## 5. The recommended stack in detail

### 5.1 Components

| Part | Choice |
|---|---|
| Trigger | Button and notification action; then sherpa-onnx keyword spotting |
| Host | One `microphone` foreground service, started from a visible screen |
| Ears, brain, voice | `gemini-4-live` through Firebase AI Logic, paid tier, lowest thinking level |
| Tools | `call_contact`, `send_message(channel, spoken_name, text)`, `play_media(title)`, `cancel` |
| Names | Local phonetic and transliteration matcher |
| Errors and offline | Android TextToSpeech |
| Test input | A text box that feeds the same dispatcher, so tools can be tested without speech |

Two details that will otherwise cause bugs:

- **Release the wake-word microphone before starting the Live session.** The SDK opens its own recorder. Resume wake listening only after the session closes.
- **Beep only when the session is ready.** The SDK starts recording after connecting, so words spoken straight after the wake phrase can be lost. "Hey X ... beep ... call Swati" is reliable. Saying it in one breath needs audio buffering, which is an upgrade.

### 5.2 Latency budget, from end of speech to action

**[Estimate]** Only the model figures have a source (section 3.4).

| Step | Expected | Basis |
|---|---|---|
| Detecting that speech ended | 0.5 to 0.8 s | Judgement. Silence duration is configurable ([VAD settings](https://firebase.google.com/docs/ai-logic/live-api/configuration)) |
| Model issues the tool call | 0.4 to 1.2 s | Published time to first audio, used as a stand-in |
| Network from India | 0.1 to 0.3 s | Assumption |
| Contact match and launch | about 0.1 s | Assumption |
| **Total** | **about 1.2 to 2.4 s** | Under the 3 s target |

- This excludes connecting the session, which happens before the beep.
- It also excludes spoken confirmations. A confirmed message takes one more exchange, by design.
- A second model turn for contact lookup would threaten the target. That is why the tool takes the spoken name and matching happens inside it.

### 5.3 Test before committing

Record 40 real commands from the user: about 10 English, 10 Hindi and 20 Hinglish, using 15 real contact names, some in a noisy room. Score three things: right tool, right contact, and time from end of speech to tool call.

Suggested pass marks **[Judgement]**: 95% right tool, 90% right contact after local matching, and 90% of commands under 3 s. **No message or call may go to the wrong person.**

If contact accuracy fails, change to the fallback pipeline:

> ElevenLabs Scribe v3 Live (contacts as keyterms) -> Gemini 3.5 Flash-Lite with tools -> Android TextToSpeech

Run the same 40 recordings through Sarvam Saaras v4 as well. It is made for this language mix, and the only poor result I found was for an older model.

The fallback should cost about $2 a month and give a visible transcript. It has more parts, and its latency is about 1.7 to 2.7 s **[Estimate]**: 0.5 to 0.8 s to detect the end of speech, about 0.2 to 0.4 s for the final transcript, 0.9 to 1.3 s for the model, and 0.1 to 0.2 s to act.

### 5.4 Upgrade path

1. **Default assistant role.** Adds long-press and lifts the restriction on starting the microphone from the background.
2. **Better wake phrase.** Tune the threshold on logged false triggers. Train an openWakeWord model if needed. Buffer audio so the user need not wait for the beep.
3. **Local fast path.** Handle obvious commands ("pause", "call Swati") without the cloud. This also covers offline use.
4. **Barge-in.** Headset first, then speaker, where the phone's echo cancellation proves good enough.
5. **`gemini-live-1`.** Move when the Firebase SDK supports it.
6. **On-device brain.** Fine-tune FunctionGemma on the logged commands, or use Gemini Nano 4 if the phone supports it and the background limit is lifted.

---

## 6. Main risks

| Risk | Likelihood | Mitigation |
|---|---|---|
| Hinglish or names misheard | Unknown, and the most important | The 40-command test; local matching; confirm messages; fallback pipeline ready |
| Wrong person called or messaged | Low to medium | Rules enforced in Kotlin, never in the prompt |
| Phone maker kills the listening service | High on some brands | Unrestricted battery mode; persistent notification; button fallback |
| Battery drain | Unknown | Overnight measurement; option to listen only when charging or at set hours |
| Listening stops after reboot | Certain without the assistant role | "Tap to start" notification; later the assistant role |
| Firebase Live preview changes | Medium | Pin the SDK version; keep the dispatcher independent of the model |
| Silent replies on Android 17 | Medium | Start the service from a visible screen; test with `adb shell cmd audio set-enable-hardening throw` |
| Sideloading rules tighten | Low for one's own phone | Developer verification expands globally in 2027. Free limited-distribution accounts cover up to 50 devices, and an advanced flow remains for power users ([Google](https://developer.android.com/developer-verification)) |

## 7. What I could not establish

- The user's phone model and Android version. These decide on-device options, battery behaviour and echo quality.
- Any independent Hinglish or Indian-name test of Gemini 4 Live, Gemini Live 1, Scribe v3 or Saaras v4.
- Battery use of sherpa-onnx or openWakeWord on a phone.
- Latency from India on mobile data for any of these services.
- Exactly how Live bills earlier context on the second turn. My cost figure assumes full re-billing.
- How Android lets the agent launch calls, WhatsApp and video from the background. That belongs to the action-layer research and is not covered here.
