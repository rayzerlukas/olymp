# olymp

A [community app store](https://github.com/getumbrel/umbrel-community-app-store) for
[umbrelOS](https://umbrel.com) with the owner's self-hosted apps. This repository holds
only app manifests and compose files. The apps' code and images are built in their own
private repositories, and secrets never live here.

| App | What it does |
|---|---|
| [athena](olymp-athena/umbrel-app.yml) (`olymp-athena`) | Study tracker: makes course material from ILIAS searchable for Claude (MCP connector), tracks exercise sheets and deadlines, status page |

## Add the store to umbrelOS

1. Open the **App Store** in umbrelOS.
2. Click **⋯** (top right) → **Community App Stores**.
3. Paste `https://github.com/rayzerlukas/olymp` and click **Add**.
4. Open the store **olymp** and install an app.

## Images

The images are built from private repositories (`ghcr.io/rayzerlukas/athena`).
Each compose file pins its images as `tag@sha256:<digest>`. A release of an app opens a pull
request here with the new version and digest.

umbrelOS pulls an app's images without registry credentials, even when the device is
logged in to GHCR (`docker login`). An image must therefore be public to be installed and
updated from the umbrelOS UI:

- **athena**: public package; install and update need no login.

## athena: first start

athena stores everything under the app's data directory
(`~/umbrel/app-data/olymp-athena/data/`):

| Folder | Content |
|---|---|
| `postgres/` | database |
| `files/` | downloads from ILIAS |
| `backups/` | daily `pg_dump` backups, rotated (7 daily, 5 weekly) |
| `config/` | `athena.env` (secrets) |

1. Install the app; it starts without secrets and reports what is missing (the `web`
   service, which serves the status page, only starts once the connector token is set).
2. Create `config/athena.env` (readable only by you, `chmod 600`) with the secrets: ILIAS
   login and the connector token (`ATHENA_MCP_TOKEN`, mandatory, see
   [connector](#athena-connector-for-claude)). All settings: athena's configuration docs
   (`docs/athena/configuration.md` in the athena repository).
3. Restart the app in umbrelOS. The status page opens from the app icon, behind the
   Umbrel login.
4. Add your modules (courses) over SSH; the ref is the `ref_id` in the ILIAS course URL,
   a module with several courses gets several refs:

   ```bash
   sudo docker exec -it olymp-athena_worker_1 athena modules add os 123456 --name Betriebssysteme
   sudo docker exec -it olymp-athena_worker_1 athena modules add ti 234567 234568 --name "Technische Informatik"
   sudo docker exec -it olymp-athena_worker_1 athena modules list
   ```

   Keys: lowercase letters, digits, `-` and `_`. No restart needed: the next crawl
   downloads the new modules (restart the app to crawl right away).

New semester: `athena modules remove <key>` deletes the module's data and downloads, then
add the new modules. It asks for confirmation with `-it`; without a terminal it counts as
"no", so use `--yes` there. Do it while the worker is idle, or restart the app afterwards.
Details: athena's `docs/athena/operations.md#modules`.

Until athena's web app manages them (athena #42), settings need SSH or the Files app and
modules need `docker exec` over SSH.

## athena: connector for Claude

One service, `web` (port 8080 inside the app), serves the status page at `/` and the MCP
connector at `/mcp`; it is the upstream of `app_proxy`:

- `/` (status page, later the web app) stays behind the Umbrel login.
- `/mcp*` is whitelisted in `app_proxy` (`PROXY_AUTH_WHITELIST: "/mcp*"`) and protected by
  athena's bearer token. athena checks the token on every path starting with `/mcp`.
- `ATHENA_MCP_TOKEN` in `config/athena.env` is **mandatory**: without it `web` does not
  start (neither status page nor connector are available). Generate it with
  `python3 -c "import secrets; print(secrets.token_urlsafe(32))"`.
- Claude reaches the connector from Anthropic's cloud through Tailscale Funnel for the path
  `/mcp` only, e.g. `tailscale funnel --bg --set-path /mcp http://127.0.0.1:8471/mcp`
  (8471 is the app's `port` in `olymp-athena/umbrel-app.yml`).
  Funnel is switched on per port, so never funnel the whole app port and add no other
  paths to the funneled port. **TODO (athena #47):** check Funnel with the Umbrel's
  Tailscale app on the device, and check from outside the tailnet that `https://<host>/mcp`
  answers 401 without the token and `https://<host>/` does not show the status page.

Add it in Claude under Settings → Connectors → Add custom connector with the URL
`https://<host>/mcp` and the request header `Authorization: Bearer <ATHENA_MCP_TOKEN>`
(athena's `docs/athena/connector.md`).

## Development

```bash
sh scripts/validate.sh          # app ids, manifests, compose config, secret scan
pipx run yamllint --strict .    # YAML lint
```

CI runs both on every pull request. Rules for this repository:

- App folders are named after the app id and start with `olymp-`.
- Images are pinned by digest; no `build:`.
- Nothing personal or secret: no tokens, email addresses, host or tailnet names, chat ids.
