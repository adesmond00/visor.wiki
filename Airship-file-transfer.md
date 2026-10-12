Airship is the file transfer on svc20. The glasses offer files to the phone, and the phone can offer files to the glasses. This page covers the messages, the checksum, the link levels, the accept and refuse rules and the named transfers.

## Message types

Airship messages carry a type on the DataX channel. The glasses send types 1, 3, 4, 5, 6, 8, 10, 11 and 12. The phone sends types 2 and 7. The glasses act only on types 2 and 7 from the phone. Any other type from the phone is logged as unknown and ignored.

| Type | Direction | Payload | Meaning | What Visor does |
|---|---|---|---|---|
| 1 | Glasses to Phone | FileOffer | A file is on offer | Accepts with type 2, or refuses with type 7 |
| 2 | Phone to Glasses | Cursor | I have `offset` bytes whose adler32 is `adler`. Send from there | Sent on accept and on each check |
| 3 | Glasses to Phone | none | Reset: discard what you have and start at zero | Clears the buffer and the checksum |
| 4 | Glasses to Phone | raw bytes | File data, appended at the current offset | Appends the chunk |
| 5 | Glasses to Phone | Cursor | Check: where the glasses think the phone is | Answers with type 2 and the phone's own offset and adler32 |
| 6 | Glasses to Phone | Cursor | Complete: the size and adler32 of the whole file | Checks both, then answers type 7 |
| 7 | Phone to Glasses | FileID | Drop this file | Sent on refuse and after complete |
| 8 | Glasses to Phone | FileID | Removed. The glasses dropped the transfer | Discards the partial file, no reply |
| 10 | Glasses to Phone | none | The send queue is empty | Logged |
| 11 | Glasses to Phone | FileStop | Stopped, with a reason | Discards the partial file, no reply |
| 12 | Glasses to Phone | FileOffer | An offer from the multiscope receiver | Handled as type 1 |

Confidence: from code, in [AirshipReceiver](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Airship.kt) and in lensbreak's `airship.py`. The type table was read from the firmware. Accepting, refusing and completing are verified on the test pair, in daily use since 2026-10-05.

## Messages

The payloads are protobuf-lite messages with proto3 implicit presence. A field equal to zero is not written.

| Message | Field | Type | Meaning |
|---|---|---|---|
| FileOffer | 1 | bytes, 16 | File uuid. Equals the asset id in the capture list |
| FileOffer | 2 | int64 | Size in bytes |
| FileOffer | 3 | string | Namespace, for example `namespace_media` |
| FileOffer | 4 | string | Base name, often `media` |
| FileOffer | 5 to 7 | not named | Not set by any offer seen so far |
| Cursor | 1 | uint64 | Offset in bytes |
| Cursor | 2 | uint32 | adler32 of every byte before the offset |
| FileID | 1 | bytes, 16 | File uuid |
| FileStop | 1 | bytes, 16 | File uuid |
| FileStop | 2 | enum | Reason: 0 DROPPED, 1 PRIORITY, 2 UNKNOWN, 3 LINK |

Bytes of a FileOffer, with the uuid and the names shown as placeholders:

```
0a 10 <16 uuid bytes>     field 1, the uuid
10 <size varint>          field 2, the size
1a 0f namespace_media     field 3, the namespace
22 05 media               field 4, the base name
```

The accept for a fresh file is offset 0 and adler32 of nothing, so the Cursor is `10 01`. The offset is absent because it is zero, and the adler32 is 1.

Visor's parser stops at the first wire type it does not know. Visor reads fields 1 to 3 of the offer and does not use the base name.

Confidence: from code and from the firmware (lensbreak `media.md`). The offer layout was checked byte for byte against a live offer. The reason table was read from the firmware on 2026-09-14.

## Checksum

Airship uses adler32 with seed 1. Java's `Adler32` and zlib give the same values. The glasses send a Cursor on type 6 that holds the size and the adler32 of the whole file. The receiver compares both with its own running values. The file counts as verified only when both match.

On a check (type 5) the receiver answers with its own offset and adler32. If the glasses see a smaller offset than they sent, they rewind. The sender in Visor does the same, and recomputes the adler32 from the start of the file when it rewinds.

Confidence: verified. Visor's imports verify every file on the test pair, and the 2026-09-14 notes record the glasses' own checksum on each transfer.

## Link levels, chunks and windows

Each queued transfer has a link requirement. The send queue has one active link. A transfer goes out only when the active link is at least as good as its requirement. The levels are ordinal.

| Level | Value | Chunk | Window |
|---|---|---|---|
| ALWAYS | not known | 1024 bytes | 64 KiB |
| LOW | 1, inferred | 1024 bytes | 64 KiB |
| MEDIUM | 3, inferred | 1024 bytes | 64 KiB |
| HIGH | 7 | 4096 bytes | 1 MiB |

The firmware picks the chunk size with `(link and 7) == 7`. So any value whose low three bits are 7 is HIGH. The firmware reads the link type passed to the send. The window is how far the glasses send past the last offset the phone acknowledged in a cursor: they stop once sent is at least acknowledged plus the window.

The svc18 request 0x86 accepts link types 1, 3 and 7, as a bit mask of 0x8A. Link 1 is the Bluetooth link already up. Link 7 is HIGH. Media is registered at HIGH. Wi-Fi is the active link during a media import, which is why 4096-byte chunks arrive over Wi-Fi. See [Radios-and-links](Radios-and-links) and [Wi-Fi-Direct](Wi-Fi-Direct).

Measured rates:

| Link | Rate | Source |
|---|---|---|
| Bluetooth Classic RFCOMM | 120 to 165 KB/s | Two captures, 2026-09-14 |
| Wi-Fi Direct | about 10 MB/s, 20 MB in about 2 s | Two captures, 2026-09-14, adler32 verified |

Confidence: from code and from the firmware for the chunk and window rule. Verified for the rates. The LOW and MEDIUM values are inferred from the accepted mask and the ordinal order. Nobody has read them from the firmware.

Visor's own sends always use 1024-byte chunks, whatever the link. A 187 MB language pack went over Wi-Fi Direct in about 160 seconds on 2026-10-11, at 1024 bytes per chunk.

## Accept and refuse

Visor accepts an offer when its namespace is `namespace_media` or `bugreport`, or when the assistant wants it. The assistant asks for a file it is waiting on, under 20 MB, in any namespace. See [Assistant-follow-ups-and-photos](Assistant-follow-ups-and-photos). Any other offer is refused. Refusals of `parfait` and `telemetry` are not logged, because they come all the time.

Accept:

1. The glasses send type 1. Visor drops any earlier transfer on the same channel and keeps the new one.
2. Visor replies with type 2, offset 0 and the adler32 of nothing.
3. The glasses send type 4 chunks. Visor appends each one to a spool file named by the uuid.
4. The glasses send type 6. Visor compares the size and the adler32, passes the file on, and replies with type 7.

Refuse:

1. The glasses send type 1 for a namespace Visor does not take.
2. Visor replies with type 7 at once, with the uuid.

The rule is that every accept or refuse ends with a drop on type 7. A refusal is the drop itself. An accepted file ends with the drop that follows the complete. An offer that never gets its drop stalls the glasses' send queue, and every file queued behind it stops too. Visor follows this rule in both branches of `handle` in [Airship.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Airship.kt).

Confidence: from code and from the firmware (lensbreak `media.md`, the step table). The stall on an unanswered offer is a reading of the firmware, not a measured stall.

## Named transfers

| Namespace | Direction | Contents | Visor |
|---|---|---|---|
| `namespace_media` | Glasses to Phone | Photos, videos, live clips, sensor logs and previews, each under its asset id | Accepted. Imported by [MediaImport.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/MediaImport.kt). See [Capture-list](Capture-list) |
| `bugreport` | Glasses to Phone | Bug report zip, after a request on svc7006 | Accepted and saved to Download/Visor |
| `parfait` | Glasses to Phone | `metadata.json` beside the photos | Refused, quietly |
| `telemetry` | Glasses to Phone | Device logs, hundreds of KB, continuously | Refused, quietly |
| `mobileconfig` | Phone to Glasses | MobileConfig tables, zipped | Sent by [GlassesConfig.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/GlassesConfig.kt) over the current link. See [MobileConfig](MobileConfig) |
| `language_resource` | Phone to Glasses | A language pack zip, named like `it_language_resource.zip` | Sent by [LanguageInstaller.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/language/LanguageInstaller.kt) over Wi-Fi Direct. See [Assistant-voice-and-languages](Assistant-voice-and-languages) |

Confidence: verified for `language_resource` (the Italian pack, 2026-10-11). The `mobileconfig` write is from code. The `parfait` and `telemetry` behavior is from lensbreak's notes.

## Sending a file to the glasses

`AirshipReceiver.send` in [Airship.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Airship.kt) runs the phone side of the protocol.

1. Open a DataX channel on svc20.
2. Send type 1 with a uuid. The uuid is random unless the caller names one. Wait up to 15 seconds for an answer. Without one, the send fails with "no answer to the offer".
3. A type 7 answer means refused. A type 2 answer gives the offset to start from. It is clamped to the size, and the checksum is recomputed up to that offset.
4. Send type 4 chunks of 1024 bytes.
5. After every 64 KB, send type 5 with the offset and the adler32. Read any answer that has arrived. A type 7 at this point fails the send. A type 2 with a smaller offset makes it rewind.
6. Send type 6 with the size and the adler32. Wait up to 15 seconds. A type 7 answer means success. A type 2 answer means the glasses want a part again, so the loop starts over from that offset.

Confidence: from code. The check interval, the chunk size and the timeouts are Visor's own choices, and they work on the glasses.

## Sequence of one file

The sequence below is one file offered by the glasses and accepted by the phone. The chunks are 1024 bytes on Bluetooth and 4096 bytes on Wi-Fi at link 7.

```mermaid
sequenceDiagram
  participant Phone
  participant Glasses
  Glasses->>Phone: type 1 offer uuid size namespace base name
  Phone->>Glasses: type 2 cursor offset 0 adler 1
  loop each chunk
    Glasses->>Phone: type 4 data
  end
  Glasses->>Phone: type 5 check every 64 KB
  Phone->>Glasses: type 2 cursor our offset and adler
  Glasses->>Phone: type 6 complete size and adler32
  Phone->>Glasses: type 7 drop uuid
```

The diagram shows the common path for one file. A check can come several times in one file, and each one gets the phone's current position. A refused offer ends after the type 7 reply to the type 1.

## Receiver states

The receiver keeps one state per channel. A channel holds one file at a time, so a new offer on the same channel drops any earlier partial file.

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Receiving: offer accepted, reply type 2
  Idle --> Idle: offer refused, reply type 7
  Receiving --> Receiving: type 4 data appends
  Receiving --> Receiving: type 3 reset to zero
  Receiving --> Receiving: type 5 check, reply type 2
  Receiving --> Idle: type 6 complete, reply type 7
  Receiving --> Idle: type 8 removed or type 11 stopped, discard
  Receiving --> Idle: link lost, abandon all files
```

The diagram shows the receiver on Visor. It does not show the phone's send side. The state after a complete is Idle even when the checksum did not match. Visor still answers with a drop in that case, and the app then discards the file.

Confidence: from code. The receiver behavior matches lensbreak `airship.py`.

## Traps

- A refusal needs a drop on type 7. An unanswered offer stalls the queue behind it.
- The uuid is the asset id. A media file whose uuid is not in the capture list is still accepted. `MediaImport` saves it on its own when it is a HEIC or an MP4, and skips anything else.
- Only the opening frame of a message carries the service id and type. A chunk larger than one AirShield frame spans frames, and its continuations report 0. See [Transport-and-framing](Transport-and-framing).
- A 4096-byte chunk is 4104 bytes with its header and tag, so it does not fit one 4096-byte AirShield frame. An earlier lensbreak client rejected the overrun and lost the rest of the stream. See `wifi.md` in lensbreak.

## Open questions

- The values of the LOW and MEDIUM link levels are inferred, not read from the firmware. The firmware has the names, but no source gives the numbers.
- The meaning of FileStop reason 2 (UNKNOWN) is not known. On Bluetooth it comes with the five-minute stall. The cause is not proven. Battery throttling is a candidate and has not been tested.
- Whether the glasses ever send type 12 in practice is not recorded. Visor accepts it, as lensbreak does.
- Whether a checksum mismatch on a type 6 has happened on hardware is not recorded.
- Whether the glasses' send side slows down when Visor answers checks late is not measured.
- Visor sends with 1024-byte chunks on Wi-Fi as well. Whether 4096 bytes would speed up the phone's own sends is not tested.
