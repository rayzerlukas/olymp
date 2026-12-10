# olymp

**olymp** is a [community app store](https://github.com/getumbrel/umbrel-community-app-store)
for [umbrelOS](https://umbrel.com). Add it once, then install and update its apps from the
umbrelOS App Store.

## Apps

| App | Description | Guide |
|---|---|---|
| **athena** (`olymp-athena`) | Study tracker for KIT: downloads your course material from ILIAS, tracks exercise sheets and deadlines, and gives Claude read-only access to it through an MCP connector. | [Install and first start](olymp-athena/README.md) · [Source and docs](https://github.com/rayzerlukas/athena) |
| **plutos** (`olymp-plutos`) | Private finance site: net worth from Interactive Brokers and your Bitcoin wallet, a Market page, company figures and Claude-written reads of quarterly reports. It only reads. Needs the Bitcoin Node and Electrs apps. | [Install and first start](olymp-plutos/README.md) · [Source and docs](https://github.com/rayzerlukas/plutos) |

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
released build. athena and plutos back up their databases daily into their data
directories.

## Contributing

How apps are added, updated and validated: [CONTRIBUTING.md](CONTRIBUTING.md).
