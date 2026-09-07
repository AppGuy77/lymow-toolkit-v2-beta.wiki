🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Asennus Dockerilla

Ajaa Toolkitin kontissa Linuxissa, NAS-laitteessa (Synology/QNAP), Raspberry Pi:ssä, macOS:ssä tai
Windowsissa. Levykuva rakentuu **natiivisti suorittimellesi** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) ja Apple Silicon.

Käytätkö Home Assistant OS:ää? Käytä sen sijaan **[Home Assistant -lisäosaa](Install-Home-Assistant-fi)**.

## Se yksi asia, jonka pitää mennä oikein: mikä compose-tiedosto

Compose-tiedostoja on **kaksi**, ja väärän valitseminen on ylivoimaisesti yleisin Docker-
ongelma.

| Järjestelmäsi | Komento |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Miksi:** oletusarvoinen `docker-compose.yml` käyttää asetusta `network_mode: host`, joka on luotettava
kokoonpano Linuxissa/NAS:ssa/Pi:ssä — Dockerin siltaverkko ei siellä usein välitä julkaistua porttia
muulle lähiverkolle, mistä seuraa klassinen ”toimii `localhost`-osoitteessa, puhelimesta yhteys evätään”
-oire. Docker Desktopissa (Mac/Windows) host-tila toimii vain localhostissa, joten niissä käytetään
tiedostoa `docker-compose.desktop.yml`, joka julkaisee portin 8787 kunnolla (ja portin 8788, UDP + TCP, WiFi-
kameran kuvaa varten verkkosi muissa tietokoneissa).

Vinkki, jolla vältät `-f`-valitsimen kirjoittamisen joka kerta:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Asenna Docker

- **Linux:** Docker Engine + Compose-liitännäinen — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2 -taustajärjestelmä) — https://docs.docker.com/desktop/install/windows-install/

> **Linux-oikeudet:** jos käyttäjäsi ei ole root eikä kuulu `docker`-ryhmään, lisää jokaisen
> `docker`-komennon eteen `sudo`. Sen välttämiseksi: `sudo usermod -aG docker $USER`, kirjaudu sitten ulos
> ja takaisin sisään.

## 2. Lataa ja pura

Lataa **[uusimmasta julkaisusta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
tiedosto **`lymow-docker-vX.Y.Z.tar.gz`**, pura se ja siirry `cd`-komennolla kansioon.

## 3. Käynnistä se

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Ensimmäinen ajo rakentaa levykuvan, mikä kestää muutaman minuutin (Pi:llä pidempään). Sen jälkeen se
käynnistyy välittömästi.

## 4. Avaa se

**http://localhost:8787** isäntäkoneella tai **http://\<isäntäkoneen-IP\>:8787** puhelimesta tai toisesta
tietokoneesta samassa verkossa. Jatka sitten kohtaan **[Ensimmäinen käyttökerta ja kirjautuminen](First-Run-and-Sign-In-fi)**.

**Kirjautuminen Googlella** toimii täällä ilman lisäasetuksia: kontti sisältää Chromiumin, joten
kirjautumisselain avautuu suoraan ohjauspaneelin sisällä ja valmistuu itsestään — ei kopiointia/liittämistä.

## Tietosi

Kaikki, mistä välität — kirjautuminen, kartan varmuuskopiot, asetukset, historia — on **`./data`**-
kansiossa `docker-compose.yml`-tiedoston vieressä (liitetty konttiin polkuun `/app/data`). Se säilyy
`docker compose down`- ja `up`-komentojen sekä levykuvan uudelleenrakennusten yli.

## Arjen komennot

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Lisää `-f docker-compose.desktop.yml` jokaiseen Macilla/Windowsissa.)

## Kontti on käynnissä, mutta sivu ei lataudu

Käy nämä läpi järjestyksessä. `0B / 0B` NET I/O -sarakkeessa `docker stats` -komennossa on normaalia eikä
**tarkoita**, että se olisi alhaalla.

1. **Tavoittaako isäntäkone sen?**
   ```bash
   curl -v http://localhost:8787
   ```
   Toimii paikallisesti mutta ei muista laitteista → palomuuri tai väärä IP (vaiheet 3–4).
   Epäonnistuu myös paikallisesti → vaihe 2.
2. **Käynnistyikö se puhtaasti, ja mihin se sitoutui?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Palomuuri** —
   - Linux: `sudo ufw status verbose`; jos porttia 8787 ei ole sallittu,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (8788, UDP + TCP, välittää WiFi-kameran kuvan verkkosi muiden tietokoneiden selaimille)
   - Windows: salli saapuva TCP 8787 ja UDP + TCP 8788 (hyväksy Dockerin kehotteet, tai järjestelmänvalvojana avatussa PowerShellissä:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: hyväksy kehote, tai Järjestelmäasetukset → Verkko → Palomuuri.
4. **Oikea IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) tai Järjestelmäasetukset →
   Wi-Fi → Lisätiedot (macOS). Avaa sitten selaimessa `http://<se-IP>:8787`.
5. **Portti jo käytössä?** Docker Desktopissa muokkaa tiedostoa `docker-compose.desktop.yml` ja vaihda
   vasemmanpuoleinen numero, esim. `- "8888:8787"`, ja käytä sitten osoitetta `http://localhost:8888`.

## Automaattiset päivitykset

Toolkit näyttää ⚠️-merkin, kun uusi versio on julkaistu, mutta kontti ei voi korvata itseään — se
vaatisi Docker-socketin, joka on root-tasoinen isäntäkoneella. Päivitä se komennolla:

```bash
docker compose pull
docker compose up -d
```

Jos haluat sen tapahtuvan puolestasi, aja [Watchtower](https://containrrr.dev/watchtower/) sen rinnalla:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

`./data`-kansioosi — kirjautuminen, asetukset, kartan varmuuskopiot — mikään näistä ei koske.

## Asennuksen poisto / puhdas pöytä

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
`./data`-kansioosi se ei koske.

Jos haluat poistaa myös tallennetun kirjautumisen, kartat ja asetukset — **peruuttamaton**, ja `docker compose
down` ei tarkoituksella tee sitä:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
Ja jos haluat tyhjentää myös välimuistiin tallennetut rakennuskerrokset: `docker builder prune`.

## NAS-sovelluskaupat: Unraid, UGREEN, Synology, QNAP

Versiosta **v1.45.0** alkaen levykuva julkaistaan myös Docker Hubissa, joten se löytyy **hakemalla**
sen sijaan, että pitäisi liittää rekisteripolku.

- **Unraid** — **Apps**-välilehti, hae **lymow** ja sitten Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — hae Docker-sovelluksessa rekisteristä **lymow** tai hae
  `appguy77/lymow-toolkit` nimellä.
- **Docker Desktop / komentorivi**:

```bash
docker pull appguy77/lymow-toolkit
```

Kiinnitä versio halutessasi: `appguy77/lymow-toolkit:1.45.1`.

**Aseta verkkotilaksi `host`** kaikissa näissä, samoin kuin oletus-compose-tiedostossa — NAS-
siltaverkot eivät hyvin usein välitä julkaistua porttia muulle lähiverkolle, ja Toolkit näyttää silloin
”käynnistyneeltä mutta tavoittamattomalta”. Katso huomautus tämän sivun alussa.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` toimii edelleen ja on se, jota compose-tiedosto ja Home Assistant
-lisäosa käyttävät — molemmat rekisterit sisältävät täsmälleen saman levykuvan, samat tiivisteet. Docker Hub on olemassa puhtaasti
siksi, että NAS-käyttöliittymät osaavat hakea vain sieltä.

## Edistynyt: yksi levykuva kaikille suorittimille

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Useimmat eivät tarvitse tätä — pelkkä `docker compose up -d` rakentaa jo suorittimellesi sopivan.
