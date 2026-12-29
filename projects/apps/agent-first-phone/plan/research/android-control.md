# Controlling an Android phone from a sideloaded, hands-free voice agent

Research date: 27 Dec 2026. Desk research only. **Nothing here was run on a phone.**

**Evidence labels**

- **[Doc]** stated by official documentation.
- **[AOSP]** read in Android source, branch `android17-release`. OEM builds and other versions can differ.
- **[Community]** Stack Overflow, GitHub issues or third-party docs.
- **[Inference]** my conclusion from the sources. Test it.
- **[Unverified]** no adequate source found.

---

## 1. Verdict

1. **Build a normal sideloaded app with an AccessibilityService, a NotificationListenerService and a foreground microphone service.** Install it with `adb install`.
2. **Use direct APIs first.** Cellular calls and SMS need no UI driving. Neither do WhatsApp *replies* to a live notification, or media play/pause.
3. **A new WhatsApp message has no silent route.** WhatsApp's link only pre-fills the text; something must press Send. An AccessibilityService can press it, but WhatsApp's terms name "auto-messaging" as impermissible.
4. **Best dark screen without extra privileges:** an opaque black `TYPE_ACCESSIBILITY_OVERLAY` over an **awake, unlocked** phone. Android's docs and source both say apps beneath it stay visible to the service. On OLED this looks off; on LCD it will glow.
5. **Best truly dark screen:** the scrcpy method, run through Shizuku. It powers the panel off while Android still thinks the display is on. It needs setup again after every reboot and behaves differently per device.
6. **Do not turn the screen off normally or lock the phone** for UI tasks. Android then puts activities to sleep.
7. **AppFunctions and Computer Control are the right long-term design, but closed to this app today.** Gemini already does WhatsApp calls and messages, so compare the prototype against it.

---

## 2. Action table

"Screen off" means normal display-off sleep, **not** the overlay or panel-off tricks. "Tap" means a tap by the human at run time, after setup.

| Action | Method | Works screen-off? | Works locked? | Needs a tap? | Confidence |
|---|---|---|---|---|---|
| Cellular call | `TelecomManager.placeCall` + `CALL_PHONE` | Yes (inference) | Yes after first unlock (inference) | No | High on API, medium on locked state |
| Cellular call | `ACTION_CALL` activity | Uncertain; BAL rules apply | Uncertain | No | Medium; prefer `placeCall` |
| Call on speaker | `EXTRA_START_CALL_WITH_SPEAKERPHONE` | Yes (inference) | Yes (inference) | No | High on API, medium on OEMs |
| Change audio route mid-call | `InCallService` as default dialer | Yes (inference) | Yes (inference) | No | High on API |
| End call | `TelecomManager.endCall` (deprecated) + `ANSWER_PHONE_CALLS` | Yes (inference) | Yes (inference) | No | Medium-high |
| End call, fallback | `GLOBAL_ACTION_KEYCODE_HEADSETHOOK` | Unverified | Unverified | No | Medium |
| Emergency call | `ACTION_DIAL` only, unless default dialer | No, needs UI | Use the system emergency UI | **Yes** | High |
| Send SMS | `SmsManager.sendTextMessage` | Yes (inference) | Yes after first unlock (inference) | No, but some Xiaomi phones may prompt | High on API |
| WhatsApp, new message | `wa.me` link + accessibility click on Send | **No** | **No** | No with accessibility; **yes** without | Medium-high; breaks on UI changes |
| WhatsApp, reply | Notification `RemoteInput` via listener | Likely | Likely | No | Medium-high; needs a live notification |
| WhatsApp voice call | Contacts data row, `voip.call` MIME type | Do not rely on it | Do not rely on it | Usually no; possible prompt | Medium; undocumented |
| Open a YouTube video | `VIEW` intent with exact URL | No | No | Usually no | Medium |
| Play a named film on Netflix/Prime | Exact title link + accessibility | No | No | Often a profile or Play tap; can be automated | Low-medium |
| Play/pause/seek active media | `MediaController` via listener access | Yes, if the player keeps running | Yes, if the player keeps running | No | High on API |
| Drive any other app's UI | Accessibility nodes + black overlay | **No**; awake dark overlay **yes** | **No** | No | High for ordinary views |
| Drive UI, panel powered off | Shizuku/shell display power-off | Panel off **yes**; asleep no | No | No | Medium; device-specific |
| Call another app's AppFunction | `AppFunctionManager` | n/a | n/a | n/a | **Blocked** for an ordinary app |

---

## 3. Calls

**Placing a call**

- `placeCall` is equivalent to `ACTION_CALL`, always goes through Telecom, and needs `CALL_PHONE`. The official example sets the speaker extra. [Doc] https://developer.android.com/reference/android/telecom/TelecomManager#placeCall(android.net.Uri,%20android.os.Bundle)
- `CALL_PHONE` allows a call without the user confirming in the dialer. [Doc] https://developer.android.com/reference/android/Manifest.permission#CALL_PHONE
- **You do not need to be the default dialer for ordinary calls.** Telecom checks `CALL_PHONE` in this path. [AOSP] https://android.googlesource.com/platform/packages/services/Telecomm/+/refs/heads/android17-release/src/com/android/server/telecom/TelecomServiceImpl.java
- `placeCall` is a service call, not an activity launch by our app, so it should avoid background-launch limits. [Inference]

**Speaker**

- Start on speaker with `EXTRA_START_CALL_WITH_SPEAKERPHONE`. [Doc] https://developer.android.com/reference/android/telecom/TelecomManager#EXTRA_START_CALL_WITH_SPEAKERPHONE
- To switch route later, `InCallService` has `requestCallEndpointChange` (API 34+); `setAudioRoute` is deprecated. The normal route to owning the in-call UI is `ROLE_DIALER`. [Doc] https://developer.android.com/reference/android/telecom/InCallService
- Taking the dialer role means supplying a real in-call UI. Skip it for the prototype.

**Ending a call**

- `endCall()` has been deprecated since API 29 and cannot end emergency calls. [Doc] https://developer.android.com/reference/android/telecom/TelecomManager#endCall()
- Android 17 source still implements it, checking `ANSWER_PHONE_CALLS`. [AOSP] Same `TelecomServiceImpl.java` link as above.
- Accessibility fallback: `GLOBAL_ACTION_KEYCODE_HEADSETHOOK` (API 31+) hangs up an ongoing call. [Doc] https://developer.android.com/reference/android/accessibilityservice/AccessibilityService#GLOBAL_ACTION_KEYCODE_HEADSETHOOK

**Hearing "hang up" during a call**

- Ordinary apps cannot rely on the mic during a call. An AccessibilityService can receive audio during a call **if its UI is on top**. [Doc] https://developer.android.com/media/platform/sharing-audio-input#voice_call_ordinary_app
- The black accessibility overlay might count as that top UI. [Inference; test early]

**Dual SIM**

- Find accounts with `getCallCapablePhoneAccounts()` (`READ_PHONE_STATE`), then pass `EXTRA_PHONE_ACCOUNT_HANDLE`. [Doc] https://developer.android.com/reference/android/telecom/TelecomManager#getCallCapablePhoneAccounts()
- Store a SIM preference. If none is set, Android may show a SIM picker. [Inference]

**Emergency numbers**

- `ACTION_CALL` cannot call emergency numbers; `ACTION_DIAL` can open them for the user. [Doc] https://developer.android.com/reference/android/content/Intent#ACTION_CALL
- `placeCall` allows them only for the user-selected default dialer or the system dialer. [Doc] https://developer.android.com/reference/android/telecom/TelecomManager#placeCall(android.net.Uri,%20android.os.Bundle)
- **Do not promise emergency calling.** Remove the overlay, open the dialer, and say so aloud.

### Launching other apps from the background

- Android 10+ restricts it. **A foreground service alone is not on the exemption list.** Holding `SYSTEM_ALERT_WINDOW` is; so is being bound by a service that is allowed to start background activities. [Doc] https://developer.android.com/guide/components/activities/background-starts
- The system binds accessibility services with `BIND_ALLOW_BACKGROUND_ACTIVITY_STARTS`. [AOSP] https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/accessibility/java/com/android/server/accessibility/AccessibilityServiceConnection.java
- So launch apps **from the AccessibilityService**. Also hold `SYSTEM_ALERT_WINDOW` as a backup. [Inference]
- Pending intents need explicit opt-in: sender when targeting API 34+, creator when targeting API 35+. A block may only appear in Logcat. [Doc] Same background-starts link.

### Keeping the voice service alive

- A `microphone` foreground service cannot normally start from the background or from `BOOT_COMPLETED`. [Doc] https://developer.android.com/develop/background-work/services/fgs/service-types#microphone
- The app providing the `VoiceInteractionService` is exempt. [Doc] https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start#wiu-restrictions-exemptions
- Android 17 silently blocks background audio without a visible activity or suitable foreground service. This can mute spoken replies. For apps targeting API 37, the service must also have while-in-use capability. [Doc] https://developer.android.com/about/versions/17/changes/bg-audio

---

## 4. SMS, installation and sideloading rules

**Sending**

- `sendTextMessage` needs `SEND_SMS`. If you are not the default SMS app, the system still saves the sent message. [Doc] https://developer.android.com/reference/android/telephony/SmsManager#sendTextMessage(java.lang.String,%20java.lang.String,%20java.lang.String,%20android.app.PendingIntent,%20android.app.PendingIntent)
- Pick the SIM with `createForSubscriptionId`; the docs say it never triggers a disambiguation dialog. [Doc] https://developer.android.com/reference/android/telephony/SmsManager#createForSubscriptionId(int)
- Use `divideMessage` and `sendMultipartTextMessage` for long text, and check the sent `PendingIntent` before saying "sent".
- AOSP's default limit is 30 messages per minute before user permission. [AOSP] https://android.googlesource.com/platform/frameworks/opt/telephony/+/refs/heads/android17-release/src/java/com/android/internal/telephony/SmsUsageMonitor.java
- Some Xiaomi phones reportedly confirm every SMS. [Community] https://docs.sms-gate.app/faq/errors/

**Permission grant**

- `SEND_SMS` is *hard restricted*: the installer must allowlist it. [Doc] https://developer.android.com/reference/android/Manifest.permission#SEND_SMS
- On Android 15+, sideloaded apps report a greyed-out SMS toggle. Reported fixes are **App info > More > Allow restricted settings**, or `adb shell pm grant <package> android.permission.SEND_SMS`. [Community] https://docs.sms-gate.app/faq/errors/

**Restricted settings**

- Some sensitive settings stay locked on installed apps until the user chooses "Allow restricted settings". [Doc] https://support.google.com/android/answer/12623953
- Since Android 13 this covers accessibility and notification access for sideloaded apps; Android 15 strengthened it using a trusted-installer allowlist. [Press] https://www.androidauthority.com/android-15-enhanced-confirmation-mode-3436697/
- Whether an `adb` install avoids the prompt on this phone is **[Unverified]**. Expect one manual approval.

**India: Play Protect**

- Google announced a pilot in India that blocks apps installed from browsers, messaging apps or file managers when they declare `RECEIVE_SMS`, `READ_SMS`, notification-listener or accessibility access. [Doc] https://blog.google/intl/en-in/products/launching-enhanced-fraud-protection-pilot-in-india/
- Current guidance still describes the block, "in select markets". [Doc] https://developers.google.com/android/play-protect/warning-dev-guidance
- **This app needs two of those. Do not send the APK over WhatsApp or Drive; use `adb install`.** ADB is not among the named sources, but Play Protect could still flag it. [Inference]
- Do not request `READ_SMS` or `RECEIVE_SMS` in version 1.

**Developer verification**

| Point | Status |
|---|---|
| Started 30 Sep 2026 | Brazil, Indonesia, Singapore, Thailand, for listed app stores. **India is not in the first group.** https://developer.android.com/developer-verification/guides |
| Global | Planned for 2027, all apps on certified devices. Same link. |
| **ADB** | **Exempt.** Works without registration, and the 24-hour wait does not apply. https://developer.android.com/developer-verification/guides/faq |
| On-phone install of an unregistered app | One-time "advanced flow": developer mode, restart, one-day wait, confirm. Same FAQ. |
| Hobby account | Free, no ID, up to 50 devices. https://developer.android.com/developer-verification/guides |

**Other blockers**

- Android 16's Advanced Protection Mode blocks sideloading. [Doc] https://developer.android.com/privacy-and-security/advanced-protection-mode
- On Android 17 that mode also limits accessibility access to verified accessibility tools. [Press, quoting Google] https://thehackernews.com/2026/10/android-17-advanced-protection-locks.html **Keep it off.**
- Samsung Auto Blocker stops unknown apps and USB commands, and is on by default from One UI 6.1.1. Turn it off during setup. [Doc] https://www.samsung.com/us/support/answer/ANS10003636/

---

## 5. WhatsApp (personal account)

### New messages

- The official link `https://wa.me/<number>?text=<encoded text>` opens a chat with the text **pre-filled**. It does not say the message is sent. [Doc] https://faq.whatsapp.com/5913398998672934
- `whatsapp://send?phone=...&text=...` has no current official Android documentation that I found. **[Unverified]** Prefer `wa.me` with `setPackage("com.whatsapp")`.
- `ACTION_SEND` with a `jid` extra appears in community answers. It is undocumented, and I found no evidence it sends silently. [Community] https://stackoverflow.com/questions/49654674/send-message-via-whatsapp-programmatically
- **Conclusion: Send must be pressed**, by the user or by accessibility.

### Pressing Send by accessibility

Developers report finding the Send button and calling `performAction(ACTION_CLICK)`. [Community] https://stackoverflow.com/questions/77570492/how-to-using-the-accessibility-api-of-android-for-click-whats-apps-send-button

Safe sequence:

1. Resolve one exact contact and number. Ask if there is any doubt.
2. Read back the recipient and message; wait for "yes".
3. Open the `wa.me` link from the AccessibilityService.
4. Check package, chat title and draft text.
5. Click Send. Match on view ID, then description, never fixed coordinates.
6. Confirm the draft cleared and the new bubble appeared before saying "sent". Never retry blindly.

WhatsApp could mark views `accessibilityDataSensitive`, which hides them from services not declared as accessibility tools. On Android 16+ this also blocks injected gestures. [Doc] https://developer.android.com/privacy-and-security/risks/tapjacking Whether WhatsApp does so today is **[Unverified]**.

### Replies through notifications (best WhatsApp route)

- A listener can find a notification action with `RemoteInput`, add text with `addResultsToIntent`, and send its `PendingIntent`. API: https://developer.android.com/reference/android/app/RemoteInput
- Developers report this works with WhatsApp. [Community] https://stackoverflow.com/questions/46788600/automatic-reply-for-whatsapp-messages-approach
- No UI is needed. The limit is that it **only replies to a chat with a live, replyable notification**.
- Android 15+ redacts one-time codes from untrusted listeners, which is fine here. [Doc] https://developer.android.com/about/versions/15/behavior-changes-all#otp-redaction

### Voice calls

- Query `ContactsContract.Data` for MIME type `vnd.android.cursor.item/vnd.com.whatsapp.voip.call`, then send `ACTION_VIEW` with that data row, that type and package `com.whatsapp`. [Community] https://stackoverflow.com/questions/38655458/android-make-a-whatsapp-call-via-app-link-intent
- The contact must be saved and synced by WhatsApp. It needs `READ_CONTACTS`. Several examples also use `CALL_PHONE`; whether that is needed today is **[Unverified]**.
- WhatsApp does not document this. Feature-detect it and fall back to accessibility.

### Terms and ban risk

- The Terms list "bulk messaging, auto-messaging, auto-dialing, and the like" as impermissible. [Doc] https://www.whatsapp.com/legal/terms-of-service
- WhatsApp says its products are not for bulk or automated messaging, and that it bans accounts using machine-learning classifiers. [Doc] https://faq.whatsapp.com/5957850900902049/
- One user-dictated, user-confirmed message looks far less like the targeted abuse, but **there is no published exemption**. The risk is probably low, not zero. [Inference]
- Keep it to one recipient per command, no bulk sends, no unattended replies, no modified client, and test on a spare number.

### WhatsApp Business Platform: not suitable

- A number already on WhatsApp cannot be registered unless it is deleted from WhatsApp first. Messages would come from a business number, not his personal account. [Doc] https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/phone-numbers
- Free-form messages are allowed only within 24 hours of the other person's last message or call; otherwise use approved templates. Recipients must opt in. [Doc] https://developers.facebook.com/documentation/business-messaging/whatsapp/messages/send-messages
- Terms prohibit AI providers from using it where a general-purpose assistant is the main function, with some country exceptions. [Doc] https://www.facebook.com/legal/Meta-Terms-for-WhatsApp-Business-Platform (section 4.7)

---

## 6. Video

A video needs the panel. "Play the movie" should use the dark screen for *finding* it, then remove the overlay for playback.

- **`MEDIA_PLAY_FROM_SEARCH`:** Android documents it for searching and playing **music**. Only apps that declare it respond. [Doc] https://developer.android.com/guide/components/intents-common#PlaySearch Support in current YouTube, Netflix or Prime is **[Unverified]**; call `resolveActivity` per app.
- **YouTube:** a `VIEW` intent with an exact watch URL starts the video. [Community] https://stackoverflow.com/questions/20534353/start-youtube-video-with-adb Search for the title first, then open the chosen ID.
- **Netflix:** a third-party library lists `nflx://www.netflix.com/watch/{id}` and the matching web URL. [Community] https://github.com/DeeplinkX/DeeplinkX/blob/master/doc/apps/netflix.md You still need the title ID, and may meet a profile picker.
- **Prime Video:** no official public Android playback link found. **[Unverified]** Open the app and use accessibility search.
- **After playback starts:** an enabled notification listener can call `MediaSessionManager.getActiveSessions`. [Doc] https://developer.android.com/reference/android/media/session/MediaSessionManager#getActiveSessions(android.content.ComponentName) Then use play, pause and seek. `playFromSearch` exists, but each app chooses whether to honour it. [Doc] https://developer.android.com/reference/android/media/session/MediaController.TransportControls#playFromSearch(java.lang.String,%20android.os.Bundle)
- Protected video may be black or refused in screenshots; secure windows return `ERROR_TAKE_SCREENSHOT_SECURE_WINDOW`. [Doc] https://developer.android.com/reference/android/accessibilityservice/AccessibilityService#ERROR_TAKE_SCREENSHOT_SECURE_WINDOW

---

## 7. Dark screen

### Comparison

| Method | Can other apps be driven? | How dark? | Verdict |
|---|---|---|---|
| Window `screenBrightness = 0` | Yes | Lowest backlight, not off | Add to the overlay |
| `Settings.System` brightness minimum | Yes | Dim only; documented minimum is 1, not 0 | Optional extra |
| `TYPE_APPLICATION_OVERLAY`, black | **Unsafe for accessibility** | Black content; status bar stays above | Avoid |
| **`TYPE_ACCESSIBILITY_OVERLAY`, black** | **Yes** | OLED looks off; LCD glows | **Default choice** |
| Proximity wake lock | Not reliable for this | Panel off only while the sensor is covered | Pocket/call extra only |
| Real screen off or lock | **No** | Fully dark | Direct-API tasks only |
| Own virtual display | Not for ordinary third-party apps | Main panel separate | Not for version 1 |
| **Panel power-off via shell/Shizuku** | **Likely yes** | Fully dark, OLED and LCD | **Advanced option** |

### Why the accessibility overlay works

- The docs say that with a full-screen touchable accessibility overlay, windows below remain introspectable. [Doc] https://developer.android.com/reference/android/view/WindowManager.LayoutParams#TYPE_ACCESSIBILITY_OVERLAY
- When Android works out which windows are covered, it **explicitly skips** `TYPE_ACCESSIBILITY_OVERLAY`. Other covering windows can remove those beneath from the list, though a focused window is always kept. [AOSP] https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/accessibility/java/com/android/server/accessibility/AccessibilityWindowManager.java
- It sits above the status bar, notification shade and navigation bar; an application overlay sits below the status bar. [AOSP] https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/policy/WindowManagerPolicy.java

**`performAction` versus gestures**

- `performAction` acts on a node, not a screen position, so overlay touch rules should not affect it. [Inference]
- `dispatchGesture` behaves like a real touch. [Doc] https://developer.android.com/reference/android/accessibilityservice/AccessibilityService#dispatchGesture(android.accessibilityservice.GestureDescription,%20android.accessibilityservice.AccessibilityService.GestureResultCallback,%20android.os.Handler) A touchable overlay would catch it. [Inference]
- Android 12+ blocks touches passing through untrusted overlays. **Accessibility windows are trusted; `TYPE_APPLICATION_OVERLAY` is not.** [Doc] https://developer.android.com/about/versions/12/behavior-changes-all#untrusted-touch-events

**Recommended settings**

- Size to the full physical display, including cutout and bars. Fill with pure `#000000`.
- `FLAG_NOT_FOCUSABLE`, so the app beneath keeps focus.
- Touchable by default, to swallow accidental touches. Switch briefly to `FLAG_NOT_TOUCHABLE` only when a gesture is needed.
- `FLAG_KEEP_SCREEN_ON` during a task, so the phone does not sleep.
- `screenBrightness = 0f`, meaning the lowest value while the window is in front. [Doc] https://developer.android.com/reference/android/view/WindowManager.LayoutParams#BRIGHTNESS_OVERRIDE_OFF Whether every OEM honours this from an overlay is **[Unverified]**.
- Always provide an escape: a long press removes the overlay, and it self-removes on error or timeout.

**Screenshots under the overlay**

- `takeScreenshot(display)` would probably capture the black overlay. [Inference] Use `takeScreenshotOfWindow` (API 34+) on the target window. [Doc] https://developer.android.com/reference/android/accessibilityservice/AccessibilityService#takeScreenshotOfWindow(int,%20java.util.concurrent.Executor,%20android.accessibilityservice.AccessibilityService.TakeScreenshotCallback)
- Prefer the node tree over screenshots: it is structured and keeps private images off the network.

**OLED versus LCD:** black OLED pixels switch off, while an LCD backlight stays on. [Secondary source] https://rivenews.com/tech/dark-mode-save-battery-only-oled-screens/ Check the phone's display type first.

### Panel off with Shizuku or shell

- scrcpy turns the panel off while continuing to mirror and control the phone. From Android 15 the manual commands are `cmd display power-off 0` and `cmd display power-on 0`. [Project doc] https://github.com/Genymobile/scrcpy/blob/master/doc/device.md#turn-screen-off
- Older versions call hidden `SurfaceControl`/`DisplayControl` methods, with a special case for Honor. [Source] https://github.com/Genymobile/scrcpy/blob/master/server/src/main/java/com/genymobile/scrcpy/device/Device.java
- Android's method sets the display device's state directly and requires the signature-level `MANAGE_DISPLAYS` permission, so a normal app cannot call it. [AOSP] https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/display/DisplayManagerService.java The shell package requests that permission. [AOSP] https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/packages/Shell/AndroidManifest.xml
- This path does not itself put the phone to sleep, so activities should keep running. [Inference, supported by scrcpy's behaviour]
- Shizuku can run code as the shell user. On non-rooted phones it must be restarted after each boot; Android 11+ can do so on the phone through wireless debugging. [Project doc] https://github.com/RikkaApps/Shizuku-API

**Risks**

- The scrcpy maintainer says the result is device-specific. https://github.com/Genymobile/scrcpy/issues/4205
- The physical power button resets it. https://github.com/Genymobile/scrcpy/issues/5907
- Android 16 black-frame problems are reported on some Pixels after sleep. [Community] https://github.com/Genymobile/scrcpy/issues/6491
- It needs developer options and debugging, which some banking apps may object to. [Inference]
- Keep a watchdog that restores the panel, and keep the overlay behind it so a sudden wake still looks black.

### Real screen off

- When the display turns off, Android adds a "display off" sleep token. [AOSP] https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/wm/DisplayPolicy.java With no awake display it moves activities to sleep. [AOSP] https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- So a launched activity will not reliably become visible and usable. Do not design UI automation around it. [Inference]
- A `PARTIAL_WAKE_LOCK` keeps the CPU running with the screen off. It does not keep app UI active. [Doc for CPU] https://developer.android.com/reference/android/os/PowerManager#PARTIAL_WAKE_LOCK

### Proximity lock

It turns the panel off only while something is near the sensor, and the screen returns afterwards. [Doc] https://developer.android.com/reference/android/os/PowerManager#PROXIMITY_SCREEN_OFF_WAKE_LOCK Useless for a phone lying face up.

### Virtual displays

- An ordinary app can create one, but Android refuses to launch non-embeddable activities on an untrusted display, and embedding other apps needs further permission. [AOSP] https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/wm/ActivityTaskSupervisor.java
- scrcpy can start apps on a new virtual display with shell privileges. [Project doc] https://github.com/Genymobile/scrcpy/blob/master/doc/virtual-display.md
- This is the best *later* experiment: apps run off-screen while the main panel stays free. It means maintaining hidden-API code, and WhatsApp's behaviour there is **[Unverified]**.

### Tasks that need no screen

Cellular calls, SMS, contact lookup, WhatsApp notification replies, media transport controls, reading notifications aloud, and web answers from your own backend. Alarms, timers and calendar entries should also qualify where a provider or service API exists.

### Recommendation

1. **No UI at all** whenever a direct API exists.
2. **Primary:** black accessibility overlay on an awake, unlocked phone.
3. **Upgrade:** panel off through Shizuku, only after it passes tests on his exact phone. For an LCD phone this is the only convincing dark option.
4. **Fallback:** remove the overlay, show the app, and speak the next step.

---

## 8. Locked phone

| Capability | Expected result |
|---|---|
| Listening through an already-running mic service | Works in principle; battery-saving by the OEM may kill it |
| Cellular call, SMS | Should work after the first unlock following a reboot [Inference] |
| Notification reply, media controls | Should work after first unlock [Inference; test] |
| WhatsApp new message, YouTube/Netflix navigation, general UI | **Do not support.** Ask the user to unlock |
| Bypassing PIN, fingerprint or face | **Not possible through these APIs** |

- `requestDismissKeyguard` removes a non-secure or currently trusted lock screen. Otherwise the user must enter credentials. [Doc] https://developer.android.com/reference/android/app/KeyguardManager#requestDismissKeyguard(android.app.Activity,%20android.app.KeyguardManager.KeyguardDismissCallback)
- Our own activity can appear over the lock screen with `setShowWhenLocked`; this does not unlock other apps. [Doc] https://developer.android.com/reference/android/app/Activity#setShowWhenLocked(boolean)
- An assistant can support launch from the lock screen through `onLaunchVoiceAssistFromKeyguard`. [Doc] https://developer.android.com/reference/android/service/voice/VoiceInteractionService#onLaunchVoiceAssistFromKeyguard()

**Prototype policy:** a "session" begins when the user unlocks. The overlay keeps the phone awake and dark, then locks after an idle limit. During a session, **anyone nearby holds an unlocked phone**, so keep sessions short and confirm sends and calls.

---

## 9. Official agent routes

### AppFunctions

- **Status:** experimental preview, Android 16+. Apps expose functions as local, MCP-like tools. [Doc] https://developer.android.com/ai/appfunctions
- **Who can call:** an app can call its own functions. Calling another app's functions needs `EXECUTE_APP_FUNCTIONS`, which the docs say goes only to authorised system assistants. [Doc] Same link, FAQ section.
- **Subtlety:** Android 17 source labels the permission `normal`, but also requires the caller to be on a **device allowlist** and subject to user approval. Declaring it is not enough. [AOSP] https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/res/AndroidManifest.xml
- **Shell route:** `adb shell cmd app_function execute-app-function` is documented for testing. [Doc] https://developer.android.com/ai/appfunctions/add-appfunctions Shizuku might reach it, but that is **[Unverified]** and only helps where apps expose functions.
- **Design lesson:** model your own tools like AppFunctions, so you can swap the backend later.

### Android Computer Control and Gemini

- Computer Control runs target apps on a background virtual display, exactly the "no apps" idea. It is for **OEM-preloaded assistants** with the privileged `ACCESS_COMPUTER_CONTROL` permission. [Doc] https://developer.android.com/ai/computer-control
- Gemini screen automation is available in India for selected apps, on Pixel 10/11, Galaxy S26, Z Flip 8/Fold 8, Tab S12 and Motorola Signature 27 models. [Doc] https://support.google.com/gemini/answer/16940971?hl=en-IN
- Gemini on Android can already **call and message on WhatsApp by voice**. [Doc] https://support.google.com/gemini/answer/15574928 I found no public API for our app to use that connection.
- In July 2026 the EU ordered Google to open such features, including App Functions and screen automation, to third-party assistants, by 1 August 2027 at the latest for most measures. [Doc] https://digital-markets-act.ec.europa.eu/businesses-portal/interoperability/alphabet-specification-proceedings-interoperability-ai-services_en This is EU law; do not assume it will apply in India.

### Default assistant role

**Gains**

- The system keeps the selected `VoiceInteractionService` running. [Doc] https://developer.android.com/reference/android/service/voice/VoiceInteractionService
- It is exempt from the background mic-service restriction (section 3).
- `startAssistantActivity` launches with background-start permission granted. [AOSP] https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/services/core/java/com/android/server/wm/ActivityTaskManagerService.java
- Lock-screen entry is supported (section 8), and usually the assistant gesture or button. [Inference]

**Does not give**

- Power to tap in other apps, to unlock the phone, or to use AppFunctions or Computer Control. [Inference]
- Guaranteed low-power custom wake words. The audio docs describe the privileged assistant as **pre-installed**. [Doc] https://developer.android.com/media/platform/sharing-audio-input

**Verdict:** worth adding in version 2. The cost is that it replaces Gemini as the default assistant.

---

## 10. Suggested build order

1. Voice loop, contacts, `placeCall` with speaker, `SmsManager`. No overlay.
2. Notification listener: read and reply to WhatsApp, media controls.
3. AccessibilityService with black overlay; WhatsApp new message with checks.
4. WhatsApp call row, YouTube exact link, one streaming app.
5. Assistant role.
6. Shizuku panel-off, then virtual display, as experiments.

### Decide these with real tests on his phone

- [ ] Android version, OEM, and OLED or LCD
- [ ] `adb install`, then grant SMS, accessibility and notification access
- [ ] `placeCall` and SMS with the screen off, then locked, then after reboot
- [ ] Node tree and `performAction` in WhatsApp under the opaque overlay
- [ ] Black coverage over status bar, navigation bar, cutout and keyboard
- [ ] Mic input for "hang up" during a call with the overlay on top
- [ ] Spoken replies after 30 minutes in the background
- [ ] WhatsApp `voip.call` row, including any confirmation
- [ ] `cmd display power-off 0`: does UI keep running, and does the panel stay off?
- [ ] Bank and UPI apps still work with accessibility and developer options on

### Main blockers

1. No sanctioned way to send a new personal WhatsApp message silently.
2. UI automation needs an awake, unlocked phone.
3. AppFunctions and Computer Control are closed to third-party apps.
4. Sideload protections: one-time setup, much easier through ADB.
5. Accessibility scripts break when apps change, and Android keeps tightening that access.
6. LCD phones cannot look off without shell-level control.
