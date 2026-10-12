This page covers the setup, the onboarding that makes the phone the owner of one pair of glasses. It walks the pages in order, lists each permission and why Visor asks for it, and says what happens when a step fails. The Meta side of the flow is on [Meta-login-and-ownership](Meta-login-and-ownership), and the checks on every later connection are on [Connection-lifecycle](Connection-lifecycle).

Confidence: verified, setup has worked on real glasses since 2026-10-05. The pages were rebuilt on 2026-10-12, and the sources do not record a run of the new pages on glasses. Each page below is from code unless the line says otherwise.

## Flowchart

The flowchart shows the whole setup, from the entry point to the verdict on the first connection. The branches show where each failure sends the user.

```mermaid
flowchart TD
    A["Start: first run, Set up glasses or Change owner"]
    B{"Nearby devices allowed"}
    P["Access page: Allow asks Android, or opens app settings"]
    C{"Logged in to Meta"}
    D["Meta login page in the WebView"]
    E{"Login worked"}
    F["Pairing page: glasses heard, one chosen"]
    G{"Bond made"}
    H["Not set up: try again or choose again"]
    I["Change owner: token, link, identity, pair, finish"]
    J{"Every step accepted"}
    K["Save owner key, state unverified"]
    L["Open Visor: connect, trust, canary"]
    M{"Trust and canary answer"}
    N["State verified"]
    O["State evicted or unchanged"]
    A --> B
    B -->|no| P
    P --> B
    B -->|yes| C
    C -->|no| D
    C -->|yes| F
    D --> E
    E -->|no| D
    E -->|yes| F
    F --> G
    G -->|no| H
    G -->|yes| I
    I --> J
    J -->|no| H
    J -->|yes| K
    K --> L
    L --> M
    M -->|both answer| N
    M -->|trust fails| O
    H -->|try again| G
    H -->|choose again| F
```

## Entry points

- First run opens on the welcome page. A first run has no done flag and no files in the identity folder ([VisorNav.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/VisorNav.kt)).
- Set up glasses, from the home screen or the device page, skips the welcome page. It starts at the access page when Nearby devices are not allowed. Otherwise it starts at the login page when the user is not logged in, and at the pairing page when the user is.
- Change owner, on the glasses page, starts at the login page. It skips the access page. The login page shows Continue when the user is already logged in.
- Closing the setup marks the first run as done, whether or not any glasses were set up.

## Pages in order

The pages are welcome, access, login, pairing and linking ([Onboarding.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/setup/Onboarding.kt)). One 3D model of the glasses stays on screen across the pages. Its pose and light change on each page.

### Welcome

The page shows the tagline "Your Ray-Ban Meta, run from this phone." and a button to go on. On a first run the glasses rise into view first.

### Access

The access page asks for each permission in turn. Each row shows the permission, its reason and whether it is granted. The first row not yet granted or asked is the current one, and Allow asks Android for it. Not now marks a row as asked and moves on.

| Need | Android permissions | Reason on the page | Needed to start |
|---|---|---|---|
| Nearby devices | `BLUETOOTH_CONNECT`, `BLUETOOTH_SCAN` (the scan never derives location) | To find the glasses and hold the Bluetooth link | Yes |
| Nearby Wi-Fi | `NEARBY_WIFI_DEVICES`, and `ACCESS_LOCAL_NETWORK` on Android 17 | For imports and the live view over Wi-Fi Direct. Asked together with Nearby devices | No |
| Notifications | `POST_NOTIFICATIONS` | For imports, the live view and the link | No |
| Notification access | No runtime prompt. The row opens the system listener page | To pass the phone's notifications on to the glasses | No |
| Contacts | `READ_CONTACTS` | So the glasses can say who a message is from | No |
| Microphone | `RECORD_AUDIO` | To understand follow-ups and Live AI with the phone's speech recognizer. The phone's microphone listens only while the user holds the mic in Meta AI | No |
| Location, all the time | `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION`, then `ACCESS_BACKGROUND_LOCATION` on its own | To note where the glasses took each photo, also with Visor closed | No |

Continue appears only when every row is granted or asked. Nearby devices must be granted before that, so the setup cannot go on without Bluetooth permissions. The location row counts as asked after its second answer. Visor's manifest lists the same permissions ([AndroidManifest.xml](https://github.com/macedonga/visor/blob/main/app/src/main/AndroidManifest.xml)).

Confidence: from code. The permission list is in [PhoneAccess.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/PhoneAccess.kt).

### Login

The page has one button, Log in with Meta. It opens Meta's login page in the WebView described on [Meta-login-and-ownership](Meta-login-and-ownership#meta-login). The login page shows one of three lines: "Finishing the login", "Logged in to Meta." or "The login did not work: <reason>". When the login works, and the page was opened from here, the setup goes on by itself after 700 milliseconds.

When the user is already logged in, the page shows Continue and a quiet button, Use another account. That button logs out first and then opens the login page again.

The page's footer says passkeys do not work on a login page inside an app. Use a password or an email code.

### Pairing

The page asks the user to put the glasses in pairing mode. It shows three steps, one at a time, with a demo of the glasses that follows the same steps.

1. Fold both arms.
2. Hold the capture button on the right arm for 5 seconds. A countdown shows the seconds left.
3. The light inside the frame blinks blue.

The copy also gives the case as an alternative. Hold the button on the back of the case for 5 seconds, with the glasses in the case ([strings.xml](https://github.com/macedonga/visor/blob/main/app/src/main/res/values/strings.xml)).

Below the steps, the page lists the glasses the phone can hear. The scan looks for Meta's manufacturer id `0x01AB` or Meta's GATT service `0xFD5F` ([NearbyGlasses.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/setup/NearbyGlasses.kt)).

- The list refreshes every 2 seconds. A pair not heard for 12 seconds drops off.
- The manufacturer data says whether the glasses advertise pairing mode. Pairing-mode glasses sort first, then the loudest signal.
- A row says one of four things. "Ready to pair" means pairing mode, and "Paired with this phone" means already bonded. "Set up on this phone" means the identity store holds that address. "Not in pairing mode" is dimmed.
- Glasses already bonded to the phone show up by name, even when they do not advertise. The name must match ray-ban, meta, oakley or stories.
- With Bluetooth off, the page says so and offers Turn on, which opens Android's Bluetooth request.
- While the list is empty, the page says "Looking for glasses nearby" and adds a hint. Charge the glasses for a few minutes, keep them close, and hold the button again.

A tap on any row, including a dimmed one, starts the linking page for that pair.

### Linking

The linking page runs the bond, then the change of owner. A progress line shows the current step. When the setup is done, it says "Ready." and "This phone now owns <name>." If the phone made a new owner key, the page adds a line. Any other phone or app that held the glasses has lost them. The Open Visor button leaves the setup.

Bonding comes first, and it is skipped when the phone is already bonded to the address ([NearbyGlasses.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/setup/NearbyGlasses.kt)).

1. Visor starts a bond on the address it heard. It polls every 400 milliseconds for up to 90 seconds.
2. The bond ends when the phone reports bonded, or when a new bonded device appears. The glasses may keep the bond under an identity address that differs from the advertised one. Visor takes the new address from the bonded list.
3. If the bond starts and then returns to none, the pairing counts as refused. If 90 seconds pass with no bond, it counts as no answer.
4. The bond runs over LE. The glasses derive the classic key from it, so RFCOMM and L2CAP work afterwards, according to the code comment.

Confidence: from code. Setup has run on glasses since 2026-10-05, but the sources do not say which bond path that run took.

### Change owner on the phone

After the bond, `Provisioner` runs the change of owner ([Provisioner.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/setup/Provisioner.kt)). The progress bar counts nine steps. Their names are the `ProvisionStep` values in [Provision.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/provision/Provision.kt).

1. Stop the current connection. Media import stops first, with a 10 second limit. The glasses service then stops, and the connection must let go of the glasses within 10 seconds. If it does not, setup fails with "the current connection did not let go of the glasses".
2. Hold an LE connection to the address with `LeKeeper`.
3. Reuse the owner key from the identity store, or make a new one. The event log says which.
4. TOKEN: exchange the FRLA for the ARAe. See [Meta-login-and-ownership](Meta-login-and-ownership#token-kinds).
5. CONNECT: open the link. LE comes first, and RFCOMM is the fallback.
6. SECURE_LINK: run the link handshake. The read limit is 10 seconds.
7. IDENTITY and SKIP_CHALLENGE: ask who the glasses are, then send the skip-challenge message. Its ack carries the 16-byte nonce that Meta's pair request needs. The sources do not say what the skipped challenge would be.
8. PAIR_REQUEST, START_CHANGE_OWNER, PAIR and FINISH_CHANGE_OWNER: the receipts, as described on [Meta-login-and-ownership](Meta-login-and-ownership#ownership-receipt-and-change-owner).
9. Save the bundle with provenance `change-owner` and state `unverified`. Visor saves nothing before the last step succeeds.

### Open Visor and the first connection

Open Visor leaves the setup and sets the done flag. It then returns to home and starts the glasses service with the new bundle ([VisorNav.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/VisorNav.kt)). The first connection then checks the key.

1. The link opens over LE, with the secure link as on every connection.
2. The trust exchange on svc36 runs before the link is finished. Visor sends `ENABLE_TRUST`, type 4096 (0x1000). Field 1 is the SHA-256 of the phone's public key, field 2 is the signature over the channel binding, and field 3 is 2. The glasses push `ENABLE_TRUST_EC`, type 4097 (0x1001), which Visor acknowledges. Both directions must complete within 5 seconds ([Trust.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Trust.kt)).
3. The canary asks svc100 for the peer build info. Visor waits up to 20 seconds for the answer.
4. When the canary answers, or the 20 seconds pass, `judge` decides once. Trust complete and the canary answered gives state `verified`, and Visor saves it ([GlassesConnection.kt](https://github.com/macedonga/visor/blob/main/core/connection/src/main/kotlin/com/macedonga/visor/core/connection/GlassesConnection.kt)).
5. Trust failed while the canary answered gives state `evicted`. The glasses do not know the key. A silent canary leaves the state as it was.

Confidence: from code. The desktop client lensbreak agrees on the message and the 5 second limit. Trust result `0x1000` is success and `0x1043` is INVALID_APP_IDENTITY.

## Failures

The table lists each failure, what the user sees and what the phone and the glasses keep. Visor saves a bundle only at the end of a successful change of owner, so every failure before that leaves no key on the phone.

| Where | What fails | What the screen says | What is left behind | Next step |
|---|---|---|---|---|
| Access | Nearby devices refused for good | Visor's app settings page opens | Nothing saved | Grant it in settings and come back |
| Access | Another permission refused | The row stays unticked and the walk goes on | Nothing saved | Tap the row again |
| Login | Meta refuses the login, or the redirect fails | "The login did not work: <reason>" | No FRLA saved | Log in again on the same page |
| Login | The `state` does not match | "The login did not work: state mismatch ..." | No FRLA saved | Log in again |
| Pairing | Bluetooth off | "Bluetooth is off." with Turn on | Nothing | Turn Bluetooth on. The list resumes |
| Pairing | No glasses heard | "Looking for glasses nearby" and the hint | Nothing | Hold the button again and keep them close |
| Linking, bond | Pairing refused | "The pairing was refused. Put them in pairing mode again." | No bundle | Try again, or choose again |
| Linking, bond | No answer for 90 seconds | "The glasses did not answer the pairing." | No bundle | Try again |
| Linking, release | Current connection still holds the glasses after 10 seconds | Reason text naming the connection | No bundle | Try again |
| Linking, TOKEN | No saved login, or Meta refuses the FRLA | The reason text. A refused FRLA says "log in again" | Glasses untouched | Go back to the login page, then try again |
| Linking, TOKEN | The build has no Meta app token | "This build has no Meta app token ..." | Glasses untouched | Build with the settings the README describes |
| Linking, SECURE_LINK | Glasses stop answering in the link handshake | "the glasses stopped answering during link setup" | Glasses untouched | Try again |
| Linking, IDENTITY to FINISH | No reply within 20 seconds | "timed out awaiting <type>" | Unknown, see open questions | Try again |
| Linking, Meta calls | HTTP error or an `error` field from Meta | "pair_request: ..." or "pair: ..." | Unknown, see open questions | Try again |
| Linking, glasses | Error status on the channel | "the glasses answered status 0x... while awaiting ..." | Unknown, see open questions | Try again |
| Linking, save | The store cannot write after the glasses accept | Reason text | The glasses hold the phone's key, Visor holds none | Not described in the sources |
| Connection | Trust fails and the canary answers | Diagnosis `evicted` | State `evicted` | Set up again |
| Connection | Trust fails and the canary is silent | Diagnosis link down | State unchanged | Reconnect |

A retry makes a new owner key when no key was saved. The retry also runs the bond again, and a bond that already exists returns at once.

Confidence: from code. The error strings are in [Provision.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/provision/Provision.kt) and [ProvisionSession.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/provision/ProvisionSession.kt).

## Open questions

- The failure screen says nothing on the glasses changes before the last step. The start message, which carries the pending receipt, goes out before the last step. What the glasses keep after a failure is unknown.
- The conflict on the hold time: the screens and the README say 5 seconds. A Ray-Ban FAQ figure of 12 seconds, quoted in a 2026-10-12 build note, is not checked. The screens keep 5 seconds until the glasses show otherwise.
- The pairing demo and the blue light on screen were built on 2026-10-12. The sources do not record a run of them on glasses.
- The welcome copy says Visor "has no servers and collects nothing". The README lists what Visor sends, to Meta and to the model provider. The copy claims more than the README. Check the wording.
- Closing the setup marks the first run as done, even with no glasses set up. The next launch then skips the welcome. Confirm that this is intended.
- Choose again goes back one page, to pairing. A refused Meta login says to log in again, and the login page is further back. Check that path on a device.
- Rows marked "Not in pairing mode" can be tapped. The result of a bond to such a pair is not recorded.
- If the store fails to write after FINISH, the glasses hold a key that Visor does not. The sources do not say how the user recovers.
- The identity store's error says the identity has to be imported again. Setup on Android creates the key, so that wording may point at a path Android does not have. Check the wording.
