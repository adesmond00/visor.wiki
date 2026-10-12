This page covers svc15, the assistant service behind "Hey Meta": who answers a turn, how the phone registers as the assistant, and how an answer reaches the glasses. The event ids are on [Assistant-events](Assistant-events). The voice, language, follow-up and photo details have their own pages: [Assistant-voice-and-languages](Assistant-voice-and-languages) and [Assistant-follow-ups-and-photos](Assistant-follow-ups-and-photos). The app side is on [Assistant-in-the-app](Assistant-in-the-app).

## Roles

The glasses recognize the wake word and the first question on their own speech model. They send the result to the phone as ev57, with the transcript and their own understanding of the request.
Confidence: verified (desktop client lensbreak, 2026-09-13, Visor on every turn since).

The glasses expect a server behind svc15. The phone plays that server. It registers as the assistant, answers each ev57 with the user's model, and speaks the reply through the glasses' audio path. Meta's servers take no part in a turn.
Confidence: from code ([Assistant.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Assistant.kt)).

The phone hears the microphone only when the glasses leave a question to the server. That happens for follow-ups after an answer, and for Live AI. See [Assistant-follow-ups-and-photos](Assistant-follow-ups-and-photos).

## Channels

Two channels on svc15 carry a registered link:

| Channel | Registered with | Answered with | Carries |
|---|---|---|---|
| m0 (message) | type 1000 | type 1001 | NetEvents at type 1010, two events at tagged type 0, envelope acks at type 9001 |
| s0 (stream) | type 5000 | type 5001 | Opus audio: header at type 5002, first message at type 5003, bare continuations, end at type 6000 |

The glasses use their own channel ids and send their microphone stream on the channels they open. Visor reads their envelopes as type 9000. The desktop client's notes say the envelopes ride at DataX type 0. Visor's reading works on hardware, so the code wins here. See Open questions.
Confidence: verified (desktop client, 2026-09-13, Visor daily).

## Bring-up

Visor runs bring-up once per Bluetooth link that reaches READY. It runs again after the glasses close the assistant channels, and when the Live view moves the assistant onto its Wi-Fi session.

1. Open m0 and send the registration at type 1000, tagged with service 15. The body is field 1 (session string, "<epoch ms>-<uuid>"), field 2 (client uuid), field 3 ("<client>-m0") and field 4 (varint 2). Wait up to 4 s for type 1001.
2. Open s0 and send the same registration at type 5000 with "<client>-s0" in field 3. Wait up to 4 s for type 5001.
3. Declare seven companion resources on m0, in this order, 30 ms apart. Type 11 carries "<epoch ms>-<uuid>" in field 1. Types 1031 and 1038 carry a uuid in field 1. Type 1016 is empty. Type 1029 is the string "1". Types 1039 and 1032 carry a uuid in field 1.
4. Announce a session on m0 with four NetEvents, 20 ms apart: ev265 (open), ev263 with field 4 = 1, ev263 with field 4 = 2, ev262 (close).
5. The phase becomes LISTENING. The glasses now route "Hey Meta" to the phone.

Without the resources or with them out of order, the glasses decide that no assistant is behind the client. Without the session announcement they never hand over a transcript.

Confidence: verified (desktop client, 2026-09-13, four runs. The Visor port repeated the same seven replies on the held link, 2026-09-17). Code: [Assistant.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Assistant.kt), `bringUp` and `announceSession`.

Field 4 of the registration is 2 in every registration. What it selects is unknown.

## Continuous responder

The responder runs on the link's reader for every svc15 message, whether or not a turn is in progress. Sends from the reader and from the answer share the link's lock, so writes never interleave.

- Every envelope (type 9000, fields 1 seq, 2 inner type, 3 payload) gets an ack (type 9001, field 1 seq) when it has a seq. Unacked, the glasses resend the same envelope for minutes. Confidence: verified (desktop client).
- An inner type 1010 carries a NetEvent. For ev289 Visor confirms the interaction with ev71, once per interaction id, because the glasses wait for that confirmation before they hand over a transcript.
- ev339 (interaction state) is echoed as ev333 with the same integer fields, sorted by field number. Confidence: verified, a working app session (date not in the source).
- ev57 starts an answer. See the next section.
- An inner type 1023 (START_INTERACTION) names a use case in field 5. Use case 3 is Live AI. Use case 7 is a session turn, which the code calls SCI.
- The glasses' type 5002 names the stream id they allocated for an interaction (field 1), with the interaction id in field 2. Visor keeps one id per interaction and falls back to the latest one.
- Type 5003, or a type 0 message with no tag, on s0 is microphone audio from the glasses. Type 6000 on s0 ends it.
- Type 5005 reports how much of an answer the glasses decoded. See the 5005 section.

Confidence: from code, except where a row says verified.

## One "Hey Meta" turn

The diagram shows one question the glasses recognize and the phone answers with a spoken reply.

```mermaid
sequenceDiagram
    participant Glasses
    participant Phone
    participant Model
    Glasses->>Phone: type 5002 header and microphone audio on s0
    Glasses->>Phone: 9000 envelope with ev339 state
    Phone->>Glasses: 9001 ack and ev333 mirror
    Glasses->>Phone: 9000 envelope with ev57 question
    Phone->>Glasses: 9001 ack
    Phone->>Model: question, history, photo if one came
    loop every 3 s while the model thinks
        Phone->>Glasses: ev392 AwaitingResponse
    end
    Model-->>Phone: reply text
    Phone->>Glasses: ev71, ev52 and ev342 on m0
    Phone->>Glasses: ev388 on m0
    Phone->>Glasses: type 5002 header on s0
    Phone->>Glasses: type 5003 with two Opus packets
    Phone->>Glasses: ev53 VARM at type 1010
    Phone->>Glasses: bare Opus messages, 40 ms apart
    Glasses->>Phone: ev339 state, mirrored as ev333
    Phone->>Glasses: type 6000 on s0, stream end
    Phone->>Glasses: ev389 and ev392 on m0
    Glasses->>Phone: type 5005 decoded bytes and milliseconds
```

Each step in order:

1. The glasses open their microphone stream for the turn. The stream header is type 5002, with the glasses' interaction id in field 2.
2. The glasses send their state as ev339. Visor acks the envelope and mirrors the state as ev333 at once.
3. The glasses send ev57 in a 9000 envelope. Visor acks it. A request that arrives before both endpoints exist is dropped, because the glasses send it again once they do.
4. Visor reads the transcript, the intent and the slots, and decides what to do. A turn that the glasses fulfill themselves, or a wake word with nothing after it, gets no answer. See the ev57 table below.
5. Visor asks the model. While the model thinks, Visor sends ev392 every 3 s with `AwaitingResponse` and a count, so the glasses keep waiting.
6. The reply is spoken. The preamble goes first: ev71, then ev52 and ev342 at tagged type 0.
7. ev388 marks the start of the speech. The stream header goes to s0 with the glasses' stream id in field 1.
8. The first audio message carries two Opus packets. The VARM (ev53) follows on m0 at type 1010.
9. The remaining audio goes out as bare DataX messages at real-time pace. The glasses' state change lands here, and Visor mirrors it from the reader.
10. Type 6000 ends the stream. ev389 and ev392 close the delivery.
11. The glasses report what they decoded in type 5005.

Confidence: verified (desktop client, 2026-09-13, one turn per run, Visor daily). The order is from code, [Assistant.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Assistant.kt), `preamble` and `stream`.

### The ev57 request

The glasses send ev57 as a fulfillment request with the fields below. The field numbers come from the code and the desktop client's notes.

| Field | Content | Read by Visor |
|---|---|---|
| 1 | interaction id, string | yes |
| 2.1.1 | transcription of the question | yes |
| 2.4 | visual context: 2.4.3 image uuid, 2.4.4 inline image, 2.4.8 capture handle, 2.4.16 second inline image, 2.4.20 image needed | yes |
| 2.5 | image capture confirmed | yes |
| 7, 8 | stream id as an integer, and as a string | yes, the string when no type 5002 gave one |
| 23 | intent, such as IN:REPLY_MESSAGE | yes |
| 26 | slots: a map from slot name to a list of {1 name, 4 text, 5 start, 6 end} | yes, for SL:CONTENT_EXACT |
| 55.1 | on-device intent | yes |
| 55.8 | multimodal invocation confirmed | yes |
| 24 | domain | no |
| 28 | utterance | no |

Visor's routing on the intent:

- IN:START_LIVE_AI: the glasses start Live AI themselves. No answer.
- IN:WAKE_WORD: the glasses close the turn at once. No answer.
- IN:REPLY_MESSAGE and the cancel intents: the reply flow. See [Assistant-in-the-app](Assistant-in-the-app).
- Anything else: a model answer.

Confidence: from code. Fields 24 and 28 are from the desktop client's notes, not read by Visor.

## The answer

Visor builds the VARM by splicing strings into a template VARM. The glasses accepted that template once on the wire. Re-encoding the struct from scratch changes integer widths, and the glasses do not accept the result.

| VARM field | Meaning | Visor |
|---|---|---|
| 1.2.1 | transcript echo | spliced, or the answer text when the transcript is empty |
| 1.3[0].2.1 | answer text | spliced |
| 6 | streamingBackTts | true in the template, false for the glasses' own voice |
| 8 | interaction id | spliced |
| 13 | speakRequestVoiceId | spliced for the glasses' own voice |
| 14 | isUsingPartialResponseStreaming | false for the glasses' own voice |
| 7 | speakRequestText | not set. Measured to do nothing on the glasses' own voice |
| 16, 21, 24, 26, 27 | product domain, intent, expected template, fulfillment type, model name | kept from the template |

The intent in ev342 is the fixed string IN:GET_WEATHER. The glasses accepted it. Whether they use it for anything is unknown.

Confidence: verified for the template and field 6 true on streaming turns (desktop client, 2026-09-13). Fields 6 and 14 false on the glasses' own voice are verified 2026-10-11. Field 13 is in conflict, see Open questions.

### Streaming, the phone's voice

The default. The phone's text to speech writes a WAV. Visor resamples it to 48 kHz mono and encodes it with the platform Opus encoder at 32 kbit/s. Each packet's duration comes from its TOC byte. The stream header asks for audio encoding 1, which the glasses map to `audio/opus-demo`.

Audio goes out as messages of two packets each. Each packet is prefixed with its length as a little-endian u32. The sends are paced to real time, 40 ms per message.

Confidence: verified (desktop client, 2026-09-13, Visor daily). The Opus parameters are from code, [Voice.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Voice.kt).

### Non-streaming, the glasses' own voice

When the user chooses the glasses' voice, Visor sends the VARM with fields 6 and 14 false and no audio stream. Right after it Visor sends ev60 (MwaVoiceInteractionComplete) with the text:

- field 1: interaction id
- field 2: status 1000, which is success
- field 3: empty string
- field 4: fulfillment result, with field 1 the text, field 2 fulfillment type 1 (server), and fields 3, 4, 7 and 8 false. Field 8 is streamingBackTts.

The glasses then speak the text with their own text to speech, in the voice set on the glasses. Visor sends ev392 after it.

Confidence: verified 2026-10-11, Italian, glasses firmware 72387580077200100 (measured on hardware). The desktop client's notes say ev60 is a session teardown and not the answer. That is the older reading. Visor's measured use wins because it is newer and was tested on hardware.

Session turns (use case 7) never take this path. The glasses do not speak phone text on that path, so Visor streams its own voice there even when the glasses' voice is chosen. The English voice case is on [Assistant-voice-and-languages](Assistant-voice-and-languages).

## Silent faults

Each of these fails with no error and no status. The glasses take the turn and play nothing, or play only a chime.

1. A continuation audio message carries a bare DataX header, with no message type and no service tag. A tagged type 0 makes the glasses read a message of type zero, and only the first 40 ms ever decode. Visor sends continuations with no tags. Confidence: verified (desktop client, 2026-09-13).
2. The ev339 mirror must go out during the audio burst. The state change lands about 90 ms after the stream header. Mirroring after the stream ends is too late. Visor mirrors from the reader, so it runs during the burst. Confidence: verified.
3. The VARM goes after the first audio message and never before it. The desktop client's docs quote a type 0 capture for ev53. The code sends type 1010, and that is what the glasses accept. The code wins. Confidence: verified.
4. Field 1 of the stream header must be the stream id the glasses allocated in their type 5002. Without it the glasses drop the stream before they log anything. Confidence: verified.
5. An answer goes out only when both endpoints are registered. An answer sent earlier streams to nothing and marks the request done, so the retry is dropped. Confidence: verified (desktop client, 2026-09-13).
6. Every NetEvent writes field 4 (uncompressed size) as i64. An i32 makes the glasses discard the whole event. Confidence: verified.
7. Only one writer may use the socket. Each direction of the cipher keeps its own counter, and a second writer breaks every later frame without an error. Visor serializes sends with the link's lock. Confidence: from code.

## The 5005 diagnostic

The glasses report what they decoded in type 5005. The payload is text:

```
<stream-id>_<interaction-id>_<pcm-bytes>_<milliseconds>
```

The glasses decode 96 bytes of PCM per millisecond (48 kHz, mono, 16 bit). A complete answer shows pcm-bytes close to milliseconds times 96.

- pcm-bytes well below milliseconds times 96 means the first audio message only was decoded. That is fault 1 in the list above.
- Zero over zero means the glasses dropped the stream before decoding it. The usual causes are a missing field 1 in the header, or a VARM at the wrong message type.

Visor logs the decoded length and warns when it is more than 10 ms short. It stores the played milliseconds on the turn, in the diary. Confidence: verified (desktop client's notes, sample lines from hardware: a full 6.4 s answer decoded, and a 40 ms answer with one chunk decoded). Code: [Assistant.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Assistant.kt), `streamStatus`.

## Timing

| Interval | Value | Source |
|---|---|---|
| Wait for each registration answer | 4 s | code |
| Pause between resource messages | 30 ms | code |
| Pause between session announcement events | 20 ms | code |
| Re-register after the glasses close the channels | 2.5 s | code |
| Keep-alive while the model thinks | every 3 s, with 20000 in the body | code |
| Turn budget for the model | 16 s | code |
| Minimum model time when the budget is nearly spent | 6 s | code |
| Wait for the glasses' photo | 8 s | code |
| Grace for the glasses' own recognition before the phone answers | 1.2 s | code |
| Audio pacing | 40 ms per message of two 20 ms packets | code, verified |
| Glasses' window for an answer after ev57 | 20 s | code from the firmware notes |
| Canned error spoken after no answer | 20 s after an unanswered ev57 | firmware notes |

The turn budget sits under the glasses' 20 s window. The margin is for speech and streaming, which take time after the model answers.

Confidence: from code, except rows marked otherwise. The 20 s window and the canned error are from the desktop client's notes and the firmware.

## The canned error

When an ev57 gets no answer in time, the glasses speak a fixed line, "Open the Meta AI app on your phone to reconnect". The desktop client's notes say this is not a trust, pairing or transport failure. Visor answers every ev57 it can, so the line is seen only when the phone is slow or silent.

Confidence: inferred from the desktop client's notes and the firmware's text table.

## Attention states

The glasses report an attention state through the svc28 device state, field `assistant_attention`, type 2037. The values are UNKNOWN, IDLE, WAKE, LISTENING, PROCESSING, RESPONDING and LONG_RUNNING_SESSION_ACTIVATED. The diagram covers the five turn states.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> WAKE: wake word heard
    WAKE --> LISTENING: microphone open
    LISTENING --> PROCESSING: ev57 sent with the question
    PROCESSING --> RESPONDING: answer audio starts
    RESPONDING --> IDLE: stream ends
    LISTENING --> IDLE: no question
```

The app's own phase, `AssistantPhase`, has different names. [AssistantLight.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/metaai/AssistantLight.kt) treats the glasses' WAKE and LISTENING as the listening mood, PROCESSING as thinking, and RESPONDING as speaking. The phase names are kept apart because the phone's phases also cover OFF, WAITING and REGISTERING, which the glasses do not report.

Confidence: the names are from code ([Status.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/Status.kt)). The transitions are inferred from the mood mapping and from the order of events in the turn above.

## Open questions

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
