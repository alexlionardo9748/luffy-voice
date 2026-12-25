# Merno ⛵

Cozy, high-quality **voice calls + screen sharing + crew chat** for friends. One
Node.js process, one package, no accounts, no database. Audio and screen video
travel peer-to-peer over WebRTC; the server only handles room membership,
signaling, and ephemeral chat relay.

## Features

- **Named rooms** — type any room name, share the invite link, done.
- **Crystal voice** — echo cancellation, noise suppression, and automatic input
  sensitivity, all toggleable from your own card.
- **Mic boost** — a live 100–400% input gain with a compressor and limiter on
  your own card. Lift quiet or far-away speech without clipping; the setting is
  remembered per browser.
- **Screen sharing** — up to 1080p60 with optional system/tab audio.
- **Stream quality control** — independent **resolution** (480p / 720p / 1080p)
  and **frame rate** (30 / 60 fps) pickers, plus a **Low data** bitrate mode and
  a **Voice only** option. The estimated data use is shown in the picker, the
  choice is remembered, and changes apply mid-call.
- **Independent volume controls** — separate volume sliders (up to **200%**
  with an extra Web Audio loudness stage) and mute buttons for each friend's
  microphone *and* their incoming screen-share audio.
- **Crew chat** — text, emoji, and picture messages with inline previews, a
  fullscreen lightbox, drag-and-drop, and clipboard paste. Pictures are
  downscaled in the browser before sending.
- **Talk detection** — live level meters and a glowing ring around whoever is speaking.
- **Robust reconnects** — Socket.IO reconnect + automatic room re-join and peer re-linking.
- **Privacy first** — no recording, no analytics, no third-party fonts or scripts.
  Chat is relayed in memory and disappears when everyone leaves.
- **Mobile friendly** — responsive layout, touch targets, fullscreen screen view,
  and the chat opens as a bottom sheet on small screens.
- **Music bot** — play YouTube links or search for music names directly in the call.
- **Data saver mode** — default low-data mode for reduced internet consumption.

## Requirements

- Node.js **18.17+** (Node 20 or 22 recommended)
- A modern browser with WebRTC
- **HTTPS** in production. Browsers only allow microphone and screen capture on
  `https://` origins (or `http://localhost`).

## Run locally

```bash
npm install
npm start
```

Open <http://localhost:3000>, enter a name + room, and join. To test with
yourself, open a second tab (or a second browser profile) and join the same room.

Development mode with auto-restart:

```bash
npm run dev
```

## Production

```bash
NODE_ENV=production PORT=3000 npm start
```

Put the app behind a TLS-terminating reverse proxy (Caddy, Nginx, Cloudflare
Tunnel, etc.). WebSocket upgrade requests for `/socket.io/` must be forwarded.

### STUN / TURN

The app works on the same LAN or on friendly networks with the default public
STUN servers. For reliable calls across restrictive NATs/firewalls **you should
run a TURN server** (e.g. [coturn](https://github.com/coturn/coturn)).

Configuration is read from environment variables:

| Variable | Purpose |
| --- | --- |
| `PORT` | HTTP port (default `3000`) |
| `HOST` | Bind address (default `0.0.0.0`) |
| `MAX_ROOM_PEERS` | Mesh size limit, `2`–`12` (default `8`) |
| `DEFAULT_QUALITY` | Starting quality: `voice`, old aliases (`saver`, `low`, `medium`, `high`), or `480p30` / `720p60` / `1080p30-low` style ids (default `saver`) |
| `STUN_URLS` | Comma-separated STUN URLs |
| `TURN_URLS` | Comma-separated TURN URLs, e.g. `turn:turn.example.com:3478` |
| `TURN_USERNAME` / `TURN_CREDENTIAL` | Static TURN credentials |
| `TURN_SECRET` | coturn REST secret → generates **short-lived** credentials |
| `TURN_TTL` | Lifetime of ephemeral TURN credentials in seconds (default `3600`) |
| `ICE_SERVERS_JSON` | Full JSON array override for `iceServers` |

Example with coturn ephemeral credentials:

```bash
TURN_URLS=turn:turn.example.com:3478?transport=udp,turns:turn.example.com:5349?transport=tcp \
TURN_SECRET=super-secret \
NODE_ENV=production \
npm start
```

The browser fetches `/config.json` (never cached) to get the current ICE config.
TURN credentials are intentionally exposed to clients — that is how WebRTC works.
Use short-lived credentials in production and make sure your TURN server is
rate-limited.

## How it works

```
Browser A ──┐                        ┌── Browser B
            │  Socket.IO signaling   │
            └──────► server.js ◄─────┘
   │                                    │
   └──────── WebRTC media (P2P) ────────┘
```

- Mesh topology: each participant connects directly to every other participant.
- Each peer connection has **three pre-negotiated transceivers**: mic audio,
  screen video, and screen/system audio. Switching screen sharing on or off uses
  `RTCRtpSender.replaceTrack()` — no renegotiation, no glare.
- The newest participant always creates the offers; existing participants answer.

Keep rooms small (≤ 8 people) — mesh upload bandwidth grows linearly.

## Data usage & stream quality

Media is peer-to-peer, so the server only relays small signaling messages.
Signaling is typically **a few KB per minute**, and that is the part that can
truthfully be called "a few kilobytes". Live voice itself cannot: the Opus
codec needs roughly 16–48 kbps, so even the leanest voice-only call is around
**0.1 MB per minute** (often less while people are quiet, thanks to Opus DTX).

The quality picker controls the media ceilings for both voice and screen video.
Choose a resolution and frame rate independently, then optionally enable
**Low data**. Low data keeps the same resolution and frame rate but uses a much
tighter bitrate ceiling (and a smaller microphone bitrate), so motion may look
softer.

| Resolution | FPS | Screen ceiling (normal / low data) | Approx. outbound (normal / low data) |
| --- | --- | --- | --- |
| **Voice only** | — | off | ~0.12 MB/min |
| **480p** | 30 | 300 kbps / 90 kbps | ~2.7 / ~0.95 MB/min |
| **480p** | 60 | 500 kbps / 150 kbps | ~4.2 / ~1.4 MB/min |
| **720p** | 30 | 900 kbps / 270 kbps | ~7.2 / ~2.3 MB/min |
| **720p** | 60 | 1.5 Mbps / 450 kbps | ~11.7 / ~3.6 MB/min |
| **1080p** | 30 | 1.8 Mbps / 540 kbps | ~14.0 / ~4.3 MB/min |
| **1080p** | 60 | 3 Mbps / 900 kbps | ~23.0 / ~7.0 MB/min |

These are ceilings for one outgoing stream; a quiet room or a mostly static
screen uses less. In a 1:1 call you also receive roughly one stream from the
other person, so device-wide usage is about double the table. Use **Voice
only** when you need the absolute minimum: it disables screen sharing and
deactivates idle senders, and Opus DTX stops packets entirely during silence.
**480p at 30 fps with Low data** is the recommended default on metered
connections (under ~1 MB/min outbound).

Set the starting quality with the `DEFAULT_QUALITY` environment variable. It
accepts `voice`, the old preset aliases (`saver`, `low`, `medium`, `high`), or a
direct id such as `480p30`, `720p60`, or `1080p30-low`. Each browser remembers
its own choice in `localStorage`, and the in-call picker applies changes live
without renegotiating the connection.

### Microphone boost

The **Mic boost** slider on your own call card runs the outgoing microphone
through a high-pass filter, compressor, gain stage, and limiter:

- **100%** keeps the natural input level.
- **150%** is the default and adds about 3.5 dB of gain.
- **400%** adds about 12 dB; the compressor and limiter keep peaks from
  clipping, but the microphone will also pick up more room noise.

Below the slider, two toggles control the browser's own input processing:

- **Auto input sensitivity** (automatic gain control) lets the browser adjust
  microphone sensitivity for you — turn it off if you prefer to set levels
  manually with the boost slider.
- **Echo cancellation** removes the sound coming out of your speakers — turn it
  off only when everyone is wearing headphones and you notice it dulling your
  voice. Turning a toggle off live re-tunes (or re-captures) the microphone.

Both choices are saved in `localStorage`.

The compressor and limiter in the boost chain run after the browser's own
processing. Use headphones if you hear feedback, and watch your own level meter
while adjusting the slider.

### Loudness boost

Browsers cap a media element's volume at 100%. Every friend's **voice** and
**screen audio** slider can be pushed to **200%**; above 100% the app routes
that stream through a Web Audio gain stage, so quiet friends or quiet screen
shares can be made genuinely louder without touching your system mixer. If a
browser can't provide gain nodes, the slider falls back to the usual 0–100%.

## HTTP endpoints

- `GET /` — the app
- `GET /healthz` — health/uptime/room count (handy for load balancers)
- `GET /config.json` — ICE server configuration + default quality for the browser
- `GET /socket.io/…` — Socket.IO signaling (WebSocket + polling fallback)

## Security notes

- Strict CSP, `X-Frame-Options: DENY`, `nosniff`, restrictive Permissions-Policy.
- Room names and display names are sanitized and length-limited server-side.
- Signaling payloads (SDP/ICE) are validated and only relayed to peers in the
  same room.
- Chat messages are length-limited and rate-limited per socket. Pictures must be
  PNG/JPEG/GIF/WebP data URLs under 3 MB whose bytes match the claimed type.
- Audio/video never touches the server; a TURN server only relays encrypted
  packets. Chat text and pictures are relayed through the signaling server in
  memory and are never written to disk.

## License

MIT — sail freely.
