🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Lymow Toolkit v2 Beta Wiki

A free companion dashboard for the **Lymow One** robotic mower. You run it on your own
computer, sign in with **your own Lymow account**, and it controls your real mower — plus it
does a pile of things the official app can't: a real scheduler, a mow-history calendar, a
per-zone freshness map, RTK and radio-link heat maps, and safety guards that pause and
recover the mower on their own.

> **Independent community project — not affiliated with, endorsed by, or supported by Lymow.**
> "Lymow" and "Lymow One" are used only to describe what it works with.

> **🧪 This is the v2 BETA — Fleet Mode.** Recommended for now to people with **two or more mowers**. Read
> **[Beta](Beta)** first: what changes on your machine, how to go back, how to report a problem. The stable
> Toolkit is at https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Download the latest beta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Before you start

This software controls a **real machine with spinning blades**, and it is provided with **no
warranty**. Please read **[Safety and Disclaimer](Safety-and-Disclaimer)** — it's short.

---

## Get it running in 5 minutes

1. **Install it** — pick your platform below.
2. **Open the dashboard** in a browser, usually `http://localhost:8787` (or
   `http://<that-computer's-IP>:8787` from your phone).
3. **Set a dashboard password**, then **sign in with your Lymow account** — the same email and
   password (or Google account) you use in the official Lymow app.
4. **Leave it running.** Scheduling, the safety guards, and history capture all run *from your
   computer*. The browser tab does **not** need to stay open — but the program does need to be
   running. Every installer can set it up as an always-on background service.

Full walkthrough: **[First Run and Sign-In](First-Run-and-Sign-In)**

---

## Install guides

| Platform | Guide | What you download |
|---|---|---|
| 🪟 **Windows 10/11** | **[Install on Windows](Install-Windows)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel or Apple Silicon) | **[Install on macOS](Install-macOS)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Install on Linux](Install-Linux)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (any OS, NAS, Pi) | **[Install with Docker](Install-Docker)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Install the HA App (Add-on)](Install-Home-Assistant)** | App store repository |

Also: **[Updating](Updating)** · **[Uninstalling](Uninstalling)**

---

## Fleet Mode (v2)

Running two or more mowers as one: **[Fleet Mode](Fleet-Mode)** — locations, the fleet map, fleet controls,
per-mower tabs, the fleet Calendar, the camera grid and broadcast settings.

## Using it — the five tabs

The dashboard has five tabs. Each has its own page here:

| Tab | What's on it |
|---|---|
| 📊 **[Overview](Overview-Tab)** | Live status, the map, overlays, and the Mow / Pause / Dock controls |
| 📷 **[Remote](Remote-Tab)** | Live camera, drive it yourself, blade spin, LED, 4G on/off |
| 🗓️ **[Calendar and Scheduling](Calendar-and-Scheduling)** | Mow history calendar, freshness, and the scheduler |
| 📜 **[Advanced Data](Advanced-Data-Tab)** | Event log, diagnostics, RTK logs, exports |
| ⚙️ **[Settings](Settings-Tab)** | Safety guards, map backups, account, night lights, **time zone**, units, remote access |

## Go deeper

- **[Cutting Settings Explained](Cutting-Settings-Explained)** — height, speed, pattern, mow
  order, spacing, and the one rule that decides whether a setting is per-zone or global.
- **[Maps, Zones and Backups](Maps-Zones-and-Backups)** — rename zones, mow across two maps,
  back up and restore, copy a map to a second mower.
- **[RTK and Link Heat Maps](RTK-and-Link-Heat-Maps)** — find dead spots, site your RTK base,
  and catch random dropouts automatically.
- **[Safety Guards and Auto-Recovery](Safety-Guards-and-Auto-Recovery)** — what pauses the
  mower, what clears faults for you, and what it deliberately won't do.
- **[Remote Access and Your Phone](Remote-Access-and-Phone)** — the permanent link, the QR
  code, and how to add it to your home screen like an app.

## 📖 Built-in glossary

Every term in the app is defined **inside the app** — tap **📖** beside the version. It's grouped by
tab, searchable, spells out every abbreviation, explains what each setting's options do, and covers
all 113 mower error and warning codes. It opens on whichever tab you're already looking at.

## When something's wrong

- **[Troubleshooting](Troubleshooting)** — start here.
- **[FAQ](FAQ)** — the questions that come up most.
- **[Reporting Bugs and Security Issues](Reporting-Bugs-and-Security)** — how to report, and
  what never to paste in public.
- **[Release History](Release-History)** — what changed, newest first.

---

## ☕ Donations

If the Toolkit is useful to you, you can support its development at
**<https://ko-fi.com/lymow_toolkit>**.

It is free and always will be — donations are appreciated, never expected.

## Community

👉 **Facebook group:** https://www.facebook.com/share/g/1Jc7YfPStf/

Questions, feature ideas, and "did this happen to you too?" all belong there. Bug reports are
better as [issues](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Thanks

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — the Home Assistant
integration for the Lymow One, and the authoritative reference for the device protocol this
project is built on. Huge thanks to that project and its authors.
