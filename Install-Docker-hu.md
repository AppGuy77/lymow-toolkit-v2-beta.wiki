🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · **🇭🇺 Magyar** · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Telepítés Dockerrel

A Toolkitet konténerben futtatja Linuxon, NAS-on (Synology/QNAP), Raspberry Pi-n, macOS-en vagy Windowson.
A kép **natívan a processzorhoz** épül – Intel/AMD (amd64), ARM / Raspberry Pi / NVIDIA Jetson (arm64, armv7)
és Apple Silicon.

Home Assistant OS-t használ? Használja inkább a **[Home Assistant-bővítményt](Install-Home-Assistant-hu)**.

## Az egyetlen dolog, amit el kell találni: melyik compose-fájl

**Két** compose-fájl van, és a rossz kiválasztása messze a leggyakoribb Docker-probléma.

| Rendszer | Parancs |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Miért:** az alapértelmezett `docker-compose.yml` a `network_mode: host` beállítást használja, ami Linuxon,
NAS-on és Pi-n a megbízható felállás – ott a Docker bridge-hálózata gyakran nem továbbítja a közzétett portot a
helyi hálózat többi része felé, ami a klasszikus „a `localhost` címen működik, telefonról elutasítja” tünetet
adja. Docker Desktopon (Mac/Windows) a host mód csak localhostra korlátozódik, ezért azok a
`docker-compose.desktop.yml` fájlt használják, amely rendesen közzéteszi a 8787-es portot (és a 8788-ast, UDP +
TCP, a WiFi-kamera képéhez a hálózat többi PC-jén).

Tipp, hogy ne kelljen minden alkalommal beírni a `-f` kapcsolót:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. A Docker telepítése

- **Linux:** Docker Engine + a Compose bővítmény – https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop – https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2 háttérrel) – https://docs.docker.com/desktop/install/windows-install/

> **Linux-jogosultságok:** ha a felhasználó nem root, és nem tagja a `docker` csoportnak, minden
> `docker` parancs elé tegyen `sudo`-t. Ennek elkerüléséhez: `sudo usermod -aG docker $USER`, majd jelentkezzen ki
> és vissza.

## 2. Letöltés és kicsomagolás

A **[legújabb kiadásból](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
töltse le a **`lymow-docker-vX.Y.Z.tar.gz`** fájlt, csomagolja ki, és lépjen be a mappába a `cd` paranccsal.

## 3. Indítás

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Az első futtatás megépíti a képet, ami néhány percet vesz igénybe (Pi-n tovább). Utána azonnal indul.

## 4. Megnyitás

**http://localhost:8787** a gazdagépen, vagy **http://\<gazdagép-IP\>:8787** telefonról vagy másik
számítógépről ugyanazon a hálózaton. Ezután kövesse az **[Első indítás és bejelentkezés](First-Run-and-Sign-In-hu)** oldalt.

A **Bejelentkezés Google-fiókkal** itt minden további beállítás nélkül működik: a konténer tartalmazza a
Chromiumot, így a bejelentkezési böngésző közvetlenül az irányítópulton belül nyílik meg, és magától
befejeződik – nincs másolás/beillesztés.

## Az adatok

Minden fontos – bejelentkezés, térképmentések, beállítások, előzmények – a `docker-compose.yml` melletti
**`./data`** mappában él (a konténerbe az `/app/data` útvonalon csatolva). Túléli a `docker compose down`,
`up` parancsokat és a kép újraépítését is.

## Mindennapi parancsok

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Macen/Windowson mindegyikhez adja hozzá a `-f docker-compose.desktop.yml` kapcsolót.)

## A konténer fut, de az oldal nem töltődik be

Ezeket sorban vegye végig. A `docker stats` NET I/O oszlopában a `0B / 0B` normális, és **nem** azt
jelenti, hogy nem fut.

1. **Eléri a gazdagép?**
   ```bash
   curl -v http://localhost:8787
   ```
   Helyben működik, más eszközökről nem → tűzfal vagy rossz IP (3–4. lépés).
   Helyben sem működik → 2. lépés.
2. **Tisztán indult, és mire kötötte magát?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Tűzfal** –
   - Linux: `sudo ufw status verbose`; ha a 8787 nincs engedélyezve,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (a 8788-as port, UDP + TCP, a WiFi-kamera képét viszi a hálózat többi PC-jén futó böngészőkhöz)
   - Windows: engedélyezze a bejövő TCP 8787-et és az UDP + TCP 8788-at (fogadja el a Docker kérdéseit, vagy rendszergazdai PowerShellben:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: hagyja jóvá a kérdést, vagy Rendszerbeállítások → Hálózat → Tűzfal.
4. **Jó az IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows), vagy Rendszerbeállítások →
   Wi-Fi → Részletek (macOS). Ezután nyissa meg a `http://<that-IP>:8787` címet.
5. **Foglalt a port?** Docker Desktopon szerkessze a `docker-compose.desktop.yml` fájlt, és módosítsa a bal
   oldali számot, pl. `- "8888:8787"`, majd használja a `http://localhost:8888` címet.

## Automatikus frissítések

A Toolkit ⚠️ jelzést mutat, ha új verzió jelent meg, de egy konténer nem cserélheti le önmagát – ehhez a Docker
socket kellene, ami a gazdagépen root. Így frissítse:

```bash
docker compose pull
docker compose up -d
```

Hogy ez magától történjen, futtassa mellette a [Watchtowert](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

A `./data` mappát – bejelentkezés, beállítások, térképmentések – mindez nem érinti.

## Eltávolítás / tiszta lap

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
A `./data` mappát ez nem érinti.

A mentett bejelentkezés, térképek és beállítások törléséhez is – **visszafordíthatatlan**, és a `docker compose
down` szándékosan *nem* teszi meg:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
A gyorsítótárazott build-rétegek törléséhez is: `docker builder prune`.

## NAS-alkalmazásboltok: Unraid, UGREEN, Synology, QNAP

A **v1.45.0** óta a kép a Docker Hubon is megjelenik, így **kereséssel** is megtalálható, nem kell
registry-útvonalat beilleszteni.

- **Unraid** – **Apps** lap, keressen rá a **lymow** szóra, majd Install. (Community Applications.)
- **UGREEN / Synology / QNAP** – a Docker-alkalmazásban keressen a **lymow** szóra a registryben, vagy húzza le
  név szerint az `appguy77/lymow-toolkit` képet.
- **Docker Desktop / parancssor**:

```bash
docker pull appguy77/lymow-toolkit
```

Ha úgy kényelmesebb, rögzítsen egy verziót: `appguy77/lymow-toolkit:1.45.1`.

**Állítsa a hálózati módot `host`-ra** mindegyiknél, ugyanúgy, mint az alapértelmezett compose-fájl – a
NAS-ok bridge-hálózata nagyon gyakran nem továbbítja a közzétett portot a helyi hálózat többi része felé, és
a Toolkit ilyenkor „elindult, de elérhetetlen” állapotúnak tűnik. Lásd az oldal tetején lévő megjegyzést.

A `ghcr.io/appguy77/lymow-toolkit-v2-beta` továbbra is működik, és ezt használja a compose-fájl és a Home Assistant-
bővítmény is – a két registry ugyanazt a képet hordozza, azonos digestekkel. A Docker Hub kizárólag azért
létezik, mert a NAS-felületek csak abban tudnak keresni.

## Haladó: egy kép minden processzorhoz

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
A legtöbb felhasználónak erre nincs szüksége – egy sima `docker compose up -d` már a saját processzorhoz épít.
