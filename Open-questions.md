This page collects what is unsure, untested or unknown across the wiki. The first section lists the gaps that matter most. The rest copies the open questions of every page, 223 in all, so one list shows where the work is.

## The biggest gaps

1. COMMAND frames on a byte stream. The length rule reads a two-byte AirShield COMMAND frame as a DataX message and loses step. No COMMAND frame has been seen in any capture, so the effect on hardware is unknown. See [Transport-and-framing](Transport-and-framing#the-command-frame-collision).
2. Why EndLinkSetup must follow trust. The order is verified. The reason, that the glasses assign a scope at EndLinkSetup, is inferred from symptoms. See [Link-setup-and-AirShield](Link-setup-and-AirShield#why-endlinksetup-follows-trust).
3. The Meta AI app as a second client. The one-session rule is measured between two Visor sessions only. What the Meta AI app does to a Visor session, and how fast, is inferred. See [Connection-lifecycle](Connection-lifecycle#a-second-client).
4. Pushed RLDrive values. A kv object that Visor pushes is stored and reads back. Whether the settings service applies it while the glasses run is unknown. See [Settings-and-RLDrive](Settings-and-RLDrive).
5. MobileConfig writes. Visor does not read the values back after a write, and which params need a restart is not known per param. See [MobileConfig](MobileConfig).
6. Paths from code only. Live AI, the photo request during the Live view, the RTMP broadcast and the in-app language pack install have no hardware run in the sources. See [Assistant-follow-ups-and-photos](Assistant-follow-ups-and-photos#live-ai) and [Live-stream](Live-stream).
7. Unread payloads. svc22, the svc36 push of about 551 bytes, kind 3076 captures and events 59, 107 and 340 have no known content.
8. Two readings of svc15. Visor reads the glasses' envelopes at type 9000, and the desktop client's notes say type 0. VARM field 13 is spliced by the code and noted as having no effect. See [Assistant-protocol](Assistant-protocol).
9. Units and meanings. The thermal temperature unit, the privacy LED flags and DeviceInfo fields 5 and 9 are not pinned down. See [Device-state-and-build-info](Device-state-and-build-info).
10. One pair, one phone. Every hardware note comes from one test pair and one test phone. Other units, other phones and other firmware are not tested.

## The glasses

### [Glasses hardware](Glasses-hardware)

- Which video setting produced the 1728x2304 frames. The sources do not record it.
- Why the live-photo clip runs at a variable rate, about 14 frames per second on average, when the video runs at 30.
- The minimum hold time for pairing mode: 5 seconds worked on the test pair, a Ray-Ban FAQ says 12.
- Which physical control sends the action button, field 29.
- Which touch gestures the glasses send for real taps.
- The unit of the thermal temperature field.
- What the privacy LED flags mean during a recording.
- Whether tamper, water, hot-car and overhead events ever arrive from the glasses.
- Whether peak power throttling is what pauses large transfers at low battery.
- What PVT stands for in this product line.

### [Firmware](Firmware)

- Whether a build newer than `72387580077200100` exists, and how to reach it. The update query does not show it.
- Whether the glasses take delta updates at all. The query showed none for the test pair.
- What the build id `UKQ1.250303.001` means.
- Whether the release field `14` is the real Android version. The sources only infer it.
- What `128.0.0.0.0` in svc100 field 9 means.

### [Radios and links](Radios-and-links)

- How a link switch in the Meta AI app, message 4128, behaves. Visor does not send it.
- Whether the LE connection priority changes the throughput on hardware. The effect is not measured.
- Whether the Classic address stays the same across pairings and the LE address rotates on each. The desktop client's notes say so, undated.
- Whether the phone's Wi-Fi Direct group address is always the same. Not checked on hardware.
- Whether the glasses ever send a COMMAND frame over RFCOMM. None was seen in the desktop client's captures.
- Whether the 20 MHz width in the live view join has any effect. The desktop client found none.
- Which PSM the glasses report on other units. The test unit reported 128, while the unused constant holds 0x0081, which is 129.

### [Service catalogue](Service-catalogue)

- Which services do the glasses open on their own? lensbreak lists ids 30, 79, 2000, 20, 4 and 41102. It does not say whether the list is complete. (Seen on the wire, no date in the source.)
- Unknown: whether any of the 40 new ids appear on the wire. The sources give no traffic for them.
- Which of the app-hosted services do the glasses call, and when? The app class names are not checked against traffic.
- Id 2: which of the two names is right for the glasses? See Conflicts.
- Id 52822: is it the Uniband service, the wristband emulator, or the wireless input service? See Conflicts.
- The comments on ids 22 and 25 in `Constants.kt` have no source. See Conflicts.

## Protocol core

### [Protocol overview](Protocol-overview)

- Whether the glasses send COMMAND frames over RFCOMM, LE or TCP. The framing does not handle them intact. See [Transport-and-framing](Transport-and-framing).
- Whether the zero channel settle causes channel id collisions on the glasses. Unknown.
- Whether service 22 uses protobuf or FlatBuffers. Unknown.
- Whether any AirShield stream other than 0 carries traffic. Not seen in the captures cited. Visor ignores the stream id on received DATA frames.

### [Transport and framing](Transport-and-framing)

- Whether the glasses send COMMAND frames over RFCOMM, LE or TCP. Unknown. The desktop client's captures contain none.
- Whether an Android L2CAP stream ever returns more than one SDU per read. Unknown. The reader handles either case.
- What bit 6 of the DataX first byte does. Unknown.
- Whether other units publish the same RFCOMM service record as the unit tested. Unknown.
- Whether a DataX message ever arrives after encryption. Not seen in the captures cited. Visor would drop it silently. See the collision section above.

### [Link setup and AirShield](Link-setup-and-AirShield)

- Whether the glasses accept an AirShield version other than 17 in field 7 (unknown, the desktop client notes it was never shown to matter).
- Whether the JDK rejects an off-curve peer key in `Ecdh.publicKeyFromRaw` (unknown, the code does not check the point).
- Whether the glasses ever send fewer than two handshake messages in their first 8 reads (unknown, not seen in captures).
- Whether the glasses' phased link setup fields (7 and 8) ever change the outcome (unknown, the desktop client never uses them).
- Whether the two glasses public keys in the handshake are always equal. The desktop client's binding module says they matched on the tested glasses only (unknown for other units).
- Whether the status answer to the glasses' EndLinkSetup is the only answer they need (inferred from the desktop client's captures).
- The reason EndLinkSetup must follow trust (inferred from observed symptoms, not from firmware code).
- Whether the 10-second deadline should also cover `transport.connect()` on a slow radio (unknown, the desktop client notes that a connect can take 20 seconds).
- Whether a COMMAND frame can arrive during link setup over Bluetooth (unknown, see [AirShield-frames-and-ciphers](AirShield-frames-and-ciphers)).

### [AirShield frames and ciphers](AirShield-frames-and-ciphers)

- Whether COMMAND frames arrive over Bluetooth at all (unknown, the desktop client has none in its captures). If they do, the `Sdu.length` collision decides what the reader does.
- The effect of the collision on hardware: whether the reader blocks, desyncs or reports an error (unknown).
- Whether the glasses send COMMAND codes other than the stream-0 LOST (unknown).
- What the glasses do after a MAC failure on their side, and whether they close the link or answer (unknown).
- Whether the glasses ever send frames with type bits 00 or 11 (unknown, not seen in captures).
- Whether the glasses use relay sub-streams that need `forkStream` (unknown, the session does not call it).
- Whether the glasses' 4096-byte Wi-Fi chunks have the same frame limit as Bluetooth chunks (unknown here, see [Wi-Fi-Direct](Wi-Fi-Direct)).

### [DataX channels](DataX-channels)

- Visor does not answer glasses pushes on services other than 30 and 79. lensbreak answers them with `0xC001`. What the glasses do with an unanswered push is not checked on hardware.
- Visor tags the message type on most outbound messages. lensbreak says bare continuations are expected. The audio burst case is not rechecked in Visor.
- lensbreak's `datax.md` describes a high-water mark that the registry does not implement. Neither client has one. The counter has no guard at `0x8000`. It is inferred that this cannot happen, because the counter restarts on each connection and a connection opens few channels. That is not measured.
- `0xD001` has more than one meaning, and its meaning depends on the service. The sources do not say how to tell them apart on a given channel.
- The 551-byte type 4096 push from the glasses is not parsed by either client. Its content is unknown.
- Local channel bindings are never removed. A long session that opens many channels would keep them. Not measured.
- The Meta AI app's library names `0xC001`, `0xD001` and `0xD010`. The sources do not give a full table of codes for each service.

## Identity

### [Identity and trust](Identity-and-trust)

- The glasses' svc36 push of 551 bytes has a body that neither client reads. Its content is unknown. The size suggests a certificate, which is inferred.
- Visor does not check the glasses' push. lensbreak does not either. Whether the glasses reject a push that fails a check is unknown.
- The effect of a high `s` on the glasses is not measured. Visor never sends one.
- `0x1041` has a name in Visor and no meaning in lensbreak. Its meaning is unknown.
- The repository's CLAUDE.md says every trust error is `0x1043`. lensbreak's notes give `0x1044` to a bad signature. Which one a given bug gives is not checked.
- `IdentityStore.load()` returns null with two bundles, and `GlassesConnection` then finds no target when no glasses are chosen. Not tested on hardware.
- `mixedKeys()` has no caller. A store with two keys would not be reported.
- `GlassesSession.trustResult` is not cleared when an attempt fails before trust. The effect on the next connection is not measured.
- A sealed store is tied to the phone's Keystore key. Restoring app data to another phone is not tested. The code says the store will not open.
- Whether the glasses accept one owner key on several pairs is not measured. The decision of 2026-09-23 reasons from the hash in field 1. It records no evidence that the glasses bind a key to a serial.

### [Meta login and ownership](Meta-login-and-ownership)

- Meta's retention of the device certificate, the serial number and the owner public key is unknown. See the table above.
- The glasses' check of the final receipt is not visible in the code. Visor reads only the acknowledgement and the status frames. Whether the glasses verify the receipt signatures is unknown.
- The lifetime of a FRLA is unknown. The code has no expiry, so Visor learns of an expired login only when Meta refuses it.
- Visor's code names a second universe, `fb`. The setup path only produces `ar`. Nothing in the sources says whether `fb` is needed anywhere.
- Passkeys do not work in the WebView, so an account that signs in only with a passkey cannot finish this login. The README and the 2026-09-23 record say so. The sources do not record a test against Meta's login page.

### [Device state and build info](Device-state-and-build-info)

- The sources do not say whether the field-to-kind mapping for svc28 is exact. The mapping above is inferred from the names. See the svc28 types table.
- The sources give no svc28 type for field 39 (`overhead`).
- Types 2039 and 2044 have no field in Visor's decoder. Their content is unknown.
- The thermal temperature unit is unknown. The lux unit in field 12 is inferred from the field name.
- Field 5 and field 9 of `DeviceInfo` are not identified.
- Whether value 6 of the attention enum (`LONG_RUNNING_SESSION_ACTIVATED`) arrives from the glasses is unknown. lensbreak's notes do not list it.
- The start-app status list may not be complete. The sources do not say.
- Whether the pushes come back on the subscribe channel is inferred, not checked.
- The sources do not say what the 1001 acknowledgement contains beyond its size.
- The svc22 content and transport are unknown. The `Constants.kt` comment that gives svc22 a time-sync role has no source. See [Service-catalogue](Service-catalogue).
- Only the `ready` signal on service 2000 has been seen on hardware. The other signal names come from the app's code.

## Media

### [Capture list](Capture-list)

- The content of kind 3076 captures and their kind 9 asset is unknown. Visor imports nothing from them.
- The lensbreak `describe()` rule and the Visor size rule disagree for live photos. Visor's rule is the one in use. Nobody has checked the lensbreak rule on hardware since.
- A photo capture with only one still reads as OTHER and is not imported. No such capture has been seen. Unknown whether one exists.
- The meaning of the other type-code flag bits, such as 0x40000 and the 0x14xx values seen in one lensbreak session, is unknown.
- The earlier lensbreak note says asking again for a delivered asset returned the thumbnail. The 0x83 path that Visor uses now was verified later. The lensbreak note does not record which request it sent.
- Whether a large Bluetooth transfer is held back by battery throttling is not proven. The throttling level was never read back.
- svc18 type 2 is named list done in Visor and in lensbreak's command table. Its payload has not been checked on the wire.

### [Airship file transfer](Airship-file-transfer)

- The values of the LOW and MEDIUM link levels are inferred, not read from the firmware. The firmware has the names, but no source gives the numbers.
- The meaning of FileStop reason 2 (UNKNOWN) is not known. On Bluetooth it comes with the five-minute stall. The cause is not proven. Battery throttling is a candidate and has not been tested.
- Whether the glasses ever send type 12 in practice is not recorded. Visor accepts it, as lensbreak does.
- Whether a checksum mismatch on a type 6 has happened on hardware is not recorded.
- Whether the glasses' send side slows down when Visor answers checks late is not measured.
- Visor sends with 1024-byte chunks on Wi-Fi as well. Whether 4096 bytes would speed up the phone's own sends is not tested.

### [Live photos and capture formats](Live-photos-and-capture-formats)

- Whether the phone's gallery and other apps play Visor's Motion Photo is not recorded.
- The frame match only looks at the first 8 clip frames. The two photos checked matched the second frame, at 33 ms. A still taken later in a clip would match a wrong frame.
- Whether the live clip has an audio track is unknown. The 48 kHz AAC track is recorded for videos only.
- The Motion Photo writes the primary item with length 0. Whether galleries accept that is not checked.
- The clip's frame index is assumed to match the frame log's index. This is true for the photos checked, and it is not checked for every capture.
- The accelerometer signs for x and z are not checked. The test needs a deliberate tilt.
- The meaning of the 0x40000 flag bit, which shows up on some assets, is unknown.
- What type 3076 holds is unknown.
- Whether every live photo is stored landscape with orientation 6 is not known. Two photos were checked on the test pair.

### [Wi Fi Direct](Wi-Fi-Direct)

- Whether 5 GHz at 20 or 40 MHz avoids the firmware hang. Not tested.
- Whether media import at 5 GHz can hit the same hang on a long transfer. Not seen in captures, not tested for long.
- Whether LeaveAccessPoint is needed for the next join to succeed. The code sends it. The sources do not test it.
- Why the join answers INTERNAL_ERROR for up to 45 s after a restart. The sources have no glasses-side log of that wait.
- The desktop notes list SetSessionInfo (0x1009) as never sent. Its effect on a join is unknown.
- Whether the group-owner address is always the same on every Android phone. The sources record one phone.
- Conflict: an early desktop note said no data had crossed Wi-Fi, and that the port is absent from the SoftAP reply. Later notes and the current code read the port from the join result and carry media over it. The later notes win.

### [Live stream](Live-stream)

- Which frame rate holds at 1080p. The 2026-10-11 hardware note reports 30 fps on the 2.4 GHz group, and a comment in LiveQuality.kt names the 24 fps rung. The code tries 30 first.
- How long 1080p at 30 fps holds on a long stream. Only short runs are noted.
- The replay ring at the 180 s setting. That is about 90 MB at 4 Mbit/s, computed, not measured.
- Whether the watchdog should stop on a glasses stop with a reason such as doff, temples closed or heat. The code restarts. Not tested.
- Whether the photo path works on hardware. The sources have the Meta app's classes and no hardware note.
- What the session application type (3, "Demo") changes on the glasses. The sources do not say.
- Whether Live AI over Bluetooth works on hardware. The code has the path. No hardware note in the sources.
- Health events are from code and the Meta app's classes. The sources do not say how often the glasses send them.
- Whether Bluetooth really carries about 1 Mbit/s for video. The source of that figure is not recorded.

## Settings

### [Settings and RLDrive](Settings-and-RLDrive)

- Whether the settings service applies a kv object pushed into RLDrive while the glasses run. Stored and read back is verified. Applied is unknown.
- Whether the glasses accept outgoing chunked round 2 messages. Visor writes index 0 on the first chunk, and the glasses leave it out. Unknown on hardware.
- `writeDrive` falls back to the bare `individual_device_settings` name when the device uuid is empty. The bare name creates an empty namespace on the glasses. The fallback is in code. Its effect on hardware is not checked.
- The desktop client's notes say the phone reads a delta every 30 s on a held link. Visor has no such timer. Visor's code wins over the notes, so it reads on connect, after acks and after writes only.
- The desktop client's notes name three namespaces. Its code and Visor read four, because the sensitive namespace appeared in build 70523680060800100. The code wins.
- The parsed list has 140 keys in the desktop client and 174 in settings.tsv, on two different builds. Which build the 174 count came from is not recorded in the code.
- Whether any svc31 write gets a non-SUCCESS ack. None seen on hardware, and the ack is a fixed literal in the firmware.
- Whether the kept retry through RLDrive helps for every key it is used on. Verified only for a few keys.
- Restore writes the schema default, which may be stale for the current build. See [Settings-catalogue](Settings-catalogue) for the defaults Visor shows.

### [Settings catalogue](Settings-catalogue)

- `hasDisplay` tests the build's product field for `hypernova` or `display`. The table in code maps product 259 to `greatwhite`. Which codename a Meta Ray-Ban Display reports is unknown.
- The per-product rules come from the Meta AI app 294 only. Other app versions may differ. Unknown.
- The confidence values are the file's own estimates. Most rows have not been tried on the glasses, so their accuracy is unknown.
- The 370 keys in settings.tsv and settings_ui.json match. The desktop client's notes count 369 settings after its cleanup. The difference is one key, not identified.
- Defaults come from an older firmware image. A default shown for a setting nobody has set may be stale. See [Settings-and-RLDrive](Settings-and-RLDrive).

### [MobileConfig](MobileConfig)

- Which params need a restart, and which need a reboot. Not tested per param.
- Visor does not read the values back after a write. Whether the glasses take every value is unknown until the next bug report.
- The code asks for a restart after a restore. The 2026-10-12 notes say the next photo changed without one. Unknown which is right.
- The baseline is the first values Visor saw. If another tool changed the glasses first, the baseline holds that change.
- Whether a table with no values is rejected by the glasses, which clears both tables. The working notes say so. Not re-checked in the code.
- Whether the glasses read a plain 0x01 bool as false. Taken from the notes, not tested.
- Which gates protect other people or follow regional rules. Inferred from the names only.

### [Notifications and contacts](Notifications-and-contacts)

- What the glasses do with a removal (type 1022), and what their replies (type 2 and type 1027) carry. Visor sends no removal and reads no reply.
- The provider 9. Visor's code says system, the notes say Facebook. Unknown which is right.
- The glasses' per-app mirroring setting (`sg_allow_mirrored_notifications`, `mirrored_notification_app_settings`) is not written by Visor. Whether a fresh install mirrors anything depends on the glasses' defaults. Unknown.
- Whether the glasses announce type 14 notifications on other firmware. Not tested.
- Whether the glasses' announcer needs settings Visor does not write before it speaks chat messages. Unknown for a glasses with default settings.
- The chunk index. Visor writes index 0 explicitly on the first slice, and the glasses' own first slice carries no index. Whether the glasses accept the explicit 0 is not recorded.
- Which fields the glasses use for the sender beyond the thread name. Not tested.
- Contacts for WhatsApp, Messenger and Instagram. Visor syncs only `contacts_native`. Whether the glasses need the other namespaces for those senders is unknown.
- The `wanted()` rule that skips the SMS app and the dialer depends on the phone's defaults. Not tested on a phone where those are other apps.

## Assistant

### [Assistant protocol](Assistant-protocol)

- The meaning of field 4 in the registration, which is 2 in every registration.
- The bodies of types 1026, 1036 and 1037 beyond the locale in 1026. Visor logs them and does not act on them.
- Whether ev71 must be sent once per interaction or once per stream. Visor sends it once per interaction id.
- The meaning of fields 7 and 19 in the stream header. Visor sends 1 for both.
- Why the desktop client's capture shows ev53 at type 0 while the code sends type 1010. The code is what works.
- Field 13 (speakRequestVoiceId) on the glasses' voice path. Visor splices it, and the 2026-10-11 notes say it has no effect.
- Whether non-streaming with speakRequestText can speak. Visor does not use it. The desktop client's test came before the framing faults were known.
- The meaning of the fixed intent IN:GET_WEATHER in ev342.
- The transitions of the attention states, which are inferred.
- Whether a second turn on the same link works in every case. Visor runs many turns a day, but the sources do not record it as a dated test.
- Where the glasses' envelopes ride: at DataX type 9000 (the code) or type 0 (the desktop client's notes). The code works on hardware, so it is the reading used here.

### [Assistant events](Assistant-events)

- Ids 59, 107 and 340 have no known contents. Nothing in the sources reads or sends 107.
- Id 389 field 3 (7000) has no known meaning.
- Id 392 has two bodies. The desktop client calls the second one a delivery result, and the firmware calls the id a keep-alive. The meaning is not settled.
- Ids 71 and 265 are named differently in the desktop client. The firmware names are used here. The behavior of 71 as the confirmation is verified on hardware.
- Id 60 has a verified use for spoken text. The desktop client's notes call it a teardown. Visor's measured use is used here.
- Id 73 and 74: whether every visual question gets a photo back through these ids, and what the body of 74 holds.
- Types 1036 and 1037 are named by the enum but no source describes what they carry.
- The envelope type: 9000 in Visor's reading, type 0 in the desktop client's notes.

### [Assistant voice and languages](Assistant-voice-and-languages)

- The code writes VARM field 13 `speakRequestVoiceId` on the glasses' own voice path. The notes say field 13 has no effect and the glasses use `assistant_voice_id`. Which one is current is not known.
- Whether fields 3, 4 and 7 of the fulfillment result in ev60 are needed is unknown.
- The in-app pack install has not been seen on hardware. Only the debug push over Wi-Fi Direct is verified.
- The desktop client's protocol notes say the non-streaming path was not verified. Later notes from 2026-10-11 verify it. The code follows the later notes.
- The pack notes list Spanish as one pack shared by Spain and the US. The code has two pack suffixes, `es_es` and `es_us`. The code is newer, so it is taken here. Which one Meta serves for each is not confirmed.
- The English default in `settings.tsv` is en_US.58, and the language list's English default is en_US.mai_01. Which one a fresh glasses holds is not checked here.
- The session path is on for these glasses. Whether it is on for other locales, such as Italian, is not known.

### [Assistant follow ups and photos](Assistant-follow-ups-and-photos)

- The ev73 request path has not been checked on hardware.
- Whether the second ev71 for a follow-up matters. The code sends ev71 when the utterance is taken, then again in the answer preamble.
- The bare s0 layout is described as the Italian question format in code. Whether the Italian question uses that layout on hardware is not checked here.
- The visual word test is a substring match, so some words match inside other words. How often this asks for a photo by mistake is not measured.
- No hardware run of Live AI from Visor is recorded in the sources. The Live AI steps are from code only.
- Which switches need a restart to take effect, and whether Visor's writes apply without one, is not known for each switch.
- The cause of error 9 from the standard recognizer in the background is not known. The notes record only the symptom.
- The Flags screen lists the chatty follow-up switches. Their exact effect is not recorded in the sources.

## The app

### [App architecture](App-architecture)

- Whether the service restarts with its last target after the system kills the process. It is `START_STICKY`, but a null intent gives no target, so the stored pair decides. Not tested on a device.
- Whether the Live Update branch behaves as the code says on Android 16. Not checked on a device.

### [Connection lifecycle](Connection-lifecycle)

- Whether the Meta AI app closes a Visor session, or the other way round, and how fast. Only the Visor-to-Visor test is recorded. Inferred for the Meta app.
- Whether the handoff from RFCOMM to LE can fail in a loop. `moveToLe` waits a minute between moves. Not measured over a long run.
- The canary wait of 20 s comes from the desktop client. It has not been re-measured on the phone.

### [Setup flow](Setup-flow)

- The failure screen says nothing on the glasses changes before the last step. The start message, which carries the pending receipt, goes out before the last step. What the glasses keep after a failure is unknown.
- The conflict on the hold time: the screens and the README say 5 seconds. A Ray-Ban FAQ figure of 12 seconds, quoted in a 2026-10-12 build note, is not checked. The screens keep 5 seconds until the glasses show otherwise.
- The pairing demo and the blue light on screen were built on 2026-10-12. The sources do not record a run of them on glasses.
- The welcome copy says Visor "has no servers and collects nothing". The README lists what Visor sends, to Meta and to the model provider. The copy claims more than the README. Check the wording.
- Closing the setup marks the first run as done, even with no glasses set up. The next launch then skips the welcome. Confirm that this is intended.
- Choose again goes back one page, to pairing. A refused Meta login says to log in again, and the login page is further back. Check that path on a device.
- Rows marked "Not in pairing mode" can be tapped. The result of a bond to such a pair is not recorded.
- If the store fails to write after FINISH, the glasses hold a key that Visor does not. The sources do not say how the user recovers.
- The identity store's error says the identity has to be imported again. Setup on Android creates the key, so that wording may point at a path Android does not have. Check the wording.

### [App screens](App-screens)

- Whether the 5 GHz warning in the Live settings also holds for 20 and 40 MHz groups. Only the 80 MHz group was measured. See [Wi-Fi-Direct](Wi-Fi-Direct).
- Whether the volume fact shows the glasses' own level in every case. It falls back to the phone's media volume while the phone plays to the glasses, and the two can differ.

### [Media import pipeline](Media-import-pipeline)

- The timeouts and the queue sizes are chosen by the code and were not measured on hardware.
- The Motion Photo XMP is written by hand. It was not checked against a reader other than the app's own.
- The matching of a live photo's key frame uses the first eight frames. The hardware notes from 2026-10-11 say the still matched the second frame on the two photos tried. More photos have not been checked. See [Live-photos-and-capture-formats](Live-photos-and-capture-formats).
- The Wi-Fi Direct group name can change when Android makes its own group. The code allows it, and the behavior is not measured. See [Wi-Fi-Direct](Wi-Fi-Direct).
- The Bluetooth fallback relies on the glasses offering a stopped file again after about five minutes. That comes from a code comment and is not checked. See [Airship-file-transfer](Airship-file-transfer).
- Places are noted only when the glasses start a capture while connected. A capture taken while the link is down has no place. That is how the code reads. It has not been seen in use.

### [Assistant in the app](Assistant-in-the-app)

- Which OpenAI-compatible servers accept `reasoning_effort: none`. Unknown.
- The memory window and the 12 earlier turns have not been measured against model cost or answer quality.
- Whether the glasses' visual flags match the questions that need a photo, across phrasings and languages. Unknown.
- The on-device recognition traps come from one phone, tested on 2026-10-11. Other phones are not checked.
- The word pacing of answers is learned from the glasses. Its accuracy for languages other than English and Italian is unknown.
- Whether the web search tool works on the current glasses' answer path. From code only.

### [Debugging](Debugging)

- The silent teardown after EndLinkSetup has not been seen since Visor's guard went in. Its exact line in Visor's event log is not recorded.
- The `0x1043` line is written from the code path. A hardware capture with a real line would confirm the text on the event log.
- The `events.log` file grows without a cap. Unknown how big it gets over a long run.

### [Building and releasing](Building-and-releasing)

- Whether a release APK built from the repository matches the fingerprint in the README. This wiki did not compare them.
- The version code is `minor * 100 + patch`. A minor version of 100 or more would overflow into the major number. The policy for that case is not written down.
- The build workflow does not set the two Meta values, so a debug APK from CI cannot log in to Meta.
- The unsigned release path, when no keystore is set, has not been run.
