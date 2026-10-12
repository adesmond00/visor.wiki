This page covers the assistant as the phone app sees it: which model answers, what each question sends, how conversations are kept, how the phone hears, and the Meta AI screen. The glasses' side of a question, its events and audio stream, is on [Assistant-protocol](Assistant-protocol).

## Models and providers

Visor answers with one of two providers, chosen in Settings under Meta AI. The model calls live in [Brain.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Brain.kt). From code.

- Claude: `POST https://api.anthropic.com/v1/messages`, with the key in the `x-api-key` header. With no model picked, the code uses `claude-sonnet-5-5`.
- OpenAI-compatible: `POST <base URL>/chat/completions`. The base URL defaults to `https://api.openai.com/v1`. The key is optional, so a local server needs none.

Against an OpenAI-compatible server other than api.openai.com, Visor first adds `reasoning_effort: none`. A local reasoning model otherwise spends the whole answer thinking. If the server refuses the field with an error that names reasoning, Visor sends the request without it. From code. Unknown: which servers accept the field.

## Models

[Models.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Models.kt) lists the models the provider offers, newest first. From code.

- Claude: `GET /v1/models`, 1000 per page, following `after_id` until the list ends.
- OpenAI-compatible: `GET <base URL>/models`. A model without a creation time sorts at 0, so its place follows the server's order.
- A 401 or 403 answer means the key is refused. The list call doubles as the key check: opening the Meta AI settings runs it 350 ms after the key or provider changes.

The model sheet also takes a typed model ID that the provider does not list. The diary lines have a model of their own, set in the same settings. Empty means the answer model.

## What a question sends

Each answer is one request to the chosen provider. From code. A glasses answer sends:

1. A system prompt. It holds the fixed instructions for the glasses: one to three short sentences, no lists or markdown, the wearer's language, and that an attached image is what the camera sees now. Then come the phone's date and time and the glasses' language. The facts the assistant remembers follow, with their ids. A note says when a photo was expected and did not arrive. The wearer's own instructions from settings come last.
2. The earlier turns of the same conversation: each question and answer as plain text, up to the last 12.
3. The question as the glasses or the phone recognized it.
4. The photo, when there is one: a JPEG with its longest side at 1568 pixels, quality 85. Claude gets it as a base64 image block. OpenAI-compatible servers get it as a data URL.
5. The tool definitions: web search when turned on (Claude only, at most two searches), and `remember` and `forget`.

Nothing else goes into these requests. Other conversations, other days, contacts and notifications are not sent. The phone-app answers use a separate fixed prompt that asks for plain text, a few short paragraphs at most.

The output is capped at 400 tokens for a glasses answer and 900 for an answer in the app. A turn may run at most three rounds of tool calls.

Two smaller requests use the same provider:

- A confirmation sentence, such as "the reply was sent": 200 tokens, the sentence to say, and no earlier turns or photo. For a message reply, the sender's name is in this request.
- The day's lines: the day's questions and answers as text, marked by source, up to 300 tokens. No photo. Sent with the lines model.

Timing. The HTTP connect timeout is 5 s and the read timeout 45 s. A glasses answer has 16 s in total. The glasses hold the whole turn for 20 s, and speech and streaming need the rest. When the model fails or misses the budget, the glasses say a fixed sentence in English or Italian, and the turn records the problem. An app answer has 60 s.

If the glasses close the turn before the answer is ready, the answer is kept in the diary and marked too late. It is not spoken. From code.

## The diary

The diary is [Diary.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Diary.kt), created in [ConnectionModule.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/di/ConnectionModule.kt). Every question is kept on the phone until the wearer deletes it. From code. The files sit in the app's private storage, under `files/assistant`:

- `days/<date>.json`: the day's turns and its written lines.
- `photos/<turn id>.jpg`: the photo an answer was given with.
- `memories.json`: the facts the assistant remembers.

Each turn stores its id, its time, the question, the answer and any problem. It also stores three times: how long the model took, when the answer was sent, and how long the glasses reported as played. The rest is the photo path, the conversation id, the source (glasses, phone or Live AI), the Live view session, and the facts remembered in that answer.

Changes reach the disk 400 ms after they are made. Each file is written under a temporary name and renamed over the old one. Memories are saved at once. No code removes turns on a timer.

Deleting from the Meta AI page removes a turn, its conversation or its whole day. Undo stays for 5 s. After that the photos of the deleted turns are removed from disk, and the day's lines are written again.

Backups. The manifest sets `allowBackup` to false, so Android's own backup does not copy these files. Visor's settings backup keeps the assistant settings but not the API key. From code.

The API key is stored in the app's private shared preferences (`assistant`, key `api_key`), readable only by the app. Visor does not add encryption on top. From code.

An older layout is moved in on first start: the old turn file and its cached photos. Each old turn starts a new conversation after a gap of more than 10 minutes. From code.

## Conversations and the memory window

A conversation is a run of questions, each within the memory window of the one before. The window is 5, 10, 20 or 30 minutes, with 10 as the default. A new question joins the last conversation when it falls inside the window, and starts a new one otherwise. Live AI turns never join a conversation. From code.

The Meta AI composer shows which conversation a typed question will continue. A tap on that label lets it go. The action sheet's "Continue" on an older turn makes that turn's conversation the target. From code.

## On-phone recognition

The glasses recognize a "Hey Meta" question themselves and send the words as ev57. The follow-up after an answer stays on the glasses' microphone stream, which the glasses send to the phone as Opus audio at 16 kHz. Visor decodes it in [GlassesEars.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/GlassesEars.kt) and hands the audio to the phone's speech recognizer. Confidence: verified on hardware 2026-10-11, from the Visor notes on follow-ups.

For a turn, Visor waits 1.2 s for an ev57 that may still arrive. If none comes, and the words are more than a wake word, it waits for the stream to end (up to 10 s), adds 3 s, and answers. From code.

[SpeechModels.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/SpeechModels.kt) checks the phone's on-device model for the glasses' language at launch, and again when the glasses report a language. A missing model is downloaded by the phone. When picking a model, Visor takes the exact language tag, else another model of the same language, else the tag itself. From code.

Traps seen on the test phone, 2026-10-11:

- The standard recognizer returns error 9 while Visor is in the background, even with the microphone permission.
- The on-device recognizer needs the language model installed. Without it the call fails with error 12.
- Creating a second on-device recognizer while one listens gives error 11.

The phone's own hold-to-talk button is in [PhoneEars.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/metaai/PhoneEars.kt). It uses the on-device recognizer when the phone has one, and falls back to the standard recognizer when the language is missing (errors 12 and 13). Words appear as they come. Releasing the button sends them. Stopping waits up to 3 s for the final result. Sliding the finger away cancels. From code.

## Vision

[Vision.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Vision.kt) decides when a question gets a photo. From code. A photo is taken when the vision setting is on and one of these holds:

- The glasses flag that the question needs the camera. Three flags in the understanding carry this.
- The glasses already sent a photo for the question.
- The words match a list of look and see words, in English and Italian.

Visor looks for the photo in this order. First a photo that already arrived on svc53, then a photo inside the request. Last, a photo the glasses send after Visor asks for one, on svc53 or as an airship file. Visor asks only when the glasses have not taken a photo already. It waits 8 s for the file. If none arrives, the answer goes without one, and the model is told to say so briefly.

While a Live view runs, every question carries the Live view's current frame instead. From code.

Visor detects the image by its content. It takes a bare JPEG, a HEIC file, or an image found inside a larger file, and re-encodes it as a JPEG. The diary keeps the same image the model received.

Unknown: how reliably the glasses' flags match the questions that need a photo.

## Messaging

The reply path is in [MirrorListener.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/notify/MirrorListener.kt), the app's notification listener. It implements the core's `Messaging` interface. From code.

A reply goes through the reply action of the last announced notification that has a reply field. The sender's app receives the text, through the app's own Reply action.

- When the glasses heard the message text in the question, it is sent at once.
- When not, Visor asks the wearer what to reply, and waits 30 s for the next question. The cancel intents are IN:CANCEL, IN:NEVER_MIND, IN:STOP, IN:NEGATE_INTENT and IN:CANCEL_MESSAGE.
- If the notification has gone, the reply fails with "that notification is gone".

The result is spoken as a sentence the model writes. The model writes only that sentence, never the reply. Messaging needs notification access for Visor.

## The Meta AI screen

The screen is [MetaAiScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/metaai/MetaAiScreen.kt), with its view model [MetaAiModel.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/metaai/MetaAiModel.kt). From code. It shows the diary as a list, newest day first.

- Each day has its name, its written lines, a stack of up to four photos, and its conversations. The lines are written after the day's last conversation closes, or again after a deletion.
- A conversation is a run of exchanges. A Live AI session is one card with its length, its frames and its questions, and a tap opens the whole session in [LiveSessionScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/metaai/LiveSessionScreen.kt).
- The calendar sheet shows a month with the days that have entries. It also searches every question and answer, without regard to case.
- A long press on an exchange opens copy, share, ask again, continue, and delete. Share sends the text, with the photo when there is one.
- The memories screen lists what the assistant keeps, adds facts by hand, and forgets them with an Undo of 5 s.

The composer at the foot holds text, plus a round button that is the microphone while the field is empty. A question typed in the app is answered in the app only. It is not spoken on the glasses. From code.

The light at the top follows the assistant's state: resting, listening, thinking, speaking. A photo that is part of a recent question tints it for 2 min. From code, in [AssistantLight.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/metaai/AssistantLight.kt).

While the glasses speak, the answer appears word by word. It follows the glasses' own signal for when they start and stop responding. The pace comes from earlier answers, kept on the phone, and stays between 8 and 30 characters per second. App answers are typed out quickly. An answer older than 90 s is shown whole. From code.

## Settings

The settings screen is [AssistantSettings.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/AssistantSettings.kt), under Settings, Meta AI. From code. It holds:

- The assistant switch, the microphone permission, and a status line that names the current phase.
- The provider, the base URL (OpenAI-compatible only), the key, the model, and the lines model. The key is shown as its last four characters.
- The voice: the glasses' own voice, or the phone's voice.
- The vision switch, the web search switch (Claude only), and the memory window.
- The instructions, a free text added to the system prompt.
- A test button that asks "Say hello in one short sentence." through the same path as a real question.
- The memories page, and the glasses' own Meta AI settings.

The voice choice sets the path an answer takes. The glasses' own voice sends the text to the glasses, which speak it with their own voice, and no audio is sent. The phone's voice renders the text with the phone's text-to-speech in [Voice.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Voice.kt), resamples it to 48 kHz mono, encodes Opus packets, and streams them. From code. The voice the glasses use comes from the glasses' own assistant voice setting.

## Sequence from ev57 to the spoken answer

The diagram shows one glasses question, at app level. The steps below it are in [Assistant.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Assistant.kt). From code. The participant Model is the provider chosen in settings.

```mermaid
sequenceDiagram
    participant Glasses
    participant Phone
    participant Model
    Glasses->>Phone: "ev57 question, with transcript and intent"
    Phone->>Phone: Record the turn in the diary
    opt Visual question
        Phone->>Glasses: "ev73 image capture request"
        Glasses->>Phone: Photo on svc53 or airship
    end
    Phone->>Glasses: "ev392 keep alive, every 3 s while thinking"
    Phone->>Model: "System prompt, earlier turns, question, photo, tools"
    Model->>Phone: Answer text, and any remember or forget calls
    Phone->>Phone: Save the answer and its times
    Phone->>Glasses: "ev71, ev52, ev342, then ev53 and ev60 for glasses voice"
    Glasses->>Phone: "5005 stream status, milliseconds played"
    Phone->>Phone: Save the played time
```

1. The glasses send ev57 with the transcript, the intent and the visual context. Visor drops the intents that the glasses handle themselves, such as starting Live AI.
2. Visor records the turn with its conversation id.
3. For a visual question, Visor asks for a photo with ev73, then waits up to 8 s.
4. While the model thinks, Visor sends a keep-alive every 3 s.
5. The model answers. Its remember and forget calls run, up to three rounds.
6. The answer and its times are saved in the diary.
7. The answer is spoken by one of the two paths in the settings section. The glasses' own voice sends ev53 with no audio, then the text in ev60. The phone's voice sends the audio on the stream, then ev53 after its first audio message.
8. The glasses report how much audio they played. Visor saves that as the played time.

Confidence: from code. The wire detail, with the event numbers and the stream layout, is on [Assistant-protocol](Assistant-protocol).

## Open questions

- Which OpenAI-compatible servers accept `reasoning_effort: none`. Unknown.
- The memory window and the 12 earlier turns have not been measured against model cost or answer quality.
- Whether the glasses' visual flags match the questions that need a photo, across phrasings and languages. Unknown.
- The on-device recognition traps come from one phone, tested on 2026-10-11. Other phones are not checked.
- The word pacing of answers is learned from the glasses. Its accuracy for languages other than English and Italian is unknown.
- Whether the web search tool works on the current glasses' answer path. From code only.
