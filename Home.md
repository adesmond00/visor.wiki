Visor is an Android app that replaces the Meta AI app for Ray-Ban Meta Gen 2 glasses. This wiki documents the protocol the phone and the glasses speak, what is known about the glasses themselves, and how the app is built. It says how sure each statement is.

## The system at a glance

The diagram shows every party Visor talks to. Everything between the phone and the glasses runs on the glasses' own protocol, with no Meta server in the path. Meta is contacted for setup and for two lookups.

```mermaid
flowchart LR
    G["Ray-Ban Meta Gen 2"]
    P["Phone running Visor"]
    M["Meta servers"]
    L["The user's model<br/>Claude or OpenAI-compatible"]
    R["RTMP server<br/>optional"]
    P <-->|"Bluetooth LE L2CAP or Classic RFCOMM<br/>control, settings, assistant, small files"| G
    P <-->|"Wi-Fi Direct, phone owns the group<br/>media import, Live view"| G
    P -->|"login and ownership at setup<br/>frame style, language packs"| M
    P -->|"questions, recent turns, photos"| L
    P -->|"Live view broadcast"| R
```

The protocol stack, from the radio up, is on [Protocol-overview](Protocol-overview). The app's modules and main classes are on [App-architecture](App-architecture).

## How to read this wiki

Every claim carries its evidence, with one of four words:

| Word | Meaning |
|---|---|
| verified | Observed on real glasses. The date is given when the source has one. Visor doing it every day counts. |
| from code | Read from Visor's code, from the desktop client lensbreak, or from the Meta AI app or the firmware. Not observed on the wire. |
| inferred | Reasoning from behavior or captures, not checked. |
| unknown | Nobody knows yet. The page says what is known around it. |

An absence is never a finding. When a page says something was not seen, it says where nobody looked as well. Every page ends with its open questions, and [Open-questions](Open-questions) collects them all.

The sources are:

- The Visor code in this repository. Links go to the file. Where the code and an older note disagree, the newer one wins, and the page says so.
- lensbreak, the desktop Python client that came before Visor. Its code and protocol notes are not public. Pages name it as "the desktop client".
- Dated hardware notes from the development of both clients, on one test pair of Gen 2 glasses and one test phone.
- Names and tables read from the Meta AI app and from the glasses' firmware.

Serial numbers, Bluetooth addresses and device uuids appear only as placeholders: `<serial>`, `AA:BB:CC:DD:EE:FF` and `<device-uuid>`. The terms are defined on [Glossary](Glossary).

## What was tested

| Item | Value |
|---|---|
| Glasses | Ray-Ban Meta Gen 2, product id 266, device `greathammerhead` |
| Firmware | `72387580077200100`, and `70523680060800100` before 2026-10-04 |
| Phone | Android 10 or later. Hardware notes come from one test phone |
| Working since | 2026-10-05, on the test pair |

Other Meta glasses are not tested. Some protocol detail may hold for them, and the pages do not claim it.

## Pages

The glasses:

- [Glasses-hardware](Glasses-hardware): camera output, sensors, storage, battery, case, controls and self-checks, as the glasses report them.
- [Firmware](Firmware): the build fingerprint, the versions seen and how an update offer is queried.
- [Radios-and-links](Radios-and-links): advertising, bonding, LE L2CAP, RFCOMM, Wi-Fi Direct and the one-session rule.
- [Service-catalogue](Service-catalogue): all 324 service ids the firmware names, and what Visor does with each.

The protocol core:

- [Protocol-overview](Protocol-overview): the layers and one session from connect to the first answer.
- [Transport-and-framing](Transport-and-framing): how a byte stream becomes messages, and the COMMAND frame gap.
- [Link-setup-and-AirShield](Link-setup-and-AirShield): the handshake on svc5, the keys and the EndLinkSetup UUID rule.
- [AirShield-frames-and-ciphers](AirShield-frames-and-ciphers): frame bytes, padding, AES-256-CBC with HMAC-SHA-256.
- [DataX-channels](DataX-channels): headers, tags, fragments, channel ids and error codes.

Identity:

- [Identity-and-trust](Identity-and-trust): the owner key and the svc36 trust exchange on every connect.
- [Meta-login-and-ownership](Meta-login-and-ownership): the Meta login and the change of owner at setup.
- [Device-state-and-build-info](Device-state-and-build-info): svc28 device state, svc100 build info and the svc2000 capture signals.

Media:

- [Capture-list](Capture-list): svc18, the list of captures and the re-requests.
- [Airship-file-transfer](Airship-file-transfer): svc20, the file transfer in both directions.
- [Live-photos-and-capture-formats](Live-photos-and-capture-formats): capture kinds, file formats, sensor logs and Motion Photos.
- [Wi-Fi-Direct](Wi-Fi-Direct): moving the session onto a Wi-Fi Direct group, and the 80 MHz firmware hang.
- [Live-stream](Live-stream): the camera stream on svc51350, recording, replay and RTMP.

Settings:

- [Settings-and-RLDrive](Settings-and-RLDrive): svc31 writes, RLDrive reads and the sync rounds.
- [Settings-catalogue](Settings-catalogue): the 370 settings and how the app shows them.
- [MobileConfig](MobileConfig): Meta's feature flags on the glasses, and the switches Visor sets.
- [Notifications-and-contacts](Notifications-and-contacts): svc46 notifications and the contact sync.

The assistant:

- [Assistant-protocol](Assistant-protocol): svc15, the phone as the assistant server, one "Hey Meta" turn.
- [Assistant-events](Assistant-events): the NetEvent ids and the svc15 message types.
- [Assistant-voice-and-languages](Assistant-voice-and-languages): the glasses' own voice and language packs.
- [Assistant-follow-ups-and-photos](Assistant-follow-ups-and-photos): follow-ups, photos for visual questions and Live AI.

The app:

- [App-architecture](App-architecture): modules, main classes, threads and what stays on the phone.
- [Connection-lifecycle](Connection-lifecycle): from app start to a ready session, the reconnect ladder and the link states.
- [Setup-flow](Setup-flow): the onboarding pages, permissions, pairing and the first connection.
- [App-screens](App-screens): every screen and surface, and the data behind each.
- [Media-import-pipeline](Media-import-pipeline): from a capture on the glasses to a file in the gallery.
- [Assistant-in-the-app](Assistant-in-the-app): providers, what each question sends, the diary and the Meta AI screen.
- [Debugging](Debugging): the wire log, the event log, the debug broadcast API and failure signatures.
- [Building-and-releasing](Building-and-releasing): toolchain, build types and the release workflow.

## Out of scope

This wiki covers interoperability: what the phone has to send and understand to work as the glasses' companion. It does not cover security research, the installation of companion apps on the glasses, or how the protocol was first read. Security reports follow [SECURITY.md](https://github.com/macedonga/visor/blob/main/SECURITY.md).

## Open questions

- The biggest gaps across the wiki are listed at the top of [Open-questions](Open-questions).
