# Mesh key extraction from the amaran Desktop app

Resolves ticket [#10](https://github.com/wilsonsilva/amaran/issues/10). Confirmed end-to-end on the owner's machine and light on 2026-08-17.

## Where the credentials live

The amaran Desktop app persists its provisioned mesh state in a per-install SQLite database:

```
~/Library/Application Support/amaran Desktop/<install-id>_secure_id/amaran.db
```

On this machine `<install-id>` is `80394019`. The `_secure_id` suffix and the numeric prefix are install-specific — discover the path rather than hardcoding it.

This database is the source of the BLE Mesh credentials (NetKey / AppKey / DeviceKey) and the fixture inventory. It only contains a fixture's keys **after the amaran Desktop app has provisioned that fixture**, so the app must have paired the light at least once. The keys are secrets — this repo records only *where* they are, never their values.

## Extraction procedure (verified)

The reference implementation `wesbos/amaran-BLE-control` ships a setup command that reads `amaran.db` directly and emits a `lights.json`. Running it here:

- Auto-located the database at the path above.
- Enumerated **1 fixture: Pano 120c, mesh unicast address 2, MAC `A4:C1:38:52:AF:12`**.
- Wrote `lights.json` (in that repo's checkout, not this one), designating the Pano 120c as the BLE **relay hub** — the single proxy node the Mac connects to.

For the Bridge, the extraction logic (which `amaran.db` tables/columns hold the keys and how they map to a fixture) should be reimplemented or vendored from that tool's DB reader; the artifact `lights.json` proves the data is present and readable.

## Facts the BLE spike (#7) and architecture (#8) must absorb

- **Mesh address 2** identifies the Pano 120c within the mesh; the `0x26` command frames are addressed to it.
- **The MAC `A4:C1:38:52:AF:12` comes from the database, not from a BLE scan.** macOS/CoreBluetooth (and therefore `@stoprocent/noble`) exposes *host-local peripheral UUIDs*, not MAC addresses, to a central. The spike must bridge that gap — scan and match by advertised name / service UUID (`0x1828`) and the mesh proxy data, then correlate to the db entry — it cannot connect to a raw MAC directly.
- **Single relay hub**: the Mac connects to the one proxy node (the Pano itself here); with a lone fixture there is no relay indirection to worry about.
