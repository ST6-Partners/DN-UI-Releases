# Dreadnought UI — Releases

This repo's only job is to host **release artifacts** for [Dreadnought UI](https://github.com/ST6-Partners/DN-CC-UI). Source code lives in the source repo; binaries land here.

## Why a separate repo

Two reasons:

1. **Public binaries, private source.** Teammates' apps fetch `latest.json` from this repo over unauthenticated HTTPS to check for updates. The source repo stays private; only the compiled bundles are public.
2. **Auto-updater simplicity.** Tauri's built-in updater plugin (in the installed app) polls a fixed URL: `https://github.com/ST6-Partners/DN-UI-Releases/releases/latest/download/latest.json`. Keeping releases in a stable, dedicated location means we never have to migrate that URL.

## What's in each release

Every published release here contains exactly four assets:

| File | Purpose |
|---|---|
| `Dreadnought UI_<version>_aarch64.dmg` | Drag-install bundle for fresh-installs (right-click → Open on first launch for Gatekeeper) |
| `Dreadnought UI.app.tar.gz` | The auto-updater's update payload (extracted, swapped in place over `/Applications/Dreadnought UI.app`) |
| `Dreadnought UI.app.tar.gz.sig` | Minisign signature, verified against the public key baked into the running app |
| `latest.json` | Update manifest: `{ version, pub_date, platforms: { darwin-aarch64: { url, signature } } }` |

## How releases get cut

Tag-driven CI in the source repo:

1. `git tag v0.1.2 && git push --tags` (in `ST6-Partners/DN-CC-UI`)
2. GitHub Actions workflow runs on `macos-14` runner
3. Pauses for manual approval on the `release` environment
4. After approval, builds + signs, publishes the four assets here

See [`docs/RELEASE-PROCESS.md`](https://github.com/ST6-Partners/DN-CC-UI/blob/main/docs/RELEASE-PROCESS.md) in the source repo for the operator's view.

## How updates reach teammates

Each installed Dreadnought UI app polls the `latest.json` URL on startup. If a newer version is available:

1. Modal prompts: "Update available — Install & Restart?"
2. App downloads the `.app.tar.gz`
3. Verifies the `.sig` against its baked-in pubkey
4. Atomically swaps the new bundle over the running one
5. Relaunches into the new version

User's settings, `~/.claude`, history — all preserved (they live in user dirs, not in the bundle).

## Versioning

- `vX.Y.Z` — production release; auto-updater treats as latest
- `vX.Y.Z-rcN` — release candidate; marked as **Prerelease** on GitHub; auto-updater **ignores** it

This repo contains nothing else of substance. It's a delivery channel, not a development surface.

## For non-technical teammates

If you've been asked to install Dreadnought UI:

1. Download the latest `.dmg` from [Releases](https://github.com/ST6-Partners/DN-UI-Releases/releases/latest)
2. Open the `.dmg`, drag **Dreadnought UI** to your **Applications** folder
3. First launch: in Finder, **right-click** Dreadnought UI in Applications → **Open** (this dismisses macOS's unverified-developer warning, once)
4. After first launch, the app handles its own updates

See [`INSTALL-TEAM.md`](https://github.com/ST6-Partners/DN-CC-UI/blob/main/docs/INSTALL-TEAM.md) in the source repo for the longer walkthrough.

---

*Maintained by [Jacob Squire](https://github.com/jms-st6) at [ST6 Partners](https://st6partners.com).*
