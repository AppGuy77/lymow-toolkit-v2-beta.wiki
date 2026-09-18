🌐 [🇬🇧 English](Install-macOS) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Installeren op macOS

Werkt op zowel **Apple Silicon** (M-serie / A-serie) als **Intel** Macs.

## 1. Downloaden en uitpakken

Download van de **[nieuwste release](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
het bestand **`lymow-mac-vX.Y.Z.tar.gz`** en pak het uit (dubbelklikken, of `tar xzf`). Je krijgt
dan een map `lymow-mac`.

## 2. Installeren

Open **Terminal**, ga met `cd` naar die map en voer uit:

```bash
sudo bash install.sh
```

### Waarom hier `sudo` voor nodig is

Niemand hoort zomaar beheerdersrechten weg te geven, dus hier is de precieze reden.

macOS heeft een privacyfunctie genaamd **Toegang tot lokaal netwerk** die apps verbiedt met andere
apparaten op je eigen netwerk te praten tenzij jij dat goedkeurt. De livecamera van je maaier is precies
dat: een rechtstreekse verbinding van deze Mac naar de maaier op je Wi-Fi.

macOS *vraagt* die goedkeuring alleen bij bepaalde soorten verbindingen, en de camera hoort daar niet
bij. Geïnstalleerd als gewone achtergrond-app wordt de verbinding van de Toolkit met de maaier door het
systeem geweigerd nog voor hij de Mac verlaat — gemeld als **"No route to host"** — en er is in
Systeeminstellingen niets om aan te zetten. De camera blijft dan voor altijd falen op een netwerk dat
perfect werkt.

Achtergrondservices die met `sudo` zijn geïnstalleerd vallen niet onder die beperking. Dat is de hele
reden.

`sudo` wordt **alleen** gebruikt om de achtergrondservice (in `/Library/LaunchDaemons`) en de
Bureaublad-app te installeren. Er wordt niets verstuurd, er wordt geen andere software systeembreed
geïnstalleerd, en `sudo bash uninstall.sh` verwijdert alles weer.

### Hij verplaatst zichzelf misschien, en dat is met opzet

Als je het hebt uitgepakt in **Downloads**, **Bureaublad** of **Documenten**, kopieert het installatieprogramma
zichzelf naar `/usr/local/lymow-toolkit` en gaat vandaar verder. macOS verbiedt achtergrondservices
om uit die mappen te lezen — zelfs als root — dus een Toolkit die daar geïnstalleerd staat zou nooit
kunnen starten. Het meldt het wanneer het zich verplaatst. Daarna staat de echte installatie daar, en
de kopie die je hebt uitgepakt kun je verwijderen.

Het installatieprogramma downloadt ook de kleine camerahelper **go2rtc** (nodig voor de livecamera via Wi-Fi) en een ondersteunde
**Python** als je Mac die niet heeft. Verder wordt er niets systeembreed geïnstalleerd.

## 3. Openen

De Toolkit **draait al** — hij start bij het opstarten en herstart zichzelf als hij stopt, net als
de Windows- en Linux-versies.

Dubbelklik op **Lymow Toolkit** op je bureaublad. Dat opent **http://127.0.0.1:8787** en start eerst
de service als die gestopt is. Volg daarna
**[Eerste keer starten en inloggen](First-Run-and-Sign-In-nl)**.

Gebruik vanaf je **iPhone/iPad** op dezelfde Wi-Fi de link `http://<your-Mac's-IP>:8787` die
`install.sh` heeft afgedrukt, en gebruik daarna de QR in de app → **Zet op beginscherm** om hem als
app-knop te bewaren. (Het IP vind je onder  → Systeeminstellingen → Wi-Fi → Details.) Als macOS vraagt of
inkomende verbindingen zijn toegestaan, klik dan op **Sta toe**.

## Stoppen

Gebruik de knop **Afsluiten** in de Toolkit, naast Uitloggen. Hij vraagt eerst om bevestiging, want zolang de
Toolkit uit staat houdt niets de maaier in de gaten — geen meldingen, geen automatisch hervatten, geen automatische veiligheidspauze.

Start hem opnieuw via de app **Lymow Toolkit** op je bureaublad. De Mac opnieuw opstarten start hem ook
weer; afsluiten schakelt hem niet uit.

## Inloggen met Google of Apple

Inloggen met e-mailadres en wachtwoord werkt gewoon. **"Inloggen met Google"** en **"Log in met Apple"** hebben een
browser nodig om het antwoord van het inloggen op te vangen, en `install.sh` regelt dat voor je:

- Het bouwt een kleine helper-app — **"Lymow Sign-In.app"**, tijdens de installatie direct op je Mac
  aangemaakt — die het antwoord opvangt. De eerste keer vraagt je browser toestemming om
  **"Lymow Sign-In"** te openen: sta het toe en vink **Altijd toestaan** aan, dan vraagt hij het nooit meer.
  `install.sh` drukt `[2b] macOS — Google/Apple sign-in handler registered` af.
- Het dashboard openen **vanaf je telefoon of een andere computer** werkt ook: de Toolkit
  merkt dat je niet op de Mac zelf zit en toont de inlogbrowser dan gewoon binnen het
  dashboard.

Meer details: **[Eerste keer starten en inloggen](First-Run-and-Sign-In-nl)**.

## Optioneel: een klikbaar app-icoon

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Open de `.dmg` en sleep de app naar Programma's.

## Hem aan het draaien houden

Sinds **v1.44.0** draait de Toolkit op macOS als achtergrondservice, net als op Windows en Linux. Hij start bij het
opstarten, herstart zichzelf als hij stopt en heeft geen open Terminal-venster nodig. Dat is belangrijk,
want **geplande maaibeurten en de veiligheidsbewaking werken alleen zolang de Toolkit draait**.

Vóór v1.44.0 draaide hij alleen zolang er een Terminal-venster openstond en kwam hij na een herstart
nooit terug, dus de bewaking stopte zonder waarschuwing. Zit je op een oudere versie, dan lost bijwerken
dat op.

De Mac moet wel wakker blijven om te blijven bewaken. Gaat de jouwe in de sluimerstand, overweeg dan om hem
op een machine te draaien die altijd aan staat: een Raspberry Pi, een NAS of Home Assistant. Zie
**[Installeren met Docker](Install-Docker-nl)** en
**[De HA-app (add-on) installeren](Install-Home-Assistant-nl)**.

Let op: de Toolkit hoeft niet meer op hetzelfde netwerk te zitten als de maaier — alles behalve het gratis
Wi-Fi-camerapad loopt via de cloud. Zie **[Tabblad Afstandsbediening](Remote-Tab-nl)** voor wat dat betekent
voor het dataverbruik van de camera.

## Vereisten

Alleen macOS en een internetverbinding. De Toolkit heeft **Python 3.10 of nieuwer** en de camerahelper **go2rtc** nodig;
`install.sh` vindt ze als je ze hebt en downloadt ze als je ze niet hebt — er wordt niets systeembreed
geïnstalleerd en je hoeft nooit zelf iets op te halen.

(Apple levert Python 3.9 mee, en dat is te oud. Het installatieprogramma merkt dat en downloadt een ondersteunde
versie in zijn eigen map, zonder aan je systeem te komen.)

De link voor toegang van buitenshuis heeft een kleine helper nodig, die op dezelfde manier wordt gedownload — op de achtergrond,
met een verslag van wat hij deed in `vendor/cloudflared/install.log`. Als die download niet afkomt, installeert de
Toolkit hem zelf de volgende keer dat hij start (v1.46.3 en nieuwer), dus voor toegang van buitenshuis hoef je nooit
opnieuw te installeren. Zie **[Toegang op afstand en je telefoon](Remote-Access-and-Phone-nl)**.

Liever een container? Gebruik dan de **[Docker](Install-Docker-nl)**-download.

## Bijwerken

Sinds v1.44.0 vertelt de Toolkit je wanneer er een nieuwe versie is en kan hij die voor je installeren —
**Instellingen → Updates**, of de ⚠️ in de kop. Wil je liever handmatig bijwerken, download dan de nieuwere
`lymow-mac`-release en voer `sudo bash install.sh` opnieuw uit; je login en back-ups worden hergebruikt.
Zie **[Bijwerken](Updating-nl)**.

## Verwijderen

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Voer het uit vanuit de echte installatiemap — `/usr/local/lymow-toolkit` als het installatieprogramma zich daarheen
heeft verplaatst. Het verwijdert de achtergrondservice en de Bureaublad-app, en ook de bestanden.

Zie **[Verwijderen](Uninstalling-nl)**.
