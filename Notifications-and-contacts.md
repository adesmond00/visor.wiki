Visor mirrors the phone's notifications to the glasses over DataX service 46. It also keeps the glasses' contact list in step with the phone's address book. This page covers the messages, how the glasses name a sender, the contact sync, which apps Visor mirrors, and what the glasses do with them.

## The notification channel

Service 46 (`sg_wearable_notification`) carries the phone's notifications. Visor sends one message type only: type 1, `MT_UPSERT_CHUNK`. Visor does not send a removal, and it does not read the glasses' replies (type 2 and type 1027). No handler for a notification removed on the phone was found in the code.

Each type 1 message holds a ChunkEnvelope:

| Field | Type | Holds |
| --- | --- | --- |
| 1 | string | Random UUID |
| 2 | varint | Index, always 0 |
| 3 | varint | Final flag, always 1 |
| 4 | bytes | NotificationData |

The NotificationData holds:

| Field | Holds |
| --- | --- |
| 1 | Notification key from the phone |
| 2 | NotificationType: 1 incoming message, 7 apps, 14 mirrored |
| 3, 4 | Title and text |
| 5 | Package name |
| 7 | Post time: seconds (field 1) and nanoseconds (field 2) |
| 8 | Actions, each with a name (field 1) and an index (field 2) |
| 9 | App icon, a 32 by 32 PNG |
| 10 | Importance |
| 11 | Push id, a UUID |
| 12 | Chat extras for providers 1, 2 and 4 |
| 13 | Native extras for providers 3 and 7 |
| 14 | Mirrored extras for type 14: app name, flags, category, key, channel |
| 16 | NotificationProvider |
| 20 | UUID, the same as field 11 |
| 22 | Presentation, always 0 |

The NotificationProvider values are 1 Messenger, 2 WhatsApp, 3 native, 4 Instagram, 7 SMS and 8 mirrored. Visor's code also lists 9 as system. The notes list 9 as Facebook. See the open questions.

Confidence: from code. The field numbers come from the Meta AI app and the glasses' notification protos, as the working notes record them.

The media provider value goes through the settings channel, not through service 46. It is the setting `current_media_provider`, which Visor writes. It holds the package of the first media session that is playing. It is empty when none plays, and `no_notification_access` when Visor's listener is not connected. Settings writes are described on [Settings-and-RLDrive](Settings-and-RLDrive).

Confidence: from code.

## How the glasses name a sender

The glasses take a chat sender's name from the thread name, not from the sender field. For WhatsApp, Messenger and Instagram, that is field 14 of the chat extras (field 12 of NotificationData). For SMS and native messages, it is field 8 of the native extras (field 13 of NotificationData).

For a direct chat Visor sets the thread name to the sender's name. For a group it sets the group name. Field 12 holds the sender id, such as a WhatsApp id or a phone number, and field 13 holds the sender.

Without a thread name the glasses say "Unknown contact", even when the sender is in their contacts. The glasses look up the thread name among their contacts, and say "Unknown contact" when the lookup fails. Read from the firmware.

Observed on the glasses on 2026-10-10. Confidence: verified (2026-10-10) for the "Unknown contact" result. From code for the lookup.

## Contacts

Visor copies the phone's contacts into the glasses' `contacts_native` namespace over RLDrive (service 33). The working notes say the glasses build their voice name model from that list right after the sync.

Each object has the type `contact`. Its uri is the Android contact id. Its data is a FlexBuffers map with these keys: `name`, `nicknames`, `relationship`, `phoneNumbers`, `contactType`, `isFavorite`, `profilePictureUri`, `shareableEncryptedChatID`, `scoreSharedAt`, `isE2EE` and `groupParticipants`. Visor writes empty values for the keys it does not fill from the phone.

`phoneNumbers` holds one entry per number: type code, calling code, label and number, separated by commas, with the entries joined by semicolons. The type codes are 0 work, 1 home, 2 mobile and 3 other. The calling code comes from the number's prefix. Visor knows the one-digit codes 1 and 7, and the two-digit codes that are in its list. Other codes have three digits.

The sync runs when the glasses become ready, 10 seconds after the link is up. It also runs 5 seconds after the phone's contacts change. Each run:

1. Reads the phone's contact rows with a contact id, a name and a normalized number.
2. Reads the glasses' current `contacts_native` objects over RLDrive, in a round 0 request.
3. Compares each object's data with the copy the glasses hold.
4. Sends the changed objects and a tombstone (deleted flag) for each removed contact, in batches of 100.

Confidence: from code. The glasses' use of the list is read from the firmware, and the name model is in the working notes of 2026-10-10.

### The 1 KB chunking

An RLDrive message whose SyncMessage data is over 1024 bytes goes out as slices. Each slice is a CHUNKED_SYNC_MESSAGE (type 5):

| Field | Holds |
| --- | --- |
| 1 | Type 5 |
| 2 | One slice of the SyncMessage bytes, at most 1024 |
| 5 | Id shared by the slices, a random UUID |
| 6 | Namespace |
| 7 | Total number of slices |
| 8 | Index of this slice, from 0 |

Visor's `chunks` splits the message. `RlDriveResponder` puts the slices back together by id before it decodes them. Without the split, the glasses drop the message silently. See [Settings-and-RLDrive](Settings-and-RLDrive).

Confidence: from code. Verified (2026-10-10) for the silent drop, from the working notes.

## Service 1023 is telemetry

Service 1023 (`nabu`) carries telemetry events that the Meta app forwards to Meta. Visor does not read or send it. The constant 1023 in Visor's assistant code is a message type on service 15, not this service.

Confidence: from code for the Meta app's role, read from the Meta app. No use of service 1023 was found in the Visor code.

## Which notifications go to the glasses

Four classes in `app/.../notify/` decide what goes out:

- [MirrorListener.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/notify/MirrorListener.kt): the notification listener. It gets each posted notification and sends it.
- [NotifyChoice.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/notify/NotifyChoice.kt): the master switch. It is on unless the person turns it off.
- [NotifyApps.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/notify/NotifyApps.kt): the apps the person has muted. Every other app is heard from its first notification. It also records when each app last posted something the glasses would take. It writes at most once a minute per app, to list the busy apps first.
- [PhoneContacts.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/notify/PhoneContacts.kt): the contact sync described above.

The listener sends a notification when all these hold:

1. It is not from Visor, from the system UI or from the Android system.
2. It is not ongoing, and it is not a group summary.
3. It has a title or text.
4. Its importance is at least default.
5. It is not from the default SMS app or the default dialer. Their messages and calls reach the glasses over Bluetooth already, the code says.
6. The master switch is on, the glasses are ready, and the app is not muted.

The chat apps take another path. WhatsApp (`com.whatsapp`, `com.whatsapp.w4b`) is provider 2, Messenger (`com.facebook.orca`, `com.facebook.mlite`) is provider 1, and Instagram (`com.instagram.android`) is provider 4. For these Visor reads the newest message from the notification's messaging style, and sends it as an incoming message (type 1) with the chat extras. Other apps go as mirrored notifications (type 14, provider 8).

For a chat message, Visor also keeps the app's own reply action. A reply from the glasses fills that action's reply field on the phone. Confidence: from code.

### Held while the assistant talks

A notification that arrives while the assistant is talking is held, not sent. The assistant counts as talking when Visor's assistant is thinking or speaking, or when Live AI runs. It also counts when the glasses report an attention state: WAKE, LISTENING, PROCESSING, RESPONDING or LONG_RUNNING_SESSION_ACTIVATED. Visor keeps the newest notification per key. It sends the held ones 1.5 seconds after the talk ends, or after 120 seconds at most.

Confidence: from code.

```mermaid
flowchart TD
    A["Phone posts a notification"] --> B{"Passes wanted(), not muted, master switch on?"}
    B -->|no| X["Dropped"]
    B -->|yes| C{"Chat app?"}
    C -->|yes| D["Incoming message, type 1, provider 1, 2 or 4"]
    C -->|no| E["Mirrored, type 14, provider 8"]
    D --> F{"Glasses talking?"}
    E --> F
    F -->|yes| G["Held per key, sent after quiet"]
    F -->|no| H["svc46 type 1 to the glasses"]
    G --> H
```

## From a notification to the glasses speaking it

The next diagram follows one chat message. The glasses speak it only when their own announcer is set to read messages from that provider. Visor does not set that setting. See the open questions.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Phone->>Phone: App posts a notification, MirrorListener checks it
    Phone->>Phone: Chat app, so read the newest message and its sender
    alt Glasses are talking
        Phone->>Phone: Hold the notification until quiet, at most 120 s
    end
    Phone->>Glasses: svc46 type 1, ChunkEnvelope with NotificationData
    Glasses->>Glasses: Name the sender from the thread name, field 14
    Glasses->>Glasses: Announcer speaks the message in their own voice
```

Confidence: verified (2026-10-10) for the spoken sender name and the "Unknown contact" result. Inferred for the order of the steps on the glasses' side.

## What the glasses do with the messages

- Notifications of type 14 are accepted by the glasses but not spoken on firmware 70523680060800100. The working notes saw this on 2026-10-10. Confidence: verified (2026-10-10).
- The glasses speak chat messages only from providers their announcer has enabled. The notes read this from the firmware, and Visor does not write that setting. No write of the comms provider settings was found in the code.
- The notes also found a firmware mode that drops announcements, tied to the setting `assistant_detailed_logging_enabled`. With that setting false the glasses announced WhatsApp and Messenger messages on 2026-10-10. Visor does not write that setting either.

Confidence: verified (2026-10-10) for the observations. From code for the absence of the writes.

Visor does not read notifications aloud on the phone. The glasses' own announcer is the only speaker.

Confidence: from code. The notify package has no speech output.

## Open questions

- What the glasses do with a removal (type 1022), and what their replies (type 2 and type 1027) carry. Visor sends no removal and reads no reply.
- The provider 9. Visor's code says system, the notes say Facebook. Unknown which is right.
- The glasses' per-app mirroring setting (`sg_allow_mirrored_notifications`, `mirrored_notification_app_settings`) is not written by Visor. Whether a fresh install mirrors anything depends on the glasses' defaults. Unknown.
- Whether the glasses announce type 14 notifications on other firmware. Not tested.
- Whether the glasses' announcer needs settings Visor does not write before it speaks chat messages. Unknown for a glasses with default settings.
- The chunk index. Visor writes index 0 explicitly on the first slice, and the glasses' own first slice carries no index. Whether the glasses accept the explicit 0 is not recorded.
- Which fields the glasses use for the sender beyond the thread name. Not tested.
- Contacts for WhatsApp, Messenger and Instagram. Visor syncs only `contacts_native`. Whether the glasses need the other namespaces for those senders is unknown.
- The `wanted()` rule that skips the SMS app and the dialer depends on the phone's defaults. Not tested on a phone where those are other apps.
