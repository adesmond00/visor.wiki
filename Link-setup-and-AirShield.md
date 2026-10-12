Link setup is the handshake on service 5. It runs once per link, before any DataX message is encrypted, and it installs the keys that [AirShield-frames-and-ciphers](AirShield-frames-and-ciphers) uses for every later frame. This page covers the three link-setup messages, the key exchange and the channel binding that the svc36 trust exchange signs. It also covers EndLinkSetup and its UUID rule, the phone-side states, and what each failure looks like on the wire.

## Where the handshake sits

Each handshake message is a DataX message sent as a whole SDU. There is no AirShield frame byte in front of it. The first byte is the DataX header, and its top bit (`hasExtension`) is set because every handshake message carries tags. The only frames that carry the AirShield type byte are the sealed ones that follow the handshake. Visor builds these messages in [SecureLink.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/SecureLink.kt). The same code runs over every transport in `core/transport`, because it only sees a `Transport`.

The link setup code makes no network call. Meta takes no part in anything on this page.

Confidence: verified for the message order and channels (captured on hardware 2026-09-12 by the desktop client lensbreak, and Visor connects to real glasses as of 2026-10-05).

## Message order

The phone sends two messages, reads the glasses' two messages, computes the keys, runs trust and only then sends EndLinkSetup. The glasses' own EndLinkSetup comes after ours, and the phone answers it.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Phone->>Glasses: RequestEncryption (ch 0x8001, svc 5, type 1)
    Phone->>Glasses: EnableEncryption (ch 0x0001, type 2)
    Glasses-->>Phone: RequestEncryption (ch 0x8001, svc 5, type 1)
    Glasses-->>Phone: EnableEncryption (ch 0x0001, type 2)
    Note over Phone,Glasses: ECDH and key schedule, nothing sent
    Phone->>Glasses: svc36 trust exchange (sealed DATA)
    Phone->>Glasses: EndLinkSetup (sealed, ch 0x8001, type 0x1000)
    Glasses-->>Phone: EndLinkSetup (sealed, ch 0x8001, type 0x1000)
    Phone->>Glasses: status 0x1000 on mirror ch 0x0001 (sealed)
    Note over Phone,Glasses: READY
```

The sequence in code, with the names used in [SecureLink.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/SecureLink.kt):

1. The phone draws an ephemeral P-256 key pair, a 16-byte challenge, a 32-byte seed, a 16-byte IV and a random 32-bit sequence start.
2. The phone sends RequestEncryption on channel 0x8001. This is the only handshake message that carries the service tag (5).
3. The phone sends EnableEncryption on channel 0x0001 at once. It does not wait for the glasses, because it depends only on the phone's own values.
4. The phone reads up to 8 SDUs. It matches the glasses' messages by message type 1 and 2, not by channel. A DATA frame that arrives in this loop is queued and handled after `open()` returns.
5. The phone computes the shared secret from its private key and the glasses' EnableEncryption public key.
6. The phone derives one key set for each direction.
7. The phone keeps the channel binding material. Nothing is sent.
8. The phone runs the svc36 trust exchange. Its signature covers the channel binding.
9. The phone sends EndLinkSetup as the first sealed frame.
10. The phone waits up to 5 seconds for the glasses' EndLinkSetup and answers it.
11. The phone publishes READY. The settle before READY is 0 milliseconds.

Confidence: verified for steps 2 to 3 and 9 to 10 (lensbreak captures, 2026-09-12). Steps 4, 8 and 11 are from code.

## Message encodings

The messages use protobuf-lite field numbers. `Wire.kt` encodes them with varint (wire type 0) and length-delimited bytes (wire type 2). Visor's `Messages.kt` holds the encoders. The field set matches what the official app sends, as the code comments say.

### RequestEncryption (message type 1, channel 0x8001)

| Field | Type | Phone sends | Notes |
|---|---|---|---|
| 1 | bytes, 64 | ephemeral public key, `x` then `y`, 32 bytes each, no `0x04` prefix | Big-endian, fixed width |
| 2 | bytes, 16 | challenge | The nonce for the phone's receive keys |
| 3 | varint | 0 | Curve, 0 is secp256r1 |
| 4 | varint | 31 | Supported parameters |
| 5 | bytes, repeated | none | Key hints, absent in Visor |
| 6 | varint | omitted | Quirks, omitted when zero |
| 7 | varint | 16 | AirShield version, see open questions |

The glasses' RequestEncryption differs in one place: its field 5 holds one key hint in the 2026-09-12 capture, and its field 7 is 17.

### EnableEncryption (message type 2, channel 0x0001)

| Field | Type | Phone sends | Notes |
|---|---|---|---|
| 1 | bytes, 64 | ephemeral public key, same as in RequestEncryption | Used for ECDH |
| 2 | bytes, 32 | seed | Random |
| 3 | bytes, 16 | IV | Random, the initial CBC IV for the phone's direction |
| 4 | varint, unsigned 32 bit | base | Random, the initial sequence number for the phone's direction |
| 5 | varint | 31 | Parameters. The glasses drop the phone's frames when this is 1 |
| 6 to 9 | varint | omitted | Quirks and link setup fields, omitted when zero |

The glasses send fields 7 and 8 as well (phased link setup supported, and a supported services bitmask). Visor decodes them and does not use them.

### EndLinkSetup (message type 0x1000, channel 0x8001)

| Field | Type | Value | Notes |
|---|---|---|---|
| 1 | varint | 1 | `asMain`, 1 on every connect |
| 2 | bytes, 16 | scope UUID | RFC 4122 version 4, see below |
| 3 | bytes, 16 | lease UUID | RFC 4122 version 4, see below |

Field 4 (repeated user data) exists in the encoder but Visor does not send it.

### Sizes and header bytes

The DataX header is 4 bytes. Each tag adds 4 bytes. The payload length in the header counts everything after the 4 fixed bytes. The table gives the SDU size for each message. Visor's sizes are computed from the code, and the lensbreak capture from 2026-09-12 agrees with them.

| Message | Channel | Tags | Protobuf bytes | SDU bytes |
|---|---|---|---|---|
| RequestEncryption (no key hint) | 0x8001 | svc 5, type 1 | 90 | 102 |
| EnableEncryption | 0x0001 | type 2 | 121 plus the length of field 4 | 129 plus that length |
| EndLinkSetup, plaintext | 0x8001 | type 0x1000 | 38 | 46, then 58 on the wire when sealed |

The EnableEncryption size depends on the random base. The field 4 varint is 1 to 5 bytes. The 134-byte EnableEncryption in the capture implies a 5-byte base.

RequestEncryption header, 12 bytes:

```
80 62 80 01 81 00 00 05 02 00 00 01
```

- `80 62`: `hasExtension` set, payload length 0x062 = 98 (8 bytes of tags plus 90 bytes of protobuf).
- `80 01`: channel 0x8001.
- `81 00 00 05`: tag 1 (service id), continuation bit set, value 5.
- `02 00 00 01`: tag 2 (message type), last tag, value 1.

EnableEncryption header, 8 bytes, with a 5-byte base:

```
80 82 00 01 02 00 00 02
```

The payload length is 0x82 = 130, which is 4 bytes of tags plus 126 bytes of protobuf. There is no service tag.

EndLinkSetup plaintext header and body, 46 bytes:

```
80 2A 80 01 02 00 10 00
08 01
12 10 <16 bytes scope UUID>
1A 10 <16 bytes lease UUID>
```

The message type tag holds 0x1000 in its 16-bit value.

Confidence: verified for the three sizes that the lensbreak capture measured (102, 134 and 58 on the wire). The byte layouts are from code.

## Key exchange and key schedule

Both sides use secp256r1 (NIST P-256). The public key on the wire is 64 bytes, `x` then `y`, with no `0x04` prefix. [Ecdh.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Ecdh.kt) pads each coordinate to 32 bytes, because a `BigInteger` may carry a sign byte or lose a leading zero.

The shared secret `S` is the 32-byte `x` coordinate of the ECDH point. The phone uses its ephemeral private key and the glasses' EnableEncryption field 1. It does not use the glasses' RequestEncryption key. Each direction then derives its own keys with HKDF over SHA-256:

```
salt_aes  = SHA-256(nonce || seed)
salt_hmac = SHA-256(seed || nonce || "hmac_derive")
PRK_aes   = HMAC-SHA-256(key = salt_aes,  data = S)
PRK_hmac  = HMAC-SHA-256(key = salt_hmac, data = S)
aes_key   = HKDF-Expand(PRK_aes,  "AirShield", 32)
hmac_key  = HKDF-Expand(PRK_hmac, "AirShield", 32)
```

The two keys differ only in their salt. The info string is `AirShield` for both. Visor's [Kdf.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Kdf.kt) computes this. For 32 bytes the expand step is one HMAC block with the counter byte 0x01.

The inputs cross between the two peers. The nonce is the receiver's challenge. The seed, IV and starting sequence come from the sender:

| Direction | Nonce | Seed | Initial IV | Starting sequence |
|---|---|---|---|---|
| Glasses to phone (receive) | the phone's RequestEncryption challenge | glasses EnableEncryption field 2 | glasses field 3 | glasses field 4 |
| Phone to glasses (send) | glasses RequestEncryption field 2 | the phone's seed | the phone's IV | the phone's random sequence |

The two directions share `S` and nothing else. Each has its own AES-256 key, its own HMAC-SHA-256 key, its own IV chain and its own sequence counter. [SecureLink.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/SecureLink.kt) builds the two `FrameCrypto` objects in `open()`.

Confidence: verified. The key schedule was confirmed live on hardware on 2026-06-11, in the work that came before lensbreak, and the cross of inputs on 2026-06-12. Visor uses the same construction and connects to the glasses.

## Channel binding

The channel binding is a 32-byte digest of the handshake values. The svc36 trust exchange signs this digest on every connect. The digest mixes the glasses' challenge and RequestEncryption key with the phone's seed and key:

```
binding = SHA-256( SHA-256(glasses challenge || glasses RequestEncryption key)
                 || SHA-256(phone seed || phone public key) )
```

[Binding.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Binding.kt) computes it in `primary()`. [Trust.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Trust.kt) signs the digest with `NONEwithECDSA` and places the result in the svc36 message. The message layout is on [Identity-and-trust](Identity-and-trust).

Every input is a public handshake value. The digest needs no private key, so anyone holding the handshake messages can recompute it. Each connect makes new ephemeral keys, so each connect makes a new digest and a new signature.

`Binding.kt` also lists eight alternate inputs. Visor sends only `primary()` and never tries the alternates. The desktop client's notes record that two of the alternates drew the glasses' rejection `0x1043` INVALID_APP_IDENTITY on the wire.

Confidence: the desktop client uses `primary()` as its default, and its notes say the official app signs the same value (from code). Visor copies that choice and has worked on real glasses since 2026-10-05, which needs the trust exchange to pass (inferred). The two rejected alternates were observed on the wire by the desktop client.

## EndLinkSetup and the UUID rule

The phone sends EndLinkSetup after trust. Its scope UUID and lease UUID must both be RFC 4122 version 4 UUIDs. The glasses check the two UUIDs with `atc::UUID::valid()`, which tests:

- `(b[6] & 0xf0) == 0x40`
- `(b[8] & 0xc0) == 0x80`

In [Messages.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Messages.kt), `LinkUuid.random()` takes the bytes of `UUID.randomUUID()`, which are version 4 by construction. `LinkUuid.isValid` checks both bits. `EndLinkSetup.encode` refuses an invalid UUID, and `SecureLink.finishLinkSetup` checks both UUIDs before it seals the message. Visor's own UUIDs cannot fail these checks, so the guards are a tripwire against a future change.

The rule matters because the glasses fail silently. A random 16-byte value passes both bit tests one time in 64, so two random UUIDs pass together about one time in 4096. The desktop client observed the result on hardware: link setup completes, then every service answers `service_not_found`, and the channel is torn down. This looks like a permissions problem. The rule is read from the firmware, and the failure was observed on the wire.

### Why EndLinkSetup follows trust

The phone sends EndLinkSetup only after the svc36 trust exchange. The desktop client observed the other order on hardware: a stream-0 LOST followed by silence, or `service_not_found` on every service. The stated reason is that the glasses assign a scope to the peer when they process EndLinkSetup, and the peer has no scope until trust gives it one. The reason is inferred from those symptoms. No firmware code for it was read.

### Answering the glasses' EndLinkSetup

The glasses send their own EndLinkSetup on channel 0x8001 after ours. The phone must answer with a DataX status frame on the mirror channel. The mirror clears the secure bit, so channel 0x8001 maps to 0x0001. The status carries error id 0x1000 with no payload:

```
80 04 00 01 03 00 10 00
```

That is 8 bytes of plaintext. It is padded to 16 bytes and sealed, so the frame on the wire is 26 bytes. A desktop client capture recorded the glasses emitting a stream-0 LOST about one millisecond after an unanswered EndLinkSetup. Visor's `GlassesSession.answerTheirEndLinkSetup` sends the answer before it settles and publishes READY.

Confidence: verified for the order and for the answer (lensbreak captures and status runs, 2026-09-12). The UUID check on the glasses is read from the firmware, and the Visor guard is from code.

## Phone state machine

The phone publishes `LinkState` values from [Events.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/Events.kt). The states are below. Any error during a connect attempt moves the phone to LOST, and the supervisor restarts the attempt after a backoff.

```mermaid
stateDiagram-v2
    [*] --> CONNECTING
    CONNECTING --> LINK_SETUP: transport connected
    CONNECTING --> LOST: connect failed
    LINK_SETUP --> TRUST: open done, trust runs
    LINK_SETUP --> READY: open done, no trust exchange
    LINK_SETUP --> LOST: open failed or deadline
    TRUST --> READY: trust done, EndLinkSetup answered
    TRUST --> LOST: error or deadline
    READY --> LOST: read failed
    READY --> DISCONNECTED: stop
    LOST --> CONNECTING: backoff 1, 2, 4, 8 s
    DISCONNECTED --> [*]
```

The backoff resets only after an attempt reached READY. An incomplete trust result does not move the phone to LOST. It publishes a `ProtocolError` and goes on to READY, because the glasses decide what to do next.

Confidence: from code ([GlassesSession.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/GlassesSession.kt), `runOnce` and `supervise`).

## Timings

| Step | Value | Where | Source |
|---|---|---|---|
| Glasses' two handshake messages | frames 1 to 4 at 0 to 87 ms elapsed | 2026-09-12 capture | verified |
| Trust exchange | 91 to 103 ms | 2026-09-12 capture, frames 5 to 10 | verified |
| Our EndLinkSetup | 103 ms | 2026-09-12 capture, frame 11 | verified |
| Glasses' EndLinkSetup and our answer | 104 to 106 ms | 2026-09-12 capture, frames 12 to 14 | verified |
| Deadline for `open()` | 10 s, whole call | `LINK_SETUP_READ_TIMEOUT_MILLIS` | from code |
| Handshake reads | at most 8 SDUs | `HANDSHAKE_READS` in SecureLink.kt | from code |
| Trust verdict | 5 s | `TRUST_TIMEOUT_MILLIS` in Trust.kt | from code |
| Glasses' EndLinkSetup after ours | 5 s | `END_LINK_SETUP_TIMEOUT_MILLIS` | from code |
| Settle before READY | 0 ms, and the session refuses any other value | `CHANNEL_SETTLE_MILLIS` | from code |
| Reconnect backoff | 1, 2, 4 and 8 s, then 8 s | `BACKOFF_MILLIS` | from code |

The desktop client waited 1.5 seconds before READY until 2026-09-16, when the channel registry was fixed to key on the originator bit. The settle is 0 now. The desktop client's capture shows a 1.6-second gap before the first message after the settle. Visor has no such gap.

## Failure modes

| Symptom | What the phone does | What it looks like on the wire | Source |
|---|---|---|---|
| Neither handshake message from the glasses in 8 reads | Throws `HandshakeException`, state LOST | Our two messages, then nothing | from code. Not seen in captures |
| Glasses silent during `open()` | Watchdog closes the transport after 10 s, LOST "stopped answering during link setup" | Our two messages, then nothing | from code |
| Peer key or IV has the wrong length | Throws `IllegalArgumentException` from `Ecdh` or `Kdf`, LOST with that text | The glasses' two messages, then the phone closes the link | from code |
| Trust verdict incomplete | Publishes `ProtocolError`, continues to READY | The glasses decide. Services answer `service_not_found` | observed, desktop client |
| Glasses' EndLinkSetup missing 5 s after ours | Deadline closes the transport, LOST "did not send their EndLinkSetup" | Our EndLinkSetup, then silence | from code |
| UUID with a bad version or variant | Phone refuses to send it | Glasses tear down the channel silently, or answer `service_not_found` | observed, desktop client |
| EndLinkSetup sent before trust | Not done by Visor | Stream-0 LOST, then silence, or `service_not_found` everywhere | observed, desktop client |
| Status answer to their EndLinkSetup missing | Not expected, the phone sends it | Glasses emit stream-0 LOST about 1 ms later | observed, desktop client |

A failed link setup leaves the session with no keys, and the next attempt makes new ones. The failure reason reaches the app through `LinkStateChanged`. [Connection-lifecycle](Connection-lifecycle) covers what the app shows.

## Differences from the desktop client

- Deadlines. The desktop client bounds each socket read at 10 seconds. Visor bounds the whole `open()` call at 10 seconds, and it does not bound `transport.connect()` with that deadline. Visor's code wins for Visor.
- Settle. The desktop client waits 1.5 seconds before READY in its older decision, and 0 in its newer one from 2026-09-16. Visor uses 0 and refuses any other value. The newer decision wins.
- UUID check. The desktop client stamps the version and variant bits and does not check the UUIDs in its encoder. Visor checks them before sending. Both produce valid UUIDs.
- Writers. Visor locks the transmit path and seals inside a non-cancellable block. The desktop client relies on a single pump thread instead.
- AirShield version. Visor sends 16 in RequestEncryption field 7. The glasses sent 17 in the captures. See open questions.

## Open questions

- Whether the glasses accept an AirShield version other than 17 in field 7 (unknown, the desktop client notes it was never shown to matter).
- Whether the JDK rejects an off-curve peer key in `Ecdh.publicKeyFromRaw` (unknown, the code does not check the point).
- Whether the glasses ever send fewer than two handshake messages in their first 8 reads (unknown, not seen in captures).
- Whether the glasses' phased link setup fields (7 and 8) ever change the outcome (unknown, the desktop client never uses them).
- Whether the two glasses public keys in the handshake are always equal. The desktop client's binding module says they matched on the tested glasses only (unknown for other units).
- Whether the status answer to the glasses' EndLinkSetup is the only answer they need (inferred from the desktop client's captures).
- The reason EndLinkSetup must follow trust (inferred from observed symptoms, not from firmware code).
- Whether the 10-second deadline should also cover `transport.connect()` on a slow radio (unknown, the desktop client notes that a connect can take 20 seconds).
- Whether a COMMAND frame can arrive during link setup over Bluetooth (unknown, see [AirShield-frames-and-ciphers](AirShield-frames-and-ciphers)).
