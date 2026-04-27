# PulseGrid

PulseGrid is a real-time shared territory board built with:

- `React + Vite + Tailwind CSS` for the frontend
- `Node.js + Express + ws` for the backend and realtime transport
- An in-memory authoritative board store for fast demo gameplay

Anyone who opens the app gets an alias, a color, and a live view of the same board. Clicking a tile sends a claim event to the server, the server resolves conflicts, and every connected client receives the update instantly over WebSockets.

## Features

- 24 x 24 board with 576 live tiles
- Realtime tile capture with WebSockets
- Authoritative backend conflict handling
- Presence and leaderboard
- Auto-generated player aliases and colors
- 4 second tile cooldown to reduce thrashing
- Activity feed for recent captures
- Polished, responsive React/Tailwind UI

## Why this stack

- `React` keeps the UI expressive and interactive without overcomplicating state.
- `Tailwind CSS` makes it easy to build a clean, high-signal interface quickly.
- `Express` is simple and reliable for the API/static server.
- `ws` gives direct WebSocket control and keeps the realtime layer lightweight.
- `In-memory state` is perfect for a small multiplayer demo with fast iteration.

## Project structure

```text
.
|-- client/        # React + Tailwind frontend
|-- server/        # Node + Express + WebSocket backend
|-- package.json   # npm workspaces + root scripts
`-- README.md
```

## Local development

### Requirements

- Node.js 18 or newer
- npm 9 or newer

### Install

Run this once from the project root:

```bash
npm install
```

### Start both frontend and backend

```bash
npm run dev
```

If you want to run just the backend:

```bash
npm run dev:server
```

If you want to run just the frontend:

```bash
npm run dev:client
```

This starts:

- frontend on `http://localhost:5173`
- backend on `http://localhost:4000`
- websocket endpoint on `ws://localhost:4000/ws`

The Vite dev server proxies `/api` and `/ws` to the backend, so the browser can stay on one origin during development.

If you host the frontend separately from the backend, set:

```bash
VITE_API_BASE_URL=http://localhost:4000
```

Optional overrides:

```bash
VITE_WS_URL=ws://localhost:4000/ws
VITE_BACKEND_PORT=4000
```

The client now tries same-origin first and then falls back to local backend candidates like `localhost:4000`, which helps when the frontend is opened from a different local port, a static preview server, or even directly from a local file.

## Production build

Build the frontend:

```bash
npm run build
```

Start the Node server:

```bash
npm run start
```

You can also launch the backend directly with:

```bash
node server/server.js
```

In production, the server automatically serves the built frontend from `client/dist`.

## Realtime flow

1. A client opens the site and generates or restores a local alias.
2. The client connects to `/ws` and sends a `hello` message.
3. The server registers the user, tracks presence, and sends a full board snapshot.
4. Clicking a tile sends `claim_tile` with the tile id.
5. The server checks the current owner and cooldown window.
6. If valid, the server updates the tile and broadcasts `tile_claimed` to everyone.
7. If invalid, the server sends `claim_rejected` back to that client.

Because the server is authoritative, near-simultaneous clicks on the same tile are resolved safely in one place.

## Conflict handling

- Claims are accepted only by the backend.
- A tile already owned by you is rejected as a no-op.
- A tile in cooldown is rejected until the cooldown expires.
- The server broadcasts accepted claims to every connected client.
- The UI updates from server events instead of assuming success locally.

This keeps the board consistent even with multiple users clicking at once.

## Hosting

### Best simple option

Use a single Node-friendly host such as:

- [Render](https://render.com/)
- [Railway](https://railway.app/)
- [Fly.io](https://fly.io/)

This project is easiest to host as one service because the backend serves the built frontend and keeps WebSockets on the same origin.

### Example deployment settings

- Build command: `npm install && npm run build`
- Start command: `npm run start`
- Environment variable: `PORT` is supported automatically

### Notes for production scaling

Right now the board state lives in memory inside one Node process. That is great for a demo, but for horizontal scaling you would want to move shared state out of process:

- Use `Redis` for distributed state / pub-sub
- Persist long-term ownership snapshots in `PostgreSQL`
- Broadcast events across instances through Redis or another message bus
- Keep WebSocket sessions sticky or use a shared realtime backbone

## API / socket events

### HTTP

- `GET /api/health`
- `GET /api/state`

### WebSocket messages

Client to server:

- `hello`
- `update_profile`
- `claim_tile`
- `request_snapshot`

Server to client:

- `welcome`
- `tile_claimed`
- `tiles_synced`
- `stats_updated`
- `profile_updated`
- `claim_rejected`

## Possible next upgrades

- Zoom and pan for larger maps
- Teams or area-control scoring
- Timed rounds and resets
- Persistent storage
- Spectator timeline / replay
- Private rooms with room ids
