This page covers how the glasses speak Visor's answers, which voice and language they use, and how Visor installs a language pack from Meta. The wire basics of an answer are on [Assistant-protocol](Assistant-protocol), and the app side is on [Assistant-in-the-app](Assistant-in-the-app).

## Two ways to speak an answer

Visor speaks each answer in one of two ways. The choice is the "Glasses' own voice" switch in the assistant settings, read from `glassesVoice` in [AssistantConfig.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/AssistantConfig.kt). It is on by default.

1. Glasses' own voice. The glasses speak the sentence with their own text to speech, in the voice named by `assistant_voice_id`. No audio goes from the phone.
2. Phone voice. The phone's text to speech makes the sentence, encodes it as Opus, and streams it on s0 as the answer. This is the path when the switch is off, and on session turns (see below).

Confidence: the glasses' own voice path is verified on 2026-10-11 with the Italian pack and the voice it_IT.1. The streamed path matches what the official app sends, as observed on the wire. See [Assistant-protocol](Assistant-protocol#streaming-the-phones-voice).

## The glasses' own voice

Visor sends the glasses a non-streaming answer and then the text. The glasses speak the text with their own voice.

1. Visor gets the answer text from the model.
2. Visor sends the preamble on the message channel: ev71 with the interaction id, ev52 with the transcript, and ev342 with the intent. The intent is the constant `IN:GET_WEATHER` in the code.
3. Visor sends the VARM (ev53) with no audio on s0. Field 6 and field 14 are false.
4. Visor sends ev60 (MwaVoiceInteractionComplete) with status 1000 and the text in the fulfillment result.
5. Visor sends ev392 with a VoiceActionResponseMessage to keep the session alive.
6. The glasses speak the text with the voice in `assistant_voice_id`.

The code is in [`speakOnGlasses`](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Assistant.kt) and [`varm` and `interactionComplete`](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Oxide.kt).

The fields that matter on this path:

| Message | Field | Value | Meaning |
|---|---|---|---|
| ev53 VARM | 6 `streamingBackTts` | false | No audio stream follows |
| ev53 VARM | 14 `isUsingPartialResponseStreaming` | false | No partial streaming |
| ev53 VARM | 13 `speakRequestVoiceId` | the voice id | Written by the code, see open questions |
| ev60 | 1 | interaction id | The turn |
| ev60 | 2 | 1000 | Status, success |
| ev60 | 4 `fulfillmentResult` field 1 | the text | `ttsMessage`, what the glasses speak |
| ev60 | 4 field 2 | 1 | Fulfillment type, server |
| ev60 | 4 field 8 | false | `streamingBackTts` |

The code also writes fields 3, 4 and 7 of the fulfillment result as false. The notes name only field 8 as needed.

The desktop client's notes describe ev60 as a session teardown, not the answer ([Assistant-events](Assistant-events)). On this path it carries the text.

Sequence of a spoken answer on the glasses' own voice:

```mermaid
sequenceDiagram
    participant Glasses
    participant Phone
    participant Model
    Glasses->>Phone: ev57 question
    Phone->>Model: question and picture if any
    Model-->>Phone: answer text
    Phone->>Glasses: ev71, ev52, ev342 preamble
    Phone->>Glasses: ev53 VARM, no audio stream
    Phone->>Glasses: ev60 with ttsMessage
    Phone->>Glasses: ev392 keep alive
    Glasses->>Glasses: speak ttsMessage in assistant_voice_id
```

The glasses have 20 seconds to get an answer. Visor gives the model 16 seconds and sends ev392 every 3 seconds while it waits.

Confidence: verified on 2026-10-11 (the glasses read the text in the Italian voice it_IT.1). The field list is from the code and the notes.

## Phone voice

When the switch is off, or the turn is a session turn, the phone speaks. The steps are in [Voice.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Voice.kt):

1. The phone's text to speech writes a WAV file in the app cache. The wait is 15 seconds at most.
2. The WAV is mixed to mono and resampled to 48 kHz.
3. The platform Opus encoder makes 32 kbit/s mono packets. Each packet's duration comes from its TOC byte.
4. The answer goes out as the protocol describes. ev71, ev52, ev342 and ev388 come first, then the stream header and the first two packets in a type 5003 message. The VARM follows, then the rest of the packets as bare frames paced in real time. The type 6000 end, ev389 and ev392 close it.

Confidence: from code. The packet order is the one on [Assistant-protocol](Assistant-protocol#one-hey-meta-turn).

## English and the session path

English turns can come on a different path. The glasses call it the session path, and Meta's flag for it is `wearables_ai_phone_call.session_centric_air_infra`. The code calls it SCI in comments.

- On the session path, a StartInteraction with use case 7 opens the turn. The code sets `sessionTurn` for it, and the phone voice is used for that turn, whatever the switch says.
- On the session path the glasses do not speak text that the phone sends. The VARM ends the turn with no speech.
- The flag decides the path. It is on for these glasses, and English is eligible.

Visor turns the flag off in [OwnVoice.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/language/OwnVoice.kt). On each connection with the glasses' own voice on, the app:

1. Waits 20 seconds after the link is ready.
2. Reads the glasses' configuration once, from a bug report, if it was never read.
3. If the flag is true, writes it false, and waits up to 2 minutes for the write.
4. Restarts the glasses' assistant. It moves `live_caption_voice_id` to another value and back after 1.5 seconds. The assistant reads its MobileConfig again when it starts.

Confidence: verified on 2026-10-11. English answers came as use case 0 and the glasses read them in en_US.63 after the flag was written false. The restart by caption voice was verified both ways on the glasses. A Meta configuration sync or a restore can set the flag back to true.

## Voice ids and the language prefix

`assistant_voice_id` names the voice and its language. The language is the part before the dot, so `it_IT.1` is Italian. [`languageOfVoice`](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/language/GlassesLanguages.kt) reads it that way, and drops a `3p_` prefix for display. Visor does not offer third-party voices. The notes say they drop notification announcements.

The glasses report their assistant language in message type 1026. [Assistant.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Assistant.kt) takes that language for the model's answer, the on-phone speech model, and the fallback sentences. The phone's own language is not used for the glasses.

The languages in the app, with the voices Meta offers for each:

| Locale | Pack suffix | Default voice | Voices in the app |
|---|---|---|---|
| en_US | built in | en_US.mai_01 | mai_01, mai_03, 60, pf06, 63, pf02, 61, 62 |
| it_IT | it_it | it_IT.1 | it_IT.0, it_IT.1, it_IT.2 |
| en_GB | en_gb | en_GB.1 | en_GB.0, en_GB.1 |
| en_AU | en_au | en_AU.0 | en_AU.0, en_AU.1 |
| en_IN | en_in | en_IN.1 | en_IN.1, en_IN.3 |
| fr_FR | fr_fr | fr_FR.0 | fr_FR.0, fr_FR.1 |
| de_DE | de_de | de_DE.0 | de_DE.0, de_DE.1 |
| es_ES | es_es | es_ES.2 | es_ES.3, es_ES.2, es_ES.4 |
| es_US | es_us | es_US.2 | es_US.2, es_US.1 |
| pt_BR | pt_br | pt_BR.1 | pt_BR.1 to pt_BR.4 |
| nl_NL | nl_nl | nl_NL.0 | nl_NL.0, nl_NL.2 |
| tr_TR | tr_tr | tr_TR.0 | tr_TR.0 |
| hi_IN | hi_in | hi_IN.5 | hi_IN.5 |
| ja_JP | ja_jp | ja_JP.0 | ja_JP.0, ja_JP.1 |
| ko_KR | ko_kr | ko_KR.0 | ko_KR.0, ko_KR.1 |
| zh_CN | zh_cn | zh_CN.0 | zh_CN.0, zh_CN.1 |

The list is from [GlassesLanguages.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/language/GlassesLanguages.kt). The voice ids were read from the Meta AI app's voice table. The code lists only the languages Meta has a pack for, and the built-in one.

Confidence: from code. The voice ids for Italian and the Italian default are verified on the glasses.

## Language packs from Meta

A language pack holds the speech recognition and voices for one language. Visor fetches it from Meta with the user's login and sends it to the glasses. The steps are in [LanguageInstaller.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/language/LanguageInstaller.kt).

1. Visor reads the firmware version and device type from the glasses' build string.
2. Visor asks Meta with FetchConstellationFeatureUpdates on `ar-genai.graph.meta.com`. The request names the device type, the serial, the firmware version and the feature `com.meta.constellation.feature.air.language_<suffix>`. The login's AR token goes in the authorization header. The code is in [LanguagePacks.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/language/LanguagePacks.kt).
3. Meta answers with the file URL, the size, the resource name and version, and a SHA-256 checksum.
4. The phone downloads the zip into app files. A cut download resumes with a Range request. The phone needs the size plus 50 MB free.
5. The phone checks the SHA-256. A mismatch deletes the file and fails the install.
6. The phone sends the zip to the glasses over Wi-Fi Direct as an airship transfer in namespace `language_resource`. The file name uses underscores, for example `it_language_resource.zip`.
7. The phone marks the language installed, deletes the zip and writes `assistant_voice_id` to the language's default voice.
8. The glasses unpack the pack. A language switch restarts their assistant, which closes Visor's channels. Visor registers again after 2.5 seconds.

Sequence of a language pack install:

```mermaid
sequenceDiagram
    participant Phone
    participant Meta
    participant Glasses
    Phone->>Meta: FetchConstellationFeatureUpdates with device, firmware, feature
    Meta-->>Phone: file URL, size, resource name, SHA-256
    Phone->>Meta: download zip, resume with Range if cut
    Meta-->>Phone: zip bytes
    Phone->>Phone: check SHA-256
    Phone->>Glasses: airship language_resource over Wi-Fi Direct
    Phone->>Glasses: write assistant_voice_id to the default voice
    Glasses->>Glasses: unpack pack and restart assistant
    Glasses-->>Phone: assistant language 1026 on next start
```

Confidence: the fetch, the airship namespace and the Italian install were verified on 2026-10-11 with a debug push over Wi-Fi Direct. The zip of about 187 MB took 160 seconds at chunk size 1024. The in-app install path is from code and is not yet seen on hardware.

## The Italian pack

The Italian pack is feature suffix `it_it`, and its default voice is it_IT.1, "Midrange, energetic". The other Italian voices are it_IT.0 and it_IT.2.

- Verified on 2026-10-11: with it_IT.1 the glasses report Italian in message 1026, read notifications in Italian, and recognize Italian questions on the glasses.
- Verified on 2026-10-11: the glasses speak Visor's Italian answers in it_IT.1 with the own-voice path.
- From code: the glasses frame Italian questions on s0 differently from English ones. See [Assistant-follow-ups-and-photos](Assistant-follow-ups-and-photos#the-audio-framing-on-s0).
- From code: Italian fallback sentences are used when the assistant language is Italian and a model is missing or fails.

## What the app shows

The language screen is [LanguageScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/language/LanguageScreen.kt). From code, it shows:

- An "in use" row with the language's own name and the current voice.
- The voices of that language. Tapping one writes `assistant_voice_id`. The row waits until the glasses show the new value.
- A note that the glasses kept the old language when they refused the change.
- The other languages, installed ones first, with the pack size from Meta. English shows "Built in".
- A progress card for each install with the steps asking, downloading, sending and switching, then a done or failed message with the reason.

The assistant settings show the glasses' voice switch, "Glasses' own voice", with the phone voice as the other choice. The event log shows lines that start with "Language:" and "Own voice:".

Confidence: from code.

## Open questions

- The code writes VARM field 13 `speakRequestVoiceId` on the glasses' own voice path. The notes say field 13 has no effect and the glasses use `assistant_voice_id`. Which one is current is not known.
- Whether fields 3, 4 and 7 of the fulfillment result in ev60 are needed is unknown.
- The in-app pack install has not been seen on hardware. Only the debug push over Wi-Fi Direct is verified.
- The desktop client's protocol notes say the non-streaming path was not verified. Later notes from 2026-10-11 verify it. The code follows the later notes.
- The pack notes list Spanish as one pack shared by Spain and the US. The code has two pack suffixes, `es_es` and `es_us`. The code is newer, so it is taken here. Which one Meta serves for each is not confirmed.
- The English default in `settings.tsv` is en_US.58, and the language list's English default is en_US.mai_01. Which one a fresh glasses holds is not checked here.
- The session path is on for these glasses. Whether it is on for other locales, such as Italian, is not known.
