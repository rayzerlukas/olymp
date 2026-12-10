# plutos

plutos is a private finance site for one owner. It shows what your positions at
Interactive Brokers and the coins in your Bitcoin wallet are worth, how they move and what
the companies report: net worth with its history, a Market page, key figures by quarter
from SEC EDGAR, and reads of quarterly reports written by Claude. It only reads: it never
trades, alerts or recommends. plutos has no login of its own; on the Umbrel the whole site
stays behind the umbrelOS login.

Source code and full documentation: [rayzerlukas/plutos](https://github.com/rayzerlukas/plutos).

## Install

plutos reads the Bitcoin wallet from your own Electrum server, so it needs two apps from
the official umbrelOS App Store first:

1. **Bitcoin Node**, then **Electrs** (which needs the node). Install both and let them
   finish: the node downloads and checks the whole blockchain, then Electrs indexes it.
   This takes days on a fresh device; both apps show their progress.
2. Then open **App Store → olymp → plutos → Install**.

plutos can be installed and used while the two are still syncing: everything except the
wallet works right away. The wallet can only be read once the node is fully synced and
Electrs fully indexed; until then the wallet check says
`The Electrum server does not know a block of the wallet yet.` and reads the rest at its
next hourly run. plutos finds Electrs by itself (Electrs's plain TCP port inside the
Umbrel); there is nothing to configure.

## First start

Open plutos from its icon. It starts without any settings: until a key is typed in, the
pages say "Not available", except the statistics on the **Market** page, which need no
key.

Open **Settings**. Choose the key under "Key for", paste it and save; a saved key is never
shown again. The keys:

| Source | Key |
|---|---|
| EODHD | API key: prices, exchange rates, the Market board, news |
| IBKR Flex query | Flex token and Flex query id |
| SEC EDGAR | A contact address (EDGAR asks every client to name one) |
| Bitcoin node | The wallet's public key (`zpub`, `ypub`, or an `xpub` inside `wpkh(…)`, `sh(wpkh(…))`, `tr(…)` or `pkh(…)`) |
| Claude API | An API key of the Claude Console, best from a workspace of its own with a monthly spend limit |

What each key must be, how the Flex query has to be set up and which wallet keys are
accepted: plutos's [setup guide](https://github.com/rayzerlukas/plutos/blob/main/docs/setup.md#connections-and-keys).

The worker starts fetching from a source within a minute of its keys being saved; the
page **System** shows every source and every run with its result. In **Settings** you also
choose how often prices are refreshed, switch the Claude jobs on (all are off after the
first start; a job that is off sends nothing to Claude) and set the monthly cost cap for
Claude. Changes take effect without a restart.

## Listing overrides

Where EODHD lists a line of the IBKR report under another code, the position shows
"no price" and the page **System** a warning. Name the listing to use in
`listing_overrides.yaml` in plutos's data folder, over SSH on the Umbrel:

```bash
nano ~/umbrel/app-data/olymp-plutos/data/app/listing_overrides.yaml
```

The layout, and what the listing must be: plutos's
[setup guide](https://github.com/rayzerlukas/plutos/blob/main/docs/setup.md#listing-overrides).
The file is read at every price refresh; no restart is needed. It is yours and lies only
on the device: it is not part of this store and survives updates.

## Data

plutos keeps everything under `~/umbrel/app-data/olymp-plutos/data/`:

| Path | Content |
|---|---|
| `postgres/` | Database |
| `app/secrets.json` | The keys typed into Settings (mode 600) |
| `app/listing_overrides.yaml` | Your listing overrides, if any |
| `app/backups/` | Daily `pg_dump` backups at 03:00, `plutos-YYYY-MM-DD.dump`; kept: the last 7 days, Sunday backups for 35 days |

`app/` is mounted into plutos as `/data`. At every start, a one-shot `data-init` service
makes `app/` owned by uid 1000, the user the app's containers run as, and `secrets.json`
readable by it only.

Copy `app/` off the device regularly: it holds the keys and the backups. Check that a
backup can be played back:

```bash
sudo docker exec olymp-plutos_worker_1 python -m plutos check-backup
```

It writes today's backup, restores it into an empty database next to the real one,
compares every table and removes the copy again.

Restore a backup (stop the worker and the site first, then start them again):

```bash
sudo docker stop olymp-plutos_web_1 olymp-plutos_worker_1
sudo docker exec -i olymp-plutos_plutos-postgres_1 pg_restore --clean --if-exists --no-owner \
  -U plutos -d plutos < ~/umbrel/app-data/olymp-plutos/data/app/backups/plutos-YYYY-MM-DD.dump
sudo docker start olymp-plutos_worker_1 olymp-plutos_web_1
```

Logs: `sudo docker logs olymp-plutos_worker_1` (and `olymp-plutos_web_1`). What the
messages mean: plutos's
[troubleshooting](https://github.com/rayzerlukas/plutos/blob/main/docs/setup.md#troubleshooting).

## Update

When a new version is released, umbrelOS offers the update in the App Store; click
**Update**. The worker applies database migrations when it starts, and the site waits for
it. Keys, listing overrides and backups stay in the data folder.

## More

- [reference.md](https://github.com/rayzerlukas/plutos/blob/main/docs/reference.md):
  settings, sources, command line (`sudo docker exec olymp-plutos_worker_1 python -m plutos …`),
  HTTP endpoints
- [how-it-works.md](https://github.com/rayzerlukas/plutos/blob/main/docs/how-it-works.md):
  processes, how every figure is defined, the Claude jobs, security
