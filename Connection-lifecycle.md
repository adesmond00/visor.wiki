This page follows one connection from app start to a ready session, and back to idle. It covers the radio that carries the session, the handshake, the canary, the reconnect ladder, the link states and the words the user reads. The protocol steps are on [Link-setup-and-AirShield](Link-setup-and-AirShield).

## Start

1. The service starts with `GlassesService.start`. It checks the Bluetooth connect permission, or stops. It then calls `startForeground` and `GlassesConnection.start`.
2. `GlassesConnection` reads every stored pair on the IO dispatcher. The target is the intent extra when one is given. Otherwise it is the single stored pair.
3. With no target, the state becomes idle with a reason, and the service stops. With a target, the state holds the target and the link is DISCONNECTED.
4. The connection creates a session host. The factory asks `TransportFactory` for a transport and passes the stored bundle for trust.
5. The host starts `GlassesSession`, whose supervisor begins the first attempt.

Confidence: from code. [GlassesConnection.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/GlassesConnection.kt) and [GlassesService.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/connection/GlassesService.kt) hold the logic.

## Transport choice

The app picks the radio from the link. A Bluetooth target goes through `LeFirstTransport`. A Wi-Fi target goes through `TcpTransport`.

| Link | Used when | Details |
|---|---|---|
| LE L2CAP | A Bluetooth target, and `LeKeeper` holds an LE link within 8 s | PSM read from the glasses' GATT characteristic. The default is 0x80 when the read fails within 6 s. Opened with an insecure L2CAP channel. |
| RFCOMM | No LE link within 8 s, or the glasses refuse the L2CAP channel | Service UUID `8b0d2687-42a4-44cb-9436-fba3b9b96de2`, channel 7. Needs a bond. Without one the connect fails with NOT_PAIRED. |
| TCP | A Wi-Fi link. Only `LiveStream` and `MediaImport` use it, on a session of their own | Plain socket to the glasses on the Wi-Fi Direct group. The Bluetooth session is paused first. See [Wi-Fi-Direct](Wi-Fi-Direct). |

`LeKeeper` holds the bonded classic address with `connectGatt` in auto-connect mode over LE. It also sets the 2M PHY preference. It does not scan, because bonded glasses do not advertise. The bond is dual, and the glasses keep LE while they sleep. Confidence: verified on hardware 2026-10-10, and the code matches.

A session that starts on RFCOMM moves to LE when LE comes up. `GlassesService.moveToLe` restarts the connection on LE, at most once a minute, and not while the glasses stream. Confidence: from code. The reason was measured on hardware on 2026-10-10: RFCOMM goes dead when the glasses sleep.

Confidence: from code, except where marked.

## Handshake

Every attempt runs the same steps in the same order. The trust step runs only when a bundle is stored.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Phone->>Glasses: Open the transport, L2CAP or RFCOMM
    Phone->>Glasses: RequestEncryption on the link setup channel
    Glasses->>Phone: RequestEncryption and EnableEncryption
    Note over Phone,Glasses: Both sides derive the AirShield ciphers
    Phone->>Glasses: svc36 trust exchange, stored bundle only
    Glasses->>Phone: svc36 trust exchange, the other direction
    Phone->>Glasses: Our EndLinkSetup, RFC 4122 v4 UUIDs
    Glasses->>Phone: Their EndLinkSetup
    Phone->>Glasses: Status 0x1000 on the mirror channel
    Note over Phone,Glasses: READY, then the svc100 canary
```

The phone sends its own EndLinkSetup before it waits for the glasses'. The glasses' EndLinkSetup is answered on the mirror channel with success, status 0x1000. Confidence: from code, in `GlassesSession.runOnce` and `SecureLink.finishLinkSetup`.

Each step has a bound, set in `GlassesSession`:

- Link setup, per read: 10 s. A timeout closes the transport and gives the reason "the glasses stopped answering during link setup".
- Their EndLinkSetup: 5 s. A timeout gives "the glasses did not send their EndLinkSetup".
- The trust exchange: `GlassesSession` sets no bound of its own, and its comment says "Still unbounded from here." The exchange itself, in [Trust.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Trust.kt), ends its loop after 5 s.

A failed trust exchange does not stop the attempt. The session publishes a warning, "trust incomplete", with the two directions. The glasses decide what happens next. Confidence: from code.

The phone's EndLinkSetup UUIDs must be RFC 4122 version 4. `EndLinkSetup` rejects other values, and `finishLinkSetup` checks them before it sends. See [Link-setup-and-AirShield](Link-setup-and-AirShield) for the bit layout.

## The canary

When the link reaches READY, `GlassesConnection.onReady` sends two things on the session's own coroutine. The first is the svc100 announce: a channel to service 100, then message type 1 with an empty payload. The second is a subscription to svc28 device state. Confidence: from code.

The canary answer is svc100 message type 3, the peer device info. Its arrival sets `canaryAnswered`, decodes `GlassesState.info` and triggers the verdict. If it does not arrive within 20 s (`CANARY_TIMEOUT_MILLIS`), the verdict runs anyway with the answer missing. Confidence: from code. The 20 s comes from the desktop client's timeout, named in a code comment.

The verdict is decided once per attempt. The table shows the four results from `diagnose`.

| Canary answered | Trust complete | Diagnosis | Bundle state |
|---|---|---|---|
| Yes | Yes | HEALTHY, nothing wrong | VERIFIED |
| Yes | No | EVICTED, the glasses no longer know this key | EVICTED |
| No | No | LINK_DOWN, nothing was asked | Unchanged |
| No | Yes | UNKNOWN, the key was accepted and the check was silent | Unchanged |

The connection writes the bundle to the store only when its state changes. Confidence: from code.

## Reconnect ladder

The session retries forever. Each attempt has the same shape. It publishes CONNECTING, which clears the reason, failure, diagnosis, device and info, and then runs the steps above.

```mermaid
flowchart TD
    A["Attempt starts<br/>publishes CONNECTING"] --> B{"Reached READY?"}
    B -->|"yes"| C["Attempt index reset to 0"]
    B -->|"no"| D["Publishes LOST with a reason"]
    C --> E["Wait 1 s, 2 s, 4 s or 8 s<br/>by index, then 8 s"]
    D --> E
    E -->|"stop called"| F["Loop ends"]
    E -->|"time passed"| A
```

The waits are 1 s, 2 s, 4 s and 8 s. Every later attempt waits 8 s. An attempt that reached READY, even if the link dropped later, resets the index to 0. `stop` ends the wait at once. Confidence: from code, `GlassesSession.supervise`.

Two other paths start an attempt outside the ladder.

1. The glasses tile asks for a reconnect. `GlassesService.retry` runs only when the link is DISCONNECTED or LOST, and only when neither the Live nor a media import is running. It calls `stop` and then `start` on the same target.
2. The debug broadcast `CONNECT` starts the service. See [Debugging](Debugging).

The loop has no give-up condition. Confidence: from code.

## GlassesState

`GlassesState` is one value. Its fields have different lifetimes.

| Field | Set by | Lifetime |
|---|---|---|
| `target` | `start`, from the intent or the store | Until `stop` or a new start |
| `link` | Each `LinkStateChanged` event | Whatever the session last published |
| `reason` | `LinkStateChanged`, with a reason on LOST | Cleared on each CONNECTING |
| `failure` | `ConnectFailed` | Cleared on each CONNECTING |
| `diagnosis` | The verdict | Per attempt |
| `device` | svc28 device state, merged with each push | Per attempt, from the first snapshot |
| `info` | svc100 canary answer | Per attempt |

`stop` does not write a new state. The link keeps the value the session last published. Confidence: from code.

The link values come from `LinkState`. The session publishes them in this order.

```mermaid
stateDiagram-v2
    [*] --> DISCONNECTED
    DISCONNECTED --> CONNECTING: start or retry
    CONNECTING --> LINK_SETUP: transport connected
    LINK_SETUP --> TRUST: stored bundle
    LINK_SETUP --> READY: no bundle
    TRUST --> READY: EndLinkSetup seen
    CONNECTING --> LOST: connect failed
    LINK_SETUP --> LOST: error or deadline
    TRUST --> LOST: error
    READY --> LOST: peer closed or read failed
    LOST --> CONNECTING: wait then retry
    READY --> DISCONNECTED: stop
```

The diagram shows the link values only. A Wi-Fi pause sets DISCONNECTED with a reason such as "Paused while media comes over Wi-Fi". `GlassesConnection.resume` starts the connection again. Confidence: from code.

## What the user sees

The notification shows the first matching row of this table. The code is `connectionWords` in [ConnectionWords.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/connection/ConnectionWords.kt).

| Checked in order | Words on the notification |
|---|---|
| Bluetooth permission not granted | Visor has not been allowed to use Bluetooth yet |
| No target | Not connected |
| Verdict EVICTED | These glasses no longer accept this phone's key |
| Link READY | Connected |
| Link LOST | The glasses are not answering |
| Link DISCONNECTED | Not connected |
| Anything else | Reaching the glasses |

The event log shows the plain words for each change, with the enum name in brackets. The words come from `PlainWords.kt`. For example, LOST reads "lost them, trying again". See [Debugging](Debugging) for the log format. Confidence: from code.

## How a session ends

A session ends in one of four ways.

1. The user disconnects, or the service stops. `GlassesService.onDestroy` cancels the notification collector, waits for `connection.stop`, and releases the LE hold. `stop` returns only after the socket is closed, so a second session cannot open while the first holds the glasses.
2. The Wi-Fi import or the Live takes the glasses. `pause` closes the Bluetooth session and keeps the service running. `resume` opens it again afterwards.
3. The glasses close the session. The read fails, the link goes LOST, and the ladder runs.
4. No glasses are set up, or more than one pair is stored. The service stops with the reason shown.

Confidence: from code.

## A second client

The glasses hold one AirShield session across all of their links. A new session closes the old one. Hardware tests record this, and the code assumes it.

- Verified on hardware 2026-10-10. A second session over RFCOMM reached READY while the LE session was READY. Within 50 ms the glasses closed the LE session with "peer closed the link after 0 of 3 bytes". Every retry did the same. The newest session won.
- Verified on hardware 2026-10-11. A Wi-Fi import session closed the LE session. The LE reconnect then closed the Wi-Fi session in the middle of a transfer.

So two clients that both reconnect can take turns closing each other. Visor avoids this by keeping one session and by pausing the Bluetooth session for Wi-Fi work.

The Meta AI app is a second client too, but the sources do not show what it does on the link. Inferred: it follows the same rule, and the newer session closes the older one. The Meta AI app's own behavior is unknown here.

## Open questions

- Whether the Meta AI app closes a Visor session, or the other way round, and how fast. Only the Visor-to-Visor test is recorded. Inferred for the Meta app.
- Whether the handoff from RFCOMM to LE can fail in a loop. `moveToLe` waits a minute between moves. Not measured over a long run.
- The canary wait of 20 s comes from the desktop client. It has not been re-measured on the phone.
