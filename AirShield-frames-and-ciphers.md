AirShield is the layer that seals every DataX message after link setup. This page covers the frame layout byte by byte, the difference between DATA and COMMAND frames, the padding, the cipher and its per-direction state, and what the phone does with a bad frame. The keys come from [Link-setup-and-AirShield](Link-setup-and-AirShield).

## The frame header byte

Every frame after the handshake starts with one byte. The top two bits give the frame type and the low six bits give the stream id. [Framing.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Framing.kt) holds the masks (`TYPE_MASK` 0xC0, `STREAM_MASK` 0x3F). [Constants.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Constants.kt) holds the type values.

| Bits | Byte range | Type | Body |
|---|---|---|---|
| 01 | 0x40 to 0x7F | DATA | Sealed frame, described below |
| 10 | 0x80 to 0xBF | COMMAND | One code byte after the header byte |
| 00 | 0x00 to 0x3F | not pinned | No value observed |
| 11 | 0xC0 to 0xFF | not pinned | No value observed |

Visor sends every DATA frame on stream 0, so the header byte is 0x40. The desktop client also uses stream 0 only. The protocol has relay sub-streams with ids up to 63, and neither client uses them.

Confidence: verified for the DATA byte value (captured frames, desktop client, 2026-06-11 and later). The COMMAND body and the unpinned slots are from code and from the desktop client's notes.

## DATA frame layout

A DATA frame is one header byte, an 8-byte tag, a one-byte block count and the ciphertext. The table shows the offsets for a frame with `n` ciphertext blocks, where the block count byte holds `n - 1`.

| Offset | Length | Field | Value |
|---|---|---|---|
| 0 | 1 | header | 0x40 OR stream id, 0x40 for stream 0 |
| 1 | 8 | tag | First 8 bytes of HMAC-SHA-256, see MAC input below |
| 9 | 1 | block count | `n - 1`, 0 to 255 |
| 10 | 16 x n | ciphertext | AES-256-CBC output, whole blocks |

The SDU length of a DATA frame is 10 + 16 x n. `Sdu.kt` in the transport module computes this from the first byte and the block count at offset 9. The desktop client's notes give the same length without the header byte, as 9 + 16 x n. Both count the same bytes from different starts.

A frame holds at most 256 blocks, so at most 4095 bytes of plaintext fit in one frame, because the padding always takes at least one byte.

Example from the handshake page, the sealed EndLinkSetup with a 46-byte plaintext:

```
40                        header byte, stream 0
<8 bytes>                 tag
02                        block count, 3 blocks
<48 bytes>                ciphertext of 46 bytes plus 2 pad bytes C2 C2
```

That is 58 bytes on the wire. Confidence: verified for 58 bytes (desktop client capture, 2026-09-12). The layout is from code.

### The MAC input

The tag covers a counter, the block count and the ciphertext. The counter is never sent. It is built as follows:

| Part | Bytes | Notes |
|---|---|---|
| Counter prefix | `02 02 00 00` | The constant 0x00000202, little endian |
| Sequence | 4 bytes | Per-direction counter, little endian |
| Block count | 1 byte | The byte at offset 9 |
| Ciphertext | 16 x n bytes | Exactly what sits at offset 10 |

The HMAC key is the direction's HMAC key. The tag is the first 8 bytes of the output. For sequence 0x00001234 the counter is `02 02 00 00 34 12 00 00`. Confidence: verified (desktop client, 8 received frames from 2 sessions all verified on 2026-06-11). `AirShieldCipher` in [Cipher.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Cipher.kt) builds the same input.

## DATA and COMMAND frames

A DATA frame goes to the DataX layer after it is unsealed. A COMMAND frame is cleartext control. Its body is one code byte, and the frame header carries the stream id, so the frame looks like `[0x80 | stream][code]` on the wire. `SecureLink.receive` skips every frame whose type is not DATA. It keeps the code of the last one in `lastCommand`, and `GlassesSession` uses that code to name a stream-0 LOST in the failure reason.

The stream command codes, from `StreamCommand` in `Constants.kt`:

| Code | Name | Meaning in the code |
|---|---|---|
| 0 | OPEN | Open a stream |
| 1 | LOST | Stream lost, the glasses' teardown signal |
| 2 | REJECTED | Stream refused |
| 3 | NO_ROUTE | No route to the stream |
| 4 | OPEN_TO_ADVERTISE | Open to advertise |
| 5 | CONNECT | Connect |
| 0x80 | ADVERTISEMENT | Long form: a two-byte length, then up to 1024 bytes |

### The COMMAND frame collides with DataX

A COMMAND frame never reaches `SecureLink.receive` if the transport cannot frame it first. [SduStream.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/SduStream.kt) measures every SDU with `Sdu.length`. That function treats any first byte with bit 7 set as a DataX header, so a COMMAND header byte reads as a DataX length:

- DataX length = 4 + (((first & 0x3F) << 8) | second).
- For stream 0 with LOST, `80 01`, the length is 4 + 1 = 5 bytes.
- The reader takes 5 bytes, so it consumes 3 bytes of the next SDU, and the stream is out of step after that.

The desktop client's notes describe the same collision and call it the most likely way its client hangs. It is not seen in captures. Visor has no branch for this case either, so this is a known gap, not a fixed one.

Confidence: from code for the collision (computed from `Sdu.length`). Not seen in captures for the consequence, so the effect on hardware is unknown.

### Unpinned type bits

`Sdu.length` throws `TransportUnframeableException` for a first byte in 0x00 to 0x3F. It treats 0xC0 to 0xFF as DataX, because bit 7 is set. A frame with type bits 11 would therefore be read as DataX. Nothing has been seen with those bits.

## Padding

The plaintext gets a modified PKCS#7 pad before encryption. The pad length is `16 - (n mod 16)`, so it runs from 1 to 16, and an aligned plaintext gains a whole block. Every pad byte holds `pad_len + 0xC0`:

| Plaintext length | Pad length | Pad bytes | Ciphertext length |
|---|---|---|---|
| 46 | 2 | `C2 C2` | 48 |
| 32 | 16 | `D0` repeated 16 times | 48 |
| 8 | 8 | `C8` repeated 8 times | 16 |

To read a pad, the decoder takes the last byte and computes `pad_len = last + 0x40`, modulo 256. `AirShieldCipher.unpad` in `Cipher.kt` checks the length range and that every pad byte matches.

The phone does not check padding on receive. `SecureLink.receive` calls `unseal` with `verifyUnpad = false`, because the glasses pad only when the plaintext is not block aligned. The desktop client observed this on the wire on 2026-06-12. The DataX layer finds the message ends from the header lengths. Its `withoutPad` helper strips a tail only when the last byte fits the rule and the run matches. [DataXConnection.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/DataXConnection.kt) holds that code.

Confidence: verified for the unaligned-only padding (desktop client, 2026-06-12). The receive-side behavior is from code.

## The cipher

The cipher is AES-256 in CBC mode, with the padding done by hand, and HMAC-SHA-256 over the ciphertext. The construction is encrypt then MAC. Verification uses `MessageDigest.isEqual`, which runs in constant time.

Each direction has its own state. Nothing is shared between the two directions except the shared secret that produced their keys:

| State | Send | Receive |
|---|---|---|
| AES key | Send key, 32 bytes, from the phone's nonce and seed | Receive key, 32 bytes, from the glasses' seed and the phone's nonce |
| HMAC key | Send key, 32 bytes, derived with the "hmac_derive" salt | Receive key, 32 bytes, derived with the "hmac_derive" salt |
| CBC IV | Starts at the phone's preamble IV, then the last ciphertext block of each frame | Starts at the glasses' `iv` field, then the last ciphertext block of each frame |
| Sequence | Starts at the phone's random base, plus 1 per frame | Starts at the glasses' field 4, plus 1 per frame |

The sequence starts at a random value, not at zero. The phone draws its own base from four random bytes, read as little endian. The glasses send theirs in EnableEncryption field 4. The counter never resets during a link. `FrameCrypto.forkStream` copies a cipher for a relay stream, with the same keys and the sequence reset to 0. No code in this repository calls it.

The send path takes a lock, so the IV and the sequence move in step. The desktop client's notes say two writers corrupt every later frame, in both directions, with no error.

Confidence: verified for the chaining and the starting values (desktop client live frames, 2026-06-11 and 2026-06-12).

## Sending one message

This flowchart shows what `SecureLink.send` does with one DataX SDU. The state updates happen only after the frame is built, so an exception leaves the cipher where it was.

```mermaid
flowchart TD
    A["DataX SDU as plaintext"] --> B["Take the transmit lock"]
    B --> C["Pad to 16 bytes, pad byte = pad_len + 0xC0"]
    C --> D["AES-256-CBC with the send key and send IV"]
    D --> E["Block count = blocks - 1"]
    E --> F["MAC input: 02 02 00 00, sequence LE, block count, ciphertext"]
    F --> G["Tag = first 8 bytes of HMAC-SHA-256"]
    G --> H["Frame = 0x40, tag, block count, ciphertext"]
    H --> I["Send IV = last ciphertext block, sequence plus 1"]
    I --> J["Write to the transport without a cancel point"]
```

The write runs inside `withContext(NonCancellable)`, so a cancelled caller cannot leave a half-written frame. [SecureLink.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/SecureLink.kt) holds `sealAndSend`.

## Receiving one frame

This flowchart shows what `SecureLink.receive` does with one SDU from the transport. Every failure throws before the state changes.

```mermaid
flowchart TD
    A["SDU from the transport"] --> B{"Type bits 0x40?"}
    B -->|no| C["Record body byte as lastCommand, skip"]
    C --> A
    B -->|yes| D{"Length matches the block count?"}
    D -->|no| E["AuthenticationException, the attempt ends"]
    D -->|yes| F{"Tag matches the HMAC?"}
    F -->|no| E
    F -->|yes| G["AES-256-CBC decrypt with the receive IV"]
    G --> H["Advance receive IV and sequence, return plaintext"]
```

The first test is the total body length. A frame body needs at least 8 plus 1 plus 16 bytes, which is 25. Anything shorter fails with "frame too short".

## What happens on a bad frame

- Frame too short. `unseal` throws `AuthenticationException` "frame too short". No state changes.
- Length mismatch. The ciphertext length must equal `16 x (block count + 1)`. Otherwise the exception is "ciphertext length != block_count". No state changes.
- MAC mismatch. The exception is "MAC verification failed". The sequence and the IV do not advance.
- Padding. Inbound padding is not checked, so a bad pad does not raise here. It can show up later as a misframed DataX message.
- Send side. A plaintext over 4095 bytes fails with "plaintext too large for a single AirShield frame" before anything is sent.

The exception does not skip the frame. `GlassesSession` catches it, publishes a `ProtocolError` and moves the phone to LOST with the exception text as the reason. The supervisor then reconnects with backoff and makes new keys. [GlassesSession.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/GlassesSession.kt) holds that path.

Because the MAC covers the sequence and the IV chains, one lost or changed frame makes every later frame fail. This follows from the code. It is not seen on hardware. The desktop client's `unseal` raises the same exception in the same place.

Confidence: from code for every exception and for the reconnect. The glasses' behavior after a bad MAC is not seen in captures.

## Open questions

- Whether COMMAND frames arrive over Bluetooth at all (unknown, the desktop client has none in its captures). If they do, the `Sdu.length` collision decides what the reader does.
- The effect of the collision on hardware: whether the reader blocks, desyncs or reports an error (unknown).
- Whether the glasses send COMMAND codes other than the stream-0 LOST (unknown).
- What the glasses do after a MAC failure on their side, and whether they close the link or answer (unknown).
- Whether the glasses ever send frames with type bits 00 or 11 (unknown, not seen in captures).
- Whether the glasses use relay sub-streams that need `forkStream` (unknown, the session does not call it).
- Whether the glasses' 4096-byte Wi-Fi chunks have the same frame limit as Bluetooth chunks (unknown here, see [Wi-Fi-Direct](Wi-Fi-Direct)).
