🌐 **🇬🇧 English** · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Install with Docker

Runs the toolkit in a container on Linux, a NAS (Synology/QNAP), a Raspberry Pi, macOS, or
Windows. The image builds **natively for your CPU** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7), and Apple Silicon.

Running Home Assistant OS? Use the **[Home Assistant add-on](Install-Home-Assistant)** instead.

## The one thing to get right: which compose file

There are **two** compose files, and picking the wrong one is the single most common Docker
problem.

| Your system | Command |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Why:** the default `docker-compose.yml` uses `network_mode: host`, which is the reliable
setup on Linux/NAS/Pi — Docker's bridge network there often won't forward a published port to
the rest of your LAN, giving you the classic "works on `localhost`, refused from my phone"
symptom. On Docker Desktop (Mac/Windows) host mode is localhost-only, so those use
`docker-compose.desktop.yml`, which publishes port 8787 properly (and 8788, UDP + TCP, for the WiFi
camera picture on other PCs of your network).

Tip to avoid typing `-f` every time:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Install Docker

- **Linux:** Docker Engine + the Compose plugin — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2 backend) — https://docs.docker.com/desktop/install/windows-install/

> **Linux permissions:** if your user isn't root and isn't in the `docker` group, prefix every
> `docker` command with `sudo`. To avoid that: `sudo usermod -aG docker $USER`, then log out
> and back in.

## 2. Download and unpack

From the **[latest release](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**,
download **`lymow-docker-vX.Y.Z.tar.gz`**, unpack it, and `cd` into the folder.

## 3. Start it

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

The first run builds the image, which takes a few minutes (longer on a Pi). After that it
starts instantly.

## 4. Open it

**http://localhost:8787** on the host, or **http://\<host-IP\>:8787** from a phone or another
computer on the same network. Then follow **[First Run and Sign-In](First-Run-and-Sign-In)**.

**Signing in with Google** works here with no extra setup: the container bundles Chromium, so
the sign-in browser opens right inside the dashboard and finishes on its own — no copy/paste.

## Your data

Everything you care about — login, map backups, settings, history — lives in the **`./data`**
folder next to `docker-compose.yml` (mounted into the container at `/app/data`). It survives
`docker compose down`, `up`, and image rebuilds.

## Everyday commands

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Add `-f docker-compose.desktop.yml` to each on Mac/Windows.)

## Container is up but the page won't load

Work through these in order. `0B / 0B` under NET I/O in `docker stats` is normal and does
**not** mean it's down.

1. **Can the host reach it?**
   ```bash
   curl -v http://localhost:8787
   ```
   Works locally but not from other devices → firewall or wrong IP (steps 3–4).
   Fails locally too → step 2.
2. **Did it start cleanly, and what did it bind to?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Firewall** —
   - Linux: `sudo ufw status verbose`; if 8787 isn't allowed,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (8788, UDP + TCP, carries the WiFi camera picture to browsers on other PCs of your network)
   - Windows: allow inbound TCP 8787 and UDP + TCP 8788 (accept the Docker prompts, or in an elevated PowerShell:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: approve the prompt, or System Settings → Network → Firewall.
4. **Right IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows), or System Settings →
   Wi-Fi → Details (macOS). Then browse to `http://<that-IP>:8787`.
5. **Port already in use?** On Docker Desktop, edit `docker-compose.desktop.yml` and change the
   left number, e.g. `- "8888:8787"`, then use `http://localhost:8888`.

## Automatic updates

The Toolkit shows a ⚠️ when a new version is out, but a container cannot replace itself — that
would need the Docker socket, which is root on the host. Update it with:

```bash
docker compose pull
docker compose up -d
```

To have that happen for you, run [Watchtower](https://containrrr.dev/watchtower/) alongside it:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Your `./data` folder — login, settings, map backups — is untouched by any of this.

## Uninstall / clean slate

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Your `./data` is untouched by that.

To also delete your saved login, maps, and settings — **irreversible**, and `docker compose
down` deliberately does *not* do it:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
And to clear cached build layers too: `docker builder prune`.

## NAS app stores: Unraid, UGREEN, Synology, QNAP

Since **v1.45.0** the image is published to Docker Hub as well, so it turns up when you **search**
instead of having to paste a registry path.

- **Unraid** — **Apps** tab, search **lymow**, then Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — in the Docker app, search **lymow** in the registry, or pull
  `appguy77/lymow-toolkit` by name.
- **Docker Desktop / command line**:

```bash
docker pull appguy77/lymow-toolkit
```

Pin a version if you prefer: `appguy77/lymow-toolkit:1.45.1`.

**Set the network mode to `host`** on any of these, the same as the default compose file — NAS
bridges very often don't forward a published port to the rest of your LAN, and the Toolkit then
looks "started but unreachable". See the note at the top of this page.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` still works and is what the compose file and the Home Assistant
add-on use — the two registries carry the identical image, same digests. Docker Hub exists purely
because NAS interfaces can only search it.

## Advanced: one image for all CPUs

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Most people don't need this — a plain `docker compose up -d` already builds for your CPU.
