Wi-Fi Direct is the second link Visor uses, next to Bluetooth. The phone owns a Wi-Fi Direct group, the glasses join it, and the same session runs over TCP. Media import and the Live view use it, because Bluetooth is too slow for either.

## Why Wi-Fi

Bluetooth carries about 120 to 165 KB/s of media. Over Wi-Fi the same client moves about 10 MB/s. A 4 Mbit/s HEVC stream does not fit the Bluetooth figure of about 1 Mbit/s given below, which is inferred. See [Throughput](#throughput).

Confidence: verified for the throughput figures. The Bluetooth limit for live video is inferred from a dated note.

## Service 10 messages

Service 10 is ATC LinkManager2. It moves the glasses onto a network. It needs a scoped link, which the session gets at EndLinkSetup. The join carries a v4 UUID of its own as well. See [Link-setup-and-AirShield](Link-setup-and-AirShield).

| Type | Name | Direction | Use in Visor |
|---|---|---|---|
| 0x1010 | JoinAccessPoint | phone to glasses | Puts the glasses on the phone's group |
| 0x1011 | JoinAccessPointResult | glasses to phone | Status, address and port |
| 0x1012 | LeaveAccessPoint | phone to glasses | Sent before the group goes, empty body |

The desktop client tried JoinWifiDirectGroup (0x100b) first. It never got past status 3 (JOIN_FAILED). Visor does not send it. The P2P join is not used.

An unknown type gets answer 0xd001. A known type with a body that will not parse gets 0xd010. These come from the desktop client's notes.

Confidence: from code for the table. The numbers were read from the firmware and the Meta app. The join itself is verified on hardware with the desktop client.

## JoinAccessPoint fields

The phone sends the join over the Bluetooth session. Field numbers as in [Wifi.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Wifi.kt).

| Field | Type | Content | Rule |
|---|---|---|---|
| 1 | string | SSID | The group name the phone chose |
| 2 | string | Passphrase | 20 characters, see [Who owns the group](#who-owns-the-group) |
| 3 | bytes, 16 | UUID | Must be version 4: byte 6 high nibble 0x4, byte 8 high bits 10 |
| 4 | varint | Bandwidth | 0 unspecified, 1 20 MHz, 2 40 MHz, 3 80 MHz |

A join without a valid v4 UUID gets status 2 and never reaches the radio. The rule is the same one EndLinkSetup needs. `UUID.randomUUID()` always meets it.

Field 4 is sent but has no effect on a join. The glasses use the bandwidth only for a SoftAP of their own. The bug report of 2026-10-09 showed the group at 80 MHz after a join that asked for 20 MHz. Live still sends 1 (20 MHz). Media import sends 0.

Confidence: verified for fields 1 to 3 (desktop client, hardware). Verified for field 4 by the 2026-10-09 bug reports.

## JoinAccessPointResult fields

| Field | Type | Content | Notes |
|---|---|---|---|
| 1 | varint | Status | 1 SUCCESS, 2 INTERNAL_ERROR, 3 JOIN_FAILED, 4 UNAVAILABLE, 5 BAD_INPUT, 6 TIMED_OUT, 7 CANCELLED, 8 BUSY, 9 WIFI_NOT_ENABLED, 10 THROTTLED_THERMAL, 11 THROTTLED_LOW_BATTERY |
| 2 | message, repeated | Addresses | Each NetworkAddress holds the address as text in field 3 |
| 3 | varint | Port | Chosen by the glasses for each join, so read it every time |

Visor takes the first non-empty address. A result is good only with status 1, an address and a port above zero.

After a Wi-Fi firmware restart the join answers INTERNAL_ERROR for 15 to 45 s. Live tries up to eight times, four seconds apart. See [The 80 MHz firmware hang](#the-80-mhz-firmware-hang).

Confidence: from code. The status names are Visor's table, the same numbers as the desktop client's notes.

## Who owns the group

The phone owns the group. The glasses only join.

No handler for a request that would make the glasses create a Wi-Fi Direct network was found in the firmware. It has a client that joins one. The desktop notes say the Meta app does the same: the phone is the group owner and gives the glasses a client address.

Confidence: from the firmware and the desktop notes. The phone side is from code.

### Group names and passphrases

| Name | Passphrase | Set by |
|---|---|---|
| DIRECT-Vi-Visor | 20 random characters | Visor, on the first two tries |
| Android's own name | Android's own | Android, on the third try, read back by Visor |

The passphrase alphabet leaves out 0, 1, I, O and l. It is drawn from a secure random source.

Android picks the group-owner address. Visor does not read it. The glasses report their own address in the join result. The desktop notes give 192.168.49.1 as the usual group-owner address on Android.

### Creating the group

`PhoneGroup.create` in [Wifi.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Wifi.kt) does this:

1. Open a channel on its own thread, so Android's callbacks never wait on the main thread.
2. Read the Wi-Fi Direct state. If it is off, wait one second and try again.
3. Remove any old group left up by a killed run, and wait up to three seconds for it to go.
4. Create the group with the name and passphrase. The band is 2 for 2.4 GHz, 5 for 5 GHz, or 0 for the phone's choice.
5. Poll for up to ten seconds until Android reports an owner, then return the frequency.

There are three tries. Each Android call times out after eight seconds. On the third try Android makes a group with a name and passphrase of its own, as the code comment says. Visor then reads back the name and passphrase Android chose.

Band by use: the Live view asks for 2.4 GHz by default. Media import asks for the phone's choice. See [The 80 MHz firmware hang](#the-80-mhz-firmware-hang).

### Permissions

| Android | Permission | Why |
|---|---|---|
| Before 13 | Fine location | Needed for Wi-Fi Direct |
| 13 to 16 | Nearby Wi-Fi devices | Needed for Wi-Fi Direct |
| 17 and later | Nearby Wi-Fi devices and local network access | The glasses' socket silently never answers without local network access |

Confidence: from code. The local network note is from the code comment.

## Switch from Bluetooth to Wi-Fi

The phone starts the group, asks for the join over Bluetooth, connects TCP, and only then lets go of Bluetooth. The sequence below is the Live view's. Media import sends its capture requests before the join.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Phone->>Phone: create group with SSID and passphrase
    Phone->>Glasses: 0x1010 JoinAccessPoint over Bluetooth
    Glasses-->>Phone: 0x1011 status 1, address, port
    Phone->>Glasses: TCP connect to address and port
    Phone->>Glasses: AirShield handshake, trust, EndLinkSetup
    Glasses-->>Phone: EndLinkSetup, services ready
    Note over Phone: Bluetooth session paused
    Note over Glasses: leaves Bluetooth once on Wi-Fi
```

The steps in order:

1. Create the group. See [Creating the group](#creating-the-group).
2. Send JoinAccessPoint over Bluetooth. Media import sends its capture requests first. Once the glasses are on Wi-Fi they leave Bluetooth, and a later request never arrives.
3. Wait up to 45 s for the result. The Live view tries the join up to eight times.
4. Open TCP to the address and port, with a 10 s connect timeout. The socket carries raw SDUs with no length prefix, framed as on RFCOMM. See [Transport-and-framing](Transport-and-framing).
5. Run the normal session over TCP: AirShield, trust, EndLinkSetup. Wait up to 45 s for READY.
6. Only then pause the Bluetooth session. The connect window is short, so the connect comes first.

Going back to Bluetooth:

1. Tear down Wi-Fi when the Live view stops or media import finishes.
2. Send LeaveAccessPoint over Wi-Fi and wait 300 ms. Skip this when the link has already dropped.
3. Stop the TCP session and remove the group.
4. Resume the Bluetooth session through `GlassesConnection.resume`, so Bluetooth is back as soon as the Live ends.

The Meta app leaves the group before it goes, so the next join finds the glasses' Wi-Fi free. Visor copies that.

Confidence: from code. The glasses leaving Bluetooth once on Wi-Fi is verified on hardware (2026-10-11).

## One session at a time

The glasses hold one AirShield session across all their links. A new session closes the old one.

Verified on hardware 2026-10-10: with a Bluetooth LE session ready, an RFCOMM session reached READY. Within 50 ms the glasses closed the LE session. Every retry repeated it.

Verified on hardware 2026-10-11: a Wi-Fi import session closed the LE session. The LE reconnect then closed the Wi-Fi session in the middle of a transfer.

So the Bluetooth session pauses for the whole Wi-Fi job. The LE GATT link stays up. Only the session cannot.

Live AI is the exception. It runs over the Bluetooth session and does not pause it. See [Live-stream](Live-stream).

## Wi-Fi side states

Each state below is one stage of the Wi-Fi side during a Live view or a media import. The arrows follow the code in [Wifi.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Wifi.kt) and [LiveStream.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/LiveStream.kt).

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> GroupUp: group created
    GroupUp --> Failed: group never came up
    GroupUp --> Joining: 0x1010 sent
    Joining --> Connecting: 0x1011 status 1
    Joining --> Failed: 8 tries refused or silent
    Connecting --> Ready: EndLinkSetup received
    Connecting --> Failed: no READY in 45 s
    Ready --> Lost: no answer for 8 s or socket closed
    Ready --> Released: stop
    Lost --> Released: restart tears down
    Failed --> Released: tear down
    Released --> Idle: LeaveAccessPoint sent, group removed, Bluetooth back
```

Confidence: from code. The 8 s keepalive limit and the 45 s waits are Visor's own timeouts, not glasses limits.

## Throughput

| Path | Rate | Source | Confidence |
|---|---|---|---|
| Media over Wi-Fi, 1.1 MB file | 10,036 KB/s | Desktop client, 2026-09-14, checked by the glasses' own checksum | verified |
| Media over Wi-Fi, 20.8 MB video | 10,480 KB/s, about 2 s | Same | verified |
| Same client over Bluetooth Classic | 120 to 165 KB/s | Same note | verified |
| Live view, 1080p at 4 Mbit/s HEVC on a 2.4 GHz group | Shown at 30 fps | Visor on hardware, 2026-10-11 | verified |
| Bluetooth link for live video | About 1 Mbit/s | Dated note, 2026-10-09, source of the figure not recorded | inferred |

The Wi-Fi rate does not fall as files get bigger. The 20 MB transfer ran slightly faster per byte than the 1 MB one.

## The 80 MHz firmware hang

On 5 GHz the Live view stopped every time. The cause is in the glasses' Wi-Fi firmware, not in Visor's parser.

Two bug reports of 2026-10-09 (service 7006, REQUEST_BUG_REPORT) show the same chain each time:

- The phone's group follows the phone's own Wi-Fi. On 5180 MHz the group ran at 80 MHz. Each join logged "Configured bandwidth is 80000000".
- The firmware logged "Received firmware hang event", then RDDM, then a subsystem restart. This happened at the millisecond of Visor's "Stalled" line.
- On 5 GHz the stream died 6 to 15 s after it started, every time.
- Right after the restart, JoinAccessPoint answered INTERNAL_ERROR for 15 to 45 s.
- Media import at 5 GHz did not crash. The fault is in the stream, not in throughput alone.
- On a 2.4 GHz group (20 MHz) 1080p at 4 Mbit/s ran clean.

An earlier fix set 20 MHz in field 4 of the join. It did nothing, because the glasses use the bandwidth only for a SoftAP of their own.

The Live view pins 2.4 GHz by default. The code still allows 5 GHz when that setting is chosen. Media import takes the phone's choice, which can land on 5 GHz.

Confidence: verified for the crash and the 2.4 GHz result (bug reports, 2026-10-09). The firmware cause is read from the firmware log.

## Open questions

- Whether 5 GHz at 20 or 40 MHz avoids the firmware hang. Not tested.
- Whether media import at 5 GHz can hit the same hang on a long transfer. Not seen in captures, not tested for long.
- Whether LeaveAccessPoint is needed for the next join to succeed. The code sends it. The sources do not test it.
- Why the join answers INTERNAL_ERROR for up to 45 s after a restart. The sources have no glasses-side log of that wait.
- The desktop notes list SetSessionInfo (0x1009) as never sent. Its effect on a join is unknown.
- Whether the group-owner address is always the same on every Android phone. The sources record one phone.
- Conflict: an early desktop note said no data had crossed Wi-Fi, and that the port is absent from the SoftAP reply. Later notes and the current code read the port from the join result and carry media over it. The later notes win.
