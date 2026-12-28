# Contributing

This repository contains only the store definition (`umbrel-app-store.yml`) and, per app,
its manifest (`umbrel-app.yml`), compose file (`docker-compose.yml`) and documentation.
Each app's code and image are built in the app's own repository.

## Store rules

- An app's folder is named after its app id, and app ids start with `olymp-`.
- Every image is pinned as `tag@sha256:<digest>`; compose files contain no `build:`.
- An app's icon is `icon.png` in its folder (512 × 512, square corners: umbrelOS rounds
  them), exported from `icon.svg` with `rsvg-convert -w 512 icon.svg -o icon.png`. The
  manifest's `icon` is its raw GitHub URL on `main`; the SVG's would not show, because
  GitHub serves it as plain text.
- Secrets and personal data are never part of the store: no tokens, passwords, email
  addresses, host or tailnet names, chat ids. Each app keeps its secrets in its own data directory
  on the device, and `.gitignore` excludes app data except the `.gitkeep` files that
  create the data folders.

## Releasing an app version

Updates are made by the app's Release workflow: it builds the image, then runs
`scripts/update_store.py` from the app's repository, which sets `version` in the
app's `umbrel-app.yml` and the image references (`tag@sha256:<digest>`) in its
`docker-compose.yml`, and opens a pull request here when the workflow's
`OLYMP_STORE_TOKEN` secret is set; otherwise it prints the change to make by hand.

## Validation

The `validate` workflow runs on every pull request and on `main`:

```bash
pipx run yamllint --strict .   # YAML lint
sh scripts/validate.sh         # app ids, manifests, compose files, secret scan
```

`scripts/validate.sh` needs Docker with the Compose plugin and Python 3 with PyYAML.
