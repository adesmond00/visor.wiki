This page defines the terms the wiki uses. Each term has one meaning on every page. The page where the term matters most is linked.

## Parties and devices

| Term | Meaning |
|---|---|
| the glasses | One pair of Ray-Ban Meta Gen 2 glasses. See [Glasses-hardware](Glasses-hardware). |
| the case | The charging case. The glasses read its battery through the charging pins. |
| the phone | The Android phone that runs Visor. |
| the Meta AI app | Meta's own companion app, package `com.facebook.stella`. Visor replaces it. |
| the desktop client | lensbreak, the Python client that came before Visor. Its notes are a source for many pages. |
| the test pair, the test phone | The one pair of glasses and the one phone that the hardware notes come from. |
| product id | Meta's number for a glasses model. 266 is the Gen 2. See [Settings-catalogue](Settings-catalogue#products-and-per-model-rows). |
| codename | The firmware's name for a model. `greathammerhead` is the Gen 2 device, `hammerhead` the product family. |
| hardware stage | svc100 field 7, `PVT` on the test pair. The expansion of PVT is inferred from industry use. |

## Radios and links

| Term | Meaning |
|---|---|
| link | One radio connection: LE L2CAP, Classic RFCOMM or TCP over Wi-Fi Direct. See [Radios-and-links](Radios-and-links). |
| LE L2CAP, CoC | A connection-oriented L2CAP channel over Bluetooth Low Energy. Visor's main link. |
| PSM | The L2CAP channel number. The glasses publish it in a GATT characteristic. 128 on the test pair. |
| GATT | The attribute layer of Bluetooth LE. Visor reads the PSM from it and holds the LE connection through it. |
| RFCOMM | The Bluetooth Classic serial channel. Visor's fallback link. |
| SDP | The Bluetooth Classic service lookup. It maps the Meta service UUID to RFCOMM channel 7. |
| bond, DUAL bond | The pairing stored by Android. The glasses' bond covers LE and Classic keys. |
| identity address | The Bluetooth address the bond ends under. It can differ from the address in the advertisement. |
| LE hold | Visor's held LE connection to the bonded glasses, kept by `LeKeeper`, also while they sleep. |
| Wi-Fi Direct group | A Wi-Fi network the phone creates and owns. The glasses join it for media and the Live view. See [Wi-Fi-Direct](Wi-Fi-Direct). |
| group owner | The side that runs a Wi-Fi Direct group. Always the phone. |
| one-session rule | The glasses hold one AirShield session across all links. A new session ends the old one. |

## Protocol layers

| Term | Meaning |
|---|---|
| SDU | One whole message from the transport. On a byte stream Visor cuts SDUs by length. See [Transport-and-framing](Transport-and-framing). |
| session | One AirShield session over one link, from the handshake to the close. |
| link setup | The handshake on service 5: RequestEncryption, EnableEncryption, then EndLinkSetup. See [Link-setup-and-AirShield](Link-setup-and-AirShield). |
| AirShield | The encryption layer. It seals each DataX payload in a DATA frame. |
| DATA frame | An encrypted AirShield frame: header byte, 8-byte tag, block count, ciphertext. See [AirShield-frames-and-ciphers](AirShield-frames-and-ciphers). |
| COMMAND frame | A two-byte cleartext AirShield control frame. Its first byte collides with the DataX length rule on byte streams. |
| block count | Byte 9 of a DATA frame: the number of 16-byte ciphertext blocks, minus one. |
| pad | The modified PKCS#7 tail on AirShield plaintext. Each pad byte is the pad length plus `0xC0`. |
| channel binding | A 32-byte digest of the handshake values. The trust signature covers it. |
| EndLinkSetup UUIDs | The scope and lease UUIDs in EndLinkSetup. They must be RFC 4122 version 4. |
| DataX | The message layer inside AirShield: a 4-byte header, extension tags and a payload. See [DataX-channels](DataX-channels). |
| channel | A numbered DataX conversation that carries one service. |
| originator bit | Bit 15 of a channel id. It is set on frames from the side that opened the channel. |
| mirror channel | The same channel id with bit 15 cleared. Replies and status frames go there. |
| service, svcN | A DataX service id, written svc28. See [Service-catalogue](Service-catalogue). |
| message type | A number that names a message within a service, written "type 2005". |
| continuation | A DataX message with no service or type tag. It belongs to the last type on its channel. |
| fragment | The head of a DataX message that runs past the end of an AirShield frame. The rest starts the next frame. |
| status frame | A DataX message with an error tag and no payload. `0x1000` is success. |

## Identity

| Term | Meaning |
|---|---|
| owner key | The EC P-256 key that makes the phone the glasses' owner. See [Identity-and-trust](Identity-and-trust). |
| bundle | Visor's stored record for one pair: the owner key, address, serial, time, provenance and state. |
| trust | The exchange on svc36 that proves the phone holds the owner key, on every connect. |
| canary | Visor's svc100 build-info request after READY. Its answer shows the glasses talk on the link. |
| verdict, diagnosis | HEALTHY, EVICTED, LINK_DOWN or UNKNOWN, decided from trust and the canary. |
| Meta login | The user's own login to a Meta account in a WebView. See [Meta-login-and-ownership](Meta-login-and-ownership). |
| FRLA | The token from the Meta login, kept sealed on the phone. |
| ARAe | The token from the AR login, made from the FRLA, kept in memory for one run. |
| ownership receipt | Meta's signed JSON that names the phone's key as owner. The flow uses a pending, a device pending and a final receipt. |
| change owner | The setup flow on svc36 that installs the phone's key on the glasses with Meta's receipts. |

## Connection in the app

| Term | Meaning |
|---|---|
| READY | The link state after link setup, trust and EndLinkSetup. Services work from here. See [Connection-lifecycle](Connection-lifecycle). |
| reconnect ladder | The waits between attempts: 1, 2, 4 and 8 s, then 8 s. It resets after a READY. |
| pause | Visor closes the Bluetooth session while a Wi-Fi session runs, because of the one-session rule. |

## Media

| Term | Meaning |
|---|---|
| capture | One shutter press or one recording, as svc18 lists it. See [Capture-list](Capture-list). |
| capture handle | The id of a capture in svc18 requests. |
| asset, asset id | One file of a capture. Its id equals the uuid of the airship offer that brings it. |
| capture kind | The kind number of a capture: absent for a live photo, 3073 photo, 3074 video, 3076 unknown. |
| asset kind | The low byte of an asset's type code: 1 video, 2 still, 3 IMU log, 4 frame log. |
| delivered flag | Bit `0x100000` of an asset's type code. The glasses set it once a phone has the asset. |
| airship | The file transfer on svc20. See [Airship-file-transfer](Airship-file-transfer). |
| offer, cursor, chunk, drop | The airship steps: the sender offers a file, the receiver answers with a cursor, data comes in chunks, and a drop on type 7 ends the file. |
| link level | The airship link requirement: ALWAYS, LOW, MEDIUM, HIGH. HIGH is 7, and media is HIGH. |
| live photo | A still with a short clip, an IMU log and a frame log. See [Live-photos-and-capture-formats](Live-photos-and-capture-formats). |
| Motion Photo | A JPEG with an XMP packet and an MP4 appended. Visor saves live photos this way. |
| IMU log, frame log | The `SI` and `SF` sensor files of a capture: motion samples, and one record per video frame. |
| staging | The folder where Visor holds the parts of a capture until all of them have arrived. See [Media-import-pipeline](Media-import-pipeline). |
| Live view | The glasses' camera streamed to the phone. See [Live-stream](Live-stream). |
| Annex-B | The HEVC byte format with start codes, as the Live stream delivers it. |
| replay ring | The last 30 to 180 s of the Live stream, kept in memory for an instant replay. |
| RTMP | The streaming protocol Visor uses to rebroadcast the Live view. |

## Settings

| Term | Meaning |
|---|---|
| RLDrive | The replicated key-value store on svc33 that holds the glasses' settings. See [Settings-and-RLDrive](Settings-and-RLDrive). |
| namespace | One RLDrive store, such as `<device-uuid>@individual_device_settings`. |
| kv object | An RLDrive object of type `kv`. Its uri is the setting key and its data is the value as text. |
| sync round | One of the four steps of an RLDrive sync, rounds 0 to 3. |
| writer id | The id of one replica that writes into a namespace. Visor has its own. |
| parsed flag | The settings.tsv column that marks the keys svc31 applies. |
| settings catalogue | `settings.tsv` and `settings_ui.json`, the 370 settings with their fields and controls. See [Settings-catalogue](Settings-catalogue). |
| MobileConfig | Meta's feature flags and parameters on the glasses. See [MobileConfig](MobileConfig). |
| mctable | One MobileConfig table file, an FBMobileConfigTable flatbuffer in a small container. |
| params map | The glasses' map from each MobileConfig param to its type and slot. |
| baseline | The MobileConfig values Visor saw before its first write. Restore sends them back. |

## Assistant

| Term | Meaning |
|---|---|
| Oxide, svc15 | The assistant service. The phone plays the role of Meta's server on it. See [Assistant-protocol](Assistant-protocol). |
| m0, s0 | The two svc15 channels: m0 for messages and events, s0 for the audio stream. |
| envelope | The glasses' wrapper for what they send on m0, type 9000, acked with type 9001. |
| NetEvent, evN | An svc15 event with an id, written ev57. See [Assistant-events](Assistant-events). |
| ev57 | The question from the glasses: transcript, intent, slots and visual context. |
| VARM | VoiceActionResponseMessage, ev53, the answer struct. |
| ev60 | The event that carries the text when the glasses speak the answer in their own voice. |
| glasses' own voice | Answers spoken by the glasses' text to speech. The other path streams the phone's voice as Opus. See [Assistant-voice-and-languages](Assistant-voice-and-languages). |
| use case | Field 5 of START_INTERACTION: 3 is Live AI, 7 is a session turn. |
| session turn, session path, SCI | The English path, set by `session_centric_air_infra`, where the glasses do not speak phone text. |
| attention state | The glasses' assistant state in svc28 field 31: IDLE, WAKE, LISTENING, PROCESSING, RESPONDING. |
| AssistantPhase | Visor's own assistant phase, with names different from the attention states. |
| follow-up | A question after an answer that the glasses send as s0 audio, with no ev57. See [Assistant-follow-ups-and-photos](Assistant-follow-ups-and-photos). |
| sub-interaction | The id Visor opens for a follow-up or a Live AI utterance. |
| Live AI | A continuous assistant session with the camera on. |
| language pack | A zip from Meta with the recognition and voices of one language, sent on airship `language_resource`. |
| diary | Visor's record of every question and answer, kept on the phone. See [Assistant-in-the-app](Assistant-in-the-app). |
| memory window | How long after a question the next one joins the same conversation, 10 minutes by default. |

## Open questions

- PVT is read as the industry stage name. Nothing in the sources expands it.
