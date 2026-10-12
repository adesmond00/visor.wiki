This page covers the Meta side of setup. It explains the login, the ownership receipts that make the phone the owner, what the phone keeps and what Meta can see. It lists only the endpoints and messages that Visor calls. The screens around this flow are on [Setup-flow](Setup-flow), and the trust check that runs on every later connection is on [Identity-and-trust](Identity-and-trust).

Confidence: verified, setup has worked on real glasses since 2026-10-05. Each step below is from code unless the line says otherwise.

## Overview

Setup contacts Meta in two places. First, the user logs in to a Meta account, and Visor exchanges that login for a token. Second, Meta's hardware service issues two receipts that name the phone as owner. After setup, the connection path makes no Meta call. The glasses check the phone's key over the link itself.

The sequence below shows one setup, from the Meta login to the glasses accepting the phone as owner.

```mermaid
sequenceDiagram
    participant Phone
    participant Meta
    participant Glasses
    Phone->>Meta: Authorize page in the WebView (accounts.meta.com/oidc/)
    Meta-->>Phone: Redirect with code and state
    Phone->>Meta: Token exchange with the code
    Meta-->>Phone: access_token, kept as the FRLA
    Phone->>Meta: AR login with the AR app token and the FRLA
    Meta-->>Phone: ARAe, kept in memory for the run
    Phone->>Glasses: Link up, LE first, RFCOMM as fallback, then the secure link
    Phone->>Glasses: Identity request (svc36)
    Glasses-->>Phone: Identity response with device certificate and serial
    Phone->>Glasses: Skip challenge
    Glasses-->>Phone: Skip challenge ack with nonce
    Phone->>Meta: pair_request with certificate, serial, nonce and owner public key
    Meta-->>Phone: Pending receipt and signature
    Phone->>Glasses: Start change owner request with the pending receipt
    Glasses-->>Phone: Start change owner response with the device pending receipt
    Phone->>Meta: pair with the device pending receipt
    Meta-->>Phone: Final receipt and signature
    Phone->>Glasses: Finish change owner request with the final receipt
    Glasses-->>Phone: Finish change owner ack
    Note over Phone: Saves the owner key as unverified
```

## Meta login

Visor shows Meta's login page in a WebView that the app owns. The WebView is the only browser surface in setup. The 2026-09-23 decision record explains the choice: a Custom Tab would hide the redirect from the app ([MetaLogin.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/login/MetaLogin.kt)).

1. Visor builds the authorize URL for `accounts.meta.com/oidc/`. It sends a fixed app id, scope `openid`, response type `code`, the redirect URI `https://accounts.meta.com/native/oidc/redirect/metaai` and a `state` of 16 random bytes, base64url without padding ([WebLogin.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/token/WebLogin.kt)).
2. The user signs in with a password or an email code. Passkeys do not work in a WebView.
3. The WebView code looks only at the URL of each navigation. When a URL starts with the redirect URI, Visor stops the page and keeps the URL. The redirect page never loads. Visor does not read the page content, so the typed credentials stay in Meta's page. ([MetaLoginPage.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/login/MetaLoginPage.kt))
4. Visor reads `code` and `state` from the redirect. A `state` that differs from the one it sent fails the login with "state mismatch". A redirect with no `code` fails and lists its parameter names.
5. Visor posts the code to `api.accounts.meta.com/native/oidc/token-exchange/` with the fields `mt_app_id`, `oidc_auth_code` and `redirect_uri`. The response must hold `access_token` and `user_id`. A 500 answer here means the code belongs to another flow, according to the code comment.
6. The `access_token` from step 5 is the FRLA. Visor seals it to `meta_login.sealed` (see [What the phone stores](#what-the-phone-stores)).

Conflicts: the decision record of 2026-09-23 chose a WebView over Custom Tabs and said nothing was built. The code now has that WebView login, so the code wins. The record's known cost, no passkeys, still holds.

### Token kinds

Visor uses four credentials. The table gives their names only.

| Name | Source | Used for | Kept |
|---|---|---|---|
| FRLA | `access_token` of the token exchange | Input to the AR login (field `frl_access_token`) | Sealed on the phone |
| ARAe | `access_token` of the AR login | Field `user_access_token` on the hardware calls, with `user_token_universe` set to `ar` | In memory for one run |
| AR app token | Build setting `VISOR_META_AR_TOKEN` | Field `access_token` on the AR login | Not in the repository |
| HW app token | Build setting `VISOR_META_HW_TOKEN` | Field `access_token` on the hardware calls | Not in the repository |

The AR login is `ar.graph.meta.com/login`. Visor sends the AR app token and the FRLA. It also sends two new random UUIDs as `logging_session_id` and `device_id`, `format` set to `json`, and the flags `generate_session_cookies` and `generate_analytics_claim` set to `1`. The response `access_token` is the ARAe. A response with an `error` field fails with that error's message ([Frla.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/token/Frla.kt)).

Confidence: verified, the exchange was confirmed live on 2026-09-15 according to the file comment.

Visor runs the AR login on each call that needs a Meta token. That covers each setup run, the frame look and the assistant language packs. A saved FRLA that Meta refuses fails with "the saved Meta login no longer works ... log in again". A saved login is not proof of a working login: `hasCachedLogin` only says the file exists.

### Logging out

Logging out, from the glasses page, deletes `meta_login.sealed` and clears all WebView cookies. It leaves the owner key and the stored bundles alone ([MetaLogin.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/login/MetaLogin.kt)).

## Ownership receipt and change owner

Each pair of glasses holds one owner key. Change owner replaces that key with the phone's key. Meta's hardware service issues two receipts for the change. Each receipt is Meta's signature over a JSON body. The glasses take the receipts over the identity service, svc36. Visor uses the hardware host `graph.facebook-hardware.com`, because the general graph host does not resolve ([Provision.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/provision/Provision.kt)).

On the link, a receipt is a message with field 1 for the signature and field 2 for the JSON body.

The change-owner flow runs in this order. Visor opens one channel on svc36 and sends its messages on it. Only the first message on a channel carries the service id and the message type. Later messages carry service id 0 ([ProvisionSession.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/provision/ProvisionSession.kt)).

| Step | Type (decimal, hex) | Direction | Body |
|---|---|---|---|
| Identity request | 12288 (0x3000) | Phone to glasses | Empty |
| Identity response | 12289 (0x3001) | Glasses to phone | Field 1 device certificate (DER), field 2 serial as ASCII text |
| Skip challenge | 8192 (0x2000) | Phone to glasses | Empty |
| Skip challenge ack | 8193 (0x2001) | Glasses to phone | Field 1 nonce, 16 bytes |
| Start change owner request | 8194 (0x2002) | Phone to glasses | Pending receipt from Meta |
| Start change owner response | 8195 (0x2003) | Glasses to phone | Device pending receipt: field 1 signature, field 2 JSON with the certificate |
| Finish change owner request | 8196 (0x2004) | Phone to glasses | Final receipt from Meta |
| Finish change owner response | 8197 (0x2005) | Glasses to phone | Empty acknowledgement |

The hardware calls run between those messages:

1. `pair_request` is a form POST to `graph.facebook-hardware.com/pair_request`, gzip compressed. Its fields are `access_token` (HW app token), `user_access_token` (ARAe), `user_token_universe` (`ar`), `pair_protocol_version` (`4`), `device_cert` (base64 of the device certificate), `serial_number` and `additional_data`. The last is JSON text with `device_nonce` (base64 of the nonce from the skip challenge), `app_pubkey` (base64 of the phone's 64-byte public key) and `secondary_cert` (empty).
2. The response holds `pending_ownership_receipt` and `receipt_signature` (base64). When the receipt body is an object, Visor writes it back as JSON the way Python's `json.dumps` does, so the bytes match the reference client.
3. The pending receipt goes to the glasses in step 8194.
4. The glasses answer with a device pending receipt in step 8195.
5. `pair` is a form POST to the same host. It sends `device_pending_ownership_receipt` (the JSON text), `device_pending_ownership_receipt_signature` (base64) and the common fields. The field `ephemeral_pairing_flag` is left out for a normal pairing.
6. The response holds `final_ownership_receipt` and its signature. The final receipt goes to the glasses in step 8196.
7. The glasses acknowledge in step 8197. Visor reads `serial` and `user_id` from the final receipt body and keeps them as the result.

An HTTP status of 400 or more fails the step with the first 300 characters of the body. A body with an `error` field fails with its message. A status frame with an error on the channel fails any step that waits for a reply, with the text "the glasses answered status 0x... while awaiting ...". Each HTTP call has a 30 second limit, and each wait for a glasses reply has 20 seconds ([Http.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Http.kt)).

Confidence: from code. The message layout follows the desktop client lensbreak and the Android constants. The setup has run on glasses (see the confidence line at the top).

## What the phone stores

| Item | Where | Format | Sealed |
|---|---|---|---|
| Identity store | `files/identity/identities.sealed` | JSON list of bundles | Yes, `KeystoreSealer` with alias `visor.identity.store` |
| Meta login (FRLA) | `files/meta_login.sealed` | UTF-8 text | Yes, `KeystoreSealer` with alias `visor.meta.login` |
| WebView cookies | App data, kept by the WebView | Browser cookie store | No, Visor does not add a layer |
| ARAe and app tokens | Memory only | Not written | Not applicable |

A bundle in the identity store has these JSON fields: `private_key_pem` (base64 of the PEM), `glasses_address`, `serial`, `created_at` (UTC, seconds), `provenance` and `state`. Setup writes `provenance` as `change-owner` and `state` as `unverified`. The owner key is an EC P-256 key in PKCS#8 PEM, generated on the phone or reused from the store ([Bundle.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Bundle.kt)).

Setup reuses the key of the first stored bundle. The setup saves the bundle only after the last step succeeds, so a failed run stores no key. On a phone with no bundle, a retry makes a new key. This follows the 2026-09-23 decision that one owner key owns every pair. A leaked key is then a leak for every pair. The setup screen tells the user when a new key was made, because any other phone that held the glasses loses them ([Provisioner.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/setup/Provisioner.kt)).

### Sealing

`KeystoreSealer` seals each file with AES-256 in GCM mode. The key lives in the Android Keystore under one alias per file. The key needs no user authentication, so the screen lock does not gate it ([KeystoreSealer.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/KeystoreSealer.kt)).

The blob layout:

| Bytes | Content |
|---|---|
| 0 to 3 | Magic `VKS1`, ASCII. The magic is also the associated data. |
| 4 to 15 | IV, 12 bytes, chosen by the keystore |
| 16 to end | Ciphertext, with a 16 byte GCM tag at the end |

The store writes `identities.sealed.new` first and then renames it over `identities.sealed`. If the rename fails, it writes the file directly ([IdentityStore.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/IdentityStore.kt)).

A blob that will not open means one of two things. The file is damaged, or the keystore key is gone. For the Meta login, Visor treats that as no login and the user logs in again. For the identity store, the error says the identity has to be imported again. Setup on Android is the path that creates a new key.

Uninstalling Visor removes the login and the glasses' keys from the phone, so the user sets up again ([README](https://github.com/macedonga/visor/blob/main/README.md)).

## What Meta sees and when

Meta sees the account login, the glasses' certificate and serial number, and the phone's owner public key. The code sends no user name and no phone serial. The identifiers it does send are the ones in the table.

| When | Host and call | What Visor sends | Confidence |
|---|---|---|---|
| Login, once until logout or expiry | `accounts.meta.com/oidc/`, then `api.accounts.meta.com/native/oidc/token-exchange/` | The typed login, in Meta's page. The fixed app id, the state, the code, the redirect URI and a fixed user agent that names the Meta AI Android app. | From code |
| Each run that needs a Meta token | `ar.graph.meta.com/login` | The AR app token, the FRLA, two new random UUIDs and the session and analytics flags | Verified for the call on 2026-09-15 |
| Setup, at the pair request | `graph.facebook-hardware.com/pair_request` | The device certificate, the serial number, the device nonce, the owner public key and the ARAe | From code |
| Setup, at the pair | `graph.facebook-hardware.com/pair` | The device pending receipt and its signature | From code |
| Connection after setup | None | Nothing from the trust or canary code goes to Meta | From code |

Other calls with the same login fetch the frame style and the assistant language packs. The README lists those as the Meta calls outside setup.

What Meta keeps, and for how long, is unknown.

## Open questions

- Meta's retention of the device certificate, the serial number and the owner public key is unknown. See the table above.
- The glasses' check of the final receipt is not visible in the code. Visor reads only the acknowledgement and the status frames. Whether the glasses verify the receipt signatures is unknown.
- The lifetime of a FRLA is unknown. The code has no expiry, so Visor learns of an expired login only when Meta refuses it.
- Visor's code names a second universe, `fb`. The setup path only produces `ar`. Nothing in the sources says whether `fb` is needed anywhere.
- Passkeys do not work in the WebView, so an account that signs in only with a passkey cannot finish this login. The README and the 2026-09-23 record say so. The sources do not record a test against Meta's login page.
