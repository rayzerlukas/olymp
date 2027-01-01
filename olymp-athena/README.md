# athena

athena is a study tracker for KIT. It downloads your course material from ILIAS, makes it
searchable page by page and tracks exercise sheets and deadlines. Through a custom
connector (MCP), Claude gets read-only access to it, so you can ask about your lectures
and open exercise sheets in any Claude app. The web app shows open sheets and deadlines,
the last crawl and backups, and manages your modules, the ILIAS login and the connector
token.

Source code and full documentation: [rayzerlukas/athena](https://github.com/rayzerlukas/athena).

## Install

In umbrelOS, open **App Store → olymp → athena → Install**. The app starts without any
settings and crawls nothing until it has an ILIAS login and modules. Everything else is
set up in the web app; only the connector's public address (Tailscale Funnel) is
configured outside it.

## First start

Open athena from its icon. The web app's pages are in German; the names below are the
ones in its navigation. The page **Übersicht** shows the checklist **Einrichtung** with
three steps (ILIAS-Login, Module, Connector), each marked `offen` or `erledigt` and linking
to its page.

1. **ILIAS-Login.** Enter Benutzername (your KIT account), Passwort and TOTP-Secret, then
   click `Speichern`. Ideally, create a TOTP token just for athena in the KIT self-service
   and enter its secret (the text below the QR code, not the 6-digit code); the page
   explains how. Click `Login testen`: the box below the button shows `Login erfolgreich`,
   or explains why the login failed.
2. **Module.** For each course, enter `Schlüssel` (short: lowercase letters, digits, `-`
   and `_`, e.g. `os`; also used as the download folder), `Name` and `ILIAS-Refs` (the
   number after `ref_id=` in the ILIAS course URL, or the whole URL; separate several
   courses of one module with commas), then click `Hinzufügen`. Back on **Übersicht**,
   `Jetzt crawlen` downloads them right away; the box shows each step until
   `Crawl abgeschlossen`. The first crawl takes a while. **Offene Blätter** then lists
   the exercise sheets.
3. **Connector.** Click `Token erzeugen`. The token is shown only once: store it in your
   password manager. The page also shows the connector's address and the steps for
   Claude.
4. **Tailscale Funnel.** Make `/mcp`, and only `/mcp`, reachable from the internet; see
   [Connect Claude](#connect-claude).
5. **Claude.** Custom connectors require a paid Claude plan (Pro or higher). In Claude,
   open Settings → Connectors → Add custom connector: name `athena`, URL `https://<host>/mcp` (`<host>` is your Umbrel's full Tailscale name),
   request header `Authorization: Bearer <token>` with the token from step 3. Then ask,
   for example, "Which assignments are still open?".

Once all three checklist steps are done, the checklist disappears and **Übersicht** shows
`Alles in Ordnung` or what needs attention.

At the start of a new semester, delete the old modules on the page **Module** (a
confirmation lists what will be removed) and add the new ones.

## Connect Claude

The service `web` serves the web app at `/` and the MCP connector at `/mcp`:

- `/`, the web app, stays behind the umbrelOS login and must stay private.
- `/mcp` is let through the umbrelOS login and is protected by athena's bearer token
  instead. Until a token has been generated, `/mcp` refuses every request (401).
  Rotating the token on the page **Connector** asks for confirmation; the old token stops
  working immediately.

Claude connects from Anthropic's cloud, so `/mcp` needs a public HTTPS address. athena
uses Tailscale Funnel for this, for the path `/mcp` only.

**Requirements**

- The Umbrel is in your tailnet (Tailscale app).
- MagicDNS and HTTPS Certificates are enabled for the tailnet (Tailscale admin console →
  DNS).
- Funnel is allowed for the Umbrel in the tailnet policy (`funnel` node attribute).

If one of these is missing, `tailscale funnel` prints a link to enable it and waits; this
is easy to miss when running it through `docker exec`. Open the link, or enable everything
beforehand.

**Set up Funnel** over SSH on the Umbrel, in the Tailscale app's container (find its name
with `sudo docker ps --format '{{.Names}}' | grep -i tailscale`):

```bash
sudo docker exec <tailscale container> tailscale funnel --bg --set-path /mcp http://127.0.0.1:8471/mcp
sudo docker exec <tailscale container> tailscale funnel status   # 443: /mcp only
```

`8471` is athena's port in umbrelOS (`port` in `umbrel-app.yml`). Funnel is switched on
per port, and everything served on a funneled port is public: funnel only the path `/mcp`,
not the whole app port, and add no other paths to the funneled port.

**Check** from a device outside your tailnet (for example a phone on mobile data):
`https://<host>/mcp` answers 401 without the token, and `https://<host>/` does not show
the web app.

## Data

athena keeps everything under `~/umbrel/app-data/olymp-athena/data/`:

| Folder | Content |
|---|---|
| `postgres/` | Database |
| `files/` | Downloads from ILIAS and, in `_uploads/`, the exams you uploaded |
| `backups/` | Daily `pg_dump` backups, rotated (7 daily, 5 weekly), and a copy of the uploaded exams |
| `config/` | `athena.env`: the ILIAS login, the connector token and settings, written by the web app (mode 600) |

Changes made in the web app take effect without a restart. At every start, a one-shot
`config-init` service makes `config/` owned by uid 1000, the user the app's containers run
as. All settings are described in athena's
[reference](https://github.com/rayzerlukas/athena/blob/main/docs/reference.md#settings);
backups and restoring them in its
[setup guide](https://github.com/rayzerlukas/athena/blob/main/docs/setup.md#backups-and-restore).

## Command line

Modules can also be managed over SSH:

```bash
sudo docker exec -it olymp-athena_worker_1 athena modules list
sudo docker exec -it olymp-athena_worker_1 athena modules add os 123456 --name Betriebssysteme
sudo docker exec -it olymp-athena_worker_1 athena modules add ti 234567 234568 --name "Technische Informatik"
sudo docker exec -it olymp-athena_worker_1 athena modules remove os
```

`add` takes the key and one or more ILIAS refs (`--name` defaults to the key); `remove`
asks for confirmation first (`--yes` skips it).

See athena's [CLI reference](https://github.com/rayzerlukas/athena/blob/main/docs/reference.md#cli).
