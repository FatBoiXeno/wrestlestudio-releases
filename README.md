# WrestleStudio releases

**WrestleStudio** is a plugin for **TRIBUTE Remastered** (WWE 2K26 modding). It puts Media Importer, Show Tabs,
Attire Fit, Menu Maker and Belt Manager in one TRIBUTE window, with one Setup for all of them.
Brought to you by TRIBUTE & Xeno.

This repository holds **only release downloads and the update feed** that WrestleStudio's built-in updater reads.
There is no source code here.

## Install (first time)

1. Close TRIBUTE and the game.
2. Download the full WrestleStudio zip and extract the **whole** zip (right-click > Extract All...).
3. Double-click **Install WrestleStudio.bat**. It finds your TRIBUTE (or asks for it) and puts every tool in
   TRIBUTE's `Plugins` folder.
4. Start TRIBUTE, press **Plugins** (Power Tools card) and open **WrestleStudio**. The first time it opens on Setup:
   pick what it can't find, then press Start.

You need TRIBUTE Remastered with the plugin dev kit (`TCore\Tribute.DevKit.dll`) and WWE 2K26.

## Updating from inside WrestleStudio

WrestleStudio (1.1.7 and newer) has an **Updates** page in its sidebar, under Setup:

- It checks this repository's `latest.json` and shows **Up to date** or **Update to X** with the notes.
  Offline it just says it can't check; WrestleStudio works as usual.
- Nothing downloads or installs until you press **Download and install**.
- The download is checked (exact size and SHA-256) before anything is used.
- TRIBUTE keeps WrestleStudio's files in use while it runs, so the update goes in **when you close TRIBUTE**
  (a small helper, `WrestleStudioUpdater.exe`, waits for that). Your old version is backed up first, your
  settings and data stay, and if the new version doesn't check out the old one is put straight back.
- Earlier versions are listed on the Updates page with a **Go back to this** button.
- **Stable** or **Test builds**: testers can switch the Updates page to Test builds to get pre-releases.

The updater only uses GitHub's public pages: no account, no key, no token.

## The update feed

`latest.json` (read from `https://raw.githubusercontent.com/FatBoiXeno/wrestlestudio-releases/main/latest.json`):

```json
{
  "schema": 1,
  "product": "WrestleStudio",
  "channels": {
    "stable": null,
    "test": {
      "version": "1.1.8-test",
      "zip": "https://github.com/FatBoiXeno/wrestlestudio-releases/releases/download/v1.1.8-test/WrestleStudio-plugin-1.1.8-test-1c83a78d.zip",
      "sha256": "<64 hex>",
      "size": 123456,
      "notes": "What changed",
      "notes_url": "https://github.com/FatBoiXeno/wrestlestudio-releases/releases/tag/v1.1.8-test",
      "min_tribute": "2.2.0",
      "min_api": 1,
      "published": "2026-12-21"
    }
  }
}
```

A channel is `null` until something is published on it. Test builds are GitHub **pre-releases**.
Each update zip (`WrestleStudio-plugin-<version>-<first 8 of its sha256>.zip`, so every build has its own address)
holds `update.json` (every file with its size and SHA-256) and the `WrestleStudio` plugin folder.
