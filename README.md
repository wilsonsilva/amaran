# amaran

A fast, headless replacement for the amaran Desktop app's Stream Deck bridge.

The official [amaran Controller Stream Deck plugin](https://marketplace.elgato.com/product/amaran-controller) doesn't talk to lights directly — it connects to a local WebSocket server (`ws://127.0.0.1:33782/ws`) hosted by the amaran Desktop app, which in turn controls the fixtures over Bluetooth LE. The desktop app is slow and unresponsive; this project replaces it with a lightweight background service that speaks the same WebSocket protocol to the unmodified plugin and drives the light (an amaran Pano 120c) directly.

## Status

Planning. The route is being charted as a [wayfinder map](../../issues) — see the issue labelled `wayfinder:map` for the current state of decisions.

## Toolchain

- [Bun](https://bun.sh) + TypeScript
- Tool versions managed with [mise](https://mise.jdx.dev) — run `mise install`

## Repository notes

The vendor plugin (`com.amarancreators.controller.sdPlugin/`) is kept locally as a protocol reference but is **not tracked** — it's amaran's proprietary code and doesn't belong in this repository.

## License

[MIT](LICENSE)
