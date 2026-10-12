The owner key is the secret the phone keeps so that the glasses accept it as their owner. Trust is the exchange on service 36 that proves the phone holds that key. The phone runs it on every connection before the link is ready.

## The owner key and where Visor keeps it

Visor keeps the owner key in a bundle. A bundle holds the key and what the app knows about one pair of glasses. The bundles live in one sealed file on the phone.

| Piece | File | Role |
|---|---|---|
| `IdentityBundle` | [Bundle.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Bundle.kt) | One bundle: the PEM key, the glasses' Bluetooth address, the serial, the creation time, the provenance and the state. |
| `IdentityStore` | [IdentityStore.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/IdentityStore.kt) | Reads and writes the list of bundles. Each save replaces the bundle with the same serial and writes the whole file again. |
| `Sealer`, `SealingException` | [Sealing.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Sealing.kt) | The interface that seals the store at rest, and the error that says the store will not open. |
| `KeystoreSealer` | [KeystoreSealer.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/KeystoreSealer.kt) | The sealer that Visor uses. It keeps its key in the Android Keystore. |
| `BundleCredentials`, `Credentials` | [Credentials.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Credentials.kt) | Loads the private key from the PEM and gives the 64-byte public key. |

The app creates the store in the app's private files folder, under `identity/`, in a file named `identities.sealed`. [ConnectionModule.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/di/ConnectionModule.kt) builds it with `KeystoreSealer()`.

Confidence: from code. The store is in use on real glasses as of 2026-10-05.

### What a bundle holds

The bundle has six fields. The JSON in the store uses the names in the second column.

| Field | JSON name | Content |
|---|---|---|
| `privateKeyPem` | `private_key_pem` | The owner key, PEM, base64 encoded inside the JSON |
| `glassesAddress` | `glasses_address` | The Bluetooth address of the glasses |
| `serial` | `serial` | The serial number of the glasses. It identifies the bundle. |
| `createdAt` | `created_at` | UTC time, in the form `yyyy-MM-ddTHH:mm:ssZ` |
| `provenance` | `provenance` | How the bundle was made |
| `state` | `state` | Last known state. See the states below. |

The reader ignores unknown keys. The writer writes every field.

`provenance` is documented with three values: `change-owner`, `extracted` and `imported`. Visor's setup flow writes `change-owner` (see [Provisioner.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/setup/Provisioner.kt)). No code path in this checkout writes the other two.

The bundle's `toString` prints the length of the key, not the key. The credentials' `toString` prints only the serial.

Confidence: from code.

### How the store is sealed

`KeystoreSealer` encrypts each write with AES-256 in GCM mode. The key lives in the Android Keystore under the alias `visor.identity.store`. The key does not need user authentication to use.

The sealed blob has this layout.

| Offset | Length | Content |
|---|---|---|
| 0 | 4 | The magic `VKS1`, ASCII |
| 4 | 12 | The IV. The Keystore picks it. Visor refuses any other length. |
| 16 | the rest | The ciphertext, with the 16-byte GCM tag at the end |

The magic is also the associated data. A blob with another magic is refused with "not a sealed bundle".

If the Keystore key is gone, or the file is damaged, the store does not open. The error says so and says the identity has to be imported again. The store is not readable on another phone, because the key stays in this phone's Keystore. That follows from the design. It was not tested.

Confidence: from code. Verified in use on the phone that set up the glasses, as of 2026-10-05.

### Credentials

`BundleCredentials` reads the PEM in one of two forms: a PKCS#8 EC key or a SEC1 EC key. An encrypted key is refused with a message that asks for an export without a passphrase. The key must be an EC key. A SEC1 scalar is padded to 32 bytes.

The 64-byte public key is `x` followed by `y`, each 32 bytes. It is the point on the curve for the private scalar. Visor computes it with BouncyCastle.

Confidence: from code.

### Differences from lensbreak

- lensbreak's desktop client seals the store with the Windows DPAPI. Visor uses the Android Keystore. The two do not share a file format.
- lensbreak has a legacy migration. Visor does not port it.
- lensbreak has a second credential type, `ExtractedCredentials`. Visor does not port it. Visor's only source of a key in this checkout is a change of owner.

Confidence: from code, both sides.

## One owner key for every pair of glasses

Visor uses one owner key for every pair of glasses on the phone. The setup flow reuses the key from the first bundle when it adds a pair. It does not make a new key.

The reason is the trust message. Field 1 of `ENABLE_TRUST` is the SHA-256 of the public key, and the glasses look the owner up by that hash. Inferred: a pair that receives the same key treats the phone as the same owner. The glasses' own records of owners per pair are not checked.

Setup reads the key with `store.ownerKeyPem()`, which returns the first bundle's key. The setup log says "reusing the owner key already on this phone" when it finds one. See [Provisioner.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/setup/Provisioner.kt).

The cost is that a leaked key is a leak for every pair. lensbreak has a `--new-key` option that makes a fresh key and invalidates the copies on other devices. Visor's setup code in this checkout does not make a fresh key for a second pair.

Confidence: from code for the reuse. The reason comes from lensbreak's decision of 2026-09-23. Inferred for the glasses' behavior per pair.

### Gaps in this rule

- `IdentityStore.load()` returns a bundle only when the store holds exactly one. With two or more bundles it returns null. `GlassesConnection` calls `load()` when no glasses are chosen, so with two bundles and no choice it finds no target. From code. Not tested on hardware.
- `IdentityStore.mixedKeys()` reports a store with more than one key. No caller in this checkout uses it.
- `ownerKeyPem()` returns the first key. A store written before the rule can hold several keys. Which one wins is the order of the file.

lensbreak has the same `load()` behavior, and its decision record pins it with a test. lensbreak fixed provisioning only, by asking for the owner key directly.

Confidence: from code.

## Trust messages on service 36

Service 36 is the identity service. Trust runs in both directions, and each direction has its own message type and its own status channel.

| Direction | Type | Hex | Fields |
|---|---|---|---|
| Phone to glasses | 4096 | `0x1000` | Field 1: 32 bytes, SHA-256 of the 64-byte public key. Field 2: 64 bytes, raw `r` then `s`, the signature. Field 3: varint 2, provisioning capabilities. |
| Glasses to phone | 4097 | `0x1001` | Field 1: a key hint. Field 2: 64-byte signature. Field 3: provisioning capabilities. Visor does not parse these fields. |

Each side answers the other's message on the mirror of the channel with a status frame. Success is `0x1000`. Trust is complete when the phone has success from the glasses and has sent success for the glasses' push.

The glasses have also pushed a type 4096 message on their own channel. lensbreak measured one of about 551 bytes on 2026-09-15 after a change of owner. Its size suggests a certificate. That reading is inferred. Visor accepts both types as the glasses' push and acknowledges them. Neither client checks what the push contains.

Visor's `TRUST_PUSH_TYPES` lists both 4096 and 4097. See [Trust.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Trust.kt).

Confidence: from code for the fields and both directions. Verified for the exchange on real glasses as of 2026-10-05.

### Status codes

These codes come back as the error tag of a status frame on the svc36 channel. They are the trust verdict, not a transport error.

| Code | Name in Visor | Meaning |
|---|---|---|
| `0x1000` | SUCCESS | The direction is verified |
| `0x1001` | FAILURE | Generic failure |
| `0x1002` | NOT_SUPPORTED | Not supported, or the state is wrong |
| `0x1003` | UNAVAILABLE | Unavailable |
| `0x1010` | KEY_NOT_FOUND | The glasses do not know the key |
| `0x1040` | INVALID_RECEIPT | Receipt does not match |
| `0x1041` | INVALID_NONCE | See the note below |
| `0x1042` | INVALID_USER_ID | Invalid user id |
| `0x1043` | INVALID_APP_IDENTITY | The glasses could not verify the phone's public key |
| `0x1044` | INVALID_SIGNATURE | The glasses could not verify the signature |
| `0x1045` | INVALID_TIME | Invalid time |

The names are from [Constants.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Constants.kt). The Meta AI app's library names `0x1041` as InvalidSignature, and lensbreak's notes do not name it. Visor's name wins, because it is the newer code. The meaning of `0x1041` is unknown in this client.

Confidence: names from code. The meanings of `0x1043` and `0x1044` are from lensbreak's notes, which record them from hardware runs.

## What is signed and how

The phone signs a 32-byte digest. The digest is the channel binding. It comes from the link handshake, so a signature made for one connection is useless on another.

The steps run in this order. The Visor functions are in [Trust.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Trust.kt) and [Binding.kt](https://github.com/macedonga/visor/blob/main/core/protocol/src/main/kotlin/com/macedonga/visor/core/protocol/Binding.kt).

1. Compute the binding. It is `SHA-256(SHA-256(glasses challenge || glasses request key) || SHA-256(our seed || our public key))`. The challenge is 16 bytes. The seed is 32 bytes. Each public key is `x || y`. Every input is public handshake material. `HandshakeBinding.primary()` computes it.
2. Sign the 32-byte binding with the owner key, using `NONEwithECDSA`. The binding is already a digest, so the signer does not hash it again. The result is a DER signature, a sequence of two integers `r` and `s`.
3. Read `r` and `s` from the DER.
4. Make `s` low. If `s` is above half the group order `n`, replace it with `n - s`.
5. Write `r` and `s` as 32 bytes each, big endian. A 33-byte integer with a leading zero loses the zero. A shorter integer is padded on the left.
6. Build the body: field 1 is the SHA-256 of the public key, field 2 is the 64 bytes `r || s`, field 3 is varint 2.

lensbreak signs the same digest with a SHA-256 prehash. It writes the same 64-byte signature.

### Traps

- Each coordinate must be exactly 32 bytes. Java's BigInteger output can carry a sign byte, and a short value needs padding on the left. Visor's `fixedWidth` handles both. Any other width is a mistake.
- The signature must be low in `s`. Visor always folds `s`. lensbreak notes that the glasses' reaction to a high `s` was not measured.
- Field 1 must be the hash of the 64-byte public key without the `0x04` prefix. lensbreak's notes give `0x1043` to a wrong key or a wrong field 1.
- The repository's CLAUDE.md says every mistake in trust shows as `0x1043`. lensbreak's notes give `0x1044` to a bad signature or a bad digest. lensbreak also records `0x1043` for two binding variants it tried, which it did not use. The two notes do not fully agree. Which code a given bug returns is not checked here.

Confidence: from code for each step. Verified for the steps Visor uses as of 2026-10-05. The mapping of errors to causes is from lensbreak's notes and the repository's CLAUDE.md, and not each cause was reproduced.

```mermaid
flowchart LR
  A["Binding<br/>32-byte digest"] --> B["Sign NONEwithECDSA<br/>DER r and s"]
  B --> C["Low s<br/>s above n/2 becomes n minus s"]
  C --> D["r and s<br/>32 bytes each"]
  D --> E["Body fields 1 to 3<br/>type 4096"]
```

The diagram shows how the 64-byte signature is made from the binding. The binding is the only input that changes between connections.

## Trust exchange

The trust exchange runs between the handshake and the phone's EndLinkSetup. The glasses check the phone's scope when they get EndLinkSetup, and they have no scope before trust. [Link-setup-and-AirShield](Link-setup-and-AirShield) describes the handshake.

The sequence below shows the exchange on one connection.

```mermaid
sequenceDiagram
  participant Phone
  participant Glasses
  Phone->>Glasses: svc36 type 4096 on a new channel
  Glasses-->>Phone: status 0x1000 on the mirror channel
  Glasses->>Phone: svc36 push on their channel, type 4097
  Phone->>Glasses: status 0x1000 on the mirror channel
  Phone->>Glasses: EndLinkSetup on 0x8001
  Glasses-->>Phone: their EndLinkSetup on 0x8001
```

The sequence shows both directions of trust. Each side's acknowledgement goes on the mirror of the channel it answers. The phone sends its EndLinkSetup after trust is done.

The steps as the code runs them:

1. `GlassesSession` runs the exchange with the bundle's credentials, before any call to `finishLinkSetup`.
2. The phone opens a channel for svc36 and sends the type 4096 message on it. The first message carries the service and the type.
3. The loop reads messages. A status frame on the mirror of the phone's channel with `0x1000` sets the phone-to-glasses direction.
4. A svc36 push of type 4096 or 4097 on a channel with bit 15 set gets a success status on its mirror. That sets the glasses-to-phone direction. The content is not checked.
5. Any other message is kept and given back to the session after the loop, in its original order. The session reads the glasses' EndLinkSetup next.
6. The loop stops when both directions are done, or after 5000 milliseconds.
7. If the result is not complete, `GlassesSession` reports which direction failed. The session carries on and sends its EndLinkSetup anyway. The glasses decide what happens next.

Trust failing does not stop the connection. This follows lensbreak's decision of 2026-09-12. A failed direction is reported as a protocol error.

Confidence: from code for the steps. Verified on real glasses as of 2026-10-05. The order of EndLinkSetup after trust is from lensbreak's decision of 2026-09-12, verified on hardware in lensbreak's runs.

### Timeout difference

lensbreak checks its 5 second deadline between reads, and its socket has a 10 second timeout. A silent peer can cost lensbreak up to 10 seconds. Visor uses a 5 second timeout around the whole loop. The session reader keeps running after the timeout. A message that arrives late stays in the connection's queue for the session. The difference is noted in [Trust.kt](https://github.com/macedonga/visor/blob/main/core/identity/src/main/kotlin/com/macedonga/visor/core/identity/Trust.kt).

## Verdicts after a connection

After each connection, `verifyBundle` decides the bundle's state. It takes the trust result and whether the canary answered. The canary is a read on service 100 that asks for the glasses' build information.

| Trust | Canary | Diagnosis | Bundle state after |
|---|---|---|---|
| complete | answered | HEALTHY | verified |
| not complete | answered | EVICTED | evicted |
| not complete | silent | LINK_DOWN | unchanged |
| complete | silent | UNKNOWN | unchanged |
| link failed before trust | not run | LINK_DOWN | unchanged |

EVICTED means the glasses answered and did not accept the key. A silent canary says nothing about the key, so the state does not move. The store is written only when the state changes.

The states are `unprovisioned`, `unverified`, `verified` and `evicted`. Setup writes `unverified`. A successful check writes `verified`. Visor does not write `unprovisioned` in this checkout.

```mermaid
stateDiagram-v2
  [*] --> unverified: setup saves the key
  unverified --> verified: HEALTHY
  verified --> evicted: EVICTED
  evicted --> verified: HEALTHY
```

The diagram shows the states that the verdicts move between. LINK_DOWN and UNKNOWN leave the state where it is, and they are left out.

Confidence: from code. Verified for HEALTHY on the phone as of 2026-10-05.

## What happens on reconnect

The session reconnects on its own. Each attempt makes a new link. The new link has its own keys, its own challenge and its own binding. The registry is new as well.

1. The attempt opens the link and computes the new binding.
2. Trust runs again with the same owner key. The signature covers the new binding, so the signature from the last connection cannot be used on this one.
3. The phone sends EndLinkSetup, then the session is ready.

The backoff between attempts is 1, 2, 4 and then 8 seconds. It starts again after a link reaches the ready state.

When the bundle is missing, `GlassesSessionHost` builds no trust exchange. The session goes straight to EndLinkSetup. From code.

`GlassesSession.trustResult` is set after each exchange and never cleared when an attempt fails before trust. A later check can read an old result. Not measured on hardware.

Confidence: from code.

## Open questions

- The glasses' svc36 push of 551 bytes has a body that neither client reads. Its content is unknown. The size suggests a certificate, which is inferred.
- Visor does not check the glasses' push. lensbreak does not either. Whether the glasses reject a push that fails a check is unknown.
- The effect of a high `s` on the glasses is not measured. Visor never sends one.
- `0x1041` has a name in Visor and no meaning in lensbreak. Its meaning is unknown.
- The repository's CLAUDE.md says every trust error is `0x1043`. lensbreak's notes give `0x1044` to a bad signature. Which one a given bug gives is not checked.
- `IdentityStore.load()` returns null with two bundles, and `GlassesConnection` then finds no target when no glasses are chosen. Not tested on hardware.
- `mixedKeys()` has no caller. A store with two keys would not be reported.
- `GlassesSession.trustResult` is not cleared when an attempt fails before trust. The effect on the next connection is not measured.
- A sealed store is tied to the phone's Keystore key. Restoring app data to another phone is not tested. The code says the store will not open.
- Whether the glasses accept one owner key on several pairs is not measured. The decision of 2026-09-23 reasons from the hash in field 1. It records no evidence that the glasses bind a key to a serial.
