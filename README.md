# mirror-images

Container images for the mirrorsapac Linux mirrors.

| Image | What it does |
|---|---|
| `ghcr.io/mirrors-apac/mirror-sync` | runs one sync of one mirror into `/data`, then exits. Used by the mirror operator in `turn-operator` |
| `ghcr.io/mirrors-apac/mirror-rsyncd` | serves the mirrors read-only over rsync on port 8873, from the configuration at `/etc/rsyncd/rsyncd.conf` |

Both run without root on `linux/amd64` and `linux/arm64`.

## mirror-sync

| Variable | Default | Meaning |
|---|---|---|
| `MIRROR` | required | name used in the log and the result |
| `UPSTREAMS` | required | rsync URLs separated by spaces, tried in order |
| `METHOD` | `rsync` | `rsync`, `two-stage` (Ubuntu) or `ftpsync` (Debian) |
| `TARGET` | `/data` | folder to sync into |
| `CHECK_FILE` | none | file compared first; the sync is skipped when it has not changed |
| `UPDATES` | `delayed` | `direct` keeps finished files when a large sync is interrupted |
| `RSYNC_OPTIONS` | none | extra rsync options |
| `BWLIMIT` | none | rsync bandwidth limit |
| `DROP_ATTEMPTS`, `DROP_WAIT` | `10`, `60` | tries, and seconds between them, when an upstream drops the connection; only with `UPDATES=direct` |

The result is one JSON object in the log and in the termination message. The image exits 0 when the mirror is synced or unchanged, 75 when another sync holds the lock, and 1 on failure.

## Testing

```
docker build -t mirror-rsyncd:dev images/rsyncd
docker build -t mirror-sync:dev images/sync
images/rsyncd/test.sh mirror-rsyncd:dev
images/sync/test.sh mirror-sync:dev mirror-rsyncd:dev
```

## Releasing

Each image has its own version. Pushing the tag `mirror-sync-v<version>` or `mirror-rsyncd-v<version>` tests both images and publishes that one to GHCR.
