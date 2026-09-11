🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Uninstalling

Every platform separates **removing the program** from **deleting your data** (login, map
backups, settings, history). Removing the program leaves your data alone on purpose, so a
reinstall picks up where you left off. Deleting the data is a deliberate, separate step — and
it's **irreversible**.

> **Uninstalling the toolkit doesn't touch your mower.** Your maps, zones, and the mower's own
> settings live on the mower and in your Lymow account. Schedules you created *in the toolkit*
> stop firing, because they run from your computer — but any schedule you made in the official
> Lymow app is unaffected.

## Windows

1. Settings → **Apps** → **Lymow Toolkit** → **Uninstall**.

That stops and removes the `LymowToolkit` service, the program files, the shortcuts, and the
firewall rule.

2. To also delete your data — **irreversible**:

```
C:\ProgramData\Lymow
```

Delete that folder. The uninstaller intentionally preserves it.

## macOS

From **v1.44.0** macOS installs a background service and a Desktop app, so uninstalling needs
`sudo` — and must be run from the **real install folder**, which is `/usr/local/lymow-toolkit` if
the installer moved itself there during install.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Then delete the install folder itself.

Skipping `uninstall.sh` leaves the background service in place: it is set to restart itself, so
it would keep starting at every boot out of a folder you deleted.

On **older versions** (before v1.44.0) there was no service — `bash uninstall.sh` without `sudo`
was enough, and you just deleted the `lymow-mac` folder.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Then remove the `lymow-ubuntu` folder if you want it gone entirely.

## Docker

Stop and remove the container plus the images it built:

```bash
docker compose down --rmi all
```

Your **`./data`** folder is untouched by that. To also delete your saved login, maps, and
settings — **irreversible**, and `docker compose down` deliberately does *not* do it for you:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

For a completely clean slate, also clear cached build layers:

```bash
docker builder prune
```

## Home Assistant

On the Lymow Toolkit app page, click **Uninstall**. That removes the app and its data together.

To also stop tracking the repository: **Settings → Apps → Install app → ⋮ → Repositories** →
remove `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 renamed **Add-ons** to **Apps**. On an older version that menu is
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Backing up first

If there's any chance you'll come back, the thing worth saving is your **map backups**. In
**[Settings](Settings-Tab)** → Maps, use **Back up current map** to save a cloud restore point
for each map before you delete anything — they stay on your account and can be restored later,
even to a new install. See **[Maps, Zones and Backups](Maps-Zones-and-Backups)**.
