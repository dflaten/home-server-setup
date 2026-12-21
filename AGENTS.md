# Agent Notes

`home-server-setup` is the production Docker Compose deployment for a small
Ubuntu home server. `docker-compose-server.yml` defines the main stack; the
sibling [HomeIndex](https://github.com/dflaten/HomeIndex) repository runs from
its own compose file through `scripts/homeindex-compose.sh`. The local `.env`
is gitignored and holds machine-specific paths and credentials.

## Layout

- `docker-compose-server.yml` - main Immich, Jellyfin, Piper, and Faster Whisper stack
- `.env.example` - local environment template; copy to `.env` before use
- `ENVIRONMENT_VARIABLES.md` - reference for every `.env` value
- `scripts/homeindex-compose.sh` - launcher for the sibling HomeIndex compose project
- `scripts/immich-v3-migrate.sh` - one-off pgvecto.rs to VectorChord migration script
- `README.md` - overview and initial setup

The important deployment constraint is that USB-backed storage used by the
containers must be mounted before the stack starts.

## Common Commands

Run from the repository root:

```bash
docker compose -f docker-compose-server.yml --env-file .env config
docker compose -f docker-compose-server.yml --env-file .env up -d
docker compose -f docker-compose-server.yml --env-file .env ps
docker compose -f docker-compose-server.yml --env-file .env logs -f
docker compose -f docker-compose-server.yml --env-file .env down

./scripts/homeindex-compose.sh up
./scripts/homeindex-compose.sh down
./scripts/homeindex-compose.sh logs
./scripts/homeindex-compose.sh ps
./scripts/homeindex-compose.sh restart
```

## Host Storage And Boot Setup

Use two layers:

1. `/etc/fstab` mounts the USB drives by `UUID`, not by `/dev/sdX` names.
2. A `systemd` service starts `docker compose up -d` only after those mount points are available.

This is more stable than manual `mount` commands because `/dev/sdX` names can
change between boots.

### 1. Identify the drives

Run:

```bash
lsblk -f
sudo blkid
```

Find the filesystem `UUID` values for the partitions you want Docker services
to use. Pick stable mount points that match the paths you intend to reference
in `.env`, for example `/media/usb`, `/mnt/media`, and `/mnt/music`.

Create them once:

```bash
sudo mkdir -p /media/usb /mnt/media /mnt/music
```

### 2. Add `/etc/fstab` entries

Example:

```fstab
UUID=REPLACE_WITH_USB1_UUID  /media/usb  ext4   defaults,nofail,x-systemd.device-timeout=10s  0  2
UUID=REPLACE_WITH_USB2_UUID  /mnt/media  exfat  defaults,nofail,uid=1000,gid=1000,umask=0022,x-systemd.device-timeout=10s  0  0
```

Replace the filesystem type and mount options with the values appropriate for
your drives. For example, Linux-native filesystems like `ext4` usually use
`defaults`, while `exfat` often needs `uid`, `gid`, and `umask` options.

Then test:

```bash
sudo mount -a
findmnt /media/usb
findmnt /mnt/media
```

If permissions are wrong for non-Linux filesystems such as `ntfs` or `exfat`,
adjust the `uid`, `gid`, and `umask` options for the user that should read and
write those files.

### 3. Configure Compose paths

Copy `.env.example` to `.env`, set the required values, and update the
storage-related variables to match the chosen mount points. See
`ENVIRONMENT_VARIABLES.md` for the full reference.

For Immich, keep the database on the internal disk. Do not change
`UPLOAD_LOCATION` or `DB_DATA_LOCATION` after first deploy unless you are
intentionally moving Immich data.

Example path mapping:

```env
UPLOAD_LOCATION=/media/usb
DB_DATA_LOCATION=/srv/immich/postgres

JELLYFIN_MOVIES_SOURCE=/mnt/media/videos
JELLYFIN_MOVIES_TARGET=/media/movies
JELLYFIN_MUSIC_SOURCE=/mnt/music
JELLYFIN_MUSIC_TARGET=/media/music
```

How that works:

- `UPLOAD_LOCATION` is the real host path mounted into Immich at `/usr/src/app/upload`.
- `JELLYFIN_*_SOURCE` is the real host path Docker reads from.
- `JELLYFIN_*_TARGET` is the path Jellyfin sees inside the container and stores in its library database.

`.env` is local machine configuration. Do not commit it to Git. Only commit
`.env.example`.

HomeIndex is configured in `home-server-setup/.env`, but it still runs from the
separate `HomeIndex` repository's own `docker-compose.yml`. The default
`HOMEINDEX_REPO_PATH` assumes `home-server-setup` and `HomeIndex` are sibling
directories.

Before first start, create the persistent directories you reference in `.env`,
for example:

```bash
sudo mkdir -p /srv/homeindex/postgres /srv/homeindex/images
sudo chown -R 1000:1000 /srv/homeindex/images
```

The Postgres directory will be initialized by the container. The images
directory is where uploaded container photos will persist on the host. Also
create Jellyfin's configured config, cache, data, and log directories and keep
them writable by `JELLYFIN_UID:JELLYFIN_GID` (see `ENVIRONMENT_VARIABLES.md`).

### 4. Start the stack manually

```bash
docker compose -f docker-compose-server.yml --env-file .env up -d
```

HomeIndex launcher notes:

- `home-server-setup` does not start HomeIndex as part of `docker-compose-server.yml`.
- Use `./scripts/homeindex-compose.sh up` to start the sibling `HomeIndex` compose project. This also applies the backend database migration during startup before the API server begins serving traffic.
- Use `./scripts/homeindex-compose.sh down` to stop it and `./scripts/homeindex-compose.sh logs` to inspect it.
- The launcher passes `home-server-setup/.env` into the HomeIndex compose project, so you do not need a second `.env` file in the `HomeIndex` repo.

### 5. Start the stack automatically at boot

Adjust the example checkout paths, mount points, and `RequiresMountsFor` entries
in the units below to match the host before installing them.

Create `/etc/systemd/system/home-server-compose.service`:

```ini
[Unit]
Description=Home server Docker Compose stack
Requires=docker.service
After=docker.service network-online.target
Wants=network-online.target
RequiresMountsFor=/path/used/by/compose /another/path/used/by/compose

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/david/projects/home-server-setup
ExecStart=/usr/bin/docker compose -f /home/david/projects/home-server-setup/docker-compose-server.yml --env-file /home/david/projects/home-server-setup/.env up -d
ExecStop=/usr/bin/docker compose -f /home/david/projects/home-server-setup/docker-compose-server.yml --env-file /home/david/projects/home-server-setup/.env down
TimeoutStartSec=0

[Install]
WantedBy=multi-user.target
```

If you also want HomeIndex to start at boot, create a second unit such as
`/etc/systemd/system/homeindex-compose.service`:

```ini
[Unit]
Description=HomeIndex Docker Compose stack
Requires=docker.service
After=docker.service network-online.target
Wants=network-online.target
RequiresMountsFor=/home/david/projects/HomeIndex /srv/homeindex/postgres /srv/homeindex/images

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/david/projects/home-server-setup
ExecStart=/home/david/projects/home-server-setup/scripts/homeindex-compose.sh up
ExecStop=/home/david/projects/home-server-setup/scripts/homeindex-compose.sh down
TimeoutStartSec=0

[Install]
WantedBy=multi-user.target
```

Then enable the main unit, plus the HomeIndex unit if you created it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable home-server-compose.service
sudo systemctl start home-server-compose.service

sudo systemctl enable homeindex-compose.service
sudo systemctl start homeindex-compose.service
```

### 6. Verify on the host

Before relying on boot automation, verify the host can see the drives, Docker
Compose can parse the stack, and the systemd unit starts cleanly:

```bash
lsblk -f
docker compose version
docker compose -f docker-compose-server.yml --env-file .env config
sudo systemctl status home-server-compose.service
```

## Updating Images

Rebooting does **not** update anything. The systemd unit runs `docker compose up -d`, and Compose only pulls an image when no local copy exists. Docker's `restart: always` / `unless-stopped` policies simply restart the containers that are already on disk, so `:latest` and `:release` tags stay at whatever version was last pulled.

Pull new images and recreate the containers explicitly:

```bash
docker compose -f docker-compose-server.yml --env-file .env pull
docker compose -f docker-compose-server.yml --env-file .env up -d
```

To refresh only the STT containers, name the services:

```bash
docker compose -f docker-compose-server.yml --env-file .env pull piper faster-whisper
docker compose -f docker-compose-server.yml --env-file .env up -d piper faster-whisper
```

Notes:

- `redis` is pinned by `@sha256:` digest, so it never changes until you deliberately edit `docker-compose-server.yml`. `database` is pinned to a versioned VectorChord tag, not a digest.
- `IMMICH_VERSION=release` tracks the current Immich release. Upgrading Immich can run database migrations against `DB_DATA_LOCATION`, so take a backup and read the release notes before pulling it. If you want to control Immich separately, pull its services by name (`immich-server immich-machine-learning`) after backing up.
- `docker compose ... up -d --pull always` combines the pull and recreate steps, but check for image updates with `pull` first so a surprise Immich upgrade does not start unattended.
- HomeIndex runs from its own compose file. Use `./scripts/homeindex-compose.sh up` to rebuild it after changing that repository.
- `docker image prune` removes dangling images left behind after new containers are running.

## Migrating From pgvecto.rs to VectorChord (Immich v3)

Immich v3 dropped the pgvecto.rs extension. A stack that was deployed with the old `tensorchord/pgvecto-rs` database image and then pulled a v3 server will crash-loop with:

```text
Error: No vector extension found. Available extensions: vchord, vector
```

The `database` service in `docker-compose-server.yml` now uses `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0`, which ships VectorChord plus the pgvector and pgvecto.rs compatibility layers. The server converts the database automatically on startup.

On the Docker host, pull this repo so the compose file and script are current, then run:

```bash
./scripts/immich-v3-migrate.sh
```

The script:

1. Verifies the database still uses pgvecto.rs and that the compose file targets the VectorChord image for the same Postgres major version.
2. Writes a `pg_dump` to `backups/` (git-ignored), then stops the Immich app containers.
3. Pulls the new database image, recreates the database container, and restarts the stack.
4. Follows the migration logs and waits up to 30 minutes for the API to answer on port 2283.
5. Checks for the `vchord` extension, then prints the backup and log paths.

Add `--yes` for unattended runs, `--backup-dir DIR` to choose where dumps go, or `--wait MINUTES` to extend the timeout. If the migration does not finish in time the script prints the exact commands to inspect the logs or restore the dump.

Two cautions:

- The migration reindexes the vector tables; on a large library it can sit at `Reindexing clip_index`/`Reindexing face_index` for many minutes. Do not restart it while it is working.
- After migrating, do not downgrade Immich below v1.133.0 (and do not downgrade a v3 database at all).

The existing `Multiple paths (/data, /usr/src/app/upload) exist at the same time` warning is separate and harmless. To move the server to the current `/data` layout later, change the `immich-server` volume to `${UPLOAD_LOCATION}:/data`, then run `docker exec -it immich_server ./server/bin/immich-admin change-media-location` and enter `/usr/src/app/upload` → `/data`.

## Migrating From ContainerScan

- Replace the old `CONTAINERSCAN_*` entries in `.env` with the new `HOMEINDEX_*` keys. If the local checkout is still named `ContainerScan`, set `HOMEINDEX_REPO_PATH` to its actual path.
- Existing data at `/srv/containerscan` can either be moved to `/srv/homeindex` while the stack is stopped (keeping the Postgres data directory layout intact) or `.env` can keep pointing at the old paths. Changing `HOMEINDEX_DB_NAME` or `HOMEINDEX_DB_USER` requires renaming or migrating the Postgres role/database; otherwise keep the existing values in `.env`.
- Rename or recreate the systemd unit if it is named `containerscan-compose.service`.
- Existing printed QR labels remain tied to the configured public base URL; changing it only affects newly generated labels.
