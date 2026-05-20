# VisualClone Releases

This repo hosts update manifests + signed binaries for **VisualClone**.
The app's in-app auto-updater fetches `latest.json` from this repo to
discover new versions.

## Files

- **`latest.json`** — The update manifest. The running app polls this on launch + every 6h. When `version` here is greater than the installed version, the app prompts the user to update.
- **GitHub Releases** (tags) — Each release uploads the signed `VisualClone.app.tar.gz` (referenced by URL from `latest.json`).

## How to publish a new version

See `RELEASE.md` in the main `visualclone` repo for the full workflow.
Quick version:

1. Bump `version` in `src-tauri/tauri.conf.json` of the main repo.
2. Build with `TAURI_SIGNING_PRIVATE_KEY="$(cat ~/.tauri/visualclone.key)" npm run tauri:build`.
3. Create a GitHub Release here (e.g. `v0.1.1`), upload the produced `VisualClone.app.tar.gz`.
4. Update `latest.json` in this repo's `main` branch — bump `version`, replace `signature` with the contents of `VisualClone.app.tar.gz.sig`, point `url` at the new release asset.
5. Commit + push.

The user's app picks up the change within 6h (or on next launch).

## Why a separate repo?

`raw.githubusercontent.com/<user>/<repo>/main/latest.json` is fetchable
without auth as long as the repo is public. Keeping it separate from the
source tree means a release publish is a tiny commit here — no need to
ship app source to refresh a pointer.
