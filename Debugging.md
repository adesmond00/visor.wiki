This page covers the debug logs, how to read them from a computer, the debug broadcast API and the failure signatures seen so far. It assumes the reader knows the connection states on [Connection-lifecycle](Connection-lifecycle).

## Where the logs are

| Log | Written by | Build | Holds |
|---|---|---|---|
| `files/wire.log` | `FileWireLog` | Debug only | Every SDU on a Bluetooth link, both directions |
| `files/events.log` | `EventLog` | Debug only | The event log lines, with the date. Not capped |
| Event log screen | `EventLog` | All | The last 1000 lines. Copy all, Clear, and a bug report request |
| logcat, tag `Visor` | `EventLog`, `DebugReceiver` | Debug only | Each event log line, and each API answer |
| logcat, tag `VisorSvc` | `EventLog` | Debug only | The first 400 bytes of each service message, except services 15 and 20 |

The `wire.log` writer lives in [WireLog.kt](https://github.com/macedonga/visor/blob/main/core/transport/src/main/kotlin/com/macedonga/visor/core/transport/WireLog.kt). The `ConnectionModule` decides when it exists, in [ConnectionModule.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/di/ConnectionModule.kt). Confidence: from code.

Two limits apply to `wire.log`.

- It holds Bluetooth links only. RFCOMM and LE both write to it. A Wi-Fi session does not, because `TcpTransport` takes a byte counter instead.
- The file starts over when it passes 64 MB. The writer appends only while the file is smaller than that.

## Reading wire.log

Each line is one SDU, as read or written by `SduStream`. The line holds these fields, separated by spaces:

| Field | Meaning |
|---|---|
| Direction | `tx` for a frame the phone sent, `rx` for a frame it received |
| Timestamp | Epoch seconds, a dot, then milliseconds padded to three digits |
| Length | The SDU length in bytes |
| Hex | The whole SDU, AirShield header included, in lowercase hex |

```
tx <epoch-seconds>.<ms> <length> <hex of the whole SDU>
rx <epoch-seconds>.<ms> <length> <hex of the whole SDU>
```

The writer flushes at most four times a second. The last lines can be missing from a file pulled straight after a crash. Confidence: from code.

Pull the file with `exec-out`, not `shell`. A pull through `adb shell` turns line feeds into CRLF and corrupts binary bytes. A PCM dump was damaged this way on 2026-10-11. On Git Bash, `MSYS_NO_PATHCONV=1` stops the path from being rewritten.

```
MSYS_NO_PATHCONV=1 adb exec-out run-as com.macedonga.visor cat files/wire.log > wire.log
```

Confidence: from code for the format. The CRLF damage and the `exec-out` fix were seen on 2026-10-11.

Lines from one run can contain the glasses' serial number and their Bluetooth address, in the event log and in the handshake data. Remove them before the log leaves the machine. The wiki never shows real values.

## The event log lines

`EventLog` turns state changes and service traffic into lines. The text after the time stamp is one of these forms.

| Prefix | When it is written |
|---|---|
| `Glasses:` | A new target is set. Shows the serial and the link |
| `Link:` | The link changes. Plain words, then the enum name in brackets |
| `Reason:` | The state gets a non-empty reason |
| `Connect failed:` | `ConnectFailed` arrives, with the `ConnectFailure` |
| `Verdict:` | The diagnosis is set for the attempt |
| `Glasses build:` | The canary answer arrives |
| `Device status arrived` | The first svc28 snapshot of the attempt |
| `Hinge:`, `Charging:`, `Power:` | Those device fields change |
| `Warning:` | A protocol error or an undecodable service message |
| `Message from service N` | A service message with no other line. Service 15 is left out |
| `Media:`, `Settings:`, `Live:`, `Assistant:`, `LE:` | Notes from those components. `LE:` comes from `LeKeeper` |

Confidence: from code, in [EventLog.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/log/EventLog.kt).

## Debug broadcast API

Debug builds accept commands over adb through `DebugReceiver`. The phone can stay locked. The command takes this form:

```
adb shell am broadcast -n com.macedonga.visor/.debug.DebugReceiver -a com.macedonga.visor.debug.STATUS
```

The answer comes back as the broadcast's result data. Long jobs answer later, and their results also appear in logcat under `Visor`. The file [DebugReceiver.kt](https://github.com/macedonga/visor/blob/main/app/src/debug/kotlin/com/macedonga/visor/debug/DebugReceiver.kt) is the reference, and its header comment lists the extras for the Live actions. The table covers the actions for the connection and for the logs.

| Action | Extras | Effect |
|---|---|---|
| `STATUS` | None | Link, reason, glasses build, battery, thermal, case, assistant phase, Live state and settings state |
| `CONNECT` | None | Starts the service. The stored pair is used |
| `DISCONNECT` | None | Stops the service |
| `DEVICE_REFRESH` | None | Asks svc28 for a fresh snapshot |
| `LOG` | `--ei n`, default 40 | The last n lines of the event log |
| `READ_SETTINGS`, `SETTINGS` | `--es key` (optional) | Reads the settings, or one value |
| `SET`, `DRIVE_SET` | `--es key`, `--es value`, `--es ns` | Writes a setting over svc31 or RLDrive |
| `DRIVE_READ`, `RAW` | `--es ns`, `--es key` | Reads one RLDrive namespace, or one raw setting |
| `MEDIA`, `IMPORT`, `ASSET` | `--es handle`, `--es asset` | Lists captures, imports them, or asks for one asset |
| `BUGREPORT` | None | Asks the glasses for a bug report, saved to Download |
| `LIVE_START`, `LIVE_STOP`, `LIVE_REC`, `LIVE_REPLAY`, `LIVE_FRAME` | See the receiver header | Controls the Live stream and its outputs |
| `ASK` | `--es q` | Sends a question to the assistant, with a 25 s limit |
| `NOTIFY`, `CONTACT`, `CONTACTS_SYNC` | See the receiver | Test notifications and contacts |
| `MC_READ`, `MC_GET`, `MC_BUILD`, `MC_APPLY` | `--es on`, `--es off`, `--es key` | MobileConfig read, lookup, preview and apply |
| `ASSISTANT_RESTART` | None | Restarts the glasses' assistant |
| `PUSH_FILE`, `PUSH_WIFI` | `--es file`, `--es ns` | Offers a file from the app's external files directory over airship |
| `STAGE`, `ONBOARD` | `--es mood` or `--es page` | Test hooks for the home light and the setup screens |

Confidence: from code.

## Failure signatures

The table lists the signatures that the code and the hardware notes describe. Hardware evidence is named where it exists.

| Signature | Where it shows | What it means |
|---|---|---|
| Silent teardown after EndLinkSetup | Link goes LOST with a transport reason, and no service warning | The glasses drop the channel when an EndLinkSetup UUID is not RFC 4122 version 4. `EndLinkSetup` rejects bad values, and `LinkUuid.random` makes good ones. Confidence: observed on hardware during the desktop client work. Visor's guard is from code. |
| Their EndLinkSetup never comes | `LOST` with "the glasses did not send their EndLinkSetup" | The glasses did not finish link setup within 5 s. Confidence: from code. |
| Link setup stalls | `LOST` with "the glasses stopped answering during link setup" | A read in link setup waited 10 s. Confidence: from code. |
| `0x1043` INVALID_APP_IDENTITY | `Warning: service N answered status 0x1043 on channel 0x...` | The glasses refused the phone's identity proof. Most signing mistakes give this status, and a bad signature can give `0x1044`. The rules are on [Identity-and-trust](Identity-and-trust). Confidence: from code and the hardware notes. |
| EVICTED verdict | `Verdict: these glasses no longer accept this phone's key` | The canary answered and trust failed. This is the verdict, not a message status. The stored bundle moves to EVICTED. Confidence: from code. |
| `0xc001` service not found | `Warning: service N answered status 0xc001` | The glasses do not host the service the phone addressed. The phone sends this status back to services 30 and 79, which the glasses open toward every companion. Confidence: from code. |
| Stalled airship queue | No new offers, and transfers stop | Each offer, accepted or refused, must end with a drop on message type 7. Without it the glasses' queue waits behind that offer. `Airship.kt` sends the drop on refusal and after a file. Confidence: from code, and a reading of the firmware. |
| Second client takes the link | `LOST` with "peer closed the link after N bytes" | Another session took the glasses. Measured on hardware 2026-10-10. See [Connection-lifecycle](Connection-lifecycle#a-second-client). |
| Canary silent | `Verdict: the key was accepted but the glasses did not answer the check`, or "nothing answered, so nothing is known about the key" | The canary did not answer within 20 s. The two verdicts differ in whether trust passed. Confidence: from code. |
| Trust incomplete | `Warning: trust incomplete: the glasses did not accept our credential` or "sent no credential of their own" | One direction of the svc36 exchange failed. The attempt continues. Confidence: from code. |
| Not paired | `Connect failed: the glasses are not paired with this phone` | RFCOMM found no bond for the address. Confidence: from code. |
| Nothing answers | `Connect failed: nothing answered: asleep, in the case or out of range` | The transport would not open. Confidence: from code. |

## Open questions

- The silent teardown after EndLinkSetup has not been seen since Visor's guard went in. Its exact line in Visor's event log is not recorded.
- The `0x1043` line is written from the code path. A hardware capture with a real line would confirm the text on the event log.
- The `events.log` file grows without a cap. Unknown how big it gets over a long run.
