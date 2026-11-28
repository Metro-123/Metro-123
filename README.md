# Hi, I'm Olajire Enoch 👋

Welcome to my GitHub profile. I build developer tools, distributed systems, and
interactive web applications — usually from first principles.

## 🔥 Featured project: Aperture

**Aperture** is a local-first, realtime multiplayer vector canvas — a Figma-lite
vertical slice built from scratch.

![Aperture editor](https://raw.githubusercontent.com/Metro-123/aperture/main/docs/screenshot.png)

[Open Aperture](https://github.com/Metro-123/aperture) ·
[Architecture notes](https://github.com/Metro-123/aperture/blob/main/ARCHITECTURE.md)

### What it does

- Draw rectangles, ellipses, and text on a Canvas 2D editor with marquee select,
  multi-select, resize handles, layer ordering, undo/redo, pan, and zoom.
- Sync every edit between browser tabs over WebSockets with presence cursors,
  peer selections, and optimistic updates.
- Merge concurrent edits with an op-based CRDT: Lamport clocks, replica
  tie-breaks, per-property LWW registers, tombstones, and fractional z-order.
- Persist an append-only op log and snapshots in SQLite via Node 24's built-in
  `node:sqlite`. Refreshing replays the document from history.
- Keep working offline: an IndexedDB cache and pending-op outbox survive reloads,
  then replay automatically when the socket returns.
- Stay fast and safe with viewport culling, bounded caches, coalesced live edits,
  scoped CORS/origin checks, rate limits, and op validation.

### Stack

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node-24-339933?logo=node.js&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-node%3Asqlite-003B57?logo=sqlite&logoColor=white)
![WebSockets](https://img.shields.io/badge/Transport-WebSocket-010101?logo=socketdotio&logoColor=white)

Run it locally with Node 24:

```powershell
git clone https://github.com/Metro-123/aperture.git
cd aperture
npm install
npm run dev
```

Then open <http://localhost:5173> in two tabs and draw together.

## Selected work

- **[quorum](https://github.com/Metro-123/quorum)** — a distributed SQL database
  built from scratch in Rust: codec, WAL, MVCC, SQL parser, planner, volcano
  executor, wire protocol, and Raft consensus.
- **[agenteval](https://github.com/Metro-123/agenteval)** — variance-aware,
  replay-deterministic evaluation for tool-using LLM agents.
- **[hyperion-cache](https://github.com/Metro-123/hyperion-cache)** — a
  zero-dependency W-TinyLFU cache for Java with TTL, single-flight loading, and a
  web dashboard.
- **[EarthOS](https://github.com/Metro-123/EarthOS)** — portable Earth simulation
  in Swift: geodesy, orbits, climate, wind fields, and TLE satellite tracking.
- **[playerlab](https://github.com/Metro-123/playerlab)** — a player-rating lab
  that explains what drives EA SPORTS FC 26 ratings from 17,347 real profiles.

## Let's connect

Interested in collaborative systems, local-first software, or developer tooling?
Reach out through GitHub — I'm always up for an interesting build.
