The glasses keep their settings in two services. svc31 takes writes and answers with an ack that carries no information. svc33, RLDrive, holds the values and returns them on a sync. Visor writes most settings on svc31, writes the rest into RLDrive, and reads everything from RLDrive.

## Two services, two jobs

| Service | Visor uses it for | Messages | Notes |
|---|---|---|---|
| svc31 `smartglasses_settings` | writes only | type 2 SettingsSyncData (phone to glasses), type 3 SettingsAck (glasses to phone) | Any other type gets 0xD001. Sixteen types were swept on hardware, all answered 0xD001. |
| svc33 `rl_drive` | reads, and writes for keys without a working svc31 field | type 1 SYNC_MESSAGE, type 5 CHUNKED_SYNC_MESSAGE | The setting key is the object uri. The value is the object data, as text. |

Confidence: verified on build 70523680060800100, measured 2026-09-15 and 2026-09-16.

The dispatcher returns 0xD001 for two different faults. One is an unknown message type. The other is a type 2 body that does not parse. A 0xD001 reply alone does not say which one happened.

## svc31 writes: the ack proves nothing

Every SettingsAck on hardware carries status 2 (SUCCESS). The status is a literal in the firmware, set on the one send path. It means the glasses parsed the message. It does not mean the value was applied. Visor therefore checks every write by reading the value back on svc33.

Confidence: verified (every ack seen on hardware was SUCCESS, including for keys the glasses dropped). The literal is read from the firmware.

### The SettingsSyncData body

Each write carries one field. The field number is the setting id. The wire type depends on the setting kind in [settings.tsv](https://github.com/macedonga/visor/blob/main/core/settings/src/main/resources/com/macedonga/visor/core/settings/settings.tsv).

| Kind | Wire encoding | Note |
|---|---|---|
| bool | varint, 1 or 0 | Some bool-looking toggles are int-kind in the table. Those take 1 or 0 as well. |
| int | varint, unsigned | A negative value goes out as the ten-byte two's complement form. |
| str | length-delimited UTF-8 | |
| float | fixed64 (wire type 1), little-endian double | fixed32 is dropped by the glasses. |

The field numbers come from the Meta AI app's SettingsSyncData class. The firmware has no descriptor for them.

Confidence: from code for the encoding ([GlassesSettings.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/GlassesSettings.kt), `encodeWrite`). The float rule was verified on hardware on 2026-10-10.

### Which fields svc31 applies

The `parsed` column of settings.tsv marks the keys this firmware's settings service has a handler for. The column flags 174 keys. The desktop client's notes list 140 keys for build 70523680060800100. The 2026-10-10 flip test ran on build 72387580077200100.

- A write to a parsed field is applied. Some parsed fields, such as `current_media_provider`, keep the old value over svc31 and take the new one over RLDrive.
- A write to a field the firmware does not parse is acked SUCCESS and dropped. Two unparsed keys tried on hardware stored nothing in any namespace, measured 2026-09-17.
- The parsed list is not a guarantee in the other direction. `live_notes_user_consented` is not on it and is stored.

Confidence: verified for the examples above. The 174 count is from code. The settings.tsv table is the one this app ships, so it wins over the notes.

## Keys without a usable svc31 field: RLDrive kv objects

A key with no field, or with `parsed` unset, is written into RLDrive. Visor adds a kv object to round 2 of a sync of that key's namespace. The object carries Visor's own writer id and a version one step past the last one seen.

The read-back that follows shows the object stored. The sources do not show whether the settings service applies the object while the glasses run. The writer id is a fixed UUID constant in [RlDrive.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/RlDrive.kt).

Confidence: stored and read back on the glasses, verified on 2026-10-09 and 2026-10-10. Applied live: unknown.

## Namespaces

Each setting lives in one namespace. settings.tsv names it in column five. Two namespaces are scoped by the device uuid from svc100. The scoped name is `<device-uuid>@<namespace>`. Asking for the bare name of a scoped namespace reads an empty one.

| Namespace on the glasses | Scoped | What is in it |
|---|---|---|
| `<device-uuid>@individual_device_settings` | yes | Most settings. |
| `<device-uuid>@individual_device_sensitive_settings` | yes | `companion_phone_numbers`. |
| `local_device_settings` | no | Screen brightness, do not disturb, onboarding status and the thermal flags. |
| `shared_settings_namespace_1` | no | Cloud updates and some autocapture settings. |

Visor reads all four namespaces on every full read. When the device uuid is empty it reads only the two bare ones.

Asking for a namespace that does not exist creates it on the glasses, empty. An early version of the desktop client created four such namespaces on hardware, measured 2026-09-15.

Confidence: from code for the four names. The scoping and the create-on-ask behavior are verified on hardware (2026-09-15 and 2026-09-17, desktop client).

## The sync rounds

A sync runs on one channel. Visor opens one request per namespace, each with its own request id. The glasses tie every reply to its request through field 18.

1. Round 0, phone: the versions the phone holds, per writer and per type. On a full read the phone declares nothing and asks for everything.
2. Round 1, glasses: their versions, and every object newer than what the phone declared.
3. Round 2, phone: their versions echoed back, plus any objects to push. Visor sends this round in every case.
4. Round 3, glasses: `terminated` set to 1.

A phone that stops after round 1 leaves the sync open on the glasses side. Round 2 costs one message and closes it.

Confidence: verified on hardware, measured 2026-09-16. Four namespaces finish in about 0.2 to 0.4 s with no waiting between them. The 15 to 30 s reads of an early version were a bug, not a property of the glasses.

### Message fields

| Message | Field | Meaning |
|---|---|---|
| RLDriveMessage | 1 | type: 1 whole, 5 chunk |
| | 2 | data: a serialized SyncMessage |
| | 4 | uncompressed size |
| | 5 | chunk id |
| | 6 | namespace |
| | 7 | total chunks |
| | 8 | chunk index |
| SyncMessage | 16 | TypeData, repeated |
| | 17 | round |
| | 18 | request id |
| | 19 | api version, 1 |
| | 20 | namespace |
| | 21 | from peer id |
| | 22 | terminated |
| TypeData | 11 | version entry: field 1 writer id, field 2 counter |
| | 12 | typename: `kv`, `sync_metadata` or `media` |
| | 13 | InternalObject |
| InternalObject | 6 | RLDriveObject |
| | 7 | version of the object |
| RLDriveObject | 1 | uri, which is the setting key for a kv object |
| | 2 | type |
| | 3 | data, which is the value as text |
| | 8 | deleted |

Confidence: from code ([RlDrive.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/RlDrive.kt)), verified on hardware.

### Only set values are stored

A read returns only the keys somebody has set. Every other key takes the default from the firmware schema. The current value is the schema default, overlaid with the kv object when one exists. Only the second kind survives a factory reset.

Visor keeps the two apart in `SettingsState.stored`. Its `value` function falls back to the default from settings.tsv.

Confidence: verified on hardware, 2026-09-17. The default values come from an older firmware image, so a default shown for a never-set key may be stale.

### Replicas and versions

RLDrive replicates each namespace between writers. Every writer id keeps a counter per type. A phone that only reads declares its own writer at version 0. A phone that pushes counts its writer up by one for each object it adds. A push therefore looks to the glasses like another replica of the namespace.

Confidence: verified on hardware, 2026-09-16 and 2026-10-09.

### Deltas

A sync that declares the versions seen last time asks only for what changed. An unchanged namespace answers round 1 with no objects. After a write, the answer holds the one object that moved. Visor keeps the versions from the previous read and declares them on every later read.

The glasses never start a sync. Two 30 s holds after a svc31 write, with completed syncs behind them, showed nothing on svc33. Every read starts on the phone.

Confidence: verified on hardware, 2026-09-16.

### Chunking above one kilobyte

A reply over about 1024 bytes of SyncMessage comes in pieces. Each piece is a CHUNKED_SYNC_MESSAGE, type 5. The pieces share a chunk id in field 5, count themselves in field 7, and number themselves in field 8. The pieces are slices of one serialized SyncMessage, not messages of their own.

The individual namespace answers round 0 with 2846 bytes in three chunks. An early reader parsed chunk 0 as a whole message, found no complete TypeData, and reported the namespace empty. Every write to that namespace then read back as unchanged, although the glasses had applied it. The reader reassembles by chunk id before it decodes. Visor does the same in `RlDriveResponder`.

Visor also splits its own round 2 bodies over 1024 bytes into chunks. It writes the index as 0 on the first chunk. The glasses leave the index out there.

Confidence: verified for the glasses' replies (2026-09-17). The outgoing path is unknown on hardware.

## Reading a write back

A write is settled only by a read. Visor keeps each written key as pending, with the value it asked for. After every sync, a pending key is settled when the stored value means the same thing. The comparison depends on the kind. Bool compares as true or false. Int compares as a long. Float compares as a double. Text compares as text.

A pending key that is still unsettled three seconds after its write is marked kept. Visor shows the kept state and retries the write once through RLDrive, when the key went out on svc31.

Refused writes return false before anything goes out. That happens when the link is not ready, the key is unknown or read-only, or the value does not encode.

Confidence: from code ([GlassesSettings.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/GlassesSettings.kt)). The read-back timing was verified on hardware on 2026-09-17, when a write showed as changed within 0.6 s of the click.

### Timing

| Event | Delay | Confidence |
|---|---|---|
| Link ready to full read | at once | from code |
| svc31 ack to delta read | at once | from code |
| svc31 write to fallback read | 3.5 s | from code |
| svc31 write to kept mark | 3 s | from code |
| RLDrive push to read | 1 s | from code |
| Read timeout | 8 s | from code |
| svc31 write to read back as changed | under 0.6 s | verified 2026-09-17, desktop client |

## Sequence of a settings read

The phone opens the sync on svc33. Each namespace is declared, answered and closed on the same channel. The read in Visor starts at every link ready, after every svc31 ack, and when the user asks for it.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Phone->>Glasses: "svc33 round 0 per namespace, versions declared"
    Glasses-->>Phone: "svc33 round 1, their versions and newer objects"
    Phone->>Glasses: "svc33 round 2, versions echoed and pushes"
    Glasses-->>Phone: "svc33 round 3, terminated 1"
```

## Sequence of a settings write on svc31

A write to a parsed field goes out on svc31. The ack starts a delta read on svc33. The changed value comes back in that read, and the glasses have no further step to take.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Phone->>Glasses: "svc31 type 2, field N holds the value"
    Glasses-->>Phone: "svc31 type 3, status 2 always"
    Phone->>Glasses: "svc33 delta read, rounds 0 to 3"
    Glasses-->>Phone: "svc33 objects, the written key among them"
```

## How Visor routes a write

Visor sends a write through one of two paths. The flowchart shows the routing and the check that follows.

```mermaid
flowchart TD
    A["write(key, value)"] --> B{"In catalogue and writable?"}
    B -->|no| C["Refused, nothing sent"]
    B -->|yes| D{"Parsed svc31 field?"}
    D -->|no| E["RLDrive kv object in round 2<br/>namespace from settings.tsv"]
    D -->|yes| F["svc31 type 2 with the field"]
    F --> G["Delta read after the ack, or at 3.5 s"]
    E --> H["Read at 1 s"]
    G --> I{"Stored equals wanted?"}
    H --> I
    I -->|yes| J["Settled"]
    I -->|no, after 3 s| K["Kept, one RLDrive retry for svc31 keys"]
```

Confidence: from code ([GlassesSettings.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/GlassesSettings.kt), `write` and `writeDrive`). Contacts use other RLDrive namespaces through the same sync, see [Notifications-and-contacts](Notifications-and-contacts).

## Open questions

- Whether the settings service applies a kv object pushed into RLDrive while the glasses run. Stored and read back is verified. Applied is unknown.
- Whether the glasses accept outgoing chunked round 2 messages. Visor writes index 0 on the first chunk, and the glasses leave it out. Unknown on hardware.
- `writeDrive` falls back to the bare `individual_device_settings` name when the device uuid is empty. The bare name creates an empty namespace on the glasses. The fallback is in code. Its effect on hardware is not checked.
- The desktop client's notes say the phone reads a delta every 30 s on a held link. Visor has no such timer. Visor's code wins over the notes, so it reads on connect, after acks and after writes only.
- The desktop client's notes name three namespaces. Its code and Visor read four, because the sensitive namespace appeared in build 70523680060800100. The code wins.
- The parsed list has 140 keys in the desktop client and 174 in settings.tsv, on two different builds. Which build the 174 count came from is not recorded in the code.
- Whether any svc31 write gets a non-SUCCESS ack. None seen on hardware, and the ack is a fixed literal in the firmware.
- Whether the kept retry through RLDrive helps for every key it is used on. Verified only for a few keys.
- Restore writes the schema default, which may be stale for the current build. See [Settings-catalogue](Settings-catalogue) for the defaults Visor shows.
