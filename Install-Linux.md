🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Install on Linux / Ubuntu / Raspberry Pi

Installs as a **24/7 background service** on Ubuntu, Debian, Raspberry Pi OS and similar.
Works on Intel/AMD and ARM machines. This is the best setup for scheduling, because the
machine is usually always on.

Prefer a container? Use **[Docker](Install-Docker)** instead — same application.

## 1. Download and unpack

From the **[latest release](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Install

```bash
sudo bash install.sh
```

That's the whole install. It sets up a local Python environment, installs the small camera helper **go2rtc** (needed for
the live Wi-Fi camera), installs the background service, opens the firewall, optionally fetches
the remote-access helper, and then prints your **local link and a QR code**.

Every step reports what actually happened — if something could not be installed it says so, and
shows the real error rather than a generic message. The link it prints is checked before it is
shown.

The remote-access helper downloads in the background so it can never hold up the install, and what
it did is written to `vendor/cloudflared/install.log`. If that download does not finish, the toolkit
installs the helper itself the next time it starts (v1.46.3 and newer) — you don't need to reinstall.

It's safe to re-run — it's idempotent, and re-running is exactly how you update.

## 3. Open it

- On this machine: **http://127.0.0.1:8787**
- From a phone or another device on the same Wi-Fi: the `http://<this-ip>:8787` link that
  `install.sh` printed.

On your phone, use **Add to Home Screen** to keep it as an app button. Then follow
**[First Run and Sign-In](First-Run-and-Sign-In)**.

## Signing in with Google — desktop *and* headless server

Email/password sign-in works the same everywhere, with no extra steps. **"Sign in with
Google"** needs a real browser to catch Google's reply, and `install.sh` sets up whichever
case you are:

- **Ubuntu desktop** (this machine has a graphical desktop): it registers a sign-in handler,
  so Google sign-in finishes on its own — click, pick your account, done. You'll see
  `[2b] Desktop detected — Google sign-in handler registered`.
  Opening the dashboard from your **phone or another PC** also works: the toolkit notices the
  viewer isn't on this machine and shows the sign-in browser right inside the dashboard.
- **Headless server** (Ubuntu Server, a Pi with no desktop): there's no local browser to
  catch the reply, so `install.sh` installs a small on-box browser (Chromium) and "Sign in
  with Google" opens **right inside the dashboard** — you sign in there and it finishes by
  itself, nothing to copy or paste. You'll see
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  If Chromium can't be installed it falls back to pasting the returned address — and
  **email/password sign-in avoids all of this** on a server.

## The service

The installer creates a systemd service that starts at boot and restarts on failure:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Leave it running.** Scheduled mows, the safety guards, and history capture all fire from
this machine — the browser tab does not need to be open, but the service does need to be up.

## Options

| Variable | Effect |
|---|---|
| `LYMOW_PORT=8791` | Change the port it listens on — the firewall rule, the printed link and the service all follow it |
| `LYMOW_NO_REMOTE=1` | Skip downloading the remote-access helper during install |

For example: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Updating

From **v1.44.0** the Toolkit tells you when a new version is out and can install it for you —
**Settings → Updates**, or the ⚠️ in the header. To update by hand instead, download the newer
release, unpack it over/next to the old folder, and run `sudo bash install.sh` again. It reuses
your login and backups. See **[Updating](Updating)**.

## Stopping it

Use the **Shut down** button in the Toolkit, next to Log out. It asks first, because while the
Toolkit is off nothing is watching the mower.

On a headless server, remember you will need terminal or SSH access to start it again:

```bash
sudo systemctl start lymow
```

Rebooting the machine also starts it again — shutting down does not disable the service.

## Uninstalling

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

See **[Uninstalling](Uninstalling)**.

## Trouble?

- **Reachable on `localhost` but refused from other devices** → firewall. Check
  `sudo ufw status verbose`; if 8787 isn't allowed:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, carries the WiFi camera picture to browsers on other PCs of your network.)
- **Not reachable at all** → check `sudo systemctl status lymow` and
  `sudo journalctl -u lymow -n 50`.

More in **[Troubleshooting](Troubleshooting)**.
