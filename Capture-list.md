The capture list is the list of photos, videos and live photos that the glasses hold for the phone. svc18 is the media management service that lists them and re-queues a capture or one of its assets onto airship, the file transfer in [Airship-file-transfer](Airship-file-transfer). This page covers the messages, the record layout of each capture, how Visor maps captures to files, and when Visor asks.

## Messages on svc18

The phone sends requests of types 1, 0x80, 0x83, 0x86 and 0x88. The glasses answer with types 2 and 6 for the list and with 0x81 to 0x87 for the rest. The types come from the firmware, read by lensbreak. Visor names the ones it uses in [Captures.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Captures.kt).

| Type | Direction | Payload | Meaning |
|---|---|---|---|
| 1 | Phone to Glasses | empty | Enumerate: list the captures on the glasses |
| 2 | Glasses to Phone | not read by Visor | List done. Visor treats it as the end of a listing |
| 6 | Glasses to Phone | flatbuffer, see below | One capture. One message per capture |
| 0x80 | Phone to Glasses | capture handle as text | Retry the capture. Brings back only what is pending on the current link, in practice the thumbnail |
| 0x81 | Glasses to Phone | none | Capture found and re-queued onto airship |
| 0x82 | Glasses to Phone | none | Capture could not be read. Usually it is no longer on the device |
| 0x83 | Phone to Glasses | `<handle>:<assetId>` as text | Re-queue one asset |
| 0x84 | Glasses to Phone | none | Asset found and re-queued |
| 0x85 | Glasses to Phone | none | Asset could not be read |
| 0x86 | Phone to Glasses | `<handle>:<linkType>` as text | Re-queue the whole capture with a link requirement |
| 0x87 | Glasses to Phone | payload not read beyond a log prefix | Link change accepted and queued |
| 0x88 | Phone to Glasses | not sent by Visor | Raise a transfer's priority |
| 0x8001 | Glasses to Phone | none | Malformed request |
| 0x8003 | Glasses to Phone | none | Link type refused |

The 0x86 payload splits on the first colon only, and the glasses read the second half as a number. A payload with a third field, such as an asset id, is rejected. The payload is `<handle>:<linkType>` and nothing else.

Confidence: from code and from the firmware (lensbreak `media.md`). The request and reply pairs for 0x83 and 0x86 were verified on the test pair on 2026-10-11, during imports.

## The list reply

svc18 type 1 has an empty payload. The glasses reply with one type 6 message per capture, then type 2. Each type 6 payload is a flatbuffer with no schema on the phone side, so both lensbreak and Visor read it through its vtables. The numbers below are flatbuffer slots, not protobuf field numbers. A slot that is absent from the table reads as 0.

Capture record:

| Slot | Type | Content |
|---|---|---|
| 4 | string | Capture handle, the id used in requests |
| 8 | number, 4 bytes | Capture kind: 3073 photo, 3074 video. Absent for a live photo |
| 10 | vector of tables | The assets, see below |
| 12 | table | Metadata. Slot 4 is the timestamp, 8 bytes, in nanoseconds. The table also holds a build string and a Wi-Fi scan as JSON, which Visor does not read |

Asset record:

| Slot | Type | Content |
|---|---|---|
| 4 | string | Asset id, in the form of a UUID string. An offer on airship carries the same id |
| 6 | number, 4 bytes | Type code. The low byte is the asset kind. Bit 0x100000 means the glasses have handed the asset to a phone |
| 12 | number, 4 bytes | Size in bytes |

The reader checks every value before it trusts it. A string needs the NUL byte that flatbuffers always writes after it. A table needs a sane vtable. Every element of a vector must pass. Visor takes the timestamp only when it falls between 2020 and 2100.

Asset kinds, from the low byte of the type code:

| Kind | Asset |
|---|---|
| 1 | Video, an ISO base media file |
| 2 | Still. Either the small JPEG thumbnail or the full-resolution HEIC. Size tells them apart |
| 3 | IMU log, file magic `SI` |
| 4 | Frame log, file magic `SF` |
| 9 | Seen only on kind 3076 captures. Content unknown |

Confidence: from code (`Captures.kt`, `capture_list.py`). The slot numbers were read off live messages by lensbreak. The timestamp range check is from code only.

## How Visor classifies a capture

Visor decides the type from the kind code and the assets. The rule is in `Capture.type` in [Captures.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Captures.kt).

| Visor type | Rule | Assets seen |
|---|---|---|
| VIDEO | Kind 3074, or a video asset and no full still | Video, poster JPEG, IMU log, frame log |
| LIVE | A full still and a video asset | Thumbnail, HEIC, clip, IMU log, frame log |
| PHOTO | A full still and no video asset | Thumbnail, HEIC, IMU log, frame log |
| OTHER | Anything else. Not imported | For example kind 3076 with one kind 9 asset |

A capture has a full still only when it holds at least two stills. The full still is the larger one. A video's only still is its poster, so Visor never treats it as a photo. See [Live-photos-and-capture-formats](Live-photos-and-capture-formats) for the kinds of photo.

Confidence: from code. The rule is verified on the test pair in the 2026-10-11 import notes.

The lensbreak helper `describe()` labels the larger still as the full one only for kind 3073. Under that rule a live photo's HEIC reads as a thumbnail. Visor uses the size rule for every capture. Visor wins because it is the newer code, and the live photos from October needed the size rule.

## Re-requests and the delivered flag

The glasses set bit 0x100000 on an asset once it has been handed to a phone. Asking for the capture again with 0x86 skips the delivered assets. To get one of them again, the phone sends 0x83 for that asset. The glasses answer 0x84, and the asset comes over the next Wi-Fi session.

Full resolution comes over Wi-Fi Direct. Visor sends 0x86 with link type 7 (HIGH) for each capture, and the glasses then accept the Wi-Fi join from svc10. Visor sends the requests before the join. Once on Wi-Fi, the glasses leave the Bluetooth link, and a request sent after that does not arrive. See [Wi-Fi-Direct](Wi-Fi-Direct).

Bluetooth is the fallback. Visor sends 0x86 with link type 1 and waits up to nine minutes. A large asset may be stopped at once with a FileStop, then offered again about five minutes later. The 120 to 165 KB/s rate and the stall were measured on 2026-09-14.

Confidence: verified for the 0x83 path (2026-10-11 imports). The Wi-Fi order is from code and from lensbreak `wifi.md`. The Bluetooth stall is verified on 2026-09-14 by lensbreak.

## When Visor asks

| Moment | What Visor sends | Where |
|---|---|---|
| The link becomes ready | Type 1, enumerate | `MediaImport.kt`, the link watcher |
| Type 2 arrives | 0x83 for each capture that has no preview yet, then the next queued import | `MediaImport.kt`, `onMedia` |
| A preview arrives for a handle not in the list | Type 1 again, at most once every 3 seconds | `MediaImport.kt`, `keep` |
| The user imports | 0x83 for each delivered asset wanted, then 0x86 with link 7, then the svc10 join | `MediaImport.kt`, `overWifi` |
| Wi-Fi fails | 0x86 with link 1 over Bluetooth | `MediaImport.kt`, `overBluetooth` |

Previews are the small JPEG of each capture. Visor asks for them over Bluetooth, once per Bluetooth session. A preview is kept when it is a verified JPEG under 500 KB.

```mermaid
sequenceDiagram
  participant Phone
  participant Glasses
  Phone->>Glasses: svc18 type 1 enumerate
  Glasses->>Phone: svc18 type 6 one per capture
  Glasses->>Phone: svc18 type 2 list done
  Phone->>Glasses: svc18 0x83 preview asset
  Glasses->>Phone: svc18 0x84 found, then airship offers it
  Phone->>Glasses: svc18 0x83 each delivered asset wanted
  Phone->>Glasses: svc18 0x86 handle with link 7
  Phone->>Glasses: svc10 0x1010 join access point
  Glasses->>Phone: svc10 0x1011 address and port
  Glasses->>Phone: airship offers over Wi-Fi
```

The diagram shows one import over Wi-Fi Direct. The phone asks for the preview and the delivered assets before it joins the group, because the glasses leave Bluetooth once they join.

## How a capture maps to files

Each asset id is the uuid of an airship offer. When the uuid is an asset the import wants (the main file, the live clip, the IMU log or the frame log), Visor hands the file to assembly. A verified JPEG under 500 KB is also kept as a preview. When the uuid is not in the list at all, a HEIC or an MP4 is saved on its own and anything else is skipped. The code is `keep` in [MediaImport.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/MediaImport.kt). The flow is below.

```mermaid
flowchart TD
  H["Capture handle"] --> A["Assets, each with an id"]
  A --> O["Airship offer, uuid equals asset id"]
  O --> K["MediaImport keeps the file"]
  K --> S["Staging folder per handle"]
  S --> P["Pictures/Visor or Movies/Visor"]
  S --> R["Originals: still.heic, imu, frames"]
  K --> V["Preview JPEG by asset id"]
```

The staging folder holds `main`, `motion`, `imu`, `frames` and `meta.json`. Assembly runs once every wanted part is there. A capture still missing a part is saved with what it has about 90 seconds after a Wi-Fi transfer ends. The assembly code is in [Assembly.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Assembly.kt). Offers in namespaces that are not media go to the assistant or are dropped. See [Airship-file-transfer](Airship-file-transfer#accept-and-refuse).

Confidence: from code. The end-to-end import was verified on the test pair in October 2026.

## Open questions

- The content of kind 3076 captures and their kind 9 asset is unknown. Visor imports nothing from them.
- The lensbreak `describe()` rule and the Visor size rule disagree for live photos. Visor's rule is the one in use. Nobody has checked the lensbreak rule on hardware since.
- A photo capture with only one still reads as OTHER and is not imported. No such capture has been seen. Unknown whether one exists.
- The meaning of the other type-code flag bits, such as 0x40000 and the 0x14xx values seen in one lensbreak session, is unknown.
- The earlier lensbreak note says asking again for a delivered asset returned the thumbnail. The 0x83 path that Visor uses now was verified later. The lensbreak note does not record which request it sent.
- Whether a large Bluetooth transfer is held back by battery throttling is not proven. The throttling level was never read back.
- svc18 type 2 is named list done in Visor and in lensbreak's command table. Its payload has not been checked on the wire.
