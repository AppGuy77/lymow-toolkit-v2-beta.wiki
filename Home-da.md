🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Lymow Toolkit v2 Beta-wiki

Et gratis supplerende dashboard til robotplæneklipperen **Lymow One**. Du kører det på din egen computer, logger ind med **din egen Lymow-konto**, og det styrer din rigtige plæneklipper — og kan oven i købet en masse, som den officielle app ikke kan: en rigtig tidsplanlægger, en kalender med klippehistorik, et friskhedskort for hver zone, varmekort for RTK og radioforbindelsen samt sikkerhedsvagter, der selv sætter plæneklipperen på pause og får den i gang igen.

> **Uafhængigt community-projekt — ikke tilknyttet, godkendt af eller supporteret af Lymow.**
> „Lymow“ og „Lymow One“ bruges kun til at beskrive, hvad det virker sammen med.

> **🧪 Dette er v2-BETAEN — flådetilstand.** Anbefales indtil videre til folk med **to eller flere klippere**. Læs
> **[Beta](Beta-da)** først: hvad der ændrer sig på din maskine, hvordan du går tilbage, hvordan du rapporterer et problem. Det stabile
> Toolkit findes på https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Download den nyeste beta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Før du går i gang

Denne software styrer en **rigtig maskine med roterende knive**, og den leveres **uden nogen garanti**. Læs venligst **[Sikkerhed og ansvarsfraskrivelse](Safety-and-Disclaimer-da)** — det er kort.

---

## Kom i gang på 5 minutter

1. **Installer det** — vælg din platform nedenfor.
2. **Åbn dashboardet** i en browser, normalt `http://localhost:8787` (eller `http://<that-computer's-IP>:8787` fra din telefon).
3. **Sæt en adgangskode til dashboardet**, og **log derefter ind med din Lymow-konto** — samme e-mail og adgangskode (eller Google-konto), som du bruger i den officielle Lymow-app.
4. **Lad det køre.** Tidsplaner, sikkerhedsvagterne og opsamling af historik kører alt sammen *fra din computer*. Browserfanen behøver **ikke** at være åben — men programmet skal køre. Alle installationsprogrammerne kan sætte det op som en baggrundstjeneste, der altid kører.

Fuld gennemgang: **[Første start og login](First-Run-and-Sign-In-da)**

---

## Installationsvejledninger

| Platform | Vejledning | Det du henter |
|---|---|---|
| 🪟 **Windows 10/11** | **[Installer på Windows](Install-Windows-da)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel eller Apple Silicon) | **[Installer på macOS](Install-macOS-da)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Installer på Linux](Install-Linux-da)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (alle styresystemer, NAS, Pi) | **[Installer med Docker](Install-Docker-da)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Installer HA-appen (add-on)](Install-Home-Assistant-da)** | App store-repository |

Se også: **[Opdatering](Updating-da)** · **[Afinstallation](Uninstalling-da)**

---

## Flådetilstand (v2)

To eller flere klippere kørt som én: **[Flådetilstand](Fleet-Mode-da)** — lokationer, flådekortet, flådekontroller, faner pr. klipper, flådekalenderen, kameragitteret og udsendelse af indstillinger.

## Sådan bruger du det — de fem faner

Dashboardet har fem faner. Hver af dem har sin egen side her:

| Fane | Hvad den indeholder |
|---|---|
| 📊 **[Oversigt](Overview-Tab-da)** | Livestatus, kortet, overlays og knapperne Klip / Pause / Ladestation |
| 📷 **[Fjernstyring](Remote-Tab-da)** | Livekamera, kør den selv, knivrotation, LED, 4G til/fra |
| 🗓️ **[Kalender og tidsplaner](Calendar-and-Scheduling-da)** | Kalender med klippehistorik, friskhed og tidsplanlæggeren |
| 📜 **[Avancerede data](Advanced-Data-Tab-da)** | Hændelseslog, diagnostik, RTK-logs, eksport |
| ⚙️ **[Indstillinger](Settings-Tab-da)** | Sikkerhedsvagter, sikkerhedskopier af kortet, konto, natlys, **tidszone**, enheder, fjernadgang |

## Gå i dybden

- **[Klippeindstillinger forklaret](Cutting-Settings-Explained-da)** — højde, hastighed, mønster, klipperækkefølge, baneafstand og den ene regel, der afgør, om en indstilling gælder per zone eller globalt.
- **[Kort, zoner og sikkerhedskopier](Maps-Zones-and-Backups-da)** — omdøb zoner, klip på tværs af to kort, sikkerhedskopiér og gendan, kopiér et kort til en anden plæneklipper.
- **[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)** — find døde pletter, placer din RTK-basestation og fang tilfældige udfald automatisk.
- **[Sikkerhedsvagter og automatisk genopretning](Safety-Guards-and-Auto-Recovery-da)** — hvad der sætter plæneklipperen på pause, hvad der rydder fejl for dig, og hvad den bevidst ikke gør.
- **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)** — det permanente link, QR-koden, og hvordan du føjer det til din hjemmeskærm som en app.

## 📖 Indbygget ordliste

Alle begreber i appen er forklaret **inde i appen** — tryk på **📖** ved siden af versionsnummeret. Ordlisten er grupperet efter fane, kan søges i, forklarer alle forkortelser, beskriver hvad hver indstillings valgmuligheder gør, og dækker alle 113 fejl- og advarselskoder fra plæneklipperen. Den åbner på den fane, du allerede står på.

## Når noget er galt

- **[Fejlfinding](Troubleshooting-da)** — start her.
- **[FAQ](FAQ-da)** — de spørgsmål, der oftest dukker op.
- **[Rapportering af fejl og sikkerhedsproblemer](Reporting-Bugs-and-Security-da)** — hvordan du rapporterer, og hvad du aldrig må indsætte offentligt.
- **[Versionshistorik](Release-History)** — hvad der er ændret, nyeste først.

---

## ☕ Donationer

Hvis Toolkittet er nyttigt for dig, kan du støtte udviklingen på **<https://ko-fi.com/lymow_toolkit>**.

Det er gratis og vil altid være det — donationer værdsættes, men forventes aldrig.

## Fællesskab

👉 **Facebook-gruppe:** https://www.facebook.com/share/g/1Jc7YfPStf/

Spørgsmål, idéer til nye funktioner og „er det også sket for dig?“ hører alle hjemme dér. Fejlrapporter er bedre som [issues](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Tak

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — Home Assistant-integrationen til Lymow One og den autoritative reference for den enhedsprotokol, dette projekt bygger på. En stor tak til det projekt og dets forfattere.
