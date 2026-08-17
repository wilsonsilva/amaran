# Prior art: BLE control of amaran / Aputure Sidus lights

Research for ticket [#3](https://github.com/wilsonsilva/amaran/issues/3). Question: has the Sidus
(Aputure/amaran) Bluetooth LE protocol already been reverse-engineered well enough to drive an
**amaran Pano 120c** — sleep/on-off, intensity (0–100%), and CCT (Kelvin) — with no amaran software?

**Verdict up front: protocol known.** A working, open-source, byte-level implementation exists
([`wesbos/amaran-BLE-control`](https://github.com/wesbos/amaran-BLE-control)) that drives amaran
lights directly over BLE with no amaran app in the control loop. It is **expected to apply to the
Pano 120c** because the Pano 120c is a same-generation amaran "c" fixture on the same Sidus Mesh /
Bluetooth 5.0 transport, controllable by the same amaran Desktop app whose database supplies the
required keys. The one hard dependency — extracting the mesh keys — is satisfied by the exact setup
this owner already has (amaran Desktop on macOS). Confidence is **high on the protocol, medium-high
on the Pano 120c specifically** (no one has published a Pano 120c capture yet). See the closing
verdict for the residual risk and why ticket #5 is still worth doing as a confirmation, not a
prerequisite.

---

## 1. The primary source: `wesbos/amaran-BLE-control`

Repository: <https://github.com/wesbos/amaran-BLE-control> (created 2026-05, ~32 stars, actively
updated). Announced by the author in the Home Assistant thread
[home-assistant/discussions#3086](https://github.com/orgs/home-assistant/discussions/3086), where he
writes that he "reversed the BLE mesh protocol and made a home assistant integration" needing only a
"$5 ESP32" as an always-on mesh bridge — no computer kept running.

It ships a full, pure-TypeScript mesh stack (`src/mesh-controller.ts`, `src/telink.ts`) plus ESP32
firmware (`esp32-firmware/`) that joins the mesh and exposes lights over MQTT/HTTP. The design notes
are in
[`DIRECT-BLE-CONTROL.md`](https://github.com/wesbos/amaran-BLE-control/blob/main/DIRECT-BLE-CONTROL.md).
This is a genuine byte-level reimplementation, not a wrapper around the app.

A second project, [`theontho/amaran-cli`](https://github.com/theontho/amaran-cli), is worth knowing
but is **not** app-free: by default it talks to the amaran Desktop app's WebSocket server at
`ws://localhost:60124`, and only optionally falls back to wesbos's BLE HTTP daemon at
`http://localhost:2708`. It is useful as corroboration of the Desktop Protocol side, not as prior art
for app-free BLE.

---

## 2. Transport and GATT layer

Source: `DIRECT-BLE-CONTROL.md` and `src/mesh-controller.ts`
([repo](https://github.com/wesbos/amaran-BLE-control/blob/main/src/mesh-controller.ts)).

The lights are **standard BLE Mesh proxy peripherals**, not a private/mesh-only radio. They advertise
the standard Bluetooth SIG Mesh Proxy service:

| Role | UUID | Property |
|------|------|----------|
| Mesh Proxy Service | `0x1828` | — |
| Proxy Data In | `0x2ADD` | write |
| Proxy Data Out | `0x2ADE` | notify |

Discovery matches peripherals advertising `0x1828` or whose name/MAC contains `slck`, `amaran`, or
`aputure`. Any single light acts as a **proxy node** into the mesh; the controller connects to one
fixture and addresses the rest through it. Mesh addressing observed:

- Provisioner (the controller) source address `0x0001`
- Per-fixture unicast addresses (e.g. `0x0002`, `0x0004`, `0x0006`)
- Group-all `0xC000`, broadcast `0xFFFF`, default TTL 10

Because it is standard BLE Mesh proxy over GATT, no special radio is needed — plain Web Bluetooth /
noble / an ESP32 all work.

---

## 3. Pairing, keys, and session handshake

This is the crux, and it is **not** classic BLE pairing/bonding. Sidus uses **BLE Mesh provisioning**:
the fixture is provisioned into a mesh with a NetKey/AppKey by the amaran app, and thereafter every
message is AES-CCM encrypted/authenticated at the network and access layers. There is no PIN pairing;
there is a cryptographic session keyed by material you must already possess.

wesbos obtains that material by **reading the amaran Desktop app's SQLite database** (`amaran.db`).
`npm run setup` extracts the NetKey, AppKey, per-device DeviceKeys, and each fixture's mesh unicast
address, and writes `lights.json`
([README / setup](https://github.com/wesbos/amaran-BLE-control/blob/main/README.md)). Concrete values
documented in `DIRECT-BLE-CONTROL.md` (from the author's own mesh — illustrative, per-mesh):

- NetKey / AppKey (16 bytes each), plus derived NID, EncryptionKey, PrivacyKey, AID via the standard
  mesh `k2`/`k3`/`k4` key-derivation functions.
- IV index `0x00000000`, learned from the **Secure Network Beacon** the proxy emits on `0x2ADE`.

The connect flow (`mesh-controller.ts`):

1. Connect to a proxy fixture, subscribe to Data Out `0x2ADE`.
2. **Proxy filter handshake**: send `Set Filter Type` (whitelist, `0x00`), then `Add Addresses`
   (`0x01`) listing `0x0001`, `0xFFFF`, `0xC000`, and all configured light addresses.
3. Read the Secure Network Beacon to pin the IV index (5 s fallback to `0x00000000`).
4. Send access-layer commands: opcode+params → AES-CCM with AppKey (4-byte MIC) → lower-transport
   `[0x40|AID]` → network layer encrypted with EncKey → header obfuscation with PrivacyKey → proxy PDU
   prefixed `0x00`.

So: **no bonding, but yes a cryptographic session** whose keys come from the amaran app's DB. You
provision the light once with the app; after that the app is never needed to *send* commands.

---

## 4. The command set (byte-level)

Sources: `src/telink.ts`
([repo](https://github.com/wesbos/amaran-BLE-control/blob/main/src/telink.ts)) and
`DIRECT-BLE-CONTROL.md`.

Key finding: the **standard mesh models don't drive the LEDs.** Generic OnOff and Light Lightness
messages decrypt correctly and are ACKed at the ATT layer, but the fixture silently ignores them for
actual light output. All real control rides a **Telink manufacturer opcode `0x26`** carrying a
fixed **10-byte payload**:

```
p[0]      = checksum   (sum of p[1..9] & 0xFF)
p[1..8]   = command-specific data
p[9]      = command/type identifier
```

Observed commands:

| Function | Type byte | Payload notes |
|----------|-----------|---------------|
| Status request | `0x0e` | query fixture; fixture replies on `0x2ADE` |
| On / Off (sleep) | `0x8c` | power/sleep state |
| Brightness / intensity | `0x8f` | **0–1000** (tenths of a percent) |
| CCT | `0x82` | Kelvin (packed as telink CCT ≈ kelvin/10) + green–magenta offset (−10..+10) |
| HSI / colour | `0x81` | hue 0–360°, saturation 0–100%, intensity |

Documented literal frames from the doc:

- **Wake / On:** `8D 00 00 00 00 00 00 00 01 8C`
- **Sleep / Off:** `8C 00 00 00 00 00 00 00 00 8C`

Notably, the intensity range (**0–1000**) and the CCT-plus-GM shape are exactly the semantics this
repo's own [`CONTEXT.md`](../../CONTEXT.md) records for the Desktop Protocol (Intensity 0–1000, CCT in
Kelvin, GM alongside). That is independent corroboration that the same fixture-level model is being
addressed, just one layer lower.

Coverage vs. the ticket's three asks:

- **Sleep / on-off** — covered (`0x8c`).
- **Intensity 0–100%** — covered (`0x8f`, 0–1000 → divide by 10 for percent).
- **CCT (Kelvin)** — covered (`0x82`, with GM). Pano 120c range is 2300–10000 K
  ([amaran](https://amarancreators.com/pages/amaran-pano-120c)); nothing in the encoding suggests a
  problem spanning that range, but the exact telink-CCT mapping across the full range should be
  confirmed against a real Pano.

---

## 5. State notifications (externally-caused changes)

Yes. Data Out `0x2ADE` delivers notifications: Secure Network Beacons (for IV index) and Telink
**status frames**. The controller sends a `0x26/0x0e` status request after commands "so fixtures
broadcast their new state immediately," and `telink.ts` decodes status replies (type `0x02` = CCT
mode, `0x01` = HSI mode, power state from a status bit), returning `null` on bad checksum. So a fixture
changed by the onboard dial, the app, or another controller can in principle be observed — subject to
the single-central limit below (you must be the one connected to hear it).

---

## 6. Single-central limitation and prior controllers

Documented explicitly: **the amaran Desktop app holds an exclusive BLE connection**, so it "must not
be running" for the app-free controller to connect (`DIRECT-BLE-CONTROL.md`, TypeScript-solution
requirements). This is the standard GATT one-central-per-connection constraint via the proxy node.
There is no separate "release" command — you simply don't run a competing central. wesbos's ESP32
firmware exists precisely to be the single always-on central so Home Assistant can reach the mesh
without a Mac tying up the connection. For this project's Bridge, the implication is the same: the
Bridge and the amaran Desktop app cannot both hold the light at once.

---

## 7. Does this apply to the amaran Pano 120c?

**Model coverage in the source.** wesbos's published config names a "Key Light," "Back Light," and a
"Halo 100x" (a current c-series RGB fixture); the HA thread mentions P60c, MC, MC Pro, B7c. The Pano
120c is **not** named by anyone yet — no published capture or config specifically covers it.

**Why it is nonetheless expected to work:**

1. **Same ecosystem and transport.** The Pano 120c is controlled via the amaran mobile app and Sidus
   Link over **Bluetooth 5.0** ([Amazon listing](https://www.amazon.com/Amaran-Pano-120c-RGBWW-Video/dp/B0F62MNRZQ),
   [amaran](https://amarancreators.com/pages/amaran-pano-120c)) — the same Sidus Mesh that wesbos
   reversed. It is a standard BLE peripheral fixture, the newer generation, not an old mesh-only
   relay.
2. **Same app, same key source.** The Pano 120c is a current "c" fixture supported by the amaran
   Desktop app for Mac/Windows. Provisioning it in amaran Desktop puts its DeviceKey and mesh address
   into the same `amaran.db` that wesbos's setup reads. The owner already runs amaran Desktop on
   macOS, so the single hard prerequisite (key extraction) is already satisfied.
3. **Same fixture model.** The Telink `0x26` intensity (0–1000) and CCT+GM semantics line up exactly
   with the Pano 120c's advertised capabilities (0–100% dimming, 2300–10000 K, full-colour) and with
   this repo's own Desktop-Protocol model in `CONTEXT.md`.

**Why it is not yet certain:**

- No one has captured a Pano 120c on the wire. The `0x26` sub-encodings (exact CCT-to-telink mapping
  over 2300–10000 K, any Pano-specific fields, RGBWW/pixel extensions) are inferred, not verified, for
  this model.
- The Pano 120c is pixel-capable (RGBWW COB); pixel/effect control is out of scope for this ticket and
  entirely unverified, but sleep/intensity/CCT are the simple whole-fixture commands most likely to be
  identical across the generation.

---

## Verdict

**Protocol known — cite `wesbos/amaran-BLE-control`
(<https://github.com/wesbos/amaran-BLE-control>, `DIRECT-BLE-CONTROL.md`, `src/telink.ts`,
`src/mesh-controller.ts`), expected to apply to the Pano 120c** because it is a same-generation amaran
"c" fixture on the same standard BLE-Mesh-proxy Sidus transport (service `0x1828`, Telink opcode
`0x26`), provisioned and keyed by the same amaran Desktop app the owner already runs on macOS — which
is exactly where the required NetKey/AppKey/DeviceKey come from. All three required capabilities have
documented byte-level frames: sleep/on-off (`0x8c`), intensity 0–1000 (`0x8f`), and CCT+GM (`0x82`),
matching this repo's own Desktop-Protocol model.

**A BLE capture (ticket [#5](https://github.com/wilsonsilva/amaran/issues/5)) is still recommended —
as confirmation, not a blocker** — because no published capture covers the Pano 120c specifically, so
the exact `0x26` CCT mapping across 2300–10000 K and any Pano-specific payload fields should be
verified against the real fixture before the Bridge relies on them. The fastest concrete path: install
`wesbos/amaran-BLE-control`, run its setup against the owner's `amaran.db` with the Pano 120c already
provisioned in amaran Desktop, close amaran Desktop, and attempt on/off + intensity + CCT. If those
land, the protocol is confirmed for the Pano 120c and #5 narrows to only the CCT-range and any
colour/pixel edge cases.

### Open risks

- **Key extraction is mandatory and app-dependent.** Control needs keys from `amaran.db`; the light
  must first be provisioned by the amaran app. There is no app-free provisioning path in this prior
  art.
- **Single central.** Bridge and amaran Desktop cannot both hold the fixture; the Bridge must be the
  sole BLE central (mirrors wesbos's ESP32-as-bridge design).
- **Pano-specific encoding unverified.** CCT mapping over the full 2300–10000 K range and any
  RGBWW/pixel fields are inferred from other models, not captured on a Pano 120c.
- **Key rotation / firmware drift.** A Sidus firmware update could re-provision or rotate keys, or
  shift the Telink payloads; the extraction step would need re-running.
- **Provenance.** The documented keys/addresses are from wesbos's own mesh and are illustrative; every
  deployment derives its own from its own `amaran.db`.

## Sources

- `wesbos/amaran-BLE-control` — <https://github.com/wesbos/amaran-BLE-control>
  - `DIRECT-BLE-CONTROL.md` — <https://github.com/wesbos/amaran-BLE-control/blob/main/DIRECT-BLE-CONTROL.md>
  - `src/telink.ts` — <https://github.com/wesbos/amaran-BLE-control/blob/main/src/telink.ts>
  - `src/mesh-controller.ts` — <https://github.com/wesbos/amaran-BLE-control/blob/main/src/mesh-controller.ts>
  - `README.md` — <https://github.com/wesbos/amaran-BLE-control/blob/main/README.md>
- Home Assistant discussion #3086 (author's announcement) — <https://github.com/orgs/home-assistant/discussions/3086>
- `theontho/amaran-cli` (app-WebSocket + optional BLE daemon) — <https://github.com/theontho/amaran-cli>
- amaran Pano 120c product page (Bluetooth 5.0, Sidus Link, 2300–10000 K) — <https://amarancreators.com/pages/amaran-pano-120c>
- amaran Pano 120c listing (RGBWW, Sidus Link App / Bluetooth) — <https://www.amazon.com/Amaran-Pano-120c-RGBWW-Video/dp/B0F62MNRZQ>
- Newsshooter, amaran Pano 60c/120c launch (2025 generation) — <https://www.newsshooter.com/2025/04/03/amaran-pano-60c-120c-led-panel-lights/>
