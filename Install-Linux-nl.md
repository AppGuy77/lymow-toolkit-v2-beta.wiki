🌐 [🇬🇧 English](Install-Linux) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Installeren op Linux / Ubuntu / Raspberry Pi

Installeert als een **24/7 achtergrondservice** op Ubuntu, Debian, Raspberry Pi OS en vergelijkbare systemen.
Werkt op Intel/AMD- en ARM-machines. Dit is de beste opstelling voor planning, omdat zo'n machine
meestal altijd aanstaat.

Liever een container? Gebruik dan **[Docker](Install-Docker-nl)** — dezelfde applicatie.

## 1. Downloaden en uitpakken

Uit de **[nieuwste versie](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Installeren

```bash
sudo bash install.sh
```

Dat is de hele installatie. Het maakt een lokale Python-omgeving aan, installeert het kleine camerahulpprogramma **go2rtc** (nodig voor
de livecamera via wifi), installeert de achtergrondservice, opent de firewall, haalt optioneel het hulpprogramma
voor toegang op afstand op, en toont daarna je **lokale link en een QR-code**.

Elke stap meldt wat er werkelijk is gebeurd — als iets niet kon worden geïnstalleerd, zegt het dat, en
toont het de echte fout in plaats van een algemene melding. De link die het toont, wordt gecontroleerd voordat
hij wordt weergegeven.

Het hulpprogramma voor toegang op afstand wordt op de achtergrond gedownload, zodat het de installatie nooit kan
ophouden, en wat het heeft gedaan staat in `vendor/cloudflared/install.log`. Als die download niet afkomt, installeert
de Toolkit het hulpprogramma zelf de volgende keer dat hij start (v1.46.3 en nieuwer) — je hoeft niet opnieuw te installeren.

Je kunt het veilig opnieuw uitvoeren — het is idempotent, en opnieuw uitvoeren is precies hoe je bijwerkt.

## 3. Openen

- Op deze machine: **http://127.0.0.1:8787**
- Vanaf een telefoon of ander apparaat op dezelfde wifi: de link `http://<this-ip>:8787` die
  `install.sh` heeft getoond.

Gebruik op je telefoon **Zet op beginscherm** om het als een app-knop te bewaren. Volg daarna
**[Eerste keer starten en inloggen](First-Run-and-Sign-In-nl)**.

## Inloggen met Google — desktop *én* headless server

Inloggen met e-mailadres/wachtwoord werkt overal hetzelfde, zonder extra stappen. **„Inloggen met
Google”** heeft een echte browser nodig om het antwoord van Google op te vangen, en `install.sh` regelt
de situatie die op jou van toepassing is:

- **Ubuntu desktop** (deze machine heeft een grafisch bureaublad): het registreert een inloghandler,
  zodat inloggen met Google vanzelf afrondt — klikken, je account kiezen, klaar. Je ziet
  `[2b] Desktop detected — Google sign-in handler registered`.
  Het dashboard openen vanaf je **telefoon of een andere pc** werkt ook: de Toolkit merkt dat de
  kijker niet op deze machine zit en toont de inlogbrowser gewoon in het dashboard.
- **Headless server** (Ubuntu Server, een Pi zonder bureaublad): er is geen lokale browser om het antwoord
  op te vangen, dus `install.sh` installeert een kleine browser op de machine zelf (Chromium) en „Inloggen
  met Google” opent **gewoon in het dashboard** — je logt daar in en het rondt zichzelf af, niets te kopiëren
  of te plakken. Je ziet
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Als Chromium niet kan worden geïnstalleerd, valt het terug op het plakken van het teruggestuurde adres — en
  **inloggen met e-mailadres/wachtwoord vermijdt dit allemaal** op een server.

## De service

Het installatieprogramma maakt een systemd-service aan die bij het opstarten start en na een fout opnieuw start:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Laat het draaien.** Geplande maaibeurten, de veiligheidsbewakingen en het vastleggen van de geschiedenis
worden allemaal vanaf deze machine uitgevoerd — het browsertabblad hoeft niet open te zijn, maar de service moet wel draaien.

## Opties

| Variabele | Effect |
|---|---|
| `LYMOW_PORT=8791` | Verandert de poort waarop het luistert — de firewallregel, de getoonde link en de service volgen allemaal mee |
| `LYMOW_NO_REMOTE=1` | Slaat het downloaden van het hulpprogramma voor toegang op afstand over tijdens de installatie |

Bijvoorbeeld: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Bijwerken

Vanaf **v1.44.0** meldt de Toolkit wanneer er een nieuwe versie uit is en kan hij die voor je installeren —
**Instellingen → Updates**, of de ⚠️ in de kopbalk. Wil je liever handmatig bijwerken, download dan de nieuwere
versie, pak die uit over/naast de oude map en voer opnieuw `sudo bash install.sh` uit. Het hergebruikt
je login en back-ups. Zie **[Bijwerken](Updating-nl)**.

## Stoppen

Gebruik de knop **Afsluiten** in de Toolkit, naast Uitloggen. Die vraagt eerst om bevestiging, omdat er niets
op de maaier let zolang de Toolkit uitstaat.

Bedenk dat je op een headless server terminal- of SSH-toegang nodig hebt om hem weer te starten:

```bash
sudo systemctl start lymow
```

De machine opnieuw opstarten start hem ook weer — afsluiten schakelt de service niet uit.

## Verwijderen

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Zie **[Verwijderen](Uninstalling-nl)**.

## Problemen?

- **Bereikbaar op `localhost`, maar geweigerd vanaf andere apparaten** → firewall. Controleer
  `sudo ufw status verbose`; als 8787 niet is toegestaan:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, brengt het WiFi-camerabeeld naar browsers op andere pc's in je netwerk.)
- **Helemaal niet bereikbaar** → controleer `sudo systemctl status lymow` en
  `sudo journalctl -u lymow -n 50`.

Meer in **[Problemen oplossen](Troubleshooting-nl)**.
