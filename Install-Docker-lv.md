🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Instalēšana ar Docker

Darbina Toolkit konteinerā uz Linux, NAS (Synology/QNAP), Raspberry Pi, macOS vai
Windows. Attēls tiek būvēts **natīvi jūsu procesoram** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) un Apple Silicon.

Lietojat Home Assistant OS? Tā vietā izmantojiet **[Home Assistant papildinājumu](Install-Home-Assistant-lv)**.

## Vienīgais, kas jāizdara pareizi: kurš compose fails

Ir **divi** compose faili, un nepareizā izvēle ir vienīgā biežākā Docker
problēma.

| Jūsu sistēma | Komanda |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Kāpēc:** noklusējuma `docker-compose.yml` izmanto `network_mode: host`, kas ir uzticamā
konfigurācija uz Linux/NAS/Pi — Docker tilta tīkls tur bieži nepārsūta publicēto portu uz
pārējo lokālo tīklu, radot klasisko simptomu „strādā uz `localhost`, no tālruņa noraidīts”.
Uz Docker Desktop (Mac/Windows) host režīms ir tikai localhost, tāpēc tur lieto
`docker-compose.desktop.yml`, kas portu 8787 publicē pareizi (un 8788, UDP + TCP, WiFi
kameras attēlam citos jūsu tīkla datoros).

Padoms, lai katru reizi nebūtu jāraksta `-f`:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Instalējiet Docker

- **Linux:** Docker Engine + Compose spraudnis — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2 aizmugursistēma) — https://docs.docker.com/desktop/install/windows-install/

> **Linux atļaujas:** ja jūsu lietotājs nav root un nav grupā `docker`, katrai
> `docker` komandai priekšā lieciet `sudo`. Lai no tā izvairītos: `sudo usermod -aG docker $USER`, pēc tam izrakstieties
> un pierakstieties atkal.

## 2. Lejupielādējiet un izpakojiet

No **[jaunākā laidiena](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
lejupielādējiet **`lymow-docker-vX.Y.Z.tar.gz`**, izpakojiet to un ar `cd` pārejiet uz mapi.

## 3. Palaidiet

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Pirmajā palaišanā tiek būvēts attēls, kas aizņem dažas minūtes (uz Pi ilgāk). Pēc tam tas
startē uzreiz.

## 4. Atveriet

**http://localhost:8787** uz resursdatora vai **http://\<resursdatora-IP\>:8787** no tālruņa vai cita
datora tajā pašā tīklā. Pēc tam sekojiet **[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**.

**Pierakstīšanās ar Google** šeit strādā bez papildu iestatīšanas: konteinerā ir iekļauts Chromium, tāpēc
pierakstīšanās pārlūkprogramma atveras tieši informācijas panelī un pabeidzas pati — nekas nav jākopē/jāielīmē.

## Jūsu dati

Viss, kas jums svarīgs — pieteikšanās dati, kartes rezerves kopijas, iestatījumi, vēsture — atrodas mapē **`./data`**
blakus `docker-compose.yml` (konteinerā piemontēta kā `/app/data`). Tā pārdzīvo
`docker compose down`, `up` un attēla pārbūves.

## Ikdienas komandas

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Uz Mac/Windows katrai pievienojiet `-f docker-compose.desktop.yml`.)

## Konteiners darbojas, bet lapa neielādējas

Izejiet cauri šiem soļiem pēc kārtas. `0B / 0B` zem NET I/O komandā `docker stats` ir normāli un
**nenozīmē**, ka tas nedarbojas.

1. **Vai resursdators to sasniedz?**
   ```bash
   curl -v http://localhost:8787
   ```
   Strādā lokāli, bet ne no citām ierīcēm → ugunsmūris vai nepareiza IP (3.–4. solis).
   Neizdodas arī lokāli → 2. solis.
2. **Vai tas startēja tīri, un pie kā tas piesaistījās?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Ugunsmūris** —
   - Linux: `sudo ufw status verbose`; ja 8787 nav atļauts,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (8788, UDP + TCP, pārnes WiFi kameras attēlu uz pārlūkiem citos jūsu tīkla datoros)
   - Windows: atļaujiet ienākošo TCP 8787 un UDP + TCP 8788 (apstipriniet Docker uzvednes vai paaugstinātā PowerShell:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: apstipriniet uzvedni vai System Settings → Network → Firewall.
4. **Pareizā IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) vai System Settings →
   Wi-Fi → Details (macOS). Pēc tam atveriet `http://<tā-IP>:8787`.
5. **Ports jau aizņemts?** Uz Docker Desktop rediģējiet `docker-compose.desktop.yml` un nomainiet
   kreiso skaitli, piemēram, `- "8888:8787"`, pēc tam lietojiet `http://localhost:8888`.

## Automātiskie atjauninājumi

Toolkit rāda ⚠️, kad iznākusi jauna versija, bet konteiners nevar pats sevi aizstāt — tam
būtu vajadzīga Docker ligzda, kas uz resursdatora ir root. Atjauniniet to ar:

```bash
docker compose pull
docker compose up -d
```

Lai tas notiktu automātiski, blakus tam darbiniet [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Jūsu mapi `./data` — pieteikšanās datus, iestatījumus, kartes rezerves kopijas — nekas no tā neaiztiek.

## Atinstalēšana / tīra sākšana

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Jūsu `./data` tas neaiztiek.

Lai dzēstu arī saglabātos pieteikšanās datus, kartes un iestatījumus — **neatgriezeniski**, un `docker compose
down` to apzināti *nedara*:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Un lai notīrītu arī kešotos būvējuma slāņus: `docker builder prune`.

## NAS lietotņu veikali: Unraid, UGREEN, Synology, QNAP

Kopš **v1.45.0** attēls tiek publicēts arī Docker Hub, tāpēc tas parādās, kad **meklējat**,
nevis jāielīmē reģistra ceļš.

- **Unraid** — cilne **Apps**, meklējiet **lymow**, pēc tam Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — Docker lietotnē meklējiet **lymow** reģistrā vai izvelciet
  `appguy77/lymow-toolkit` pēc nosaukuma.
- **Docker Desktop / komandrinda**:

```bash
docker pull appguy77/lymow-toolkit
```

Ja vēlaties, piesaistiet konkrētu versiju: `appguy77/lymow-toolkit:1.45.1`.

**Iestatiet tīkla režīmu `host`** uz jebkuras no šīm, tāpat kā noklusējuma compose failā — NAS
tilti ļoti bieži nepārsūta publicēto portu uz pārējo lokālo tīklu, un Toolkit tad
izskatās „startējis, bet nesasniedzams”. Skatiet piezīmi šīs lapas augšā.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` joprojām strādā, un to lieto compose fails un Home Assistant
papildinājums — abi reģistri satur identisku attēlu ar tiem pašiem īssavilkumiem. Docker Hub pastāv tikai
tāpēc, ka NAS saskarnes var meklēt tikai tajā.

## Padziļināti: viens attēls visiem procesoriem

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Lielākajai daļai tas nav vajadzīgs — parasts `docker compose up -d` jau būvē jūsu procesoram.
