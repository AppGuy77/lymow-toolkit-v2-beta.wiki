🌐 [🇬🇧 English](Overview-Tab) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Tabblad Overzicht

Je hoofdscherm: de live status, de kaart en de knoppen die de maaier echt in beweging zetten.

> **Twee labels die je in deze hele wiki tegenkomt**
> ✅ **Ook in de officiële app** — het wijzigt een echte instelling op de maaier of in je account, dus
> de officiële Lymow-app ziet het ook.
> 🧰 **Alleen in de Toolkit** — dit kan de officiële app niet. Het werkt nog steeds op je echte maaier, maar
> alleen zolang de Toolkit draait.

## Statusbalk 🧰

Een compacte balk bovenaan, die ook over de camera op volledig scherm en over de kaart heen ligt:

- **RTK-precisiespeld** — groen = Fixed (centimeterprecisie), oranje = Float (bij benadering), rood = geen fix — met de live waarde, bijv. ±0,02 m. De kleur is het oordeel van de Toolkit uit twee metingen, de positioneringsvlag van de maaier en de verse eigen status van de RTK-ontvanger; als ze verschillen, zegt de hover van de speld welke besliste.
- **Accu**-meter en percentage.
- **Status**-woord — Aan het maaien, Gepauzeerd, Terug naar laadstation, Aan het opladen, Fout, enzovoort.
- **Wi-Fi**- en **4G**-iconen — welke verbinding de maaier op dat moment echt gebruikt.

De statuskaarten onder de kaart tonen dezelfde dingen volledig. Op de **Status**-kaart zit de
ronde 💡-lampknop, dezelfde als op de camera (verlicht = aan, donker = uit, gestreept = de maaier
heeft zijn lamp nog niet gemeld); tik erop om de lamp om te schakelen, en zie het **[tabblad Afstandsbediening](Remote-Tab-nl)**
voor hoe de Toolkit dit bij de maaier bevestigt. **WiFi / 4G** is één kaart: eerst de WiFi-regel,
daaronder de 4G-regel.
- **Voortgang %** van de huidige maaibeurt.
- **📡 verbindingssnelheid** — de live bits per seconde op de RTK-radioverbinding.

Als de verbinding met de Lymow-cloud niet lekker loopt, zegt de kopregel dat eerlijk —
„opnieuw verbinden…”, of „een andere app gebruikt dit account” wanneer iets anders de
ene verbinding heeft ingenomen die je account mag hebben (zie **[Problemen oplossen](Troubleshooting-nl)**).

## De kaart 🧰

Je echte RTK-zones, getekend over een satellietfoto of stratenkaart.

- **Satelliet** en **Stratenkaart** schakel je onafhankelijk van elkaar in en uit. Zet ze **allebei uit** om de
  achtergrond helemaal te verbergen en alleen je zones te tonen — volledig offline, en een stuk rustiger op een trage
  verbinding. Dezelfde keuze geldt voor de minikaart in de cameraweergaven.
- **🔓 Beeld vastzetten / uitlijnen** — satellietfoto's zitten er meestal een meter of wat naast. Ontgrendel,
  **sleep de foto** tot hij op je echte zones past, en zet hem weer vast. **Je zones
  bewegen nooit — alleen de achtergrondfoto**. De uitlijning is **één instelling per locatie**:
  alle maaiers in die tuin, elke browser, de minikaarten van de camera en de telefoonlink gebruiken dezelfde (een maaier
  zonder locatie deelt één uitlijning voor het hele account).
- De maaier, het laadstation en het RTK-basisstation worden op **ware grootte** getekend (de maaier is 56 cm
  breed) en blijven op de juiste schaal terwijl je in- en uitzoomt. De maaier glijdt soepel tussen GPS-updates door
  in plaats van te springen.
- **📷 Camerapictogram** (rechtsboven) opent de liveweergave zonder de kaart te verlaten. De camera is niet meer alleen om te kijken: **Hervatten / Pauzeren**, **Laadstation** (wordt bij een storing **⚠ Storing wissen**) en **Taak annuleren** staan direct op het beeld, zodat je kunt reageren op wat je ziet — een storing wissen, naar het laadstation sturen, annuleren — zonder de camera te sluiten. Een banner vertelt je of de maaier op een storing is gestopt. Een schakelaar **Camera aan laten** (in de pop-up en het volledige scherm) houdt de liveweergave draaiende wanneer je naar een ander venster klikt of minimaliseert, in plaats van te stoppen om data te besparen — hij werkt alleen op deze camera, nooit op de afstandsbediening, en bij 4G blijft hij mobiele data gebruiken terwijl het venster verborgen is.
- **🎯 Centreren op de maaier** (net onder het camera-icoon) springt met de kaart naar de maaier en zoomt erop
  in — voor als je bent weggeschoven om het hele terrein te bekijken, of als je op een zone hebt ingezoomd
  en de machine niet meer kunt vinden. In de Vlootmodus, met meerdere maaiers op één kaart, opent het een keuzelijst zodat je kiest op welke maaier je wilt centreren; een maaier die nog geen live-positie heeft doorgegeven wordt getoond, maar grijs. Het verplaatst alleen de kaart: de maaier wordt niet aangeraakt en je overlays en
  de uitlijning van de foto blijven zoals ze waren. Het zoomt alleen **in**, dus als je er al dichtbij zit, centreert
  een tik alleen opnieuw zonder je weer naar buiten te trekken, en het blijft daarna niet meevolgen.

### Kaartoverlays

### De maaierkeuze

Het keuzemenu bovenaan bepaalt welke maaier de Toolkit bestuurt — elk tabblad volgt die keuze. Het
woord achter de naam is de bereikbaarheid van die maaier. Sinds **v1.48.2** wordt die opnieuw gecontroleerd terwijl je de
Toolkit gebruikt, en zolang je verbonden bent komt hij uit gegevens die echt van die maaier binnenkomen; daarvoor
werd hij één keer bij het opstarten gelezen en daarna nooit meer, zodat een maaier die op dat moment sliep
**(offline)** kon blijven tonen zolang de Toolkit draaide, met zijn live gegevens gewoon op het scherm. Als de toestand
niet bevestigd kan worden, staat alleen de naam er, in plaats van een woord waar niemand achter kan staan.

Een rij schakelaars bepaalt wat erbovenop wordt getekend. Elke schakelaar onthoudt of je hem aan had staan.

| Overlay | Wat het toont |
|---|---|
| **Gemaaid** | De oppervlakte die echt gemaaid is, zoals de maaier het zelf meldt — inclusief overgeslagen stukken |
| **🛰 Nauwkeurigheidskaart** | Hoe goed de GPS/RTK-fix is over je hele terrein |
| **📡 Verbindingskaart** | Hoe gezond de radioverbinding tussen RTK-basisstation en maaier op elke plek is |
| **🌱 Versheid** | Elke zone gekleurd naar hoe lang geleden hij voor het laatst volledig is gemaaid |
| **📍 Markeren bij fout** | Plaatst een markering waar een maaier op een door u gekozen foutcode stuitte — over de hele vloot |

**Nauwkeurigheidskaart** en **Verbindingskaart** hebben hun eigen pagina:
**[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)**. **Versheid** wordt uitgelegd in
**[Kalender en planning](Calendar-and-Scheduling-nl)**.

### De Gemaaid-overlay in detail

Dit is de overlay die je **overgeslagen banen en overlap** laat zien.

- Hij kleurt **de grond die de maaier meldt gemaaid te hebben** — geen schatting, en geen dun spoor van
  bemonsterde punten. Hij gebruikt het eigen verslag van de maaier over de gemaaide oppervlakte, hetzelfde wat de Lymow-app
  tekent, en daar horen ook de **ongemaaide plekken binnen een zone** bij, die erdoorheen zichtbaar blijven
  zodat je precies ziet wat er is gemist.
- Hij **loopt mee terwijl de maaibeurt nog bezig is**, zodat je het gazon ziet vollopen in plaats van
  te wachten tot de maaibeurt klaar is.
- Alleen waar de maaier echt maait (binnen je zones), **blauw** waar hij door een
  doorgang rijdt, en **nooit** binnen verboden zones of over open terrein.
- **De kleuring toont alleen wat je maaier heeft gemeld te hebben gemaaid.** Tot en met v1.48.1 werd een zone helemaal
  gevuld zodra de maaier meldde dat hij ermee klaar was — en dat bedekte ook grond die de maaier nooit had bereikt:
  rond obstakels, banen die hij oversloeg, hoeken waar hij niet in kon. Sinds **v1.48.2** is die
  hele-zone-vulling weg, dus een afgeronde zone kan echte gaten tonen. Dat is bewust: een gat op de
  kaart is een gat in het gazon. Het geldt voor gewone maaibeurten en voor kruismaaien.
- Hij toont de **huidige maaisessie** en overleeft pauzes en tussentijds bijladen.
- **Sinds v1.47 wist een nieuwe maaibeurt de kleuring alleen voor de zones die die maaibeurt echt gaat maaien** —
  of hij nu uit de Toolkit, de officiële app of een schema komt. Maai de voortuin en de achtertuin
  blijft precies zoals je hem achterliet. Vóór v1.47 wiste elke maaibeurt de hele kaart van die maaier.
- **De kruisende ronde van kruismaaien krijgt zijn eigen kleur** (standaard oranje), bovenop de
  eerste ronde, zodat een baan die hij nog niet heeft bereikt eronder nog steeds als gemaaid zichtbaar is en opvalt.
  De kleur en de doorzichtigheid stel je in naast het selectievakje **Kruismaaien** — zie
  [Maai-instellingen](Cutting-Settings-Explained-nl). Beide kleuren blijven na de maaibeurt op de kaart staan,
  ook na een annulering en een terugkeer naar het laadstation.
- Het **kleurvakje** naast de schakelaar is het live vierkantje met je gekozen kleur;
  klik erop om hem te veranderen. Je keuze wordt in alle browsers bewaard.
- De **🗑️-knop** wist de kleuring met de hand. Dat wissen is **definitief** — het komt later niet
  terug, ook niet na een herstart — tot je opnieuw maait.
- De schakelaar **uitzetten verbergt alleen** de kleuring. Het vastleggen gaat op de achtergrond gewoon door.
- Wordt **per maaier** bewaard en overleeft schuiven, zoomen, opnieuw verbinden, herstarts van de app en het wisselen
  van maaier.

**Maaibeurten gestart vanuit de officiële Lymow-app.** Als een maaibeurt vanuit de officiële app wordt gestart — of door
een schema dat daarin is ingesteld — vertelt de maaier de Toolkit nooit welke zones die maaibeurt gaat bestrijken; hij
meldt zones pas als hij ze afrondt. Maaibeurten die vanuit de Toolkit zijn gestart, hebben hier geen last van. In de praktijk: als een
vanuit de app gestarte maaibeurt halverwege wordt geannuleerd, kan de Toolkit niet zien bij welke zone die gedeeltelijke kleuring
hoort, dus wordt die gewist zodra de volgende maaibeurt begint, in plaats van bewaard. Zones die wel worden afgerond, worden
in beide gevallen correct vastgelegd.

### Markeren bij fout in detail 🧰

De schakelaar **📍 Markeren bij fout** plaatst een gekleurde, aantikbare **markering op de kaart op exact de plek waar een maaier op een fout stuitte** — zo loopt u rechtstreeks naar de probleemplek op uw gazon in plaats van te raden waar een fout optrad.

- Open de bijbehorende **⚙️** en kies de **fout- of waarschuwingscodes** die u interesseren (bijvoorbeeld *E44 — Bumper geblokkeerd*). De lijst is dezelfde foutcatalogus die de maaier meldt, dus hij wijkt nooit af. Druk op **＋** om een code toe te voegen, op **✕** om er een te verwijderen en daarna op **Opslaan**.
- De codes en de markeringskleur zijn **globaal — ze gelden voor elke maaier**. Dit is de Vlootmodus: de fouten van elke maaier verschijnen **live** op de ene gedeelde kaart, en elke markering is **gelabeld met de maaier** die haar veroorzaakte (beweeg de muis over een markering, of tik erop, om te zien welke), zodat overlappende markeringen nooit dubbelzinnig zijn.
- Alleen fouten die optreden **nadat u de overlay inschakelt** worden gemarkeerd — er is geen terugwerkende markering van oudere fouten. Uitschakelen en weer inschakelen laat de teller opnieuw beginnen.
- Als een maaier op het moment dat de fout optreedt **geen actieve satellietfix heeft** — inactief, aan het dock of net op het moment dat hij stopte —, gebruikt de markering de **laatst bekende positie** van die maaier en wordt zij als **bij benadering** aangeduid (een stippellijn en een `~` op het label). Zij verzint nooit een positie.
- Elke gemarkeerde fout wordt ook naar het **Gebeurtenislogboek** geschreven met de breedte- en lengtegraad, zodat de markeringen **na een herlaadbeurt terugkomen**.
- Eén **markeringskleur** voor alle fouten, ingesteld in de ⚙️ net als de andere kaartkleuren, en opgeslagen over browsers heen. Tik op een markering voor de maaier, de code, de tijd en de exacte positie.

### De kaart onthoudt waar je gebleven was *(v1.47)*

Je schuif- en zoomstand worden **per maaier** bewaard, dus als je de Toolkit opent, sta je weer waar je was
in plaats van uitgezoomd op de hele tuin. De **🔄️-knop**, direct onder de knop voor volledig scherm,
zet de weergave weer terug op de hele tuin.

### Voorbeeld van de maaihoek ✔️

Als je meerdere zones tegelijk selecteert, tekenen de voorbeelden van de maaihoek en van kruismaaien **de eigen
hoek van elke zone** in plaats van één gedeelde hoek op alle zones te forceren — zodat een voorbeeld van een
schaakbordpatroon over meerdere zones echt klopt.

### Zones kiezen om te maaien ✅

Tik op zones op de kaart om ze te selecteren.

- **Geen kunstmatige beperkingen.** De Toolkit laat je **elke** zone selecteren en maaien — ook zones
  verspreid over meer dan één kaart, en zones die je net in de officiële app hebt samengevoegd en die nog geen
  naam hebben. Hij maakt zones niet grijs en blokkeert ze niet als „onbereikbaar”. Een zone is te maaien zodra
  de **maaier** hem heeft ingeschakeld, en dat is dezelfde regel die de officiële app gebruikt. Als de maaier
  echt ergens niet kan komen, meldt *hij* „Zone niet bereikbaar” — dat oordeel ligt bij de
  Lymow-firmware, niet bij de Toolkit.
- **Een zone hernoemen — zonder Bluetooth.** Selecteer één zone en druk op **Hernoemen…**. De nieuwe naam
  gaat via de cloud naar de maaier (hetzelfde kanaal dat de officiële app gebruikt), en de Toolkit
  **leest de kaart terug** om te bevestigen dat hij is toegepast voordat hij „klaar” zegt. Handig om een net
  samengevoegde zone een naam te geven. De nieuwe naam verschijnt ook in de officiële app.

Meer: **[Kaarten, zones en back-ups](Maps-Zones-and-Backups-nl)**.

## Zwevende bedieningsbalk 🧰 — hiermee beweegt de echte maaier

Drie grote knoppen die onderaan het scherm vastzitten, zodat ze blijven staan terwijl je scrolt:

- **Maaien / Pauzeren / Hervatten** — één knop die de toestand van de maaier volgt. Als een maaibeurt **halverwege is
  afgebroken** — hij ging terug om op te laden, of zijn eigen terugkeer-bij-fout bracht hem naar huis — staat hier
  **Hervatten**, niet Maaien starten, omdat de taak nog niet af is. (Maaien starten zou daar een
  gloednieuwe maaibeurt beginnen en de rest van de beurt weggooien.) Terwijl de maaier **naar het laadstation rijdt**
  is de enige keuze **Pauzeren**.
- **🏠 Laadstation** — stuurt hem naar huis, met de keuze *opladen & hervatten* of *laadstation & annuleren*. De knop
  verandert automatisch in **⚠ Storing wissen** als de maaier een fout heeft, zodat je die
  vanaf dezelfde plek kunt wissen.
- **Taak annuleren** — stopt de maaibeurt waar hij is, zonder naar het laadstation te gaan. De knop blijft beschikbaar voor een
  onafgemaakte maaibeurt die op het laadstation staat, zodat je die kunt weggooien in plaats van hervatten.

Een onafgemaakte maaibeurt wordt ook getoond als **Maaibeurt in de wacht**, met hoe ver hij is gekomen, in plaats van het resultaat
van de vorige maaibeurt.

**Meldingen op deze pagina gaan alleen over fouten** — fouten en waarschuwingen van de maaier, en de pogingen van de Toolkit
om ze te wissen en door te gaan. Routinegebeurtenissen (maaibeurt gestart, op het laadstation, instellingen weggeschreven) gaan
naar het **[Gebeurtenislogboek](Advanced-Data-Tab-nl)** zonder je te storen.

Elke actie die ertoe doet (Starten, Annuleren, Laadstation) vraagt eerst om een korte bevestiging, en
bevestigingen verschijnen **midden op het scherm**, zodat ze nergens achter kunnen verdwijnen.

## Maai-instellingen ✂️

De knop **Maai-instellingen** op de kaart opent alles over *hoe* er gemaaid wordt — hoogte,
snelheid, baanafstand, messnelheid, patroon, hoek, maaivolgorde, randrondes, gedrag bij obstakels —
met een live voorbeeld van de maaibanen terwijl je aan de schuifregelaars sleept. Eén knop **Alle instellingen opslaan**
bewaart alles, en de maaier gebruikt het vanaf je volgende maaibeurt.

Er is één regel die bepaalt of een instelling voor specifieke zones of voor alles wordt opgeslagen, en
die is de moeite waard om te begrijpen voordat je iets verandert:

👉 **[Maai-instellingen uitgelegd](Cutting-Settings-Explained-nl)**

## Multi-pass-maaibeurt (inhalen) ⧉ 🧰

Voor hoog of verwilderd gras: maai de gekozen zones **meerdere keren in één run**, elke beurt op
zijn **eigen maaihoogte**, zodat je het gras stap voor stap omlaag brengt in plaats van het te scalperen.

- Zet **⧉ Multi-pass (inhalen)** aan onder de kaartknoppen.
- Sleep **Aantal beurten** (1–9) — er verschijnen evenveel maaihoogtebalken, één per beurt.
- Vink eventueel **Elke beurt onder een andere hoek maaien** aan voor een mooier kruiselings resultaat.
- **Rand (omtrek)** bepaalt wanneer de rand wordt gemaaid: **Elke beurt** (standaard),
  **Alleen eerste beurt** of **Alleen laatste beurt**.
- Elke beurt kan ook zijn eigen **baanafstand**, **maaisnelheid**, **messnelheid** en
  **patroon** hebben — niet alleen de hoogte. Elke beurt wordt op de maaier ingesteld en bevestigd voordat hij begint
  te maaien, en als een beurt niet ingesteld kan worden, **stopt de run en vertelt hij welke instelling mislukte**
  in plaats van te maaien met de instellingen van de vorige beurt.
- Druk op **Maaien starten**. Het draait **op je computer** — je kunt de pagina sluiten. De voortgangskaart
  toont **Beurt X/N** en het totale percentage.
- **Hij rijdt tussen de beurten niet naar huis.** Normaal keert de maaier terug naar het laadstation zodra een maaibeurt
  klaar is; tussen twee beurten maait die rit niets, dus de Toolkit pakt de volgende beurt op vanaf de plek waar
  de maaier staat. Als de accu echt bijna leeg is, mag hij zoals gewoonlijk gaan opladen.
- Je opgeslagen maaihoogte en hoek worden **automatisch teruggezet** wanneer de run klaar is of wordt
  geannuleerd.

## Meerdere kaarten gebruiken 🧩 🧰

Leg de zones van een andere opgeslagen kaart over de huidige heen, tik zones op **beide** kaarten aan in de
volgorde die je wilt, en maai ze allemaal in één run. Beide kaarten moeten hetzelfde laadstation en RTK-basisstation gebruiken,
zodat ze op elkaar passen. De officiële app kan helemaal niet over meerdere kaarten heen maaien.
Zie **[Kaarten, zones en back-ups](Maps-Zones-and-Backups-nl)**.

## Veiligheid met meerdere maaiers 🔒 🧰

Heb je meer dan één maaier, dan wordt de kaart van elke maaier apart gehouden. Bij het wisselen van maaier zie je
**„Huidige kaart van deze maaier laden…”** totdat de eigen live kaart van die maaier is binnengekomen, zodat een
commando nooit tegen de kaart van een andere maaier kan worden verstuurd — iets waardoor een robot zijn
positie zou kunnen kwijtraken.

## Afronding, geschiedenis en meldingen 🧰

- **Nauwkeurige afronding.** Als een maaibeurt eindigt, leest de Toolkit het **eigen eindverslag van de
  maaier** — zodat je het exacte percentage krijgt en of hij **Voltooid** of
  **Geannuleerd** is, geen schatting. Elke afgeronde maaibeurt (percentage, oppervlakte, looptijd) wordt opgeslagen in
  je geschiedenis.
- **Meldingen** op het moment dat de maaier begint te maaien, pauzeert, hervat, terug naar het
  laadstation gaat of begint op te laden — plus de eigen meldingen van de maaier, zoals regen gedetecteerd → terug naar het
  laadstation, laadproblemen en nieuwe firmware beschikbaar.

## Live diagnose 🧰

Onder de kaart: **motor- en messtatus** (oververhitting, blokkering/weerstand, overstroom, vastgelopen,
optillen/kanteling) in gewone taal, plus **RTK/GPS**- en **netwerk/mobiele** uitlezingen. De volledige set
staat in **[Geavanceerde gegevens](Advanced-Data-Tab-nl)**.
