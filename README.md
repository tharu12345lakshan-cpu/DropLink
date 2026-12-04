# DropLink

**Transfer Anything. Anywhere.**

DropLink is a full-stack web app for sending files between computers, phones and tablets — PC → phone, phone → PC, PC → PC, phone → phone — with **no account, no login and no app to install**. Devices pair with a **QR code**, a **6-character pairing code** or a **temporary link**, and files travel over an **encrypted WebRTC DataChannel** directly between the devices. The server only introduces the two devices to each other; it never receives or stores file contents.

---

## Contents

1. [Features](#features)
2. [Screenshots](#screenshots)
3. [Technology stack](#technology-stack)
4. [Architecture](#architecture)
5. [Project structure](#project-structure)
6. [Requirements](#requirements)
7. [Local installation](#local-installation)
8. [Environment variables](#environment-variables)
9. [How the WebRTC transfer works](#how-the-webrtc-transfer-works)
10. [STUN and TURN setup](#stun-and-turn-setup)
11. [Publish to GitHub](#publish-to-github)
12. [Deploy the backend on Render](#deploy-the-backend-on-render)
13. [Deploy the frontend on Vercel](#deploy-the-frontend-on-vercel)
14. [Custom domain](#custom-domain)
15. [Optional: local LAN deployment](#optional-local-lan-deployment)
16. [Testing](#testing)
17. [Security notes](#security-notes)
18. [Browser compatibility](#browser-compatibility)
19. [Known limitations](#known-limitations)
20. [Troubleshooting](#troubleshooting)
21. [Scaling beyond one server instance](#scaling-beyond-one-server-instance)
22. [Possible future features](#possible-future-features)

---

## Features

**Pairing**
- QR code containing a standard `https://` link — scan it with a normal phone camera, no app.
- 6-character pairing code (no look-alike characters: no 0/O, 1/I/L).
- Copyable temporary link (and native **Share** on phones).
- Rooms use a cryptographically random 128-bit room ID + 192-bit access token, expire automatically (QR expiry countdown shown), and admit **exactly two devices**.

**Transfer**
- Real peer-to-peer transfer over `RTCDataChannel`; Socket.IO is used only for signaling.
- Any file type, multiple files, both directions once connected.
- Receiver **must approve** every incoming batch (Accept / Decline).
- Chunked streaming with **backpressure** (`bufferedAmount` / `bufferedAmountLowThreshold`) and receiver acknowledgements; files are read in 1 MiB slices, never loaded whole.
- Live **progress %, speed, time remaining** from real byte counters.
- Cancel from either side; incomplete transfers are detected (byte count check).
- Saving: **File System Access API** "save to folder" (Chrome/Edge desktop), **Origin Private File System** streaming (most modern browsers), or **Blob** download fallback.
- Connection path detection: **Local network · direct**, **Internet · direct P2P**, or **TURN relay**, plus transport and round-trip time.
- Automatic reconnection: network blips and page reloads rejoin the same session (60 s grace period by default).

**App**
- Home, Send, Receive, Transfers dashboard, Settings.
- Light / dark / system theme, device name, default link expiry, local transfer history (metadata only) with "clear".
- Toasts, confirmation dialogs, empty/loading/error states, keyboard and screen-reader support, mobile-first layout without horizontal scrolling.

---

## Screenshots

Captured from a local development run (headless Chrome).

| Home | Send — QR, code & link |
| --- | --- |
| ![Home page](docs/screenshots/home.png) | ![Send page with QR code](docs/screenshots/send-qr.png) |

| Transfers dashboard (desktop) | Settings (dark theme) |
| --- | --- |
| ![Transfers dashboard](docs/screenshots/transfers-desktop.png) | ![Settings dark](docs/screenshots/settings-dark.png) |

| Incoming files approval (phone) | Transfers (phone) |
| --- | --- |
| <img src="docs/screenshots/incoming-mobile.png" width="300" alt="Incoming files dialog on a phone"> | <img src="docs/screenshots/transfers-mobile.png" width="300" alt="Transfers on a phone"> |

> **Placeholder:** add photos/screenshots from real phones here after your own device testing (e.g. `docs/screenshots/iphone-receive.png`).

---

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML5, CSS3 (custom design system), vanilla JavaScript (ES2022 modules), Vite |
| Icons / fonts | Lucide (tree-shaken SVG), Inter Variable (self-hosted via Fontsource) |
| QR codes | `qrcode` |
| Signaling | Node.js, Express 5, Socket.IO 4 |
| Security middleware | Helmet, CORS, express-rate-limit, custom Socket.IO rate limits |
| Transfer | WebRTC `RTCPeerConnection` + `RTCDataChannel`, STUN, optional TURN |
| Tests | `node:test` (server + client utilities), Playwright two-browser E2E |

No React/Vue/Angular. No database. No file storage.

---

## Architecture

```mermaid
sequenceDiagram
    participant A as Device A (sender)
    participant S as Signaling server (Socket.IO)
    participant B as Device B (receiver)
    A->>S: room:create
    S-->>A: roomId + token + code + ICE servers
    Note over A: Shows QR / code / link
    B->>S: room:join (code or roomId+token)
    S-->>B: ok + peer info + ICE servers
    S-->>A: peer:joined
    A->>S: signal(offer)
    S->>B: signal(offer)
    B->>S: signal(answer)
    S->>A: signal(answer)
    A-->>B: ICE candidates (relayed by S)
    A->>B: Encrypted DataChannel opens (direct, or via TURN)
    A->>B: offer files → B approves → chunks → done
```

- **Signaling server (`server/`)** — Express + Socket.IO. Creates rooms, validates joins, relays SDP offers/answers and ICE candidates **between the two members of a room only**, issues ICE server configuration (with short-lived TURN credentials), expires rooms and enforces rate limits. `maxHttpBufferSize` is capped at 100 KB, so the socket physically cannot carry files. There is **no upload endpoint**.
- **Client (`client/`)** — Vite-built static site. Hash-based routing (`#/send`, `#/join/<id>.<token>`) keeps it a static deployment and keeps the pairing token out of HTTP request logs: the part after `#` is never sent to any server, and the app removes it from the address bar immediately after reading it.
- **State** — rooms are held in memory in a single server process (see [Scaling](#scaling-beyond-one-server-instance)).

Socket.IO event contract (`server/src/events.js` ⇄ `client/src/services/events.js`, kept identical by a test):

| Direction | Event | Purpose |
| --- | --- | --- |
| client → server | `room:create` | Create a room (host). Ack: room id, token, code, expiry, member secret, ICE config |
| client → server | `room:join` | Join with `{ code }` or `{ roomId, token }` |
| client → server | `room:rejoin` | Reclaim your slot after a disconnect/reload (member secret) |
| client → server | `room:leave` | End the session for both devices |
| both | `signal` | `{ type: 'offer' \| 'answer' \| 'candidate' \| 'restart', data }` |
| server → client | `peer:joined`, `peer:left`, `peer:reconnected` | Presence |
| server → client | `room:expired`, `room:closed` | Lifecycle |

---

## Project structure

```
DropLink/
├── client/                      # Frontend (deploy to Vercel)
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js           # dev proxy, optional HTTPS, CSP injection
│   ├── vercel.json              # security headers for Vercel
│   ├── .env.example
│   ├── public/favicon.svg
│   ├── tests/utils.test.js
│   └── src/
│       ├── main.js              # layout, routes, global listeners
│       ├── router.js            # hash router
│       ├── config.js            # public client config (chunk size, thresholds)
│       ├── style.css            # design system
│       ├── components/
│       │   ├── dropzone.js      file-list.js       qr-code.js
│       │   ├── transfer-progress.js                notifications.js
│       │   ├── modal.js         offer-modal.js     header.js     icons.js
│       ├── services/
│       │   ├── events.js        # Socket.IO contract (copy of server's)
│       │   ├── signaling.js     # Socket.IO client
│       │   ├── webrtc.js        # RTCPeerConnection / DataChannel / route detection
│       │   ├── file-transfer.js # chunked transfer engine + protocol
│       │   ├── file-sinks.js    # FSA / OPFS / Blob storage for incoming files
│       │   └── session.js       # orchestrates signaling + WebRTC + engine
│       ├── pages/  home.js  send.js  receive.js  transfer.js  settings.js
│       └── utils/  format.js  validation.js  storage.js  device.js
│                   clipboard.js  speed.js  theme.js  dom.js
├── server/                      # Signaling backend (deploy to Render)
│   ├── package.json
│   ├── .env.example
│   ├── src/
│   │   ├── server.js            # Express + Socket.IO bootstrap, health check
│   │   ├── config.js            # environment variables
│   │   ├── rooms.js             # in-memory room manager
│   │   ├── signaling.js         # socket event handlers
│   │   ├── ice-config.js        # STUN/TURN + TURN REST credentials
│   │   ├── validation.js        # payload validation
│   │   ├── cleanup.js           # expiry & stale-connection cleanup
│   │   ├── origin.js            # CORS / origin policy, client IP
│   │   ├── rate-limit.js        # socket event rate limiter
│   │   └── events.js            # Socket.IO contract
│   └── test/                    # unit + integration tests
├── e2e/transfer.e2e.mjs         # two-browser real transfer test (Playwright)
├── docs/screenshots/
├── render.yaml                  # Render blueprint
├── .env.example
├── .gitignore
└── README.md
```

---

## Requirements

- **Node.js 20.19+** (22 LTS recommended) and npm 10+. Check with `node -v`.
- A modern browser (see [compatibility](#browser-compatibility)).
- For deployment: GitHub, Vercel and Render accounts (free tiers work).
- Optional: a TURN server (coturn or a hosted provider) for restrictive networks.

---

## Local installation

```bash
git clone https://github.com/<your-username>/droplink.git
cd droplink

# 1. Backend
cd server
npm install
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
npm run dev                 # http://localhost:3001  (health: /api/health)

# 2. Frontend (second terminal)
cd client
npm install
npm run dev                 # http://localhost:5173
```

In development the Vite dev server proxies `/socket.io` and `/api` to `http://localhost:3001`, so you don't need to set `VITE_SIGNALING_URL`.

**Try it on two devices on the same Wi-Fi:**

```bash
cd client
npm run dev:lan             # prints e.g. http://192.168.1.20:5173
```

Open the **Network** address (not `localhost`) on your computer, create a link, and scan the QR code with your phone. The server's default `ALLOW_LAN_ORIGINS=true` (development only) accepts private-network origins. On plain `http://` LAN addresses browsers disable some features (clipboard API, OPFS streaming, save dialogs) — DropLink falls back automatically. For full features use `DEV_HTTPS=true npm run dev:lan` (self-signed certificate; accept the browser warning on each device).

**Production build preview:**

```bash
cd client && npm run build && npm run preview   # http://localhost:4173
```

---

## Environment variables

### Server (`server/.env`, Render dashboard)

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `3001` | HTTP port (Render sets this automatically). |
| `NODE_ENV` | — | `production` on Render. |
| `CLIENT_ORIGINS` | dev: `http://localhost:5173,…` / prod: *(empty)* | Comma-separated allowed frontend origins, e.g. `https://droplink.vercel.app`. **Required in production.** |
| `ALLOW_LAN_ORIGINS` | `true` in dev, `false` in prod | Accept `http(s)://192.168.x.x` etc. Keep `false` on public deployments. |
| `TRUST_PROXY` | `1` in prod, `0` in dev | Reverse-proxy hops (Render = 1) for correct client IPs in rate limits. |
| `ROOM_DEFAULT_TTL_MINUTES` | `10` | Pairing link lifetime if the client doesn't ask for one. |
| `ROOM_MAX_TTL_MINUTES` | `60` | Upper bound on requested lifetimes. |
| `SESSION_MAX_HOURS` | `6` | Max duration of a connected session. |
| `RECONNECT_GRACE_SECONDS` | `60` | How long a disconnected device may rejoin. |
| `CLEANUP_INTERVAL_SECONDS` | `30` | Expiry sweep interval. |
| `MAX_ROOMS` | `5000` | Global room cap. |
| `MAX_CONNECTIONS_PER_IP` | `20` | Concurrent sockets per IP. |
| `MAX_ROOMS_PER_IP` | `10` | Open rooms per IP. |
| `JOIN_ATTEMPTS_PER_MINUTE` | `10` | Join attempts per IP (pairing-code guessing protection). |
| `HTTP_REQUESTS_PER_MINUTE` | `120` | HTTP rate limit per IP. |
| `STUN_URLS` | Google public STUN | Comma-separated STUN URLs. |
| `TURN_URLS` | *(empty)* | Comma-separated TURN/TURNS URLs. |
| `TURN_SHARED_SECRET` | *(empty)* | **Preferred.** TURN REST API secret; server issues short-lived credentials. Never sent to browsers. |
| `TURN_CREDENTIAL_TTL_SECONDS` | `21600` | Lifetime of generated TURN credentials. |
| `TURN_USERNAME` / `TURN_CREDENTIAL` | *(empty)* | Alternative static TURN credentials (visible to room members). |
| `SERVE_CLIENT_DIR` | *(empty)* | e.g. `../client/dist` to serve the built client from the server (LAN mode). |

### Client (`client/.env.local`, Vercel dashboard)

> Every `VITE_*` variable is compiled into public JavaScript. **Never put secrets here.**

| Variable | Default | Description |
| --- | --- | --- |
| `VITE_SIGNALING_URL` | *(empty = same origin)* | Backend URL, e.g. `https://droplink-signaling.onrender.com`. **Required on Vercel.** |
| `VITE_PUBLIC_URL` | *(empty = current address)* | URL embedded in QR codes/links (useful behind custom domains or for LAN testing). |
| `VITE_CHUNK_SIZE` | `65536` | DataChannel chunk size (16 KiB–256 KiB; clamped to the negotiated SCTP max). |
| `DEV_BACKEND_URL` | `http://localhost:3001` | Dev proxy target (not exposed to the browser). |
| `DEV_HTTPS` | `false` | Self-signed HTTPS for the dev server. |

---

## How the WebRTC transfer works

1. **Pairing.** The sender creates a room; the server returns a room ID, an access token, a pairing code and ICE servers. The QR code encodes `https://<app>/#/join/<roomId>.<token>`.
2. **Signaling.** When the receiver joins, the host creates an `RTCPeerConnection` and a reliable, ordered `RTCDataChannel`, then sends an SDP offer. The receiver answers. ICE candidates are exchanged through Socket.IO.
3. **Path selection (ICE).** Browsers try host (LAN) candidates, server-reflexive (STUN) candidates and, if configured, relay (TURN) candidates, and pick the best working pair. DropLink reads `getStats()` to show which path was selected.
4. **Encryption.** DataChannels always run over DTLS — encryption is built into WebRTC. A TURN relay forwards encrypted packets it cannot read. DropLink does **not** add a separate application-level end-to-end encryption layer.
5. **Transfer protocol** (`client/src/services/file-transfer.js`):
   - Sender sends an `offer` with file metadata (name, size, MIME type). The receiver validates and sanitizes it and shows the approval dialog.
   - After `answer {accept:true}`, files are sent **one at a time**: `start` → binary chunks `[uint32 id][payload]` → `end`.
   - **Backpressure:** sending pauses while `bufferedAmount > 4 MiB` and resumes on `bufferedamountlow` (threshold 1 MiB). In addition the receiver sends `ack` messages for bytes **written to storage**, and the sender keeps at most 16 MiB unacknowledged — a slow phone disk can't make memory balloon.
   - Receiver checks the received byte count against the announced size before finalising, then replies `done`.
   - Either side can `cancel`. If the channel drops mid-file, the file is marked failed (resume is not supported — send it again).
6. **Saving** (`client/src/services/file-sinks.js`), in order of preference:
   - **"Ask where to save" (Settings, Chrome/Edge desktop):** File System Access API writes directly into the file/folder you choose.
   - **OPFS:** streams to the browser's private disk storage, then offers a normal download — avoids holding the file in RAM. Requires HTTPS and enough storage quota.
   - **Blob fallback:** chunks are kept in memory (periodically folded into Blobs) and offered as a download.
   - Downloads are always `application/octet-stream` with the `download` attribute, so received HTML/SVG/scripts are **never rendered or executed**.

---

## STUN and TURN setup

- **STUN** lets each device discover its public address, enabling direct P2P across most home routers. Free public STUN servers are configured by default.
- **TURN** relays traffic when no direct path is possible (symmetric NAT, UDP blocked, many corporate networks and some mobile carriers). **Neither Vercel nor Render provide TURN** — you must run or rent one.

Without TURN, DropLink still works on most networks, but some combinations will fail with a clear "could not open a peer-to-peer connection" message.

### Option A — self-hosted coturn (recommended)

On a small VPS with a public IP (Ubuntu example):

```bash
sudo apt update && sudo apt install -y coturn
sudo sed -i 's/#TURNSERVER_ENABLED=1/TURNSERVER_ENABLED=1/' /etc/default/coturn
openssl rand -hex 32          # → use as the shared secret below
```

`/etc/turnserver.conf`:

```ini
listening-port=3478
tls-listening-port=5349
fingerprint
use-auth-secret
static-auth-secret=<the-hex-secret>
realm=turn.example.com
total-quota=200
stale-nonce=600
no-multicast-peers
no-cli
# Block relaying to private ranges (prevents abuse of the relay to reach internal hosts)
denied-peer-ip=10.0.0.0-10.255.255.255
denied-peer-ip=172.16.0.0-172.31.255.255
denied-peer-ip=192.168.0.0-192.168.255.255
denied-peer-ip=127.0.0.0-127.255.255.255
# TLS (e.g. from certbot) for turns:
cert=/etc/letsencrypt/live/turn.example.com/fullchain.pem
pkey=/etc/letsencrypt/live/turn.example.com/privkey.pem
```

Open firewall ports `3478/udp+tcp`, `5349/tcp` and the relay range `49152-65535/udp`, then `sudo systemctl restart coturn`.

On Render set:

```
TURN_URLS=turn:turn.example.com:3478?transport=udp,turn:turn.example.com:3478?transport=tcp,turns:turn.example.com:5349?transport=tcp
TURN_SHARED_SECRET=<the-hex-secret>
```

The server generates `username = <expiry>:droplink`, `credential = base64(HMAC-SHA1(secret, username))` — the coturn "TURN REST API" scheme. The secret stays on the server; browsers only get credentials valid for `TURN_CREDENTIAL_TTL_SECONDS`, and only after joining a valid room.

### Option B — hosted TURN provider

Providers such as Metered, Twilio Network Traversal or Cloudflare Calls TURN offer managed relays. If the provider supports the shared-secret (REST) scheme, use `TURN_SHARED_SECRET`; otherwise set `TURN_USERNAME` and `TURN_CREDENTIAL` (static credentials are less secure: every device that joins a room can see them). Some providers issue credentials only through their own API — that would need a small change in `server/src/ice-config.js`.

**Verify:** connect two devices on different networks (e.g. laptop on Wi-Fi, phone on mobile data with Wi-Fi off). The Transfers page shows *Connection path: TURN relay* when the relay is used. You can also test your TURN server at <https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/>.

---

## Publish to GitHub

```bash
cd droplink                      # project root (contains client/, server/, README.md)
git init
git add .
git status                       # check: no node_modules/, no .env, no dist/
git commit -m "Initial commit: DropLink"
git branch -M main
git remote add origin https://github.com/<your-username>/droplink.git
git push -u origin main
```

(Create the empty repository first at <https://github.com/new>, without a README.) `.gitignore` already excludes `node_modules/`, `dist/` and every `.env` except the `.env.example` files.

---

## Deploy the backend on Render

**Using the blueprint (easiest):**

1. Render dashboard → **New → Blueprint** → connect your GitHub repo. Render reads `render.yaml`.
2. When prompted, set `CLIENT_ORIGINS` (you can use a placeholder and update it after Vercel gives you a URL) and optionally `TURN_URLS` / `TURN_SHARED_SECRET`.
3. Deploy. Note the URL, e.g. `https://droplink-signaling.onrender.com`.

**Manually:** New → **Web Service** → repo → *Root Directory* `server`, *Runtime* Node, *Build Command* `npm ci --omit=dev`, *Start Command* `npm start`, *Health Check Path* `/api/health`; add the environment variables from the table (at least `NODE_ENV=production`, `TRUST_PROXY=1`, `CLIENT_ORIGINS`).

Check: `curl https://droplink-signaling.onrender.com/api/health` → `{"status":"ok",...}`.

> Render's free plan sleeps after inactivity; the first connection afterwards can take ~30–60 s while it wakes. Keep **one instance** (see [Scaling](#scaling-beyond-one-server-instance)).

---

## Deploy the frontend on Vercel

1. Vercel → **Add New → Project** → import the repo.
2. **Root Directory:** `client`. Framework preset: **Vite** (build `npm run build`, output `dist` — also set in `client/vercel.json`).
3. **Environment Variables:** `VITE_SIGNALING_URL=https://droplink-signaling.onrender.com` (your Render URL, no trailing slash). Optionally `VITE_PUBLIC_URL` once you have a custom domain.
4. Deploy and note the URL, e.g. `https://droplink.vercel.app`.

**Connect the two:** in Render set `CLIENT_ORIGINS=https://droplink.vercel.app` (add every domain you use, comma-separated, exact scheme + host, no trailing slash) and redeploy. The build injects a Content-Security-Policy whose `connect-src` allows only your site and `VITE_SIGNALING_URL` — if you change the backend URL, redeploy the frontend.

**Test the deployment:** open the Vercel URL on a computer → Settings should show *Signaling server: Online*. Then Send Files → Create transfer link → scan the QR with a phone → approve → save. Repeat with the phone on mobile data to exercise internet/TURN paths.

> Vercel preview deployments get different URLs; add them to `CLIENT_ORIGINS` if you want previews to work.

---

## Custom domain

1. **Frontend:** Vercel → Project → Settings → Domains → add `droplink.example.com` and create the DNS record Vercel shows (CNAME `cname.vercel-dns.com` or an A record). HTTPS is automatic.
2. **Backend (optional):** Render → Service → Settings → Custom Domains → add `api.droplink.example.com` and create the CNAME Render shows.
3. Update variables: Vercel `VITE_SIGNALING_URL=https://api.droplink.example.com` (and optionally `VITE_PUBLIC_URL=https://droplink.example.com`), Render `CLIENT_ORIGINS=https://droplink.example.com,https://droplink.vercel.app`. Redeploy both.

---

## Optional: local LAN deployment

A publicly hosted DropLink needs internet access to reach its signaling server. It does **not** work fully offline. For use inside a network without internet (or just to keep everything local), run the whole app on one machine:

```bash
cd client && npm install && npm run build
cd ../server && npm install
SERVE_CLIENT_DIR=../client/dist ALLOW_LAN_ORIGINS=true npm start
# Windows PowerShell:
# $env:SERVE_CLIENT_DIR="../client/dist"; $env:ALLOW_LAN_ORIGINS="true"; npm start
```

Open `http://<your-computer-ip>:3001` on every device on the same network (find the IP with `ipconfig` / `ip addr`). Devices connect over host candidates on the LAN; no internet is needed (unreachable STUN servers are simply skipped). Plain HTTP means some browser features fall back (see [Local installation](#local-installation)); put the server behind a local HTTPS reverse proxy (e.g. Caddy) for the full feature set. Your OS firewall must allow port 3001.

---

## Testing

### Automated tests (run)

```bash
cd server && npm test     # 37 tests: validation, rooms, expiry, TURN credentials, origins,
                          # Socket.IO integration (create/join/relay/limits/reconnect), event contract
cd client && npm test     # 9 tests: formatting, filename sanitising, offer validation, codes,
                          # speed meter, route classification
```

### Two-browser end-to-end test (run)

`e2e/transfer.e2e.mjs` starts two independent browser contexts (a desktop and a phone-sized one) and performs real pairing and real WebRTC transfers against the running dev servers, verifying every received file by checksum.

```bash
# terminal 1: cd server && npm run dev
# terminal 2: cd client && npm run dev
cd e2e && npm install && npx playwright install chromium && npm test
```

### Manual test checklist

Status reflects what was verified while building this project. "Automated (headless)" means the two-browser E2E test in headless Chrome on one machine (loopback network) — it proves the protocol and code paths, **not** behaviour on real phones or real networks. Fill in the rest after your own device testing.

| Scenario | Status |
| --- | --- |
| PC → PC | ✅ Automated (headless Chrome, two contexts) |
| PC → phone / phone → PC (phone-sized viewport, both directions) | ✅ Automated (headless) · ☐ Real phone |
| Phone → phone | ☐ Real devices |
| Same Wi-Fi (local direct path detected) | ✅ Automated (loopback, "Local network · direct") · ☐ Real Wi-Fi |
| Different Wi-Fi networks | ☐ Not yet tested |
| Mobile data | ☐ Not yet tested |
| QR pairing (link join) | ✅ Automated (link opened directly) · ☐ Camera scan on a real phone |
| Pairing code | ✅ Automated |
| Multiple files | ✅ Automated (3 files incl. a 0-byte file) |
| Different file formats (txt, mp4, zip, jpg, bin) | ✅ Automated (random content, checksum verified) |
| Large files | ✅ Automated (300 MiB, OPFS and in-memory fallback paths) |
| Transfer cancellation | ✅ Automated (sender cancels mid-transfer) |
| Receiver rejection | ✅ Automated |
| Third device blocked | ✅ Automated |
| Network disconnection / page reload → reconnection | ✅ Automated (receiver reload restores session) · ☐ Real Wi-Fi drop |
| Room expiration | ✅ Unit tests (expiry & cleanup sweep) · ☐ Manual wait |
| TURN relay connection | ☐ Not yet tested (needs a TURN server) |
| Safari / Firefox / Samsung Internet | ☐ Not yet tested |
| Deployed on Vercel + Render | ☐ Not yet deployed |

---

## Security notes

- **No file storage on the server.** No upload endpoint exists; Socket.IO messages are capped at 100 KB.
- **Unpredictable rooms.** Room IDs (128-bit) and tokens (192-bit) come from `crypto.randomBytes`; tokens are compared in constant time; "wrong token" and "no such room" return the same error.
- **Pairing codes** (31⁶ ≈ 887 million combinations) are valid only while a room waits for its second device, are consumed on use, and joins are rate-limited per IP (default 10/min).
- **Two devices per room**, enforced server-side. Signals are relayed only to the other room member.
- **Expiration & cleanup:** waiting rooms expire (default 10 min), sessions are capped (6 h), disconnected devices lose their slot after the grace period.
- **Origin restrictions** for CORS and the Socket.IO handshake (`CLIENT_ORIGINS`), Helmet headers, HTTP + socket rate limits, per-IP connection and room caps.
- **Validation** of every socket payload (server) and every DataChannel message from the other device (client): IDs, sizes, MIME types, file counts.
- **Safe filenames:** path components, control characters, reserved characters, bidi-override tricks, leading dots and Windows device names are stripped; length is limited.
- **No execution of received files:** downloads are `application/octet-stream` with a `download` attribute; only raster images (PNG/JPEG/GIF/WebP/AVIF/BMP — never SVG) get thumbnails via `<img>`; all text is inserted with `textContent`.
- **Secrets stay server-side:** the TURN shared secret never leaves the server; TURN credentials are short-lived and handed out only to devices in a valid room. `VITE_*` variables contain no secrets.
- **Tokens are not logged** by the server, and the pairing token is in the URL fragment (not sent in HTTP requests) and removed from the address bar after use.
- **CSP** is injected into the production build; Vercel headers add `X-Frame-Options: DENY`, `nosniff`, `no-referrer`.
- **HTTPS is required in production** (Vercel and Render provide it). WebRTC features such as OPFS, the clipboard and save dialogs need a secure context.
- **Encryption claim:** transport encryption is WebRTC's DTLS. There is no separate application-level end-to-end encryption, and the app does not claim one.
- **IP addresses:** like any WebRTC app, connected devices learn each other's network addresses.

---

## Browser compatibility

| Browser | Transfers | Streaming to disk |
| --- | --- | --- |
| Chrome / Edge (desktop) | ✅ | OPFS, or "save to folder" via File System Access API |
| Chrome (Android) | ✅ | OPFS |
| Firefox (desktop/Android) | ✅ | OPFS (Firefox 111+) |
| Safari (macOS / iOS 15.4+) | ✅ expected | OPFS writable streams only in recent versions; otherwise in-memory Blob |
| Samsung Internet | ✅ expected (Chromium) | OPFS |

"Expected" = supported by the standards used, but not yet verified on that browser (see the test checklist). All browsers need WebRTC DataChannels; very old browsers get a clear unsupported message.

---

## Known limitations

- **Single server instance:** rooms live in memory; restarting the server ends waiting rooms (connected transfers keep running over WebRTC, but can't recover if they drop).
- **No resume:** an interrupted file must be sent again.
- **Both pages must stay open** (and, on phones, usually in the foreground) for the whole transfer. Mobile browsers may suspend background tabs.
- **File size:** there is no fixed limit, but browsers impose storage quotas (OPFS) and memory limits (Blob fallback). Multi-gigabyte files work best on desktop Chrome/Edge with "Ask where to save" enabled. iOS Safari is the most constrained.
- **Folders** can't be dropped directly — zip them first.
- **No TURN by default:** some networks can't connect until you configure one.
- **Free Render instances sleep;** the first connection after idle is slow.
- **Speed** depends on the network path, the slower device's CPU/disk, and the relay if one is used.

---

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| "Could not reach the DropLink server" | Check `VITE_SIGNALING_URL` (Vercel) and that `/api/health` responds. Wait for a sleeping Render instance to wake. |
| Socket connects in dev but not in production | `CLIENT_ORIGINS` on Render must exactly match the site origin (scheme + host, no trailing slash). Redeploy after changes. |
| Browser console shows a CSP `connect-src` error | The frontend was built with a different `VITE_SIGNALING_URL`. Update it in Vercel and redeploy. |
| QR code opens `localhost` on the phone | Open the app via your network address (`npm run dev:lan`) or set `VITE_PUBLIC_URL`. |
| Phone on same Wi-Fi can't connect in dev | Use the Network URL, allow port 5173 in your firewall, and avoid guest Wi-Fi with client isolation. |
| "Could not open a peer-to-peer connection" | One network blocks P2P. Try the same Wi-Fi, or configure TURN. |
| Same Wi-Fi but path shows "Internet" | The router may isolate clients, or the browser hid local candidates; the transfer still works. |
| Large transfer fails on a phone | Storage quota or memory exhausted. Free space, use a desktop browser as receiver, or split the files. |
| Download button does nothing on iOS | iOS may open a preview first; use *Share → Save to Files*. |
| "Too many join attempts" | Rate limit hit — wait a minute. Raise `JOIN_ATTEMPTS_PER_MINUTE` only if needed. |
| `npm ci` fails on Render/Vercel | Make sure `package-lock.json` files are committed. |

---

## Scaling beyond one server instance

Running several server instances is **not** supported as-is: room state is in process memory and signals are delivered with `io.to(socketId)`. To scale horizontally you would need (1) shared room storage such as Redis with TTLs, (2) the Socket.IO Redis adapter (`@socket.io/redis-adapter`) so events reach sockets on other instances, (3) sticky sessions for the polling transport, and (4) shared rate-limit counters. File transfer itself does not load the server, so a single small instance handles many concurrent sessions.

---

## Possible future features

Not implemented — ideas only:

- Resumable transfers after a disconnect.
- Application-level end-to-end encryption with key verification (e.g. a short authentication string).
- Sending folders (with relative paths) and zipping on the fly.
- More than two devices per room.
- PWA installability and Web Share Target ("Share to DropLink" from the phone's share sheet).
- Redis-backed rooms for multiple server instances.
- In-app QR scanner for devices whose camera app doesn't read QR codes.

---

## License

MIT — add a `LICENSE` file with your name before publishing if you want to open-source it.
