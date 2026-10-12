The Live view is the glasses' camera, streamed to the phone over Wi-Fi Direct. Visor asks for the stream on service 28 and service 51350 and decodes the HEVC video on the phone. It can record the stream, keep an instant replay, take snapshots and send it on to an RTMP server.

## Start order

The phone starts the glasses-side app on service 28, then configures the stream on service 51350. Everything runs over the Wi-Fi session once it is up. The Live view's requests are sent in this order by [LiveStream.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/LiveStream.kt).

1. Subscribe to device status over Wi-Fi, as the Meta app does before it starts an app.
2. Send svc28 type 2000 StartApp with field 1 set to the app id. The Live view sends 3 (Livestream). Live AI sends 28 (Live AI).
3. Wait up to 7 s for svc28 type 2001 with field 1 set to an error code. Visor goes on after the wait either way.
4. Send svc51350 type 27 SessionSettings.
5. Send svc51350 type 5 ConfigureVideoStreamRequest and wait up to 5 s for type 6.
6. Send svc51350 type 3 ConfigureAudioStreamRequest and wait up to 5 s for type 4.
7. Send svc51350 type 7 ControlStreamRequest with action 1 (START) and wait for type 8.

Each request that expects an answer carries a nonce. The answer echoes it. Visor tracks the nonces it sends.

| Message | Fields Visor sends | Answer |
|---|---|---|
| svc28 type 2000 StartApp | 1 app id | svc28 type 2001, 1 error code |
| svc51350 type 27 SessionSettings | 1 doff timer 30 s, 2 inactivity timer 600 s, 3 application type, 4 overrides | none |
| svc51350 type 5 ConfigureVideoStreamRequest | 1 nonce, 2 VideoConfig, 3 enabled | type 6, nonce and error |
| svc51350 type 3 ConfigureAudioStreamRequest | 1 nonce, 2 AudioConfig, 3 enabled | type 4, nonce and error |
| svc51350 type 7 ControlStreamRequest | 1 nonce, 2 action (1 START, 2 STOP) | type 8, nonce and error |

The SessionSettings application type is set to 3 for the Live view, which Visor labels "Demo".

Error codes in answers: 0 success, 1 internal error, 2 invalid parameter, 3 unsupported parameter, 4 glasses not worn, 5 busy. Service 28 start answers: 1 started, 12 already running, 5 unsupported app, 6 not enough battery, 7 thermal throttling, 9 start failed, 13 not enough priority, 15 denied by peak power.

Confidence: from code. The start sequence works on hardware: the Live view ran on the test pair on 2026-10-10.

```mermaid
sequenceDiagram
    participant Phone
    participant Glasses
    Note over Phone,Glasses: Wi-Fi session up, Bluetooth paused
    Phone->>Glasses: svc28 type 2000 StartApp
    Glasses-->>Phone: svc28 type 2001 error code
    Phone->>Glasses: svc51350 type 27 SessionSettings
    Phone->>Glasses: svc51350 type 5 ConfigureVideoStream
    Glasses-->>Phone: type 6 answer
    Phone->>Glasses: svc51350 type 3 ConfigureAudioStream
    Glasses-->>Phone: type 4 answer
    Phone->>Glasses: svc51350 type 7 ControlStream START
    Glasses-->>Phone: type 8 answer
    Glasses-->>Phone: type 1 parameter sets
    loop each frame
        Glasses-->>Phone: type 10 chunks, type 12 closes frame
        Glasses-->>Phone: type 9 audio chunks, type 11 closes packet
    end
    Glasses-->>Phone: type 21 health events
    Phone->>Glasses: svc51350 type 7 ControlStream STOP
    Glasses-->>Phone: type 8 answer
    Note over Phone: recording closed, Wi-Fi left, Bluetooth resumed
```

The diagram shows one frame loop. The glasses send frames continuously until the phone sends STOP or the glasses stop the stream on their own.

## Stream messages

Service 51350 is media streaming control. Message types follow the firmware's enum, and fields follow the Meta app's classes. See [Service-catalogue](Service-catalogue).

| Type | Name | From | Meaning |
|---|---|---|---|
| 1 | CodecConfigurationUpdateRequest | glasses | Parameter sets. Field 2 says which: 1 audio, 2 video. Field 3 holds the bytes. |
| 2, 4, 6, 8 | Configure and control answers | glasses | Nonce and error |
| 3 | ConfigureAudioStreamRequest | phone | Audio on or off, and its format |
| 5 | ConfigureVideoStreamRequest | phone | Video format and bitrate |
| 7 | ControlStreamRequest | phone | START (1) or STOP (2) |
| 9 | AUDIO_CAST_BUFFER | glasses | Audio chunk |
| 10 | VIDEO_CAST_BUFFER | glasses | Video chunk |
| 11 | AUDIO_CAST_BUFFER_END | glasses | Last audio chunk, carries data |
| 12 | VIDEO_CAST_BUFFER_END | glasses | Last video chunk, carries data |
| 13 | ControlStreamStopped | glasses | Field 2 holds the reason |
| 21 | SystemHealthEvent | glasses | Status, type and level |
| 22 | SupportedConfigurationUpdateRequest | glasses | Field 2 holds the highest quality the glasses offer now |
| 23 | UserEventNotification | phone | Field 2 set to 4 asks for a photo while streaming |
| 27 | SessionSettings | phone | See [Start order](#start-order) |
| 34, 35 | PHOTO_CAST_BUFFER, _END | glasses | HEIC chunks of a photo |
| 36 | METADATA_CAST_BUFFER | glasses | Carries only OCR, read from the Meta app's notes. Visor logs it. |

Visor logs any other type with its size and the first 24 bytes.

Confidence: from code. Audio and video configure answers are verified on hardware. The 2026-10-11 notes mark the 48 kHz audio and the 1080p stream as seen on hardware. The photo path and the health events are from code and the Meta app's classes, not marked as seen on hardware.

## Frame format

Video comes as chunks of type 10. The last chunk of a frame is type 12, and it carries data too. Visor joins the chunks of one frame, then reads:

| Bytes | Content |
|---|---|
| 0 to 7 | Presentation time in microseconds, unsigned, little-endian, on the glasses' clock |
| 8 onward | One access unit of Annex-B HEVC: start codes, then NAL units |

A frame is a keyframe when it has a NAL unit of type 16 to 21. Parameter sets (VPS 32, SPS 33, PPS 34) come on type 1 with field 2 set to 2. Visor reads the SPS for the picture size, and the parameter sets are the decoder's configuration.

Audio is the same shape. Chunks of type 9 are closed by type 11. The first 8 bytes are the time, and the rest is one raw AAC-LC access unit. The AudioSpecificConfig comes on type 1 with field 2 set to 1.

A photo comes as chunks of type 34 closed by type 35. The glasses send the HEIC bare, so "ftyp" sits at byte 4. Visor also accepts a version with the 8-byte time in front.

Confidence: from code, read against the Meta app's classes. The frame layout is verified on hardware by the decoded stream.

## Video codec and decoding

The video is HEVC (video/hevc), decoded on the phone by a hardware decoder that draws onto a surface. The decoder is set for the size asked for, with room up to 1920 on either side. A decoder fed a stream larger than its size draws garbage on many phones, so the room is deliberate.

- The decoder starts on the first keyframe. Frames before it are dropped.
- Frames are shown as soon as the decoder has them, not at their presentation time. The glasses' clock can run up to a second ahead of the surface.
- On Android 11 and later the decoder runs in low-latency mode.
- A frame that was decoded only to keep the reference chain whole is not shown.
- A frame over 4 MiB is refused.
- A decoder error makes the decoder rebuild on the next keyframe.

[LiveDecoder.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/LiveDecoder.kt) holds the decoder. The app's [LiveVideo.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/media/LiveVideo.kt) feeds it.

Each frame also has an arrival time, a delay and a gap. The delay is how much later than the first frame the latest one arrived, by the glasses' clock. A flat delay means no queue. A rising delay means one is filling up. Every second Visor logs frames, fps, bitrate, delay and gap under the tag VisorLive.

## Audio

The glasses' microphones feed recordings whether or not listen is on. The Live view asks for AAC-LC at 48 kHz, stereo, 96 kbit/s, with profile 0 (AAC-LC). The request is ConfigureAudioStreamRequest with mime "audio/mp4a-latm" and enabled set to 1.

The audio plays through the phone's speaker only when "listen" is on. The player is a low-latency AudioTrack fed by an AAC decoder of its own. Live AI sends the request with enabled set to 0, because its audio goes over svc15 instead. See [Assistant-in-the-app](Assistant-in-the-app).

Confidence: verified on hardware for 48 kHz stereo at 96 kbit/s (2026-10-11).

## Quality

The video request carries a VideoConfig: 1 mime "video/hevc", 2 width, 3 height, 4 bitrate, 5 frame rate, 6 I-frame interval in seconds, 7 eisMode 1, 8 capture frame rate. The Live view asks for a keyframe every second. Live AI asks for every frame to be a keyframe.

The automatic ladder is in [LiveQuality.kt](https://github.com/macedonga/visor/blob/main/core/media/src/main/kotlin/com/macedonga/visor/core/media/LiveQuality.kt). The Live view starts at the top rung.

| Rung | Size | Bitrate | Frame rate |
|---|---|---|---|
| 1 | 1080x1920 | 4.0 Mbit/s | 30 |
| 2 | 1080x1920 | 3.5 Mbit/s | 24 |
| 3 | 720x1280 | 2.5 Mbit/s | 30 |
| 4 | 504x896 | 1.5 Mbit/s | 30 |
| 5 | 432x768 | 1.0 Mbit/s | 24 |
| 6 | 360x640 | 0.6 Mbit/s | 24 |

Each second the pilot reads the stream and picks a rung:

- Struggling means one of three things. The fps is under 60 percent of the rung's frame rate, the delay has grown by more than 700 ms over its lowest value, or a gap between frames passed 900 ms.
- Two struggling seconds in a row step the stream down one rung. A rung that failed within 20 s of stepping up is blocked for 180 s.
- Forty seconds of calm step it back up one rung, or one bitrate share.
- A change waits at least 4 s after the last one.
- Heat sets a lowest rung: MODERATE rung 3, SEVERE rung 5, CRITICAL or SHUTDOWN rung 6. The glasses' own offer does too: LOW sets rung 5, MEDIUM rung 4.
- While recording or broadcasting, the size is held and only the bitrate moves, at shares of 100, 70, 50 and 35 percent.

When the glasses refuse a configure, the pilot steps down a rung and tries again. Each refusal blocks that rung for 180 s. This applies only in automatic mode.

Manual mode uses the size, bitrate and frame rate set under Advanced settings, with no steps.

Live AI sends 432x576 at 2 fps and 250 kbit/s, with every frame a keyframe. It has no pilot.

Confidence: from code. The 1080p rung is verified on hardware (2026-10-11). See [Open questions](#open-questions) for the conflict on frame rates.

## Health and heat

SystemHealthEvent (type 21) has three fields. Field 1 is the status: 1 Critical, 2 PreCritical, 3 Warning, 4 Normal, 5 Ideal. Field 2 is the type: 1 connectivity, 2 battery, 3 thermal, 4 peak power. Field 3 is the level, a signed 64-bit value. Visor keeps the battery level and the thermal status for the screen. The quality pilot reads the thermal status.

These events arrive on their own over Wi-Fi. The Bluetooth device status is the other source of heat and battery.

Confidence: verified on hardware for arrival over Wi-Fi (2026-10-11). The field meanings are from the Meta app's classes.

## Recording, replay, snapshots

The phone writes the stream in four places. The replay ring feeds the rest.

```mermaid
flowchart LR
    A["Glasses video<br/>type 10 and 12"] --> B["Times rebased<br/>one clock"]
    G["Glasses audio<br/>type 9 and 11"] --> C
    B --> C["Replay ring<br/>30 to 180 s in memory"]
    B --> D["Decoder<br/>shown on screen"]
    B --> E["MP4 file<br/>while recording"]
    B --> F["RTMP queue<br/>while broadcasting"]
    G --> E
    G --> F
    G --> H["AAC player<br/>when listen is on"]
```

The diagram shows where each frame goes. Each output reads the same rebased timestamps.

- **Replay ring.** Frames are kept in memory for the replay window, 120 s by default, set in the Live settings as 30, 60, 120 or 180 s. The ring starts on a keyframe and drops older frames to keep that. A change of picture size clears it, and so does each new stream. At the top rung 120 s holds about 60 MB of video, computed from the bitrate and not measured.
- **Recording.** An MP4 is written in Movies/Visor from the next keyframe. The HEVC is copied as it is. Audio goes into a second AAC track once its format is known. The file stays pending, hidden from the gallery, until the recording stops. A recording with no frames is deleted.
- **Raw file.** Every stream is also written as raw Annex-B to a file in the app's spool folder, which holds the last stream only. The code comment says it plays with ffplay in HEVC mode.
- **Instant replay.** One tap writes the ring out as its own MP4 named with the time it started, with audio interleaved by time.
- **Snapshot.** The current picture is decoded from the last keyframe on a decoder of its own, with up to 4 s allowed. It is saved as a JPEG at quality 95 in Pictures/Visor. The same picture at quality 88 goes to the assistant, through `frameNow`.
- **Photo from the glasses.** Visor sends svc51350 type 23 with field 2 set to 4 (REQUEST_PHOTO_CAPTURE). It waits up to 8 s for the photo on type 34 and 35. The result is saved as a HEIC in Pictures/Visor.

Confidence: from code. Recording and replay are verified on the phone by the app's own use. The photo path is from code and the Meta app's classes, and no hardware note marks it as seen.

## Broadcast over RTMP

The broadcast sends the stream to an RTMP server, such as a streaming service's ingest or a server of the user's own. The address starts with rtmp:// or rtmps://, with a key. The code connects over TCP (port 1935) or TLS (port 443 for rtmps).

1. Handshake: the simple RTMP handshake.
2. Connect with the application taken from the address path, the FourCC list "hvc1" and the tcUrl.
3. Release the stream, send FCPublish, then createStream.
4. Publish with the key and the type "live". Wait up to 10 s for NetStream.Publish.Start.
5. Send the metadata: width, height, frame rate, codec, and audio if any.
6. Send the decoder header and the media.

The codec is either HEVC or H.264:

- HEVC goes out as enhanced RTMP with the FourCC hvc1. It is the glasses' stream as it is.
- H.264 is encoded on the phone at 1.5 times the rung's bitrate, capped at 6 Mbit/s.

Audio is AAC, sent after its header. Frames wait in a queue that has no limit. Once more than 4 MB waits, Visor drops video up to the next keyframe. At 4 Mbit/s that is about 8 s of video.

A dropped connection is retried up to five times, after 2, 4, 8, 16 and 32 s. Each retry starts from a keyframe. After the sixth failure the broadcast state is FAILED, and the glasses' stream keeps running on the phone.

Confidence: from code. The sources have no hardware note on RTMP.

## Stop and failure

Stopping is a user action, a watchdog action or a glasses action. The first two are Visor's. The glasses' own stop is reported to the user.

### Stop

1. Clear the wanted flag and stop the watchdog. The screen goes back to idle.
2. End the recording, which is kept in the gallery. End the broadcast.
3. Send ControlStreamRequest with action 2 (STOP), if a link is up, and wait up to 5 s for type 8.
4. Close the raw file. Send LeaveAccessPoint over Wi-Fi, unless the link dropped, wait 300 ms, and stop the TCP session.
5. Remove the group, then resume the Bluetooth session.

### Watchdog

A watch loop runs once a second while the stream is wanted:

- It marks the stream RUNNING when a frame arrived in the last 2 s.
- It restarts the stream when the Wi-Fi link dropped, or when no video came for 4 s after video had started. It also restarts when a restart brought no video within 12 s, or did not start the stream at all.
- A restart tears down Wi-Fi, waits up to 30 s for Bluetooth to come back, then runs the whole start order again. That includes a fresh join.
- Five restarts are allowed. A sixth stall stops the stream and shows GAVE_UP.
- A stream that never produced a frame is left alone. The code comment says so.

The keepalive runs over Wi-Fi every 2 s. It sends svc100 with an empty body, and the glasses answer with their device info. When the glasses had answered and then stop for more than 8 s, Visor marks the link as dropped. If svc100 never answers, Visor logs it and carries on.

### The glasses stop the stream

The glasses send ControlStreamStopped (type 13) with a reason in field 2. The reasons Visor names are: 4 battery low, 5 thermal threshold, 8 doff, 9 temples closed, plus the rest of the firmware's list. The app shows a warning for heat, battery and folded temples.

The watchdog does not read the reason. A stop with no video for 4 s starts a restart. The sources do not record a test of this.

Confidence: from code. The reason names are from the firmware's enum.

### Phases and problems

The screen reads the phase. These are the phases in order of use:

| Phase | Meaning |
|---|---|
| IDLE | Nothing running |
| WIFI | Bringing up the group and the Wi-Fi session |
| GLASSES | Glasses joined, session not yet READY |
| CAMERA | Start order running |
| RUNNING | A frame arrived in the last 2 s |
| RESTARTING | The watchdog is starting again |
| FAILED | Stopped with a problem |

| Problem | Meaning |
|---|---|
| NOT_CONNECTED | No Bluetooth session READY when starting |
| IN_CASE | The glasses are charging in the case, which keeps the camera off |
| WIFI_OFF | Phone Wi-Fi is off |
| WIFI_DIRECT_DENIED | Wi-Fi Direct permissions not granted |
| NO_KEY | No owner key for these glasses on this phone |
| JOIN_FAILED | The group did not come up or the glasses did not join |
| SESSION_FAILED | The glasses joined but no session was READY in 45 s |
| NO_VIDEO | Defined and given a message in the app, but not raised by the stream code |
| GAVE_UP | Five restarts did not bring video back |

Confidence: from code.

## Why Live runs only over Wi-Fi

The Live view always runs over Wi-Fi Direct. `LiveStream.start` sets the Wi-Fi flag. There are two reasons:

1. Bandwidth. The top rung is 4 Mbit/s. The Bluetooth link is inferred to carry about 1 Mbit/s. See [Throughput](Wi-Fi-Direct#throughput).
2. One session. The glasses hold one session across their links. Live takes the Wi-Fi session, and the Bluetooth session pauses for the whole stream. See [One session at a time](Wi-Fi-Direct#one-session-at-a-time).

Live AI is the exception. It runs the glasses' MMAI_LIVE app over the Bluetooth session at 432x576, 2 fps and 250 kbit/s, and no audio from the glasses. Its speech runs on svc15.

The firmware also limits the Wi-Fi side. On 5 GHz at 80 MHz the stream stalls after 6 to 15 s. The Live view pins the group to 2.4 GHz for that reason. See [The 80 MHz firmware hang](Wi-Fi-Direct#the-80-mhz-firmware-hang).

## Open questions

- Which frame rate holds at 1080p. The 2026-10-11 hardware note reports 30 fps on the 2.4 GHz group, and a comment in LiveQuality.kt names the 24 fps rung. The code tries 30 first.
- How long 1080p at 30 fps holds on a long stream. Only short runs are noted.
- The replay ring at the 180 s setting. That is about 90 MB at 4 Mbit/s, computed, not measured.
- Whether the watchdog should stop on a glasses stop with a reason such as doff, temples closed or heat. The code restarts. Not tested.
- Whether the photo path works on hardware. The sources have the Meta app's classes and no hardware note.
- What the session application type (3, "Demo") changes on the glasses. The sources do not say.
- Whether Live AI over Bluetooth works on hardware. The code has the path. No hardware note in the sources.
- Health events are from code and the Meta app's classes. The sources do not say how often the glasses send them.
- Whether Bluetooth really carries about 1 Mbit/s for video. The source of that figure is not recorded.
