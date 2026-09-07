🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Installera med Docker

Kör Toolkit i en container på Linux, en NAS (Synology/QNAP), en Raspberry Pi, macOS eller Windows. Avbilden byggs **nativt för din processor** — Intel/AMD (amd64), ARM / Raspberry Pi / NVIDIA Jetson (arm64, armv7) och Apple Silicon.

Kör du Home Assistant OS? Använd **[Home Assistant-tillägget](Install-Home-Assistant-sv)** i stället.

## Det enda du måste få rätt: vilken compose-fil

Det finns **två** compose-filer, och att välja fel är det överlägset vanligaste Docker-problemet.

| Ditt system | Kommando |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Varför:** standardfilen `docker-compose.yml` använder `network_mode: host`, vilket är den pålitliga
uppsättningen på Linux/NAS/Pi — Dockers bryggnätverk där vidarebefordrar ofta inte en publicerad port till
resten av ditt lokala nätverk, vilket ger det klassiska symptomet ”fungerar på `localhost`, avvisas från min
telefon”. På Docker Desktop (Mac/Windows) är host-läget enbart localhost, så där används
`docker-compose.desktop.yml`, som publicerar port 8787 korrekt (och 8788, UDP + TCP, för WiFi-kamerabilden
på andra datorer i ditt nätverk).

Tips för att slippa skriva `-f` varje gång:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Installera Docker

- **Linux:** Docker Engine + Compose-insticksmodulen — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2-backend) — https://docs.docker.com/desktop/install/windows-install/

> **Linux-behörigheter:** om din användare inte är root och inte är med i gruppen `docker`, sätt `sudo` framför varje
> `docker`-kommando. För att slippa det: `sudo usermod -aG docker $USER`, logga sedan ut
> och in igen.

## 2. Ladda ner och packa upp

Från den **[senaste versionen](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)** laddar du ner **`lymow-docker-vX.Y.Z.tar.gz`**, packar upp den och går med `cd` in i mappen.

## 3. Starta det

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Första körningen bygger avbilden, vilket tar några minuter (längre på en Pi). Därefter startar det direkt.

## 4. Öppna det

**http://localhost:8787** på värden, eller **http://\<värdens-IP\>:8787** från en telefon eller en annan dator på samma nätverk. Följ sedan **[Första start och inloggning](First-Run-and-Sign-In-sv)**.

**Logga in med Google** fungerar här utan extra inställningar: containern har Chromium inbyggt, så inloggningswebbläsaren öppnas direkt inne i instrumentpanelen och slutförs av sig själv — inget kopierande/klistrande.

## Dina data

Allt du bryr dig om — inloggning, kartsäkerhetskopior, inställningar, historik — finns i mappen **`./data`** bredvid `docker-compose.yml` (monterad i containern på `/app/data`). Den överlever `docker compose down`, `up` och ombyggnader av avbilden.

## Vardagskommandon

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Lägg till `-f docker-compose.desktop.yml` på vart och ett på Mac/Windows.)

## Containern är igång men sidan laddas inte

Gå igenom de här i ordning. `0B / 0B` under NET I/O i `docker stats` är normalt och betyder **inte** att den är nere.

1. **Kan värden nå den?**
   ```bash
   curl -v http://localhost:8787
   ```
   Fungerar lokalt men inte från andra enheter → brandvägg eller fel IP (steg 3–4).
   Misslyckas även lokalt → steg 2.
2. **Startade den rent, och vad band den till?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Brandvägg** —
   - Linux: `sudo ufw status verbose`; om 8787 inte är tillåten,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (8788, UDP + TCP, bär WiFi-kamerabilden till webbläsare på andra datorer i ditt nätverk)
   - Windows: tillåt inkommande TCP 8787 och UDP + TCP 8788 (acceptera Dockers frågor, eller i en PowerShell med förhöjda rättigheter:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: godkänn frågan, eller Systeminställningar → Nätverk → Brandvägg.
4. **Rätt IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows), eller Systeminställningar → Wi-Fi → Detaljer (macOS). Gå sedan till `http://<den-IP:n>:8787`.
5. **Porten redan upptagen?** På Docker Desktop redigerar du `docker-compose.desktop.yml` och ändrar det vänstra numret, t.ex. `- "8888:8787"`, och använder sedan `http://localhost:8888`.

## Automatiska uppdateringar

Toolkit visar en ⚠️ när en ny version finns ute, men en container kan inte byta ut sig själv — det skulle kräva Docker-socketen, vilket är root på värden. Uppdatera den med:

```bash
docker compose pull
docker compose up -d
```

För att få det gjort åt dig kör du [Watchtower](https://containrrr.dev/watchtower/) vid sidan av:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Din `./data`-mapp — inloggning, inställningar, kartsäkerhetskopior — rörs inte av något av detta.

## Avinstallera / börja om från noll

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Din `./data` rörs inte av det.

För att även ta bort din sparade inloggning, dina kartor och inställningar — **oåterkalleligt**, och något som `docker compose down` medvetet *inte* gör:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Och för att även rensa cachade byggskikt: `docker builder prune`.

## NAS-appbutiker: Unraid, UGREEN, Synology, QNAP

Sedan **v1.45.0** publiceras avbilden även på Docker Hub, så den dyker upp när du **söker** i stället för att du måste klistra in en registersökväg.

- **Unraid** — fliken **Apps**, sök på **lymow**, sedan Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — i Docker-appen söker du på **lymow** i registret, eller hämtar `appguy77/lymow-toolkit` med namn.
- **Docker Desktop / kommandorad**:

```bash
docker pull appguy77/lymow-toolkit
```

Lås en version om du föredrar det: `appguy77/lymow-toolkit:1.45.1`.

**Sätt nätverksläget till `host`** på alla dessa, precis som i standard-compose-filen — NAS-bryggor vidarebefordrar mycket ofta inte en publicerad port till resten av ditt lokala nätverk, och Toolkit ser då ut som ”startad men onåbar”. Se noteringen högst upp på den här sidan.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` fungerar fortfarande och är det som compose-filen och Home Assistant-tillägget använder — de två registren innehåller exakt samma avbild, samma digests. Docker Hub finns enbart för att NAS-gränssnitt bara kan söka där.

## Avancerat: en avbild för alla processorer

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
De flesta behöver inte det här — ett vanligt `docker compose up -d` bygger redan för din processor.
