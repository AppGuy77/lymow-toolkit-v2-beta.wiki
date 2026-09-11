🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Atinstalēšana

Katrā platformā **programmas noņemšana** ir nošķirta no **jūsu datu dzēšanas** (pierakstīšanās, kartes
rezerves kopijas, iestatījumi, vēsture). Programmas noņemšana ar nolūku neaiztiek jūsu datus, tāpēc pēc
atkārtotas instalēšanas viss turpinās no vietas, kur pārtraucāt. Datu dzēšana ir apzināts, atsevišķs solis — un
tā ir **neatgriezeniska**.

> **Toolkit atinstalēšana neaiztiek jūsu pļāvēju.** Jūsu kartes, zonas un paša pļāvēja
> iestatījumi glabājas pļāvējā un jūsu Lymow kontā. Grafiki, ko izveidojāt *Toolkit*,
> pārstāj darboties, jo tie darbojas no jūsu datora — bet jebkurš grafiks, ko izveidojāt oficiālajā
> Lymow lietotnē, netiek ietekmēts.

## Windows

1. Iestatījumi → **Lietotnes** → **Lymow Toolkit** → **Atinstalēt**.

Tas aptur un noņem `LymowToolkit` pakalpojumu, programmas failus, saīsnes un ugunsmūra kārtulu.

2. Lai izdzēstu arī savus datus — **neatgriezeniski**:

```
C:\ProgramData\Lymow
```

Izdzēsiet šo mapi. Atinstalētājs to apzināti saglabā.

## macOS

Sākot ar **v1.44.0**, macOS instalē fona pakalpojumu un darbvirsmas lietotni, tāpēc atinstalēšanai vajadzīgs
`sudo` — un tā jāizpilda no **īstās instalācijas mapes**, kas ir `/usr/local/lymow-toolkit`, ja instalētājs
sevi tur pārvietoja instalēšanas laikā.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Pēc tam izdzēsiet arī pašu instalācijas mapi.

`uninstall.sh` izlaišana atstāj fona pakalpojumu savā vietā: tas ir iestatīts pats sevi restartēt, tāpēc tas
turpinātu palaisties katrā ieslēgšanā no mapes, ko izdzēsāt.

**Vecākās versijās** (pirms v1.44.0) pakalpojuma nebija — pietika ar `bash uninstall.sh` bez `sudo`, un jūs
vienkārši izdzēsāt `lymow-mac` mapi.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Pēc tam noņemiet `lymow-ubuntu` mapi, ja vēlaties to noņemt pilnībā.

## Docker

Apturiet un noņemiet konteineru līdz ar attēliem, ko tas izveidoja:

```bash
docker compose down --rmi all
```

Jūsu **`./data`** mape ar to netiek aiztikta. Lai izdzēstu arī saglabāto pierakstīšanos, kartes un
iestatījumus — **neatgriezeniski**, un `docker compose down` to apzināti *nedara* jūsu vietā:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Pilnīgi tīrai sākumstāvoklim notīriet arī kešotos būvēšanas slāņus:

```bash
docker builder prune
```

## Home Assistant

Lymow Toolkit lietotnes lapā noklikšķiniet **Atinstalēt**. Tas noņem lietotni un tās datus kopā.

Lai pārtrauktu arī sekot repozitorijam: **Iestatījumi → Lietotnes → Instalēt lietotni → ⋮ → Repozitoriji** →
noņemiet `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 pārdēvēja **Add-ons** par **Apps**. Vecākā versijā šī izvēlne ir
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Vispirms izveidojiet rezerves kopiju

Ja ir kaut mazākā iespēja, ka atgriezīsieties, saglabāt ir vērts jūsu **kartes rezerves kopijas**. Sadaļā
**[Iestatījumi](Settings-Tab-lv)** → Kartes izmantojiet **Dublēt pašreizējo karti**, lai pirms jebkā dzēšanas saglabātu katras kartes
mākoņa atjaunošanas punktu — tie paliek jūsu kontā un tos var atjaunot vēlāk,
pat jaunā instalācijā. Skatiet **[Kartes, zonas un rezerves kopijas](Maps-Zones-and-Backups-lv)**.
