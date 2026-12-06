# olymp

**olymp** is a [community app store](https://github.com/getumbrel/umbrel-community-app-store)
for [umbrelOS](https://umbrel.com). Add it once, then install and update its apps from the
umbrelOS App Store like any other app.

## Apps

| App | Description | Guide |
|---|---|---|
| **athena** (`olymp-athena`) | Study tracker for KIT: downloads your course material from ILIAS, tracks exercise sheets and deadlines, and gives Claude read-only access to it through an MCP connector. | [Install and first start](olymp-athena/README.md) · [Source and docs](https://github.com/rayzerlukas/athena) |
| **apollo** (`olymp-apollo`) | Data foundation for fact-based trading: collects filings, press releases and news, macro series, earnings calendars and company facts, and stores every item raw and unchanged. Collection only: no LLM and no broker access. | [Install and first start](#apollo) |

## Add the store

1. Open the **App Store** in umbrelOS.
2. Click **⋯** (top right) → **Community App Stores**.
3. Paste `https://github.com/rayzerlukas/olymp` and click **Add**.

The store now appears as **olymp** in the App Store.

## Install an app

Open the **olymp** store, choose an app and click **Install**. Each app runs behind the
umbrelOS login and keeps its data, settings and secrets in its own data directory
(`~/umbrel/app-data/<app id>/data/`) on your device; nothing of that is part of the store.
The guide linked in the table above walks through the first start.

## Update an app

When a new version is released, umbrelOS offers the update in the App Store; click
**Update**. Every image is pinned to an exact digest, so an update installs exactly the
released build. Both apps back up their database daily into their data directory.

## apollo

apollo fetches its sources on their schedules, stores every item raw and unchanged
(checksums, lossless compression, deduplication) and parses it deterministically into
records. Its web interface, behind the umbrelOS login, shows the health of the data:
sources, open findings, the job backlog, streams, storage and backups. It is read-only
unless the write switch is enabled, and shows no amounts of money.

**Image access.** apollo's image (`ghcr.io/rayzerlukas/apollo`) is private, and umbrelOS
pulls images without registry credentials. Before each install and update, pull the
exact image referenced in `olymp-apollo/docker-compose.yml` over SSH with a GitHub token
that has the `read:packages` scope; umbrelOS then uses the local copy.

**Data** (under `~/umbrel/app-data/olymp-apollo/data/`):

| Folder | Content |
|---|---|
| `postgres/` | Database (excluded from umbrelOS backups; the dumps in `backups/` are included) |
| `backups/` | Daily `pg_dump` backups, rotated (7 daily, 5 weekly, always the newest 3), plus a labelled backup before each upgrade |
| `config/` | `apollo.env`: settings and API keys of the sources you use |
| `config/web/` | `web.env`: the web interface's write switch (optional) |
| `blobs/` | Fetched bodies (not part of the database backups; copy them off the device regularly) |

**First start**

1. Install the app. It starts without settings, with no sources enabled. Check with
   `sudo docker ps --filter name=olymp-apollo` that `postgres`, `worker` and `intake` are
   healthy.
2. Create `config/apollo.env` (mode `600`) with the settings and keys of the sources you
   use. All settings are described in apollo's configuration docs.
3. Restart the app in umbrelOS.

**Updates.** Before a new version migrates the database, apollo takes a labelled backup.
If that backup fails and no dump younger than 24 hours exists, the update stops before
migrating. Installs of versions before 0.2 cannot be upgraded: uninstall the app, delete
its data folder and install it again.

## Contributing

How apps are added, updated and validated: [CONTRIBUTING.md](CONTRIBUTING.md).
