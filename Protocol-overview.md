This page is the entry point for the glasses' protocol. It names the layers, from the radio up to the service payloads. It also shows one session as a sequence, and maps each layer to its Visor module and wiki page.

## The layers

The phone and the glasses exchange messages through four layers. Each layer carries the layer above it as opaque bytes. The diagram shows the stack from the payload at the top to the transport at the bottom.

```mermaid
flowchart TB
    P["Payload<br/>protobuf, Thrift compact, FlatBuffers, raw bytes"]
    D["DataX<br/>4 byte header, channels, services, message types"]
    A["AirShield<br/>cleartext handshake, then encrypted DATA frames"]
    T["Transport<br/>RFCOMM, LE L2CAP or TCP, cut into SDUs"]
    P --> D --> A --> T
    D -.->|"link setup only, no AirShield byte"| T
```

Confidence: from code, checked against the desktop client lensbreak, whose protocol notes match this shape.

### Transport

The transport is a byte pipe. Visor runs the same upper stack over three radios:

- LE L2CAP connection-oriented channel. This is the primary path in the app. The phone holds an LE link to the bonded glasses and opens an L2CAP channel on it.
- Bluetooth Classic RFCOMM. The app falls back to it while no LE link is held.
- TCP over a Wi-Fi Direct group. The glasses move onto Wi-Fi after a join request sent over service 10.

Visor reads every radio as a byte stream. The transport cuts that stream into SDUs, one whole message at a time. The length rules are on [Transport-and-framing](Transport-and-framing).

Confidence: verified for RFCOMM (measured on hardware 2026-09-12 in lensbreak), for LE in Visor (hardware run 2026-10-10), and for TCP (measured in lensbreak 2026-09-14). The Visor code for each is from code.

### AirShield

AirShield is the security layer. It runs a handshake in cleartext: each side sends a RequestEncryption and an EnableEncryption, and both sides compute an ECDH secret on secp256r1. Each direction then gets its own key set. After the handshake, every SDU starts with a stream header byte. Type 0x40 is DATA, an encrypted frame. Type 0x80 is COMMAND, a cleartext control frame. Visor sends everything on stream 0.

Handshake and key setup: [Link-setup-and-AirShield](Link-setup-and-AirShield). Frame bytes and the cipher: [AirShield-frames-and-ciphers](AirShield-frames-and-ciphers).

Confidence: verified for the frame layout and key schedule (desktop client, measured against the glasses 2026-09-12). From code for Visor.

### DataX

DataX is the message layer inside an AirShield frame. Each message has a 4 byte header with a 14 bit length, followed by optional extension tags. The tags carry the service id, the message type, an error id and QoS. Messages travel on 16 bit channel ids. The high bit of a channel id names the side that opened it. A channel carries one service, written svc followed by its number, for example svc28 for device status.

Channels, services and message types: [DataX-channels](DataX-channels). The service list: [Service-catalogue](Service-catalogue).

Confidence: verified for the header layout (captured frames, desktop client). From code for Visor.

### Payload encodings

Four encodings sit inside DataX payloads. The service decides which one applies.

| Encoding | Used for | Visor code | Notes |
|---|---|---|---|
| Protobuf | Link setup (svc5), trust (svc36) and most control messages | [Wire.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Wire.kt) | Visor reads varint and length-delimited fields. It skips fixed32 and fixed64 fields. |
| Thrift compact | The voice assistant, svc15 | [Thrift.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Thrift.kt), core/assistant | Read and written by hand. |
| FlatBuffers | Capture list (svc18) and MobileConfig tables | [Captures.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Captures.kt), [GlassesConfig.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/GlassesConfig.kt) | Visor reads the tables by their vtables. There is no schema in the sources. |
| Raw bytes | File chunks on airship (svc20), live stream frames | core/media | The payload is a plain byte run. Some streams add a small fixed header, such as an 8 byte timestamp. |

Contacts use FlexBuffers in the settings module. Confidence: from code. The encoding per service comes from the desktop client's service notes and from captures.

## One session, from connect to the first answer

The sequence starts once the transport is connected, at the first handshake message, and ends at the first service answer. The first four messages are cleartext link setup. Trust and the end of link setup follow under encryption. The first service answer is the peer build info on svc100.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Phone->>Glasses: RequestEncryption, channel 0x8001, svc5, type 1
    Phone->>Glasses: EnableEncryption, channel 0x0001, type 2
    Glasses->>Phone: RequestEncryption, channel 0x8001, svc5, type 1
    Glasses->>Phone: EnableEncryption, channel 0x0001, type 2
    Note over Phone,Glasses: Both sides compute the ECDH secret and key each direction
    Phone->>Glasses: Trust, svc36, type 4096, encrypted
    Glasses->>Phone: Trust, svc36, type 4097, encrypted
    Phone->>Glasses: EndLinkSetup, channel 0x8001, type 0x1000, encrypted
    Glasses->>Phone: EndLinkSetup, channel 0x8001, type 0x1000, encrypted
    Phone->>Glasses: Status 0x1000 on mirror channel 0x0001
    Note over Phone: READY, then open a channel for svc100
    Phone->>Glasses: Peer app info, svc100, type 1
    Glasses->>Phone: Peer device info, svc100, type 3, first service answer
```

The order matters. The glasses assign a scope to the phone only after trust, so EndLinkSetup goes out after the trust exchange. The app then waits for the glasses' own EndLinkSetup and acknowledges it. The steps and their timeouts are in [GlassesSession.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/GlassesSession.kt). The connection layer sends the svc100 announcement once the session is READY, in [GlassesConnection.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/GlassesConnection.kt).

Confidence: verified for the order of the first four frames (desktop capture 2026-09-12) and for the trust-before-EndLinkSetup order (desktop client, checked on hardware). The rest is from code. Visor runs this sequence on the glasses as of 2026-10-05.

## Layer to module map

| Layer | Visor module and files | Wiki page |
|---|---|---|
| Transport: RFCOMM, LE L2CAP, TCP | core/transport: Transport.kt, BluetoothRfcommTransport.kt, BluetoothLeTransport.kt, TcpTransport.kt, Sdu.kt, SduStream.kt | [Transport-and-framing](Transport-and-framing) |
| Link setup and the AirShield handshake | core/session: SecureLink.kt | [Link-setup-and-AirShield](Link-setup-and-AirShield) |
| AirShield frames and ciphers | core/protocol: Framing.kt, Cipher.kt, Kdf.kt. The handshake key agreement is in Ecdh.kt | [AirShield-frames-and-ciphers](AirShield-frames-and-ciphers) |
| DataX header, channels and services | core/protocol: Header.kt. core/session: DataXConnection.kt, ChannelRegistry.kt, GlassesSession.kt | [DataX-channels](DataX-channels) |
| Trust (svc36) | core/identity: Trust.kt. core/session: TrustExchange.kt | [Identity-and-trust](Identity-and-trust) |
| Service payloads and ids | core/protocol: Constants.kt, Wire.kt, Thrift.kt. The service modules in core/media, core/settings and core/assistant | [Service-catalogue](Service-catalogue) |

## Where the sources differ

- Channel settle and the channel counter. The desktop client waits 1.5 seconds after EndLinkSetup and raises its channel counter past every channel the glasses have opened. Visor waits 0 seconds and does not track the glasses' channels. The code in [ChannelRegistry.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/ChannelRegistry.kt) says a positive settle cannot run on Visor's transports. This wiki follows the Visor code, because that code runs on the phone today. Whether the zero settle causes channel collisions is unknown. See [DataX-channels](DataX-channels).
- The LE PSM. [Constants.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Constants.kt) records 0x0081 as observed. The transport falls back to 0x80. A hardware note from 2026-10-10 reads 128 from the PSM characteristic. Visor reads the characteristic at connect, so the characteristic value wins.
- Service 22. The desktop client's notes call it a FlatBuffers RPC that it does not decode. A Visor memory note says it is protobuf. Visor does not decode service 22, and neither source was checked against a capture here.

## Open questions

- Whether the glasses send COMMAND frames over RFCOMM, LE or TCP. The framing does not handle them intact. See [Transport-and-framing](Transport-and-framing).
- Whether the zero channel settle causes channel id collisions on the glasses. Unknown.
- Whether service 22 uses protobuf or FlatBuffers. Unknown.
- Whether any AirShield stream other than 0 carries traffic. Not seen in the captures cited. Visor ignores the stream id on received DATA frames.
