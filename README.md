# RYFT.io — Pocket Fleet

A real-time cyberpunk space arena for browser and mobile builds. Choose a faction, customize ship weapons in the Mothership hangar, and battle in server-authoritative multiplayer matches.

## Highlights

- Three factions: Vanguard Synapse, Nexus Protocol, and Xeno-Helix
- Ship progression, cannon and homing-missile loadouts, and sector leaderboards
- Real-time multiplayer using Colyseus over WebSockets
- React and TypeScript client with a Node.js and Express game server
- Procedurally rendered game art and audio; mobile packaging uses Capacitor

## Run locally

Requires Node.js and npm.

```bash
npm install
cp .env.example .env
npm run dev
```

The app serves locally on port 3000. For OAuth credentials, production hosting, and mobile packaging, see [DEPLOYMENT.md](DEPLOYMENT.md). Static-only hosting does not provide the multiplayer server.

## Asset and third-party terms

See [ASSET_LICENSES.md](ASSET_LICENSES.md) for asset provenance and bundled font information. Third-party libraries and fonts remain under their respective licenses.

## Copyright

© 2026 Kandula Paul Saketh Maurya for original RYFT.io project code and documentation. This repository does not include a separate project-wide reuse license.
