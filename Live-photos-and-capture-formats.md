A capture is one shutter press or one recording, as the glasses list it. This page covers the capture kinds, the assets and their containers and codecs, the sensor logs, and how a live photo becomes a Motion Photo.

## Capture kinds

The capture kind is a number in the list record. Visor reads an absent kind as 0.

| Kind code | Visor type | What it holds | Confidence |
|---|---|---|---|
| absent, read as 0 | LIVE, or PHOTO when it has no clip | Live photos, from early October 2026 on the test pair. Five assets | verified, 2026-10-11 |
| 3073 | PHOTO | Thumbnail, HEIC still, IMU log, frame log | verified, 2026-10-11 and lensbreak |
| 3074 | VIDEO | MP4 video, poster JPEG, IMU log, frame log | verified, lensbreak |
| 3076 | OTHER | One asset of kind 9. Not media. See below | verified, 2026-10-11 |

Visor sorts a capture by its kind first and then by its assets. See [Capture-list](Capture-list#how-visor-classifies-a-capture).

Confidence: the kind codes are from code and from lensbreak's `capture_list.py`. The live photo rows are from the test pair.

## Assets of a live photo

A live photo has five assets. The kind is the low byte of the asset's type code.

| Asset | Kind | Container and codec | Size seen | Notes |
|---|---|---|---|---|
| Thumbnail | 2 | JPEG, 320x240, Exif make Meta, model Hammerhead | about 16 KB | The list preview |
| Still | 2 | HEIF, brand heic or mif1, 48 HEVC tiles | 0.5 to 1 MB | The full-resolution photo |
| Clip | 1 | ISO base media, brand mp42 or isom, HEVC | 3 to 5 MB | 1728x2304, about 1.6 s, about 23 frames, variable frame rate |
| IMU log | 3 | Own binary, magic `SI` | about 85 KB | About 2.3 s of samples at about 960 Hz |
| Frame log | 4 | Own binary, magic `SF` | about 23 records | One record per clip frame |

The clip runs mostly after the shutter. The IMU log starts about 0.6 s before frame 0 of the clip.

Confidence: verified on the test pair, 2026-10-11 notes. The brand names are from code, in `extension` in [MediaImport.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/MediaImport.kt).

## Assets of a photo, a video

A plain photo (kind 3073) holds four assets: the thumbnail, the HEIC still, an IMU log of about 0.9 s, and a frame log of exactly one record. The still's record is 22 bytes, which is one 18-byte record plus the 4-byte header.

A video (kind 3074) holds four assets: the MP4, one poster JPEG, the IMU log and the frame log. The poster is the only still a video capture has, so it is not a photo. The MP4 seen so far is 1728x2304 HEVC at 30 fps with 48 kHz stereo AAC audio. The frame log has one record for each frame, so an 11.6 s clip has 349 records, which is 30 Hz.

Confidence: verified on the test pair and in lensbreak's notes, 2026-09-14 for the video.

## The full still is a grid of tiles

The HEIC still is not one image. It holds 48 HEVC tiles of 512x512, and a `grid` item that says how to lay them out. The grid is 8 columns by 6 rows, cropped to 4032x3024, which is 12.2 MP. The Exif orientation is 6.

Two traps are known:

- The grid's payload is in the `idat` box, under construction method 1. It is not at a file offset. Reading it as a file offset lands on the `ftyp` box and gives a geometry that looks valid and is wrong.
- The file is stored landscape with Exif orientation 6 and no HEIF rotation. Orientation 6 means a turn of 90 degrees clockwise. The framework's ExifInterface reports 1 for this file, so Visor reads the Exif block itself.

Visor hands the HEIC to `ImageDecoder`, which assembles the grid on the phone. [Develop.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Develop.kt) then turns the bitmap for orientation 6, unless the decoder already returned it upright. Ffmpeg does not assemble the grid. `ffmpeg -i` writes one 512x512 tile. lensbreak's `heif.py` builds an `xstack` filter from the file's own layout, and Visor does not use it.

Confidence: verified. Visor decodes these HEICs on the phone (2026-10-11 notes). The ffmpeg result is from lensbreak, observed 2026-09-14.

## Containers and codecs

| Asset | Container | Codec | Dimensions | Read by |
|---|---|---|---|---|
| Thumbnail or poster | JPEG, Exif on the thumbnail | JPEG | 320x240 | Preview list |
| Still | HEIF, brand heic, heix, hevc, mif1, msf1, heim or heis | HEVC tiles | 4032x3024 after the grid | `ImageDecoder` in `decodeStill` |
| Clip or video | ISO base media, brand mp42, isom or similar | HEVC, AAC on videos | 1728x2304 at 30 fps | Copied as MP4 |
| IMU log | Own binary | 38-byte records | Not applicable | [Sensors.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Sensors.kt) |
| Frame log | Own binary | 18-byte records | Not applicable | `Sensors.kt` |

The brand sets the file type. The still and the video are both ISO base media files, so the file check reads the brand. The HEIF brands are listed above, and any other `ftyp` brand is MP4.

[Hevc.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Hevc.kt) holds the Annex-B and hvcC helpers for the live stream. The capture import does not call it.

Confidence: from code. The codecs and sizes are verified on the test pair.

## The sensor logs

Both logs start with a 4-byte header: two ASCII magic bytes and a little-endian `uint16` version. The version is 1 on every file seen. The records follow, all little-endian. A file whose length does not divide into whole records is refused, because the layout is wrong for it.

IMU log, magic `SI`, 38-byte records, about 957 Hz (median step 1,044,333 ns):

| Offset | Type | Field |
|---|---|---|
| 0 | uint16 | Sequence number, from 0 |
| 2 | uint64 | Timestamp in nanoseconds, monotonic, not wall clock |
| 10, 14, 18 | float32 | Accelerometer x, y, z in m/s2 |
| 22, 26, 30 | float32 | Gyroscope x, y, z in rad/s |
| 34 | float32 | IMU die temperature in deg C |

Frame log, magic `SF`, 18-byte records, one per frame:

| Offset | Type | Field |
|---|---|---|
| 0 | uint16 | Frame number from the camera's own counter |
| 2 | uint64 | Timestamp in nanoseconds, the same clock as the IMU log |
| 10 | uint64 | Exposure time in nanoseconds |

The frame number starts at 0 in a video. A still's one record reads 7, because the sensor ran seven frames to settle the exposure before the kept one. The exposure only holds exact fractions such as 1/120, 1/60, 1/40 and 1/30.

The temperature is the IMU's own die, not the air. The firmware's sensor config lists it under the IMU and lists no air temperature sensor. It climbs while recording. lensbreak's notes call it the column to use for gyro bias compensation, and it is not a thermometer.

The field names are inferred from physics. The magnitude of the accelerometer averages 9.817 over a still capture, against standard gravity of 9.80665. The layout is verified by division and by sequence numbers, which step by exactly 1 with no breaks.

Visor reads both logs in [Sensors.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Sensors.kt). lensbreak writes a CSV beside each log.

Confidence: the layout is verified on the test pair and in lensbreak's notes, 2026-09-14. The field names are inferred.

## What 3076 is not

Type 3076 is a capture with one asset of kind 9, between 0.15 and 28 MB. It is not a photo, a video or a live photo. The reasons are checked in order:

- It has no still asset, so it is not a photo or a live photo.
- It has no video asset, so it is not a video, and its kind is not 3074.
- Its one asset has kind 9. Visor reads kinds 1 to 4 only.

Visor classifies it as OTHER. Its wanted list is empty, so the import skips it. What it holds is unknown. lensbreak's type table does not name kind 9 either.

Confidence: the shape is verified on the test pair, 2026-10-11. The content is unknown.

## How Visor makes a Motion Photo

A Motion Photo is a JPEG with an MP4 appended after it. The JPEG carries an XMP packet that names the MP4 and the moment of the still in the clip. A gallery that knows the format plays the clip from the still. The app side of the import is on [Media-import-pipeline](Media-import-pipeline), and the list itself is on [Capture-list](Capture-list). Visor writes the Motion Photo in [Assembly.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Assembly.kt) and [Develop.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/Develop.kt).

```mermaid
flowchart TD
  A["Live photo staged: HEIC, clip, IMU, frame log"] --> B["decodeStill: HEIC to upright bitmap"]
  A --> C["Clip frame times in microseconds"]
  B --> D["matchFrame: first 8 frames as 27x36 grey"]
  C --> D
  D --> E["Best frame and its time"]
  B --> F["JPEG at quality 95 with Exif from the HEIC"]
  E --> G["XMP packet with presentation timestamp"]
  F --> G
  G --> H["Motion Photo: JPEG, XMP, then clip MP4"]
  H --> I["MediaStore Pictures/Visor"]
  A --> J["Still, IMU and frames kept under files/captures"]
```

The flowchart shows the steps in order. The photo is saved only once the HEIC, the clip, the IMU log and the frame log are all staged.

1. Decode the HEIC into an upright bitmap at full size.
2. Find the clip frame that looks most like the still. Both images become 27x36 gray images with zero mean and unit spread. The squared error is compared over the first 8 clip frames, and the best one wins. Its index and time in microseconds are kept.
3. Write the JPEG at quality 95 from the upright bitmap. Copy the camera's Exif from the HEIC: date, time, offset, make, model, exposure, aperture, ISO, focal length, metering and flash.
4. Set the date and time from the capture's own timestamp, in local time with its offset. Set orientation 1, the pixel size and the software name Visor. Write GPS when a saved place is near the time.
5. Insert an XMP APP1 segment after the JFIF and Exif segments. It sets `GCamera:MotionPhoto` to 1, `GCamera:MotionPhotoVersion` to 1, and `GCamera:MotionPhotoPresentationTimestampUs` to the matched time. The container lists the JPEG as the primary item, and the MP4 with its byte length. If no frame matched, the timestamp is -1.
6. Append the clip bytes after the JPEG and insert the file into the gallery as `Visor_yyyyMMdd_HHmmss.jpg`.
7. Keep the original HEIC, the IMU log and the frame log under files/captures for the viewer and the editor.

The shutter time comes from the frame log record that matches the frame. It is kept with the capture and is not written into the JPEG.

Confidence: from code for every step. Saving live photos as Motion Photos is verified on the test phone (2026-10-11 notes). Whether the gallery plays the clip is unknown.

## Open questions

- Whether the phone's gallery and other apps play Visor's Motion Photo is not recorded.
- The frame match only looks at the first 8 clip frames. The two photos checked matched the second frame, at 33 ms. A still taken later in a clip would match a wrong frame.
- Whether the live clip has an audio track is unknown. The 48 kHz AAC track is recorded for videos only.
- The Motion Photo writes the primary item with length 0. Whether galleries accept that is not checked.
- The clip's frame index is assumed to match the frame log's index. This is true for the photos checked, and it is not checked for every capture.
- The accelerometer signs for x and z are not checked. The test needs a deliberate tilt.
- The meaning of the 0x40000 flag bit, which shows up on some assets, is unknown.
- What type 3076 holds is unknown.
- Whether every live photo is stored landscape with orientation 6 is not known. Two photos were checked on the test pair.
