DataX is the message layer inside an AirShield frame. It carries service traffic over numbered channels, and one frame can hold several messages back to back. This page covers the header, opening frames and continuations, fragments, channel ids, the channel registry, and the error codes on a channel.

## Where DataX sits

Each AirShield frame carries plaintext that DataX splits into messages. Every message has a 4-byte fixed header, optional extension tags and a payload. The AirShield layer is described in [AirShield-frames-and-ciphers](AirShield-frames-and-ciphers).

Confidence: from code. The layout is in [Header.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Header.kt). The walker is in [DataXConnection.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/DataXConnection.kt). Visor runs this on real glasses as of 2026-10-05, so the layout is verified in use.

## Fixed header and extension tags

The fixed header is 4 bytes. The extension tags follow it, and each tag is 4 bytes.

| Byte | Bits | Meaning |
|---|---|---|
| 0 | 7 | `hasExtension`. Set when at least one tag follows. |
| 0 | 5 to 0 | `payload_len`, high 6 bits |
| 1 | 7 to 0 | `payload_len`, low 8 bits |
| 2 to 3 | 15 to 0 | `channelId`, big-endian. Bit 15 is the originator bit. |

`payload_len` is 14 bits, so the largest message is 16383 bytes. It counts the extension tags as well as the payload. The bytes on the wire for one message are `4 + payload_len`. The application payload is `payload_len - (header_len - 4)`, where `header_len` is 4 plus 4 for each tag.

| Byte | Bits | Meaning |
|---|---|---|
| 0 | 7 | `continuation`. Set on every tag except the last. |
| 0 | 6 to 0 | Tag id |
| 1 | 7 to 0 | `d1`. Used only by tag 5 (priority). |
| 2 to 3 | 15 to 0 | Value, big-endian |

| Tag id | Name in Visor | Value | Effect on parse |
|---|---|---|---|
| 1 | service id | service number | Sets the service. A value of 0 also sets `isClosed`. |
| 2 | message type | type number | Sets the message type. |
| 3 | error id | status code | Marks a status frame. The payload is empty. |
| 4 | message type, closed form | type number | Sets the message type and `isClosed`. |
| 5 | QoS | `d1` priority, value experience tag | Recorded, not used. |

Visor writes tags in the order service, type, error, QoS. Visor's `Header.build` refuses a payload above 16383 bytes. Visor never splits an outbound message.

Confidence: from code, and verified in use on real glasses as of 2026-10-05.

## Opening frame, continuations and the type cache

A channel's first message carries the service tag (tag 1) and the message type tag (tag 2). Later messages on the same channel may omit both. The glasses omit the type tag when the type has not changed since the last message on that channel.

Visor's parser reports `serviceId` 0 and `messageType` 0 for a message with no tags. `DataXConnection` then fills the type from the last type seen on that channel. A status frame with an error tag keeps its own type, which is absent.

| Frame | Tags present | Parsed as |
|---|---|---|
| Opening frame of a service channel | service, type | Service and type set. The registry binds the channel. |
| Typed message on a known channel | type | Service 0. Registry lookup gives the service. |
| Continuation message | none | Type taken from the channel cache. |
| Status frame | error | Error id set. Payload empty. |

Example. A status frame that acknowledges success on channel `0x0002`:

```
80 04 00 02 03 00 10 00
```

Byte 0 `0x80` sets `hasExtension`. Bytes 1 and 2 to 3 give `payload_len` 4 and channel `0x0002`. The tag `03 00 10 00` is error id 0x1000, which is success.

A message with no tags, 17 bytes of payload, on channel `0x8002`:

```
00 11 80 02
```

Confidence: from code for the parse and the cache. The sending rule is described in the next paragraph. The status frame and continuation are verified by the glasses accepting them.

On send, Visor passes the service and type only where the call site sets them. The trust exchange and the airship receiver tag the type on each message. `DataXConnection.sendOnService` tags the service on the first message of a channel and the type on every message. The assistant sends some stream frames with no tags at all, in `Assistant.kt`.

lensbreak says a sender should send a bare continuation when the type is unchanged. It also says that tagging every chunk starved the peer's decoder in an audio burst. Visor tags every airship chunk, and the airship path works on real glasses. This is a difference between the two clients. Visor's behavior wins for airship. The audio case is not rechecked in Visor.

Confidence: from code for what each call site sends. Verified for airship chunks and the status frame. The audio burst result comes from lensbreak's design notes, measured 2026-09-12.

## Fragments and reassembly across frames

A message can be longer than the rest of the AirShield frame that carries its header. The glasses do this. Every airship transfer uses 1024-byte messages, and some of them cross a frame boundary. The rest of the message comes at the start of the next frame as raw bytes with no header.

Visor keeps one fragment slot. A fragment is always finished by the next frame before any other message is read, so one slot is enough.

The measured case, from lensbreak on 2026-09-13, is a frame of 4096 bytes of plaintext. The message starts at offset 3084 with a 4-byte header that declares a 1024-byte payload.

| Part of frame 1 | Bytes | Notes |
|---|---|---|
| Earlier messages | 3084 | Whole messages |
| Header | 4 | `payload_len` 1024, no tags |
| Head of the payload | 1007 | Data |
| Pad | 1 | `0xC1` |

Frame 1 is 4096 bytes. The message owes 17 more payload bytes. Those 17 bytes start frame 2.

```mermaid
flowchart LR
  subgraph F1["Frame 1, 4096 bytes"]
    A["Earlier messages<br/>3084 bytes"] --> B["Header<br/>payload_len 1024"]
    B --> C["Head of payload<br/>1007 bytes"]
    C --> D["Pad<br/>1 byte 0xC1"]
  end
  subgraph F2["Frame 2"]
    E["Rest of payload<br/>17 bytes"] --> G["Next message"]
  end
  C -. "held in the fragment slot" .-> E
```

The diagram shows one 1024-byte message split across two AirShield frames. The tail of frame 1 is padding. Frame 2 starts with the 17 bytes that finish the message.

The walker works in this order.

1. Read the header at the current offset. Compute `wire_total = 4 + payload_len`.
2. If the rest of the frame holds `wire_total` bytes, take the message and move on.
3. If not, strip the pad from the end of the frame and count what is left. If at least 4 bytes are left and fewer than `wire_total`, the message is a fragment. Hold the head of its payload and the number of bytes still owed.
4. In the next frame, strip the pad, take the owed bytes from the front, and deliver the message when all bytes have arrived.
5. A frame that does not end on a 16-byte boundary has pad. The pad is `N` copies of the byte `N + 0xC0`, with `N` from 1 to 16. Visor's `withoutPad` checks that all `N` bytes match.

Trap. The pad must come off before a fragment's length is counted. A whole message does not care, because the walker stops before the pad. A fragment does. If the pad counts as data, the message comes out the right length with the wrong bytes at the end. lensbreak saw exactly this as a checksum mismatch on a transferred file on 2026-09-13.

Visor does not split an outbound message across frames. An outbound message above 16383 bytes is refused in `Header.build`.

Confidence: from code for the walker. Verified on real glasses for airship transfers that cross frame boundaries. The measured numbers come from lensbreak, 2026-09-13.

## Channel ids and the originator bit

A channel id is 16 bits. Bit 15 (`0x8000`) is the originator bit. The side that opens a channel sets it on every frame it sends on that channel. The other side answers on the same channel with the bit clear. The answer uses the mirror id, which is the same id with bit 15 cleared.

| Channel id | Meaning |
|---|---|
| `0x8001` | Link setup channel. RequestEncryption and EndLinkSetup use it. |
| `0x0001` | Mirror of `0x8001`. The glasses' EnableEncryption and the EndLinkSetup acknowledgement use it. |
| `0x8002` and up | Service channels opened by the phone |
| `0x0002` and up | Replies on the phone's service channels |

The phone allocates its service channels from a counter that starts at 2. Channel `0x8001` is taken by link setup. A counter that started at 1 would hand that id to the first service channel and break the link.

Each side allocates ids for its own channels. The glasses allocate theirs in the same range. Both sides can therefore use the same low number. The originator bit tells the two apart. A frame with bit 15 set is on a channel the peer opened. A frame with bit 15 clear is a reply on a channel this side opened.

Visor's `ChannelRegistry` does this with two maps. `local` holds channels this side opened. `peer` holds channels the glasses opened. An inbound frame goes to `peer` when bit 15 is set and to `local` when it is clear. The key is the low 15 bits of the id.

Visor's counter is a plain counter. It does not move above the highest channel the peer has used. lensbreak's `datax.md` describes such a high-water mark, with a method called `note_peer_channel`. lensbreak's `registry.py` has no such method, and Visor does not have one either. The code wins. The two maps keep the allocations apart without it.

Visor creates a new registry on every connection. The counter restarts at 2 on every connection.

Confidence: from code for the maps and the counter. Measured on hardware on 2026-09-16, per lensbreak's decision record. The capture showed the glasses opening `0x8015` for a sender while the phone held `0x8015` for svc28, and both channels carried traffic. The decision is in the desktop client's records of 2026-09-16.

## Channel registry

`ChannelRegistry` answers one question: which service is this channel talking to, right now. It has four operations.

1. `bindLocal` records the service of a channel this side opened. `openChannel` calls it.
2. `bindInbound` records the service named on a frame from the peer. `GlassesSession` calls it when a frame has a service tag. A peer names its service on the first message of a channel only, so later frames read service 0 and need this lookup.
3. `serviceForInbound` returns the service for an inbound channel, or 0 when nothing has named one.
4. `closeInbound` removes a peer binding when a frame sets `isClosed`. `DataXConnection.receive` calls it.

Visor never removes a local binding. Visor never sends a close frame, so no local channel is released in the current code. Channel ids are not reused within one connection.

`DataXConnection.sendOnService` keeps one channel per service for each connection. The comment in the code says the glasses answer on every open channel of a service. One channel per request multiplied every reply.

Confidence: from code. The decision to keep two maps and drop the settle is recorded in the desktop client's decision of 2026-09-16. Visor follows it. The settle that lensbreak waited for, 1.5 seconds before the ready state, is zero in Visor. `GlassesSession` requires it to be zero.

## Opening and closing channels

Opening a channel:

1. The phone calls `openChannel(service)`. The registry allocates the next id with the originator bit set and binds it to the service.
2. The first message on the channel carries the service tag and the type tag.
3. Replies from the peer come on the mirror id with bit 15 clear.

Closing a channel:

1. A frame with service id 0 (tag 1 with value 0) or the closed form of the type tag (tag 4) sets `isClosed`.
2. On receive, `DataXConnection.deliver` removes the peer binding for that channel.
3. `GlassesSession` drops an empty close frame. It does not publish one as service data.

The glasses open their own channels on their own. The sequence below shows two channels with the same low number, one from each side.

```mermaid
sequenceDiagram
  participant Phone
  participant Glasses
  Phone->>Glasses: 0x8002 opens svc28 with type tag
  Glasses->>Phone: 0x0002 reply on the phone channel
  Glasses->>Phone: 0x8002 opens svc20 with type tag
  Phone->>Glasses: 0x0002 status success on the glasses channel
  Phone->>Glasses: 0x8002 message with no tags stays on svc28
  Glasses->>Phone: 0x0002 reply to the no-tag message
```

The sequence shows two channels that both use low number 2. The phone opened `0x8002` for svc28. The glasses opened their own `0x8002` for svc20. Each side keeps the two in separate maps, so the frames do not mix. The phone answers the glasses' channel on its mirror `0x0002`.

Confidence: from code for the registry. Verified on hardware for the originator rule and the mirror replies, as in the previous section.

## Status frames

A status frame is a bare header with an error tag and no payload. It goes on the mirror of the channel it answers. Success is `0x1000`. `DataXConnection.sendStatus` builds the frame. The example in the earlier section is the success frame on channel `0x0002`.

A status other than success is reported as a protocol error by `GlassesSession`, with the service and the code. The session keeps reading.

Confidence: from code. Verified for success.

## Error codes on a channel

These codes arrive as the error tag of a status frame. Their names come from the Meta AI app's DataX library, as read from the Meta AI app. Visor does not define most of them.

| Code | Name | Meaning |
|---|---|---|
| `0x1000` | SUCCESS | The peer accepted the message. Trust results use the same value. |
| `0xC001` | service_not_found | The service is not registered on this stream. On a link without a scope, every service except 30, 36 and 79 answers this. |
| `0xC004` | | Bad or oversized data. |
| `0xD001` | unknown_type | The service exists, but it does not handle that message type. |
| `0xD004` | | The message type is wrong for a request, for example a response type. |
| `0xD010` | | Bad request. The protobuf body failed to parse. |
| `0xE001` | write_would_block | The peer could not take the write. |

Where Visor and the sources meet these codes:

- `0xC001` is the code Visor sends to the glasses' pushes on services 30 and 79. Visor does this in `GlassesSession.handleMessage`. Visor hosts neither service.
- `0xD001` does not mean one thing everywhere. On service 31, the settings service, lensbreak's notes say the dispatcher returns it for two cases. One is an unknown message type. The other is a type-2 body that fails to parse.
- `0xD010` shows up on a Wi-Fi join. lensbreak's `atc_wifi.py` says the glasses reject a `JoinWifiDirectGroup` message with `0xD010` when field 4 is missing, instead of answering a status.

Confidence: the names are from the Meta AI app's DataX library, read from the Meta AI app. From code for what Visor sends and reports. Observed on the wire for `0xC001` on the glasses' pushes, per lensbreak's notes. Observed on the wire for `0xD010` on the Wi-Fi join, per lensbreak's notes.

## What the glasses open after link setup

After link setup, the glasses push channels of their own. Visor's session and lensbreak handle them in different ways.

| Push from the glasses | Visor | lensbreak |
|---|---|---|
| svc36 type 4096 or 4097 on their own channel | Acknowledged with success as trust. See [Identity-and-trust](Identity-and-trust). | Acknowledged with success as trust. |
| svc30 (device-peer trust) | Answered `0xC001`. | Answered `0xC001`. |
| svc79 (constellation auth) | Answered `0xC001`. | Answered `0xC001`. No svc79 of its own is sent. |
| Any other service | Not answered, unless a responder is registered for it. | Answered `0xC001` on every such push. |

Visor's trust exchange acknowledges any svc36 push of type 4096 or 4097 on a channel with bit 15 set. The content of the push is not checked. The glasses also push a message of type 4096 with a body of about 551 bytes after a change of owner. lensbreak measured this on 2026-09-15. The size suggests a certificate. That reading is inferred.

After the trust exchange, Visor waits for the glasses' EndLinkSetup on channel `0x8001`. It answers it with success on `0x0001`. Then it drains messages that are already decoded. It does not wait a fixed time. lensbreak's 1.5 second settle is not used.

Confidence: from code for Visor and for lensbreak's readout rules. The reply order for svc36, svc30 and svc79 is observed on the wire, from the Meta AI app's captured reconnect that lensbreak follows. The glasses opening svc20 on their own was observed on hardware on 2026-09-12, per lensbreak's notes. What the glasses do when a push gets no answer in Visor is unknown.

## Open questions

- Visor does not answer glasses pushes on services other than 30 and 79. lensbreak answers them with `0xC001`. What the glasses do with an unanswered push is not checked on hardware.
- Visor tags the message type on most outbound messages. lensbreak says bare continuations are expected. The audio burst case is not rechecked in Visor.
- lensbreak's `datax.md` describes a high-water mark that the registry does not implement. Neither client has one. The counter has no guard at `0x8000`. It is inferred that this cannot happen, because the counter restarts on each connection and a connection opens few channels. That is not measured.
- `0xD001` has more than one meaning, and its meaning depends on the service. The sources do not say how to tell them apart on a given channel.
- The 551-byte type 4096 push from the glasses is not parsed by either client. Its content is unknown.
- Local channel bindings are never removed. A long session that opens many channels would keep them. Not measured.
- The Meta AI app's library names `0xC001`, `0xD001` and `0xD010`. The sources do not give a full table of codes for each service.
