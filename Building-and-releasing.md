This page covers how to build Visor from source, how a debug build differs from a release build, and how the release workflow publishes an APK. The steps are for a developer with a checkout of the repository. Installing a published release is in the README under Install.

## Toolchain

1. JDK 21. The README says the JDK bundled with Android Studio works. The CI uses Eclipse Temurin 21. From code, the convention plugins compile to Java 17 bytecode.
2. The Android SDK with platform 37.0 (`platforms;android-37.0`). The CI also installs build-tools 37.0.0, for `apksigner`.
3. The Gradle wrapper in the repository, which pins Gradle 9.7.1 in `gradle/wrapper/gradle-wrapper.properties`. Use `./gradlew`, not a system Gradle.

Versions live in [libs.versions.toml](https://github.com/macedonga/visor/blob/main/gradle/libs.versions.toml) and nowhere else. The compile and target SDK are 37 and the minimum SDK is 29, which is Android 10. The convention plugins in `build-logic` read these values, so changing a version means editing that file. From code.

[gradle.properties](https://github.com/macedonga/visor/blob/main/gradle.properties) turns on the configuration cache and the build cache, and gives the daemon 4 GB of heap. From code.

## Local properties and environment

Two names go in `local.properties`, at the repository root. The file is git-ignored. Only the names are listed here:

- `VISOR_META_HW_TOKEN`
- `VISOR_META_AR_TOKEN`

[core/identity/build.gradle.kts](https://github.com/macedonga/visor/blob/main/core/identity/build.gradle.kts) reads each name from the environment first, then from `local.properties`, and compiles the value into `BuildConfig`. Without a value the Meta login and the ownership step of setup fail with a message that names the missing key. The app still builds and runs. From code.

The release signing reads environment variables only, not `local.properties`. From code, in [app/build.gradle.kts](https://github.com/macedonga/visor/blob/main/app/build.gradle.kts):

- `VISOR_KEYSTORE`: the path to the PKCS12 keystore file.
- `VISOR_KEYSTORE_PASSWORD`: the keystore password, which is also the key password.
- `VISOR_KEY_ALIAS`: the alias of the key in the keystore.

When `VISOR_KEYSTORE` is unset, or the file it names does not exist, the release build has no signing configuration and comes out unsigned. From code. This path has not been run.

The release build also reads `VISOR_VERSION_NAME` and `VISOR_VERSION_CODE`. Without them a local build is version 0.1, code 1.

The repository ignores keystores, `*.jks` files, `keystore.properties` and `local.properties`. The release key never goes in the repository.

## Debug and release builds

| | Debug | Release |
|---|---|---|
| Command | `./gradlew :app:assembleDebug` | `./gradlew :app:assembleRelease` |
| Output | `app/build/outputs/apk/debug/app-debug.apk` | `app/build/outputs/apk/release/app-release.apk` |
| Signing | The default debug key of the build machine | The release key, when the environment names it |
| Logging to files | Yes, see the wire log section | No |
| Debug-only receiver | Yes, in `app/src/debug` | No |
| Minification | Off | Off, `isMinifyEnabled` is false |

Both builds use the same application ID, `com.macedonga.visor`. The debug build has no suffix. From code. Android refuses to install an app over one signed with a different key. Switching between a debug build and a release build therefore needs an uninstall first, in either direction.

Uninstalling removes the app's private storage. That includes the Meta login, the glasses' keys, and the assistant's diary with its photos. From code, and the README says the login and keys go. Set up again after the switch.

The debug receiver in `app/src/debug` drives the app from adb. It is described on [Debugging](Debugging).

## Installing

For a debug build:

1. Build with `./gradlew :app:assembleDebug`.
2. Install with `adb install -r app/build/outputs/apk/debug/app-debug.apk`.

The `-r` flag reinstalls over the same signing key and keeps the data. A key change fails with a signature error, so uninstall first, as above.

For a release, the README covers the steps. Download `visor-<version>.apk` and its `.sha256` file from the release, compare the hash, and install the APK. Android asks for permission to install from the browser or file manager.

The release APK is signed with this certificate, as the README records:

```
CN=Visor
SHA-256: F6:01:C7:FE:63:EF:04:E0:7F:66:8A:EC:BA:5A:2B:9C:23:90:C4:C0:22:B5:2B:5F:B0:F6:D3:04:22:7C:B9:C7
```

The fingerprint is copied from the README.

## Release workflow

[release.yml](https://github.com/macedonga/visor/blob/main/.github/workflows/release.yml) builds the signed APK and publishes it as a GitHub release. It runs in two cases: a push of a tag like `v1.2.3`, and a manual run with a version such as `1.2.3`, which makes a draft on the chosen commit. The workflow runs one release at a time and never cancels a running one. From code. The steps, in order:

1. Work out the version. The name must match `X.Y.Z`, with an optional suffix such as `-beta.1`. The version code is `X * 10000 + Y * 100 + Z`, so 1.2.3 becomes 10203. A suffix makes the release a prerelease. A manual run makes a draft.
2. Set up Temurin JDK 21.
3. Set up the Android SDK with platform-tools, `platforms;android-37.0` and `build-tools;37.0.0`.
4. Set up Gradle, with its cache read-only.
5. Check that three repository secrets are set: `VISOR_KEYSTORE_BASE64`, `VISOR_META_HW_TOKEN` and `VISOR_META_AR_TOKEN`. Decode the keystore into the runner's temporary folder.
6. Run `./gradlew :app:assembleRelease`, with the signing, the version and the two Meta values in the environment.
7. Check the signature with `apksigner verify --print-certs`, which prints the certificate's SHA-256 in the log. Copy the APK to `dist/visor-<version>.apk` and write its `.sha256` file beside it.
8. Create the GitHub release `v<version>` with the APK and the hash file. The title is "Visor <version>", and the notes are generated from the commits. A manual run creates a draft on the commit it ran from.
9. Remove the decoded keystore. This step runs even if an earlier step failed.

The repository secrets the workflow reads are `VISOR_KEYSTORE_BASE64`, `VISOR_KEYSTORE_PASSWORD`, `VISOR_KEY_ALIAS`, `VISOR_META_HW_TOKEN` and `VISOR_META_AR_TOKEN`. Their values are not in this page.

A tag must be pushed to trigger the release. To make a draft, run the workflow by hand with a version, and publish the draft from the GitHub releases page.

The build workflow, [build.yml](https://github.com/macedonga/visor/blob/main/.github/workflows/build.yml), runs on each push to main and on each pull request. It builds `:app:assembleDebug` and uploads the APK as an artifact named after the commit, kept for 14 days. There are no tests. From code.

The build workflow does not set the two Meta values. A debug build from CI therefore cannot log in to Meta. From code.

## Debug logging and the wire log

Debug builds write every Bluetooth frame to `files/wire.log` in the app's private storage, in the desktop client's format. Wi-Fi frames do not go there. The writer is set up in [ConnectionModule.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/di/ConnectionModule.kt). From code. Release builds write no wire log.

Debug builds also write `events.log`, and print the bytes of each service Visor does not answer to logcat. From code, in [EventLog.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/log/EventLog.kt).

Pull the wire log with the command in the README:

```
adb exec-out run-as com.macedonga.visor cat files/wire.log
```

`exec-out` keeps the bytes exact. `adb shell` turns line feeds into CRLF and damages binary output, as seen on 2026-10-11. See [Debugging](Debugging#reading-wirelog).

SECURITY.md asks to remove serial numbers, Bluetooth addresses, tokens and API keys from a log before it is shared. Do the same before attaching one to an issue or a pull request.

## Open questions

- Whether a release APK built from the repository matches the fingerprint in the README. This wiki did not compare them.
- The version code is `minor * 100 + patch`. A minor version of 100 or more would overflow into the major number. The policy for that case is not written down.
- The build workflow does not set the two Meta values, so a debug APK from CI cannot log in to Meta.
- The unsigned release path, when no keystore is set, has not been run.
