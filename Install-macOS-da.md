🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Installer på macOS

Virker på både **Apple Silicon** (M-serien / A-serien) og **Intel**-Macs.

## 1. Hent og pak ud

Fra den **[nyeste version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)** henter du **`lymow-mac-vX.Y.Z.tar.gz`** og pakker den ud (dobbeltklik, eller `tar xzf`). Du får en mappe ved navn `lymow-mac`.

## 2. Installer

Åbn **Terminal**, gå med `cd` ind i den mappe, og kør:

```bash
sudo bash install.sh
```

### Hvorfor dette kræver `sudo`

Ingen bør give administratorrettigheder uden en grund, så her er den præcise grund.

macOS har en privatlivsfunktion kaldet **adgang til lokalt netværk**, som forhindrer apps i at tale med andre enheder på dit eget netværk, medmindre du godkender dem. Din plæneklippers livekamera er præcis det: en direkte forbindelse fra denne Mac til plæneklipperen på dit Wi-Fi.

macOS *spørger* kun om den godkendelse ved visse typer forbindelser, og kameraet er ikke en af dem. Installeret som en almindelig baggrundsapp bliver Toolkittets forbindelse til plæneklipperen afvist af systemet, før den forlader Mac'en — rapporteret som **„No route to host“** — og der er intet i Systemindstillinger at slå til. Kameraet fejler så for evigt på et netværk, der virker perfekt.

Baggrundstjenester installeret med `sudo` er ikke underlagt den begrænsning. Det er hele grunden.

`sudo` bruges **kun** til at installere baggrundstjenesten (i `/Library/LaunchDaemons`) og appen på skrivebordet. Intet sendes nogen steder hen, ingen anden software installeres på hele systemet, og `sudo bash uninstall.sh` fjerner det hele.

### Det kan flytte sig selv, og det er med vilje

Hvis du pakkede det ud i **Overførsler**, **Skrivebord** eller **Dokumenter**, kopierer installationsprogrammet sig selv til `/usr/local/lymow-toolkit` og fortsætter derfra. macOS forhindrer baggrundstjenester i at læse fra de mapper — selv som root — så et Toolkit installeret i en af dem ville aldrig kunne starte. Det fortæller dig, når det flytter. Bagefter ligger den rigtige installation dér, og den kopi, du pakkede ud, kan slettes.

Installationsprogrammet henter også det lille kamerahjælpeprogram **go2rtc** (nødvendigt for livekameraet over Wi-Fi) og en understøttet **Python**, hvis din Mac ikke har en. Intet andet installeres på hele systemet.

## 3. Åbn det

Toolkittet **kører allerede** — det starter ved opstart og genstarter sig selv, hvis det stopper, ligesom Windows- og Linux-versionerne.

Dobbeltklik på **Lymow Toolkit** på dit skrivebord. Den åbner **http://127.0.0.1:8787** og starter først tjenesten, hvis den er stoppet. Følg derefter **[Første start og login](First-Run-and-Sign-In-da)**.

Fra din **iPhone/iPad** på samme Wi-Fi bruger du det `http://<your-Mac's-IP>:8787`-link, som `install.sh` udskrev, og derefter QR-koden i appen → **Føj til hjemmeskærm** for at beholde det som en app-knap. (Find IP-adressen under  → Systemindstillinger → Wi-Fi → Detaljer.) Hvis macOS spørger, om indgående forbindelser skal tillades, så klik **Tillad**.

## Stop det

Brug knappen **Luk ned** i Toolkittet, ved siden af Log ud. Den spørger først, for mens Toolkittet er slukket, er der intet, der holder øje med plæneklipperen — ingen alarmer, ingen automatisk genoptagelse, ingen automatisk sikkerhedspause.

Start det igen fra appen **Lymow Toolkit** på dit skrivebord. Genstart af Mac'en starter det også igen; at lukke ned deaktiverer det ikke.

## Log ind med Google eller Apple

Login med e-mail og adgangskode virker bare. **„Log ind med Google“** og **„Log ind med Apple“** kræver en browser til at fange svaret fra login, og det sætter `install.sh` op for dig:

- Det bygger en lille hjælpeapp — **„Lymow Sign-In.app“**, oprettet direkte på din Mac under installationen — som fanger svaret. Første gang beder din browser om lov til at åbne **„Lymow Sign-In“**: tillad det, og sæt flueben ved **Tillad altid**, så den aldrig spørger igen. `install.sh` udskriver `[2b] macOS — Google/Apple sign-in handler registered`.
- Det virker også at åbne dashboardet **fra din telefon eller en anden computer**: Toolkittet opdager, at du ikke sidder ved selve Mac'en, og viser i stedet login-browseren direkte inde i dashboardet.

Flere detaljer: **[Første start og login](First-Run-and-Sign-In-da)**.

## Valgfrit: et app-ikon, du kan klikke på

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Åbn `.dmg`-filen, og træk appen ind i Programmer.

## Hold det kørende

Fra **v1.44.0** kører macOS-versionen som en baggrundstjeneste, ligesom Windows og Linux. Den starter ved opstart, genstarter sig selv, hvis den stopper, og har ikke brug for et åbent Terminal-vindue. Det er vigtigt, fordi **planlagte klipninger og sikkerhedsvagterne kun virker, mens Toolkittet kører**.

Før v1.44.0 kørte det kun, så længe et Terminal-vindue var åbent, og kom aldrig tilbage efter en genstart, så overvågningen stoppede uden varsel. Er du på en ældre version, løser en opdatering det.

Mac'en skal dog holde sig vågen for at blive ved med at holde øje. Hvis din går i dvale, så overvej at køre det på en maskine, der altid er tændt, i stedet: en Raspberry Pi, en NAS eller Home Assistant. Se **[Installer med Docker](Install-Docker-da)** og **[Installer HA-appen (add-on)](Install-Home-Assistant-da)**.

Bemærk, at Toolkittet ikke længere behøver at være på samme netværk som plæneklipperen — alt undtagen den gratis Wi-Fi-kameravej kører gennem skyen. Se **[Fanen Fjernstyring](Remote-Tab-da)** for, hvad det betyder for kameraets dataforbrug.

## Krav

Bare macOS og en internetforbindelse. Toolkittet kræver **Python 3.10 eller nyere** og kamerahjælpeprogrammet **go2rtc**; `install.sh` finder dem, hvis du har dem, og henter dem, hvis du ikke har — intet installeres på hele systemet, og du bliver aldrig bedt om selv at hente noget.

(Apple leverer Python 3.9, som er for gammel. Installationsprogrammet opdager det og henter en understøttet version ind i sin egen mappe i stedet for at røre dit system.)

Linket til adgang hjemmefra kræver et lille hjælpeprogram, som hentes på samme måde — i baggrunden, og hvad det gjorde skrives til `vendor/cloudflared/install.log`. Hvis den download ikke bliver færdig, installerer Toolkittet det selv, næste gang det starter (v1.46.3 og nyere), så adgang hjemmefra er aldrig noget, du skal geninstallere for. Se **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)**.

Foretrækker du en container? Brug **[Docker](Install-Docker-da)**-downloaden i stedet.

## Opdatering

Fra v1.44.0 fortæller Toolkittet dig, når der er en ny version, og kan installere den for dig — **Indstillinger → Opdateringer**, eller ⚠️ i toppen. Vil du hellere opdatere manuelt, så hent den nyere `lymow-mac`-version og kør `sudo bash install.sh` igen; den genbruger dit login og dine sikkerhedskopier. Se **[Opdatering](Updating-da)**.

## Afinstallation

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Kør det fra den rigtige installationsmappe — `/usr/local/lymow-toolkit`, hvis installationsprogrammet flyttede sig selv dertil. Det fjerner baggrundstjenesten og appen på skrivebordet såvel som filerne.

Se **[Afinstallation](Uninstalling-da)**.
