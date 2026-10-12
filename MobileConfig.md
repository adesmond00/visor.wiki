MobileConfig is the table of Meta's server-side switches and parameters that the glasses read. This page covers what the table holds, how Meta's app keeps it current, how Visor reads and writes it, and which switches Visor sets.

## What MobileConfig holds

MobileConfig holds feature flags and parameters for the glasses. Each param has a dotted name, such as `assistant_on_sn.follow_up_inactive_earcon_enabled`, a type and a slot. The four types are bool (type 1), int64 (type 2), string (type 3) and double (type 4). Each param is either sessionless or sessioned, and the two groups go into two separate tables.

Most switches are read when the glasses or the assistant start, so a change needs a restart. The working notes from 2026-10-10 say sessioned params need a glasses reboot.

Confidence: from code for the types and the table split. Inferred for the reboot detail.

## How Meta's app keeps the values current

The Meta AI app keeps the glasses' table current in a loop with the glasses. The loop uses DataX service 19 (`smartglasses_mobileconfig`) for the requests and airship namespace `mobileconfig` for the files. The diagram shows one round, from the glasses asking for values to their status reply.

```mermaid
sequenceDiagram
    participant Glasses
    participant Phone
    participant Meta
    Glasses->>Phone: svc19 REQUEST_MC_UPDATE (type 3)
    Phone->>Glasses: SyncRequest (type 1) with session id and format 1
    Glasses->>Phone: airship mobileconfig, params fetch context
    Phone->>Meta: fetch values for the params map
    Meta-->>Phone: values for this device
    Phone->>Glasses: airship mobileconfig, zip of two tables
    Glasses->>Phone: status (type 2)
```

The steps in the round:

1. The glasses send REQUEST_MC_UPDATE (type 3) on svc19 with a sync reason.
2. The phone answers with SyncRequest (type 1), which carries the session id and format 1.
3. The glasses send an airship file named `*_mobileconfig_params_fetch_context.bin`. It holds their params map and user agent properties.
4. The phone sends that context to Meta's servers, which answer with the values for this device.
5. The phone builds the two tables, zips them and sends the zip back on airship namespace `mobileconfig`.
6. The glasses answer with a status message.

Confidence: from code. Read from the Meta AI app and the firmware. Not observed on the wire.

## Why Visor does not proxy the sync

Visor does not take part in this loop. No handler for svc19 was found in the Visor code. Visor reads the values from a bug report instead, and writes only what the person asks for.

- The fetch is Meta's request to Meta's servers. Visor does not reproduce it.
- A proxy would let the phone set Meta's gates on the glasses from its own copy of the values. Visor sets only the switches for features that the person turns on.
- Some gates may cover regional rules or people near the wearer. Inferred from the flag names, not checked.

Confidence: from code for the absence. Inferred for the reasons.

## The table format

Visor builds the two tables itself. Each table is an FBMobileConfigTable flatbuffer, the layout the glasses' readers take. Visor lays out the vtable and the fields by hand in `McTable`, with the schema hash of the params map in field 0.

| Field | Type | Holds |
| --- | --- | --- |
| 0 | string | Schema hash from the params map |
| 1 | vector of i8 | Bool values, one byte per slot |
| 2 | vector of i32 | Bool metas |
| 3 | vector of i64 | Int64 values |
| 4 | vector of i32 | Int64 metas |
| 7 | vector of f64 | Double values |
| 8 | vector of i32 | Double metas |
| 9 | vector of string | String values |
| 10 | vector of i32 | String metas |
| 15 | i32 | Magic 123456 |

The other fields are empty or zero.

Each meta holds 0 when the slot has a value and 1 when it has none. Visor writes every vector at the full length of its type in the params map, so each slot has a meta. A true bool is the byte 0x80. A false bool is 0x00. The working notes say a plain 0x01 reads as false, which is why Visor does not use it.

Each table sits in a container: the bytes `3c f1 01 08`, a little-endian length of the body plus 10, the body, and the bytes `3c f1`.

The params map gives each param a 64-bit record. Visor reads these fields:

| Bits | Holds |
| --- | --- |
| 11 to 13 | Type: 1 bool, 2 int64, 3 string, 4 double |
| 16 to 31 | Slot in its table |
| 10 (value 0x400) | Set when the param is sessionless |
| 32 to 43 | Param id |
| 44 to 63 | Config id |

The two tables go into one zip. The zip holds the directories `sessionless.data/` and `params.data/`, and the files `sessionless.data/0.mctable` and `params.data/0.mctable`. Its name is `<MMM-dd-yyyy-HH-mm-ss>_<session id>_mobileconfig_params_values.zip`, with the time in UTC.

Confidence: from code. The reader's rules were read from the firmware.

## Reading the values

Visor reads the values from a bug report:

1. `GlassesConfig.read()` asks the glasses for a bug report through the media import. Over Bluetooth this takes a few minutes. Visor waits up to 10 minutes.
2. From the bug report Visor keeps the params map and the names file under `mobileconfig/maps/current/`, the values file `mobileconfig/current_mc_values.json`, and the session info. It keeps them in the app's private files folder.
3. The values come from the entries whose `value_source` is 0.

Confidence: from code.

## Writing the values

The flow below shows Visor's write from the flags screen to the glasses.

```mermaid
flowchart TD
    A["Flags screen: Send to the glasses"] --> B["apply merges changes over current values"]
    B --> C["tables builds two FBMobileConfigTable and a zip"]
    C --> D["Airship transfer, namespace mobileconfig"]
    D -->|finished| E["Save values.json, and baseline.json on the first write"]
    D -->|failed| F["Not sent, with the reason in the screen note"]
    E --> G["Restart the glasses to use the values"]
```

`apply` merges the changes over the glasses' current values, then:

1. Visor builds the two tables and the zip.
2. The zip goes to the glasses as an airship file on namespace `mobileconfig`. The [Airship-file-transfer](Airship-file-transfer) page covers the offer, chunks and drop.
3. On success Visor saves the new values. It also saves the values it held before its first write as `baseline.json`.

"Sent" means the transfer finished. Visor does not read the values back. The next bug report is the check. `preview` builds the same zip without sending it.

Confidence: from code.

## Restoring the original values

`restore` sends the baseline values the same way. The baseline is what the glasses held at Visor's first successful write. If the first read came after another change, the baseline holds that change.

Confidence: from code.

## What a factory reset does

A factory reset clears MobileConfig on the glasses. After a reset the glasses run on built-in defaults, and their next bug report has no `current_mc_values.json`. When a bug report arrives without that file, Visor sends its last values back.

On 2026-10-12, after a reset, every photo came without a clip (capture kind 3073) although `quick_clips_photo_capture_enabled` was true. The photos kept that state until the last values went back.

Confidence: verified (2026-10-12) for the photos. From code for the restore on the next bug report.

## The flags screen

Settings has a Feature flags screen. It shows:

- Features: two groups of switches, Live AI and chatty follow-ups. A group is on when all its flags are on.
- Checked in the firmware: on/off switches with a description from `mobileconfig_notes.json`, grouped by product. The descriptions come from the firmware code. Other switches are listed without a description.
- Every flag: a search over all bool params by name.
- To send: the pending changes, with Send and Discard.
- Way back: the restore button, shown once a baseline exists.

See [App-screens](App-screens) for the screen's place in the app.

Confidence: from code.

## Feature gates Visor sets

Visor sets these switches only for features the person turns on.

| Feature | Flags | Set by |
| --- | --- | --- |
| Live AI | `wearables_language_tutor.enabled`, `assistant_on_sn.metaai_mmai_live_enabled`, `assistant_on_sn.enable_mmai_live_session` | Features switch on the flags screen. The language tutor shares the first flag. |
| Chatty follow-ups | `assistant_on_sn.follow_up_chatty_domains_enabled`, `assistant_on_sn.follow_up_inactive_earcon_enabled` | Features switch on the flags screen. Both default to false in the notes. |
| Glasses' own voice | `wearables_ai_phone_call.session_centric_air_infra` | `keepOwnVoicePath` in [OwnVoice.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/language/OwnVoice.kt) |

Live AI: the glasses' Live AI handler refuses with "I can't do that on your device" when `wearables_language_tutor.enabled` is false. Read from the firmware, and the refusal was seen in bug reports on 2026-10-10.

Glasses' own voice: Meta's session path is on for English. It sends the answers through the session, so the glasses never speak Visor's text. When the person chooses the glasses' own voice, Visor turns the flag off. Then it restarts the glasses' assistant by changing `live_caption_voice_id` to another value and back, because the assistant reads MobileConfig when it starts.

Live photos: Visor's code does not set `quickclips_on_xn.enabled`. The value came from Meta's server, and Visor keeps it through its writes and its restore. See [Live-photos-and-capture-formats](Live-photos-and-capture-formats) for the captures.

Confidence: from code for what Visor sets. Verified (2026-10-10) for the Live AI refusal. Inferred for the reason Meta's session path is on for English.

## Open questions

- Which params need a restart, and which need a reboot. Not tested per param.
- Visor does not read the values back after a write. Whether the glasses take every value is unknown until the next bug report.
- The code asks for a restart after a restore. The 2026-10-12 notes say the next photo changed without one. Unknown which is right.
- The baseline is the first values Visor saw. If another tool changed the glasses first, the baseline holds that change.
- Whether a table with no values is rejected by the glasses, which clears both tables. The working notes say so. Not re-checked in the code.
- Whether the glasses read a plain 0x01 bool as false. Taken from the notes, not tested.
- Which gates protect other people or follow regional rules. Inferred from the names only.
