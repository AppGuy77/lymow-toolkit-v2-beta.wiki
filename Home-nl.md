🌐 [🇬🇧 English](Home) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Lymow Toolkit v2 Beta-wiki

Een gratis begeleidend dashboard voor de **Lymow One** robotmaaier. Je draait het op je eigen
computer, logt in met **je eigen Lymow-account** en het bestuurt je echte maaier — en het kan
bovendien een heleboel dingen die de officiële app niet kan: een echte planner, een kalender met
je maaigeschiedenis, een versheidskaart per zone, heatmaps van RTK en de radioverbinding, en
veiligheidsbewakingen die de maaier zelfstandig pauzeren en weer laten doorgaan.

> **Onafhankelijk communityproject — niet verbonden aan, goedgekeurd door of ondersteund door Lymow.**
> „Lymow” en „Lymow One” worden alleen gebruikt om te beschrijven waarmee het werkt.

> **🧪 Dit is de v2 BETA — vlootmodus.** Voorlopig aanbevolen voor mensen met **twee of meer maaiers**. Lees
> eerst **[Beta](Beta-nl)**: wat er op uw machine verandert, hoe u teruggaat, hoe u een probleem meldt. De stabiele
> Toolkit staat op https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Download de nieuwste beta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Voordat je begint

Deze software bestuurt een **echte machine met draaiende messen** en wordt geleverd **zonder enige
garantie**. Lees alsjeblieft **[Veiligheid en disclaimer](Safety-and-Disclaimer-nl)** — het is kort.

---

## In 5 minuten aan de praat

1. **Installeer het** — kies hieronder je platform.
2. **Open het dashboard** in een browser, meestal via `http://localhost:8787` (of
   `http://<that-computer's-IP>:8787` vanaf je telefoon).
3. **Stel een dashboardwachtwoord in** en **log in met je Lymow-account** — hetzelfde e-mailadres en
   wachtwoord (of Google-account) dat je in de officiële Lymow-app gebruikt.
4. **Laat het draaien.** De planning, de veiligheidsbewakingen en het vastleggen van de geschiedenis draaien
   allemaal *vanaf je computer*. Het browsertabblad hoeft **niet** open te blijven — maar het programma moet
   wel blijven draaien. Elk installatieprogramma kan het instellen als een altijd-aan achtergrondservice.

Volledige uitleg: **[Eerste keer starten en inloggen](First-Run-and-Sign-In-nl)**

---

## Installatiehandleidingen

| Platform | Handleiding | Wat je downloadt |
|---|---|---|
| 🪟 **Windows 10/11** | **[Installeren op Windows](Install-Windows-nl)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel of Apple Silicon) | **[Installeren op macOS](Install-macOS-nl)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Installeren op Linux](Install-Linux-nl)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (elk OS, NAS, Pi) | **[Installeren met Docker](Install-Docker-nl)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[De HA-app (add-on) installeren](Install-Home-Assistant-nl)** | App store-repository |

Ook: **[Bijwerken](Updating-nl)** · **[Verwijderen](Uninstalling-nl)**

---

## Vlootmodus (v2)

Twee of meer maaiers als één geheel: **[Vlootmodus](Fleet-Mode-nl)** — locaties, de vlootkaart, vlootbediening, tabbladen per maaier, de vlootkalender, het cameraraster en uitzendinstellingen.

## Ermee werken — de vijf tabbladen

Het dashboard heeft vijf tabbladen. Elk heeft hier zijn eigen pagina:

| Tabblad | Wat erop staat |
|---|---|
| 📊 **[Overzicht](Overview-Tab-nl)** | Livestatus, de kaart, overlays en de knoppen Maaien / Pauzeren / Laadstation |
| 📷 **[Afstandsbediening](Remote-Tab-nl)** | Livecamera, zelf rijden, messen laten draaien, led, 4G aan/uit |
| 🗓️ **[Kalender en planning](Calendar-and-Scheduling-nl)** | Kalender met maaigeschiedenis, versheid en de planner |
| 📜 **[Geavanceerde gegevens](Advanced-Data-Tab-nl)** | Gebeurtenislogboek, diagnose, RTK-logs, exports |
| ⚙️ **[Instellingen](Settings-Tab-nl)** | Veiligheidsbewakingen, kaartback-ups, account, nachtlampjes, **tijdzone**, eenheden, toegang op afstand |

## Verder de diepte in

- **[Maai-instellingen uitgelegd](Cutting-Settings-Explained-nl)** — hoogte, snelheid, patroon, maaivolgorde,
  baanafstand, en de ene regel die bepaalt of een instelling per zone of globaal geldt.
- **[Kaarten, zones en back-ups](Maps-Zones-and-Backups-nl)** — zones hernoemen, over twee kaarten maaien,
  back-uppen en herstellen, een kaart naar een tweede maaier kopiëren.
- **[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)** — dode plekken opsporen, je RTK-basisstation
  plaatsen en willekeurige uitval automatisch betrappen.
- **[Veiligheidsbewakingen en automatisch herstel](Safety-Guards-and-Auto-Recovery-nl)** — wat de maaier
  pauzeert, wat storingen voor je wist, en wat het bewust níét doet.
- **[Toegang op afstand en je telefoon](Remote-Access-and-Phone-nl)** — de permanente link, de QR-code,
  en hoe je het als een app aan je beginscherm toevoegt.

## 📖 Ingebouwde woordenlijst

Elke term in de app wordt **in de app zelf** uitgelegd — tik op **📖** naast het versienummer. De lijst is per
tabblad gegroepeerd, doorzoekbaar, schrijft elke afkorting voluit, legt uit wat de opties van elke instelling doen
en behandelt alle 113 fout- en waarschuwingscodes van de maaier. Hij opent op het tabblad waar je al naar kijkt.

## Als er iets misgaat

- **[Problemen oplossen](Troubleshooting-nl)** — begin hier.
- **[FAQ](FAQ-nl)** — de vragen die het vaakst voorbijkomen.
- **[Bugs en beveiligingsproblemen melden](Reporting-Bugs-and-Security-nl)** — hoe je meldt, en wat
  je nooit openbaar moet plakken.
- **[Releasegeschiedenis](Release-History)** — wat er veranderd is, nieuwste eerst.

---

## ☕ Donaties

Als je iets aan de Toolkit hebt, kun je de ontwikkeling steunen via
**<https://ko-fi.com/lymow_toolkit>**.

Het is gratis en blijft dat altijd — donaties worden gewaardeerd, nooit verwacht.

## Community

👉 **Facebook-groep:** https://www.facebook.com/share/g/1Jc7YfPStf/

Vragen, ideeën voor functies en „heeft iemand dit ook?” horen daar allemaal thuis. Bugmeldingen kun je
beter als [issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) indienen.

## Met dank aan

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — de Home Assistant-integratie
voor de Lymow One, en de gezaghebbende referentie voor het apparaatprotocol waarop dit project is gebouwd.
Enorm bedankt aan dat project en zijn makers.
