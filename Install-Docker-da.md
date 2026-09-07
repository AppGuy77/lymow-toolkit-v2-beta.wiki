🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Installer med Docker

Kører Toolkittet i en container på Linux, en NAS (Synology/QNAP), en Raspberry Pi, macOS eller Windows. Imaget bygges **native til din CPU** — Intel/AMD (amd64), ARM / Raspberry Pi / NVIDIA Jetson (arm64, armv7) og Apple Silicon.

Kører du Home Assistant OS? Brug **[Home Assistant-add-on'et](Install-Home-Assistant-da)** i stedet.

## Det ene, du skal have styr på: hvilken compose-fil

Der findes **to** compose-filer, og at vælge den forkerte er det absolut mest almindelige Docker-problem.

| Dit system | Kommando |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Hvorfor:** standardfilen `docker-compose.yml` bruger `network_mode: host`, som er den pålidelige
opsætning på Linux/NAS/Pi — Dockers bridge-netværk dér videresender ofte ikke en publiceret port til
resten af dit LAN, hvilket giver det klassiske symptom „virker på `localhost`, afvises fra min
telefon“. På Docker Desktop (Mac/Windows) er host-tilstand kun localhost, så dér bruges
`docker-compose.desktop.yml`, som publicerer port 8787 korrekt (og 8788, UDP + TCP, til
WiFi-kamerabilledet på andre pc'er i dit netværk).

Tip, så du slipper for at skrive `-f` hver gang:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Installer Docker

- **Linux:** Docker Engine + Compose-pluginet — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2-backend) — https://docs.docker.com/desktop/install/windows-install/

> **Linux-rettigheder:** hvis din bruger ikke er root og ikke er i gruppen `docker`, skal du foran
> hver `docker`-kommando sætte `sudo`. For at undgå det: `sudo usermod -aG docker $USER`, og log derefter ud
> og ind igen.

## 2. Hent og pak ud

Fra den **[nyeste version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)** henter du **`lymow-docker-vX.Y.Z.tar.gz`**, pakker den ud og går med `cd` ind i mappen.

## 3. Start det

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Første kørsel bygger imaget, hvilket tager nogle minutter (længere på en Pi). Derefter starter det med det samme.

## 4. Åbn det

**http://localhost:8787** på værtsmaskinen, eller **http://\<værts-IP\>:8787** fra en telefon eller en anden computer på samme netværk. Følg derefter **[Første start og login](First-Run-and-Sign-In-da)**.

**Log ind med Google** virker her uden ekstra opsætning: containeren medbringer Chromium, så login-browseren åbner direkte inde i dashboardet og fuldføres af sig selv — intet at kopiere/indsætte.

## Dine data

Alt det, du holder af — login, sikkerhedskopier af kortet, indstillinger, historik — ligger i mappen **`./data`** ved siden af `docker-compose.yml` (monteret i containeren som `/app/data`). Den overlever `docker compose down`, `up` og genopbygning af imaget.

## Daglige kommandoer

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Tilføj `-f docker-compose.desktop.yml` til hver af dem på Mac/Windows.)

## Containeren kører, men siden indlæses ikke

Gå disse igennem i rækkefølge. `0B / 0B` under NET I/O i `docker stats` er normalt og betyder **ikke**, at den er nede.

1. **Kan værtsmaskinen nå den?**
   ```bash
   curl -v http://localhost:8787
   ```
   Virker lokalt, men ikke fra andre enheder → firewall eller forkert IP (trin 3–4). Fejler også lokalt → trin 2.
2. **Startede den rent, og hvad bandt den sig til?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Firewall** —
   - Linux: `sudo ufw status verbose`; hvis 8787 ikke er tilladt,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (8788, UDP + TCP, bærer WiFi-kamerabilledet ud til browsere på andre pc'er i dit netværk)
   - Windows: tillad indgående TCP 8787 og UDP + TCP 8788 (acceptér Docker-prompterne, eller i en PowerShell kørt som administrator:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: godkend prompten, eller Systemindstillinger → Netværk → Firewall.
4. **Rigtig IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) eller Systemindstillinger → Wi-Fi → Detaljer (macOS). Gå derefter til `http://<that-IP>:8787`.
5. **Er porten allerede i brug?** På Docker Desktop redigerer du `docker-compose.desktop.yml` og ændrer det venstre tal, f.eks. `- "8888:8787"`, og bruger derefter `http://localhost:8888`.

## Automatiske opdateringer

Toolkittet viser en ⚠️, når der er en ny version, men en container kan ikke udskifte sig selv — det ville kræve Docker-socketen, som er root på værtsmaskinen. Opdater den med:

```bash
docker compose pull
docker compose up -d
```

Vil du have det gjort automatisk, så kør [Watchtower](https://containrrr.dev/watchtower/) ved siden af:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Din `./data`-mappe — login, indstillinger, sikkerhedskopier af kortet — rører intet af dette.

## Afinstaller / start forfra

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Din `./data`-mappe rører det ikke.

Vil du også slette dit gemte login, dine kort og dine indstillinger — **uigenkaldeligt**, og `docker compose down` gør det med vilje *ikke*:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Og for også at rydde cachede build-lag: `docker builder prune`.

## NAS-appbutikker: Unraid, UGREEN, Synology, QNAP

Siden **v1.45.0** publiceres imaget også på Docker Hub, så det dukker op, når du **søger**, i stedet for at du skal indsætte en registry-sti.

- **Unraid** — fanen **Apps**, søg efter **lymow**, og tryk Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — i Docker-appen søger du efter **lymow** i registryet eller henter `appguy77/lymow-toolkit` ved navn.
- **Docker Desktop / kommandolinje**:

```bash
docker pull appguy77/lymow-toolkit
```

Lås en version fast, hvis du foretrækker det: `appguy77/lymow-toolkit:1.45.1`.

**Sæt netværkstilstanden til `host`** på alle disse, ligesom i standard-compose-filen — NAS-bridges videresender meget ofte ikke en publiceret port til resten af dit LAN, og Toolkittet ser så ud til at være „startet, men kan ikke nås“. Se noten øverst på denne side.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` virker stadig og er det, compose-filen og Home Assistant-add-on'et bruger — de to registries indeholder det identiske image, samme digests. Docker Hub findes udelukkende, fordi NAS-brugerflader kun kan søge dér.

## Avanceret: ét image til alle CPU'er

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
De fleste har ikke brug for dette — et almindeligt `docker compose up -d` bygger allerede til din CPU.
