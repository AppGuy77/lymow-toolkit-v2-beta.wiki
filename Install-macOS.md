🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Install on macOS

Works on both **Apple Silicon** (M-series / A-series) and **Intel** Macs.

## 1. Download and unpack

From the **[latest release](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**,
download **`lymow-mac-vX.Y.Z.tar.gz`** and unpack it (double-click, or `tar xzf` it). You'll
get a `lymow-mac` folder.

## 2. Install

Open **Terminal**, `cd` into that folder, and run:

```bash
sudo bash install.sh
```

### Why this needs `sudo`

Nobody should hand out admin rights without a reason, so here is the exact one.

macOS has a privacy feature called **Local Network access** that stops apps talking to other
devices on your own network unless you approve them. Your mower's live camera is exactly that:
a direct connection from this Mac to the mower on your Wi-Fi.

macOS only ever *asks* for that approval for certain kinds of connection, and the camera is not
one of them. Installed as an ordinary background app, the Toolkit's connection to the mower is
refused by the system before it leaves the Mac — reported as **"No route to host"** — and there
is nothing in System Settings to switch on. The camera then fails forever on a network that is
working perfectly.

Background services installed with `sudo` are not subject to that restriction. That is the whole
reason.

`sudo` is used **only** to install the background service (in `/Library/LaunchDaemons`) and the
Desktop app. Nothing is sent anywhere, no other software is installed system-wide, and
`sudo bash uninstall.sh` removes all of it.

### It may move itself, and that is deliberate

If you unpacked it in **Downloads**, **Desktop** or **Documents**, the installer copies itself to
`/usr/local/lymow-toolkit` and carries on from there. macOS blocks background services from
reading those folders — even as root — so a Toolkit installed in one could never start. It tells
you when it moves. Afterwards the real install lives there, and the copy you unpacked can be
deleted.

The installer also downloads the small camera helper **go2rtc** (needed for the live Wi-Fi camera) and a supported
**Python** if your Mac doesn't have one. Nothing else is installed system-wide.

## 3. Open it

The Toolkit is **already running** — it starts at boot and restarts itself if it stops, the same
as the Windows and Linux versions.

Double-click **Lymow Toolkit** on your Desktop. It opens **http://127.0.0.1:8787**, and starts
the service first if it is stopped. Then follow
**[First Run and Sign-In](First-Run-and-Sign-In)**.

From your **iPhone/iPad** on the same Wi-Fi, use the `http://<your-Mac's-IP>:8787` link that
`install.sh` printed, then use the in-app QR → **Add to Home Screen** to keep it as an app
button. (Find the IP under  → System Settings → Wi-Fi → Details.) If macOS asks to allow
incoming connections, click **Allow**.

## Stopping it

Use the **Shut down** button in the Toolkit, next to Log out. It asks first, because while the
Toolkit is off nothing is watching the mower — no alerts, no auto-resume, no safety auto-pause.

Start it again from the **Lymow Toolkit** app on your Desktop. Rebooting the Mac also starts it
again; shutting down does not disable it.

## Signing in with Google or Apple

Email and password sign-in just works. **"Sign in with Google"** and **"Sign in with Apple"** need a
browser to catch the sign-in reply, and `install.sh` sets that up for you:

- It builds a small helper app — **"Lymow Sign-In.app"**, created right on your Mac during
  install — that catches the response. The first time, your browser asks permission to open
  **"Lymow Sign-In"**: allow it, and tick **Always allow** so it never asks again.
  `install.sh` prints `[2b] macOS — Google/Apple sign-in handler registered`.
- Opening the dashboard **from your phone or another computer** works too: the toolkit
  notices you're not on the Mac itself and shows the sign-in browser right inside the
  dashboard instead.

More detail: **[First Run and Sign-In](First-Run-and-Sign-In)**.

## Optional: a clickable app icon

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Open the `.dmg` and drag the app into Applications.

## Keeping it running

From **v1.44.0** macOS runs as a background service, the same as Windows and Linux. It starts at
boot, restarts itself if it stops, and does not need a Terminal window open. This matters,
because **scheduled mows and the safety guards only work while the Toolkit is running**.

Before v1.44.0 it only ran while a Terminal window stayed open and never came back after a
reboot, so monitoring stopped without warning. If you are on an older version, updating fixes
that.

The Mac does have to stay awake to keep watching. If yours sleeps, consider running it on an
always-on machine instead: a Raspberry Pi, a NAS, or Home Assistant. See
**[Install with Docker](Install-Docker)** and
**[Install the HA App (Add-on)](Install-Home-Assistant)**.

Note that the toolkit no longer has to be on the same network as the mower — everything except
the free Wi-Fi camera path runs through the cloud. See **[Remote Tab](Remote-Tab)** for what
that means for camera data usage.

## Requirements

Just macOS and an internet connection. The Toolkit needs **Python 3.10 or newer** and the camera helper **go2rtc**;
`install.sh` finds them if you have them and downloads them if you don't — nothing is installed
system-wide and you are never asked to go and fetch anything.

(Apple ships Python 3.9, which is too old. The installer notices and downloads a supported one
into its own folder rather than touching your system.)

The away-from-home link needs a small helper, which is downloaded the same way — in the background,
with what it did written to `vendor/cloudflared/install.log`. If that download does not finish, the
toolkit installs it itself the next time it starts (v1.46.3 and newer), so away access is never
something you have to reinstall for. See **[Remote Access & Phone](Remote-Access-and-Phone)**.

Prefer a container? Use the **[Docker](Install-Docker)** download instead.

## Updating

From v1.44.0 the Toolkit tells you when a new version is out and can install it for you —
**Settings → Updates**, or the ⚠️ in the header. To update by hand instead, download the newer
`lymow-mac` release and run `sudo bash install.sh` again; it reuses your login and backups.
See **[Updating](Updating)**.

## Uninstalling

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Run it from the real install folder — `/usr/local/lymow-toolkit` if the installer moved itself
there. It removes the background service and the Desktop app as well as the files.

See **[Uninstalling](Uninstalling)**.
