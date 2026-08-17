# BLE from a Bun service on macOS

**Ticket:** [#4 — Establish how a Bun service on macOS can speak Bluetooth LE](https://github.com/wilsonsilva/amaran/issues/4)
**Date:** 2026-08-17
**Test bench:** Bun 1.3.14, macOS 26.6.1 (Darwin 25, arm64, MacBookPro18,2), Node v26.7.0 for control runs, Swift 6.3.3 toolchain present.

## Question

The Bridge is a TypeScript service on Bun that must act as a BLE **central** — scan, connect, write characteristics, subscribe to notifications — headless, as a launchd agent, no GUI. What are the viable ways to do that on modern macOS, and what does the permission story look like?

## TL;DR

- **Recommended:** `@stoprocent/noble` (actively maintained noble fork, NAPI-based). Its native macOS binding **loads and initializes under Bun 1.3.14 today** — verified empirically on this machine.
- **Fallback:** a small **Swift sidecar** using CoreBluetooth directly, speaking JSON-lines over stdio to the Bun process. It also has the *cleanest* permission story, because it can carry its own `NSBluetoothAlwaysUsageDescription` and a stable code-signing identity.
- **Disqualified:** `node-ble` (BlueZ/D-Bus, Linux-only) and raw `bun:ffi` into CoreBluetooth (delegate/callback model + experimental FFI = poor fit).
- **Non-negotiable constraint for the architecture:** the Bridge must run as a **per-user LaunchAgent**, never a LaunchDaemon — Apple confirms there is no way to grant the Bluetooth TCC privilege to a daemon on modern macOS.

## Empirical results (this machine)

All three npm candidates were installed with `bun add`, native postinstalls run (`bun pm trust --all` — all four lifecycle scripts, including `node-gyp-build` and cmake-js/pkg-prebuilds, completed cleanly under Bun), then loaded under Bun 1.3.14:

| Package | Version | Native tech | Loads under Bun? | Then |
|---|---|---|---|---|
| `@abandonware/noble` | 1.9.2-26 | node-addon-api ^8.3, darwin prebuild | **Yes** (`state: unknown` reported) | SIGABRT — TCC, see below |
| `@stoprocent/noble` | 2.7.1 | node-addon-api ^8.1, `darwin-x64+arm64` prebuild | **Yes** (`state: unknown` reported) | SIGABRT — TCC |
| `webbluetooth` | 3.7.0 | SimpleBLE 0.6.1 via NAPI, `simpleble-darwin-arm64` prebuild | **Yes** (module loads; crash only on `getAvailability()`) | SIGABRT — TCC |

The SIGABRT is **not a Bun defect**: Node v26 aborts identically (exit 134 in both runtimes), and the crash report says it plainly:

```
"procName": "bun",
"responsibleProc": "stable",            // the Warp terminal hosting this shell
"exception": {"type":"EXC_CRASH","signal":"SIGABRT"},
...
TCC_CRASHING_DUE_TO_PRIVACY_VIOLATION
```

macOS killed the process because the **responsible process** (the terminal) has no Bluetooth TCC grant. The NAPI bindings themselves loaded and began CoreBluetooth init under Bun without complaint. This matches the noble README's documented macOS behaviour ("Abort trap: 6" until the terminal is added to the Bluetooth privacy list).

**Caveat honestly stated:** because this machine's terminal lacks the grant, a full scan→connect→notify soak under Bun could not be completed here. Binding load, module init, and `stateChange` wiring were verified; sustained event delivery through `napi_threadsafe_function` under Bun is the one thing that still needs a 5-minute verification on a machine/terminal with the Bluetooth grant. Treat that as the first task of the implementation ticket.

## Option analysis

### 1. `@abandonware/noble` — works, but the fork is winding down

- On macOS, noble does **not** use the V8/NAN-based `bluetooth-hci-socket` path (that is Linux/HCI only — and it *is* broken under Bun, per [oven-sh/bun#20110](https://github.com/oven-sh/bun/issues/20110), where a Bun contributor confirms it uses raw V8 APIs Bun supports poorly, tracked in [oven-sh/bun#4290](https://github.com/oven-sh/bun/issues/4290)). The macOS binding is a **node-addon-api (NAPI)** module over CoreBluetooth, which is exactly the interface Bun supports well — and it loaded fine in the test above.
- Maintenance: last npm publish **2025-02-09**; downstream projects are actively migrating off it because it fails to build against current Node ([ioBroker.ble#870 — "Switch to @stoprocent/noble — abandonware fork does not build with nodejs23"](https://github.com/AlCalzone/ioBroker.ble/issues/870)).
- macOS quirks (apply to every CoreBluetooth-based option): `peripheral.address` is `''` until previously connected (often forever); peripherals are identified by **CoreBluetooth-assigned UUIDs that are local to this Mac**, not MAC addresses. Xcode/CLT required to build from source.

**Verdict:** viable today, wrong horse for a new project.

### 2. `@stoprocent/noble` — recommended

- Same noble API surface (drop-in for `@abandonware/noble` in central role), same NAPI/node-addon-api macOS binding ("fixed and optimized native bindings for macOS" per the [README](https://github.com/stoprocent/noble)), plus `discoverAsync()` async-generator scanning and full TypeScript definitions.
- Maintenance: last publish **2026-08-04** (two weeks ago); the issue tracker shows deep, active triage (dozens of detailed HCI/connection-path bugs found and fixed through 2026). The community discussion is to deprecate abandonware **in favour of** this fork.
- Loads and initializes under Bun 1.3.14 (verified above). Ships a fat `darwin-x64+arm64` prebuild, so no compile at install time.
- Risks: single-maintainer project (71 stars); no explicit Bun support statement — we are relying on Bun's Node-API layer, which is broadly compatible (Bun implements the overwhelming majority of Node-API, and NAPI is Bun's own recommended native-addon route) but not formally guaranteed for this package.

**Verdict:** primary choice. Wrap it behind a small `BleTransport` interface so it can be swapped without touching domain logic.

### 3. `webbluetooth` (SimpleBLE-based) — credible second-string

- [thegecko/webbluetooth](https://github.com/thegecko/webbluetooth) v3.7.0 implements the Web Bluetooth API over **SimpleBLE 0.6.1 (MIT-licensed at this pin)** with NAPI prebuilds for darwin-arm64/x64. Loads under Bun (verified). Actively maintained (last publish 2026-04).
- Downsides for a bridge daemon: the Web Bluetooth `requestDevice()` model (device-picker semantics, filter-first discovery) is a clumsier fit than noble's event-stream scanning for a long-lived reconnecting service; and upstream SimpleBLE has moved to **GPLv3 (v5) and then BUSL-1.1 (v6)**, so the MIT-pinned 0.6.1 vendored copy is a frozen snapshot — future upgrades have license implications.
- Note: Bun has an open feature request for built-in Web Bluetooth ([oven-sh/bun#11342](https://github.com/oven-sh/bun/issues/11342)) — nothing shipped; don't wait for it.

**Verdict:** keep as the npm-level fallback if a stoprocent-specific defect appears; not primary.

### 4. `node-ble` — disqualified

Pure-JS over **BlueZ via D-Bus**. There is no BlueZ or D-Bus on macOS. Linux-only; irrelevant here (last publish 2025-01 besides).

### 5. `bun:ffi` straight into CoreBluetooth — disqualified as a plan, honest cost estimate

CoreBluetooth is an Objective-C, delegate-driven API: every result (state change, discovery, connect, characteristic value) arrives as a delegate callback on a dispatch-queue thread. Driving it from `bun:ffi` realistically means:

1. Writing an ObjC/Swift **shim dylib with a C ABI** that owns the `CBCentralManager`, implements the delegates, and forwards events through C function pointers — i.e. you are already writing the native Bluetooth layer yourself (~500–1000 lines plus lifetime management for peripherals/characteristics).
2. Crossing threads back into JS via `JSCallback` with `threadsafe: true`, which Bun's own docs mark **experimental**, inside a module (`bun:ffi`) whose docs say *"experimental, with known bugs and limitations. Do not rely on it in production."*

If we are writing that shim anyway, packaging it as a **NAPI addon** (Bun's recommended stable native path) or as a **sidecar process** is strictly better. FFI-direct has the highest effort *and* the weakest stability guarantees of every option. Rejected.

### 6. Swift sidecar over JSON-lines stdio — the fallback, and it's a good one

A single-file Swift CLI (`CBCentralManager` + delegates, `readLine()` loop, JSON-lines protocol: `scan`, `connect`, `write`, `subscribe` in; `advertisement`, `connected`, `notification`, `error` out), spawned by Bun with `Bun.spawn` and supervised like any child process.

- **Toolchain:** already present — Swift 6.3.3 ships with the Xcode Command Line Tools on the bench machine; `swiftc main.swift -o amaran-ble-sidecar` is the whole build. No Xcode project, no SPM needed (SPM optional for tests).
- **Effort:** a few hundred lines; CoreBluetooth's async model maps 1:1 onto a JSON event stream. No NAPI, no FFI, no thread-marshaling in JS.
- **Permissions (its killer feature):** the sidecar can embed its own Info.plist (`-Xlinker -sectcreate -Xlinker __TEXT -Xlinker __info_plist -Xlinker Info.plist`) carrying `NSBluetoothAlwaysUsageDescription`, so TCC has a usage string to show, and can be signed with a **stable identity** so the grant persists (see below).
- **Costs:** process supervision, protocol versioning, and a second language in the repo. All bounded.

## The macOS permission story (applies to every option)

- The privilege is **`kTCCServiceBluetoothAlways`** (System Settings → Privacy & Security → Bluetooth). Without it, any process touching CoreBluetooth is killed: SIGABRT with `TCC_CRASHING_DUE_TO_PRIVACY_VIOLATION` (reproduced twice on this machine, under both Bun and Node).
- **Attribution goes to the *responsible process*, not the binary.** A CLI launched from a terminal inherits/attributes to the terminal app — the fix during development is to grant Bluetooth to Terminal/iTerm/Warp itself ([Apple forum 675773](https://developer.apple.com/forums/thread/675773), and the noble README says the same). Observed pitfall: neither Warp nor even Apple's Terminal.app carries `NSBluetoothAlwaysUsageDescription` in its Info.plist, so depending on macOS version you may get a **kill instead of a prompt** — the reliable path is to add the terminal (or binary) manually in the Bluetooth privacy pane rather than count on a prompt appearing.
- **LaunchAgent vs LaunchDaemon — decisive:**
  - A **per-user LaunchAgent** (runs in the logged-in user's Aqua session) is its own responsible process and *can* hold the Bluetooth grant; field reports confirm launch agents keep working on Ventura/Sonoma where daemons broke ([Apple forum 738748](https://developer.apple.com/forums/thread/738748)).
  - A **LaunchDaemon (root)** cannot be granted Bluetooth at all: Apple DTS (Quinn) states *"there's no way for the user to grant the Bluetooth TCC privilege to your daemon"* on modern systems ([Apple forum 741245](https://developer.apple.com/forums/thread/741245); open enhancement request FB13370068). There is also no MDM/`tccutil` write path — `tccutil` only resets, and the TCC.db is SIP-protected.
  - Consequence: the Bridge is a **LaunchAgent**, starts at login, and BLE is only available while a user session exists. That is fine for a Stream Deck companion; it must be stated in the ADR.
- **Unsigned/ad-hoc binaries:** TCC identifies grantees by their code-signing designated requirement. The Homebrew `bun` binary is Developer-ID signed (identifier `bun`, team `7FRXF46ZSN` — from the crash report), so a grant made to `bun` survives upgrades — with the side effect that *every* Bun script on the machine inherits Bluetooth. An **ad-hoc-signed** Swift sidecar is identified by cdhash, i.e. **every rebuild invalidates the grant** — sign the sidecar with a stable identity (Apple Development or a self-signed codesigning cert is enough for a personal machine; no special entitlement is needed for CoreBluetooth on macOS, only the TCC grant + usage description).
- **Granting for headless operation, concretely:** run the binary once from a granted terminal (or add it via the Bluetooth pane's “+” picker), confirm it reaches `poweredOn`, then install the LaunchAgent plist pointing at the *same signed binary path*. The grant is per-user, matching the LaunchAgent scope.

## Facts ticket #8 (architecture) must absorb

1. **No MAC addresses on macOS.** CoreBluetooth exposes per-Mac random UUIDs; `address` is usually `''`. The Bridge must identify amaran lights by advertised **name / manufacturer data / service UUIDs**, and any persisted device identity (config, pairing store) must treat the UUID as **host-local**, not portable between machines.
2. **Bridge = per-user LaunchAgent**, never a daemon; BLE dies with the login session. Document the grant procedure in setup docs.
3. **Put BLE behind a `BleTransport` port.** Primary adapter: `@stoprocent/noble` in-process. Fallback adapter: Swift sidecar over JSON-lines stdio. The escape hatch stays cheap only if the interface exists from day one.
4. **First implementation task:** on a Bluetooth-granted terminal, run a 5-minute Bun scan/connect/notify soak with `@stoprocent/noble` to confirm sustained `napi_threadsafe_function` event delivery under Bun. If it misbehaves, flip to the sidecar without ceremony.
5. **Pin versions:** `@stoprocent/noble` is a one-maintainer project; pin and review upgrades. If `webbluetooth` is ever promoted, stay on the v3 line (SimpleBLE 0.6.1, MIT) — newer SimpleBLE lines are GPLv3/BUSL.
6. Native postinstalls are blocked by default under Bun — CI and setup scripts need `trustedDependencies` in package.json (or `bun pm trust`) for the noble packages.

## Recommendation

**Primary: `@stoprocent/noble` on Bun, in-process.** Actively maintained, NAPI-based (the native-addon interface Bun explicitly supports and recommends), empirically loads and initializes under Bun 1.3.14 on the exact target OS, richest central API for a reconnecting daemon.

**Fallback: Swift CoreBluetooth sidecar speaking JSON-lines over stdio.** Bounded effort (a few hundred lines, `swiftc` one-liner build), zero runtime-compat risk, and the best-behaved TCC story (own usage description, stable signing identity). Trigger for switching: any Bun/NAPI instability in the soak test, or a noble regression we can't fix upstream.

Not chosen: `webbluetooth` (fine, but clumsier API and SimpleBLE license drift — reserve as npm-level plan B), `node-ble` (BlueZ-only), `bun:ffi` into CoreBluetooth (experimental FFI + delegate marshaling = highest effort, lowest stability).

## Sources

- Empirical: install/load/crash tests on Bun 1.3.14 vs Node 26.7.0, macOS 26.6.1, 2026-08-17 (crash reports in `~/Library/Logs/DiagnosticReports`, `TCC_CRASHING_DUE_TO_PRIVACY_VIOLATION`).
- [oven-sh/bun#20110 — Bluetooth HCI Socket Error](https://github.com/oven-sh/bun/issues/20110) (V8-API addon limitation, macOS path unaffected) and [oven-sh/bun#4290 — V8 C++ API tracking](https://github.com/oven-sh/bun/issues/4290)
- [oven-sh/bun#11342 — Web Bluetooth API feature request](https://github.com/oven-sh/bun/issues/11342)
- [Bun FFI docs](https://bun.com/docs/api/ffi) ("experimental… do not rely on it in production"; `JSCallback` `threadsafe` experimental)
- [stoprocent/noble](https://github.com/stoprocent/noble) (README, issue tracker; npm publish 2026-08-04)
- [@abandonware/noble on npm](https://www.npmjs.com/package/@abandonware/noble) (last publish 2025-02-09; macOS quirks in README)
- [AlCalzone/ioBroker.ble#870 — switch to @stoprocent/noble](https://github.com/AlCalzone/ioBroker.ble/issues/870)
- [thegecko/webbluetooth](https://github.com/thegecko/webbluetooth) (SimpleBLE version/license matrix)
- [Apple Developer Forums 675773 — CLI vs Core Bluetooth permissions](https://developer.apple.com/forums/thread/675773) (terminal attribution)
- [Apple Developer Forums 738748 — daemon vs launch agent on Sonoma](https://developer.apple.com/forums/thread/738748)
- [Apple Developer Forums 741245 — Quinn: no Bluetooth TCC grant path for daemons](https://developer.apple.com/forums/thread/741245) (FB13370068)
