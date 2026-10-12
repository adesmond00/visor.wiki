This page covers the device state and build information that the glasses push to the phone: service 28 (device state), service 100 (build info and serial) and the capture signals on service 2000. It also covers the parts of service 22 that Visor does not decode. Serial numbers, Bluetooth addresses and device uuids appear as placeholders: `<serial>`, `AA:BB:CC:DD:EE:FF` and `<device-uuid>`.

## How Visor gets the state

Visor asks for both reads as soon as the link is ready. It sends one announce on service 100 and one subscribe on service 28, in that order, from the same work item. Neither needs identity auth. The glasses answer with a snapshot and then push one message per change. Visor folds every push into one `DeviceState` for the current attempt. A new attempt clears it.

The sequence below shows the subscribe and the pushes that follow it. The order of the service 100 answer and the service 28 pushes is not fixed by the sources.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Phone->>Glasses: svc100 type 1 PeerAppInfo, empty, new channel
    Phone->>Glasses: svc28 type 1000 subscribe, field 1 = 1, field 2 = interaction key
    Glasses-->>Phone: svc28 type 1001 acknowledgement, about 30 ms later
    Glasses-->>Phone: svc28 type 2005 full snapshot
    Glasses-->>Phone: svc100 type 3 DeviceInfo
    Glasses-->>Phone: svc28 type 2007 battery, on each change
    Glasses-->>Phone: svc28 type 2015 mount, on each change
    Phone->>Glasses: svc28 type 1000 again, on the same channel
    Glasses-->>Phone: svc28 type 2005 fresh snapshot
```

Confidence: the sequence is from code for what Visor sends, and verified on hardware for the acknowledgement timing and the snapshot, per lensbreak. Whether the pushes come back on the subscribe channel is inferred from the channel rules in lensbreak's notes.

Visor's `GlassesConnection` sends the announce and the subscribe in one submit at READY. A refresh asks again on the same svc28 channel, so the glasses send a new snapshot and no extra push stream starts. Every new channel would add a full set of pushes.

Confidence: from code ([GlassesConnection.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/GlassesConnection.kt), [Status.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/Status.kt)).

## Canary and verdict

Visor uses the service 100 answer as a canary. The answer shows that the glasses reply on the link. The canary runs once per attempt. The verdict waits for the answer for up to 20 seconds.

```mermaid
flowchart TD
    A["READY: send svc100 type 1 and svc28 type 1000"] --> B{"svc100 type 3 already seen?"}
    B -->|yes| J["Judge the attempt"]
    B -->|no| C["Wait up to 20 s for svc100 type 3"]
    C -->|answer arrives| J
    C -->|timeout| J
    D["LOST or DISCONNECTED"] --> J
```

The flowchart shows how the verdict is reached. Visor judges once per attempt, and the first event that settles it wins.

Confidence: from code ([GlassesConnection.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/GlassesConnection.kt), [Canary.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/Canary.kt)). The 20 second value comes from lensbreak's command line default.

## svc28 message types

Service 28 is `smartglasses_appmanager`. The type numbers come from the Meta AI app's enum, and the field names come from the app's message schema. Visor and lensbreak carry the same names.

| Type | Direction | Visor kind | Visor decodes it | Notes |
|---|---|---|---|---|
| 1000 | Phone to glasses | subscribe | yes, sent | `CompanionDeviceInit`, field 1 is a packed varint 1, field 2 is the interaction key |
| 1001 | Glasses to phone | acknowledgement | no | two-byte protobuf |
| 2000 | Phone to glasses | start app | yes, sent | see the start-app section. This is a message type, not service 2000 |
| 2001 | Glasses to phone | start app response | yes | see the start-app section |
| 2005 | Glasses to phone | `device_state` | yes | full snapshot, once after the subscribe |
| 2006 | Glasses to phone | `device_state_update` | yes | general update, same shape as 2005 |
| 2007 | Glasses to phone | `battery` | yes | field 1 |
| 2008 | Glasses to phone | `case_battery` | yes | field 2 |
| 2009 | Glasses to phone | `camera` | yes | field 3 |
| 2010 | Glasses to phone | `capture_button` | yes | field 4 |
| 2011 | Glasses to phone | `captouch` | yes | field 5 |
| 2012 | Glasses to phone | `hinge` | yes | field 6 |
| 2013 | Glasses to phone | `hardware` | yes | field 7 |
| 2014 | Glasses to phone | `led` | yes | field 8 |
| 2015 | Glasses to phone | `mount` | yes | field 9 |
| 2016 | Glasses to phone | `power` | yes | field 10 |
| 2017 | Glasses to phone | `storage` | yes | field 11, the storage level |
| 2018 | Glasses to phone | `tampering` | yes | field 12 |
| 2019 | Glasses to phone | `thermal` | yes | field 13 |
| 2020 | Glasses to phone | `verified_session` | yes | field 14 |
| 2021 | Glasses to phone | `peak_power` | yes | field 15 |
| 2022 | Glasses to phone | `audio_active` | yes | field 16 |
| 2023 | Glasses to phone | `streaming_active` | yes | field 17 |
| 2024 | Glasses to phone | `hot_car` | yes | field 18 |
| 2025 | Glasses to phone | `bluetooth` | yes | field 19 |
| 2026 | Glasses to phone | `app_interrupt` | yes | field 20 |
| 2027 | Glasses to phone | `storage_details` | yes | field 21, the free and total space |
| 2028 | Glasses to phone | `device_lock` | yes | field 26 |
| 2029 | Glasses to phone | `registered_apps` | yes | field 22 |
| 2032 | Glasses to phone | `volume` | yes | field 25 |
| 2033 | Glasses to phone | `apps` | yes | field 27 |
| 2034 | Glasses to phone | `call` | yes | field 28 |
| 2035 | Glasses to phone | `action_button` | yes | field 29 |
| 2037 | Glasses to phone | `assistant_attention` | yes | field 31 |
| 2039 | Glasses to phone | `peak_power_throttling` | no | no field in Visor's decoder |
| 2041 | Glasses to phone | `water_detect` | yes | field 35 |
| 2042 | Glasses to phone | `camera_sensing` | yes | field 36 |
| 2043 | Glasses to phone | `odc` | yes | field 37 |
| 2044 | Glasses to phone | `verified_session_info` | no | no field in Visor's decoder |
| 2030, 2031, 2036, 2040 | Glasses to phone | EMG band | no | never arrive from glasses, per lensbreak |

Confidence: from code for the kinds and the field numbers. The mapping from kind to field is inferred from the names, because Visor's code does not link them. Verified on hardware for the types that lensbreak lists as seen.

Visor's decoder reads the fields that are present in a message. It does not use the type number to choose the fields. A type therefore only names what the push updates.

## DeviceState fields

Visor's `DeviceState` keeps every field as optional. A field that a message does not carry stays null, so a partial push does not erase a reading. The table lists each field number, the Visor name, the content and the unit.

| Field | Visor name | Content | Unit or value |
|---|---|---|---|
| 1 | `battery` | sub-fields: 1 health enum, 2 charge enum, 3 level, 4 temperature, 5 voltage | level in percent. Temperature in milli-degrees C, divided by 1000 once. Voltage in millivolts, divided by 1000 once |
| 2 | `case` | sub-fields listed in the case section | see the case section |
| 3 | `camera` | enum `CAMERA_STATE` | values 0 to 10, such as `CAPTURE_READY` (5) and `CAPTURE_VIDEO_STARTED` (2) |
| 4 | `captureButton` | enum `CAPTURE_BUTTON` | values 0 to 8, such as `SHORT_PRESS_DOWN` (1) and `DOUBLE_PRESS` (8) |
| 5 | `captouch` | enum `CAPTOUCH` | values 0 to 12, such as `SINGLE_TAP` (1) and `SWIPE_FORWARD` (5) |
| 6 | `hinge` | enum `HINGE` | `UNKNOWN` (0), `OPEN` (1), `CLOSED` (2) |
| 7 | `hardware` | 1 dsp_ok, 2 imu_ok, 3 mcu_ok, 4 microphone_ok, 5 speaker_ok, 6 captouch_ok, all booleans | none |
| 8 | `led` | 1 led_ok, 2 privacy_led_ok, 3 led_active, 4 privacy_led_active, all booleans | none |
| 9 | `mount` | enum `MOUNT_STATE` | `NONE` (0), `DON` (1, worn), `DOFF` (2, removed). Visor's `worn` is true for `DON` |
| 10 | `power` | 1 deep_sleep_pending, 2 in_deep_sleep, both booleans | none |
| 11 | `storageLevel` | enum `STORAGE_LEVEL` | `UNDEFINED` (0), `STABLE` (1), `LOW` (2), `ZERO` (3) |
| 12 | `tampering` | 1 is_tampered, 2 lux, 3 is_indoor | lux, passed through without conversion |
| 13 | `thermal` | 1 health enum, 2 temperature, 3 throttling boolean, 4 throttle reason | temperature unit not pinned down. Passed through, and it read 0 on every push seen |
| 14 | `sessionVerified` | boolean | none |
| 15 | `peakPower` | repeated: 1 app id, 2 state enum | state enum `PEAK_POWER` |
| 16 | `audioActive` | boolean | none |
| 17 | `streamingActive` | boolean | none |
| 18 | `hotCar` | boolean | none |
| 19 | `bluetooth` | 1 ancs, 2 map, 3 pbap, 4 btc | ancs, map and pbap use the enum `ANCS_STATE`. btc uses `BTC_STATE` |
| 20 | `interruptedApp` | varint | app id |
| 21 | `storage` | 1 free, 2 total | megabytes. Field 1 is the space still free, not the space used |
| 22 | `registeredApps` | repeated, 1 app id | app ids |
| 25 | `volume` | 1 level, 2 stream enum, 3 percent | percent for field 3. Level has no unit in the sources |
| 26 | `lockState` | enum `LOCK_STATE` | `NO_LOCK` (0), `LOCKED` (1), `UNLOCKED` (2) |
| 27 | `apps` | repeated: 1 app id, 2 state enum `APP_STATE` | `UNKNOWN`, `ACTIVE`, `INACTIVE`, `PAUSED` |
| 28 | `call` | 1 state enum, 2 calling state enum, 3 platform enum, 4 start time | start time in milliseconds |
| 29 | `actionButton` | enum `ACTION_BUTTON` | `UNKNOWN` (0), `SHORT_PRESS_DOWN` (1), `SHORT_PRESS_UP` (2), `LONG_PRESS_UP` (3) |
| 31 | `assistantAttention` | 1 attention enum | see the attention section |
| 35 | `waterDetect` | enum `WATER_DETECT` | `UNKNOWN`, `DETECTED`, `NOT_DETECTED` |
| 36 | `cameraSensing` | enum `CAMERA_SENSING` | values 0 to 6 |
| 37 | `odc` | enum `ODC_STATE` | values 0 to 5 |
| 39 | `overhead` | boolean | none |
| 10000 | `interactionKey` | string | the subscribe's uuid, echoed on every push |

Confidence: from code ([Status.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/Status.kt)). Units for battery, storage and the echoed key are verified on hardware, per lensbreak's notes. The snapshot read on 2026-09-16 gave 100 percent, not charging, 4.48 V and 28.9 C.

The thermal temperature unit is unknown. The lux unit follows the field name, and no source checks it.

An enum value that Visor's table does not list shows as `UNKNOWN_<n>`.

### Case battery

The glasses know the case only through the charging pins. Their last reading stays until the glasses lose it. After enough time out of the case the reading is empty: level -1, an empty serial, firmware `0.0.0` and `case_present` 0. Sent as a varint, -1 is `0xFFFFFFFF`, five bytes.

| Sub-field | Visor name | Content |
|---|---|---|
| 1 | `health` | enum `BATTERY_HEALTH` |
| 2 | `charging` | boolean, is charging |
| 3 | `level` | signed 32-bit. -1 when the case is unknown |
| 4 | `serial` | string. Empty becomes null |
| 5 | `firmware` | string, the case firmware. `0.0.0` becomes null |
| 6 | `incompatibleCharger` | boolean |
| 7 | `scale` | 100 for a percentage, 4 for bars. Absent means 4 |
| 8 | `present` | boolean, the case is present |
| 9 | `platform` | enum `CASE_PLATFORM`, for example 253 is `COCOS` |
| 10 | `liquidDetected` | boolean |

The rule follows the Meta AI app's own test:

1. Read level as a signed 32-bit value. Do not read it as unsigned. An unsigned read showed 4294967295 percent on 2026-09-17.
2. Use scale 4 when field 7 is absent or zero.
3. The case is known when 0 is at most the level, and the level is at most the scale.
4. Set `percent` only when the case is known and the scale is 100.

Confidence: from code ([Status.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/Status.kt)). The rule is read from the Meta AI app. The unsigned reading is verified on hardware, per lensbreak.

### Assistant attention

Field 31 holds one enum: `UNKNOWN` (0), `IDLE` (1), `WAKE` (2), `LISTENING` (3), `PROCESSING` (4), `RESPONDING` (5) and `LONG_RUNNING_SESSION_ACTIVATED` (6). Visor's `MirrorListener` treats `WAKE`, `LISTENING`, `PROCESSING`, `RESPONDING` and `LONG_RUNNING_SESSION_ACTIVATED` as talking, so a held notification waits while the glasses are in one of them. lensbreak's notes list only the first five values. Visor's table adds value 0 and value 6, and the sources do not say whether the glasses send value 6.

No source says what order the attention values follow. The sources give no transitions, so this page has no state diagram for them.

Confidence: from code ([Status.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/Status.kt), [MirrorListener.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/notify/MirrorListener.kt)). Whether value 6 arrives is unknown.

### Camera state

Visor uses the camera field in two places: the gallery marks a capture start on `CAPTURE_PHOTO_STARTED` and `CAPTURE_VIDEO_STARTED` ([Places.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/Places.kt)), and the stage shows a recording mood on `CAPTURE_VIDEO_STARTED` ([Light.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/stage/Light.kt)). The sources list the values but do not give their order, so this page has no state diagram for the camera either.

## Start-app request

Visor starts an app on the glasses before a live stream. It sends service 28 type 2000 with field 1 set to the app id as a varint. The glasses answer on type 2001 with field 1 as a varint status code. Visor waits 7 seconds for the answer and then carries on.

| Code | Visor words |
|---|---|
| 1 | started |
| 5 | unsupported app |
| 6 | not enough battery |
| 7 | thermal throttling |
| 9 | start failed |
| 12 | already running |
| 13 | not enough priority |
| 15 | denied by peak power |
| other | `error <code>` |

Before it starts an app on a Wi-Fi session, Visor subscribes to device state. Its code comment says the Meta AI app does the same. See [Live-stream](Live-stream).

Confidence: from code ([LiveStream.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/LiveStream.kt)). The status words are Visor's own reading. The source does not say whether the list is complete, and the start-app round trip is not checked in this page.

## svc100: build info

Service 100 is `peer_build_info`. Visor sends type 1, `PeerAppInfo`, with an empty payload. The glasses answer on type 3 with `DeviceInfo`. The glasses do not push `DeviceInfo` on their own. lensbreak saw no answer on hardware until it sent the empty announce first, on 2026-09-12.

| Field | Content | Visor |
|---|---|---|
| 1 | build fingerprint string | `build` |
| 2 | serial number, `<serial>` | `serial` |
| 4 | device uuid, `<device-uuid>`, 36 characters in the 8-4-4-4-12 shape | `deviceUuid`, empty when the shape is wrong |
| 5 | not identified | not decoded |
| 6 | Bluetooth address, `AA:BB:CC:DD:EE:FF` form | not decoded |
| 7 | hardware stage, seen as `PVT` | not decoded |
| 8 | model codename, seen as `greathammerhead` | `model` |
| 9 | not identified | not decoded |

The build fingerprint has this shape. [Firmware](Firmware) explains each part.

```
Meta/<product>/<device>:<release>/<build id>/<firmware version>:user/release-keys
```

The sample from the glasses reads:

```
Meta/hammerhead/greathammerhead:14/UKQ1.250303.001/70523680060800100:user/release-keys
```

lensbreak reads the number before `:user` as the firmware version. The same build number names the newer firmware table in [Service-catalogue](Service-catalogue).

Field 4 is needed for settings. The settings namespace is `<device-uuid>@individual_device_settings`. A settings read cannot start until service 100 has answered. See [Settings-and-RLDrive](Settings-and-RLDrive).

Visor decodes the strings as ISO-8859-1. That encoding maps every byte, so the decode cannot fail.

Confidence: from code ([Canary.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/Canary.kt), [DeviceInfo.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/DeviceInfo.kt)). The field values are verified on hardware on 2026-09-17, per lensbreak. Fields 5 and 9 are not identified.

The firmware table gives the fingerprint for this build as `Meta/hammerhead/hammerhead:14`. The device answer reads `greathammerhead:14`. The two name different products in the same family. Inferred: the firmware image is shared by the family, and the device answer names the exact product.

## svc22: not decoded

Service 22 is `smartglasses_device_info`. Its messages are flatbuffers, carried by a framework that the sources do not name. lensbreak reads the request as a system-info call from the Meta AI app. Visor's `Constants.kt` declares the id but does not decode it, so its messages reach the app as raw data.

The desktop client saw a 180 or 198 byte descriptor on svc22 type 2. The svc100 type 3 answer has the same size. The desktop client takes the build and the serial from svc100, and Visor does the same, so svc22 stays undecoded.

Confidence: from code for the decoder. Seen on the wire, with no date in the source, for the sizes.

## svc2000: capture signals

Service 2000 is `media_capture_state`. The glasses open a channel for it at link setup, within about 40 ms of the end of link setup. They send a `ConcurrentSignal` on message type 1. Field 1 is the signal name. Field 6 is the signal type.

The first message carries the name `media_capture_state` and the type `ready`. lensbreak has seen only this one on hardware. The app's handler maps the later signals to these start and stop pairs:

- `VIDEO_STARTED` and `VIDEO_STOPPED`
- `HYPERLAPSE_STARTED` and `HYPERLAPSE_STOPPED`
- `SLOWMOTION_STARTED` and `SLOWMOTION_STOPPED`
- `DYNAMIC_PHOTO_STARTED` and `DYNAMIC_PHOTO_STOPPED`

A `_STOPPED` signal marks the end of a recording. The desktop client lists the captures again two seconds after a stop. It also refreshes the list when svc28 reports `CAPTURE_COMPLETED`, which a plain photo produces.

```mermaid
stateDiagram-v2
    [*] --> Ready : ready signal, seen on hardware
    Ready --> Recording : any *_STARTED signal
    Recording --> Ready : the matching *_STOPPED signal
```

The diagram shows the start and stop pairs. The sources do not give an order between different recording kinds, so the diagram has one recording state.

Confidence: the `ready` signal is verified on hardware, per lensbreak. The other signal names are from code, read from the Meta AI app's handler, and are not observed on the wire. Visor does not decode service 2000. Its `GlassesConnection` passes these messages on as raw data ([GlassesConnection.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/GlassesConnection.kt)).

## Open questions

- The sources do not say whether the field-to-kind mapping for svc28 is exact. The mapping above is inferred from the names. See the svc28 types table.
- The sources give no svc28 type for field 39 (`overhead`).
- Types 2039 and 2044 have no field in Visor's decoder. Their content is unknown.
- The thermal temperature unit is unknown. The lux unit in field 12 is inferred from the field name.
- Field 5 and field 9 of `DeviceInfo` are not identified.
- Whether value 6 of the attention enum (`LONG_RUNNING_SESSION_ACTIVATED`) arrives from the glasses is unknown. lensbreak's notes do not list it.
- The start-app status list may not be complete. The sources do not say.
- Whether the pushes come back on the subscribe channel is inferred, not checked.
- The sources do not say what the 1001 acknowledgement contains beyond its size.
- The svc22 content and transport are unknown. The `Constants.kt` comment that gives svc22 a time-sync role has no source. See [Service-catalogue](Service-catalogue).
- Only the `ready` signal on service 2000 has been seen on hardware. The other signal names come from the app's code.
