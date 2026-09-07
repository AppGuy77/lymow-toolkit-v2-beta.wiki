🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · **🇮🇹 Italiano** · [🇵🇹 Português](Install-Docker-pt)

# Installazione con Docker

Esegue il Toolkit in un container su Linux, un NAS (Synology/QNAP), un Raspberry Pi, macOS o Windows. L'immagine si compila **in modo nativo per la tua CPU** — Intel/AMD (amd64), ARM / Raspberry Pi / NVIDIA Jetson (arm64, armv7) e Apple Silicon.

Usi Home Assistant OS? Usa invece l'**[add-on per Home Assistant](Install-Home-Assistant-it)**.

## L'unica cosa da azzeccare: quale file compose

Ci sono **due** file compose, e scegliere quello sbagliato è di gran lunga il problema più comune con Docker.

| Il tuo sistema | Comando |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Perché:** il `docker-compose.yml` predefinito usa `network_mode: host`, che è la configurazione
affidabile su Linux/NAS/Pi — lì la rete bridge di Docker spesso non inoltra una porta pubblicata al
resto della LAN, dandoti il classico sintomo «funziona su `localhost`, rifiutato dal telefono». Su
Docker Desktop (Mac/Windows) la modalità host è solo localhost, quindi questi usano
`docker-compose.desktop.yml`, che pubblica correttamente la porta 8787 (e la 8788, UDP + TCP, per
l'immagine della telecamera WiFi sugli altri PC della tua rete).

Un trucco per non scrivere `-f` ogni volta:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Installa Docker

- **Linux:** Docker Engine + il plugin Compose — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (backend WSL 2) — https://docs.docker.com/desktop/install/windows-install/

> **Permessi su Linux:** se il tuo utente non è root e non fa parte del gruppo `docker`, anteponi
> `sudo` a ogni comando `docker`. Per evitarlo: `sudo usermod -aG docker $USER`, poi esci
> e rientra nella sessione.

## 2. Scarica e decomprimi

Dall'**[ultima versione](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)** scarica **`lymow-docker-vX.Y.Z.tar.gz`**, decomprimilo ed entra nella cartella con `cd`.

## 3. Avvialo

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

La prima esecuzione compila l'immagine, e ci vogliono alcuni minuti (di più su un Pi). Da lì in poi parte all'istante.

## 4. Aprilo

**http://localhost:8787** sull'host, oppure **http://\<IP-dell'host\>:8787** da un telefono o da un altro computer sulla stessa rete. Poi segui **[Primo avvio e accesso](First-Run-and-Sign-In-it)**.

**L'accesso con Google** funziona qui senza configurazioni extra: il container include Chromium, quindi il browser di accesso si apre direttamente dentro la dashboard e si completa da solo — niente copia/incolla.

## I tuoi dati

Tutto ciò che conta — accesso, backup della mappa, impostazioni, storico — vive nella cartella **`./data`** accanto a `docker-compose.yml` (montata nel container in `/app/data`). Sopravvive a `docker compose down`, `up` e alle ricompilazioni dell'immagine.

## Comandi di tutti i giorni

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Su Mac/Windows aggiungi `-f docker-compose.desktop.yml` a ciascuno.)

## Il container è attivo ma la pagina non si carica

Segui questi passaggi in ordine. `0B / 0B` sotto NET I/O in `docker stats` è normale e **non** significa che sia fermo.

1. **L'host riesce a raggiungerlo?**
   ```bash
   curl -v http://localhost:8787
   ```
   Funziona in locale ma non dagli altri dispositivi → firewall o IP sbagliato (passi 3–4). Non funziona nemmeno in locale → passo 2.
2. **È partito senza errori, e su cosa si è messo in ascolto?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Firewall** —
   - Linux: `sudo ufw status verbose`; se la 8787 non è consentita,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (la 8788, UDP + TCP, porta l'immagine della telecamera WiFi ai browser sugli altri PC della tua rete)
   - Windows: consenti in entrata TCP 8787 e UDP + TCP 8788 (accetta le richieste di Docker, oppure in un PowerShell con privilegi elevati:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: approva la richiesta, oppure Impostazioni di Sistema → Rete → Firewall.
4. **IP giusto?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows), oppure Impostazioni di Sistema → Wi-Fi → Dettagli (macOS). Poi apri `http://<quell-IP>:8787`.
5. **Porta già in uso?** Su Docker Desktop modifica `docker-compose.desktop.yml` e cambia il numero a sinistra, ad es. `- "8888:8787"`, poi usa `http://localhost:8888`.

## Aggiornamenti automatici

Il Toolkit mostra un ⚠️ quando esce una nuova versione, ma un container non può sostituirsi da solo — servirebbe il socket di Docker, che sull'host equivale a root. Aggiornalo con:

```bash
docker compose pull
docker compose up -d
```

Per farlo fare in automatico, esegui [Watchtower](https://containrrr.dev/watchtower/) insieme al container:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

La tua cartella `./data` — accesso, impostazioni, backup della mappa — non viene toccata da nulla di tutto questo.

## Disinstallazione / ripartire da zero

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
La tua cartella `./data` non viene toccata.

Per eliminare anche accesso, mappe e impostazioni salvati — **irreversibile**, e `docker compose down` di proposito *non* lo fa:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
E per svuotare anche i layer di build in cache: `docker builder prune`.

## App store dei NAS: Unraid, UGREEN, Synology, QNAP

Dalla **v1.45.0** l'immagine è pubblicata anche su Docker Hub, quindi compare quando la **cerchi** invece di dover incollare il percorso di un registry.

- **Unraid** — scheda **Apps**, cerca **lymow**, poi Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — nell'app Docker cerca **lymow** nel registry, oppure scarica `appguy77/lymow-toolkit` per nome.
- **Docker Desktop / riga di comando**:

```bash
docker pull appguy77/lymow-toolkit
```

Se preferisci, blocca una versione: `appguy77/lymow-toolkit:1.45.1`.

**Imposta la modalità di rete su `host`** su ognuno di questi, come nel file compose predefinito — i bridge dei NAS molto spesso non inoltrano una porta pubblicata al resto della LAN, e il Toolkit sembra allora «avviato ma irraggiungibile». Vedi la nota in cima a questa pagina.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` continua a funzionare ed è quello usato dal file compose e dall'add-on per Home Assistant — i due registry contengono l'immagine identica, stessi digest. Docker Hub esiste solo perché le interfacce dei NAS sanno cercare solo lì.

## Avanzato: un'unica immagine per tutte le CPU

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Alla maggior parte delle persone non serve — un semplice `docker compose up -d` compila già per la tua CPU.
