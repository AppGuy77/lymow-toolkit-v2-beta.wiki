🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Paigaldamine Dockeriga

Käitab Toolkiti konteineris Linuxis, NAS-is (Synology/QNAP), Raspberry Pi-s, macOS-is või
Windowsis. Tõmmis ehitatakse **natiivselt sinu protsessorile** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) ja Apple Silicon.

Kasutad Home Assistant OS-i? Kasuta hoopis **[Home Assistanti lisandmoodulit](Install-Home-Assistant-et)**.

## Ainus asi, mis peab õige olema: milline compose-fail

Compose-faile on **kaks** ja vale valimine on kõige levinum Dockeri
probleem.

| Sinu süsteem | Käsk |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Miks:** vaikimisi `docker-compose.yml` kasutab `network_mode: host`, mis on Linuxis/NAS-is/Pi-s
töökindel seadistus — Dockeri sildvõrk ei edasta seal avaldatud porti sageli ülejäänud
kohtvõrku, mis annab klassikalise sümptomi "töötab aadressil `localhost`, telefonist keeldutakse".
Docker Desktopis (Mac/Windows) on host-režiim ainult localhosti jaoks, seega kasutavad need
faili `docker-compose.desktop.yml`, mis avaldab pordi 8787 korrektselt (ja 8788, UDP + TCP, WiFi-kaamera
pildi jaoks sinu võrgu teistes arvutites).

Nipp, et ei peaks iga kord `-f` tippima:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Paigalda Docker

- **Linux:** Docker Engine + Compose'i plugin — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2 taustsüsteem) — https://docs.docker.com/desktop/install/windows-install/

> **Linuxi õigused:** kui sinu kasutaja pole root ega kuulu gruppi `docker`, lisa iga
> `docker` käsu ette `sudo`. Et seda vältida: `sudo usermod -aG docker $USER`, seejärel logi välja
> ja uuesti sisse.

## 2. Laadi alla ja paki lahti

Laadi **[uusimast väljalaskest](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
alla **`lymow-docker-vX.Y.Z.tar.gz`**, paki see lahti ja mine käsuga `cd` sellesse kausta.

## 3. Käivita

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Esimene käivitus ehitab tõmmise, mis võtab mõne minuti (Pi-l kauem). Pärast seda
käivitub see kohe.

## 4. Ava see

**http://localhost:8787** hostmasinas või **http://\<hosti-IP\>:8787** telefonist või teisest
arvutist samas võrgus. Seejärel järgi juhendit **[Esmakäivitus ja sisselogimine](First-Run-and-Sign-In-et)**.

**Google'iga sisselogimine** töötab siin ilma lisaseadistuseta: konteiner sisaldab Chromiumit, nii et
sisselogimisbrauser avaneb otse töölaua sees ja lõpeb iseenesest — ei mingit kopeerimist/kleepimist.

## Sinu andmed

Kõik, mis sulle oluline on — sisselogimine, kaardi varukoopiad, seaded, ajalugu — asub kaustas **`./data`**
faili `docker-compose.yml` kõrval (konteinerisse haagitud asukohta `/app/data`). See jääb alles pärast
`docker compose down`, `up` ja tõmmise uuesti ehitamist.

## Igapäevased käsud

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Macis/Windowsis lisa igale käsule `-f docker-compose.desktop.yml`.)

## Konteiner töötab, aga leht ei avane

Käi need järjest läbi. `0B / 0B` NET I/O all käsus `docker stats` on normaalne ega
tähenda, et see **ei** tööta.

1. **Kas hostmasin ise pääseb ligi?**
   ```bash
   curl -v http://localhost:8787
   ```
   Töötab kohapeal, aga mitte teistest seadmetest → tulemüür või vale IP (sammud 3–4).
   Ei tööta ka kohapeal → samm 2.
2. **Kas see käivitus puhtalt ja millise aadressiga see seoti?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Tulemüür** —
   - Linux: `sudo ufw status verbose`; kui 8787 pole lubatud,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (8788, UDP + TCP, kannab WiFi-kaamera pilti sinu võrgu teistes arvutites olevatele brauseritele)
   - Windows: luba sissetulev TCP 8787 ja UDP + TCP 8788 (nõustu Dockeri küsimustega või administraatoriõigustes PowerShellis:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: nõustu küsimusega või System Settings → Network → Firewall.
4. **Õige IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) või System Settings →
   Wi-Fi → Details (macOS). Seejärel ava brauseris `http://<that-IP>:8787`.
5. **Port juba kasutusel?** Docker Desktopis muuda failis `docker-compose.desktop.yml` vasakpoolset
   numbrit, nt `- "8888:8787"`, ja kasuta seejärel aadressi `http://localhost:8888`.

## Automaatsed uuendused

Toolkit näitab ⚠️, kui uus versioon on väljas, aga konteiner ei saa ennast ise välja vahetada — selleks
oleks vaja Dockeri soklit, mis on hostmasinas root. Uuenda seda käskudega:

```bash
docker compose pull
docker compose up -d
```

Et see sinu eest ära tehtaks, käita selle kõrval [Watchtowerit](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Sinu kausta `./data` — sisselogimine, seaded, kaardi varukoopiad — see kõik ei puuduta.

## Eemaldamine / puhas algus

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Sinu `./data` jääb sellest puutumata.

Et kustutada ka salvestatud sisselogimine, kaardid ja seaded — **pöördumatu**, ja `docker compose
down` seda tahtlikult *ei* tee:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Ja et puhastada ka vahemällu salvestatud ehituskihid: `docker builder prune`.

## NAS-ide rakendusepoed: Unraid, UGREEN, Synology, QNAP

Alates versioonist **v1.45.0** avaldatakse tõmmis ka Docker Hubis, nii et see tuleb **otsinguga** välja
ja registri teed ei pea kleepima.

- **Unraid** — vahekaart **Apps**, otsi **lymow**, seejärel Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — otsi Dockeri rakenduses registrist **lymow** või tõmba
  `appguy77/lymow-toolkit` nime järgi.
- **Docker Desktop / käsurida**:

```bash
docker pull appguy77/lymow-toolkit
```

Soovi korral fikseeri versioon: `appguy77/lymow-toolkit:1.45.1`.

**Määra võrgurežiimiks `host`** kõigis neis, samamoodi nagu vaikimisi compose-failis — NAS-ide
sildvõrgud ei edasta avaldatud porti väga sageli ülejäänud kohtvõrku ja Toolkit paistab siis
"käivitatud, aga kättesaamatu". Vaata märkust selle lehe ülaosas.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` töötab endiselt ja seda kasutavad compose-fail ja Home Assistanti
lisandmoodul — mõlemad registrid kannavad identset tõmmist, samade digestidega. Docker Hub on olemas üksnes
seetõttu, et NAS-ide liidesed oskavad otsida ainult sealt.

## Täpsem: üks tõmmis kõigile protsessoritele

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Enamik inimesi ei vaja seda — tavaline `docker compose up -d` ehitab juba sinu protsessorile.
