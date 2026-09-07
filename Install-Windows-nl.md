🌐 [🇬🇧 English](Install-Windows) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt)

# Installeren op Windows

Windows 10 of 11, 64-bit. Dit is de makkelijkste installatie — één bestand, en het stelt zichzelf in als een
altijd-aan achtergrondservice.

## 1. Downloaden

Pak uit de **[nieuwste versie](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
dit bestand:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — gebruik deze

De `.msi` is het aanbevolen installatieprogramma. Windows Defender laat het met rust.

### `LymowToolkitSetup-vX.Y.Z.exe` — alternatief

Hetzelfde programma, ander installatieformaat. Het is **niet ondertekend**, dus Windows Defender kan een
viruswaarschuwing tonen (vaak `Trojan:Script/Wacatac.H!ml`). **Dat is een vals alarm.** Het is een
bekende eigenaardigheid van de machine learning-scanner die niet-ondertekende installatieprogramma's van dit type
in de hele branche raakt — het is niet specifiek voor dit programma en er zit niets kwaadaardigs in. De enige echte
oplossing is een betaald code-signing-certificaat. De `.msi` vermijdt de waarschuwing volledig, en dat is
precies waarom die de standaard is. Als je geen reden hebt om de `.exe` te verkiezen, gebruik dan de `.msi`.

## 2. Installeren

Dubbelklik op de `.msi` en volg de stappen. Het heeft beheerdersrechten nodig, omdat het een
Windows-service installeert.

Dit is wat het precies doet:

| Wat | Waar |
|---|---|
| Programmabestanden | `C:\Program Files\Lymow Toolkit` |
| Je gegevens (login, kaarten, back-ups, instellingen) | `C:\ProgramData\Lymow` |
| Servicelog | `C:\ProgramData\Lymow\logs\service.log` |
| Windows-service | **`LymowToolkit`** — start automatisch bij het opstarten |
| Firewall | Inkomende regels voor **TCP 8787** (het dashboard) en **UDP + TCP 8788** (het WiFi-camerabeeld voor browsers op andere pc's in je netwerk), zodat telefoons en andere pc's op je wifi erbij kunnen |
| Snelkoppelingen | Bureaublad + Startmenu: **Lymow Toolkit** (opent het dashboard), **Lymow Tray** |

Het bevat zijn eigen Python, `go2rtc` (de livecamera) en `cloudflared` — je hoeft verder niets te installeren.

## 3. Openen

Dubbelklik op de snelkoppeling **Lymow Toolkit**, of ga in je browser naar:

```
http://localhost:8787
```

Volg daarna **[Eerste keer starten en inloggen](First-Run-and-Sign-In-nl)**.

Vanaf je **telefoon of een andere pc** op dezelfde wifi gebruik je in plaats daarvan het LAN-adres van de computer —
voer `ipconfig` uit in PowerShell en gebruik het **IPv4-adres**, bijvoorbeeld `http://192.168.1.50:8787`.
Zie **[Toegang op afstand en je telefoon](Remote-Access-and-Phone-nl)**.

## Het systeemvakpictogram

**Lymow Tray** is een klein beheerprogramma in het systeemvak — het start mee met Windows en laat je de service
starten, stoppen en herstarten en het dashboard openen, zonder dat je de Services-console hoeft aan te raken.
Het is alleen een bedieningspaneel: **de Toolkit blijft draaien of het systeemvakpictogram nu open is of niet**,
omdat het echte werk door de service `LymowToolkit` wordt gedaan.

## Laat het draaien

Geplande maaibeurten, de veiligheidsbewakingen en het vastleggen van de geschiedenis draaien allemaal vanaf deze
computer. De service regelt dat automatisch — hij start bij het opstarten en blijft draaien **zonder open venster
en zonder open browsertabblad**. Zet de computer alleen niet uit op een moment waarop je een maaibeurt hebt
gepland, en zet hem niet in slaapstand. (Een computer die slaapt, voert geen planning uit.)

## De service handmatig beheren

Mocht het ooit nodig zijn, in een PowerShell **met beheerdersrechten**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

De logs staan in `C:\ProgramData\Lymow\logs\service.log`.

## Bijwerken

Download de nieuwere `.msi` en voer die uit — installeer gewoon over de oude heen, elke versie over elke
andere. Je login, kaarten en instellingen in `C:\ProgramData\Lymow` blijven bewaard. Zie
**[Bijwerken](Updating-nl)**.

> **Kom je van een oude `.exe`-build?** Verwijder eerst de oude `.exe`-installatie via
> Apps en onderdelen, en installeer daarna de `.msi`.

## Verwijderen

Instellingen → Apps → **Lymow Toolkit** → Verwijderen. Zie **[Verwijderen](Uninstalling-nl)** —
inclusief hoe je je opgeslagen gegevens wist, die het verwijderprogramma bewust laat staan.

## Problemen?

- **Pagina laadt niet / „kan deze site niet bereiken”** → mogelijk draait de service niet. Controleer
  `Get-Service LymowToolkit` en zie **[Problemen oplossen](Troubleshooting-nl)**.
- **Werkt op deze pc, maar niet vanaf je telefoon** → firewall of verkeerd IP-adres.
  **[Problemen oplossen](Troubleshooting-nl)** loopt beide met je door.
- **Defender heeft de `.exe` aangemerkt** → zie de opmerking bij stap 1; gebruik de `.msi`.
