<p align="center">
  <a href="https://github.com/UNITRONIX/BetterDesk">
    <img src="assets/hero-banner.png" alt="BetterDesk — Your own remote desktop server" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://github.com/UNITRONIX/BetterDesk"><img alt="Repository" src="https://img.shields.io/badge/GitHub-UNITRONIX%2FBetterDesk-181717?logo=github&logoColor=white"></a>
  <a href="https://github.com/UNITRONIX/BetterDesk/blob/main/LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-blue.svg"></a>
  <a href="https://discord.gg/MPp9hyyG97"><img alt="Discord" src="https://img.shields.io/badge/Discord-Join%20us-5865F2?logo=discord&logoColor=white"></a>
  <a href="https://github.com/sponsors/UNITRONIX"><img alt="Sponsor" src="https://img.shields.io/badge/GitHub-Sponsor-ea4aaa?logo=github&logoColor=white"></a>
</p>

**BetterDesk** is a self-hosted RustDesk-compatible remote desktop **server in Go** (one binary instead of `hbbs` + `hbbr`) **plus a Node.js web console** for devices, users, updates, and browser remote.

Your data stays on **your** server — no vendor analytics.

> Official product code, releases, and GHCR images live under [@UNITRONIX](https://github.com/UNITRONIX). This organization is the public home for the BetterDesk brand and community links.

## Start here

| Link | What you get |
|------|----------------|
| [UNITRONIX/BetterDesk](https://github.com/UNITRONIX/BetterDesk) | Server + web console, installers, Docker, releases |
| [UNITRONIX/BetterDesk-Client](https://github.com/UNITRONIX/BetterDesk-Client) | Support / agent clients (signed builds) |
| [Wiki](https://github.com/UNITRONIX/BetterDesk/wiki) | Install, Docker, TLS, Web Remote, FAQ |
| [Discord](https://discord.gg/MPp9hyyG97) | Community help |

## Why BetterDesk

<p align="center">
  <img src="assets/feature-self-hosted.png" alt="Self-hosted and private" width="100%">
</p>

Run the server yourself — no seat licences and no vendor cloud analytics.

<p align="center">
  <img src="assets/feature-web-console.png" alt="Web console" width="100%">
</p>

Manage devices, users, policies, and panel updates in the browser.

## Quick install (Docker)

```bash
curl -fsSL https://raw.githubusercontent.com/UNITRONIX/BetterDesk/main/docker-compose.quick.single.yml -o docker-compose.yml
docker compose up -d
```

Open **http://your-server:5000**. Full guides: [Installation](https://github.com/UNITRONIX/BetterDesk/wiki/Installation) · [Docker](https://github.com/UNITRONIX/BetterDesk/wiki/Docker).

## Sponsors

<p align="center">
  <a href="https://insolve.pl"><img src="assets/insolve-logo.png" alt="INSOLVE — Honorary Supporter" width="180"></a>
</p>

[INSOLVE](https://insolve.pl) (Honorary) · [NeoDesk](https://neode.sk) ([@neodeskapp](https://github.com/neodeskapp)) (Bronze)

See everyone who backs the project: [SPONSORS.md](https://github.com/UNITRONIX/BetterDesk/blob/main/SPONSORS.md) · [GitHub Sponsors](https://github.com/sponsors/UNITRONIX) · [Buy Me a Coffee](https://buymeacoffee.com/unitronix)

## License

BetterDesk is [AGPL-3.0](https://github.com/UNITRONIX/BetterDesk/blob/main/LICENSE).
