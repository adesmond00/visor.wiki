This page covers three parts of the assistant that run on the phone: follow-up questions that arrive as audio only, photos taken for questions about what the wearer sees, and Live AI. It also lists the MobileConfig switches that gate these features. The wire basics are on [Assistant-protocol](Assistant-protocol), and the event ids are on [Assistant-events](Assistant-events).

## Follow-ups without ev57

After an answer, the glasses keep the microphone open on the s0 stream. They send no ev57 for the follow-up. The server has to recognize it, and Visor does that with the phone's speech recognizer.

Confidence: verified on 2026-10-11 on hardware. The stream carries the audio, and no ev57 comes for the follow-up.

Each time the glasses open the microphone for an interaction, Visor listens. When an utterance ends, [Assistant.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Assistant.kt) waits 1.2 seconds for a possible ev57 and then takes one of three branches:

1. The glasses already sent ev57 for this interaction, and it is not answered yet. Visor does nothing. The glasses' own recognition handles the question.
2. The interaction has an answer that was spoken. The utterance is a follow-up. Visor opens a new sub-interaction with a random id, sends ev71 with the start time, and answers that id.
3. No ev57 came and no answer was spoken. The whole question was left to the server. A wake word alone is ignored. Otherwise Visor waits up to 10 seconds for the microphone stream to end, waits 3 seconds more, and answers the utterance as the question.

A follow-up is answered only after the previous answer reached the glasses. The interaction is marked answered after the delivery succeeds. A follow-up also runs the visual check on its own words, so it can ask for a photo.

Sequence of a follow-up:

```mermaid
sequenceDiagram
    participant Glasses
    participant Phone
    participant Model
    Glasses->>Phone: ev57 question, microphone on s0
    Phone->>Model: question
    Model-->>Phone: answer
    Phone->>Glasses: ev71, ev52, ev342, VARM or stream
    Glasses->>Phone: s0 Opus chunks, no ev57
    Phone->>Phone: decode Opus and recognize speech on the phone
    Phone->>Phone: wait 1.2 s for an ev57 that does not come
    Phone->>Glasses: ev71 with a new sub-interaction id
    Phone->>Model: follow-up text
    Model-->>Phone: answer
    Phone->>Glasses: ev71, ev52, ev342, VARM or stream
```

### The audio framing on s0

Each s0 chunk holds one or more Opus packets in one of two layouts. [GlassesEars.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/GlassesEars.kt) tells them apart by the first four bytes. A little-endian length read as big-endian is far larger than the chunk.

| Layout | Bytes | Used for |
|---|---|---|
| Timed record | `[u32 LE len][u32 LE ms][u32 BE opus len][u32 BE range][opus]` | Follow-ups and Hey Meta turns, with a time on the glasses' clock |
| Bare record | `[u32 BE len][opus]` | The question as the glasses send it in Italian, with no time |

Offsets in a timed record: the Opus length is at byte 8, the range at byte 12, and the packet starts at byte 16. A bare record starts its packet at byte 4. The timed layout was seen on hardware on 2026-10-11. The bare layout is from code.

Each Opus packet is decoded on the phone. The decoder is set up for SILK wideband at 16 kHz with an OpusHead, and its 48 kHz output is reduced to 16 kHz by averaging three samples. The 16 kHz audio goes into a pipe that the recognizer reads as 16-bit mono PCM.

### Speech recognition on the phone

[SpeechModels.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/SpeechModels.kt) checks the on-device speech model for the glasses' language at launch, and again each time the glasses report a new language in message 1026. A missing model is downloaded by the phone.

GlassesEars starts a recognizer session as a segmented session. Each utterance comes back as a segment. The on-device recognizer is used when the phone holds the language and it is available. Otherwise the phone's usual recognizer is used.

How errors are handled. Constants are the Android `SpeechRecognizer` codes.

| Code | Name | What Visor does |
|---|---|---|
| 6 | speech timeout | Ends this session. A continuous session starts again. |
| 7 | no match | Ends this session. A continuous session starts again. |
| 9 | insufficient permissions | Stops listening |
| 11 | server disconnected | Once, a fresh recognizer picks up |
| 12 | language not supported | Asks the phone for the model, uses the usual recognizer meanwhile |
| 13 | language unavailable | Same as 12 |
| other | any | Stops listening |

A continuous session restarts on a fresh pipe. Five restarts within five seconds stop it.

Confidence: from code for the table. The notes say the standard recognizer returned error 9 while Visor was in the background, even with the microphone permission. The notes say the on-device recognizer works when its model is installed, and returns error 12 when it is not. They also say a second on-device recognizer made while one listens returns error 11. These are from the notes, verified on 2026-10-11.

## Photos for "what am I looking at"

A question about what the wearer sees needs a photo. The glasses take it on svc53. Visor answers with the photo in the model's request.

Confidence: verified on 2026-10-11 for the svc53 photo and its order. The ev73 and ev74 request path is from code, and the notes do not record it on hardware.

### When a question counts as visual

[Assistant.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Assistant.kt) treats a turn as visual when the vision switch is on (the default) and one of these holds:

- The glasses took a photo or have one ready in the request.
- The request says the glasses want an image.
- The transcript holds a visual word.

The visual words are in [Vision.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Vision.kt). The list has English words such as "look", "see", "what is this" and "read this", and Italian words such as "guarda", "vedi" and "leggi". The test is a plain substring match, so "see" also matches words such as "seems".

The request fields used are: field 2 `understanding`, with field 4 `visualContext` and field 5 `imageCaptureConfirmation`. Inside `visualContext`, field 3 is the image uuid, field 4 or 16 is inline image bytes over 100 bytes, field 8 is a capture handle, and field 20 is `requiresImageCapture`. Field 55 `onDeviceIntent` holds the intent in field 1 and `multimodalInvocationConfirmed` in field 8.

### Getting the photo

[`photo`](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Assistant.kt) tries these in order:

1. A photo that already arrived on svc53 with the same image id. [GlassesPhotos.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/GlassesPhotos.kt) keeps the last four by id.
2. An inline image inside the ev57 request.
3. If the glasses did not capture one, Visor sends ev73 RemoteImageCaptureRequest with field 1 false, field 2 true, field 3 false and field 4 the interaction id. If they did, it waits for the photo.
4. Visor waits up to 8 seconds. The photo may come on svc53, or as an airship file in a namespace the media import refuses. Airship files count only while a photo is pending, and only below 20 MB.
5. ev74 RemoteImageCaptureResponse marks the pending photo as answered. The image itself comes separately.
6. If no photo arrives, the model gets a note to say so briefly.

svc53 carries the photo in three messages:

| Type | Payload | Notes |
|---|---|---|
| 1 | image id, 16 raw bytes | Opens the photo. Can arrive before the question. |
| 2 | HEIC bytes in pieces | Appended in order |
| 3 | empty | Closes the photo and keeps it by id |

The photo is converted for the model by [`toModelJpeg`](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Vision.kt). It looks for the image at byte 0, at a JPEG start marker, or at an `ftyp` box for HEIC. It scales the long side to 1568 pixels and encodes JPEG at quality 85. The photo is saved in the diary's photo folder under the interaction id.

Sequence of a photo question:

```mermaid
sequenceDiagram
    participant Glasses
    participant Phone
    participant Model
    Glasses->>Phone: ev57 with visual context
    Phone->>Phone: check svc53 photos and inline image
    Phone->>Glasses: ev73 RemoteImageCaptureRequest if no photo
    Glasses->>Phone: ev74 RemoteImageCaptureResponse
    Glasses->>Phone: svc53 type 1 id, type 2 HEIC, type 3 end
    Phone->>Phone: convert to JPEG at 1568 px
    Phone->>Model: question and picture
    Model-->>Phone: answer
    Phone->>Glasses: answer, spoken as in the voice page
```

## Live AI

Live AI is a continuous session. The glasses stream the camera and the microphone to Visor, and Visor answers each utterance with the latest camera frame. [LiveAi.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/LiveAi.kt) runs it. The steps:

1. The glasses switch the session to mode 2, LIVE_AI, with ev289. Visor starts the camera stream for the session. Live AI streams at 432 by 576 pixels, from the glasses' MobileConfig.
2. The glasses send START_INTERACTION with use case 3. Visor answers with ev265, then ev263 twice, then an ev392 AsrStartListening keep-alive. It starts the continuous ears.
3. The first microphone chunk is acknowledged with ev262 for audio, then ev261 with a server name. The first camera frame is acknowledged the same way with type 2.
4. For each utterance, Visor sends ev71 with a new sub-interaction id and the start time, then ev52 with the text and the end time. It asks the model with the latest frame and the Live AI note, and speaks the answer.
5. Every 5 seconds Visor sends ev302 FrameKeepAlive and ev392 KeepWearableAirSessionAlive.
6. The session ends on ev289 with another mode, on ev339 with state 0, on ev360 RemoteInteractionComplete, or when the link goes. Visor then stops the ears and the camera.

Confidence: from code. The sources record no hardware run of Live AI from Visor. The ev261 to ev265 ids are from the firmware's names ([Assistant-events](Assistant-events)).

## MobileConfig switches for the assistant

The glasses hold Meta's switches for these features in MobileConfig. The Visor Flags screen reads them from a bug report and writes them back. The mechanics are on [MobileConfig](MobileConfig).

| Switch | Feature | What it does, as read from the firmware or the Flags screen |
|---|---|---|
| wearables_language_tutor.enabled (key 653) | Live AI | The Live AI check. When false the glasses answer "I can't do that on your device". Read from the firmware. Also turns on the language tutor. |
| assistant_on_sn.metaai_mmai_live_enabled | Live AI | Listed with Live AI on the Flags screen |
| assistant_on_sn.enable_mmai_live_session | Live AI | Listed with Live AI on the Flags screen |
| assistant_on_sn.follow_up_chatty_domains_enabled | Chatty follow-ups | Keeps listening after more kinds of answers, per the Flags screen |
| assistant_on_sn.follow_up_inactive_earcon_enabled | Chatty follow-ups | Plays a sound when listening stops, per the Flags screen |
| wearables_ai_phone_call.followup_ww_endpointing_override_ms | Follow-up timing | Replaces the follow-up endpointer time in ms, when set. Read from the firmware. |
| live_ai.sub_interaction_timeout_ms | Live AI | Length of the sub-interaction timer. Read from the firmware. |
| assistant_on_hn.live_ai_image_res_width and _height | Live AI | Size of the frame capture image reader. Read from the firmware. |
| wearables_ai_phone_call.session_centric_air_infra | English answers | Turns the session path on. See [Assistant-voice-and-languages](Assistant-voice-and-languages#english-and-the-session-path). |

Confidence: read from the firmware for most rows, as recorded in the notes. The Flags screen text is from code.

Changes to some switches apply only after the glasses restart. The Flags screen asks for a restart after a write.

## Open questions

- The ev73 request path has not been checked on hardware.
- Whether the second ev71 for a follow-up matters. The code sends ev71 when the utterance is taken, then again in the answer preamble.
- The bare s0 layout is described as the Italian question format in code. Whether the Italian question uses that layout on hardware is not checked here.
- The visual word test is a substring match, so some words match inside other words. How often this asks for a photo by mistake is not measured.
- No hardware run of Live AI from Visor is recorded in the sources. The Live AI steps are from code only.
- Which switches need a restart to take effect, and whether Visor's writes apply without one, is not known for each switch.
- The cause of error 9 from the standard recognizer in the background is not known. The notes record only the symptom.
- The Flags screen lists the chatty follow-up switches. Their exact effect is not recorded in the sources.
