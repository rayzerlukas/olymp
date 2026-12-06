# olymp

A [community app store](https://github.com/getumbrel/umbrel-community-app-store) for
[umbrelOS](https://umbrel.com) with the owner's self-hosted apps. This repository holds
only app manifests and compose files. The apps' code and images are built in their own
private repositories, and secrets never live here.

| App | What it does |
|---|---|
| [athena](olymp-athena/umbrel-app.yml) (`olymp-athena`) | Study tracker: makes course material from ILIAS searchable for Claude (MCP connector), tracks exercise sheets and deadlines, admin web app |
| [apollo](olymp-apollo/umbrel-app.yml) (`olymp-apollo`) | Data collector for fact-based trading: fetches sources on their schedules, stores every item raw and unchanged and parses it deterministically (collection only, no LLM, no broker access); read-only status pages |

## Add the store to umbrelOS

1. Open the **App Store** in umbrelOS.
2. Click **⋯** (top right) → **Community App Stores**.
3. Paste `https://github.com/rayzerlukas/olymp` and click **Add**.
4. Open the store **olymp** and install an app.

## Images

The images are built from private repositories (`ghcr.io/rayzerlukas/athena`,
`ghcr.io/rayzerlukas/apollo`).
Each compose file pins its images as `tag@sha256:<digest>`. A release of an app opens a pull
request here with the new version and digest.

umbrelOS pulls an app's images without registry credentials, even when the device is
logged in to GHCR (`docker login`). An image must therefore be public to be installed and
updated from the umbrelOS UI:

- **athena**: public package; install and update need no login.
- **apollo**: private package. Before every install and update, pull the exact image over
  SSH with a read-only token (classic token, scope `read:packages`); see apollo's
  `docs/umbrel-install.md`. umbrelOS then finds it locally.

## athena: first start

athena stores everything under the app's data directory
(`~/umbrel/app-data/olymp-athena/data/`):

| Folder | Content |
|---|---|
| `postgres/` | database |
| `files/` | downloads from ILIAS |
| `backups/` | daily `pg_dump` backups, rotated (7 daily, 5 weekly) |
| `config/` | `athena.env` (secrets and settings, written by the web app; mode 600) |

No SSH needed in the app itself (athena ≥ 0.3.0); only Funnel (step 6) is set up outside
it. The page names below are the ones in athena's navigation.

1. **Install:** App Store → olymp → athena → Install. The app starts without any
   secrets and crawls nothing until it has an ILIAS login and modules.
2. **Open the app** from its icon (behind the Umbrel login). The page "Übersicht" shows
   the checklist **Einrichtung** with three steps, each `offen` or `erledigt` and linking
   to its page: ILIAS-Login, Module, Connector.
3. **ILIAS-Login:** Benutzername (your KIT account), Passwort and TOTP-Secret, then
   `Speichern`. Best create a TOTP token only for athena in the KIT self-service and
   enter its secret (the text below the QR code, not the 6-digit code); the page
   explains how. Then `Login testen`: the box below the button changes to
   `Login erfolgreich`, or says in plain words why the login failed.
4. **Module:** for each course `Schlüssel` (short, lowercase letters, digits, `-` and
   `_`, e.g. `os`; also the download folder), `Name` and `ILIAS-Refs` (the number after
   `ref_id=` in the ILIAS course URL, or the whole URL; several courses of one module
   separated by commas), then `Hinzufügen`. Back on "Übersicht", `Jetzt crawlen`
   downloads them right away (the box shows each step until `Crawl abgeschlossen`; the
   first crawl takes a while); "Offene Blätter" then lists the exercise sheets.
5. **Connector:** `Token erzeugen`. The token is shown **once**: copy it into your
   password manager. The page also shows the connector's address and the steps for
   Claude.
6. **Funnel** (Tailscale app; the one step outside athena, needs SSH): make only `/mcp`
   public, see [connector](#athena-connector-for-claude).
7. **In Claude:** Settings → Connectors → Add custom connector: name `athena`, URL
   `https://<host>/mcp` (`<host>`: your Umbrel's full Tailscale name), request header
   `Authorization: Bearer <token>` (the token from step 5). Then ask e.g. "Welche Abgaben
   sind noch offen?".

Once the three steps of the checklist are done, it disappears and "Übersicht" says
`Alles in Ordnung` or shows what needs attention.

The web app writes everything into `config/athena.env`; the worker and the connector pick
changes up without a restart. A one-shot `config-init` service makes `config/` belong to
uid 1000 (the containers' user) at every start. All settings: athena's configuration docs
(`docs/athena/configuration.md` in the athena repository).

New semester: delete the old modules on the page "Module" (a confirmation names what
goes), then add the new ones. Over SSH the CLI still works:
`sudo docker exec -it olymp-athena_worker_1 athena modules list|add|remove`
(athena's `docs/athena/operations.md#modules`).

## apollo: first start

`olymp-apollo/` is generated by apollo's Release workflow from apollo's repository; don't
edit it here, the next release overwrites it. Until the first release it points at a
placeholder image and cannot be installed.

apollo collects data for fact-based trading: it fetches sources on their schedules (filings,
press releases and news, macro series, earnings calendars, company facts and others), stores
every item raw and unchanged (checksums, lossless compression, deduplication) and parses it
deterministically into records. That is layer 1, collection only: no interpretation,
ranking or trading, no LLM, and no broker access. The web interface (behind the Umbrel
login) is read-only unless the write switch is enabled and shows the health of the data.
Postgres, the worker, the intake, the web process and a daily backup run as one app.

apollo stores everything under `~/umbrel/app-data/olymp-apollo/data/`:

| Folder | Content |
|---|---|
| `postgres/` | database (not in umbrelOS backups; the dumps in `backups/` are) |
| `backups/` | daily `pg_dump` backups, rotated (7 daily, 5 weekly, always the newest 3), and a labelled backup before each upgrade; without it and without a dump younger than 24 hours the upgrade stops before migrating |
| `config/` | `apollo.env` (settings and secrets), optional until the first source needs a key |
| `blobs/` | fetched bodies (not in the database backups; copy them off the device regularly) |

1. Install the app; it starts without settings (no sources enabled yet). Check with
   `sudo docker ps --filter name=olymp-apollo`: `postgres`, `worker` and `intake` healthy.
2. Create `config/apollo.env` (readable only by you, `chmod 600`) with the settings and keys
   of the sources you use. All settings: apollo's configuration docs
   (`docs/configuration.md` in the apollo repository).
3. Restart the app in umbrelOS.

**Upgrade notes for 0.2**

- apollo 0.2 is collection only. The interpretation, planning and LLM parts of earlier
  development versions were removed; their settings (`APOLLO_FOCUS`,
  `APOLLO_DB_READER_PASSWORD`, `APOLLO_LLM_*`) are read by nothing and only warned about.
- Until the first real install, changes to the data model are folded into one baseline
  migration. **An install from before 0.2 cannot be upgraded: uninstall it, delete its data
  folder and install 0.2 afresh.** From the first real install on, every schema change is a
  migration, and a backup is taken before each update.

Install, update, restore and the restore drill: apollo's `docs/deployment.md` and
`docs/umbrel-install.md` (private repository).

## athena: connector for Claude

One service, `web` (port 8080 inside the app), serves the web app at `/` and the MCP
connector at `/mcp`; it is the upstream of `app_proxy`:

- `/` (the web app) stays behind the Umbrel login.
- `/mcp*` is whitelisted in `app_proxy` (`PROXY_AUTH_WHITELIST: "/mcp*"`) and protected by
  athena's bearer token. athena checks the token on every path starting with `/mcp`.
- The connector token (`ATHENA_MCP_TOKEN`) is generated in the web app (page
  "Connector"; rotating it there needs a confirmation, and the old token stops working
  at once). Until there is one, `/mcp` refuses every request (401); the web app runs
  anyway.

Claude reaches the connector from Anthropic's cloud through **Tailscale Funnel, for the
path `/mcp` only**:

1. The Umbrel is in your tailnet (Tailscale app), the tailnet has **HTTPS certificates**
   enabled (Tailscale admin console → DNS: MagicDNS and HTTPS Certificates), and Funnel
   is allowed for the Umbrel in the tailnet policy (`funnel` node attribute). Without
   them `tailscale funnel` only prints a link to enable them and waits, which is easy to
   miss through `docker exec`; open that link, or enable them beforehand.
2. Over SSH on the Umbrel, in the Tailscale app's container (its name:
   `sudo docker ps --format '{{.Names}}' | grep -i tailscale`):

   ```bash
   sudo docker exec <tailscale container> tailscale funnel --bg --set-path /mcp http://127.0.0.1:8471/mcp
   sudo docker exec <tailscale container> tailscale funnel status   # 443: /mcp only
   ```

   8471 is the app's `port` in `olymp-athena/umbrel-app.yml`. Funnel is switched on per
   port, so never funnel the whole app port and add no other paths to the funneled port.
3. Check from outside the tailnet (e.g. a phone on mobile data):
   `https://<host>/mcp` answers 401 without the token, and `https://<host>/` does not
   show the web app.

**TODO (athena #47):** check these Funnel steps with the Umbrel's Tailscale app on the
device.

Then add it in Claude as in step 7 above (the web app's page "Connector" shows the same
steps; athena's `docs/athena/connector.md` and `docs/athena/deployment.md#tailscale`).

## Development

```bash
sh scripts/validate.sh          # app ids, manifests, compose config, secret scan
pipx run yamllint --strict .    # YAML lint
```

CI runs both on every pull request. Rules for this repository:

- App folders are named after the app id and start with `olymp-`.
- Images are pinned by digest; no `build:`.
- Nothing personal or secret: no tokens, email addresses, host or tailnet names, chat ids.
