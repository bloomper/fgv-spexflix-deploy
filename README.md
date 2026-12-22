# Spexflix Deploy

Docker Compose setup for running Spexflix (API, worker, web, MySQL and the media server) on a single host, next to
[spexregister-deploy][1] and [fgv-infra-deploy][2], which runs Keycloak, the shared network `fgv-<DEPLOY_ENV>` and what
serves the media hostname: Tailscale Funnel on staging, the edge proxy on production.

Cloudflare and Tailscale are used on staging only. Production uses neither: its own reverse proxy serves `WEB_HOST`,
`API_HOST` and `MEDIA_HOST` (see *Production*).

```
Staging:
Browser ──https──▶ Cloudflare ──tunnel──▶ cloudflared ─┬─▶ spexflix-web:3000            (WEB_HOST)
                                                       └─▶ spexflix-api:8080            (API_HOST)
Browser ──https──▶ Tailscale Funnel ──▶ tailnet-spexflix-media (fgv-infra-deploy) ──▶ spexflix-media:80   (MEDIA_HOST)

spexflix-web ──▶ spexflix-api ──▶ spexflix-mysql
                 spexflix-worker ──▶ spexflix-mysql          (processes uploads with ffmpeg)
                 spexflix-api ──▶ keycloak-server, spexipedia-api, spexify-api      (fgv network)
                 spexipedia-api ──▶ spexflix-api (spexipediaVideos, /api/sync/notify)   (fgv network)
spexify-api ──▶ spexflix-api                                  (chapter links, fgv network)
```

- On staging, the web goes through the Cloudflare Tunnel like Spexregister. Uploads are tus chunks of at most 50 MB
  through the web, below the request limit of Cloudflare's free plan. The API hostname serves the whole API
  (GraphQL, uploads) and `/docs`, for other applications.
- Video doesn't go through Cloudflare, whose CDN terms restrict serving video on the free plans. Staging's host isn't
  reachable from the internet, so `MEDIA_HOST` is `spexflix-media-staging.<tailnet>.ts.net`, published with Tailscale
  Funnel (`compose.tailnet.yaml` in `fgv-infra-deploy`, see its *Tailnet*); viewers need no Tailscale. Funnel's
  bandwidth is limited, which suits a few testers. On production, `edge-caddy` or production's reverse proxy serves it.
  Either way it forwards to `spexflix-media`: nginx, serving only files under signed, expiring addresses
  (`media/default.conf.template`, nginx `secure_link`). Originals are never served. It allows cross-origin requests
  from the web (`WEB_HOST`), from Spexipedia's web (`SPEXIPEDIA_WEB_URL`, whose spex pages play videos in sections of
  their own) and from Google Cast's Default Media Receiver (`https://www.gstatic.com`), which fetches the
  same signed addresses when a viewer casts to a Chromecast; a Chromecast must therefore reach `MEDIA_HOST` too.

## Files

| File                          | Purpose                                                                    |
|-------------------------------|----------------------------------------------------------------------------|
| `compose.yaml`                | `spexflix-mysql`, `spexflix-api`, `spexflix-worker`, `spexflix-web`, `spexflix-media` |
| `compose.tunnel.yaml`         | `cloudflared` connector for `WEB_HOST` and `API_HOST`, staging only        |
| `media/default.conf.template` | The media server's nginx configuration                                     |
| `staging.env.example`, `production.env.example` | Templates for `.env`                                     |
| `bin/init-secrets.sh`         | Generates secrets into `secrets/` and copies the client secrets from `fgv-infra-deploy` |
| `bin/backup-db.sh`            | Dumps the database into `backups/`, pruning dumps older than 14 days       |
| `bin/backup-media.sh`         | Backs up originals, subtitles and uploaded posters with restic             |

| `.env` variable | Image                          | Source repo           |
|-----------------|--------------------------------|-----------------------|
| `API_IMAGE`     | `bloomper/fgv-spexflix-server` | `fgv-spexflix-server` (API and worker) |
| `WEB_IMAGE`     | `bloomper/fgv-spexflix-web`    | `fgv-spexflix-web`    |

## 1. Host

- `fgv-infra-deploy` running with a realm that has the `fgv-spexflix` and `fgv-spexflix-service` clients. Its `.env`
  names this deployment's `WEB_HOST` as `SPEXFLIX_WEB_HOST`. On staging, its tailnet containers (`compose.tailnet.yaml`)
  run; on production, its edge proxy (`compose.edge.yaml`, whose `.env` names `MEDIA_HOST` as `SPEXFLIX_MEDIA_HOST`) or
  production's own reverse proxy.
- `fgv-spexipedia-deploy` running: Spexflix reads spex from Spexipedia and follows its change feed. Its sample data adds
  Spexflix as a recipient of change notices; in production an admin adds it under *Administration → Mottagare av
  ändringar* (`fgv-spexflix-service`, `http://spexflix-api:8080/api/sync/notify`).
- `fgv-infra-deploy`'s `bin/seed-users.sh` run, for the sample users and their roles.
- Optionally `fgv-spexify-deploy`, for links between chapters and tracks.
- Enough disk for the media: a full show of two and a half hours takes about 10 GB of renditions plus its original.
- CPU for transcoding: the worker uses at most `WORKER_CPUS` and runs ffmpeg at low priority.

## 2. Cloudflare (staging only)

Only staging uses Cloudflare. On production, skip this section and point `WEB_HOST`, `API_HOST` and `MEDIA_HOST` at
production's reverse proxy (see *Production*).

1. Create a tunnel (Networking → Tunnels → *Create a tunnel* → Cloudflared), e.g. `fgv-spexflix-staging`, and copy
   its token.
2. On the tunnel's **Routes** tab, add a published application for each row below:

   | Hostname     | Service URL                 |
   |--------------|-----------------------------|
   | `WEB_HOST`   | `http://spexflix-web:3000`  |
   | `API_HOST`   | `http://spexflix-api:8080`  |

3. Restrict `WEB_HOST` to testers with Cloudflare Access, as `spexregister-deploy`'s README describes. Leave `API_HOST`
   unprotected, as Spexregister's: the API already requires a Keycloak token.

`MEDIA_HOST` is not on Cloudflare: it is the Funnel name of `tailnet-spexflix-media`, e.g.
`spexflix-media-staging.tail1234.ts.net` (see *Tailnet* in `fgv-infra-deploy`). Its addresses are signed and expire.

## 3. Checkout and configuration

```shell
git clone https://github.com/bloomper/fgv-spexflix-deploy.git
cd fgv-spexflix-deploy

cp staging.env.example .env          # set the hostnames
bin/init-secrets.sh                  # copies the client secrets from ../fgv-infra-deploy
nano secrets/cloudflared.env         # staging only: TUNNEL_TOKEN=<token from step 2>
mkdir -p data/api/log_data data/worker/log_data data/media/hls data/imports
sudo chown -R 1000:1000 data
docker compose up -d
```

| Variable                          | Purpose                                                                      |
|-----------------------------------|------------------------------------------------------------------------------|
| `WEB_HOST`                        | Spexflix's address                                                           |
| `API_HOST`                        | Public address of the API: GraphQL, uploads and `/docs`                      |
| `MEDIA_HOST`                      | The media hostname: on staging the Funnel name of `tailnet-spexflix-media`    |
| `KEYCLOAK_HOST`, `KEYCLOAK_REALM` | Keycloak's public address and realm                                          |
| `WORKER_CPUS`                     | CPUs the worker may use                                                      |
| `MAX_UPLOAD_SIZE`                 | The largest upload the deployment accepts; admins can lower it in the web    |
| `SPEXIPEDIA_GRAPHQL_URL`          | Spexipedia's GraphQL endpoint on the shared network: spex and the change feed |
| `SPEXREGISTER_GRAPHQL_URL`        | Spexregister's GraphQL endpoint on the shared network (default `http://spexregister-api:8080/api/graphql`), asked with `fgv-spexflix-service`'s role `MEDIA` which spex a member was active in, for videos for participants, and for the spexare credited on videos; empty shows those videos to editors only and leaves credited spexare unnamed |
| `SPEXIPEDIA_WEB_URL`              | Spexipedia's web, for the application switcher, and the origin `spexflix-media` allows (CORS) for the videos on Spexipedia's spex pages; an origin, without a path |
| `SPEXIFY_GRAPHQL_URL`, `SPEXIFY_WEB_URL` | Spexify, for links between chapters and tracks (`http://spexify-api:8080/api/graphql` when unset; empty without Spexify); also the application switcher |
| `SPEXREGISTER_WEB_URL`            | Spexregister's web, for links to a spex; also the application switcher       |
| `REVIVAL_WEB_URL`             | Nyuppsättning's web, for the application switcher                            |
| `SPEXGRAM_WEB_URL`, `ARCHIVE_WEB_URL` | Spexgram's and Spexarkiv's webs, for the application switcher         |
| `MEDIA_DIR`                       | The host's folder for the videos (default `./data/media`); see *Media on another disk* |
| `API_IMPORT_SAMPLE_DATA`          | `true` on staging only: replaces all data at every start                     |
| `API_SAMPLE_DATA_SIZE`, `API_SAMPLE_DATA_PREPROCESSED` | `small` or `large`; `true` to process every sample video at start |
| `SUPPORT_EMAIL`, `FEEDBACK_EMAIL` | Shown on the Support and About pages                                         |
| `UMAMI_WEBSITE_ID`                | Umami website for `WEB_HOST`; without it the web sends no statistics         |

For visitor statistics, run `bin/configure-umami.sh` in `fgv-infra-deploy` (see *Umami* in its README). It adds a
website `SPEXFLIX_NAME` for `SPEXFLIX_WEB_HOST` and prints its ID; put that ID in `UMAMI_WEBSITE_ID`. The web
serves Umami's tracker as `/stats/script.js` and forwards events through `/stats/api/send`, so browsers only talk to
`WEB_HOST`. Leave the ID empty to send nothing.

`API_MEDIA_SIGNING_KEY` is shared by the API, which signs playback addresses, and `spexflix-media`, which checks them.
Changing it invalidates every address handed out, which only makes open players ask for new ones.

## Media

Everything lies under `MEDIA_DIR` (`data/media/` by default), mounted into the API and the worker; `spexflix-media` mounts only its `hls/`
read-only:

| Folder       | Content                                                         | Back up |
|--------------|-----------------------------------------------------------------|---------|
| `originals/` | The uploaded files, the archive copies                          | Yes     |
| `hls/`       | Renditions, thumbnails, posters and subtitles                   | Subtitles and uploaded posters; renditions can be remade |
| `uploads/`   | Unfinished uploads, deleted after 24 hours                      | No      |

### Media on another disk

`MEDIA_DIR` in `.env` moves the videos to another disk or a network share, e.g. `MEDIA_DIR=/mnt/media/fgv/spexflix`.
Without it they lie in `data/media/`. The database, imports and logs stay on the local disk;
databases don't belong on a network share.

```shell
sudo mkdir -p /mnt/media/fgv/spexflix/hls
sudo chown -R 1000:1000 /mnt/media/fgv/spexflix
```

The containers write as UID 1000. An NFS server may refuse `chown` from root; set the owner on the server then.

Use a folder below the mount point, not the mount point itself. Docker doesn't create a missing `MEDIA_DIR`, so the
containers fail to start when the disk isn't mounted instead of writing to the local disk. Docker doesn't try again by
itself, so let it wait for the mount when the host starts, with `sudo systemctl edit docker`:

```ini
[Unit]
RequiresMountsFor=/mnt/media
```

To move an existing deployment: `docker compose down`, copy with `sudo rsync -aH data/media/ <MEDIA_DIR>/`, set
`MEDIA_DIR`, and `docker compose up -d`. Delete the old folder when everything works.

## First start

The API creates its tables, and on staging (`API_IMPORT_SAMPLE_DATA=true`) replaces all data with sample data built on
Spexipedia's sample spex, which the worker then processes; see *Sample data* in `fgv-spexflix-server`'s README for
the users, which are `fgv-infra-deploy`'s.

## Memory

Every application shares the host, so the Java processes have memory limits and MySQL is kept small. The API's Java heap
is half of its memory limit and uses the serial garbage collector, which suits small heaps and gives memory back. An
`OutOfMemoryError` ends the process and Docker starts it again, so look for restarts (`docker compose ps`) and raise the
limit if they happen. MySQL runs without the Performance Schema and the binary log (backups use `mysqldump`), which
halves its memory.

| Variable | Default | Purpose |
|---|---|---|
| `API_MEMORY` | `768m` | The API's memory limit |
| `WORKER_MEMORY` | `1536m` | The worker's memory limit; ffmpeg counts against it, so the heap is only 25% of it |
| `MYSQL_BUFFER_POOL_SIZE` | `128M` | InnoDB's buffer pool; raise it when the database outgrows it |

## Production

- `.env` from `production.env.example`: `DEPLOY_ENV=production` (the API then refuses sample data),
  `API_IMPORT_SAMPLE_DATA=false`, and images pinned to release versions.
- No Cloudflare: `COMPOSE_FILE` leaves out `compose.tunnel.yaml` and needs no `secrets/cloudflared.env`. Production's
  own reverse proxy terminates TLS and forwards `WEB_HOST` to `spexflix-web:3000` (tus chunks of up to 50 MB),
  `API_HOST` to `spexflix-api:8080` and `MEDIA_HOST` to `spexflix-media:80` (GET and HEAD only), as
  `fgv-infra-deploy`'s *Edge proxy* describes.
- `bin/backup-db.sh` and `bin/backup-media.sh` in cron, with `backups/` copied off the host.
- The old Spexflix's videos are moved in once with `fgv-spexflix-migration`, when they are found.

## Troubleshooting

| Symptom                                           | Cause                                                                       |
|---------------------------------------------------|-----------------------------------------------------------------------------|
| Videos don't play; the browser shows 403 from `MEDIA_HOST` | `API_MEDIA_SIGNING_KEY` differs between the API and `spexflix-media`, or the clocks differ |
| Videos don't play; the console names a Content Security Policy | `MEDIA_HOST` changed without restarting `spexflix-web`             |
| Videos don't play; `MEDIA_HOST` can't be reached (staging) | `tailnet-spexflix-media` isn't running or logged in (see its log), or Funnel isn't allowed for `tag:fgv-staging` |
| Casting connects, but the TV shows an error       | The Chromecast can't reach `MEDIA_HOST` (e.g. staging without Funnel), or `spexflix-media` runs an old configuration without the Cast origin |
| Videos stay "processing"                          | `spexflix-worker` is down; see *Bearbetning* under *Redigera*               |
| Login fails with "Invalid parameter: redirect_uri" | `SPEXFLIX_WEB_HOST` in `fgv-infra-deploy` doesn't match `WEB_HOST`         |

[1]: https://github.com/bloomper/spexregister-deploy
[2]: https://github.com/bloomper/fgv-infra-deploy
