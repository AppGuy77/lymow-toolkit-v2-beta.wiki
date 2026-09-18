🌐 [🇬🇧 English](Install-Home-Assistant) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# De Home Assistant-app (add-on) installeren

Het volledige Toolkit-dashboard, draaiend als Home Assistant-app. Een prima plek ervoor:
Home Assistant staat altijd aan, dus de planning, de veiligheidsbewaking en het vastleggen van de geschiedenis
blijven de klok rond werken.

> **Je hebt Home Assistant OS of Supervised nodig.** Apps (add-ons) bestaan niet op **HA Container**
> of **HA Core** — gebruik daar de **[Docker](Install-Docker-nl)**-bundel. Het is dezelfde
> applicatie.

> ### 📛 "Add-ons" heet nu "Apps"
> Home Assistant **2026.2** (februari 2026) heeft **Add-ons** overal in de interface hernoemd naar **Apps**.
> Aan hoe ze werken is niets veranderd — alleen de namen. Deze pagina gebruikt de nieuwe
> namen, met de oude tussen haakjes. Is je Home Assistant ouder dan 2026.2, zoek dan naar
> **Add-ons** en **Add-on Store** overal waar hieronder **Apps** en **App Store** staat.


> **🧪 v2 Beta:** voeg de betarepository `https://github.com/AppGuy77/lymow-toolkit-v2-beta` toe in de add-onwinkel en
> installeer **Lymow Toolkit v2 Beta**. Home Assistant ziet hem als een tweede add-on met eigen gegevens: meld u daarin opnieuw aan,
> en **stop de v1-add-on zolang de beta draait** (beide gebruiken het hostnetwerk op poort 8787). Om terug te gaan
> stopt u de beta-add-on en start u de v1-add-on — zijn gegevens zijn nooit aangeraakt.

## 1. De repository toevoegen

1. Ga in Home Assistant naar **Instellingen → Apps** en kies **App installeren**.
   *(Vóór 2026.2: **Instellingen → Add-ons → Add-on Store**.)*
2. Open het menu **⋮** (rechtsboven) → **Repositories**.
3. Plak deze URL en klik op **Toevoegen**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Sneller:** [**open de appwinkel op je eigen Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/)
— die link zoekt zelf het adres van je instantie uit, dus je hoeft geen adres te typen. Hij blijft
ook werken wanneer Home Assistant dingen verplaatst, wat precies is wat er in 2026.2 gebeurde.
Ga daarna verder bij stap 2 hierboven.

## 2. Installeren

Zoek **Lymow Toolkit** in de lijst van de winkel — ververs de pagina als hij niet meteen verschijnt —
en klik op **Installeren**.

De app wordt **kant-en-klaar voor je machine gedownload** (sinds v2.1.7 bouwt hij niet meer op het apparaat),
dus de eerste installatie duurt met een goede verbinding een minuut of twee. Home Assistant verwijdert bij elke
update de image van de vorige versie. Ondersteunde architecturen: `amd64`, `aarch64`, `armv7`.

## 3. Starten en openen

Klik op **Starten**, daarna op **Web-UI openen**, en log in met je Lymow-account.

**"Inloggen met Google"** en **"Log in met Apple"** werken hier zonder extra instellingen — ze openen een
browser op het apparaat zelf, binnen het dashboard (de app bevat daarvoor Chromium), je logt daar in bij
Google of Apple, en het rondt zichzelf af. Geen kopiëren/plakken. Gebruik voor Apple het e-mailadres en
wachtwoord van je Apple Account plus de 6-cijferige code. Zie daarna **[Eerste keer starten en inloggen](First-Run-and-Sign-In-nl)**.

> **Op een Home Assistant-systeem met weinig rekenkracht** (een oudere Raspberry Pi, een kleine VM) kan het inloggen met Google of Apple
> **traag of lastig** zijn — het draait een echte browser op het apparaat, en weinig geheugen of een trage schijf
> kan het laten haperen. Een computer, een Mac of een snellere machine heeft er geen moeite mee. Komt het inloggen met Google
> op een klein systeem niet op, **log dan in met je e-mailadres en wachtwoord** — daar is die
> browser helemaal niet voor nodig.

> **Eerste keer instellen na het bijwerken naar v1.50.0** (de release die het zijbalkpaneel toevoegde): als het
> paneel of je maaier-entiteiten er direct na de update verkeerd uitzien, open dan de **Home
> Assistant**-instellingen van de Toolkit, kies **Gegevens wissen** en daarna opnieuw **Home Assistant instellen** — en **herhaal dit zo
> nodig een paar keer** tot het schoon opkomt. Dit is eenmalig inregelen na de ingress-wijziging,
> geen storing aan je maaier.

## Handig om te weten

- **Twee ingangen, allebei live.** Sinds **v1.50.0** verschijnt de Toolkit in de zijbalk van Home Assistant
  (ingress): klik erop en hij opent binnen HA, met je Home Assistant-login — geen poort, geen tweede
  wachtwoord, en het werkt via Nabu Casa-toegang op afstand. Het directe adres hieronder blijft precies
  zo werken als voorheen, en je hebt het nog voor één ding nodig: de QR-link voor je telefoon (een telefoon
  die scant zit niet binnen Home Assistant). De oude losse camera-entiteit is sinds v1.50.2 vervallen — de
  livecamera zit in het Toolkit-paneel, en bijwerken verwijdert de oude entiteit voor je.

- **Poort 8787.** De app draait op het eigen netwerk van de Home Assistant-host, dus alles op je
  LAN kan `http://<home-assistant-ip>:8787` rechtstreeks bereiken — en dat is wat toegang vanaf je telefoon
  meteen laat werken. Je kunt de poort wijzigen op het tabblad **Configuratie** van de app. Het
  WiFi-camerabeeld voor een Windows-pc die op een gewone `http://`-pagina kijkt, gaat over hetzelfde netwerk
  via poort **8788** (UDP + TCP); op Home Assistant OS hoef je daarvoor niets open te zetten.
- **Laat hem gestart.** *Starten bij opstarten* staat standaard aan. Geplande maaibeurten en automatisch
  herstel na storingen draaien vanuit de app, dus als hij gestopt is, gebeuren ze niet.
- **Je gegevens blijven bewaard.** Login, instellingen en kaartback-ups staan in de permanente
  gegevensmap van de app en overleven elke update en rebuild.
- **Wil je ook entiteiten?** Deze app is het Toolkit-dashboard. De Toolkit kan je maaier *ook* in Home
  Assistant publiceren als apparaat met zo'n 70 entiteiten en knoppen, en er een dashboard voor
  bouwen — zie **[Je maaier in Home Assistant](Home-Assistant-Entities-nl)**. Dat
  werkt of de Toolkit nu als deze app draait of op een andere machine.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** is een andere route naar
  entiteiten; dit alles kan naast elkaar bestaan, met één kanttekening hieronder.

> ### ⚠️ Eén verbinding per Lymow-account
> De Lymow-cloud staat **één verbinding per account** toe. Als de officiële telefoon-app, een tweede
> Toolkit-installatie (bijvoorbeeld een NAS *en* deze app) of een andere integratie tegelijk
> is ingelogd, gooien ze elkaar om de beurt offline. De Toolkit merkt dit en zegt het
> gewoon duidelijk in de kop ("een andere app gebruikt dit account") in plaats van om de
> verbinding te vechten — maar de oplossing is **één** Toolkit draaien en de officiële app sluiten als je
> hem niet gebruikt. Zie **[Problemen oplossen](Troubleshooting-nl)**.

## Automatische updates

Home Assistant toont een knop **Bijwerken** op de pagina van de add-on wanneer er een nieuwe versie is, en de
Toolkit toont een ⚠️ in zijn eigen kop.

Wil je bijwerken zonder iets aan te klikken, zet dan **Automatisch bijwerken** aan op de pagina van de add-on. **Watchdog**,
ernaast, herstart de add-on als hij ooit stopt — de moeite waard voor een maaier die bewaakt wordt.

Add-on-updates zijn het terrein van Supervisor, die al weet hoe dat veilig moet, dus de Toolkit
probeert zichzelf hier niet bij te werken.

## Bijwerken

Wanneer er een nieuwe Toolkit-versie uitkomt, toont Home Assistant een knop **Bijwerken** op de
pagina van de app. Klik erop — je login, instellingen en back-ups blijven behouden.

## Verwijderen

De pagina van de app → **Verwijderen**. Dat verwijdert de app en zijn gegevens. Wil je ook de
repository niet meer volgen: **⋮ → Repositories** → verwijder de URL.

## Problemen?

- **De Toolkit verschijnt niet in de winkel** → ververs de pagina en herlaad daarna de browser. Controleer
  of de repository-URL precies zo is toegevoegd als hierboven.
- **Installatie of update mislukt tijdens het downloaden** → een trage of onderbroken verbinding is de
  gebruikelijke oorzaak. Probeer opnieuw en kijk in het logboek van de app voor de echte fout.
- **Zoeken naar updates toont niets, en Home Assistants eigen pagina's Opslag of Logboeken openen niet**
  → de schijf van Home Assistant is waarschijnlijk vol: onder 2 GB vrij weigert Home Assistant add-on-updates.
  Open de Toolkit en kijk bij **Geavanceerde gegevens → Toolkit-computer**, dat de vrije ruimte op die schijf toont.
  Versies vóór v2.1.7 lieten per update één image achter; ruim ze eenmalig op vanuit de Home Assistant-console
  (`login`, daarna `docker image prune -a -f`) en herstart Home Assistant.
- **Web-UI opent niet** → zorg dat de app **Gestart** is en kijk daarna op het tabblad **Log**.

Meer in **[Problemen oplossen](Troubleshooting-nl)**.
