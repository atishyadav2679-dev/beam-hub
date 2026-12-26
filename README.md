# BEAM HUB — Interest-Aware Content Relay

Zero-backend, smartphone-first sci-fi web app (PWA) for beaming tagged links, YouTube videos, shopping items, and media to matching phones or tablets in real time.

## Features

- **Commander Deck** — Paste any URL (auto-detected as `[VIDEO]`, `[ITEM]`, `[MEDIA]`, or `[LINK]`), add optional title/note/tags, see matching nodes light up in real time, then tap `BEAM MATCH`, `BROADCAST ALL`, or per-node `BEAM`. Includes **Sector Stream** history with live `ACK ×N` delivery receipts.
- **Receiver HUD** — Quick callsign + opt-in interest tag onboarding. Incoming matching drops slide in as glowing cards with inline previews, `OPEN LINK ↗`, `COPY`, sound/haptic alerts, and a `FILTERED` peek toggle.
- **Room Sync & QR Join** — Auto-generated scannable QR code + shareable link (`?room=CODE&mode=receiver&sync=ntfy`). Works with:
  - **RELAY (`ntfy.sh`)**: Live WebSocket + automatic catch-up polling when phones wake from sleep (zero server setup).
  - **LOCAL**: `BroadcastChannel` + `localStorage` fallback for instant offline same-browser tab sync.
  - **CUSTOM**: Connect your own `ws://` or `wss://` JSON broadcast relay.
- **Installable PWA + Android Share Target** — Includes `manifest.json`, `sw.js` offline shell cache, and `share_target` so sharing a link from YouTube/Amazon/Chrome opens directly in the Beam Bar.

## Quick Start

1. Open the hosted `https://` URL on your phone (**Commander**).
2. Tap **Room Sync** to view your Room Code and **QR Code**.
3. Scan the QR code with a second phone/tablet (or tap **SHARE ↗** / **COPY LINK**).
4. On the second device, pick a nickname, toggle interest tags (e.g. `#youtube`, `#tech`, `#deals`), and tap **LOCK IN & ANNOUNCE NODE**.
5. Beam a link from **Commander** — only matching receivers light up and chime!

## Privacy Note

In `RELAY` mode, messages travel over the free public `ntfy.sh` relay using a topic hashed from your Room Code and optional Room Key. Do **not** beam passwords, private tokens, or sensitive links.
