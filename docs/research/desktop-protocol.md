# The Desktop Protocol

Reverse-engineered specification of the JSON-over-WebSocket protocol spoken between the
**amaran Controller** Stream Deck plugin (v1.0.3) and the **amaran Desktop** app. This is the
protocol a Bridge must serve to impersonate the Desktop app.

Resolves wayfinder ticket #2.

## Sources

All claims below were read out of the plugin's shipped (minified) sources. They are **not** in
this git repo; they live in the plugin bundle:

| Cited as | File | Role |
| --- | --- | --- |
| `plugin.js` | `com.amarancreators.controller.sdPlugin/bin/plugin.js` (71 KB, Node.js) | Plugin backend. Owns the WebSocket, version negotiation, request envelopes, event handling, encoder feedback. |
| `pi.js` | `com.amarancreators.controller.sdPlugin/bin/pi.js` (323 KB, React) | Property Inspector. Never touches the WebSocket itself — it sends bare `{node_id?, action, args?}` payloads to `plugin.js` via Stream Deck's `sendToPlugin`, and `plugin.js` wraps + forwards them. Authoritative for the enumeration/listing actions. |

Citations are given as `file @byteOffset` (offset of the relevant string in the minified file)
plus the de-minified identifier where useful. `manifest.json` (same directory) defines the eight
Stream Deck actions; `index.html` loads `pi.js`, `app.html` loads `plugin.js`.

---

## 1. Transport and connection lifecycle

- **Endpoint:** `ws://127.0.0.1:33782/ws` — plain WebSocket, JSON text frames, no
  subprotocol, no auth handshake. (`plugin.js @61380`, `en.init_ws()`.)
- The plugin (a Node process using the bundled `ws` package) connects on launch and lazily
  reconnects: every send first checks `readyState` and calls `init_ws()` again if the socket is
  neither OPEN nor CONNECTING. There is no send queue — requests made while disconnected are
  **silently dropped**. (`plugin.js`, `sendRequestV0`/`sendRequestV2` @~64900–65600.)
- On socket close the learned protocol version is forgotten (`this.version = undefined`),
  which re-arms version discovery. (`plugin.js @~61650`, `onclose`.)

### 1.1 Version discovery

The plugin will not issue any real request until it knows the server's protocol version
(`sendRequest` is a no-op while `version === undefined`). Discovery
(`plugin.js @66028–66053`, `fetchProtocolVersion`):

- Immediately on startup, and then **every 2 000 ms** while `version` is still unknown, it sends
  a **v2-envelope** request with no `node_id`, no `request_id`, no `args`:

  ```json
  {
    "version": 2, "type": "request", "client_id": "__stream_deck__",
    "action": "get_protocol_versions", "token": "<see §2.2>"
  }
  ```

- The plugin never inspects the *data* of the reply. Instead, the top-level `version` field of
  **every** incoming message (response or event) is copied into `this.version`
  (`plugin.js` onmessage, `this.version = t.version`). So any well-formed reply — to this or any
  other request — teaches the plugin the version. A fake server should answer
  `get_protocol_versions` with a normal `code: 0` response whose envelope says `"version": 2`.
- If `version < 2` the plugin switches to the legacy v0 envelope for all subsequent requests
  (§2.4). If `>= 2`, it uses the v2 envelope.

### 1.2 Property Inspector liveness poll

The PI (on mount and every **3 000 ms**) sends `{action: "is_websocket_connected"}` to the
plugin (`pi.js @330390`). This action is handled **inside the plugin** and never reaches the
WebSocket: the plugin replies to the PI with
`{code: 0, action: "is_websocket_connected", data: <bool>}` where `data` is
`readyState == OPEN` (attempting a reconnect as a side effect). The PI renders "launch the
amaran app" tips until it is true, and gates the whole configuration UI on it.
(`plugin.js @72547`, `onSendToPlugin` / `tryConnect`.)

Additionally, on mount the PI fires a real request `{action: "get_fixture_list"}` and waits for
*any* response to it; it reads **only the envelope's `version`** from the reply (stored as
`protocolInfo.version`) and renders nothing until it arrives. The response `data` is ignored.
(`pi.js @329028`, component `Se`.) A fake server must therefore answer `get_fixture_list` (an
empty list is fine) or the PI stays blank.

---

## 2. Message envelopes (v2, current)

### 2.1 Request (client → server)

```json
{
  "version": 2,
  "type": "request",
  "client_id": "<string>",
  "request_id": "<string, optional — this plugin always omits it>",
  "node_id": "<string, omitted for global actions>",
  "action": "<action name>",
  "args": { "...": "action-specific, omitted when none" },
  "token": "<base64 blob, see 2.2>"
}
```

(`plugin.js`, `sendRequestV2` @~65330.)

- `client_id` is the Stream Deck **action instance ID** (a UUID assigned by the Stream Deck
  runtime) of the button/dial that triggered the request — or the literal `"__stream_deck__"`
  for the version poll. The plugin uses it to route responses back (§2.3), so the server **must
  echo it verbatim**.
- `request_id` exists in the envelope but is `undefined` in every call this plugin makes (the
  PI never sets it, and the plugin only passes it through). Treat it as optional; echo it if
  present.

### 2.2 The `token` field — decorative crypto

`plugin.js @60918` (function `Qs`, immediately before class `en`):

```js
const Qs = function() {
  const key = crypto.randomBytes(32);           // random, THROWN AWAY
  const iv  = crypto.randomBytes(12);
  const c   = crypto.createCipheriv("aes-256-gcm", key, iv);
  const ts  = Math.floor(Date.now() / 1e3);     // unix seconds
  let hex   = c.update(ts.toString(), "utf8", "hex");
  hex      += c.final("hex");
  const tag = c.getAuthTag();
  return Buffer.concat([iv, tag, Buffer.from(hex, "hex")]).toString("base64");
};
```

Byte layout of the base64-decoded blob:

| Offset | Length | Content |
| --- | --- | --- |
| 0 | 12 | AES-GCM IV (random) |
| 12 | 16 | GCM auth tag |
| 28 | rest (10 bytes today) | AES-256-GCM ciphertext of the decimal unix-seconds string, UTF-8 |

The 32-byte key is generated fresh **per request and never leaves the plugin**, so the server
cannot decrypt or verify the token — it can only check its shape/length. A conforming fake
server should accept any value here (the real Desktop app evidently does, since no key exchange
exists in the plugin). A conforming *client* should reproduce the layout anyway; 28 + n bytes,
base64.

### 2.3 Response (server → client)

```json
{
  "code": 0,
  "message": "<string>",
  "version": 2,
  "type": "response",
  "client_id": "<echoed from request>",
  "request_id": "<echoed if present>",
  "node_id": "<echoed from request>",
  "action": "<echoed action name>",
  "data": "... action-specific (see §4)"
}
```

- `code == 0` means success. **Any other code is silently dropped by the plugin** — not
  forwarded to the PI, no feedback update, no retry, no user-visible error. (`plugin.js`
  onmessage @~62400: every consumer is guarded by `0 == code`.) The `message` string is only
  ever logged.
- Routing: the plugin scans its registered actions and, for each whose instance ID equals
  `client_id`, forwards the whole response object to that action's Property Inspector
  (`sendToPropertyInspector`) and derives encoder/key feedback from it (§5). The **echoed
  `action` string is the discriminator** the PI matches on — get it exactly right, including the
  `increase_*` spelling quirk (§4.5, §4.6).

### 2.4 Legacy envelope (v0/v1, `version < 2`)

When the discovered version is `< 2`, requests are sent as (`plugin.js`, `sendRequestV0`
@~64900):

```json
{
  "version": 0,
  "type": "<action name>",
  "client_id": "<string>",
  "node_id": "<string?>",
  "args": { "...": "..." }
}
```

Differences from v2: the action name rides in `type` (there is no `action` field), there is no
`request_id`, and no `token`. Two actions are renamed **on the v0 wire only** (`plugin.js
@65097`):

| internal / v2 name | v0 wire name |
| --- | --- |
| `increase_intensity` | `increment_intensity` |
| `increase_cct` | `increment_cct` |

Legacy responses have the shape
`{code, message, version, client_id, data: {type, node_id, data}}` — i.e. the echoed action
name, node and payload are nested one level down. At the very top of the `onmessage` handler
(`plugin.js @~61680`, the anonymous function wrapping `JSON.parse`), any message with
`version < 2` is normalized into the v2 response shape:

```
action  := msg.data.type || ""
node_id := msg.data.node_id
data    := msg.data.data
type    := "response"          // hardcoded — v0 messages can never be events
```

with one action-specific fixup: for `get_node_config`, the legacy field names
`product_cct_min` / `product_cct_max` are mapped to `cct_min` / `cct_max`, only
`{cct_support, cct_min, cct_max, gm_support, gm_min, gm_max, hsi_support, rgb_support}` are
kept, and `advanced_hsi_support` is forced to `undefined` (v1 clients probe
`is_support_hsi_advance` instead, §4.13). (`plugin.js @61763`.)

Because the translation hardcodes `type: "response"`, **events effectively exist only in v2**.

### 2.5 Events (server → client, v2 only)

Unsolicited pushes; no subscription action exists — the plugin just listens:

```json
{ "version": 2, "type": "event", "event": "<name>", "node_id": "<string>", "data": "..." }
```

Any `type` other than `"response"` or `"event"` is ignored. See §6 for the event catalogue.

---

## 3. Node model and units

- **Node** = anything addressable via `node_id`: a fixture, a group, or a scene. IDs are opaque
  strings minted by the Desktop app.
- `deviceType` enum: `"device" | "scene"`; node-kind enum: `"fixture" | "group"`
  (`plugin.js @~60600`, enums `Hs`/`Ys`; `pi.js` line-equivalents @~13526).
- **Intensity** is carried as an integer `0–1000` = tenths of a percent. Every UI slider is
  0–100 (%) and the plugin multiplies by 10 on the way out and divides by 10 for display.
- **CCT** is in Kelvin (UI slider 2000–10000 K, step 100, clamped to the node's reported range).
- **Hue** `0–360`, **saturation** `0–100` (not scaled).
- **GM** (green–magenta) is carried as `10 × UI value` where the UI range is `0–20` with 10 =
  neutral; i.e. wire range `0–200`, `100` = neutral, displayed as `M1.0 … 0 … G1.0`
  (`pi.js`, helper `he` — `(v-10)/10` with `M`/`G` prefix).
- **Color** is a hex string `"#rrggbb"` (HTML color-input format).

---

## 4. Action reference

"n/a" in the node column means the request carries no `node_id`. Response `data` shapes are
inferred from what the client reads; fields the client never touches may exist but are unknown.

| # | Action | node_id | Sent by | Purpose |
| --- | --- | --- | --- | --- |
| 1 | `get_protocol_versions` | n/a | plugin | version discovery |
| 2 | `get_node_config` | yes | PI | capability sheet |
| 3 | `get_device_list` | n/a | PI | enumerate fixtures+groups |
| 4 | `get_scene_list` | n/a | PI | enumerate scenes w/ members |
| 5 | `get_fixture_list` | n/a | PI | legacy probe (data ignored) |
| 6 | `get_sleep` / `set_sleep` / `toggle_sleep` | yes | both | on/off |
| 7 | `get_intensity` / `set_intensity` / `increase_intensity` | yes | plugin | brightness |
| 8 | `get_cct` / `set_cct` / `increase_cct` | yes | plugin | color temperature |
| 9 | `set_hsi` | yes | plugin | HSI color |
| 10 | `set_color` | yes | plugin | RGB color |
| 11 | `get_system_effect_list` / `set_system_effect` | yes* | PI / plugin | effects |
| 12 | `get_quickshot_list` / `set_quickshot` | n/a | PI / plugin | quickshots |
| 13 | `get_preset_list` / `set_preset` | n/a / yes | PI / plugin | presets |
| 14 | `is_support_hsi_advance` | yes | PI | **v1 only** capability probe |

### 4.1 `get_protocol_versions`

- Args: none. `client_id` is `"__stream_deck__"`. Sent every 2 s until a version is learned
  (§1.1). (`plugin.js @66053`.)
- Response `data`: never read by the plugin (a `supportedVersions` field is declared on the
  class but never assigned). Only the envelope `version` matters. A fake server may return
  e.g. `data: [0, 1, 2]`, `message: ""`.

### 4.2 `get_node_config`

Sent by the PI whenever the selected node changes (`pi.js @319664`, component `ue`). Args: none.

Response `data` (v2 field names; consumers in `pi.js` `pe` @~322900–323300 and `me`
@~324300–324600):

```jsonc
{
  "cct_support": true,            // boolean
  "cct_min": 2700,                // Kelvin (v0: product_cct_min)
  "cct_max": 6500,                // Kelvin (v0: product_cct_max)
  "cct_extension_support": false, // boolean — extended-CCT capable (v2 only)
  "cct_extension_enabled": false, // boolean — extension currently enabled (v2 only)
  "cct_extension_min": 2000,      // used instead of cct_min when both flags true
  "cct_extension_max": 10000,
  "gm_support": true,             // boolean (present; UI currently ignores)
  "gm_min": 0,                    // (ignored by UI)
  "gm_max": 200,                  // (ignored by UI)
  "hsi_support": true,            // boolean
  "rgb_support": true,            // boolean
  "advanced_hsi_support": true    // boolean, v2 only — enables CCT+GM sub-controls in HSI
}
```

Usage: the CCT editor bounds its slider by `cct_extension_min/max` when
`cct_extension_support && cct_extension_enabled`, else `cct_min/max` (`pi.js @323223`). The HSI
editor bounds its CCT sub-slider by `cct_min/max` and toggles the advanced section from
`advanced_hsi_support` when non-null.

### 4.3 Node enumeration — `get_device_list`, `get_scene_list`

Sent by the PI's device selector when the user flips the "Device / Scene" dropdown
(`pi.js @319743 / @319785`, component `ue`). Args: none, no `node_id`.

- `get_device_list` response `data`: array of nodes usable directly as `node_id` targets —
  fixtures *and* groups (the PI shows them in one flat "Device" dropdown):

  ```json
  [ { "id": "<node_id>", "name": "<display name>" }, ... ]
  ```

- `get_scene_list` response `data`: array of scenes, each carrying its member nodes split by
  kind:

  ```json
  [
    {
      "id": "<scene node_id>",
      "name": "<scene name>",
      "fixtures": [ { "id": "<node_id>", "name": "..." }, ... ],
      "groups":   [ { "id": "<node_id>", "name": "..." }, ... ]
    }, ...
  ]
  ```

  The PI's second dropdown lists `[...scene.fixtures, ...scene.groups]` of the chosen scene and
  uses the member's `id` as the request `node_id`. Only `id` and `name` are read.

### 4.4 `get_sleep` / `set_sleep` / `toggle_sleep`

- `get_sleep` — args: none. Sent by the plugin on key-appear and by the PI when a node is
  picked for the On/Off action (`plugin.js @62776`; `pi.js @322261`).
- `set_sleep` — args: `{ "sleep": <bool> }`. `sleep: true` = light off (asleep). The On mode
  sends `sleep: false`, Off sends `sleep: true` (`plugin.js`, Switch `onKeyDown` — `sleep:
  mode != "on"`).
- `toggle_sleep` — args: none.
- Response `data` for all three: **boolean**, the resulting sleep state (`true` = off). The
  plugin flips the key image to `power-off` when `data` is truthy (`plugin.js` onmessage
  @~62760, and `update_sleep`).

### 4.5 `get_intensity` / `set_intensity` / `increase_intensity`

- `get_intensity` — args: none (key/dial appear). (`plugin.js @62499`.)
- `set_intensity` — args: `{ "intensity": <int 0–1000> }` (UI % × 10). (`plugin.js @67926`.)
- `increase_intensity` — relative change from a dial: args `{ "delta": <int> }` where
  `delta = 10 × ticks` (ticks signed, ±1 per detent → ±1 % per detent). (`plugin.js @~68200`.)
- Response `data` for `get_intensity`/`increase_intensity`: **bare number 0–1000** — the
  encoder feedback renders `data/10 + "%"`. The response's echoed `action` must be exactly
  the requested spelling for feedback to fire (§5).
- **Naming gotcha:** on the **v2 wire the action is `increase_intensity`** — the
  `increment_intensity` rename is applied *only* in the v0 send path (§2.4). A fake v2 server
  must accept (and echo) `increase_intensity`.

### 4.6 `get_cct` / `set_cct` / `increase_cct`

- `get_cct` — args: none. (`plugin.js @62616`.)
- `set_cct` — args: `{ "cct": <Kelvin>, "intensity": <int 0–1000, optional> }` (intensity only
  when the "also set intensity" checkbox is on; otherwise the key is `undefined` and drops out
  of the JSON).
- `increase_cct` — args: `{ "delta": <int Kelvin>, "intensity": <optional, as above> }`,
  `delta = 100 × ticks` (±100 K per detent).
- Response `data` for `get_cct`/`set_cct`/`increase_cct`: **object** containing at least
  `{ "cct": <Kelvin> }` — encoder feedback renders `` `${data.cct}K` `` (`plugin.js` onmessage
  @~62620). Same v0-only rename gotcha: v2 wire says `increase_cct`, v0 wire says
  `increment_cct`.

### 4.7 `set_hsi`

(`plugin.js @69630`, HSI `onKeyDown`.) Args:

```jsonc
{
  "hue": 0-360,
  "sat": 0-100,
  "intensity": 0-1000,
  "cct": <Kelvin>,   // only when advanced HSI enabled, else omitted
  "gm": 0-200        // 10 × UI value, 100 = neutral; only when advanced HSI enabled
}
```

Response `data`: not consumed (fire-and-forget; success still forwarded to PI).

### 4.8 `set_color`

(`plugin.js @70301`.) Args:
`{ "color": "#rrggbb", "intensity": <int 0–1000, optional> }`. Response data unused.

### 4.9 `get_system_effect_list` / `set_system_effect`

- `get_system_effect_list` — sent by the PI with the currently selected `node_id` (may be
  `undefined` on first render — the plugin forwards it regardless). Args: none.
  Response `data`: **array of effect-type strings** the node supports, drawn from the enum
  below; the PI shows them verbatim (localized labels). (`pi.js @326947`.)
- `set_system_effect` — args:
  `{ "effect_type": "<string>", "intensity": <int 0–1000, optional> }`. (`plugin.js @70910`.)

Known effect-type strings (`plugin.js @~60200`, enum `Xs`): `paparazzi`, `fireworks`,
`fault_bulb`, `lightning`, `tv`, `pulsing`, `strobe`, `explosion`, `club_lights`, `candle`,
`fire`, `welding`, `cop_car`, `color_chase`, `party_lights`, `paparazzi2`, `fireworks2`,
`fault_bulb2`, `lightning2`, `tv2`, `pulsing2`, `strobe2`, `explosion2`, `fire2`, `welding2`,
`cop_car2`, `party_lights2`, `one_pixel_chase`, `two_pixel_chase`, `three_pixel_chase`,
`pixel_fire`, `color_cycle`, `color_fade`, `rainbow`.

### 4.10 `get_quickshot_list` / `set_quickshot`

Quickshots are global (no node).

- `get_quickshot_list` — args: none, no `node_id`. Response `data`:
  `[ { "id": "<quickshot_id>", "name": "..." }, ... ]`. (`pi.js @327599`.)
- `set_quickshot` — args: `{ "quickshot_id": "<id>" }`; **no `node_id`** in the request
  (`plugin.js @71511`; empty-string setting is converted to `undefined`).

### 4.11 `get_preset_list` / `set_preset`

- `get_preset_list` — args: none, no `node_id`. Response `data` is an **object keyed by preset
  type**, not an array (`pi.js @328161`, component `ke`):

  ```json
  {
    "cct":    [ { "id": "<preset_id>", "name": "..." }, ... ],
    "color":  [ { "id": "...", "name": "..." }, ... ],
    "effect": [ { "id": "...", "name": "..." }, ... ]
  }
  ```

- `set_preset` — args: `{ "preset_id": "<id>" }`, sent **with** the target `node_id`
  (`plugin.js @72122`).

### 4.12 `get_fixture_list`

Sent once by the PI on mount purely as a protocol/liveness probe; only the response envelope's
`version` is read, `data` is discarded (§1.2, `pi.js @329028`). Presumably a legacy
enumeration action superseded by `get_device_list`; return shape unknown — an empty array with
`code: 0` satisfies the client.

### 4.13 `is_support_hsi_advance` (v1 only)

When `protocolInfo.version == 1`, the HSI editor sends
`{ node_id, action: "is_support_hsi_advance" }` instead of relying on
`get_node_config.advanced_hsi_support`. Response `data`: boolean. Version 0 forces advanced
HSI off; version 2 uses the node config field. (`pi.js @324523`.)

### 4.14 `is_websocket_connected` (never on the wire)

PI → plugin only; answered locally by the plugin (§1.2). A fake Desktop server never sees it.

---

## 5. How the plugin consumes responses (what a fake server must echo)

From the `onmessage` handler (`plugin.js @~62380–63000`):

1. `this.version = msg.version` — on every message.
2. `type == "event"` → dispatch to event listeners (§6). `type != "response"` otherwise → drop.
3. For each registered Stream Deck action instance with `id === msg.client_id` and
   `msg.code == 0`:
   - forward the full response object to that action's Property Inspector;
   - if the instance is an **Encoder**:
     - Intensity dial + `action ∈ {get_intensity, increase_intensity}` →
       `setFeedback({value: data/10 + "%"})`;
     - CCT dial + `action ∈ {get_cct, set_cct, increase_cct}` →
       `setFeedback({value: `${data.cct}K`})`.
     (Note the asymmetry: `set_intensity` responses do **not** drive intensity feedback, but
     `set_cct` responses do drive CCT feedback.)
4. Independently, for every Switch (On/Off) key: if `code == 0` and
   `action ∈ {get_sleep, set_sleep, toggle_sleep}`, and the key's saved `nodeId` equals
   `msg.node_id`, and its mode is `toggle`, set the key image to `power-off`/`power` per the
   boolean `data`. Note this check matches on **`node_id`**, not `client_id` — so a sleep
   response to one client updates every toggle key bound to that node.

Consequences for a conforming server: echo `client_id`, `node_id`, and the exact `action`
string; always set `code: 0` on success; and understand that any non-zero `code` is equivalent
to no reply at all as far as the plugin's UI is concerned.

---

## 6. Events (v2)

Event names (`plugin.js @60650`, enum `Zs`) and payloads, with the plugin's reaction
(`addAction`/`update_*`, `plugin.js @~63050–64300`). Events are matched to keys by
`node_id` against each key's saved `nodeId` setting.

| `event` | `data` | Plugin reaction |
| --- | --- | --- |
| `sleep_changed` | boolean (true = asleep/off) | Switch keys in toggle mode swap `power`/`power-off` image |
| `intensity_changed` | number 0–1000 | Intensity **encoders** update feedback to `data/10 + "%"` |
| `cct_changed` | `{ "intensity": 0-1000, "cct": <Kelvin> }` | CCT encoders update both intensity (`data.intensity`) and CCT (`data.cct` → `"...K"`) feedback |
| `hsi_changed` | object with at least `{ "intensity": 0-1000 }` | Intensity feedback only |
| `rgb_changed` | object with at least `{ "intensity": 0-1000 }` | Intensity feedback only |
| `effect_changed` | unknown | **No listener registered** — name defined but unused in v1.0.3 |

Quirk: listeners are registered in `addAction` only when a **Keypad** instance of the action
appears (`onWillAppear` → `addAction`, guarded by `controller == Keypad`), but the intensity/
CCT handlers then look up and update the **Encoder** instances. So if a profile contains only
dials and no keys for an action type, its `*_changed` events go unhandled. Events are never
acknowledged.

---

## 7. Minimum conforming fake server

1. Listen on `ws://127.0.0.1:33782/ws`.
2. For every incoming frame with `type: "request"` (or a v0 frame, if you choose to emulate
   legacy — not required: answer `get_protocol_versions` with `version: 2` and the plugin will
   stay in v2), reply:

   ```json
   {
     "code": 0, "message": "", "version": 2, "type": "response",
     "client_id": "<echo>", "request_id": "<echo if present>",
     "node_id": "<echo>", "action": "<echo>", "data": "<per §4>"
   }
   ```

3. Ignore `token` (unverifiable by design, §2.2).
4. Implement at minimum: `get_protocol_versions`, `get_fixture_list` (any data),
   `get_device_list`, `get_scene_list`, `get_node_config`, the sleep triple, the intensity
   triple (`increase_intensity` spelling!), the CCT triple, `get_system_effect_list`,
   `get_quickshot_list`, `get_preset_list`, and accept the five setters
   (`set_hsi`, `set_color`, `set_system_effect`, `set_quickshot`, `set_preset`).
5. Optionally push `*_changed` events to keep multiple keys/encoders in sync.

Client cadence to expect: `get_protocol_versions` every 2 s until answered (and again after
every reconnect), `is_websocket_connected` never (PI-internal), `get_fixture_list` once per PI
open, `get_*_list`/`get_node_config` bursts while the PI is open, `get_sleep`/`get_intensity`/
`get_cct` on every key/dial appearance (profile switches, PI opens).

---

## 8. Open questions (not determinable from the plugin sources)

- The `data` payload of `get_protocol_versions` and `get_fixture_list` responses (both ignored
  by this client), and any extra fields in list items beyond `id`/`name`.
- Whether the real Desktop app validates the `token` blob's length/shape at all.
- Full response `data` of the setters (`set_hsi`, `set_color`, `set_system_effect`,
  `set_quickshot`, `set_preset`) — forwarded to the PI but never read.
- `effect_changed` payload, `gm_min`/`gm_max` semantics (fields exist in node config but the UI
  ignores them), and whether `hsi_changed`/`rgb_changed` carry hue/sat/color fields (only
  `intensity` is read).
- Server behavior on unknown actions or malformed frames (plugin never provokes it).
- The exact v0/v1 *response* framing beyond what the translation function implies, and how a
  v0 server delivers state-change notifications (the translation makes events impossible, so
  presumably it doesn't).
