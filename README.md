# Home Server Setup

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Ubuntu%20%2B%20Docker%20Compose-2496ed" />
  <img alt="Services" src="https://img.shields.io/badge/services-Immich%20%2B%20Jellyfin%20%2B%20Voice-16a34a" />
  <img alt="HomeIndex" src="https://img.shields.io/badge/HomeIndex-managed%20separately-ff3e00" />
  <img alt="Storage" src="https://img.shields.io/badge/storage-USB%20mounts%20by%20UUID-555555" />
</p>

`home-server-setup` is the production Docker Compose deployment for a small Ubuntu home server running Immich, Jellyfin, Piper, and Faster Whisper. It also includes a launcher for the separate [HomeIndex](https://github.com/dflaten/HomeIndex) stack using the same local environment file.

USB-backed storage must be mounted before the stack starts. Host setup handles that with `/etc/fstab` UUID entries and `systemd` units, so services come up reliably after every boot. All host-specific service configuration stays in a local, gitignored `.env`.

## Table Of Contents

- [Overview](#overview)
- [Status](#status)
- [Documentation](#documentation)
- [Setup](#setup)

## Overview

| Icon | Item | Details |
| --- | --- | --- |
| 🧠 | Stack | Ubuntu host managed with Docker Compose in `docker-compose-server.yml` |
| 🖼 | Photos | Immich server, machine learning, Postgres with VectorChord, and Valkey |
| 🎬 | Media | Jellyfin with read-only movie and music library mounts |
| 🗣 | Voice | Piper text-to-speech and Faster Whisper speech-to-text |
| 🏷 | HomeIndex | Launched from the sibling repository with this repo's `.env` |
| 💾 | Storage | USB drives mounted by filesystem UUID before Compose starts |
| 🚀 | Boot | Host `systemd` oneshot units start the stacks after mounts are ready |
| 🔐 | Network | Trusted LAN only; this repo adds no public ingress, TLS, or shared auth layer |

```mermaid
flowchart LR
    U[LAN clients<br/>browser or media apps]

    subgraph H[Ubuntu Docker host]
        M[USB-backed storage<br/>/etc/fstab UUID mounts]
        S[systemd<br/>compose service units]

        subgraph C[home-server compose stack]
            I[Immich server + ML]
            D[(Immich Postgres)]
            R[(Valkey)]
            J[Jellyfin]
            P[Piper]
            W[Faster Whisper]
        end

        HI[HomeIndex compose stack<br/>sibling repository]
    end

    U --> I
    U --> J
    U --> P
    U --> W
    U --> HI
    M --> I
    M --> J
    S -->|starts after mounts| C
    S -->|starts after mounts| HI
    I --> D
    I --> R
```

## Status

This deployment currently provides:

- Immich photo backup and browsing on an internal-disk Postgres database, with uploads on mounted storage
- Jellyfin media libraries with read-only host movie and music mounts
- Piper text-to-speech and Faster Whisper speech-to-text services
- Manual and service-specific image update procedures
- A one-off Immich v3 VectorChord migration script
- Documented boot-time startup through host `home-server-compose.service` and optional `homeindex-compose.service` units

HomeIndex is configured here but runs from its own repository's `docker-compose.yml`. See [HomeIndex](https://github.com/dflaten/HomeIndex) for the app itself.

## Documentation

- [Environment variables](ENVIRONMENT_VARIABLES.md) — full `.env` reference for the Compose stack and HomeIndex launcher
- [Agent and maintainer notes](AGENTS.md) — host storage and boot units, image updates, Immich v3 migration, and ContainerScan upgrade notes
- [.env.example](.env.example) — starting template for a local `.env`
- [HomeIndex](https://github.com/dflaten/HomeIndex) — container inventory app launched by this deployment
- [LICENSE](LICENSE) — project license

## Setup

Recommended host tooling:

- Ubuntu with Docker Engine and the Compose plugin
- `systemd` for boot-time startup
- USB-backed drives with stable filesystem UUIDs

1. Mount the storage drives by UUID in `/etc/fstab` and create the host directories referenced in `.env`, including the Jellyfin config/cache/data/log directories. For example, prepare the HomeIndex directories:

   ```bash
   sudo mkdir -p /srv/homeindex/postgres /srv/homeindex/images
   sudo chown -R 1000:1000 /srv/homeindex/images
   ```

   Detailed drive discovery, directory setup, and `systemd` unit templates are in [AGENTS.md](AGENTS.md).

2. Create the local environment file and set at least `TZ`, `DB_PASSWORD`, and `JELLYFIN_PUBLISHED_SERVER_URL`. Update the storage paths to match your mounts. See [ENVIRONMENT_VARIABLES.md](ENVIRONMENT_VARIABLES.md) for every option.

   ```bash
   cp .env.example .env
   ```

   Keep `.env` local and never commit it. Keep the Immich database on the internal disk.

3. Start the Compose stack manually:

   ```bash
   docker compose -f docker-compose-server.yml --env-file .env up -d
   ```

   Start the sibling HomeIndex repository with its launcher script:

   ```bash
   ./scripts/homeindex-compose.sh up
   ```

   The launcher accepts `up`, `down`, `logs`, `ps`, and `restart`. It passes this repo's `.env` into HomeIndex, so HomeIndex does not need a second `.env` file.

4. Enable boot-time startup by installing the `systemd` units from [AGENTS.md](AGENTS.md), then verify the deployment:

   ```bash
   docker compose -f docker-compose-server.yml --env-file .env config
   sudo systemctl status home-server-compose.service
   ```

For image updates, the Immich v3 VectorChord migration, and other operational procedures, see [AGENTS.md](AGENTS.md).
