# @omicall_flutter_plugin

All notable changes to this project will be documented in this file.

## 3.4.3 [15/12/2026]

### Changed — Native SDK bump (no public API change, no bridge code change)
- OMI Android SDK: `2.9.7` → `2.9.10`
  - `2.9.10` — a late FCM push for a call already answered no longer rings or reopens the incoming-call screen; the incoming-call screen opened from the notification no longer shows an empty number or the previous caller when the INVITE arrives before the push; caller name, avatar, FCM token and the SIP `Authorization` response are masked in SDK logs.
  - `2.9.9` — call log upload no longer rejected by the server when the remote number is empty; a rejected upload is reported as failed.
  - `2.9.8` — Android 15+: incoming call UI now shows when the app is in background (notification always posted); no double ringtone (silent notification channel `<id>_silent`); no 38 s SIP stack start when the network blocks STUN; `android.hardware.telephony` is `required="false"`. `CALL_STATE_CHANGED` disconnected events of outgoing calls carry `rang`, `ms_to_final`, `sip_reason`, `q850_cause` to tell the kinds of 480 apart.
- iOS OmiKit: `1.12.3` → `1.12.6` (CocoaPods vendored framework and SPM `from: "1.12.6"`)
  - `1.12.6` — answered call with no audio: the SDK reopens the sound device ~4 s after connect if it is closed; login and device registration no longer wait 2–8 s per API request; SIP auth values, SRTP keys and tokens are masked in logs; Release builds print only warnings/errors to the console.
  - `1.12.5` — with phone masking on, incoming calls use the masked number as the CallKit handle, so iPhone Recents no longer reveals the real number. Calling back from Recents dials the masked number: let users call back from the app's history.
  - `1.12.4` — clearer push log entries (`[PUSH-NO-INVITE]` with cause, `[PUSH-REJECTED]` with reason).

## 3.4.2 [17/11/2026]

### Changed — Android SDK `2.9.5` → `2.9.7` (no public API change)
- `2.9.7` — incoming call no longer lost when it reaches a stopping SIP stack ("ghost" ringing screen that cannot be answered); the stack unregisters before stopping so the PBX pushes the next call to the new registration. Calls removed while the stack stops now end with `CALL_STATE_CHANGED` disconnected (487 if not answered), so the ringing screen closes.
- `2.9.6` — native crash when the TCP connection to the PBX fails; crash registering threads while the stack stops; ANRs when answering, on slow DNS and when the service stops; `ForegroundServiceDidNotStartInTimeException`; thread leak each time the app goes to background.

### Added
- `setPhoneNumberMask({enabled, mode})` / `getPhoneNumberMask()`: mask phone numbers on the SDK's native call UI (Android notification and call screen, iOS CallKit). `OmiPhoneMaskMode` follows the role API `hide_phone_type` values (`ExtensionOmiPhoneMaskMode.fromApiValue`). Uses `setCanShowPhoneNumber` + `setPhoneMaskMode` (Android) and `setIsPartialPhoneNumber` + `setPhoneMaskPolicy` (iOS). iOS OmiKit 1.12.3 still renders `hide_middle_keep_last` with the first 3 digits (web and Android keep 4).
- `isSkipDevices` on `register()` and `initCallWithUserPassword()`: `false` (default) = OMI employee flow, the SDK registers the device; `true` = custom flow for your own users (drivers, collaborators…), the SDK skips the device registration and your backend calls the OMI add-device API (`deviceId` from `getDeviceId()`, `appId` from `getAppId()`, FCM token on Android, `getVoipToken()` on iOS). Uses `OmiClient.register(..., isSkipDevices)` (Android) and `initWithUsername:password:realm:proxy:isSkipDevices:` (iOS). Username/password login only.

## 3.4.1 [04/11/2026]

### Changed — Native SDK bump (no public API change, no bridge code change)
- OMI Android SDK: `2.9.1` → `2.9.5`
  - `2.9.5` — turning the loudspeaker off with a wired headset plugged in now routes audio back to the headset.
  - `2.9.4` — GNU build-id on `libpjsua2.so` / `libopenh264.so`: native crashes symbolicate on Crashlytics.
  - `2.9.3` — loudspeaker / earpiece on incoming calls through ConnectionService is now requested from Telecom (it had no effect before); `getSpeakerStatus()` / `getCurrentAudio()` report the route Telecom really applied, and `onAudioChanged` fires when Telecom changes it.
  - `2.9.2` — one REGISTER per account creation (was 3); a call returned by the PBX after a blind transfer is no longer missed.
- iOS OmiKit: `1.12.1` → `1.12.3`
  - `1.12.3` — no audio after a Wi-Fi ↔ cellular switch during an incoming call; log upload for VoIP pushes that never got an INVITE; new optional `setLogWhitelist` / `OMICall.pushPayload` (not exposed by the plugin yet).
  - `1.12.2` — consult transfer: final transfer status when the PBX ends the transfer with BYE; consult no longer refused (404) on incoming calls answered from a push; cancelling a ringing consult no longer drops the customer call.

### Changed — iOS packaging
- CocoaPods: OmiKit is now bundled in the plugin (`ios/Frameworks/OmiKit.xcframework`) instead of the `OmiKit` pod, because CocoaPods Trunk becomes read-only on 2026-12-02 and new OmiKit versions are published only on GitHub. Apps keep running `pod install`; remove any explicit `pod 'OmiKit'` line from your Podfile. Update the bundled copy with `scripts/update-omikit.sh <version>`.
- Swift Package Manager: OmiKit from 1.12.3 (`upToNextMinor`). Verified with Flutter 3.47.1 / Xcode 26.6: new app, app with a full OmiKit AppDelegate, and an app moved from CocoaPods (plugin 3.3.6) to SPM.
- README: step-by-step "Install with Swift Package Manager" (enable SPM, no extra OmiKit, Objective-C import, moving from CocoaPods) and an SPM troubleshooting table.
- Repo: `ios/Frameworks/` is git-ignored (fetched by `scripts/update-omikit.sh`); `ios/.pubignore` keeps it in the published package, and `publish.sh` vendors the OmiKit version pinned in the podspec before publishing.

## 3.4.0 [16/10/2026]

### Changed — Native SDK bump
- **[MAJOR]** OMI Android SDK: `2.7.4` → `2.9.1`
  - `2.9.1` — consult (attended) transfer; `onTransferStatus`, `onCallHoldChanged`; a failed `forwardCallTo` no longer reports a fake "call ended".
  - `2.9.0` — OMISIP 2.18 base; call kept on Wi-Fi ↔ 4G switch (408 on re-INVITE); Picture-in-Picture API; fix hung call after NACK deadlock; held customer can no longer hear the agent; RTCP-mux; outgoing video cap 1.5 Mbps.
  - `2.8.x` — video OMI ↔ Zalo (NACK/PLI, packet recovery, adaptive bitrate, fast first frame); fix incoming-call screen not shown; extra re-INVITE; notification / foreground-service fixes.
- **[MAJOR]** iOS OmiKit: `1.11.23` → `1.12.1`
  - `1.12.1` — Opus always offers 48 kHz and the packet time no longer changes mid-call (fixes distorted, delayed audio after a re-INVITE that offered Opus 24 kHz). No API change.
  - `1.12.0` — consult (attended) transfer, same API as Android 2.9.1; CallKit hold toggle fix; account no longer unregistered while another call is live.
  - `1.11.24`–`1.11.34` — Opus mono; missed-call callback for calls cancelled while ringing; TURN relay overhaul; custom SIP proxy honored; video PiP, connection overlay, network-switch recovery, camera fixes; no audio when answering from the lock screen.

### Added — Swift Package Manager (iOS)
- `ios/omicall_flutter_plugin/Package.swift`: the plugin installs through SPM as well as CocoaPods (OmiKit from `github.com/VIHATTeam/OmiKit`, `upToNextMinor` 1.12.1). Sources are shared with CocoaPods through symlinks to `ios/Classes`.
- Objective-C apps on SPM import the plugin with `@import omicall_flutter_plugin;` (the CocoaPods-only `omicall_flutter_plugin-Swift.h` does not exist there) — see README iOS setup; the example's `AppDelegate.m` uses a conditional import that works with both.

### Added — `register` / `registerWithApiKey` (standardized init)
- `register({userName, password, realm, fcmToken, host = "", isVideo = true, projectId = ""})`
- `registerWithApiKey({fullName, userUuid, apiKey, phone, fcmToken, isVideo = true, projectId = ""})`
- Both return `OmiRegisterResult` (`statusCode`, `message`, `isSuccess`) instead of a raw JSON string; same codes on both platforms (200 / 400 / 500 / 600).
- `initCallWithUserPassword` and `initCallWithApiKey` are **deprecated** (still work, same behaviour).

### Added — device info (same as the React Native SDK)
- `getDeviceId`, `getAppId`, `getFcmToken`, `getVoipToken`, `getProjectId`, `getSipInfo`, `getOmiDevices` → `List<OmiDeviceInfo>`, `isCurrentDeviceRegistered`, `needsReLogin`, and the helper `findSipNumberByDeviceId`. Network calls run off the main thread on both platforms.

### Added — call functions
- Consult transfer: `startConsultCall(extension, {extraHeaders})` → `OmiConsultStartStatus`, `completeConsultTransfer({extraHeaders})`, `cancelConsult()`, `isConsulting()`, `isConsultOriginalEnded()`, `getActiveCalls()` → `List<OmiCallSummary>`.
- `rejectCall()` (486 Busy Here) and `dropCall()` (603, stops ringing on every device) — same as the React Native SDK.
- Listeners: `setConsultStateListener` (`CONSULT_STATE_CHANGED`), `setTransferStatusListener` (`TRANSFER_STATUS`), `setCallHoldChangedListener` (`CALL_HOLD_CHANGED`), with typed events `OmiConsultStateEvent`, `OmiTransferStatusEvent`, `OmiCallHoldEvent`.

### Behaviour changes
- `host` in username/password login: optional on Android (empty = SDK default, was `MISSING_PARAMS`); honored on iOS (was always `vh.omicrm.com:5222`).
- Android: `transferCall` failure no longer closes the call — it arrives as `TRANSFER_STATUS` (500, final).
- iOS: `endCall()` when only the consult call is left now ends it (same as Android).

### Changed — video calls, aligned with the OMICall store apps
- **iOS:** rendering moved from `OMIVideoViewManager` to `OMIVideoCallManager` (as OMI-APP-IOS-FEATURES). The widgets host two persistent containers (a rebuilt widget re-parents them, no second `setup()` mid-call); the SDK handles rendering, background/foreground, re-INVITE recovery, PiP and the remote-connection overlay. Setup runs once when both widgets have a size (not waiting for CONFIRMED); `setup()` / `cleanup()` run on main, outside the SDK call-state callback; `cleanup()` only at call end. `REMOTE_VIDEO_READY` is sent once per call, also when video arrived before setup (answered from the lock screen) (both platforms). `refresh()` does not resend it, so apps that call `refresh()` from `setVideoListener` do not loop. Fixes main-thread freezes from the synchronous `createViewForVideo*` calls (0.5 s to 9 s per the SDK header).
- **Android:** as Android-Client — feeds attach as soon as the surface exists and again when the call connects; pictures are fitted 9:16 (was 1280x720 landscape → squashed portrait video); the remote ratio follows `onVideoSize` (square decoder sizes ignored); one `Surface` per `SurfaceTexture`; no per-frame logging; `REMOTE_VIDEO_READY` is now sent on Android too; loudspeaker forced for video calls when the SDK skipped it and no headset/Bluetooth is connected.
- New: `setVideoPictureInPictureEnabled`, `setPictureInPictureListener` (Android + iOS), `setRemoteConnectionOverlayTexts`, `setRemoteConnectionListener` (iOS), `OmicallsdkPlugin.onUserLeaveHint` / `onPictureInPictureModeChanged` (Android host Activity).
- `registerVideoEvent` / `removeVideoEvent` are no longer needed (kept as no-ops); `refresh()` is optional.

### Performance & reliability (bridge)
- Every action now replies: Android actions without a native implementation (`registerVideoEvent`, `removeVideoEvent`, `getCameraStatus`, `getHistoryCallLog`…) and iOS ones (`changeTransport`, bad arguments) used to leave the Dart `Future` pending forever.
- Events go to Flutter inline when already on the main thread (Android `runOnMain`, iOS `sendEvent`) — no extra message-loop hop for call-state events.
- Android: coroutine scope uses `Dispatchers.Main.immediate` + `SupervisorJob`; `toggleHold` no longer hops through `Dispatchers.IO`; one shared `Gson` / `Handler`; the call-quality "loading" timer restarts instead of stacking a coroutine per report.
- iOS: `startCall` / `startCallWithUUID` reply on the main thread (OmiKit can complete on the background queue).
- iOS: `toggleHold` goes through CallKit (`toggleHoldForCall`) like mute — the lock-screen UI stays in sync and the SDK ignores it while consulting (the held customer can no longer be un-held by hand and overhear). `HOLD` now carries the confirmed state from `OMICallHoldChanged` instead of the value read right after the request.
- iOS: DTMF goes to the consult call while consulting; the normal single-call path is unchanged (no CallKit round-trip).
- Dart: event logging only in debug builds.

### Fixed
- Android: `endCall()` on a ringing incoming call replied `Unit`, which the method codec cannot encode.
- iOS: `startCallWithUUID` replied a JSON string to a `Future<int>` (TypeError); it now returns the status code.
- iOS: `endCall()` with no call sent status 5 (CONFIRMED) instead of 6 (DISCONNECTED).
- iOS: podspec deployment target 11.0 → 13.0 (OmiKit minimum).
- README: corrected against the code (Quick Start, Android credentials, iOS AppDelegate/Info.plist, startCall return codes per platform, event payloads, video, troubleshooting, migration).

### Not ported (platform-specific, needs app-side integration)
- `onVideoQuality`, `onCallReconnectionState`, `onMediaRecovery`, `onMissedCall` (busy second call) on Android.

---

## 3.3.6 [07/07/2026]

### Changed — Native SDK bump (no public API change, no bridge code change)
- **[MAJOR]** OMI Android SDK: `2.6.9` → `2.7.4`
  - `2.7.4` — bọc `new SipEndpoint()` trong try-catch → chặn crash SIGABRT khi khởi tạo PJSIP Endpoint trong `startStack` (endpoint stale chưa `libDestroy()` sạch).
  - `2.7.3` — diệt NPE khi hủy `CallSessionActivity` (thay 10 chỗ `account!!` bằng safe-call); mở rộng director callback `catch (Exception)` → `catch (Throwable)`; dừng spam re-INVITE / `getCallStreamStat` khi mất mạng giữa cuộc gọi (trước gây treo + reboot thiết bị).
  - `2.7.2` — media recovery trên CGNAT (NAT keep-alive 15s→10s, RTP watchdog phát hiện half-dead path); crash hardening `null upcall object`, `pj::Account::isValid()`, `pjsip_tsx_terminate` UAF; fix mất tiếng sau unhold và khi chuyển mạng WiFi↔4G.
- **[MAJOR]** iOS OmiKit: `1.11.9` → `1.11.23`
  - `1.11.23` — on-premise endpoint config (`setOnPremiseInfo…`) cho HTTP/SIP/STUN/TURN, backward compatible tuyệt đối.
  - `1.11.20`–`1.11.22` — CallKit display-name override (Zalo userId → tên người); fix `CXCallUpdate` bị từ chối khi tên chứa chữ/khoảng trắng.
  - `1.11.10`–`1.11.19` — device registration check APIs; fix video resolution change (QQ series); mute/unmute state desync; incoming SDP `sprop-maxcapturerate=24000` sau khi app suspend; nhiều crash fix (Crashlytics v3.4.x); multi-call handling.

### Bug Fix (iOS): toggleMute bypasses CallKit — lock screen / banner never updates

**Files:** `ios/Classes/CallProcess/CallMediaController.swift`, `ios/Classes/SwiftOmikitPlugin.swift`

**Root cause:** `CallMediaController.toggleMute()` called `call.toggleMute()` directly on the `OMICall` object, bypassing `omiLib.callManager.toggleMute(for:completion:)`. Audio-level mute worked (OMISIP conference bridge connected/disconnected correctly) but CallKit was never notified via `CXSetMutedCallAction` → lock screen mic icon and native call banner always showed mic active. `sendMuteStatus()` and `result()` were called immediately after, before OMISIP finished the operation — `call.muted` could be stale.

**Fix:**
- `CallMediaController.toggleMute()` now calls `omiLib.callManager.toggleMute(for:completion:)` — routes through `CXSetMutedCallAction` → CallKit updates native UI → `performSetMutedCallAction:` → OMISIP → `OMICallMediaStateChangedNotification`.
- `SwiftOmikitPlugin` `TOGGLE_MUTE` handler moves `sendMuteStatus()` and `result()` inside the completion block — `call.muted` is authoritative at that point.

---

## 3.3.5 [07/04/2026]

### Changed
- **[MAJOR]** Updated OMI Android SDK: `2.6.8` → `2.6.9`
  
### Fixed (iOS)
- `startCall` and `startCallWithUuid` now run `OmiClient.startCall` on a background thread (`DispatchQueue.global(qos: .userInitiated)`) — eliminates UI freeze when SIP connection is slow or network latency is high
- `callDealloc` observer now builds the disconnect payload on the notification thread instead of dispatching the entire handler to main thread — reduces unnecessary main thread pressure on call teardown

## 3.3.4 [07/04/2026]

### Refactored (iOS)
- **[ARCHITECTURE]** Split monolithic `CallManager.swift` (~650 LOC) into focused files:
  - `CallManager.swift` — singleton coordinator and shared state only
  - `CallSipInitializer.swift` — SIP registration logic (`initWithApiKey`, `initWithUserPassword`)
  - `CallEventHandler.swift` — OmiKit `NotificationCenter` observers → Flutter events
  - `CallMediaController.swift` — audio (speaker, mute, DTMF) and video (camera) controls

### Fixed (iOS)
- **[CRITICAL]** Fixed crash in `processUserActivity` when plugin is not yet initialized — added `guard let inst = instance else { return false }` before any access
- **[CRITICAL]** Fixed `completionHandler()` in `userNotificationCenter(_:didReceive:withCompletionHandler:)` not being called when `callerNumber`/`isVideo` keys were absent in `userInfo` — iOS requires `completionHandler()` to always be called
- **[CRITICAL]** Fixed `startCallWithUuid` hanging the Flutter `await` forever when phone lookup returns `nil` — now always calls `completion` with `INVALID_UUID` error payload
- Fixed `startCall` running SIP initiation on main thread — removed unnecessary `DispatchQueue.main.async` wrapper; `OmiClient.startCall` is already async
- Fixed `startCallWithUuid` using sync `OmiClient.getPhone(_:)` which performed HTTP on the calling thread — replaced with async `OmiClient.getPhone(_:completion:)`
- Fixed `registerVideoEvent` registering duplicate `OMICallVideoInfo` observers on repeated calls — now removes existing observer before re-adding
- Fixed multiple force-cast crashes in `SwiftOmikitPlugin.handle(_:result:)`:
  - `dataOmi["showMissedCall"] as! Bool` → `as? Bool ?? false`
  - `dataOmi["phoneNumber"] as! String` → `guard as? String else { result(false); break }`
  - `dataOmi["character"] as! String` → `guard as? String else { result(false); break }`
  - `dataOmi["usrUuid"] as! String` → `guard as? String else { result(false); break }`
  - `dataOmi["phone"] as! String` → `guard as? String else { result([:]) ; break }`
  - `dataOmi["portType"] as! String` → `guard as? String else { result(false); break }`
- Fixed `channel.invokeMethod` in missed call handler — changed to `channel?.invokeMethod` to avoid crash if channel is not yet set
- Fixed `processUserActivity` using `contacts?[0]` (crashes on empty array) — replaced with `contacts?.first`
- Fixed `processUserActivity` not returning `false` when instance is nil — previously fell through with uninitialized `instance` access

### Fixed (Example App)
- **[CRITICAL]** Fixed duplicate `DialScreen` stacking when making consecutive calls: guard `_dialScreenKey != null` could be `null` during the 400ms `endCall()` delay, allowing a second push before the first screen fully popped — replaced with `_isDialScreenActive` flag that resets only after `Navigator.pop()` resolves
- Fixed lag when navigating from home screen to calling screen: `startCall()` now runs in background after navigation instead of blocking UI while awaiting SIP stack response; `DialScreen` updates reactively via `callStateChangeEvent`
- Fixed `getCurrentUser()` and `getGuestUser()` fetched sequentially in `DialScreen.initController()` — now fetched in parallel via `Future.wait()`
- Fixed redundant `getGuestUser()` calls on every `callStateChangeEvent` in `DialScreen` stream listener — now only refreshed on `onSwitchboardAnswer` events

## 3.3.3 [07/04/2026]

### Changed
- **[MAJOR]** Updated OMI Android SDK: `2.6.4` → `2.6.8`
- **[MAJOR]** Updated OmiKit iOS: `1.10.34` → `1.11.9`

### Fixed (iOS)
- **[CRITICAL]** `initCallWithApiKey` / `initCallWithUserPassword` no longer block the main thread — SDK HTTP + SIP init now runs on a background thread, eliminating UI freeze during initialization
- **[CRITICAL]** Fixed crash potential in `registerNotificationCenter` caused by force-unwrapping `CallManager.instance!` inside a `[weak self]` closure — replaced with safe `self` reference
- Fixed race condition when user spams the init call button: concurrent HTTP + SIP init calls are now serialized via a dedicated serial queue with an `isInitializing` guard, preventing data corruption and PJSIP crashes
- Fixed `isInitializing` flag being permanently stuck `true` on SDK exception — now guaranteed to reset via `defer`
- Fixed wrong `direction` value in call info (`inbound`/`outbound`) — was incorrectly derived from `guestPhone.count < 10`, now correctly uses `call.isIncoming`
- Fixed thread-unsafe singleton: `shareInstance()` previously had a race condition when called concurrently from multiple threads — now uses Swift's guaranteed thread-safe static initializer
- Fixed duplicate `import AVFoundation` and unused `import SwiftUI` — removed both
- Removed unused `requestPermission()` dead code
- Removed unused `status` variable in `getCallInfo()`
- Removed redundant `nil` check and force unwrap in `startCallWithUuid()`


## 3.3.2 [05/03/2026]

### Changed
- **[MAJOR]** Updated OMI Android SDK: `2.3.22-v2` → `2.6.4`
- **[MAJOR]** Updated OmiKit iOS: `1.8.44` → `1.10.34`
- **[MAJOR]** Maven repository changed: `vn.vihat.omicall:omi-sdk` → `io.omicrm.vihat:omi-sdk`
- **[MAJOR]** Support Google 16 KB page size policy.
- Upgraded Kotlin: `1.6.10` → `1.9.24`
- Upgraded Android Gradle Plugin: `7.1.2` → `8.1.4`
- Upgraded compileSdk and targetSdk: `33` → `35` (Android 15 support)
- Upgraded Java compatibility: `1.8` → `11`
- Added support for Android 15-16 ConnectionService for incoming calls
- Removed deprecated `jcenter()` repository
- `OmiClient.getInstance(context)` → `OmiClient.getInstance(context, needRegister)`

### Added
- **Network error surfacing for `initCall*` methods**: Both `initCallWithUserPassword` and `initCallWithApiKey` now perform a network check before attempting SDK registration. Returns `NETWORK_UNAVAILABLE` if no connectivity.
- **Descriptive init result**: `initCallWithUserPassword` / `initCallWithApiKey` now return a JSON string `{"status": Int, "message": String}` instead of `Bool`, letting integrators know exactly why initialization failed.
- **`OmiStartCallStatus` enum** — added two new values:
  - `noNetwork` (Android: `status=408`, iOS: `status=11`) — no network when starting a call
  - `accountTurnOffNumberInternal` (iOS: `status=10`) — internal call disabled for this account
- **`startCall()` message mapping** — added `NO_NETWORK` and `ACCOUNT_TURN_OFF_NUMBER_INTERNAL` to both Android and iOS `messageCall()` helpers
- **Call Quality Monitoring**: `CallQualityTracker` and `CallQualityInfo` helper classes for parsing call quality data (MOS, LCN, jitter, latency, packet loss)
- **Android 14+ Permissions** (API 34+):
  - `FOREGROUND_SERVICE_MICROPHONE` - Required for audio calls
  - `FOREGROUND_SERVICE_PHONE_CALL` - Required for call functionality
- **Android 13+ Permissions** (API 33+):
  - `POST_NOTIFICATIONS` - Required for call notifications
- **Android 15-16 Support**:
  - `MANAGE_OWN_CALLS` - Required for ConnectionService
- `NotificationService` with `foregroundServiceType="microphone|phoneCall"`
- `FirebaseMessageReceiver` with `foregroundServiceType="remoteMessaging"`
- `<uses-feature android:name="android.hardware.telephony" android:required="false" />`

### Fixed
- **[CRITICAL]** Explicitly removed `FOREGROUND_SERVICE_CAMERA` permission (crashes on Android 14-15 devices without camera)
- **[CRITICAL]** Removed KAPT plugin and `kapt "com.github.bumptech.glide:compiler"` (caused OutOfMemoryError, KSP conflicts)
- Fixed type casting bug in call quality listener (`Map<String, dynamic>` → `Map<dynamic, dynamic>`) that caused crash on iOS
- Fixed DNS network issues (Android SDK 2.5.15-2.5.17)
- Fixed crash on Firebase message received (Android SDK 2.5.11)
- Fixed crash on `startForeground` (Android SDK 2.5.11)
- Fixed race condition when logout & login (Android SDK 2.5.9)
- Fixed ANR register timeout for MIUI on Xiaomi devices (Android SDK 2.5.7)
- Improved video call stability (Android SDK 2.5.11)
- Hardcoded GitHub token removed from example `build.gradle.kts` (now reads from `local.properties`)

### Breaking Changes
- **`initCallWithUserPassword` / `initCallWithApiKey` return type changed**: `Future<bool>` → `Future<dynamic>` (JSON string). Code checking `result == true/false` must be updated — see migration guide Step 9.
- **Maven repository changed**: `vn.vihat.omicall:omi-sdk` → `io.omicrm.vihat:omi-sdk`
- **Permission updates required**: Must add `FOREGROUND_SERVICE_MICROPHONE` + `FOREGROUND_SERVICE_PHONE_CALL` permissions
- **Camera permission must be removed**: `<uses-permission android:name="android.permission.FOREGROUND_SERVICE_CAMERA" tools:node="remove" />`
- **Service declaration updated**: `NotificationService` requires `android:foregroundServiceType="microphone|phoneCall"`
- **`OmiClient.getInstance()` signature changed**: Now requires `needRegister` parameter

### Dependencies
| Package | 3.2.4 | 3.3.2 |
|---------|-------|-------|
| Android OMI SDK | 2.3.22-v2 | 2.6.4 |
| iOS OmiKit | 1.8.44 | 1.10.34 |
| Kotlin | 1.6.10 | 1.9.24 |
| AGP | 7.1.2 | 8.1.4 |
| compileSdk / targetSdk | 33 | 35 |
| Java | 1.8 | 11 |
| OkHttp | 5.0.0-alpha.11 | 4.12.0 |
| Kotlin Coroutines | 1.7.2 | 1.8.1 |
| Firebase Messaging | 23.2.1 | 24.1.0 |
| Material Design | 1.9.0 | 1.12.0 |
| Retrofit | 2.9.0 | 2.11.0 |
| Gson | 2.10.1 | 2.11.0 |
| Glide | 4.15.1 | 4.16.0 |
| AppCompat | 1.6.1 | 1.7.0 |
| Lifecycle Process | 2.6.2 | 2.8.7 |
| Work Runtime | 2.8.1 | 2.9.0 |
| Hilt | 2.39.1 | 2.48 |


## 3.2.4 [24/07/2025]
- Update OMI core Android to version 2.3.22-v2
- Remove FOREGROUND_SERVICE_TYPE_DATA_SYNC at androidManifest

- Update OMI core iOS to version 1.8.44
- Improve quality call iOS 


## 3.2.3
- Update OMI core iOS to version 1.8.11
  

## 3.2.2
- Update OMI core iOS to version 1.8.9
- Update OMI core Android to version 2.3.22
- Fix Audio Call iOS
- Update codec

## 3.2.1
- Update readme 
- Add func transfer call 

## 3.2.0
- Pump OMI core IOS to version 1.8.5
- Pump OMI core Android to version 2.3.19
- Add func Hold call 

## 3.1.39, 3.1.40
- Change repo maven

## 3.1.38
- Pump OMI core IOS to version 1.7.25
- Fix missed omi_id off incoming call ios

## 3.1.37
- Pump OMI core Android version 2.2.83
- Remove permission in AndroidManifest

## 3.1.36
- Pump OMI core Android version 2.2.82
- Pump OMI core IOS to version 1.7.23
- Improve quality call
- Improve FCM call for android

## 3.1.35
- Pump OMI core IOS to version 1.7.18
- Fix callkit bug when forwarding multiple times back to self

## 3.1.34
- Pump OMI core Android version 2.2.34
- Fix bug crash android

## 3.1.33
- Pump OMI core Android version 2.2.24
- Fix bug crash android

## 3.1.32
- Pump OMI core Android version 2.2.24
- Fix bug crash android


## 3.1.31
- Pump OMI core Android version 2.2.23
- Fix bug crash android

## 3.1.30
- Pump OMI core Android version 2.2.22 
- Fix bug crash android

## 3.1.29
- Pump OMI core IOS version 1.6.57

## 3.1.28
- Pump OMI core IOS version 1.6.56



## 3.1.27
- Pump OMI core Android version 2.2.18
- Pump OMI core IOS version 1.6.55
- Thêm params vào api lưu thông tin cuộc gọi

## 3.1.26
- Pump OMI core Android version 2.2.12
- Fix lỗi crash android 

## 3.1.25
- Pump OMI core IOS version 1.6.54
- Fix lỗi logIn với API KEY fail trên ios

## 3.1.24
- Pump OMI core android version 2.2.11
- Add field isUseIntentFilter cho option có sử dụng intent Filter của Omi hay không

## 3.1.23
- Pump OMI core android version 2.2.10
- Pump OMI core IOS version 1.6.51
- Fix crash SDK 
- Change params request off API
- Add func clear All Call when kill app in ios. 

## 3.1.22
- Pump OMI core android version 2.2.0
- Fix lỗi show popup cuộc gọi nhỡ trong android.

## 3.1.21
- Pump OMI core android version 2.1.86
- Fix lỗi leak memory cho các cuộc gọi dài trên android.
- Cập nhật flow nhận cuộc gọi trong android. 

## 3.1.20
- Pump OMI core ios version 1.6.45
- Pump OMI core android version 2.1.81

## 3.1.19
- Pump OMI core ios version 1.6.44
- Added option to show business name in CallKit
- Pump OMI core android version 2.1.73
- Add event networking for ios. 

## 3.1.18
- Pump OMI core ios version 1.6.43
- Fix URL get info call ios
- Fix add networking event

## 3.1.17
- Pump OMI core ios version 1.6.42
- Update OMI core android to version 2.1.56


## 3.1.16
- Update tag

## 3.1.15
- Pump core ios version 1.6.40. 
- Fix incorrect display of prefixes on the web.
- Fix params API add MOS of IOS

## 3.1.14
- Fix convert sendDtmf data to string

## 3.1.13
- Commit file missed

## 3.1.12
- Update OMI core android to version 2.1.51
- Save data in SharedPreferences when initializing EncryptedSharedPreferences fails.


## 3.1.11
- Update OMI core android to version 2.1.48
- Remove Throw RuntimeException off PrefManager.


## 3.1.9
- Update OMI core android to version 2.1.39
- Remove flag excludeFromRecents , taskAffinity in AndroidMainifest.
- Fix notification error when calling and shutting down the application.


## 3.1.8
- Update core android to version 2.1.27
- Update ios to version 1.6.34
- Remove feature Foreground Service off Android
- Update audio and call quality off Android.
- Fix crash error related to NAT in iOS


## 3.1.7
- Pump core ios version 1.6.23
- Tối ưu hiệu suất âm thanh cuộc gọi ở iOS.
- Tối ưu khả năng kết nối ở IOS.
- Fix lỗi crash về networking ở các dòng iPhone: 7 Plus (iOS 15.7.6), 6s(iOS 15.6.0), 8 Plus (iOS 15.7.6)

## 3.1.6
- Remove lib voismart (android)
- Cấu hình rung android.
- Fix âm thanh android.
- Fix connect iOS
- Pump core android version 2.0.87
- Pump core ios version 1.6.18

## 3.1.5
- Update README
- Pump core android version 2.0.75
- Pump core ios version 1.6.10

## 3.1.4
- Update README
- Pump core android version 2.0.73
- Pump core ios version 1.6.8
- Fix bug sound in android


## 3.1.2
- Update README, 
- Remove function updateToken,
- Add params Token when innit account.

## 3.1.1

- Increase ios core to version 1.6.4
- Increase ios android to version 2.0.52

## 3.1.0

- Increase ios core to version 1.5.98
- Increase ios android to version 2.0.43
- Fix Call UDP IOS
- Fix call UDP Android
- Fix continuous calling error on iOS

## 3.0.26
- Increase ios core
- Increase ios android

## 3.0.25
- Increase ios core


## 3.0.24
- Increase android core
- Update params off function initCallWithUserPassword, initCallWithApiKey

## 3.0.23
- Increase android core

## 3.0.22

- Increase android core


## 3.0.21

- Fix Status accept call 


## 3.0.20

- Fix Status call android 

## 3.0.19

- Fix Click Notification Call 


## 3.0.18

- Fix Status call android 

## 3.0.17

- Fix Status call android 

## 3.0.16

- Fix Status call android 

## 3.0.15

- Increase ios core
- Increase android core
- Fix open app from Notification



- Increase ios core
- Increase android core

## 3.0.13

- Increase android core


## 3.0.12
- Fix status call in android 
- Increase android core
- Update Readme 

## 3.0.11
- Fix status call in android 
## 3.0.10
- Increase android core
- Fix status call 

## 3.0.9
- Increase android core
- Remove request permission when innit user in ios 

## 3.0.8
- Increase android core

## 3.0.7
-  Increase android core

## 3.0.6
- Optimal make call in ios  


## 3.0.5
- Fix issues call 503 in ios 


## 3.0.4
- Format data android/ios

## 3.0.3
- Add information when end call in ios


## 3.0.2
- Increase ios core
- Add more field for android/ios 

## 3.0.1
  - Add more info call when end call in ios  



## 3.0.0
  - Increase android core
  - Hot fix flow android / ios 

## 2.9.9
- Increase ios core
- Add call info when start call, callStateChanged 
## 2.9.8
  - Increase ios core

## 2.9.7
  - Increase android core
  - Update sample

## 2.9.6
  - Increase core
  - Allow to custom call description
  - Allow to custom callkit icon
  - Update sample

## 2.9.5
  - Increase 1.5.63 version for iOS core

## 2.9.4
  - Increase iOS core

## 2.9.3
  - Increase Android core

## 2.9.2
  - Increase iOS core

## 2.9.1
  - Support kotlin 1.6.10

## 2.9.0
  - Increase android/iOS core
  - Support to listen audio change, get current audio
  - Optimize call function

## 2.8.3+2
  - Increase android core
  - Fix endTime for android
  - Update sample

## 2.8.3+1
  - Increase android core
  - Fix sendDTMF code for android
  - Update sample

## 2.8.3
  - Increase android core
  - Update sample

## 2.8.2
  - Increase ios core
  - Improve `getCurrentUser` function
  - Remove logs
  - Update sample

## 2.8.1
  - Increase android core
  - Update document

## 2.8.0
- **BREAKING CHANGE**
  - We only use stream for `callStateChange` event, we replace stream to callback for another events
  - Support click callLog on iOS (`setCallLogListener`)
  - Increase ios/android core
  - We add more `haveAnotherCall` on `startCall`
  - Update sample

## 2.7.3
  - Increase ios/android core
  - We return error code on `startCall`
  - Update sample and readme

## 2.7.2
  - Increase ios/android core
  - Improve `startCall` performance

## 2.7.1
  - Increase ios core
  - Improve startCall function
  - Update readme

## 2.7.0
- **BREAKING CHANGE**
  - Increase android/ios core
  - Support Swift document
  - Support to return `outgoing`, `ringing`, `connecting`, `calling` status
  - Fix null point on release mode Android
  - Improve performance
  - Update sample

## 2.6.6
  - Increase android/ios core
  - Support to get call quality
  - Update sample

## 2.6.5
  - Increase android core
  - Kill all services when user logout
  - Support to change channel id in the call notification
  - Update sample

## 2.6.4
  - Increase android core
  - Fix null phone number in missing call
  - Support to change network on Android

## 2.6.3
   - Increase android core
   - Improve background and kill app state on Android

## 2.6.2
  - Increase android/ios core
  - Fix return true when login have some error on iOS.
  - Support custom title on notification and show user avatar.
  - Update sample

## 2.6.1
  - Increase android core
  - Improve set camera for Android
  - Support dart 3.0.0
  - Update sample

## 2.6.0
  - Increase android/iOS core
  - Support to receive switchboard
  - Update sample

## 2.5.4
  - Increase android core
  - Change requests: allow to set images for the incoming notification.

## 2.5.3
  - Increase android core
  - Fix bug: Local video is not showing.

## 2.5.2
  - Increase android/ ios core
  - Support to change notification icon on Android
  - Update sample

## 2.5.1
  - Increase android core
  - Fix incoming notification activity show empty screen, correct sip number in established call.

## 2.5.0
- **BREAKING CHANGE**
  - We return call information after the call ending.
  - Add `getCurrentUser`, `getGuestUser` and `getUserInfo` to get user information.
  - Update sample.

## 2.4.2
  - Check microphone when user `startCall`
  - Update sample and document

## 2.4.1
  - Return `transactionId` in `establisedCall` listener
  - Update sample and document

## 2.4.0
- **BREAKING CHANGE**
  - We replace `FMService` to `FirebaseMessageReceiver`
  - Increase iOS/Android core
  - Update video widget for iOS
  - Update sample

## 2.3.2
  - Fix keep alive state speaker and mute

## 2.3.0
- **BREAKING CHANGE**
  - We replace camera event to video event. 
  - Add `registerVideoEvent` and `removeVideoEvent` to register video event.
  - Support the missed call
  - We add more input in `configPushNotification`
  - Increase Android/iOS core version
  - Update sample

## 2.2.4
  - Increase Android/iOS core version
  - Add `logout` function
  - Remove appId and deviceId in `updateToken`
  - Update sample

## 2.2.3
  - Increase Android core version
  - Add initial call for iOS
  - Update sample

## 2.2.2
  - Increase Android core version
  - Update sample

## 2.2.1
- **BREAKING CHANGE**
  - We support call with uuid `Omiclient.instance.startCallWithUUID`
  - Increase Android core version (fix crash on some devices)
  - Update sample

## 2.1.0
- **BREAKING CHANGE**
  - We support config notification `Omiclient.instance.configPushNotification`, But it doesn't support on iOS
  - Increase Android core version
  - Update sample

## 2.0.2
- Fix crash on release mode: login and update notification for Android
- Increase core version
- Add `startServices` function

## 2.0.1
- Support API for SDK
- Increase core version
- Update documents

## 2.0.0
- Support App - to - App
- Support Video Call
- Improve performance and logic

## 1.0.12

- Support iOS 11,12
- Support minSDK from 21.

## 1.0.11

- Add more event list
- Refactor code


## 1.0.10

* Improve for iOS

