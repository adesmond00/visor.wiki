The catalogue describes all 370 settings the glasses hold. Two resources in the Visor core settings module hold it: a table of protocol facts and a JSON file of labels, controls and product rules. This page explains both files, how each setting becomes a control, how Visor groups the settings, and which settings belong to other glasses models.

## Two files

| File | Holds | Read by |
|---|---|---|
| [settings.tsv](https://github.com/macedonga/visor/blob/main/core/settings/src/main/resources/com/macedonga/visor/core/settings/settings.tsv) | Per key: svc31 field, kind, firmware default, RLDrive namespace, parsed flag | `loadCatalogue` in [GlassesSettings.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/GlassesSettings.kt) |
| [settings_ui.json](https://github.com/macedonga/visor/blob/main/core/settings/src/main/resources/com/macedonga/visor/core/settings/settings_ui.json) | Per key: label, note, group, control, product rules, confidence | `loadSpecs` in [SettingSpec.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/SettingSpec.kt) |

Both files have 370 keys. The keys are lower snake case, as RLDrive stores them.

settings.tsv is tab separated. Columns are key, svc31 field, kind, default, namespace and parsed. Lines that start with `#` are comments. A blank field 2 means the setting has no svc31 field. A blank namespace means the firmware ships no schema for it, so the setting has no default and no Restore.

The kinds are bool, int, str, float and other. Visor writes the first four. The other kind covers five keys: `metadata` and four stabilization keys for 3K video. Those five are read-only.

Confidence: from code. The protocol facts in settings.tsv are described on [Settings-and-RLDrive](Settings-and-RLDrive).

## Row fields in settings_ui.json

The file is a JSON array of 370 objects. Each object has these fields.

| Field | Type | Meaning |
|---|---|---|
| `key` | string | The RLDrive key |
| `label`, `note` | string | English text. `label_it` and `note_it` are the Italian translations. |
| `group` | string | One of the firmware groups listed under Advanced below |
| `invert` | bool | Flips how a toggle is shown. No row sets it to true. |
| `user_facing` | bool | True for 95 rows, the ones the Meta AI app shows |
| `confidence` | string | `high`, `medium` or `low`. Shown only in the details sheet. |
| `control` | object | The control type and its fields. See the next section. |
| `products`, `not_products` | arrays of ints | Meta product ids the Meta AI app offers the row on, or withholds it from |

A choice option carries `value`, `label`, an optional `detail` line, `hidden`, `products` and `not_products`. The `detail` line is a second line such as "3K at 30fps". Its `_it` variant is the Italian one.

Confidence: from code ([SettingSpec.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/SettingSpec.kt), `parseSpec` and `parseOption`). The mapping itself was checked against the Meta AI app, version 294.

## Control types and how they render

Each row has one control type. The counts below come from the 370 rows.

| Type | Rows | Renders as |
|---|---|---|
| toggle | 187 | A switch |
| choice | 80 | Pills when there are at most four short options and the current value is among them. Otherwise a value that opens a sheet. |
| number | 56 | A value that opens a numeric sheet, checked against optional min and max |
| text | 27 | A value that opens a text sheet with a maximum length. The `what` field names the content. |
| range | 5 | A slider snapped to a step |
| structured | 4 | An editor built from a field map in the schema |
| bits | 1 | Packed bit fields, each with its own label |
| locale | 1 | A language picker |
| phone_list | 1 | Phone numbers joined by a separator |
| schedule | 1 | The continuous AI camera calendar, with its profile and window editor |
| app | 1 | An installed app picker for the SMS or media role |
| readonly | 6 | A value with no action. The `why` field holds the reason. |

The read-only rows are `metadata`, `sg_disable_thermal_shutdown` and the four `two_stage_eis_*_3k` keys. Five of them are also kind other in settings.tsv.

Visor's code also has editors for duration and timestamp controls. No row uses them.

Confidence: counts verified against the file. Rendering from code in [SettingControls.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/SettingControls.kt), `GlassesRow`.

### Details of the rendering

- A read-only row, or a row whose value is not known yet, shows its value with no action. A long press opens the details sheet.
- A toggle of int kind writes 1 or 0. A toggle of bool kind writes true or false.
- A choice shows every option the Meta AI app offers on this product, and the current value. Options marked `hidden` are left out of the quick tile sheet only.
- A text control of uuid type gets a New button. It fills in a random version 4 UUID.
- The details sheet shows the value now, the firmware default and the key. It also shows how the setting is written (the svc31 field, or the RLDrive namespace), the confidence, and whether the Meta AI app shows it. It also has Restore and Pin.
- Restore writes the default back. It shows only when the setting differs from a known default.

Confidence: from code, in [SettingControls.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/SettingControls.kt).

## Language

Labels, notes and option text have Italian variants in the JSON. Visor uses the Italian text when the phone's language is Italian. Otherwise it uses the English text. Each variant falls back to English when it is missing.

Confidence: from code, `JSONObject.text` in SettingSpec.kt.

## Products and per-model rows

The Meta AI app offers different settings on different glasses models. Each row and option can carry an allow list (`products`) and a block list (`not_products`). Visor reads the connected product from the build fingerprint, which has the form `Meta/<product>/<device>:<release>/...`. It takes the device name, the third field, and maps it to a product id. The code comment gives the example `Meta/hammerhead/greathammerhead:14/...`.

| Product id | Product name, read from the Meta AI app 294 | Codename in code |
|---|---|---|
| 258 | Ray-Ban Meta (2023) | hammerhead |
| 259 | Meta Ray-Ban Display | greatwhite |
| 262 | Ray-Ban Meta Optics | zebra |
| 263 | Meta glasses | lager |
| 264 | Oakley Meta Vanguard | mako |
| 265 | Oakley Meta HSTN | pylades |
| 266 | Ray-Ban Meta Gen 2 | greathammerhead |

Product 266 is the Ray-Ban Meta Gen 2. The device name on the glasses is `greathammerhead`, and the codename table maps it to 266. The table in the desktop client's notes once put Gen 2 at 258. That was wrong.

Confidence: product ids and codenames from code ([SettingSpec.kt](https://github.com/macedonga/visor/blob/main/core/settings/src/main/kotlin/com/macedonga/visor/core/settings/SettingSpec.kt)). Product names read from the Meta AI app, version 294.0.0.25.165.

### The offer rule

A row or option is offered on a product in two cases. The first is an unknown product. The second is a product that is not on its `not_products` list, when the row has no `products` list or the product is on it.

Visor applies the rule on topic pages, to the choice options on rows, and in search ordering. Advanced does not apply it. Advanced shows every key.

Confidence: from code, `offeredOn` in SettingSpec.kt.

### Rows that name products

These rows carry product lists in the file. The list names the products that the Meta AI app offers the row on, or does not offer it on.

| Row | Rule | Effect on Gen 2 (266) |
|---|---|---|
| `resolution_and_framerate` | not on 259. Option "High frame rate" on 258 and 262 to 266. Option "High resolution" on 262 to 266. | Default, High frame rate and High resolution are offered. |
| `video_duration_ms` | not on 259. One option, "At the default resolution only", on 262 to 266. | Offered. |
| `eis_mode` | on 262 to 266 | Offered |
| `captouch_enabled` | on 262 to 264 | Hidden on the Controls page. Still in Advanced. |
| `audio_playback_during_capture_enabled` | on 262 to 264 | Hidden on the Camera page. Still in Advanced. |
| `music_concurrency_enabled` | on 262 to 266 | Offered |
| `capture_auto_review` | on 259 only | Hidden on the Camera page. Still in Advanced. |
| `landscape_mode_enabled` | not on 258 | Offered |

Confidence: rule and product lists verified against the file. The per-row product lists were read from the Meta AI app, version 294, and are not checked on the glasses.

## How Visor groups the settings

Visor groups the settings three ways. Topic pages carry the curated set. Advanced carries all of them by firmware group. Quick tiles carry the settings the user pins.

### Topics

Eleven topics cover the curated set, and each key belongs to at most one topic. The main page shows them as four cards. Two topics, Live and Phone, are Visor's own pages. They hold no glasses keys.

| Card | Topic | Glasses keys | Opens |
|---|---|---|---|
| 1 | Meta AI | 9 | The Meta AI page, which lists the nine keys |
| 1 | Language | 1 | The language page, which shows `tts_speak_speed` |
| 2 | Notifications | 11 | Topic page, three sections |
| 2 | Controls | 11 | Topic page, two sections |
| 2 | Sound | 4 | Topic page |
| 2 | Wear | 5 | Topic page |
| 3 | Camera | 14 | Topic page, three sections |
| 3 | Photos | 1 | Topic page, with Visor's import mode and place access |
| 3 | Live | 0 | Visor's own live page |
| 4 | Privacy | 11 | Topic page, four sections |
| 4 | Phone | 0 | Visor's own phone access page |

Each card row shows a one-line summary of its key values, and a count of the keys changed from default. The summaries are computed in [SettingsScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/SettingsScreen.kt).

Confidence: from code, in [Topics.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/Topics.kt) and [TopicScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/TopicScreen.kt).

### Advanced

Advanced lists every key by the firmware's own groups. There are 18 groups, in the order of the `GROUPS` list in SettingSpec.kt, plus a group named Other for keys the file does not map.

Two groups, Display and Neural band gestures, come last and are dimmed. They are dimmed unless the connected build's product name contains `hypernova` or `display`. The Display group is for glasses with a screen.

Inside a group, the rows the Meta AI app shows come first. The rest come below them as internal knobs. In engineering mode every row also shows the firmware key and the stored value.

Confidence: from code, in [AdvancedScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/AdvancedScreen.kt).

### Quick tiles

Quick tiles are pinned settings. Visor keeps them in shared preferences. A tile holds either a glasses key, with the prefix `g:`, or one of Visor's own switches, with the prefix `v:`.

The default tiles are: do not disturb, wake word, notifications, battery saver and wear detection. A long press on any setting opens its details sheet, which has a Pin button. Holding a tile and moving it reorders the tiles.

Visor's own switches are notifications, the Meta AI answer, vision, glasses voice, web search and live auto. They live on the phone and work with the glasses away.

Confidence: from code, in [Pins.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/Pins.kt).

### Search

Search covers page names and their keywords, Visor's switches and every glasses key. A key matches on its label, its key name, its note and its group. Results show at most 60 rows. Rows in search work in place, without opening the topic.

Confidence: from code, `searchResults` in [SettingsScreen.kt](https://github.com/macedonga/visor/blob/main/app/src/main/kotlin/com/macedonga/visor/settings/SettingsScreen.kt).

## The thermal shutdown setting

Visor never writes `sg_disable_thermal_shutdown`. The setting controls whether the glasses shut down when a skin sensor reads too hot. The catalogue marks it read-only. Its note reads "For testing. Visor never writes it." Its reason reads "Turning it off removes the protection against the glasses burning skin."

Visor enforces the rule in two places. The catalogue marks the key read-only, and `GlassesSettings` refuses to write any key on the protected list. The details sheet shows the reason. The key is stored in `local_device_settings` and has no svc31 field.

Confidence: verified in the file and in the code. The reason is the one the catalogue gives.

## Settings that belong to other models

The catalogue carries rows for features other glasses have. A row with a product list is offered only on those products. A row with a block list is hidden on the listed products. Some rows carry no product list and no product rule. Visor shows them to every model.

Two examples from the file:

- `sg_display_thermal_mitigation_enabled` has the note "For glasses with a display; these have none, so it does nothing here." It sits in the Display group.
- The Display and Neural band gestures groups hold the features of glasses with a screen or a band. They are dimmed on the Gen 2.

Visor does not hide settings with a label such as "not in the Meta AI app". A setting the Meta AI app withholds from this model stays in Advanced, and it stays out of the topic pages.

Confidence: from code and from the file. The product lists were read from the Meta AI app, version 294. They are not checked on the glasses.

## Open questions

- `hasDisplay` tests the build's product field for `hypernova` or `display`. The table in code maps product 259 to `greatwhite`. Which codename a Meta Ray-Ban Display reports is unknown.
- The per-product rules come from the Meta AI app 294 only. Other app versions may differ. Unknown.
- The confidence values are the file's own estimates. Most rows have not been tried on the glasses, so their accuracy is unknown.
- The 370 keys in settings.tsv and settings_ui.json match. The desktop client's notes count 369 settings after its cleanup. The difference is one key, not identified.
- Defaults come from an older firmware image. A default shown for a setting nobody has set may be stale. See [Settings-and-RLDrive](Settings-and-RLDrive).
