Visor reaches the glasses over three radio paths: Bluetooth LE with an L2CAP channel, Bluetooth Classic RFCOMM, and TCP over a Wi-Fi Direct group the phone owns. The glasses hold one AirShield session at a time, so the paths take turns.

## Which radio carries what

The diagram shows the three paths and the single session they carry. The LE path is the default. The other two are used when it is not up.

```mermaid
flowchart LR
    Phone["Phone"] -->|"BLE, L2CAP on PSM"| Glasses["Glasses"]
    Phone -->|"Bluetooth Classic, RFCOMM"| Glasses
    Phone -->|"Wi-Fi Direct, TCP"| Glasses
    Glasses --> Session["One AirShield session at a time"]
```

| Path | Radio | Carries | Used when | Confidence |
|---|---|---|---|---|
| L2CAP over LE | Bluetooth LE | An AirShield session on a connection-oriented channel | Whenever the LE link is up, including while the glasses sleep | verified (2026-10-10) |
| RFCOMM | Bluetooth Classic | An AirShield session as a byte stream | When the LE link is not up within 8 seconds, or the L2CAP channel is refused | verified (2026-09-12) for the record |
| TCP | Wi-Fi, on a Wi-Fi Direct group the phone owns | An AirShield session as a byte stream | Live view and media import. The Bluetooth session is paused meanwhile | verified (2026-09-14) |

Visor starts with the LE path in the app and in setup. The code is in [AndroidTransportFactory.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/connection/AndroidTransportFactory.kt).

## Advertising and discovery

Glasses in pairing mode advertise to any scanner. Setup scans for the Meta company id and the Meta service. It reads the product and the pairing flag from the advertisement. Confidence: from code.

| Field | Value | Notes |
|---|---|---|
| Company id | `0x01AB` in manufacturer data | Meta Platforms |
| Service UUID | `0000fd5f-0000-1000-8000-00805f9b34fb`, 16-bit `0xFD5F` | Also listed in [Constants.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Constants.kt) |
| Legacy layout | Bytes 0 and 1: product id, little endian. Byte 2, bit 0: pairing open | Parsed in [NearbyGlasses.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/setup/NearbyGlasses.kt) |
| Version 2 layout | Byte 0 at 0x80 or above is the version. Bytes 1 and 2: product id. Byte 4, bit 0: pairing open | Same file |

The scan has no filters. The code comment says offloaded manufacturer filters matched nothing on some chips. The list skips the wristband, product 1537.

Confidence: from code. The layouts were taken from the desktop client's notes. They were not checked against captures on this page.

Once bonded, the glasses do not advertise openly. A filtered scan finds nothing (verified 2026-10-10). Visor lists bonded pairs from the phone's bond list, matched by name. See [Setup-flow](Setup-flow).

## Bonding

1. Setup finds the advertising pair and calls `createBond` on its address.
2. Setup polls the bond state for up to 90 seconds. A refusal on the phone or the glasses ends the attempt.
3. The bond is DUAL. It covers the LE keys and the Classic keys (verified 2026-10-10, from the phone's Bluetooth service dump).
4. Visor keeps the address the bond ends under. This is the glasses' identity address, which can differ from the advertised one.

The desktop client's notes say the Classic address is stable across pairings and the LE address rotates on each pairing. Confidence: inferred. The notes give no date. Visor keeps the bonded address and uses it for both radios.

Confidence for the bond steps: from code. Confidence for the DUAL bond: verified (2026-10-10).

## LE link held while the glasses sleep

Once the service runs, Visor holds an LE connection to the bonded glasses. It does not scan for them. The connection is made with auto-connect on the Classic address, so it comes up whenever they are in reach. The code is in [LeKeeper.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/LeKeeper.kt).

- With the glasses folded in the case, the LE connection came up in about 3 seconds (verified 2026-10-10).
- The GATT read of the PSM characteristic returned 128 on the same unit (verified 2026-10-10).
- An L2CAP channel on PSM 128 gave a full AirShield session, with the hinge closed and the glasses charging (verified 2026-10-10).
- RFCOMM stays down while the glasses sleep (verified 2026-10-10).
- The phone prefers the 2M PHY and asks for a high connection priority while the glasses are open. It asks for a balanced priority while they are folded (from code). The effect on hardware is not measured.

## L2CAP channel and PSM

The PSM is the protocol service multiplexer of the L2CAP channel. Visor reads it from the characteristic `05acbe9f-6f61-4ca9-80bf-c8bbb52991c0` under the Meta service.

1. The value is a little endian 16-bit word. Visor takes the first word in the range 0x80 to 0xFF. If none is there, it takes the first in 0x01 to 0x7F. Visor falls back to 0x80 when the read fails. The parsing is in [BluetoothLeTransport.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/BluetoothLeTransport.kt).
2. Visor opens the channel with `createInsecureL2capChannel`. It does not ask Android for link encryption. The AirShield layer encrypts the traffic (from code).
3. L2CAP keeps message boundaries on the air. Visor still reads the Java socket as a stream and cuts SDUs with the same length rule as RFCOMM. See [Transport-and-framing](Transport-and-framing) (from code).

The constant `OBSERVED_PSM` is 0x0081, from the desktop client. The code does not use it, and the characteristic read wins. Confidence: verified (2026-10-10) for 128 on the test unit.

## Classic RFCOMM

RFCOMM is the Bluetooth Classic serial channel. The glasses publish one record in SDP, the service lookup table of Bluetooth Classic.

| SDP attribute | Value | Source |
|---|---|---|
| `0x0001`, service class UUID | `8b0d2687-42a4-44cb-9436-fba3b9b96de2` | Measured on hardware, 2026-09-12 |
| `0x0100`, service name | `Meta` | Measured on hardware, 2026-09-12 |
| `0x0004`, protocol list | L2CAP, then RFCOMM channel 7 | Measured on hardware, 2026-09-12 |

Visor opens the socket with the service UUID, not the channel number. Android looks the channel up in SDP. The constant for channel 7 is not used by the code. The UUID is in [BluetoothRfcommTransport.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/BluetoothRfcommTransport.kt).

Before it connects, Visor checks the address, the Bluetooth permission and that the adapter is on. It also checks that the glasses are bonded, and it stops with `NOT_PAIRED` if they are not. Discovery is cancelled first, because discovery takes the radio.

RFCOMM is a byte stream. A message can arrive split or glued to the next. [Transport-and-framing](Transport-and-framing) explains how Visor cuts the stream into SDUs. There is one open problem there. A two-byte COMMAND frame has its first bit set, so the framing reads it as a DataX message with a wrong length. The desktop client's captures showed no COMMAND frame over RFCOMM. Confidence: inferred that the glasses never send one on this path. The same reading is in [Sdu.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/Sdu.kt).

## Choosing a link

The choice is made once per connect. Visor waits up to 8 seconds for the LE link. If the link comes up, it opens the L2CAP channel. A refused channel falls back to RFCOMM. If the LE link is not up after 8 seconds, Visor opens RFCOMM. The code is in [BluetoothLeTransport.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/BluetoothLeTransport.kt), in `LeFirstTransport`.

```mermaid
flowchart TD
    A["connect() to the bonded glasses"] --> B{"LE link up within 8 seconds?"}
    B -->|"no"| R["Open RFCOMM by the Meta UUID"]
    B -->|"yes"| C["Open L2CAP on the PSM"]
    C -->|"refused"| R
    C -->|"opened"| L["Session over L2CAP"]
    R --> S["Session over RFCOMM"]
```

The session above does not know which path it runs on. The link reports it through `onLe`, and the UI shows it as a flag. The choice is not changed while a session runs. A new session starts from the top of the flow.

## Wi-Fi Direct and TCP

Wi-Fi is not a link the glasses join by themselves. The phone creates a Wi-Fi Direct group, and the glasses are told to join it over the current Bluetooth session. The steps are in [Wi-Fi-Direct](Wi-Fi-Direct). The sequence below shows the messages.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Phone->>Glasses: svc18 0x86, capture and link type 7, sent before the join
    Phone->>Glasses: svc10 0x1010 JoinAccessPoint, ssid, passphrase, v4 uuid
    Glasses-->>Phone: svc10 0x1011 JoinAccessPointResult, status, address, port
    Phone->>Glasses: TCP connect to the address and port
    Glasses-->>Phone: AirShield handshake over TCP
```

- The join message needs a valid v4 UUID. Without one the glasses answer status 2. The desktop client's notes record this.
- The glasses only join a group. No handler for a create-group message was found in the firmware. The Wi-Fi Direct group is the phone's.
- The reply gives the address and a port that the glasses allocate. The port is not known in advance.
- The TCP socket carries raw SDUs. Visor reads them with the same framing as RFCOMM. The code is in [TcpTransport.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/TcpTransport.kt).
- Media moved at about 10 MB/s over this path, against 120 to 165 KB/s over RFCOMM (measured 2026-09-14, by the desktop client).

Band and width. Live view defaults to the 2.4 GHz band (in [LiveSettings.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/LiveSettings.kt)). Media import lets the phone pick the band. On 2026-10-09 a 5 GHz group at 80 MHz crashed the glasses' Wi-Fi firmware within seconds of a live stream, and a 2.4 GHz group held. Live view still asks for 20 MHz when it joins, although the bandwidth field did not change the result in the desktop client's tests. See [Live-stream](Live-stream) and [Wi-Fi-Direct](Wi-Fi-Direct).

Confidence: verified for the join message, the speeds and the 2026-10-09 firmware fault. from code for the band defaults.

## One session at a time

The glasses hold one AirShield session across all three paths. A new session closes the old one.

- A second session over RFCOMM, opened while an L2CAP session was ready, made the glasses close the LE session within 50 ms. Every retry did the same. The newest session wins (verified 2026-10-10).
- A Wi-Fi import session closed the LE session. The LE reconnect then closed the Wi-Fi session mid-transfer, and the rest of the queue was lost (verified 2026-10-11).
- The LE GATT link survives a Wi-Fi session. Only the AirShield session cannot run on both.

Visor therefore pauses the Bluetooth session while a Wi-Fi import or live view runs, and resumes it after. The pause is in [GlassesConnection.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/GlassesConnection.kt). The Meta AI app has a message for switching links, type 4128, which Visor does not send (not found in the code). The README warns that the Meta AI app and Visor end each other's session.

## Open questions

- How a link switch in the Meta AI app, message 4128, behaves. Visor does not send it.
- Whether the LE connection priority changes the throughput on hardware. The effect is not measured.
- Whether the Classic address stays the same across pairings and the LE address rotates on each. The desktop client's notes say so, undated.
- Whether the phone's Wi-Fi Direct group address is always the same. Not checked on hardware.
- Whether the glasses ever send a COMMAND frame over RFCOMM. None was seen in the desktop client's captures.
- Whether the 20 MHz width in the live view join has any effect. The desktop client found none.
- Which PSM the glasses report on other units. The test unit reported 128, while the unused constant holds 0x0081, which is 129.
