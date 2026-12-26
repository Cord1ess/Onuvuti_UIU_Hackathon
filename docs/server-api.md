# Server API

[← Back to README](../README.md)

The relay in `server/index.js` listens on port 3001 for both Socket.IO and HTTP. It stores nothing: messages are passed on and forgotten. Cross-origin requests are allowed from anywhere, and there is no authentication.

```bash
node server/index.js
```

## Socket.IO events

### Client to server

| Event | Payload | Effect |
| :-- | :-- | :-- |
| `join_resonance` | `{ roomId, profile }` | Joins the room and introduces the new client and each existing member to each other |
| `send_signal` | `{ roomId, type, payload, senderId }` | Relayed to everyone else in the room |

The app always uses the room `resonance-alpha`. `profile` has the form `{ impairments: ["visual" | "deaf" | "mute"] }`.

### Server to client

| Event | Payload | Sent when |
| :-- | :-- | :-- |
| `peer_joined` | `{ id, profile }` | Another client is in, or joins, the same room |
| `receive_signal` | The `send_signal` payload, unchanged | Another client in the room sends a message |

### Message types

| `type` | `payload` |
| :-- | :-- |
| `text` | Typed or spoken text, or a sequence from the Expression Composer |
| `emoji` | A single emoji |
| `gif` | A GIF URL |

Example:

```json
{ "roomId": "resonance-alpha", "type": "emoji", "payload": "🙏", "senderId": "v_EY2-nTXjUcWTbtAAAF" }
```

## HTTP routes

Both routes were proxies for Google's Tenor API, which was shut down on 30 June 2026. They still respond, but only with Tenor's error, so the app shows no GIFs.

| Route | Query |
| :-- | :-- |
| `GET /api/tenor/search` | `q`, and `limit` (default 12) |
| `GET /api/tenor/trending` | `limit` (default 12) |

## Configuration

| Setting | Where | Default |
| :-- | :-- | :-- |
| `TENOR_API_KEY` | Environment variable | A built-in key that is no longer valid |
| Server port | Constant in `server/index.js` | `3001` |
| Server address | Derived in the client from the page's hostname | `http://<hostname>:3001` |

## Opening the app from another device

Vite listens only on the local machine by default. To expose it on the local network:

```bash
npm run dev -- --host
```

Then open `https://<your-ip>:5173`. HTTPS is already enabled with a self-signed certificate, because browsers only allow camera access on secure pages. The socket connection still uses plain HTTP, which some browsers block from a secure page. See [Known limitations](known-limitations.md#connection-and-sessions).
