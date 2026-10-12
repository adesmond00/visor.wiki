This page covers the glasses' firmware: the build fingerprint, the Android base, the versions named in the sources and how an update offer is queried. Visor does not install firmware, and this page does not describe how to.

## Build fingerprint

The glasses report their build as one string on svc100 field 1. The string follows Android's fingerprint format.

```
Meta/hammerhead/greathammerhead:14/UKQ1.250303.001/70523680060800100:user/release-keys
```

Confidence: verified (2026-09-17) for the string. The desktop client read it from the glasses.

| Part | Value | Meaning | Used by Visor | Confidence |
|---|---|---|---|---|
| 1, brand | `Meta` | The maker of the build | No | verified (the value) |
| 2, product | `hammerhead` | The product family | Yes. [Topics.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/Topics.kt) looks for `hypernova` or `display` here to tell the display model apart | from code |
| 3, device and release | `greathammerhead` and `14`, split by a colon | `greathammerhead` is the device codename. `14` is the Android release | Yes. The device name maps to the Meta product id in [SettingSpec.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/SettingSpec.kt) | from code. The meaning of `14` is inferred |
| 4, build id | `UKQ1.250303.001` | An Android-style build identifier | No | Meaning unknown |
| 5, incremental and type | `70523680060800100` and `user` | The firmware version, then the build type | Yes. [GlassesPage.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/GlassesPage.kt) shows the number before `:user` as the firmware version | from code. `user` as a release build is inferred |
| 6, tags | `release-keys` | The build is signed with release keys | No | inferred |

## Android base

The release field reads `14`. In Android's fingerprint format this is the Android version, so the firmware is built on Android 14. Confidence: inferred. Nothing in the sources asks the glasses for their Android version directly.

The Android version of the phone is a separate matter. Visor needs Android 10 or later on the phone, as the README says.

## Firmware versions named in the sources

| Version | Where it is named | What is known | Confidence |
|---|---|---|---|
| `70523680060800100` | The build string on svc100, read by the desktop client on 2026-09-17. The update query on 2026-10-09 offered it as a full image | The version the test pair ran before 2026-10-04. The update query still offers it | verified (2026-09-17 and 2026-10-09) |
| `72387580077200100` | The README, as the version Visor is tested on. The glasses' own bug report on 2026-10-09 | Installed on the test pair on 2026-10-04 by an automatic update session that started from `70523680060800100`. The image was built on 2026-09-22 | verified (2026-10-09) |
| `12.14.7` | The case state on svc28 field 2, read 2026-09-16 | The case's firmware, not the glasses' | verified (2026-09-16) |
| `128.0.0.0.0` | svc100 field 9, read 2026-09-17 | Not identified in any source | unknown |

Two sources name different builds. The desktop client read `70523680060800100` on 2026-09-17, and the README names `72387580077200100`. Both are right for their dates. The README and the bug report are newer, so the glasses now run `72387580077200100`. Confidence: verified (2026-10-09).

## How an update offer is queried

The phone can ask Meta whether a newer image exists for a pair. The steps below are the protocol level only. The Visor code does not send this query. The reply shapes were observed on 2026-10-09 with the developer's own Meta login.

1. The phone sends a form-encoded GraphQL request to Meta's AR endpoint, `ar-genai.graph.meta.com`. The request carries the AR token from the Meta login in an OAuth authorization header. See [Meta-login-and-ownership](Meta-login-and-ownership).
2. The operation is `FetchConstellationUpdates`. Its variables hold one request per device.
3. Each device request carries the glasses' serial, a device type of the form `ota.<codename>.user`, a firmware version and a flag that asks for the full image only. The Gen 2 device type `ota.greathammerhead.user` was tried.
4. A firmware version of `0` asks for the full image. The reply then carries a signed download URL and a checksum for the image.
5. When the glasses already run the newest image, the reply holds `firmware_update_info` as null.

On 2026-10-09 the query offered only `70523680060800100`, as a full image. It offered nothing for `72387580077200100`, in full or as a delta, for either device type. The newer build is therefore not reachable by this query with that login. Confidence: verified (2026-10-09).

The Visor code does not send this query. The language packs use a sibling query, `FetchConstellationFeatureUpdates`, from the same endpoint. See [Assistant-voice-and-languages](Assistant-voice-and-languages). Service 29, the firmware update service, is named in [Constants.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Constants.kt). No code sends to it. Confidence: from code (not found in the code).

## Related pages

- [MobileConfig](MobileConfig) covers the firmware's feature flags, which Visor reads from the glasses' bug report and writes back.
- [Assistant-voice-and-languages](Assistant-voice-and-languages) covers the language packs that come from the same endpoint as the update query.
- [Device-state-and-build-info](Device-state-and-build-info) lists the svc100 fields that carry the build string and the serial.
- [Glasses-hardware](Glasses-hardware) covers the hardware the firmware runs on.

## Open questions

- Whether a build newer than `72387580077200100` exists, and how to reach it. The update query does not show it.
- Whether the glasses take delta updates at all. The query showed none for the test pair.
- What the build id `UKQ1.250303.001` means.
- Whether the release field `14` is the real Android version. The sources only infer it.
- What `128.0.0.0.0` in svc100 field 9 means.
