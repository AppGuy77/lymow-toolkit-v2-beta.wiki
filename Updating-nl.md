🌐 [🇬🇧 English](Updating) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Bijwerken

Vanaf **v1.44.0** laat de Toolkit weten wanneer er een nieuwe versie is, en op Windows, macOS en
Linux kan hij die voor je installeren. Docker en Home Assistant tonen de melding en worden bijgewerkt
zoals altijd.

**Je gegevens blijven altijd bewaard.** Login, kaartback-ups, instellingen, geschiedenis, heatmaps en de
gemaaid-gebied-inkleuring overleven elke update op elk platform. Je hoeft nooit opnieuw in te loggen of
je schema's opnieuw op te bouwen.

Zie **[Releasegeschiedenis](Release-History)** voor wat er in elke versie is veranderd.

## Betakanaal

Een betabuild update alleen naar nieuwere beta's van deze repository; de stabiele Toolkit biedt nooit een beta aan. Om de beta te verlaten installeert u de stabiele Toolkit vanaf https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — uw gegevens blijven bewaard. Home Assistant: de beta is een aparte add-on (zie [Beta](Beta-nl)).

## De updatemelding

Een knipperend **⚠️** verschijnt naast de **📖** in de kopbalk als er een nieuwe versie beschikbaar is.
Klik erop om te zien wat er is veranderd, en daarna op **Nu bijwerken** (Windows, macOS, Linux).

Je ziet hem stoppen, installeren en terugkomen — de pagina herlaadt zichzelf als het klaar is. Het duurt
ongeveer een minuut.

**Het wordt nooit bijgewerkt terwijl de maaier bezig is.** Als de maaier aan het maaien is, gepauzeerd is, naar het laadstation gaat of
terugkeert, wacht de update tot hij in het laadstation staat of inactief is. Een automatische update die
tijdens een maaibeurt zou hebben gedraaid, wordt uitgesteld, niet overgeslagen.

## Instellingen → Updates

| Instelling | Wat het doet |
|---|---|
| **Controleren op updates** | Nu meteen kijken, in plaats van te wachten op de volgende geplande controle |
| **Hoe vaak** | Uren, dagen, wekelijks, maandelijks — of nooit |
| **Updates automatisch installeren** | Standaard uit. Installeert op een tijdstip dat jij kiest |
| **Installeren om** | Het tijdstip van de dag voor automatische installaties — kies er een waarop de maaier normaal in het laadstation staat |
| **Versie om naar terug te draaien** | Terug naar een eerdere versie |

**"Installeren om" gebruikt je [Toolkit-tijdzone](Settings-Tab-nl), niet de klok van de machine waarop hij
draait.** Vóór v1.45.0 werd de klok van de host gebruikt, dus "3:00 uur" op een NAS of server die op UTC stond, betekende
iets heel anders. Stel eerst de tijdzone in.

Alleen echte releases worden ooit aangeboden. Testbuilds (`-inc`-versies) worden nooit aangekondigd.

## Terugdraaien

**Instellingen → Updates → Versie om naar terug te draaien** installeert een eerdere versie.

**Je kunt alleen terugdraaien naar v1.44.0 en nieuwer.** Eerdere releases hebben geen updater aan boord, dus
teruggaan naar zo'n versie zou je geen enkele manier meer geven om weer bij te werken, behalve handmatig opnieuw downloaden.
De keuzelijst biedt ze niet aan.

De lijst is leeg totdat je een versie hebt om naar terug te gaan — dat is normaal op een verse installatie, en
de pagina zegt dat ook in plaats van de optie te verbergen.

Teruggaan is riskanter dan vooruitgaan: een nieuwere versie kan oudere instellingen lezen, maar een
oudere versie heeft nooit iets nieuwers gezien. Ga alleen terug als een nieuwe versie je echt
een probleem heeft bezorgd.

## Windows

Gebruik **Nu bijwerken**, of download de nieuwere **`.msi`** en voer die uit. Hij installeert er gewoon overheen
— elke versie over elke andere — en ruimt na zichzelf op. De service herstart vanzelf,
en je pictogram in het systeemvak komt terug.

Kom je van een oude **`.exe`**-installatie? Verwijder die eerst via Instellingen → Apps, en installeer daarna
de `.msi`.

**Schijfruimte.** Tot en met v1.46.1 bewaarde elke machine die ooit had bijgewerkt het laatst gebruikte installatieprogramma —
ongeveer **143 MB**, met het installatielogboek — en niets verwijderde dat ooit. Vanaf v1.46.2 worden beide
verwijderd zodra de update is geland, en alles wat al op je machine is achtergebleven wordt bij de
volgende start opgeruimd. Een mislukte update bewaart zijn installatieprogramma en logboek een week, zodat de fout nog kan worden
onderzocht. De grootte die bij **Apps en onderdelen** wordt getoond, klopt nu ook; die lag voorheen
ruim boven wat er werkelijk is geïnstalleerd.

## macOS

Gebruik **Nu bijwerken**. Om in plaats daarvan handmatig bij te werken, download je de nieuwere `lymow-mac`-release en voer je uit:

```bash
sudo bash install.sh
```

`sudo` is vereist vanaf v1.44.0 — zie **[Installeren op macOS](Install-macOS-nl)** voor de reden.

## Linux / Ubuntu / Raspberry Pi

Gebruik **Nu bijwerken**, of download de nieuwere `lymow-ubuntu`-release, pak die uit en voer opnieuw uit:

```bash
sudo bash install.sh
```

Het is idempotent — het hergebruikt je login en back-ups, werkt de app bij en herstart de service.

## Docker

De Toolkit toont de melding, maar een container kan zichzelf niet vervangen — daarvoor zou toegang tot
de Docker-socket nodig zijn, en dat is root op de host. Werk hem op de normale manier bij:

```bash
docker compose pull
docker compose up -d
```

### Bijwerken vanaf een versie ouder dan v1.44.0 — doe dit één keer

Oudere installaties **bouwen de image op je eigen machine** in plaats van een voorgebouwde te downloaden, dus
`docker compose pull` doet daar niets en elke update bouwt helemaal opnieuw.

Vervang je `docker-compose.yml` door die in de nieuwe `lymow-docker`-download, of pas de
build-regel zelf aan:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Daarna `docker compose pull && docker compose up -d`. Vanaf dan is een update gewoon een download.
Je `./data` — login, instellingen, kaartback-ups — blijft onaangetast.

**Om automatisch bij te werken**, draai je [Watchtower](https://containrrr.dev/watchtower/) ernaast:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Je map `./data` blijft door dit alles onaangetast.

## Home Assistant

Home Assistant toont een knop **Update** op de pagina van de add-on als er een nieuwe versie is. Klik
erop — dat is het hele proces.

**Om automatisch bij te werken**, zet je **Auto update** aan op diezelfde add-on-pagina. **Watchdog**,
ernaast, herstart de add-on als die ooit stopt — de moeite waard om aan te zetten voor een maaier die wordt bewaakt.

Add-on-updates zijn van Supervisor, die al weet hoe ze veilig moeten, dus de Toolkit
probeert het niet zelf te doen.

## Hoe weet ik welke versie ik heb?

Die staat in de kopbalk van het dashboard. Als daar ooit **0.0.0** staat, is er iets misgegaan bij de
installatie — meld dat in een [bugrapport](Reporting-Bugs-and-Security-nl).

## Moet ik bijwerken?

Ja, over het algemeen wel — de meeste releases zijn bugfixes voor dingen waar mensen in de praktijk tegenaan lopen, en de
[changelog](Release-History) is in gewone taal geschreven, zodat je kunt zien of een fix jou
raakt. Alleen de nieuwste versie wordt ondersteund voor bugrapporten en beveiligingsfixes.
