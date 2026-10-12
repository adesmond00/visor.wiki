This page lists every screen of the Visor app and the surfaces it puts outside the app: the home screen widget, the Quick Settings tile, the launcher shortcuts and the notifications. For each one it says what it shows and which protocol data feeds it. The protocol behind each feed has its own page.

## Navigation

[VisorNav.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/VisorNav.kt) declares one serializable key per screen and builds the graph with Navigation 3. Opening a screen pushes its key onto the back stack, and back pops it. A first launch opens on the welcome page of setup. The launcher shortcuts, the notifications and the tile open a place over whatever is showing: the gallery, Meta AI, the Live view or setup.

The home tree below shows the screens that the home, the gallery and Meta AI open. Every screen in it has a key except the viewer and the editor, which are overlays that [GalleryScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/GalleryScreen.kt) opens on its own state.

```mermaid
flowchart TD
  Home["Home<br/>HomeKey"]
  Setup["Setup<br/>OnboardingKey"]
  Login["Meta login<br/>MetaLoginPageKey"]
  Gallery["Gallery<br/>MediaKey"]
  Viewer["Viewer and editor<br/>overlays"]
  Live["Live view<br/>LiveKey"]
  LiveSettings["Live settings<br/>LiveSettingsKey"]
  MetaAi["Meta AI diary<br/>MetaAiKey"]
  Memories["Memories<br/>MemoriesKey"]
  Session["Live AI session<br/>LiveSessionKey"]
  AssistantSettings["Assistant settings<br/>AssistantSettingsKey"]
  Settings["Settings<br/>SettingsKey"]
  Home --> Setup
  Setup --> Login
  Home --> Gallery
  Gallery --> Viewer
  Home --> Live
  Live --> LiveSettings
  Home --> MetaAi
  MetaAi --> Memories
  MetaAi --> Session
  MetaAi --> AssistantSettings
  Home --> Settings
```

The settings tree is shown on its own. The topics Meta AI, Language, Live and Phone open their own screens. Every other topic opens a topic page.

```mermaid
flowchart TD
  Settings["Settings<br/>SettingsKey"]
  Topic["Topic page<br/>TopicKey"]
  Glasses["Glasses page<br/>GlassesKey"]
  Language["Language and voice<br/>LanguageKey"]
  Advanced["Advanced<br/>AdvancedKey"]
  Group["Advanced group<br/>SettingsGroupKey"]
  Flags["Flags<br/>FlagsKey"]
  Diagnostics["Diagnostics<br/>DeviceKey"]
  EventLog["Event log<br/>EventLogKey"]
  Backup["Backup<br/>BackupKey"]
  About["About<br/>AboutKey"]
  Notify["Notify apps<br/>NotifyAppsKey"]
  Phone["Phone access<br/>PhoneAccessKey"]
  Settings --> Topic
  Settings --> Glasses
  Settings --> Language
  Settings --> Advanced
  Settings --> Backup
  Settings --> About
  Settings --> Notify
  Settings --> Phone
  Advanced --> Group
  Advanced --> Flags
  Advanced --> Diagnostics
  Advanced --> EventLog
```

The shared stage is the one 3D view of the glasses. [VisorNav.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/VisorNav.kt) draws it under the home, the settings, the Live view and setup, and those screens leave it a hole where the pair is. Every other screen covers it.

Confidence: from code.

## Surfaces outside the app

These run without a screen open. [Outside.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/outside/Outside.kt) keeps one status line for the widget and the tile. It takes the connection state, the last battery and posture that [LastSeen](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/home/LastSeen.kt) keeps across launches, and the newest moment on the phone.

| Surface | Code | What it shows | Tap or press |
|---|---|---|---|
| Home widget | [GlassesWidget.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/outside/GlassesWidget.kt) | Mood word, glasses battery, case battery. The wide size adds the newest moment, its day and its counts. With no photo it says "No photos yet". | Opens the app on the home. |
| Quick Settings tile | [GlassesTile.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/outside/GlassesTile.kt) | Label "Visor", subtitle with the mood word and the glasses battery. Active while the glasses are here. | Here or recording: Live view. Importing: gallery. Glasses absent or no Bluetooth permission: the app. Otherwise it asks the service to reconnect. |
| Launcher shortcuts | [shortcuts.xml](https://github.com/macedonga/visor/blob/main/app/src/main/res/xml/shortcuts.xml) | Three shortcuts: Live view, Gallery and Meta AI. | Each opens its place. |
| Live update notification | [GlassesService.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/connection/GlassesService.kt) | Title "Live view", then "Recording", "On air" or "Watching". Ongoing, quiet: no sound, no vibration, no badge. | Tap opens the Live view. The Stop action ends the stream. |
| Import notification | [AutoImport.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/AutoImport.kt) | How many files came, with the newest photo as its picture. Low importance. Sent only after an automatic import saved something. | Opens the gallery. |
| Connection notification | [GlassesService.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/connection/GlassesService.kt) | The foreground notification with the connection state in words. | Opens the app. |

The tile and the widget show the same words as the home. A pair out of reach shows no live percentage.

Confidence: from code.

## Home

The home has the glasses under their light at the top. A sheet rides up over the stage as the feed scrolls. From the top, the sheet holds:

1. A greeting with the owner's first name, read from the phone's own contact card. It needs the contacts permission.
2. A status pill with the connection in words. It holds the import progress, and the Allow and Set up buttons when they are needed.
3. The moments: up to five groups of the phone's photos and videos from Pictures/Visor and Movies/Visor, split wherever two shots are more than two hours apart.
4. A waiting page while captures wait on the glasses or are coming over. It shows the count, the progress and an Import button.
5. Four facts: free space on the glasses, their volume, the last capture, and the temperature.
6. Places: Gallery, Live view, Meta AI and Settings.

The facts take their values from the device state the glasses push over svc28: storage, volume and battery temperature. The volume falls back to the phone's own media volume while it plays to the glasses. The last values are kept in the preferences file "home", so the facts show something while the glasses are away. A dash shows where no value is known yet. While the home is linked and on screen, it asks the glasses for a fresh device snapshot every 60 seconds. See [Device-state-and-build-info](Device-state-and-build-info) and [Capture-list](Capture-list).

### The light

The light is the one thing that shows what the glasses are doing. [Light.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/stage/Light.kt) gives each mood a color and a breath. The colors stay near white, with a small lean towards one hue.

| Mood | When | Look |
|---|---|---|
| ABSENT | No glasses are paired. | Near dark, cold. |
| FAR | The link is lost or disconnected. | Dim, cold, still. |
| SEARCHING | Linking, not yet ready. | Half level, breathes every 4 s, leans cool. |
| CONNECTED | Linked and nothing else. | Full neutral beam, breathes every 9 s. |
| CHARGING | Battery reports charging. | Leans green, breathes every 6 s. |
| RECORDING | Live view running, a stream active, or video being captured. | Leans red, breathes every 2 s. The capture LED pulses. |
| LOW_BATTERY | Battery at 10 percent or less. | Leans amber. |
| IMPORTING | A media import is moving files. | Leans blue, breathes every 1.4 s. |
| ASLEEP | A try went unanswered, and the glasses were last seen folded. | Dim, nearly still. |
| IN_CASE | A try went unanswered, and the glasses were last seen in their case. | Green lean, as charging. |
| GOING_LIVE | Live view joining Wi-Fi Direct, before the first frame. | Leans red, breathes every 1.8 s. |

The home picks the mood in this order. Importing comes first. A live view with the link down is recording. A try that went unanswered falls back to in case, asleep or far from the last posture. Otherwise the mood follows the link, the stream, the charge and the battery. The temples fold unless the mood is connected, recording, low battery or importing, and then they follow the hinge reported by the glasses.

Events add to the light. A photo taken while the home is open gives a 0.35 s white flash and a shutter tick. An accepted settings write gives a pulse and a nod. A refused one gives a flicker and a shake. A failed Live view flickers twice.

Confidence: from code. The colors and timings are design choices, not protocol facts.

## Gallery

The gallery shows the newest item, or the one picked, large on a stage lit by its own colors. A sheet rides up over it with everything else by day. The grid holds the phone's copies from Pictures/Visor and Movies/Visor, merged with the captures still on the glasses. A capture on the glasses only shows its preview and a mark, and it is imported when it is opened or selected. The merge is in [GalleryModel.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/GalleryModel.kt).

The island above the grid holds three kinds of notice. It shows the captures waiting on the glasses with an Import all button. It asks for the place permission when the phone should put a place on what the glasses take. It shows why the last import fell short. A favorites filter shows only the marked items.

Selecting items opens a bar with share, favorite, delete and import. Delete takes the items out of sight at once, and an Undo pill is shown for 5 seconds before they go to the system trash. A deleted capture is remembered in dismissed.json, so its copy on the glasses is not offered again. Import from the gallery goes through the permission step of [ImportGate.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/ImportGate.kt). See [Media-import-pipeline](Media-import-pipeline).

### Viewer

The viewer opens over the grid. The photo's colors spill behind it, as the home's light does. The top shows the date and the time. A pill of actions sits below: favorite, play or pause for a video or a Motion Photo clip, share, edit and delete. A tap shows or hides the controls. A swipe down closes the viewer once it passes 12 percent of the screen height. A swipe up opens the details. A swipe to the side moves through the rest. A live photo plays its clip from the last bytes of its Motion Photo file.

### Details

The details sheet opens from the viewer. It shows:

- When and where: the date, and the place name from the platform geocoder when a place was noted. "On the glasses" shows for a capture with no copy on the phone.
- The file: resolution, megapixels, length for a video, size and name.
- The camera: model, exposure and optics.
- The sensors: the tilt at the shutter as a level, the pitch and the rotation, a motion graph, the peak motion, the exposure, and the raw IMU sample count.

The sensor values come from the IMU and frame logs kept with the capture. See [SensorReading.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/SensorReading.kt) and [Live-photos-and-capture-formats](Live-photos-and-capture-formats).

### Editor

The editor changes a photo from its original. A live photo gets a strip of its clip's frames, and the picked frame becomes the photo. The strip is decoded again each time the editor opens, with a loader, and it is not stored on disk. The editor also has a level dial to straighten the picture, and a crop with Original, Square, 4:5 and 9:16. Reset returns to the original, and Cancel leaves the photo as it was.

Done calls [Darkroom.apply](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Darkroom.kt). It writes the photo again in place: a JPEG with the camera's Exif, and a Motion Photo if the capture has a clip. The edit is stored in gallery.json. The HEIC and the clip stay, so the edit can be changed or undone.

Confidence: from code.

## Live view

The Live view shows the glasses' camera on the phone. It is opened from the home, from the tile, from the launcher shortcut or from the notification. The stage's light turns to GOING_LIVE while Wi-Fi Direct joins. The screen shows three steps, Wi-Fi Direct, Glasses and Camera. The first frame blooms out to fill the screen. A tap steps back into a lit window with the readouts and the controls. The screen is immersive until a swipe brings the bars back.

Controls:

- REC records to Movies/Visor. The recording keeps the glasses' HEVC as it arrives. See [LiveRecorder.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/LiveRecorder.kt).
- Instant replay keeps the last moments in memory, 120 seconds by default. One tap saves them as an MP4 in Movies/Visor.
- Snapshot saves the picture on the screen, or the glasses' own HEIC, to Pictures/Visor.
- Listen plays the glasses' microphones through the phone's speaker while watching. Recordings always get the sound.
- Broadcast sends the stream to an RTMP or RTMPS server, as H.264 or HEVC. The H.264 path goes through [Transcoder.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Transcoder.kt). Recordings and replays never transcode.

The overlays are the link readouts, the heat and battery readouts with a warning at each heat level, and a grid. Only the heat readout is on by default.

### Live settings

[LiveSettingsScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/media/LiveSettingsScreen.kt) holds the settings that [LiveSettings](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/LiveSettings.kt) stores in the preferences file "live":

- Quality: automatic by default. It starts at the best the link holds and steps down when the link struggles or the glasses heat up. Manual mode sets the resolution, the bitrate (4 Mbps by default) and the frame rate (30 by default).
- Wi-Fi band: 2.4 GHz by default. The Live settings text says that at 5 GHz the glasses' Wi-Fi drops within seconds of streaming. The measured cause is the 80 MHz group on 5 GHz, see [Wi-Fi-Direct](Wi-Fi-Direct#the-80-mhz-firmware-hang).
- Replay length, the overlays, and the listen switch.
- Broadcast: the RTMP address, the stream key and the codec.
- What happened: the Live lines of the event log.

Live AI runs its own stream through the same machinery, started by the assistant with its own app id. It has no control on this screen. See [Assistant-in-the-app](Assistant-in-the-app) and [Live-stream](Live-stream).

Confidence: from code. The protocol behind the stream is on [Live-stream](Live-stream) and [Wi-Fi-Direct](Wi-Fi-Direct).

## Meta AI

The Meta AI screen is a diary. Its days run newest first. Each day has:

- A few lines written by the user's own model when the day's conversations close. The model that writes them can be set apart from the answer model.
- The photos the glasses took for the day's questions.
- Its conversations. A question shows in gray and its answer in white, with no bubbles. A conversation started by Live AI shows as one block.

A calendar sheet marks the days with entries, and it holds a search across all the exchanges. A composer takes text, and a hold-to-talk microphone that uses the phone's own recognizer. An answer to a question asked from the phone stays on the phone. Each exchange can be copied, shared, asked again, continued or deleted. Delete comes with an Undo.

A conversation stays open for the memory window after its last question, 10 minutes by default. A question inside that window joins the conversation. The window is set in the assistant settings.

The light is the assistant's own: rest, listening, thinking, speaking. It takes a tint from the photo when the question had one.

### Memories

The model writes memories through a tool call while it answers. The memories page lists them with the date they were made. The user can add one by hand, or forget one with an Undo.

### Live AI session

One Live AI conversation opens as a page of its own. It shows its frames, and its transcript.

The diary is kept on the phone, one file per day, with the memories file and a folder of photos. Photos are decoded when they are shown and held in a memory cache of 24 MB. Nothing is written back to disk for them.

See [Assistant-in-the-app](Assistant-in-the-app), [Assistant-protocol](Assistant-protocol), [Assistant-events](Assistant-events) and [Assistant-follow-ups-and-photos](Assistant-follow-ups-and-photos).

Confidence: from code.

## Settings

The settings root opens with the glasses under the stage light: the name, the battery, the case and the firmware. A tap on the header opens the glasses page.

Below the header are:

- Search. It covers the curated settings, every setting in the catalogue, and Visor's own pages by name. Results open in place.
- Quick tiles. These are switches pinned by the user. The defaults are Do not disturb, the wake word, notifications, battery saver and wear detection. The pinned list is kept in the preferences file "pins".
- Topic cards. Meta AI, Language, Notifications, Controls, Sound, Wear, Camera, Photos, Live, Privacy and Phone. Each row shows a summary of its settings. Meta AI, Language, Live and Phone open their own screens. The rest open a topic page.
- Advanced, with the count of all settings and how many were changed.
- Backup, with the date of the last backup.
- About, with the version.

### Topic page

A topic page lists its settings in the order of [Topics.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/Topics.kt). A row shows its name and value. A setting that differs from its default shows a dot and a Restore action. A choice shows as pills when there are few options, and as a sheet when there are many.

A write waits for the glasses to answer. An accepted write gives a nod and a pulse of light. A refused write slides back, with a flicker and one line of text. See [Settings-and-RLDrive](Settings-and-RLDrive) and [Settings-catalogue](Settings-catalogue).

### Advanced

Advanced lists every setting the glasses keep, grouped as the firmware groups them. Refresh reads them all again, and the page shows when they were last read. The groups for a display, Display and Neural band gestures, are dimmed unless the connected build has a display. The build fingerprint names the product.

Its tools are:

- Flags: the server-side switches that Meta keeps on the glasses. [FlagsScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/FlagsScreen.kt) reads them, lets them be changed, sends the changes, and restores the original values. See [MobileConfig](MobileConfig).
- Diagnostics: a plain page with the link state, the glasses' device readings and their build info, and buttons to allow permissions, connect, disconnect and set up.
- Event log.

### Glasses, language, backup, about, notifications and phone access

- Glasses page: four sections. "These glasses" shows the name, color, frame, lenses, serial and firmware. Power shows the glasses' and the case's battery, and the heat and storage. Link holds connect and disconnect. Account holds log out and change owner. Setup holds set up new glasses and forget these. See [Meta-login-and-ownership](Meta-login-and-ownership).
- Language and voice: the glasses' language and voices. The user can switch, or fetch a language pack from Meta and send it to the glasses. A four-step bar shows the progress: asking, switching, download and transfer. See [Assistant-voice-and-languages](Assistant-voice-and-languages).
- Backup: a file with the changed glasses settings, the assistant settings, the notification choices, the import mode, the Live settings and the pinned tiles. It also holds the glasses' serial. The API key, the Meta login and the RTMP stream key stay out of it. Restore reads the file back, with progress. The fields are in [Backup.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/Backup.kt).
- About: the Visor version and code, the glasses' firmware in words, and the licenses of the work it stands on.
- Notify apps: notifications per app. See [Notifications-and-contacts](Notifications-and-contacts).
- Phone access: the permissions Visor needs in one place, with the ones that are missing.

Confidence: from code.

## Event log

The event log keeps the last 1000 lines in memory, for as long as the process lives. Each line comes from the connection, a service message, a warning, the media import, the settings, or the Live view. The lines start with a prefix such as "Media:", "Settings:" or "Live:". Copy all puts the text on the clipboard. Clear empties the log. "Get a bug report from the glasses" asks the glasses for a bug report, which comes back over airship and is saved to Download/Visor. Debug builds also write the log to a file in the app's private folder. See [Debugging](Debugging).

Confidence: from code.

## Setup

Setup opens on the welcome page on a first launch, and from the status pill later. It has animated steps with the pair, permissions with a reason for each, the Meta login, the pairing with nearby glasses, and the ownership step. The steps live in [Onboarding.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/setup/Onboarding.kt). See [Setup-flow](Setup-flow).

Confidence: from code.

## Open questions

- Whether the 5 GHz warning in the Live settings also holds for 20 and 40 MHz groups. Only the 80 MHz group was measured. See [Wi-Fi-Direct](Wi-Fi-Direct).
- Whether the volume fact shows the glasses' own level in every case. It falls back to the phone's media volume while the phone plays to the glasses, and the two can differ.
