This page covers what the project knows about the glasses' hardware: the model, camera output, sensor logs, storage, battery, case, thermal state, controls, LEDs and self-checks. Every number says where it comes from. Meta's marketing specifications are not covered here.

## Where the numbers come from

Each source has a fixed name on this page:

- Measured on hardware: a capture or a status read from a real pair. The date is given when the source has one.
- Read from the Meta AI app: names and tables in Meta's app, read from the app. Visor's code carries them.
- Read from the firmware: names and configuration in the glasses' own software.
- Read from Meta's server: answers that Meta's server gives for one pair.
- The desktop client: lensbreak, the earlier Python client that Visor was ported from.

Where the Visor code and a note disagree, the code wins when it is newer.

## Model and identity

The glasses are the Ray-Ban Meta Gen 2. The model has a product id, a device codename and a hardware stage. The serial number is in svc100 field 2 and is not recorded on this page.

| Item | Value | Source | Confidence |
|---|---|---|---|
| Product id | 266, named "Ray-Ban Meta Gen 2" in Meta's product table | Read from the Meta AI app, catalogue read 2026-10-12. Visor maps the codename to the id in [SettingSpec.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/SettingSpec.kt) | from code |
| Device codename | `greathammerhead` (svc100 field 8) | Measured on hardware, 2026-09-17, by the desktop client | verified |
| Product codename | `hammerhead` (second part of the build fingerprint) | Measured on hardware, 2026-09-17 | verified |
| Hardware stage | `PVT` (svc100 field 7) | Measured on hardware, 2026-09-17 | verified |
| Product 258 | The 2023 Ray-Ban Meta, codename `hammerhead` in the same table | Read from the Meta AI app | from code |

The desktop client once read product 258 as the Gen 2. The Meta AI app table settles it: 258 is the 2023 model and 266 is the Gen 2. The product constants in [Constants.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Constants.kt) agree.

The build string that carries these codenames is on [Firmware](Firmware).

## Frame style and lens color

The frame style, frame color, lens color and size do not come from the glasses. Visor asks Meta's server for them with the serial number, using the AR token from the Meta login. The answer names each part with a code and a display name, such as `WAYFARER` and `SHINYBLACK`. The lookup code is in [GlassesLook.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/language/GlassesLook.kt).

The answer for the test pair named its frame, frame color, lens and size correctly.

Confidence: verified (2026-10-12) for the answer. from code for the request.

## Camera output

Each still is a HEIC file. The full-resolution still is not a JPEG. Its thumbnail is a separate small JPEG. The values below come from captures imported from the glasses.

| Output | Value | Source | Confidence |
|---|---|---|---|
| Full-resolution still | HEIC, 4032x3024 (12.2 MP). A grid of 48 HEVC tiles of 512x512 in 8 columns and 6 rows, cropped to 4032x3024 | Measured on hardware, 2026-09-14, by the desktop client | verified |
| Still orientation | Exif orientation 6. The image is stored landscape and needs a 90 degree clockwise turn | Measured, 2026-10-11 | verified |
| Still size | 1,082,463 bytes in one capture. About 0.5 to 1 MB in later captures | Measured, 2026-09-14 and 2026-10-11 | verified |
| Thumbnail | JPEG, 320x240, 12,216 bytes in one capture | Measured, 2026-09-14 | verified |
| Video | HEVC, 1728x2304 (portrait), 30 frames per second. Clips of 8.43 s (14.9 MB) and 11.64 s (20,787,909 bytes) | Measured, 2026-09-14 | verified |
| Video audio | AAC, 48 kHz, stereo | Measured, 2026-09-14 | verified |
| Live photo clip | HEVC, 1728x2304, about 1.6 s and 23 frames, variable frame rate | Measured, 2026-10-11, on capture kind 0 | verified |

Visor keeps the HEIC as `still.heic` beside the imported media, in [Assembly.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Assembly.kt).

A photo capture carries two assets of kind 2: the thumbnail and the full-resolution still. The capture list tells them apart by size only. A video capture carries one still, its poster frame. See [Capture-list](Capture-list).

On the test pair, every photo since early October 2026 is a live photo: a still with a short clip. In the capture list a live photo has no kind field, which reads as 0. Plain photos are 3073 and videos are 3074.

The Meta AI app offers three video settings: 1080p at 30 frames per second (the default), 1080p at 60 and 3K at 30. The sources do not say which setting produced the 1728x2304 frames. See the open questions.

Confidence: the table names each source. The setting names are from code.

## Sensor logs

Each capture carries two sensor logs. Their record layouts were read from the firmware and checked against captures.

| Log | Record | Fields | Confidence |
|---|---|---|---|
| IMU log, asset kind 3 | 38 bytes at about 957 Hz, median step 1,044,333 ns | Sequence number, timestamp in nanoseconds, accelerometer x, y and z in m/s2, gyroscope x, y and z in rad/s, IMU die temperature in degrees Celsius | Sizes and rate verified (2026-09-14). Field names inferred from the physics: the accelerometer magnitude averages 9.82 over a still capture |
| Frame log, asset kind 4 | 18 bytes, one per video frame | Frame number, timestamp in nanoseconds, exposure time in nanoseconds | Verified (2026-09-14). A 11.60 s clip has 349 records, 30.01 Hz |

The IMU temperature is the sensor's own die temperature, not the air. It climbs during a recording and stays flat when the glasses are idle. The firmware's sensor configuration lists an ambient light sensor and no air temperature sensor. Confidence: inferred.

## Storage

svc28 field 21 reports the free and total storage in megabytes. Field 11 gives a storage level with the values `UNDEFINED`, `STABLE`, `LOW` and `ZERO`. The snapshot read on 2026-09-16 showed 20317 MB free of 21822 MB total. Visor shows the free space on the home screen. The number is free space, not used space.

Confidence: verified (2026-09-16) for the snapshot. from code for the field map in [Status.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/Status.kt).

## Battery and case

svc28 pushes a battery state (field 1) and a case battery state (field 2). Visor decodes both in [Status.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/Status.kt).

Battery state, field 1:

1. Field 3 is the charge level in percent.
2. Field 2 is the charge state: `NO_DATA`, `CHARGING`, `CHARGING_FULL`, `CHARGING_LOW` or `NOT_CHARGING`.
3. Field 1 is the health: `UNKNOWN`, `NORMAL`, `WARNING`, `CRITICAL`, `SHUTDOWN` or `EMERGENCY_SHUTDOWN`.
4. Field 4 is the temperature in milli-degrees Celsius. Field 5 is the voltage in millivolts. Visor divides both by 1000 once.

The snapshot on 2026-09-16 read 100 percent, not charging, 4.48 V and 28.9 degrees Celsius.

Case state, field 2, is the glasses' last reading of the case. The glasses know the case only through the charging pins.

1. The case is known when its level is between 0 and its scale. The scale defaults to 4, which means bars. A scale of 100 means percent.
2. After a long time out of the case, the level is -1, the serial is empty and the firmware reads `0.0.0`. Visor then shows no case reading.
3. Field 8 says whether a case is present. Field 10 says whether liquid is detected in the case. Field 6 flags an incompatible charger.

The snapshot on 2026-09-16 read the case at 80 percent with the glasses out of it. The case firmware was 12.14.7 and the case platform was `COCOS`. The case firmware is not the glasses' firmware. See [Firmware](Firmware).

Confidence: verified (2026-09-16) for the snapshot values. from code for the decoder.

## Thermal state and throttling

svc28 field 13 carries the thermal state. Field 1 is the health: `UNKNOWN`, `NORMAL`, `LIGHT`, `MODERATE`, `SEVERE`, `CRITICAL` or `SHUTDOWN`. Field 3 says whether throttling is on, and field 4 gives a reason code.

The temperature in field 2 read 0 on every push the desktop client saw. Its unit is unknown, so Visor passes it on without conversion.

The Meta AI app names the peak power levels `THROTTLE_LEVEL_1` to `THROTTLE_LEVEL_3` and `SHUTDOWN`. These come in svc28 field 15.

Large media transfers paused without an error at 11 percent battery (measured 2026-09-14). The same asset resumed once the glasses were charged. See [Airship-file-transfer](Airship-file-transfer). Confidence: inferred that peak power throttling caused the pause, because the throttle level was never read back.

The firmware's thermal configuration names a skin sensor for throttling. Confidence: from code for the names, read from the firmware.

Confidence: unknown for the temperature unit. from code for the enum names.

## Hinge, mount and wear

| Field | Values | Meaning | Confidence |
|---|---|---|---|
| Hinge, field 6 | `UNKNOWN`, `OPEN`, `CLOSED` | Whether the arms are folded | `CLOSED` with the glasses charging in the case (verified 2026-10-10). `OPEN` on the 2026-09-16 snapshot |
| Mount, field 9 | `NONE`, `DON`, `DOFF` | Worn, taken off, or no reading | Verified (2026-09-16): the snapshot read worn. Visor's `worn` flag is `mount` equal to `DON` |
| Overhead, field 39 | Boolean | Set when the glasses are overhead | Unknown. Not seen in captures |

## Touch pad and buttons

| Control | Field | Values named in the Meta AI app | Confidence |
|---|---|---|---|
| Touch pad | svc28 field 5 | `SINGLE_TAP`, `DOUBLE_TAP`, `TAP_HOLD`, `SWIPE_BACKWARD`, `SWIPE_FORWARD`, `SLIDE_BACKWARD`, `SLIDE_FORWARD`, `TRIPLE_TAP`, `PALM_TAP`, `PALM_HOLD`, plus two presence values | from code for the names. Unknown which of them a real tap sends |
| Capture button | svc28 field 4 | `SHORT_PRESS_DOWN`, `SHORT_PRESS_UP`, `LONG_PRESS`, `VERY_LONG_PRESS`, `VERY_VERY_LONG_PRESS`, `EXTREMELY_LONG_PRESS`, `DOUBLE_PRESS` and two more | from code for the names. Press lengths unknown |
| Action button | svc28 field 29 | `SHORT_PRESS_DOWN`, `SHORT_PRESS_UP`, `LONG_PRESS_UP` | from code. Unknown whether this is the capture button |

Other svc28 fields name events that the captures do not show: `tampering` (field 12, with a lux reading and an indoor flag), `water_detect` (field 35), `hot_car` (field 18) and `camera_sensing` (field 36). Not seen in captures.

## LEDs

svc28 field 8 carries the LED state: `led_ok`, `privacy_led_ok`, `led_active` and `privacy_led_active`. The names come from the Meta AI app. The privacy LED flags have not been checked against a recording, so their meaning is unknown.

The LED inside the frame blinks blue in pairing mode. The README and the setup screen say so. Confidence: from code for the screen text. The blink has not been measured in captures.

## Pairing mode

1. Fold both arms.
2. Hold the capture button for about 5 seconds.
3. The LED inside the frame blinks blue.

Visor's setup screen says 5 seconds, which worked on the test pair on 2026-10-12. A Ray-Ban FAQ quoted in the development notes says 12 seconds. Nobody has timed the minimum hold. Confidence: inferred.

Holding the case's back button for 5 seconds is a different route in the onboarding notes. Its effect is unknown.

## Hardware self-checks

svc28 field 7 carries the hardware state, six booleans: `dsp_ok`, `imu_ok`, `mcu_ok`, `microphone_ok`, `speaker_ok` and `captouch_ok`. The snapshot on 2026-09-16 had every check at ok. A false value has not been seen in captures.

The flow below shows how the phone reads all of these. Field numbers for each state are in [Device-state-and-build-info](Device-state-and-build-info).

```mermaid
flowchart LR
    A["Phone sends svc28 type 1000<br/>subscribe to device state"] --> B["Glasses send svc28 type 2005<br/>full snapshot"]
    B --> C["Glasses send types 2006 to 2044<br/>one field each"]
    C --> D["Visor merges each push<br/>into the last known state"]
```

The subscribe, the snapshot and the per-field pushes are in [Status.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/Status.kt). Confidence: verified (2026-09-16) for the flow. from code for the message types.

## Codenames and product names

- `hammerhead` is the product codename in the build fingerprint. The Meta AI app gives it to product 258, the 2023 model. The update query names `ota.hammerhead.user` as a device type.
- `greathammerhead` is the device codename of product 266. Visor reads the product from it.
- `PVT` is the hardware stage. Its meaning is inferred from the usual stage names.

## Open questions

- Which video setting produced the 1728x2304 frames. The sources do not record it.
- Why the live-photo clip runs at a variable rate, about 14 frames per second on average, when the video runs at 30.
- The minimum hold time for pairing mode: 5 seconds worked on the test pair, a Ray-Ban FAQ says 12.
- Which physical control sends the action button, field 29.
- Which touch gestures the glasses send for real taps.
- The unit of the thermal temperature field.
- What the privacy LED flags mean during a recording.
- Whether tamper, water, hot-car and overhead events ever arrive from the glasses.
- Whether peak power throttling is what pauses large transfers at low battery.
- What PVT stands for in this product line.
