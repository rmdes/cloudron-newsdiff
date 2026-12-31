# CLAUDE.md — cloudron-newsdiff

Cloudron packaging for [NewsDiff](https://github.com/rmdes/newsdiff).
The app source lives in the `newsdiff/` git submodule. This repo only contains deployment files.

## Repository Layout

```
cloudron-newsdiff/
├── newsdiff/            # git submodule — rmdes/newsdiff (app source)
├── Dockerfile           # cloudron/base:5.0.0, builds from newsdiff/ submodule
├── CloudronManifest.json
├── start.sh             # entrypoint: maps Cloudron env vars, runs migrations, starts processes
├── nginx.conf           # reverse proxy: ActivityPub paths → Botkit, everything else → SvelteKit
└── env.sh.template      # user-editable credentials (copied to localstorage on first run)
```

## Commands

The Cloudron CLI (9.x) has no `cloudron build`. Build and push the image with
Docker, then point the app at it. `<image>` is a repository you can push to,
for example `docker.io/<user>/com.newsdiff.app`.

### First-time install

```bash
# 1. Clone with submodule
git clone --recurse-submodules https://github.com/rmdes/cloudron-newsdiff.git
cd cloudron-newsdiff

# 2. Build and push the image, tagged with time and commit
TAG=<image>:$(date +%Y%m%d-%H%M%S)-$(git rev-parse --short=9 HEAD)
docker build -t $TAG . && docker push $TAG

# 3. Install on Cloudron
cloudron install --image $TAG --location <subdomain.yourdomain.com>
```

### Update the app code (pull new commits from rmdes/newsdiff)

```bash
# 1. Pin the submodule to the new app commit
git -C newsdiff fetch origin && git -C newsdiff checkout <commit>
git add newsdiff
git commit -m "chore: bump newsdiff to <short commit> (<what changed>)"
git push

# 2. Build, push and update the running app (cloudron list shows the app id)
TAG=<image>:$(date +%Y%m%d-%H%M%S)-$(git rev-parse --short=9 HEAD)
docker build -t $TAG . && docker push $TAG
cloudron update --app <app-id> --image $TAG

# 3. Check that it started
cloudron logs --app <app-id> --lines 200 | grep -E "Migrations complete|Started feed poller"
```

### Maintenance on the running app

```bash
# Database
cloudron exec --app <app-id> -- bash -c 'psql "$CLOUDRON_POSTGRESQL_URL"'

# Re-judge stored diffs after a change to the noise filter (dry run; add --apply to write).
# Always give --from-id: older diffs include one-off batches that must stay hidden.
cloudron exec --app <app-id> -- bash -c 'cd /app/code && export DATABASE_URL="${DATABASE_URL:-$CLOUDRON_POSTGRESQL_URL}" REDIS_URL="${REDIS_URL:-$CLOUDRON_REDIS_URL}"; npx tsx scripts/recompute-boring.ts --from-id=<id>'
```

### Check current submodule version

```bash
git submodule status
# shows the pinned commit SHA and whether it's ahead/behind
```

## How start.sh works

On every container start, `start.sh`:
1. Creates required directories under `/app/data/` and `/run/`
2. Copies `env.sh.template` to `/app/data/config/env.sh` on first run (localstorage)
3. Sources `/app/data/config/env.sh` for user-supplied credentials (Bluesky, bot identity)
4. Maps Cloudron addon env vars (`CLOUDRON_POSTGRESQL_*`, `CLOUDRON_REDIS_*`, etc.) to app vars
5. Runs DB migrations via `node --import tsx/esm src/lib/server/db/migrate.ts`
6. Starts nginx (port 8000, public), Botkit (port 8001), and SvelteKit (port 3000)
7. Uses `wait -n` — if any process exits, the container stops

## Cloudron Addons

| Addon | Env vars injected | Used for |
|-------|------------------|---------|
| `postgresql` | `CLOUDRON_POSTGRESQL_*` | Database |
| `redis` | `CLOUDRON_REDIS_*` | BullMQ job queue |
| `localstorage` | `CLOUDRON_DATA_DIR` | Bot profile config + uploaded images |
| `oidc` | `CLOUDRON_OIDC_*` | Protects `/feeds` and `/bot/profile` |

## Configuring Social Credentials

After install, edit `/app/data/config/env.sh` via the Cloudron file manager:

```bash
export BLUESKY_HANDLE="yourhandle.bsky.social"
export BLUESKY_PASSWORD="xxxx-xxxx-xxxx-xxxx"
export BOT_USERNAME="bot"
export BOT_NAME="NewsDiff Bot"
```

Restart the app for changes to take effect.
