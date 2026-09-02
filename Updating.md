🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Updating

From **v1.44.0** the Toolkit tells you when a new version is out, and on Windows, macOS and
Linux it can install it for you. Docker and Home Assistant show the notice and are updated the
way they always were.

**Your data is always kept.** Login, map backups, settings, history, heat maps and the
mowed-area paint survive every update on every platform. You never have to sign in again or
rebuild your schedules.

See **[Release History](Release-History)** for what changed in each version.

## Beta channel

A beta build updates only to newer betas from this repository; the stable Toolkit never offers a beta. To leave the
beta, install the stable Toolkit from https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — your
data is kept. Home Assistant: the beta is a separate add-on (see [Beta](Beta)).

## The update notice

A blinking **⚠️** appears next to the **📖** in the header when a new version is available.
Click it to see what changed, then **Update Now** (Windows, macOS, Linux).

You'll see it stop, install and come back — the page reloads itself when it's done. It takes
about a minute.

**It never updates while the mower is working.** If the mower is mowing, paused, docking or
returning, the update waits until it's docked or idle. An automatic update that would have run
during a mow is deferred, not skipped.

## Settings → Updates

| Setting | What it does |
|---|---|
| **Check for updates** | Look right now, instead of waiting for the next scheduled check |
| **How often** | Hours, days, weekly, monthly — or never |
| **Install updates automatically** | Off by default. Installs at a time you choose |
| **Install at** | The time of day for automatic installs — pick one when the mower is normally docked |
| **Rollback Version** | Go back to an earlier version |

**"Install at" uses your [Toolkit time zone](Settings-Tab), not the clock of the machine running
it.** Before v1.45.0 it used the host's clock, so "3:00 AM" on a NAS or server set to UTC meant
something else entirely. Set the zone first.

Only real releases are ever offered. Test builds (`-inc` versions) are never advertised.

## Rolling back

**Settings → Updates → Rollback Version** installs an earlier version.

**Only v1.44.0 and newer can be rolled back to.** Earlier releases have no updater in them, so
going back to one would leave you with no way to update again except by re-downloading by hand.
The picker will not offer them.

The list is empty until you have a version to go back to — that's normal on a fresh install, and
the page says so rather than hiding the option.

Going backwards is riskier than going forwards: a newer version can read older settings, but an
older version has never seen anything newer. Only go back if a new version has actually caused
you a problem.

## Windows

Use **Update Now**, or download the newer **`.msi`** and run it. It installs straight over the
top — any version over any other — and cleans up after itself. The service restarts on its own,
and your tray icon comes back.

Coming from an old **`.exe`** install? Uninstall that first in Settings → Apps, then install
the `.msi`.

**Disk space.** Up to v1.46.1 every machine that had ever updated kept the installer it last used —
about **143 MB**, with the installation log — and nothing ever removed it. From v1.46.2 both are
deleted once the update has landed, and anything already left behind on your machine is cleaned up on
the next start. A failed update keeps its installer and log for a week so the failure can still be
diagnosed. The size shown in **Add or remove programs** is also correct now; it used to be reported
well above what is actually installed.

## macOS

Use **Update Now**. To update by hand instead, download the newer `lymow-mac` release and run:

```bash
sudo bash install.sh
```

`sudo` is required from v1.44.0 — see **[Install on macOS](Install-macOS)** for why.

## Linux / Ubuntu / Raspberry Pi

Use **Update Now**, or download the newer `lymow-ubuntu` release, unpack it and re-run:

```bash
sudo bash install.sh
```

It's idempotent — it reuses your login and backups, updates the app and restarts the service.

## Docker

The Toolkit shows the notice but a container can't replace itself — that would need access to
the Docker socket, which is root on the host. Update it the normal way:

```bash
docker compose pull
docker compose up -d
```

### Updating from a version older than v1.44.0 — do this once

Older installs **build the image on your own machine** instead of pulling a prebuilt one, so
`docker compose pull` does nothing for them and every update rebuilds from scratch.

Replace your `docker-compose.yml` with the one in the new `lymow-docker` download, or change the
build line yourself:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Then `docker compose pull && docker compose up -d`. From then on updates are a download.
Your `./data` — login, settings, map backups — is untouched.

**To update automatically**, run [Watchtower](https://containrrr.dev/watchtower/) alongside it:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Your `./data` folder is untouched by any of this.

## Home Assistant

Home Assistant shows an **Update** button on the add-on page when a new version is out. Click
it — that's the whole process.

**To update automatically**, turn on **Auto update** on that same add-on page. **Watchdog**,
beside it, restarts the add-on if it ever stops — worth having on for a mower being monitored.

Add-on updates belong to Supervisor, which already knows how to do them safely, so the Toolkit
does not try to do it itself.

## How do I know which version I'm on?

It's shown in the dashboard header. If it ever reads **0.0.0**, something went wrong with the
install — say so in a [bug report](Reporting-Bugs-and-Security).

## Should I update?

Yes, generally — most releases are bug fixes for things people hit in the field, and the
[changelog](Release-History) is written in plain English so you can see whether a fix affects
you. Only the latest version is supported for bug reports and security fixes.
