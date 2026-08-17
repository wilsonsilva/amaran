# Context

Glossary of the domain language for this project. Terms come from the amaran Controller plugin's protocol and the lighting domain; use them consistently in issues, specs, and code.

## Terms

- **Bridge** — the custom solution this project is charting: the local service that replaces the amaran Desktop app, serving the Desktop Protocol to the Stream Deck plugin and controlling the light.
- **Desktop Protocol** — the JSON-over-WebSocket protocol the Stream Deck plugin speaks to the amaran Desktop app (and therefore to the Bridge). Versioned; v0 is legacy, v2 is current.
- **Node** — anything addressable by the Desktop Protocol via a `node_id`: a device or a scene.
- **Fixture** — a single physical light (the amaran Pano 120c is one fixture).
- **Group** — a collection of fixtures addressed as one node.
- **Scene** — a saved arrangement of node states, addressable as a node.
- **Sleep** — the protocol's term for a light being switched off while still reachable. "On/Off" on the Stream Deck maps to sleep state, not power loss.
- **Intensity** — brightness. The protocol carries it as 0–1000 (tenths of a percent); the Stream Deck UI shows 0–100%.
- **CCT** — correlated color temperature, in Kelvin. Each fixture reports its supported range via its node config.
- **GM** — green–magenta shift, an adjustment alongside CCT.
- **HSI** — hue / saturation / intensity color mode.
- **Node Config** — a node's capability sheet: which modes it supports (CCT, HSI, RGB…) and their ranges.
- **Quickshot** — a desktop-app-owned shortcut that applies a saved look; not tied to a single node.
- **Preset** — a desktop-app-owned saved state applied to a specific node.
- **Property Inspector** — the Stream Deck configuration UI for a button; it enumerates nodes and settings through the same Desktop Protocol, proxied via the plugin.
- **Sidus** — Aputure/amaran's Bluetooth LE ecosystem (Sidus Link); the presumed transport between the Desktop app and the fixture.
