# GravityMon Telegram Bot

## Current deployment status (2026-12-03)

- The VPS inventory records Brewery (Hostkey, Reykjavík) as retired since 2026-11-11. SSH on port 522 refused the latest connection. Latva was shut down on 2026-08-04, including its ESP forwarder.
- No replacement deployment has been verified. The last documented full SQLite database held 17,631 readings on Brewery. Searches on mini01, Angelos2 and Tropy II found no copy in the directories checked.
- The replacement bundle targets Ubuntu 22.04 or 26.04 LTS on amd64. Its private archive contains the image, Compose file, setup script, runtime configuration and operator instructions. The public webhook uses HTTPS through nginx. The API binds to loopback port 8080 with this bundle.
- The existing Telegram token was verified with Telegram getMe. The new bot can start with an empty database. Depending on whether the old database is recovered, users may need to rejoin the allowlist and send /start to restore subscriptions.
- The remaining sections describe the retired deployment. Treat their host addresses and commands as historical context.

## Webhook credential exposure (2026-12-03)

- GitGuardian reported a bearer token in the GitHub repository. The exposed `API_TOKEN` was found in a historical revision of this file. GitHub's `main` history was rewritten and verified at `23ec473` with the value removed. Older clones and cached commit pages may still retain it.
- The private replacement archive already contains a different webhook token. Use that token for the replacement server and configure the same value on the ESP. Keep the runtime configuration and archive private.
- No active replacement was available to verify that the exposed token is rejected. When bringing up the replacement, send a valid iSpindel payload over HTTPS and verify that the old token returns HTTP 401 and the current token returns HTTP 200. The Telegram bot uses a separate credential.

## Historical deployment on Brewery (from 2026-07-29)

**The project runs exclusively on Brewery, `194.247.182.8`.** gravitymon on latva was **deprecated 2026-07-29** — containers stopped and set `restart=no`.

| | **Brewery** — the live system |
|---|---|
| Address | `194.247.182.8` |
| SSH | port **522**, password auth (see Access below) |
| Path | `/opt/gravitymon/` |
| Webhook | `http://194.247.182.8:8080/api/v1/webhook` |
| Runs how | **docker compose** + `docker-compose.override.yml` (publishes `0.0.0.0:8080`) |
| `gravitymon-api` | ✅ up, healthy |
| `gravitymon-bot` | ✅ polling — holds the Telegram token |
| Data | 17,243 readings, migrated from latva 2026-07-29 |

### ⚠️ latva is still in the data path — as a dumb forwarder

The ESP device was **mid-brew and could not be reconfigured**, and it still POSTs to `77.73.238.251:8080`. So latva's nginx vhost was rewritten to proxy `:8080` straight to Brewery. **No gravitymon application logic remains on latva** — no containers, no database writes.

```
ESP → latva nginx:8080 (forward only) → Brewery :8080 → FastAPI → SQLite
```

- Config: `/etc/nginx/sites-available/gravitymon` (backup: `.bak-predeprecate-20260729`)
- The `Authorization: Bearer` header passes through unchanged, so the device needed no edits
- ✅ Verified end-to-end 2026-07-29: POST to `http://77.73.238.251:8080/api/v1/webhook` → logged by Brewery as arriving from `77.73.238.251`, `200 OK`, row written

**This is temporary.** Once the brew ends, repoint the ESP to `http://194.247.182.8:8080/api/v1/webhook` and **delete latva's vhost entirely**. Until then latva remains a single point of failure for ingest — if it dies, data stops even though the app is elsewhere.

### 🚨 One bot token — never run two bots

`TELEGRAM_BOT_TOKEN` exists in **both** hosts' `.env`. Telegram allows exactly **one** `getUpdates` poller per token; a second makes both fail with `TelegramConflictError: Conflict: terminated by other getUpdates request`.

latva's bot is stopped **and** set `restart=no`, so it will not resurrect on reboot. **Do not start it.**

⚠️ **This failure hides.** Only *receiving* breaks — `sendMessage` still works, so daily reports and alerts keep arriving on schedule while every command and inline button is silently dead. It cost ~9 hours on 2026-07-28/29 before anyone noticed. **Diagnose by grepping container logs for `ConflictError`, not by checking whether messages arrive.**

### Brewery memory — ✅ swap added 2026-07-29

891 MB RAM, **now backed by 1 GB of swap** (was none), ~220 MB RAM available with everything running (`gravitymon-bot` 186 MB, `gravitymon-api` 64 MB, `telemt` 38 MB). The DB holds 17,243 readings instead of 19, so matplotlib graph rendering is far heavier than when this box was sized. Before the swap, an OOM would have targeted `gravitymon-bot` first but could have taken `telemt` — **the MTProto proxy the owner wants kept running** — as collateral. There is now a 1 GB cushion before the kernel has to kill anything.

- `/swapfile` — **already existed**, 1 GiB, `600`, valid `SWAPSPACE2` signature, **dated Aug 2024**. Someone created it and never ran `swapon` or added an fstab entry, so the box ran with zero swap for ~2 years. It was only *enabled*, not created — nothing was overwritten.
- Persisted in `/etc/fstab` (`/swapfile none swap sw 0 0`); verified by `swapoff` → `swapon -a`, which brought it back from the fstab line alone, so it survives reboot.
- `vm.swappiness=10` in `/etc/sysctl.d/99-swappiness.conf` — swap is **OOM insurance, not routine paging**. Default 60 would page too eagerly on a box this small.
- `/etc/fstab` backed up to `/etc/fstab.bak-preswap-20260729`.
- ✅ **`telemt` unaffected** — verified `RestartCount=0`, `StartedAt=2026-06-05`, still healthy, `:443` still bound v4+v6. Enabling swap restarts nothing and touches no networking.

⚠️ The swapfile predates the user being given this VPS, so it was likely the provider's or a prior operator's. No config suggested it was deliberately disabled, but it is **someone else's machine** — worth mentioning to the owner.

**To revert:** `swapoff /swapfile`, remove the fstab line, delete `/etc/sysctl.d/99-swappiness.conf`. Leave the file itself in place.

### Rollback

latva still has its containers (stopped) and `/opt/gravitymon/data/gravitymon.db` intact as of the cutover. To revert: restore `nginx/gravitymon.bak-predeprecate-20260729`, `docker update --restart=unless-stopped` + `docker start` both containers on latva, and **stop Brewery's bot first**.

### Access
- **latva:** `ssh latva` (key auth) — only for the nginx forwarder now; the app is gone from this box
- **Brewery:** not the user's box; no SSH key installed by design. `sshpass -e ssh -p 522 -o PreferredAuthentications=password -o PubkeyAuthentication=no root@194.247.182.8`. Credentials in the vps project's memory `reference_brewery_creds.md`. It also runs a Telegram MTProto proxy (`telemt`) on `:443` that **must be left alone**. No `sqlite3` binary — query via `docker exec gravitymon-api python -c "import sqlite3; ..."` against `/data/gravitymon.db`.

### Webhook auth (enabled 2026-06-24)
`API_TOKEN` is set in both hosts' `.env` — **the same token**, so the ESP's header works against either. The webhook rejects POSTs without `Authorization: Bearer <API_TOKEN>` (401). The token was stored in the server .env. To disable, remove the `API_TOKEN=` line and **recreate** the api container (`docker restart` does not re-read `--env-file`; on Brewery use `docker compose up -d --force-recreate`).

⚠️ **Auth is checked *inside* the handler, after body validation** — a malformed body returns **422 without the token being examined**, so junk JSON makes an authenticated endpoint look open. Always probe with a *valid* iSpindel payload.

### ESP device
- Posts to **latva's IP** from `176.118.32.32` (`User-Agent: ESP8266HTTPClient`), ~14-minute interval — **now forwarded to Brewery** by latva's nginx. The device itself is unchanged.
- 🔴 **OPEN: repoint the ESP to `http://194.247.182.8:8080/api/v1/webhook`** once the current brew finishes and the device can be reached on its LAN. The auth header does not change. Then delete latva's forwarder vhost. **Until this is done, latva remains a single point of failure for ingest** despite the app living on Brewery.
- ❌ **Older notes in this file claimed the ESP still pointed at the dead `37.233.84.77` bridge and had "no path to latva" — that was wrong.** It was repointed to latva at some earlier date and has been delivering data all along.
- Repointing it to Brewery is only needed if Brewery becomes primary. Requires LAN access to the device.
- ⚠️ **`b23ff9` has a flaky uplink** — battery healthy (3.97 V) but repeated dropouts (23 min, 5 h 11 m, 2 h 45 m, 10 h 14 m across 2026-07-26→28) and silent since 2026-07-29 02:11 UTC. Device-side, not a server fault.

- **Retired servers:** 213.139.210.66, 37.233.84.77 (fully gone — IP reassigned), 193.233.204.221

## Architecture

Everything runs on **Brewery**. There is **no nginx** there — the container publishes `:8080` itself.

```
ESP ──┬─► latva nginx:8080 ─(forward only, temporary)─┐
      │                                                ├─► Brewery :8080 → FastAPI:5000 → SQLite
      └─► (after repointing, direct) ─────────────────┘                          ↓
                                                                  Telegram Bot (polling, holds token)
                                                                            ↓
                                                                  APScheduler (daily reports)
```

- Published by `docker-compose.override.yml` (`0.0.0.0:8080:5000`) so the repo's own compose file stays untouched
- Port **443 is unavailable** (the `telemt` proxy holds it), so gravitymon cannot have a normal TLS vhost here — plain HTTP on 8080, same as latva was
- **No UFW on Brewery** by design, and Docker's published-port DNAT would bypass it anyway
- On latva only `/etc/nginx/sites-available/gravitymon` remains, as a proxy to Brewery. Its containers are stopped with `restart=no`; `/opt/gravitymon` and its DB are left on disk as a rollback target.

## Key Files
| File | Purpose |
|------|---------|
| `app/bot.py` | Telegram bot + inline keyboards |
| `app/main.py` | FastAPI webhook server |
| `app/database.py` | SQLite operations |
| `app/graphs.py` | Matplotlib charts (0.0025 SG scale) |
| `app/alerts.py` | Battery alert system |
| `app/daily_report.py` | Daily report generation |
| `app/scheduler.py` | APScheduler for daily reports |

## Bot Commands
| Command | Action |
|---------|--------|
| `/start` | Dashboard + auto-subscribe |
| `/status` | Current readings |
| `/graph` | Generate charts |
| `/report` | Test daily report |
| `/subscribe` | Enable notifications |
| `/unsubscribe` | Disable notifications |

### Admin Commands (master admin only)
| Command | Action |
|---------|--------|
| `/users` | List all allowed user IDs |
| `/adduser <id>` | Add user to whitelist |
| `/rmuser <id>` | Remove user (cannot remove master admin) |

### Admin Panel (inline buttons)
- Main menu shows **⚙️ Админ** button for master admin only
- Admin panel displays all whitelisted users with Telegram names
- **❌** button to remove a user (master admin cannot be removed)
- **➕ Добавить** button to add a user by chat_id

## Daily Report
- **Schedule:** 08:00 UTC+7 (01:00 UTC)
- **Recipients:** All subscribers
- **Content:** 24h stats, fermentation status, battery, missed packets
- **Numbered headers (2026-07-17):** the scheduler passes a 1-based `device_number` to `generate_daily_report()`, so each message header reads `📱 Устройство N: <name>`. Order follows `get_all_devices(watched_only=False)`. `/report` (single default device) passes no number and stays unnumbered.

## Alert Thresholds
| Level | Voltage | Cooldown |
|-------|---------|----------|
| Low | ≤ 3.3V | 6 hours |
| Critical | ≤ 3.1V | 6 hours |

## Deployment — Brewery

- **Code:** `git clone` of `gutugo/ESP_gravitymon_bot` at `/opt/gravitymon`
- **At commit:** `8ba7021` (PR #5) — ⚠️ **2 behind `origin/main`** (`7ccab90`)
- **Orchestration:** `docker compose` + `docker-compose.override.yml`

✅ The old `server` git remote (S1's dead bare repo) **has been removed** — `origin` → GitHub is the only remote.

⚠️ **Brewery is missing PR #6 and PR #7** — the blank-`MASTER_ADMIN` startup crash fix and the pinned `requirements.txt`. Harmless today because its `.env` already has a valid `MASTER_ADMIN`, but a rebuild should `git pull` first.

⚠️ **`--env-file` / env changes only apply on container *creation*.** `docker restart` silently keeps old values — use `docker compose up -d --force-recreate`. Note `--force-recreate bot` **also recreates `api`** via `depends_on`, briefly dropping the webhook.

```bash
BREW="sshpass -e ssh -p 522 -o PreferredAuthentications=password -o PubkeyAuthentication=no root@194.247.182.8"

# Logs
$BREW "docker logs gravitymon-api --tail 50"
$BREW "docker logs gravitymon-bot --tail 50"

# Bot health — 0 means healthy
$BREW "docker logs gravitymon-bot --since 5m 2>&1 | grep -c ConflictError"

# DB (no sqlite3 binary on the host)
$BREW "docker exec gravitymon-api python -c \"import sqlite3; c=sqlite3.connect('/data/gravitymon.db'); print(c.execute('SELECT COUNT(*) FROM readings').fetchone())\""

# latva forwarder (nginx only — no app there any more)
ssh latva "nginx -t && systemctl reload nginx"
```

### Historic: the latva → Brewery data migration (2026-07-29)

Kept because the method matters if it is ever repeated. `sqlite3 .backup` for a consistent snapshot of the hot file — **never `cp`/`rsync`**, which lost readings during the 2026-05-07 S1→latva cutover — then MD5-verified across the transfer, containers stopped during the swap:

```bash
ssh latva "sqlite3 /opt/gravitymon/data/gravitymon.db \".backup '/root/snap.db'\""
# relay via laptop, verify md5 both ends, then on Brewery:
#   docker compose stop && install -m 644 /root/snap.db data/gravitymon.db && docker compose start
```

latva's `.env` was deliberately **not** copied — Brewery's carries all three `ALLOWED_USERS` where latva had one, and every other key is identical.

### Container run commands (latva — DEPRECATED, kept for rollback only)
```bash
docker network create gravitymon-net  # one-time

docker run -d --name gravitymon-api \
  --restart unless-stopped \
  --network gravitymon-net \
  -p 127.0.0.1:5000:5000 \
  --env-file /opt/gravitymon/.env \
  -e DATABASE_URL=/data/gravitymon.db \
  -v /opt/gravitymon/data:/data \
  gravitymon-bot:latest \
  python main.py

docker run -d --name gravitymon-bot \
  --restart unless-stopped \
  --network gravitymon-net \
  --env-file /opt/gravitymon/.env \
  -e DATABASE_URL=/data/gravitymon.db \
  -v /opt/gravitymon/data:/data \
  gravitymon-bot:latest \
  python bot.py
```

## Timezone
All timestamps use **UTC+7**. DB stores UTC, converted for display.

## Test Commands
```bash
# Send test data (via bridge — works until S1 is decommissioned)
curl -X POST http://77.73.238.251:8080/api/v1/webhook \
  -H "Content-Type: application/json" \
  -d '{"name":"708_1_SG","ID":"0081a7","temperature":20.5,"temp_units":"C","gravity":1.025,"battery":3.89,"RSSI":-65,"interval":900}'

# Send test daily report
docker exec gravitymon-bot python -c "
import asyncio
from daily_report import generate_daily_report
from alerts import send_telegram_message
import database
async def test():
    await database.init_db()
    device = await database.get_default_device()
    report = await generate_daily_report(device['device_id'], device['name'])
    await send_telegram_message(167129794, report)
asyncio.run(test())"
```

## Access Control
- **Master admin** (`MASTER_ADMIN` env var): always allowed, can manage whitelist
- **Whitelist** stored in `allowed_users` DB table, seeded from `ALLOWED_USERS` env on first run
- Cached in memory, refreshed on `/adduser` and `/rmuser`

## Device Watched Toggle
- `devices.watched` column (INTEGER DEFAULT 1) — controls whether a device generates alerts, daily reports, and Excel exports
- Unwatched devices still accept webhook data and store readings — they're just silent
- Toggle via 👁/👁‍🗨 button in the devices list (📱 Устройства)
- `get_all_devices(watched_only=True)` filters by default; bot device list passes `watched_only=False`
- `get_default_device()` only returns watched devices

## Database Tables
- `devices` - ESP devices (includes `watched` flag)
- `readings` - sensor data
- `subscribers` - notification recipients
- `alerts_sent` - cooldown tracking
- `allowed_users` - bot access whitelist

## ESP Configuration
- Webhook URL must be set on the ESP device via its web interface
- **Configuration** → **Push Targets** → **HTTP Post**
  - URL: `http://77.73.238.251:8080/api/v1/webhook`
  - Header 1: `Content-Type: application/json`
  - Header 2: `Authorization: Bearer <API_TOKEN>` ← **required now** (from the server .env)
  - Format: iSpindel
- ✅ ~~**ACTION REQUIRED:** the ESP still has the dead `37.233.84.77` URL and has not reached latva since the S1 bridge died.~~ **Withdrawn 2026-07-29 — this was never true.** nginx logs on latva show the device POSTing successfully from `176.118.32.32` at ~14-min intervals with HTTP 200. It was repointed to latva at some point and 17,243 readings have arrived. The only reason to touch the device now is to move it to Brewery.
- To point it at **Brewery** instead: same auth header, URL becomes `http://194.247.182.8:8080/api/v1/webhook`. Requires LAN access to the device.
- See `ESP_CONFIGURATION.md` for full instructions

## Security
- **Never** commit tokens, passwords, or secrets to git
- `.env` and `CLAUDE.md` are in `.gitignore` — sensitive data stays local
- **Webhook auth enabled 2026-06-24:** `API_TOKEN` set in **both** hosts' `.env` (same value); webhook returns 401 without `Authorization: Bearer <API_TOKEN>`. The token was stored in the server .env.
- Bot token was leaked in orphaned GitHub commit `fc13007` (initial commit of `install.sh`) — token revoked and rotated on 2026-02-16
- Old server password was in `.claude/settings.local.json` — cleaned up
- ⚠️ **Webhook is plain HTTP on both hosts**, so the ESP's Bearer token crosses the internet in cleartext on every POST. Treat it as interceptable.
- ⚠️ **Brewery's root password was shared in plaintext chat and should be rotated.** That box has password-only SSH on port 522, no fail2ban and no firewall, and is being actively brute-forced (660 failed attempts in 7 days as of 2026-07-28). It is not the user's machine — hardening is the owner's call, not ours.

## Recent Changes (2026-07-29)

### latva DEPRECATED — Brewery is now the only live host
- Per user decision, gravitymon runs **exclusively on Brewery** (`194.247.182.8`).
- Cutover order (matters — the shared bot token allows only one poller): stop latva's bot → start Brewery's bot and verify 0 conflicts → repoint latva's nginx → stop latva's api. Ingest was never interrupted.
- Both latva containers are `Exited (0)` **and set `restart=no`**, so neither returns on reboot. `/opt/gravitymon` and its 2.4 MB DB are left on disk as a rollback target; nothing was deleted.
- **latva's nginx `:8080` now forwards to Brewery** — the ESP is mid-brew and could not be repointed, so it still posts to `77.73.238.251`. Old vhost saved at `gravitymon.bak-predeprecate-20260729`.
- ✅ Verified end-to-end: `POST http://77.73.238.251:8080/api/v1/webhook` with the Bearer token → Brewery logged it arriving from `77.73.238.251`, `200 OK`, row written. Test device `fwd001` created and then deleted; DB back to 17,243 readings, 2 devices, `integrity_check: ok`.
- ~~⚠️ **Brewery has ~245 MB free and no swap** with everything running. It is now the sole production system holding a 17k-reading DB, so graph rendering is much heavier than when it was sized as a standby. An OOM would hit `gravitymon-bot` first and could take `telemt` with it.~~ ✅ **Resolved later the same day — 1 GB of swap enabled.** See *Brewery memory* above.

### Swap enabled on Brewery — the OOM risk is now covered
- The box ran with **zero swap** on 891 MB RAM while being the sole production host for a 17k-reading DB. Enabled 1 GB, `vm.swappiness=10`, persisted in fstab. Full detail in *Brewery memory* near the top.
- **The swapfile was already there** — `/swapfile`, 1 GiB, correct perms, valid swap signature, **dated Aug 2024**. It had simply never been `swapon`'d and had no fstab entry, so it sat inert for ~2 years. The fix cost one command; nothing was created or overwritten. **Check `blkid /swapfile` before assuming a missing swapfile needs `mkswap`.**
- ✅ `telemt` verified untouched (`RestartCount=0`, `StartedAt=2026-06-05`, `:443` still bound). Enabling swap restarts no service and changes no networking.

### Health check 2026-07-29 08:00 UTC — app healthy, device offline
- All server-side checks green: api healthy, bot polling with **0 `ConflictError`**, scheduler running both jobs, DB `integrity_check: ok` at 17,243 readings, webhook alive on **both** paths (probed with a deliberately *bad* token → `401`, so nothing was written).
- 🔴 **`b23ff9` silent since `2026-07-29 02:11:17 UTC`** (~6 h, ~24 missed packets). **Device-side, confirmed:** latva's nginx log shows the ESP's last POST was *also* 02:11:17 — nothing arrived to forward — and Brewery's api log shows **no ESP POSTs at all, no rejections**. Battery healthy at 3.97 V, so not power. Consistent with the documented flaky uplink.
- Offline alerting **works** — `device_offline` fired 21:40 and 03:40 on the 6 h cooldown.
- Last data before silence looked normal: SG 1.0244 → 1.0229 overnight at 19 °C.
- Background noise: Brewery's open `:8080` takes constant internet scanning (`/api/admin/token`, `/goform/`, `/mcp` probes). All `404`, nothing through — but it is unfirewalled.

### latva was never lost — and its data was recovered
- latva had been recorded as **permanently destroyed** by the Beget/EU-sanctions outage on 2026-07-28, with the gravitymon SQLite written off as unrecoverable. **Wrong.** `journalctl --list-boots` shows a **2h48m outage** (down `11:33:55 UTC`, back `14:22:05 UTC`), self-recovered. The live DB survived intact.
- Brewery had been provisioned at 19:30–20:07 UTC on 2026-07-28 — about **five hours after latva was already back** — and seeded with a stale January copy (1 device, 19 readings).

### Brewery synced from latva (this is the "copy to the new Brewery server" work)
- `sqlite3 .backup` snapshot on latva → MD5-verified transfer → containers stopped → swapped in → restarted. Brewery went from 19 readings to **17,243**; devices 1→2, alerts_sent 2→13, allowed_users 3→4. `integrity_check: ok`.
- Prior DB kept at `data/gravitymon.db.bak-prelatva-20260729`; both Excel exports copied too.
- **`.env` deliberately NOT overwritten** — Brewery's carries all three `ALLOWED_USERS` where latva has one, and every other key is identical. Backup at `.env.bak-prelatva-20260729`.

### Bot outage diagnosed: one token, two pollers
- Brewery's bot (started 2026-07-28 ~20:16 UTC) and latva's were fighting over `@KhruMu_bot`'s single allowed `getUpdates` slot. latva threw `TelegramConflictError` continuously from 21:25 UTC.
- **~9 hours during which no command or button worked**, while daily reports and alerts kept arriving normally — `sendMessage` is unaffected by the conflict, which is exactly why nobody noticed.
- Contributing factor: latva's bot container had crash-looped **1021 times** after the reboot on `ClientConnectorDNSError` for `api.telegram.org` (DNS resolves fine now).
- Resolved 2026-07-29 06:31 UTC by stopping Brewery's bot, so latva held the token. **Reversed later the same day** when latva was deprecated — Brewery holds the token now.
- **latva keeps the bot because latva is where the ESP posts.** Brewery can't show fresh data until the device is repointed.

## Recent Changes (2026-05-07)

### Infrastructure
- Migrated production from 37.233.84.77 to **latva** (77.73.238.251)
- Method: `rsync /opt/gravitymon` → latva, `docker save | ssh | docker load` for the image, started both containers via `docker run` on a fresh `gravitymon-net` network (compose not in use on latva)
- S1 (37.233.84.77) :8080 vhost now transparently forwards to `http://77.73.238.251:8080` so ESP keeps working without immediate reconfiguration
- UFW on latva opened :8080/tcp
- **Open items (status as of 2026-07-29):** ✅ ESP now posts to latva directly · ✅ S1 is fully gone, bridge moot · ✅ `server` git remote removed · ❌ **still open:** TLS via `gravitymon.tropy.app` → 127.0.0.1:5000 (webhook remains plain HTTP on both hosts)
- **Caveat:** SQLite was rsynced live before stopping S1's api container — any readings posted during the ~15–60 min window between rsync and S1 stop live only in S1's DB. Pull with `sqlite3 .backup` if a brew was active during cutover.

## Recent Changes (2026-03-09)

### Infrastructure
- Migrated server from 213.139.210.66 to 37.233.84.77
- Old server nginx proxies `/api/` to new VPS (for ESP devices still pointing to old IP)
- UFW inactive on new server, only f2b-sshd iptables rule

## Recent Changes (2026-03-03)

### Features
- Device watched/unwatched toggle — stop alerts, daily reports, and Excel exports for specific devices without deleting them
- 👁/👁‍🗨 toggle button in device list, 📱/🔇 prefix shows watched status
- `devices.watched` column with migration, `set_device_watched()` function
- `get_all_devices(watched_only=True)` default filters alerts/scheduler; bot UI passes `watched_only=False`

## Recent Changes (2026-02-16)

### Security
- Found and revoked leaked Telegram bot token from orphaned GitHub commit
- Rotated bot token via BotFather, updated server and local `.env`
- Cleaned old server password from `.claude/settings.local.json`

## Recent Changes (2026-02-01)

### Infrastructure
- Removed Docker nginx container, proxy through host nginx instead (saves ~60 MB image + 1 container)
- Host nginx on port 8080 proxies to FastAPI on 127.0.0.1:5000
- Added UFW rule for port 8080/tcp
- Cleaned up server: removed desktop snaps (Chromium, CUPS, GNOME, Mesa), cleared snap cache (disk 91% → 73%)

### Features
- Master admin role (`MASTER_ADMIN` env var) with dynamic whitelist management
- Admin commands: `/users`, `/adduser`, `/rmuser`
- Admin panel with inline buttons (⚙️ Админ in main menu)
- Whitelist stored in DB (`allowed_users` table), seeded from `ALLOWED_USERS` env on first run
- Migrated server from 193.233.204.221 to 213.139.210.66 (now retired, proxies to new VPS)

### Previous Changes (2026-01-16)
- Fixed double `callback.answer()` in `bot.py`
- Fixed matplotlib locator singleton reuse in `graphs.py`
- Custom date range for graphs, daily Excel export
- GitHub repo security audit

## Recent Changes (2026-07-17)

### Feature: numbered devices in daily reports (PR #4, merged & deployed to latva)
- Scheduled daily reports now prefix each device header with a 1-based index — `📱 Устройство N: <name>` — so back-to-back messages are distinguishable. `daily_report.generate_daily_report()` gained an optional `device_number` param; `scheduler.py` passes `enumerate(devices, start=1)`. `/report` (single default device) is deliberately left unnumbered. Test added; 91 tests pass.
- **Deploy:** latva has no git checkout — copied `daily_report.py` + `scheduler.py` to `/opt/gravitymon/app/`, rebuilt `gravitymon-bot:latest` (`docker build -t gravitymon-bot:latest app`), and **recreated** both containers via `docker run` (rm + run, not restart). Verified both containers up, scheduler registered, polling live.

### Observed: both devices reporting live again
- Webhook logs on 2026-07-17 show **both** `gravitymonb23ff9` and `gravitymon0081a7` POSTing successfully (200 OK) at ~7-min intervals. **`b23ff9` is no longer silent** — contradicts the older "b23ff9 offline since ~2026-05-07 / ESP still points at dead 37.233.84.77" notes below. The ESP appears to have been repointed to latva at some point; **mechanism unconfirmed** (requests arrive via host nginx, so the source IP isn't visible in logs). The "ACTION REQUIRED — reconfigure ESP" items elsewhere in this file are likely now stale; leaving them until the repoint is confirmed on the device.
- `b23ff9` battery trending low (~3.40V, above the 3.3V alert threshold but worth watching); `0081a7` healthy at 3.99V.

> ✅ **Confirmed 2026-07-29.** The repoint is real — nginx `access.log` does carry the source IP (`176.118.32.32`, `User-Agent: ESP8266HTTPClient`), it just hadn't been checked. All the "ACTION REQUIRED — reconfigure ESP" items are now withdrawn. Note `0081a7` has since stopped (last reading 2026-07-18) and is set `watched=0`, so it is silent by design; `b23ff9` recovered to 3.97 V but has a flaky uplink.

## Recent Changes (2026-06-27)

### Webhook verified working
- Live-tested latva webhook end-to-end: POST without auth → **401**, POST with `Authorization: Bearer <API_TOKEN>` → **200** `{"status":"ok",...}`. API + auth gate confirmed healthy.
- ~~Endpoint is ready — `b23ff9` will report the moment its ESP is repointed. The only remaining blocker is LAN access to the device.~~ **Moot:** the ESP was already posting to latva successfully at this point; the "blocker" did not exist.
- Test POST created a `testdev` device/reading; cleaned up afterward. DB back to `b23ff9` only.

## Recent Changes (2026-06-24)

### Review bug fixes (PR #1, merged & deployed to latva)
- Excel dedup, HTML-escape device names, log non-403 send failures, atomic `claim_alert_slot`, offline-alert label in reports, off-loop graph rendering, ABV from all-time OG. See PR #1.

### Webhook auth enabled
- Generated `API_TOKEN`, added to latva `.env`, recreated `gravitymon-api` (recreate, not restart — `--env-file` only re-reads on create). Verified: no/wrong token → 401, correct token → accepted.
- **No code change needed** — existing `main.py` already checks `Authorization: Bearer <api_token>` when `api_token` is set.

### Infra reality check
- Confirmed the old S1 bridge (`37.233.84.77:8080`) is **dead** (times out; SSH host key changed → IP reassigned). ~~ESP still points there → root cause of `b23ff9` silent since ~2026-05-07.~~
- ~~**Still open (needs physical/LAN access to ESP):** reconfigure ESP → latva URL + `Authorization: Bearer` header.~~

> ❌ **Both struck 2026-07-29.** The S1 bridge is indeed dead, but the ESP was **not** still pointing at it — it had been repointed to latva and was delivering data normally. This conclusion was drawn from the bridge being dead without checking whether the device was actually failing, and it propagated through several months of notes.

---

## API_TOKEN (gravitymon webhook) — local only, gitignored

**The same token is set on both hosts**, so the ESP's header works against latva or Brewery unchanged — only the URL differs.

```
API_TOKEN=<stored in server .env>
```
ESP Header 2 value: `Authorization: Bearer <API_TOKEN>`

| URL | Reaches |
|---|---|
| `http://194.247.182.8:8080/api/v1/webhook` | **Brewery directly — the target to configure on the ESP** |
| `http://77.73.238.251:8080/api/v1/webhook` | latva's nginx → forwarded to Brewery. What the ESP uses today; temporary, delete once repointed. |

Both work and need the same header — only the network path differs.

⚠️ Sent over plain HTTP — treat as interceptable.
