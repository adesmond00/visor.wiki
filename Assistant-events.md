This page lists the svc15 events (NetEvent ids) and message types that Visor sends, reads or logs. It gives each id's firmware name, its direction, what it carries, and how confident the sources are. The protocol order in which they are used is on [Assistant-protocol](Assistant-protocol).

## How the names were found

The NetEvent `eventId` enum is not in the Meta AI app's Java, and not in the HyperThrift schema. The names come from the glasses' own firmware, in its assistant runtime library. The full 206-name table is in Visor's resource [events.tsv](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/resources/com/macedonga/visor/core/assistant/events.tsv).

Several names in the desktop client are wrong for their ids. The bytes it sends still work, because the glasses take them by id. This page uses the firmware names and notes each place where the desktop client's name differs.

Confidence: from code (firmware names, read from the firmware). The behavior of each id is verified where a row says so.

## NetEvent ids

The direction is from the point of view of the glasses. "To glasses" means the phone sends it. Field numbers in "Carries" are the event body's fields.

| id | Firmware name | Direction | Carries | Visor | Confidence |
|---|---|---|---|---|---|
| 52 | FinalTranscription | to glasses | 1 transcript, 2 i32 0, 4 empty string, 7 false, 8 interaction id. Sent at tagged type 0 | sent before every answer | verified (desktop client, 2026-09-13) |
| 53 | VoiceActionResponseMessage (VARM) | to glasses | The answer struct. Field layout in [Assistant-protocol](Assistant-protocol#the-answer) | sent at type 1010, after the first audio message, or alone for the glasses' own voice | verified (desktop client, 2026-09-13, Visor daily) |
| 57 | MwaVoiceInteractionFulfillmentRequest | from glasses | The question: interaction id (1), transcript (2.1.1), visual context (2.4), intent (23), slots (26), stream id (7, 8) | read. The answer starts here | verified (desktop client, 2026-09-13, Visor daily) |
| 59 | MwaVoiceInteractionCloseRequest | from glasses | Not known. Field layout not read by Visor | not read | unknown (name and direction from the desktop client's notes) |
| 60 | MwaVoiceInteractionComplete | to glasses | 1 interaction id, 2 status (1000 is success), 3 empty string, 4 fulfillment result: 1 text, 2 fulfillment type 1, 3, 4, 7 and 8 false | sent with the text when the glasses speak the answer in their own voice | verified 2026-10-11 (Italian, measured on hardware). The desktop client calls it a session teardown |
| 71 | StartOfUserSpeech | to glasses | 1 interaction id | sent after ev289 once per interaction, and as the first event of every answer | verified (the glasses accept it on hardware). The desktop client calls it MwaInteractionCreationSuccess |
| 73 | RemoteImageCaptureRequest | to glasses | 1 false, 2 true, 3 false, 4 interaction id | sent when a visual question has no photo yet | from code. Whether every request gets a photo is not recorded in the sources |
| 74 | RemoteImageCaptureResponse | from glasses | Body not read. Visor marks the waiting photo as taken and logs the body | the photo itself comes on airship or svc53 | from code. Body contents unknown |
| 107 | TtsControl | unknown | unknown | not sent or read by Visor or the desktop client | unknown. The name is from the firmware only |
| 258 | LiveaiSessionDiagnosticSample | from glasses | Diagnostics. Not read | logged as an unknown event | from code (name from the firmware). Contents unknown |
| 262 | LiveAiClientReceivedFirstFrame | to glasses | 1 session id, 2 i32 1, 3 i32 0 | sent last in the bring-up session announcement. The desktop client calls it the close step | verified (the sequence is accepted on hardware, 2026-09-13). Name conflict |
| 263 | ServerConnectionStatus | to glasses | 1 session id, 2 bool, 3 bool, 4 i32 1 then i32 2, 7 bool | sent twice in the bring-up session announcement | verified (2026-09-13) |
| 265 | MwaInteractionCreationSuccess | to glasses | 1 session id, 2 true, 3 false, 4 uppercase uuid, 5 host name, 6 "ble", 10 session string, 11 false, 13 true, 14 false | sent first in the bring-up session announcement. The desktop client calls it the open step | verified (2026-09-13). Name conflict with the desktop client's use of 71 |
| 289 | SessionModeUpdateResponse | from glasses | 1 id, 2 mode. Mode 2 is Live AI. Carries isWarpEnabled, which was false on every session | read. A confirmation for a turn is sent back as ev71 | verified (desktop client, Visor daily) |
| 302 | FrameKeepAliveEvent | to glasses | 1 i64 time, 2 i32 counter | sent during Live AI | from code |
| 304 | FrameKeepAliveResponse | from glasses | Not read | ignored | from code |
| 307 | DeviceVoiceStateUpdate | from glasses | An interaction id, a state number, and sometimes the partial transcript or the glasses' own spoken line | the words are logged. The ids are left out | from code. The desktop client's notes agree on content |
| 333 | ConstellationSessionStateBroadcast | to glasses | The integer fields of the 339 it echoes, sorted by field number | the mirror of every 339 | verified (2026-09-13, and the working app session) |
| 339 | ConstellationSessionStateUpdate | from glasses | 1 state, 2 flag. States seen: 1, 2, 3 and 4 | mirrored as 333 at once, during the audio burst | verified (a working app session, date not in the source) |
| 340 | ProactiveAiNotification | from glasses | Unknown | not read | unknown. The name is from the firmware |
| 342 | OnPhoneUnderstandingResult | to glasses | 1 interaction id, 2 false, 3 intent string, 4 false. Sent at tagged type 0 | sent before every answer, with the fixed intent IN:GET_WEATHER | verified (desktop client, 2026-09-13) |
| 343 | TtsRetailDemo | to glasses | Text to speak, on the session path | not used by Visor | verified 2026-10-11 that it speaks on the session path, and closes the session |
| 360 | RemoteInteractionComplete | from glasses | 1 interaction id | marks the turn closed, so a late answer is not spoken. Ends Live AI | from code |
| 388 | TtsStartInfo | to glasses | 1 epoch ms (i64), 2 monotonic ms (i64), 3 interaction id | sent after the preamble, at the start of a streamed answer | verified as sent in answers that play (desktop client, 2026-09-13) |
| 389 | TtsEndInfo | to glasses | 1 epoch ms, 2 monotonic ms, 3 i64 7000, 4 interaction id | sent after the stream end | sent: verified. Field 3 (7000) is unknown |
| 392 | KeepWearableAirSessionAlive | to glasses | While waiting: 1 "AwaitingResponse", 2 i32 20000, 3 i32 counter. After an answer: 1 "VoiceActionResponseMessage", 2 i32 monotonic ms low 16 bits, 3 i32 1 | sent every 3 s while the model thinks, and last in every answer | from code. The desktop client calls the second use a delivery result. Name conflict |

Every id that Visor sends or reads is in the table. Other ids appear in the desktop client's notes, such as 258 and 340, and some are listed here for that reason. The full name list is in [events.tsv](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/resources/com/macedonga/visor/core/assistant/events.tsv).

## Message types on svc15

The DataX message types below ride on the svc15 channels. The full enum has 102 values. It is in the companion app's own enum, which the desktop client copied. The table lists only the types that Visor or the desktop client use.

| Type | Name | Direction | Use | Confidence |
|---|---|---|---|---|
| 0 | UNSPECIFIED | both | As a tag, on m0, for ev52 and ev342. Bare, with no tag at all, for every continuation audio message on s0. A tag of 0 on a continuation breaks it | verified (2026-09-13) |
| 11 | PAIRED_DEVICE_ANDROID | to glasses | First bring-up resource, field 1 "<epoch ms>-<uuid>" | verified (bring-up accepted) |
| 1000 | INIT_MESSAGE_REQUEST | to glasses | Registers m0 | verified |
| 1001 | INIT_MESSAGE_RESPONSE | from glasses | Answers 1000. Sets m0 registered | verified |
| 1010 | MESSAGE_INTER_DEVICE_MESSAGE | both | Carries a NetEvent | verified |
| 1016 | MESSAGE_DEVICE_ACTIVE | to glasses | Bring-up resource, empty | verified |
| 1023 | START_INTERACTION | from glasses, inside a 9000 envelope | Field 5 is the use case: 3 for Live AI, 7 for a session turn | from code |
| 1026 | MESSAGE_ASSISTANT_RUNNING_LOCALE | from glasses | The glasses' language, as a string or as {1 locale}. Visor sets the phone's answer language and speech model from it | verified (Visor daily) |
| 1028 | MESSAGE_ASSISTANT_TIME_STRETCH_ENABLED | from glasses | Seen after bring-up. Logged as ignored | verified (order on the wire, 2026-09-13) |
| 1029 | MESSAGE_NUM_OF_DEVICES_PAIRED | to glasses | Bring-up resource, the string "1" | verified |
| 1031, 1032 | MESSAGE_MWA_AIR_RESOURCES_UNAVAILABLE and _AVAILABLE | to glasses | Bring-up resources, each with a uuid in field 1 | verified |
| 1033 | MESSAGE_ASSISTANT_TTS_BUFFER_CONFIG | from glasses | Seen after bring-up. Ignored | verified (order on the wire) |
| 1036 | MESSAGE_DEVICE_MMAI_ENABLED | from glasses | Ignored | from code (name from the enum). Not described in the desktop client |
| 1037 | MESSAGE_DEVICE_ASSISTANT_READY | from glasses | Ignored | from code (name from the enum). Not described in the desktop client |
| 1038, 1039 | MESSAGE_MWA_LIVE_MODE_AIR_RESOURCES_UNAVAILABLE and _AVAILABLE | to glasses | Bring-up resources, each with a uuid in field 1 | verified |
| 5000, 5001 | INIT_STREAM_REQUEST and RESPONSE | both | Register s0 | verified |
| 5002 | STREAM_HEADER | both | From glasses: the microphone stream, with the stream id in field 1 and the interaction id in field 2. To glasses: the answer's header, with the same stream id, field 4 = 1 (audio encoding), field 7 = 1 and field 19 = 1 | verified |
| 5003 | STREAM_AUDIO | both | The first audio message, two packets with u32 LE lengths | verified |
| 5005 | STREAM_STATUS_INFO | from glasses | "<stream id>_<interaction id>_<pcm bytes>_<milliseconds>" | verified. See [Assistant-protocol](Assistant-protocol#the-5005-diagnostic) |
| 6000 | STREAM_END | both | Ends a stream, empty payload | verified |
| 6001 | STREAM_CONSUMED | from glasses | Follows a stream. Ignored | from code |
| 9000 | MESSAGE_ENVELOPE | from glasses | Fields 1 seq, 2 inner type, 3 payload. How the glasses wrap what they send | verified. The desktop client's notes place it at type 0, which conflicts with Visor's reading |
| 9001 | MESSAGE_ACK | to glasses | Field 1 seq. Acks every envelope | verified (unacked envelopes repeat for minutes) |

## Open questions

- Ids 59, 107 and 340 have no known contents. Nothing in the sources reads or sends 107.
- Id 389 field 3 (7000) has no known meaning.
- Id 392 has two bodies. The desktop client calls the second one a delivery result, and the firmware calls the id a keep-alive. The meaning is not settled.
- Ids 71 and 265 are named differently in the desktop client. The firmware names are used here. The behavior of 71 as the confirmation is verified on hardware.
- Id 60 has a verified use for spoken text. The desktop client's notes call it a teardown. Visor's measured use is used here.
- Id 73 and 74: whether every visual question gets a photo back through these ids, and what the body of 74 holds.
- Types 1036 and 1037 are named by the enum but no source describes what they carry.
- The envelope type: 9000 in Visor's reading, type 0 in the desktop client's notes.
