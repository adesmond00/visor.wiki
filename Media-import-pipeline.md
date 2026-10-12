This page follows a photo or a video from the glasses to the phone's gallery, as the app does it. It covers what starts an import, how the files arrive, how they are put together, what the phone keeps, and where each file lands. The protocol under the import is on [Capture-list](Capture-list), [Airship-file-transfer](Airship-file-transfer) and [Wi-Fi-Direct](Wi-Fi-Direct).

## Flow from capture to gallery

The flowchart shows the path of one capture. The phone asks for the list over Bluetooth, and then moves the files over Wi-Fi Direct.

```mermaid
flowchart TD
  Capture["Capture on the glasses<br/>listed on svc18"]
  Start["Import starts<br/>AutoImport or a button"]
  Gate["Permissions and Wi-Fi checks<br/>ImportGate"]
  Join["Wi-Fi Direct group and join request"]
  Session["Session over Wi-Fi<br/>airship offers on svc20"]
  Spool["Each file spooled and checked<br/>adler32"]
  Route{"Part of a wanted capture?"}
  Staging["Parts kept in files/staging"]
  Complete{"All parts here?"}
  Assemble["Assemble<br/>decode, frame match, Exif, Motion Photo"]
  Direct["HEIC or MP4 saved as it is"]
  Store["MediaStore insert<br/>Pictures/Visor or Movies/Visor"]
  Originals["files/captures/handle<br/>HEIC and sensor logs"]
  Index["gallery.json and PhoneLibrary"]
  Gallery["Gallery timeline"]
  Capture --> Start --> Gate --> Join --> Session --> Spool --> Route
  Route -->|yes| Staging --> Complete
  Complete -->|no| Staging
  Complete -->|yes| Assemble
  Route -->|"no, HEIC or MP4"| Direct
  Assemble --> Store
  Assemble --> Originals
  Direct --> Store
  Store --> Index --> Gallery
```

The sequence shows the messages in the order the app sends them. It leaves out the retries.

```mermaid
sequenceDiagram
  participant Phone
  participant Glasses
  Phone->>Glasses: svc18 enumerate, over Bluetooth
  Glasses-->>Phone: svc18 capture per item, then list done
  Phone->>Glasses: svc18 asset request for each preview
  Glasses-->>Phone: previews as airship files
  Phone->>Glasses: svc18 move each capture to link 7
  Phone->>Glasses: svc10 join the phone's Wi-Fi Direct group
  Glasses-->>Phone: svc10 join result, 0x1011
  Note over Phone,Glasses: Bluetooth pauses, session opens over Wi-Fi
  Glasses-->>Phone: svc20 offers, chunks and drops for each file
  Note over Phone: Files saved as each one lands
```

Confidence: from code. The order of the messages is what [MediaImport.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/MediaImport.kt) sends. The timing of the glasses' answers is not measured.

## What starts an import

There are three ways in.

1. Automatic. [AutoImport.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/AutoImport.kt) checks every 15 seconds. The choice is kept in the preferences file "import" and has three values:
   - While charging, the default. Imports when the glasses are connected and charging.
   - Always. Imports as soon as they connect. The text warns that it uses more of their battery.
   - Never. Imports only when the person asks.
2. On request. The Import button on the home's waiting page, Import all in the gallery, and the import of a selected item or a viewer item in the gallery all go through [ImportGate.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/ImportGate.kt). The gate asks Android for every permission an import can need: the Wi-Fi Direct ones, the local network on Android 16 and later, and Bluetooth connect and scan. The Wi-Fi check in `Wifi.kt` requires the local network permission from Android 17, so on Android 16 the gate asks for one permission more than the check needs. A permission already granted gives no dialog. A permission refused for good opens Visor's page in the system settings. Wi-Fi off opens the Wi-Fi panel. Otherwise the import starts.
3. Follow-up. After Import all, a capture taken while that import runs is imported as well, once each.

An automatic import needs all of these:

- The link is ready, and the choice allows an import at the current battery state.
- The glasses are not streaming, no import is running and nothing is in flight.
- There is a new photo or video on the glasses.
- Wi-Fi is on, and Wi-Fi Direct is allowed.

A try that brings nothing waits 10 minutes before the next. A try that brings something waits 60 seconds. When an automatic import saves something, a quiet notification says how many came, with the newest photo.

Confidence: from code.

## How the files arrive

[MediaImport.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/MediaImport.kt) does the work. It runs one import at a time. A second request during an import waits in a queue.

1. The phone checks Wi-Fi and the Wi-Fi Direct permission. If either fails, it says why and stops.
2. It creates a Wi-Fi Direct group with a random passphrase for this import. [Wifi.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Wifi.kt) holds the group.
3. Over Bluetooth it asks for each delivered asset again, and then moves each capture onto the Wi-Fi link (link type 7). It then asks the glasses to join the group on svc10. The glasses answer with 0x1011, and the answer says whether they joined and at which address.
4. The glasses join. The phone opens a session to them over Wi-Fi, and Bluetooth pauses for the length of it. The phone waits up to 45 seconds for the session to be ready.
5. The glasses offer each file on airship (svc20). [Airship.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Airship.kt) spools each one to the app's cache folder, and checks it against the adler32 the glasses sent. A file that fails the check is not saved.
6. The session ends when every file asked for is saved, or when the glasses say their queue is empty, or after 12 seconds with nothing new. It stops after 30 minutes at most. Afterwards the phone leaves the group, drops the session and resumes Bluetooth.

A file is then handled in one of three ways:

- A small JPEG under 500 KB is a preview. It is kept in the app's private folder for the list of captures.
- A file that is part of a capture the import asked for goes to staging, described below.
- A HEIC or an MP4 that no capture claims is saved to the gallery as it is. A HEIC goes to Pictures/Visor and an MP4 to Movies/Visor. Other files nothing asked for are skipped.

When Wi-Fi fails, the import falls back to Bluetooth. The app then asks for each capture on link type 1 and waits up to 9 minutes for it. The app's own text says the glasses can take about five minutes to start over Bluetooth. A file the glasses stop at once comes back on their next offer.

A stuck import is replaced. One that has said and received nothing for 90 seconds gives way to the next, unless it is waiting on Bluetooth. The problem shown to the person is one of: Wi-Fi off, Wi-Fi Direct not allowed, Wi-Fi Direct not answering, the glasses did not join, no session over Wi-Fi, or a failure with its message. The text for each is in the app's strings.

Confidence: from code. Each timeout is a constant in [MediaImport.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/MediaImport.kt). The values are from the code and were not measured.

## Assembly

A capture comes in parts: the photo or video, a live photo's clip, the IMU log and the frame log. [Assembly.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Assembly.kt) keeps each part in files/staging, in a folder named for the capture, next to a small file with its type and its time. When every part the import asked for is there, the capture goes on one queue. The queue runs the work in order, so the transfer never waits for it.

Assembly then does the following:

- Video: the MP4 goes into the gallery as it is, in Movies/Visor, with the capture's time.
- Photo: the HEIC is decoded upright. The glasses store the sensor's landscape image with Exif orientation 6, and [Develop.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Develop.kt) turns it by its own Exif block. The JPEG is written at quality 95 with the camera's Exif tags copied over, the capture's time in local time with its offset, orientation normal, and a place when one was noted.
- Live photo: the same as a photo, plus the frame of the clip that best matches the still. The match compares the first eight frames as small gray images, with their brightness evened out. The result is the clip's presentation time, and the JPEG becomes a Motion Photo.
- The originals go to files/captures/handle: the HEIC, the IMU log and the frame log. The viewer and the editor use them.
- The entry goes into files/gallery.json. The staging folder is deleted.

A straggler is a capture with a part still missing. Visor saves it with what it has 90 seconds after the Wi-Fi session ends, and at each start for any folder older than 10 minutes.

Confidence: from code.

## Develop and Darkroom

[Develop.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Develop.kt) holds the pure image work:

- Decoding the still upright, as described above.
- Matching the best frame of a clip, and listing the clip's frame times with MediaExtractor.
- Developing an edit: straightening by its angle, with the picture scaled so no corner is empty, and cropping to the edit's rectangle.
- Writing the JPEG with the Exif tags.
- Building the Motion Photo. The JPEG gets an XMP packet in an APP1 segment, after its other APPn segments. The packet is a Google Motion Photo of format 1.0: it names the MP4 that follows, its length, and the presentation time of the chosen frame in microseconds. The MP4 is appended after the JPEG.

[Darkroom.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Darkroom.kt) is what the editor calls:

- The clip. It copies the clip from the end of the MediaStore file into the cache folder, as cacheDir/darkroom/handle.mp4, and reuses that copy while its size matches.
- The strip. It decodes the clip's frames in batches of six, scaled to 128 pixels high. The strip is kept in memory only.
- Apply. It writes the photo again in place, with the edit's frame, angle and crop, as a JPEG with the same Exif. A Motion Photo stays one. The edit is saved in gallery.json. The HEIC and the clip are kept, so an edit can always be changed or undone.

Confidence: from code. The Motion Photo format is read from the code's XMP text, not checked against a reader.

## Transcoding

Nothing in the import transcodes. The glasses' HEVC goes into the gallery as it is, and the sensor logs are read as they are.

The one transcoder is [Transcoder.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Transcoder.kt). It re-encodes the Live view's HEVC to H.264 with a hardware decoder and encoder, for broadcasts that need H.264. Only the broadcast uses it. See [Live-stream](Live-stream).

Confidence: from code.

## Where files land

| Place | What is there | Shown in |
|---|---|---|
| Pictures/Visor | Photos, live photos as Motion Photo JPEGs, snapshots from the Live view | Gallery |
| Movies/Visor | Videos from the glasses, the Live view's recordings and instant replays | Gallery |
| Download/Visor | Bug reports from the glasses, as zip files | Not in the gallery |
| files/staging | Parts of a capture not yet put together | Not shown |
| files/captures/handle | The HEIC, the IMU log and the frame log of each photo and live photo | Viewer, editor, details |
| files/gallery.json | One entry per capture saved: its URI, type, time, clip size, key frame, place and edit | Gallery |
| files/dismissed.json | Captures the person deleted, so their copies on the glasses are not offered again | Gallery |
| files/previews | One small JPEG per capture, for the list | Gallery and widget |
| files/places.json | The phone's position noted when the glasses start a capture | Details |

The gallery reads Pictures/Visor and Movies/Visor from MediaStore and watches them for changes. [PhoneLibrary.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/PhoneLibrary.kt) does that, and it reads the files with no media permission, since Visor wrote them. A deletion takes effect at once and goes to the system trash after a 5 second undo. [GalleryModel.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/GalleryModel.kt) matches each MediaStore file to its capture by the index, or by its time within 3 seconds for files saved before the index existed.

Confidence: from code.

## Gallery index

[GalleryIndex](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/GalleryIndex.kt) holds one record per capture, keyed by its handle, in files/gallery.json. Each record has the MediaStore URI, the type (photo, live photo, video), the capture time and the clip size. It also has the key frame in microseconds, the shutter time on the sensor clock, the place, and the edit. The file is written through a temporary file and then renamed. Records and dismissed handles load at start.

Confidence: from code.

## Places and sensor readings

[PlaceLog.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/PlaceLog.kt) keeps up to 5000 notes in files/places.json. Each note is a time, a latitude, a longitude and an accuracy. A note is made when the glasses' camera state changes to a photo or video starting, while the connection is up. [Places.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/Places.kt) takes the phone's last known position if it is under a minute old and accurate to 100 meters, and otherwise asks for a fix that may take up to 20 seconds.

A capture is given the note nearest its time, if one lies within 15 minutes. The import writes the position into the JPEG's Exif. The gallery shows a place name from the platform geocoder, held in memory only. The notes need fine location, and on Android 10 and later background location too. Without them, no place is noted.

[Sensors.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Sensors.kt) reads the two sensor logs that come with each capture, as the desktop client does. The IMU log has a four-byte header and 38-byte records at about 960 Hz. The frame log has a four-byte header and 18-byte records, one per frame. A file that does not divide into whole records is refused. [SensorReading.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/gallery/SensorReading.kt) turns the readings into the details sheet's values.

Confidence: from code. The record layouts are on [Live-photos-and-capture-formats](Live-photos-and-capture-formats#the-sensor-logs).

## Why Visor keeps no disk caches

Visor does not store derived media to make a screen faster. A screen that needs a derived image decodes it again and shows a loader. The editor's frame strip works this way.

The code keeps these files on disk:

- The originals of each photo and live photo, which the edits depend on.
- A preview JPEG per capture, which the list of captures needs.
- A copy of each live photo's clip in the cache folder, reused while its size matches. The editor reads the clip from there. Android can clear the cache folder at any time, and the editor then copies the clip again.

Confidence: from code.

## Open questions

- The timeouts and the queue sizes are chosen by the code and were not measured on hardware.
- The Motion Photo XMP is written by hand. It was not checked against a reader other than the app's own.
- The matching of a live photo's key frame uses the first eight frames. The hardware notes from 2026-10-11 say the still matched the second frame on the two photos tried. More photos have not been checked. See [Live-photos-and-capture-formats](Live-photos-and-capture-formats).
- The Wi-Fi Direct group name can change when Android makes its own group. The code allows it, and the behavior is not measured. See [Wi-Fi-Direct](Wi-Fi-Direct).
- The Bluetooth fallback relies on the glasses offering a stopped file again after about five minutes. That comes from a code comment and is not checked. See [Airship-file-transfer](Airship-file-transfer).
- Places are noted only when the glasses start a capture while connected. A capture taken while the link is down has no place. That is how the code reads. It has not been seen in use.
