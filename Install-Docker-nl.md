🌐 [🇬🇧 English](Install-Docker) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Installeren met Docker

Draait de Toolkit in een container op Linux, een NAS (Synology/QNAP), een Raspberry Pi, macOS of
Windows. De image wordt **native voor jouw CPU** gebouwd — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) en Apple Silicon.

Draai je Home Assistant OS? Gebruik dan de **[Home Assistant-add-on](Install-Home-Assistant-nl)**.

## Het ene ding dat goed moet: welk compose-bestand

Er zijn **twee** compose-bestanden, en het verkeerde kiezen is veruit het meest voorkomende
Docker-probleem.

| Jouw systeem | Commando |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Waarom:** de standaard `docker-compose.yml` gebruikt `network_mode: host`, wat op Linux/NAS/Pi de
betrouwbare opzet is — het bridge-netwerk van Docker stuurt daar een gepubliceerde poort vaak niet door naar
de rest van je LAN, met het klassieke "werkt op `localhost`, geweigerd vanaf mijn telefoon" als
gevolg. Op Docker Desktop (Mac/Windows) is host-modus alleen localhost, dus daar gebruik je
`docker-compose.desktop.yml`, dat poort 8787 netjes publiceert (en 8788, UDP + TCP, voor het
WiFi-camerabeeld op andere pc's in je netwerk).

Tip om niet elke keer `-f` te hoeven typen:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Docker installeren

- **Linux:** Docker Engine + de Compose-plug-in — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2-backend) — https://docs.docker.com/desktop/install/windows-install/

> **Linux-rechten:** als je gebruiker geen root is en niet in de groep `docker` zit, zet dan voor elk
> `docker`-commando `sudo`. Om dat te vermijden: `sudo usermod -aG docker $USER`, en log daarna uit
> en weer in.

## 2. Downloaden en uitpakken

Download van de **[nieuwste release](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
het bestand **`lymow-docker-vX.Y.Z.tar.gz`**, pak het uit en ga met `cd` naar de map.

## 3. Starten

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

De eerste keer wordt de image gebouwd, wat een paar minuten duurt (langer op een Pi). Daarna
start hij meteen.

## 4. Openen

**http://localhost:8787** op de host, of **http://\<host-IP\>:8787** vanaf een telefoon of een andere
computer op hetzelfde netwerk. Volg daarna **[Eerste keer starten en inloggen](First-Run-and-Sign-In-nl)**.

**Inloggen met Google** werkt hier zonder extra instellingen: de container bevat Chromium, dus de
inlogbrowser opent gewoon binnen het dashboard en rondt het zelf af — geen kopiëren/plakken.

## Je gegevens

Alles wat belangrijk voor je is — login, kaartback-ups, instellingen, geschiedenis — staat in de map **`./data`**
naast `docker-compose.yml` (in de container gekoppeld op `/app/data`). Die overleeft
`docker compose down`, `up` en het opnieuw bouwen van de image.

## Dagelijkse commando's

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Voeg op Mac/Windows aan elk commando `-f docker-compose.desktop.yml` toe.)

## Container draait, maar de pagina laadt niet

Loop deze op volgorde af. `0B / 0B` onder NET I/O in `docker stats` is normaal en betekent
**niet** dat hij plat ligt.

1. **Kan de host hem bereiken?**
   ```bash
   curl -v http://localhost:8787
   ```
   Werkt lokaal maar niet vanaf andere apparaten → firewall of verkeerd IP (stap 3–4).
   Werkt lokaal ook niet → stap 2.
2. **Is hij netjes gestart, en aan welk adres heeft hij zich gebonden?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Firewall** —
   - Linux: `sudo ufw status verbose`; als 8787 niet is toegestaan,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (8788, UDP + TCP, brengt het WiFi-camerabeeld naar browsers op andere pc's in je netwerk)
   - Windows: sta inkomend TCP 8787 en UDP + TCP 8788 toe (accepteer de Docker-meldingen, of in een PowerShell als beheerder:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: keur de melding goed, of Systeeminstellingen → Netwerk → Firewall.
4. **Het juiste IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows), of Systeeminstellingen →
   Wi-Fi → Details (macOS). Ga daarna naar `http://<that-IP>:8787`.
5. **Poort al in gebruik?** Bewerk op Docker Desktop `docker-compose.desktop.yml` en wijzig het
   linkergetal, bijv. `- "8888:8787"`, en gebruik dan `http://localhost:8888`.

## Automatische updates

De Toolkit toont een ⚠️ wanneer er een nieuwe versie is, maar een container kan zichzelf niet vervangen — daar
zou de Docker-socket voor nodig zijn, en die is root op de host. Werk hem bij met:

```bash
docker compose pull
docker compose up -d
```

Wil je dat dit automatisch gebeurt, draai dan [Watchtower](https://containrrr.dev/watchtower/) ernaast:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Je map `./data` — login, instellingen, kaartback-ups — blijft bij dit alles onaangeroerd.

## Verwijderen / schone lei

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Je `./data` blijft daarbij onaangeroerd.

Om ook je opgeslagen login, kaarten en instellingen te verwijderen — **onomkeerbaar**, en `docker compose
down` doet dit met opzet *niet*:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
En om ook de gecachte build-lagen op te ruimen: `docker builder prune`.

## NAS-appwinkels: Unraid, UGREEN, Synology, QNAP

Sinds **v1.45.0** wordt de image ook op Docker Hub gepubliceerd, dus hij verschijnt als je **zoekt**
in plaats van dat je een registry-pad moet plakken.

- **Unraid** — tabblad **Apps**, zoek op **lymow** en klik op Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — zoek in de Docker-app op **lymow** in de registry, of haal
  `appguy77/lymow-toolkit` op naam op.
- **Docker Desktop / opdrachtregel**:

```bash
docker pull appguy77/lymow-toolkit
```

Zet desgewenst een versie vast: `appguy77/lymow-toolkit:1.45.1`.

**Zet de netwerkmodus op `host`** op al deze systemen, net als in het standaard compose-bestand — NAS-bridges
sturen een gepubliceerde poort heel vaak niet door naar de rest van je LAN, en de Toolkit lijkt dan
"gestart maar onbereikbaar". Zie de opmerking bovenaan deze pagina.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` werkt nog steeds en is wat het compose-bestand en de Home Assistant-add-on
gebruiken — beide registries bevatten exact dezelfde image, met dezelfde digests. Docker Hub is er puur
omdat NAS-interfaces alleen daarin kunnen zoeken.

## Geavanceerd: één image voor alle CPU's

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
De meeste mensen hebben dit niet nodig — een gewone `docker compose up -d` bouwt al voor jouw CPU.
