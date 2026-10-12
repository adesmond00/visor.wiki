This page covers how the phone turns the link's byte stream into whole messages. It covers the three transports, the length rule for each framing, the COMMAND frame gap, the wire log and the link meter.

## The transports

Visor runs the same upper stack over three transports. Each one gives the phone a byte pipe, and the code above it does not change. The table lists what each transport opens and how the phone reads it.

| Transport | Visor class | How it opens | Reads | Notes |
|---|---|---|---|---|
| LE L2CAP | `BluetoothLeTransport` | Connection-oriented L2CAP channel on the LE link to the bonded glasses | Java socket stream | PSM read from GATT characteristic `05acbe9f-6f61-4ca9-80bf-c8bbb52991c0`. Falls back to 0x80 when the GATT read fails or takes longer than 6 seconds. |
| RFCOMM | `BluetoothRfcommTransport` | Socket to service UUID `8b0d2687-42a4-44cb-9436-fba3b9b96de2`, found through SDP | Java socket stream | Requires a bond, or it fails with `NOT_PAIRED`. Cancels Bluetooth discovery first. |
| TCP | `TcpTransport` | Socket to the host and port the glasses return when they join the Wi-Fi group | Buffered socket stream, 64 KiB | Connect timeout of 10 seconds. `TCP_NODELAY` on. Raw SDUs with no length prefix. |

The app tries LE first and uses RFCOMM only while no LE link is held. The factory that makes this choice is in [AndroidTransportFactory.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/connection/AndroidTransportFactory.kt). The LE transport reaches the glasses by their classic address with no scan. See [LeKeeper.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/LeKeeper.kt).

The interface is in [Transport.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/Transport.kt). `receive()` returns exactly one SDU and blocks until a whole one arrives. `close()` is safe to call twice and ends a read in progress.

Confidence: from code for the Visor transports. The RFCOMM service record was measured on hardware 2026-09-12 in the desktop client. The TCP framing was measured on hardware 2026-09-14 in the desktop client.

### Byte stream against SDUs

RFCOMM is a stream. One write of an SDU can arrive split across reads, or glued to the next SDU. The desktop client reads LE L2CAP as a SEQPACKET socket, so the kernel keeps each SDU whole there. Visor reads both radios through the Java socket stream, so it cuts SDUs on LE too. Whether an Android L2CAP stream ever returns one whole SDU per read is unknown. The reader works either way, because [SduStream.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/SduStream.kt) loops until it has every byte it asked for.

Confidence: from code. The SEQPACKET detail is from the desktop client's L2CAP module.

## Cutting the stream into SDUs

The reader needs the total length of an SDU before it can read the rest. [Sdu.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/Sdu.kt) gets that length from the first bytes. Two bytes are enough for a DataX message. An AirShield DATA frame needs ten bytes, because byte 9 holds the block count. The reader asks for the first two bytes, measures, and reads the rest.

```mermaid
flowchart TD
    A["Read 2 bytes of head"] --> B{"Bit 7 of byte 0 set?"}
    B -->|"yes"| C["DataX<br/>total = 4 + 14 bit length"]
    B -->|"no"| D{"Byte 0 and 0xC0 equals 0x40?"}
    D -->|"yes"| E{"Head has 10 bytes?"}
    E -->|"no"| F["Read 8 more bytes"]
    F --> G["AirShield DATA<br/>total = 10 + 16 x (byte 9 + 1)"]
    E -->|"yes"| G
    D -->|"no"| H["Throw TransportUnframeableException"]
    C --> I["Read total minus bytes already in head"]
    G --> I
```

The flowchart shows the length decision in [Sdu.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/Sdu.kt). Bit 7 decides first. A byte 0 of 0xC0 or higher therefore reads as DataX, because bit 7 is set. The sources do not name a type for the 0xC0 pattern, so this follows from the order of the checks.

The desktop client uses the same rule in `sdu_length` in `rfcomm.py`. The two agree on every value listed here.

Confidence: verified for the rule (desktop client, measured against the glasses 2026-09-12, and Visor running on hardware as of 2026-10-05). From code for the Visor implementation.

### DataX SDU

A DataX message sent as an SDU has no AirShield byte in front of it. Link setup messages use this form. The first four bytes are the fixed header.

| Byte | Bits | Field | Notes |
|---|---|---|---|
| 0 | 7 | `hasExtension` | Set on every link setup message |
| 0 | 6 | not read | `Header.kt` and `Sdu.kt` do not read this bit. The sources do not describe it. Unknown. |
| 0 | 5 to 0 | payload length, high 6 bits | |
| 1 | 7 to 0 | payload length, low 8 bits | 14 bit length, 16383 at most |
| 2 to 3 | 15 to 0 | channel id, big-endian | Bit 15 is the originator bit |

The total on the wire is `4 + length`. The length already counts the extension tags, so the fixed header is not added twice. Visor's `MessageInfo.wireTotal` in [Header.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Header.kt) does this sum. Adding the header length to the length gives the wrong total when extension tags are present.

Extension tags follow the fixed header. Each is four bytes. Bit 7 of byte 0 is the continuation bit, and bits 6 to 0 are the tag id. Byte 1 is used only by QoS, and bytes 2 to 3 hold a 16 bit value. The tag ids are described on [DataX-channels](DataX-channels).

Confidence: verified for the header layout (desktop client, captured frames). From code for Visor.

### AirShield DATA SDU

After the handshake, each frame starts with a stream header byte. The top two bits give the type. Visor sends DATA frames on stream 0 only.

| Offset | Size | Field | Notes |
|---|---|---|---|
| 0 | 1 byte | stream header | 0x40 ORed with the stream id, 0 to 63 |
| 1 to 8 | 8 bytes | tag | Authentication tag. See [AirShield-frames-and-ciphers](AirShield-frames-and-ciphers). |
| 9 | 1 byte | block count | Number of 16 byte ciphertext blocks, minus one |
| 10 onward | 16 x (byte 9 + 1) | ciphertext | AES-256-CBC |

The total is `10 + 16 * (byte 9 + 1)`. The smallest DATA frame is 26 bytes. The largest is 4106 bytes, when byte 9 is 255.

The desktop client's AirShield notes count the same frame from the byte after the stream header, as `9 + 16 * (block count + 1)`. The wire length is the same. Only the starting point differs.

Confidence: verified for the layout (desktop client, captured frames). From code for Visor.

### COMMAND SDU

A COMMAND frame is two bytes in its basic form. The first byte is 0x80 ORed with the stream id. The second byte is the command code.

| Code | Name | Meaning |
|---|---|---|
| 0 | OPEN | Open a substream |
| 1 | LOST | Stream lost. Stream 0 LOST after EndLinkSetup is a normal teardown. |
| 2 | REJECTED | Stream refused |
| 3 | NO_ROUTE | No route to the stream |
| 4 | OPEN_TO_ADVERTISE | Open to advertise |
| 5 | CONNECT | Connect |
| 0x80 | ADVERTISEMENT | Long form: two byte length, then up to 1024 bytes of payload |

The codes are in [Constants.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Constants.kt) as `StreamCommand`. Confidence: from code. The meaning of stream 0 LOST is verified (desktop client, after EndLinkSetup).

### The COMMAND frame collision

A COMMAND frame has bit 7 set, the same as a DataX message. The length rule reads it as DataX, and it takes the command code as the low byte of the length. The result is never 2. The four examples below come from the desktop client's notes, and the arithmetic follows from the rule in `Sdu.kt`.

| Frame bytes | Stream | Command | Real length | Length the rule computes |
|---|---|---|---|---|
| `0x8002` | 0 | REJECTED | 2 | 6 |
| `0x8102` | 1 | REJECTED | 2 | 262 |
| `0x8502` | 5 | REJECTED | 2 | 1286 |
| `0xBF02` | 63 | REJECTED | 2 | 16134 |

The sequence shows what the reader does when a COMMAND frame is followed by a DATA frame.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Glasses->>Phone: COMMAND 0x8002, REJECTED, 2 bytes
    Glasses->>Phone: DATA frame, 26 bytes or more
    Note over Phone: The rule computes 6 bytes for the COMMAND
    Note over Phone: The first 4 bytes of the DATA frame are taken as its tail
    Note over Phone: The next read starts inside the DATA frame
```

The rule has no way to tell the two framings apart from the first two bytes. The desktop client's notes say the reader then either blocks for bytes that do not come, or swallows the frames that follow.

Visor has no branch for COMMAND frames either. Its `Sdu.length` gives the same values as the table. From code, a COMMAND frame on any of the three transports leaves the stream out of step. Inferred from that code: the next read either waits for bytes that do not come, or throws `TransportUnframeableException`.

`SecureLink.receive()` does have a COMMAND branch. It records the code in `lastCommand`. That branch sees only SDUs that `Sdu.kt` returns intact, and the framing never returns a COMMAND frame that way. `GlassesSession` adds the text "the glasses signalled stream 0 LOST" to a failure reason only when `lastCommand` is 1. In the code as written, that text needs a COMMAND frame the framing does not produce intact.

One other input reaches the branch. A DataX SDU that arrives after encryption is not a DATA frame, so `receive()` skips it and records its second byte as a command code. Inferred from the code. No such frame appears in the captures the desktop client cites.

The desktop client's notes propose a way to resolve the collision by session phase. Before encryption, bit 7 means DataX. After encryption, it would mean COMMAND. Visor does not use this idea. The notes say it is a lead, and it rests on one unit and three hardware runs.

Confidence: from code for Visor's behavior. Unknown whether the glasses send COMMAND frames over RFCOMM, LE or TCP. The captures cited by the desktop client contain none.

## Wire log

Every SDU in both directions can go to a `WireLog`. The interface is in [WireLog.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/WireLog.kt). The app writes the log only in debug builds, to `wire.log` in the app's files directory. The wiring is in [ConnectionModule.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/di/ConnectionModule.kt).

Each line holds one SDU:

```
tx 1728740000.123 102 <hex of the 102 bytes>
```

| Field | Content |
|---|---|
| direction | `tx` for a frame the phone sent, `rx` for a frame it received |
| timestamp | Epoch seconds and milliseconds, from `System.currentTimeMillis()` |
| length | SDU length in bytes |
| hex | The whole SDU in lowercase hex, with no spaces |

The line format matches the desktop client's log, so a phone run can be diffed against a desktop run. Confidence: from code for both.

Behavior to know when reading the log:

- The phone logs an outbound SDU before it writes it, so a failed write still appears.
- The phone logs an inbound SDU only after the whole SDU has arrived. A read cut short by a closed link leaves no line.
- DATA frames appear as ciphertext. The log holds no keys.
- The file is appended to across connects. When it is 64 MiB or larger at start, the next start truncates it.
- The writer flushes at most every 250 milliseconds. The last part of a session can be missing after a crash.
- TCP frames do not reach `wire.log`. The factory passes the link meter to `TcpTransport`, and the file log goes only to RFCOMM and LE.

## Link meter

`LinkMeter` is a `WireLog` that counts inbound SDUs. It keeps two values: `lastRxAt`, the epoch milliseconds of the last inbound SDU, and `rxBytes`, the sum of inbound SDU lengths with their headers. The class is in [LinkMeter.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/LinkMeter.kt).

Only the Wi-Fi transport gets the meter. The live view reads it for its diagnostics line, which reports how long ago the last bytes arrived on the Wi-Fi link. The live view is in [LiveStream.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/LiveStream.kt). The meter counts the handshake SDUs too, because it sees every inbound SDU.

Confidence: from code.

## Errors from the transport

The transport raises three kinds of error. The session turns each one into a link state.

| Error | When it is raised |
|---|---|
| `TransportConnectException` with a `ConnectFailure` | The link will not open. The reasons are `BLUETOOTH_UNSUPPORTED`, `BLUETOOTH_OFF`, `PERMISSION_REFUSED`, `BAD_ADDRESS`, `NOT_PAIRED` and `NO_ANSWER`. |
| `TransportClosedException` | A read returns no bytes, the local end closes, or a write fails. The message gives the bytes read so far. |
| `TransportUnframeableException` | The leading byte of an SDU matches neither the DataX rule nor the AirShield rule. The byte is kept on the exception. |

The reasons are defined in [Transport.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/Transport.kt). Confidence: from code.

## Where the sources differ

- AirShield length. The desktop client's AirShield note counts the body after the stream header. Visor and the desktop client's `rfcomm.py` count the whole frame. The wire length agrees. Visor's rule is the one this page describes.
- RFCOMM channel. The desktop client connects to RFCOMM channel 7 directly. Visor connects by the service UUID, which SDP maps to a channel. Both worked on the unit tested. The `META_RFCOMM_CHANNEL` constant in Visor is not read by any code. Confidence: verified for the desktop client path, from code for Visor.
- Read rule. The desktop client's notes warn that bytes buffered in user space hide SDUs from `select()`. Visor reads by blocking on the stream and does not call `select()`, so that warning does not apply to Visor. From code.

## Open questions

- Whether the glasses send COMMAND frames over RFCOMM, LE or TCP. Unknown. The desktop client's captures contain none.
- Whether an Android L2CAP stream ever returns more than one SDU per read. Unknown. The reader handles either case.
- What bit 6 of the DataX first byte does. Unknown.
- Whether other units publish the same RFCOMM service record as the unit tested. Unknown.
- Whether a DataX message ever arrives after encryption. Not seen in the captures cited. Visor would drop it silently. See the collision section above.
