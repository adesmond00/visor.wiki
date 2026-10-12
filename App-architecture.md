Visor is one Android app. The `app` module holds the activity, the screens, the foreground service and the debug receiver. Nine library modules under `core/` hold the protocol, the link, the identity, the media and the settings. This page says what each module owns, how they depend on each other, and which classes run the connection.

## Modules

The project has ten Gradle modules. [settings.gradle.kts](https://github.com/macedonga/visor/blob/main/settings.gradle.kts) lists them, and each module has its own build file under the module folder.

| Module | Owns | Depends on |
|---|---|---|
| `app` | Activity, Compose screens, `GlassesService`, event log, setup, media import, `DebugReceiver` in debug builds | All nine `core` modules below |
| `core:protocol` | Wire format, ciphers, handshake messages. Plain JVM, no Android | Nothing |
| `core:transport` | The byte pipe: RFCOMM, LE L2CAP with `LeKeeper`, TCP, SDU framing, `WireLog` | Nothing |
| `core:session` | `GlassesSession`: one link, its handshake, the channel mux, the reconnect loop | `protocol` (api), `transport` (api) |
| `core:identity` | Owner key store, svc36 trust, Meta login, ownership change, `diagnose()` | `session` (api) |
| `core:connection` | `GlassesConnection`, `GlassesState`, the svc100 canary, svc28 device state | `identity` (api) |
| `core:media` | Airship file receiver, capture list, Live stream, `GlassesConfig` | `connection` (api) |
| `core:settings` | Settings over svc31 and RLDrive, the settings catalog, contacts | `connection` (api), FlatBuffers (impl) |
| `core:assistant` | Answers the glasses' assistant service with the user's own model | `connection` (api), `media` (impl) |
| `core:design` | Colors, type and the theme, on Material 3 | Material 3 only |

The arrows in the next diagram point from a module to the modules it compiles against. The dotted arrow is an `implementation` dependency. The solid arrows are `api` dependencies, except `app`, which uses all of them as `implementation`.

```mermaid
flowchart LR
    APP["app"]
    ASSIST["core:assistant"]
    SET["core:settings"]
    MEDIA["core:media"]
    CONN["core:connection"]
    ID["core:identity"]
    SESS["core:session"]
    TRANS["core:transport"]
    PROTO["core:protocol"]
    DESIGN["core:design"]
    APP --> ASSIST
    APP --> SET
    APP --> MEDIA
    APP --> CONN
    APP --> ID
    APP --> SESS
    APP --> TRANS
    APP --> PROTO
    APP --> DESIGN
    ASSIST --> CONN
    ASSIST -.-> MEDIA
    MEDIA --> CONN
    SET --> CONN
    CONN --> ID
    ID --> SESS
    SESS --> PROTO
    SESS --> TRANS
```

Confidence: from code. Read from the build files of every module.

## Main classes

The connection runs through six classes. The diagram after the list shows how a call moves between them.

- **GlassesService** ([GlassesService.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/connection/GlassesService.kt)). The foreground service. It calls `GlassesConnection.start`, holds the LE link, posts the notification and stops itself when there is no glasses to reach.
- **GlassesConnection** ([GlassesConnection.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/GlassesConnection.kt)). One per process. It picks the target, creates one `SessionHost` per attempt, reads the session's events, publishes `GlassesState` and decides the verdict on each attempt.
- **GlassesState** ([GlassesState.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/GlassesState.kt)). One immutable value: target, link, reason, failure, diagnosis, device and info. The connection exposes it as a `StateFlow`.
- **GlassesSession** ([GlassesSession.kt](https://github.com/macedonga/visor/blob/main/core/session/src/main/kotlin/com/macedonga/visor/core/session/GlassesSession.kt)). Owns one `Transport`. It runs the reconnect loop, one attempt at a time, and the read pump after READY.
- **SessionHost** ([SessionHost.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/SessionHost.kt)). An interface between the connection and the session, so the connection does not depend on the session's internals.
- **GlassesSessionHost** and **RealSessionHostFactory** ([GlassesSessionHost.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/GlassesSessionHost.kt)). The first wraps a real `GlassesSession`. The factory builds one per attempt, with the bundle's trust exchange and the app's responders by service id.
- **TransportFactory** ([TransportFactory.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/TransportFactory.kt)). Turns a `GlassesLink` into a `Transport`. The app's `AndroidTransportFactory` returns `LeFirstTransport` for a Bluetooth link and `TcpTransport` for a Wi-Fi link.

The next diagram shows the calls. The service asks the connection, the connection asks the factory for a session host, and the session host wraps the session that owns the transport.

```mermaid
flowchart TD
    SVC["GlassesService<br/>foreground"] -->|"start, stop, retry"| CONN["GlassesConnection"]
    CONN -->|"store.load and store.all"| STORE["IdentityStore"]
    CONN -->|"create per attempt"| RSHF["RealSessionHostFactory"]
    RSHF -->|"transports.create"| TF["TransportFactory"]
    RSHF -->|"builds"| SH["GlassesSessionHost"]
    SH -->|"wraps"| SESS["GlassesSession"]
    SESS -->|"owns"| TR["Transport"]
    SESS -->|"events"| CONN
    CONN -->|"StateFlow"| UI["Screens, notification,<br/>event log"]
```

Confidence: from code.

## Threads and coroutines

- `GlassesService` runs on a `SupervisorJob` over `Dispatchers.Default`. The connection's `start`, the notification collector and the LE hold run on that scope.
- `GlassesConnection` reads and writes the identity store on `Dispatchers.IO`. The dispatcher is a constructor parameter.
- `GlassesSession` runs its supervisor on the scope it receives in `start`. Events go to one unbounded channel with one consumer, `GlassesConnection`. Work from `submit` goes to a second unbounded channel and runs beside the reads inside `pump`.
- The transports move blocking socket and GATT calls onto `Dispatchers.IO`.
- `GlassesConnection` re-broadcasts service data and warnings through `SharedFlow`s with 64 extra slots and drop-oldest. Airship chunks and Live frames skip that flow, so a burst of them cannot push out a status message.
- Shared values are `StateFlow`s: `GlassesState`, `running`, `LinkKind.overLe` and `LeKeeper.connected`.

Confidence: from code.

## Dependency injection

The app uses Hilt. `VisorApp` is annotated `@HiltAndroidApp` and injects `EventLog`, so the log exists from process start. It records sessions that run while no screen is open. `MainActivity`, `GlassesService` and `DebugReceiver` are `@AndroidEntryPoint`.

[ConnectionModule.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/di/ConnectionModule.kt) builds the connection graph as singletons. It provides the identity store, sealed with a Keystore key in the app's files directory. It also provides the transport factory, `LeKeeper`, `LinkKind`, `LinkMeter`, the responders for each service, `GlassesConnection`, `LiveStream`, `MediaImport`, `GlassesConfig` and `Assistant`.

`Assistant` enters the graph through a `javax.inject.Provider`. The code comment gives the reason: the assistant needs the connection that the session host factory feeds.

Confidence: from code.

## What runs in the foreground service

`GlassesService` is a foreground service of type connected device. The app starts it from the Home screen when the glasses are paired and the service is not running ([HomeScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/home/HomeScreen.kt)). The glasses tile, the Device screen and the glasses settings page also start or stop it. While it runs, it does these things:

- Connects to the glasses through `GlassesConnection.start`. The target comes from the intent extras, or else from the one stored pair.
- Holds the bonded glasses over LE through `LeKeeper`, for as long as the service runs.
- Sets the LE connection priority to high while the link is READY and the hinge is open, and to balanced otherwise.
- Moves a session from RFCOMM to LE once LE comes up. This happens at most once a minute and never during a Live stream.
- Syncs contacts, notes places, runs the automatic import and keeps the own-voice language path up to date.
- Updates the notification. While idle it shows the connection words. While the Live runs it shows a Live Update on Android 16 and later.

The service stops itself when the connection reports no target with a reason. That happens when no glasses are set up, or when more than one pair is stored.

Confidence: from code. The Live Update branch is from code and was not run on a device.

## What stays on the phone

Visor has no backend, no analytics and no crash reporting. [gradle/libs.versions.toml](https://github.com/macedonga/visor/blob/main/gradle/libs.versions.toml) names no analytics or crash SDK, and no build file adds one.

The app still makes network calls. The code contains these:

- Meta login and change of owner, in `core:identity` under `token/` and `provision/`.
- Meta's graph endpoints for the frame style and the language packs, in `GlassesLook.kt` and `LanguagePacks.kt`.
- The model endpoint of the assistant. [Brain.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/Brain.kt) posts to the Anthropic messages API, and [AssistantConfig.kt](https://github.com/macedonga/visor/blob/main/core/assistant/src/main/kotlin/com/macedonga/visor/core/assistant/AssistantConfig.kt) names an OpenAI base URL by default. The user chooses the model.

Data stays in the app's own storage. The identity store lives in `files/identity`. The assistant diary lives in `files/assistant` and `assistant_turns.json`. Airship files are spooled in the cache directory. The debug build also writes `files/wire.log` and `files/events.log`. See [Debugging](Debugging).

Confidence: from code.

## Open questions

- Whether the service restarts with its last target after the system kills the process. It is `START_STICKY`, but a null intent gives no target, so the stored pair decides. Not tested on a device.
- Whether the Live Update branch behaves as the code says on Android 16. Not checked on a device.
