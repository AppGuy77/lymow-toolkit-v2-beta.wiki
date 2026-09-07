🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Inštalácia cez Docker

Spúšťa Toolkit v kontajneri na Linuxe, NAS (Synology/QNAP), Raspberry Pi, macOS alebo
Windows. Obraz sa zostaví **natívne pre váš procesor** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) a Apple Silicon.

Používate Home Assistant OS? Použite radšej **[doplnok pre Home Assistant](Install-Home-Assistant-sk)**.

## Jediná vec, ktorú treba spraviť správne: ktorý súbor compose

Existujú **dva** súbory compose a výber nesprávneho je zďaleka najčastejší problém
s Dockerom.

| Váš systém | Príkaz |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Prečo:** predvolený `docker-compose.yml` používa `network_mode: host`, čo je spoľahlivé
nastavenie na Linuxe/NAS/Pi — bridge sieť Dockera tam často nepreposiela publikovaný port do
zvyšku vašej LAN, čo dáva klasický príznak „na `localhost` to funguje, z telefónu je spojenie
odmietnuté“. Na Docker Desktop (Mac/Windows) režim host funguje iba pre localhost, preto sa tam používa
`docker-compose.desktop.yml`, ktorý port 8787 publikuje správne (a tiež 8788, UDP + TCP, pre obraz kamery
cez WiFi na iných počítačoch vo vašej sieti).

Tip, aby ste nemuseli zakaždým písať `-f`:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Nainštalujte Docker

- **Linux:** Docker Engine + doplnok Compose — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (backend WSL 2) — https://docs.docker.com/desktop/install/windows-install/

> **Oprávnenia na Linuxe:** ak váš používateľ nie je root a nie je v skupine `docker`, dajte pred každý
> príkaz `docker` predponu `sudo`. Aby ste sa tomu vyhli: `sudo usermod -aG docker $USER`, potom sa odhláste
> a znova prihláste.

## 2. Stiahnite a rozbaľte

Z **[najnovšieho vydania](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
stiahnite **`lymow-docker-vX.Y.Z.tar.gz`**, rozbaľte ho a príkazom `cd` prejdite do priečinka.

## 3. Spustite

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Prvé spustenie zostaví obraz, čo trvá niekoľko minút (na Pi dlhšie). Potom sa už
spúšťa okamžite.

## 4. Otvorte

**http://localhost:8787** na hostiteľovi alebo **http://\<IP-hostiteľa\>:8787** z telefónu či iného
počítača v tej istej sieti. Potom pokračujte podľa **[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**.

**Prihlásenie cez Google** tu funguje bez ďalšieho nastavovania: kontajner obsahuje Chromium, takže
prihlasovací prehliadač sa otvorí priamo v paneli a dokončí sa sám — žiadne kopírovanie a vkladanie.

## Vaše údaje

Všetko, na čom vám záleží — prihlásenie, zálohy máp, nastavenia, história — je v priečinku **`./data`**
vedľa `docker-compose.yml` (v kontajneri pripojený ako `/app/data`). Prežije
`docker compose down`, `up` aj opätovné zostavenie obrazu.

## Každodenné príkazy

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Na Macu/Windows pridajte ku každému `-f docker-compose.desktop.yml`.)

## Kontajner beží, ale stránka sa nenačíta

Prejdite tieto kroky v poradí. `0B / 0B` pod NET I/O v `docker stats` je normálne a
**neznamená** to, že kontajner nebeží.

1. **Dostane sa k nemu hostiteľ?**
   ```bash
   curl -v http://localhost:8787
   ```
   Funguje lokálne, ale nie z iných zariadení → firewall alebo nesprávna IP (kroky 3–4).
   Zlyháva aj lokálne → krok 2.
2. **Spustil sa čisto a na čo sa naviazal?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Firewall** —
   - Linux: `sudo ufw status verbose`; ak port 8787 nie je povolený,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (Port 8788, UDP + TCP, prenáša obraz kamery cez WiFi do prehliadačov na iných počítačoch vo vašej sieti)
   - Windows: povoľte prichádzajúce TCP 8787 a UDP + TCP 8788 (potvrďte výzvy Dockera alebo v PowerShelli spustenom ako správca:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: potvrďte výzvu alebo Systémové nastavenia → Sieť → Firewall.
4. **Správna IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) alebo Systémové nastavenia →
   Wi-Fi → Podrobnosti (macOS). Potom otvorte `http://<that-IP>:8787`.
5. **Port je už obsadený?** Na Docker Desktop upravte `docker-compose.desktop.yml` a zmeňte
   ľavé číslo, napr. `- "8888:8787"`, potom použite `http://localhost:8888`.

## Automatické aktualizácie

Toolkit zobrazí ⚠️, keď vyjde nová verzia, ale kontajner sa nemôže nahradiť sám — na to by
potreboval Docker socket, čo je na hostiteľovi root. Aktualizujte ho takto:

```bash
docker compose pull
docker compose up -d
```

Ak to má prebiehať automaticky, spustite popri ňom [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Váš priečinok `./data` — prihlásenie, nastavenia, zálohy máp — sa ničím z toho nedotkne.

## Odinštalovanie / čistý štart

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Vášho priečinka `./data` sa to nedotkne.

Ak chcete zmazať aj uložené prihlásenie, mapy a nastavenia — **nevratné**, a `docker compose
down` to zámerne *nerobí*:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
A na vymazanie aj vrstiev z vyrovnávacej pamäte zostavenia: `docker builder prune`.

## Obchody s aplikáciami na NAS: Unraid, UGREEN, Synology, QNAP

Od **v1.45.0** sa obraz publikuje aj na Docker Hub, takže sa objaví pri **vyhľadávaní**
a nemusíte vkladať cestu k registru.

- **Unraid** — karta **Apps**, vyhľadajte **lymow**, potom Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — v aplikácii Docker vyhľadajte v registri **lymow** alebo stiahnite
  `appguy77/lymow-toolkit` podľa názvu.
- **Docker Desktop / príkazový riadok**:

```bash
docker pull appguy77/lymow-toolkit
```

Ak chcete, ukotvite verziu: `appguy77/lymow-toolkit:1.45.1`.

**Nastavte sieťový režim na `host`** na ktoromkoľvek z nich, rovnako ako predvolený súbor compose — bridge siete
na NAS veľmi často nepreposielajú publikovaný port do zvyšku vašej LAN a Toolkit potom
vyzerá ako „spustený, ale nedostupný“. Pozrite poznámku v hornej časti tejto stránky.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` stále funguje a používa ho súbor compose aj doplnok pre Home
Assistant — oba registre obsahujú identický obraz s rovnakými digestmi. Docker Hub existuje čisto
preto, že rozhrania NAS vedia vyhľadávať iba v ňom.

## Pokročilé: jeden obraz pre všetky procesory

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Väčšina ľudí to nepotrebuje — obyčajné `docker compose up -d` už zostaví obraz pre váš procesor.
