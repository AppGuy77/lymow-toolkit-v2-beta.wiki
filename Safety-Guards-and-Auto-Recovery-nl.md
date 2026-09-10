🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Veiligheidsbewakingen en automatisch herstel

🧰 **Alleen in de Toolkit.** Dit draait op de achtergrond, houdt zowel de **status** van de maaier als zijn
**fout- en waarschuwingscodes** in de gaten en grijpt automatisch in — de maaibeurt pauzeren als de
omstandigheden slecht worden, en storingen wissen en hervatten als het de alledaagse valse alarmen zijn.

Je stelt het allemaal in onder **[Instellingen](Settings-Tab-nl)**. Elke optie heeft een **?**-hover die hem
in gewone taal uitlegt, en elk onderdeel kan onafhankelijk aan of uit worden gezet.

> ### ⚠️ Lees dit voordat je erop vertrouwt
> - **Het werkt alleen zolang de Toolkit draait.** Daarom is de altijd-aan achtergrondservice
>   zo belangrijk. Toolkit uit = geen bewakingen.
> - **Het is geen vervanging voor toezicht.** Niets hier maakt de maaier veilig genoeg om
>   achter te laten bij mensen, huisdieren of handen. Zie **[Veiligheid en disclaimer](Safety-and-Disclaimer-nl)**.
> - **De eigen firmware van de maaier heeft nog altijd het laatste woord.** Hij weigert te rijden zolang een echt
>   gevaar — zoals opgetild of gekanteld zijn — aanhoudt, wat de Toolkit ook vraagt. En dat
>   is precies zoals het hoort.

---

## Elke storing heeft zijn eigen herstartinstelling

*(v1.46)* Onder **Instellingen → Waarschuwingen & fouten** zijn de fouten en waarschuwingen die de maaier kan melden
gegroepeerd naar het deel van de machine waar ze vandaan komen — **Messen & maaien, Aandrijving & wielen, Vast /
slippen / obstakels, Laadstation / opladen / accu, Navigatie & pad, Sensoren & camera, Intern**.
Open een categorie om te zien wat elke storing betekent en kies twee dingen: of de Toolkit de maaibeurt
ervoor herstart, en **hoe vaak**.

Zo kan een bumpertik een dozijn keer opnieuw geprobeerd worden terwijl een dode camera helemaal niet opnieuw geprobeerd wordt. Vóór
v1.46 gold voor alle storingen tegelijk één schakelaar en één vakje „max. herstartpogingen”.

**Een storing die UIT staat wordt niet genegeerd.** De maaier stopt nog steeds, je wordt nog steeds gewaarschuwd en hij
komt nog steeds in het Gebeurtenislogboek. De Toolkit herstart hem alleen niet voor je — precies zoals de
maaier zich gedraagt zonder de Toolkit.

### Standaard aan

De blokkades en haperingen waarbij ter plekke herstarten echt werkt: **Maaier zit vast (#21, #66), Mes
geblokkeerd (#45), Bumper geblokkeerd (#44), Slippen (#19, #84), Slipt in de doorgang (#83), Obstakel
in doorgang (#74, #75), Obstakel op de rand (#76, #77), Maaier maakt zich los (W#24), Wielslip (W#30), Mes
zit vast (W#32), Mes: te hoge stroom (W#12)**, en de eigen status „vast — aan het losmaken” van de maaier.

Al het andere staat **uit** totdat je het aanzet.

### Storingen waar je altijd zelf bij moet zijn

**Opgetild, heffen geblokkeerd, onveilige afgrond, te schuin en buiten de grens.** Zolang een van deze actief is,
stuurt de Toolkit de maaier **helemaal niets** — hij wist de fout niet en herstart hem niet.
De firmware is met een reden gestopt, en een opgetilde maaier die herstart betekent draaiende messen waar handen
zijn. Ze staan niet in de categorieën, omdat er niets aan in te stellen is.

### Hoe een herstart werkt

De Toolkit **wist de fout**, wacht je aftelling **Wachttijd voor herstart** af, stuurt **Hervatten** en
herhaalt dat tot het eigen aantal van die storing voordat hij opgeeft en je waarschuwt. Meldingen noemen de echte storing —
bijv. *„Camerasignaal weg (#32)”*.

Een herstart kan een echte storing niet wegtoveren. Als de oorzaak er nog is, stopt de maaier gewoon opnieuw —
daar is het aantal pogingen voor.

**Het hervatten wordt bevestigd, niet aangenomen** (v1.45.0). De opdracht sturen en succes melden is
niet hetzelfde als een maaier die rijdt — vóór v1.45.0 deed de Toolkit het eerste, en na een
omhooggezet maaidek kwam maar ongeveer één op de vier maaiers echt weer op gang. Hij kijkt nu naar de
eigen status van de maaier en **blijft opnieuw sturen tot de maaier echt aan het werk is**, en legt daarna de
uitkomst vast in het gebeurtenislogboek: **`resume_confirmed`** met het aantal pogingen dat het kostte, of
**`resume_not_confirmed`** met de toestand waarin de maaier blijft hangen. Als je maaier niet herstart, is
die tweede regel waar je naar moet zoeken — en de moeite waard om mee te sturen als je het meldt.

### Wat er in v1.46 is verplaatst

Deze hadden hun eigen vakjes en zijn nu de instelling op de rij van hun eigen storing. Je bestaande keuzes
zijn meegenomen.

| Was | Nu |
|---|---|
| Meswaarschuwingen meenemen in de bewaking | De rijen W#11 / W#12 / W#13 / W#32 onder **Messen & maaien** |
| Bumperblokkade (E44) automatisch wissen + Max. E44-wispogingen | De rij **Bumper geblokkeerd (#44)** onder Obstakels & bumper |
| Max. herstartpogingen (één limiet voor alles) | Het eigen aantal van elke storing |
| Bij lage accu (#31) terug naar het laadstation | De rij **Accu bijna leeg (#31)** — hij gaat terug om op te laden, dus die heeft geen aantal pogingen |

**Motor oververhit (#2)** en **Mes: te heet (W#11)** werden vóór v1.46 net als al het andere opnieuw geprobeerd
en wachten nu op jou, tenzij je ze aanzet.

### Herstel na RTK-storing

De eigen RTK- en positionerings-**fouten** van de firmware zijn nu gewone rijen in de foutenlijst, onder **RTK & positionering**, die opnieuw worden gestart tenzij je ze uitsluit — er is geen aparte schakelaar meer op het tabblad Kaart. Wat er bijzonder aan is verandert niet: een slechte fix is een **toestand, geen gebeurtenis**, dus er een wissen terwijl de fix nog slecht is roept hem alleen opnieuw op. De Toolkit wacht daarom tot de fix terug is en **terug blijft** voor elke poging, en een uitgestelde poging kost niets. Dat is iets anders dan de precisie- en verbindingsbewakers hieronder — die letten op de gemeten kwaliteit en wachten tot die zich **herstelt**, zonder te tellen.

## 🛟 Maaidek omhoog om los te komen

Een maaier die vastloopt in hoog gras meldt meestal een **geblokkeerd mes**; een die op het terrein aan de grond zit
meldt **vast** of **wielslip**. In beide gevallen is het maaidek optillen normaal gesproken alles wat nodig is
om hem eruit te laten rijden.

Met dit aan wordt het herstel: **fout wissen → maaidek naar de hoogste stand → hervatten**.
Daarna gaat het dek terug naar je normale hoogte zodra de maaier zo lang **schoon** heeft gemaaid als jij
instelt — elke nieuwe storing zet die klok opnieuw op nul, zodat het dek nooit meteen weer zakt in de plek
die hem blokkeerde.

| Instelling | |
|---|---|
| **Maaidek omhoog om los te komen** | Aan/uit — **standaard uit**, omdat het de maaihoogte op je gazon verandert |
| **Pogingen maaidek omhoog** | 1–5, standaard **2** |
| **Terug naar normale hoogte na** | Seconden schoon maaien, standaard **90** |

- Wordt **alleen** gebruikt bij blokkade-, vast- en slipstoringen. Een bumper-, accu-, GPS- of camerastoring zet het dek nooit
  omhoog — een hoger dek lost geen van die dingen op.
- **Met opzet begrensd.** Zodra je pogingen op zijn, stopt de Toolkit, laat hij de maaier gepauzeerd staan en
  waarschuwt hij je. Een mes dat echt geblokkeerd zit, of een maaier die zelfs op de hoogste stand echt vastzit, mag
  niet eindeloos opnieuw geprobeerd worden.
- De hoogte wordt **altijd teruggezet** — ook als de maaibeurt eindigt, je annuleert of de Toolkit midden in de
  redding herstart. Het dek blijft nooit omhoog staan.
- Elke keer omhoog en terug komt in het **Gebeurtenislogboek**, met de hoogtes en het pogingnummer.

## Mesweerstand — blokkade, vast, te hoge stroom, te heet

Betrapt een mes dat het zwaar heeft of stilstaat, **ook als de maaier nog steeds meldt dat hij „aan het maaien” is**.
Het pauzeert de maaier en herstelt met dezelfde instellingen als hierboven.

Dit is degene die een mesmotor ervoor behoedt zichzelf te koken in nat, dik gras.

## Bumperblokkade (fout 44 / „E44”)

Het meest voorkomende **valse alarm** op deze machines. Als het aanstaat, **wist de Toolkit het en
hervat hij**, met elke paar seconden een nieuwe poging — jij bepaalt hoeveel pogingen, of onbeperkt.

Sinds v1.45.0 wacht hij eerst **Wachttijd voor herstart (seconden)** af, net als bij elke andere storing. Vroeger
wiste hij meteen, wat je daar ook had ingesteld, waardoor de instelling kapot leek.

## Vast / weerstand („Aan het losmaken”)

'Vast – werkt zich los' is de **eigen manoeuvre** van de maaier: hij is ergens tegenaan gereden, rijdt achteruit, draait en probeert opnieuw — meestal binnen seconden los. **Maaier stoppen als hij weerstand voelt** geeft hem eerst **30 seconden** om zichzelf los te werken, zoals de officiële app doet, en pauzeert alleen als hij daarna nog vastzit. Elke versie vóór v2.2.3 pauzeerde hem op het moment dat die toestand verscheen. Een mesblokkeringscode (een vastgelopen mes) wordt nog steeds direct afgehandeld. Of hij daarna opnieuw start bepaalt de rij 'Maaier vast – probeert zich los te werken' onder Vast, slippen & obstakels.

Het gebeurtenislogboek legt het moment vast waarop het begint: **Maaier voelde weerstand — hij mag zichzelf bevrijden**. Zie je dat meerdere keren per dag op één plek, dan zit daar een obstakel of een rand waar de maaier steeds achter blijft haken.

## 🛰 RTK-nauwkeurigheidsbewaking

Pauzeert de maaibeurt als de **positiekwaliteit verslechtert** — slecht zicht op de hemel, een wegdrijvende fix — en hervat
als die herstelt, zodat hij niet maait terwijl hij niet zeker weet waar hij is.

De beveiliging werkt op zichzelf: er hoeft niets in Instellingen aan te staan. Jij kiest de triggers:

- een schuifregelaar **„slechter dan”** voor de nauwkeurigheid
- **pauzeren bij Float**-fix (de Float-meting van de maaier, ongeveer 40 cm)
- **pauzeren bij Geen fix** (helemaal geen satellietfix, of alleen kale gps op meters nauwkeurig). Beoordeeld uit twee metingen: de positioneringsvlag van de maaier en de eigen status van de RTK-ontvanger, die de bewaking elke paar seconden opvraagt — een verse Fixed- of Float-melding van de ontvanger telt als fix, want de vlag alleen toont na elk vertrek van het dock 5 tot 30 seconden Alleen gps terwijl de ontvanger met centimeterprecisie op Fixed blijft (v2.2.2)

De twee extra regels zijn grijs tot de beveiliging zelf aan staat — een optie is nooit in te schakelen zonder de
schakelaar die ze nodig heeft, en een tik op een grijze optie noemt die schakelaar. Het venster laat live zien wat de
beveiliging ziet en zou doen, elke pauze wordt bevestigd door de eigen Gepauzeerd-status van de maaier, en een pauze
die de beveiliging tegenhield (binnen de overslastraal, tijdens het aankoppelen) of niet kon bevestigen, komt in het
gebeurtenislog.

Drempels kunnen **per zone of doorgang** worden ingesteld — streng naast een weg, soepel in het open veld —
met een **uitzonderingsstraal rond het laadstation** waar de controle wordt overgeslagen (de fix is normaal gesproken slecht
vlak bij het laadstation, en zonder die uitzondering zou de maaier nooit kunnen vertrekken). Zie
**[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)**.

Elke pauze en hervatting wordt **gelogd met de locatie en de nauwkeurigheid** van dat moment.

## 📡 RTK-verbindingsbewaking

Een **aparte, onafhankelijke** bewaking die de maaibeurt pauzeert zodra de **radioverbinding tussen het
RTK-basisstation en de maaier wegvalt**.

Dit is de storing waarbij een maaier geen correcties meer ontvangt en **buiten de grens drijft**,
en het is een ander probleem dan een slechte satellietfix — daarom is het een andere bewaking.

- Hij **pauzeert ter plekke**, wacht en **hervat automatisch** zodra de verbinding stabiel terug is.
- Hij gaat bewust **niet automatisch naar het laadstation**, omdat ook daarvoor de verbinding nodig is.
- Optioneel: *ook pauzeren als de verbinding alleen zwak is*, niet pas als hij helemaal wegvalt.
- **Per zone en per doorgang:** dode plekken van LoRa volgen het terrein, en op veel daarvan navigeert de maaier
  prima op zijn camera — dus elke zone of doorgang kan worden ingesteld op **Normaal pauzeren**, **Alleen bij
  volledige uitval** (een zwakke verbinding daar negeren) of **Hier nooit pauzeren**. Waar ze overlappen wint de
  strengste, en een instelling per zone kan alleen maar soepeler zijn dan je globale instelling.
- **Bij het laadstation overslaan:** een laadstation in een garage of schuur is een permanente dode plek; je kunt de
  bewaking opdragen de maaier binnen een ingestelde afstand ervan met rust te laten, zodat hij niet steeds strandt op de
  ene plek waar hij juist weg moet kunnen rijden.

Beide stel je in via 📡 **Verbindingskaart ⚙️** op de kaart — zie
**[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)**.

Gebruik hem samen met de nauwkeurigheidsbewaking, alleen, of geen van beide — ze werken samen, dus ze zitten
elkaar nooit in de weg over wanneer er hervat wordt. Elke pauze en hervatting wordt gelogd met de locatie en
de verbindingswaarden.

## Lage accu (#31) → terug naar het laadstation

Een lage-accufout stuurt de maaier naar het laadstation om **op te laden en daarna automatisch te hervatten**, in plaats van hem
ergens in de tuin te laten stranden.

---

## 🏠 De eigen „terug naar het laadstation bij een fout” van de maaier

Je maaier heeft zijn **eigen** instelling die hem naar huis stuurt zodra hij op welke fout dan ook stuit. Het is dezelfde
instelling als in de officiële Lymow-app, en de Toolkit toont en zet hem nu ook (**Instellingen → Veiligheid**),
zodat de twee nooit van elkaar kunnen afwijken.

**Hij overrulet het automatisch hervatten, en hij wint altijd.** De maaier handelt binnen seconden na een fout, terwijl
het automatisch hervatten bewust wacht (standaard 15 seconden) voordat het wist en hervat. Met dit
aan is de gebruikelijke uitkomst dus een maaier die je **opladend op het laadstation aantreft met een onafgemaakte maaibeurt**, in plaats van
een die zichzelf weer op gang heeft gebracht.

- Laat het **aan** als je liever hebt dat een maaier in de problemen zichzelf veilig thuis parkeert.
- Zet het **uit** als je wilt dat het automatisch hervatten hem weer op gang brengt waar hij stopte.

Omdat de twee niet allebei kunnen werken, **zet het aanzetten van Automatische veiligheidspauze aan dit uit op de
maaier** — het wordt echt verstuurd, en de schakelaar wordt vergrendeld uit getoond, met de reden erbij. Vóór v1.45.0 zei de
Toolkit dat hij dat had gedaan maar stuurde hij nooit iets, zodat de maaier zichzelf naar huis bleef rijden terwijl
het scherm iets anders zei.

Hoe dan ook legt de Toolkit de overdracht vast in het gebeurtenislogboek.

**Of hij de maaier daarna weer naar buiten stuurt, is jouw beslissing, niet die van de Toolkit.** Vanaf v1.46.2 wordt een
onafgemaakte maaibeurt na het opladen alleen hervat als **Automatisch opladen & hervatten aan** is ingeschakeld
(**Instellingen → Automatisch bijladen**, opgeslagen op de maaier) — en hij vertrekt bij **jouw** niveau van „Hervatten na
opladen tot”. Staat die instelling uit, dan blijft de maaibeurt geparkeerd totdat je hem zelf hervat.

**Naar het laadstation sturen is een opdracht.** Als je de maaier met de knop Laadstation naar huis stuurt, blijft hij thuis, ook
met automatisch opladen & hervatten aan. Alleen **Hervatten**, of een nieuwe maaibeurt starten, stuurt hem weer
naar buiten. Vóór v1.46.2 kon de Toolkit hem na het opladen uit zichzelf weer naar buiten sturen — ook
als je hem bewust naar het laadstation had gestuurd, om hem uit de regen te halen.

## 📡 Zwak RTK-signaal (#15)

Een zwak RTK-signaal is een **toestand, geen eenmalige gebeurtenis**. De storing wissen terwijl het signaal nog
zwak is, roept hem gewoon opnieuw op, dus vanaf v1.46.2 **wacht het herstel tot de fix terug is en terug blijft**
voordat het wist. Pogingen die tijdens het wachten worden vastgehouden **tellen niet mee voor je pogingenlimiet**, dus een
maaier die onder een boom een paar minuten zijn fix kwijtraakt, wordt niet na drie pogingen afgeschreven.

De schakelaar en het aantal pogingen hiervoor staan bij de andere RTK-bedieningen, onder **Nauwkeurigheidskaart** op de Kaart — niet
in de lijst Waarschuwingen & fouten.

## Wat er wordt gelogd

Elke veiligheidspauze, automatische hervatting en nieuwe poging gaat naar het **Gebeurtenislogboek** onder
**[Geavanceerde gegevens](Advanced-Data-Tab-nl)**, met een tijdstempel, de locatie en de meetwaarden die
hem veroorzaakten. Veiligheidsacties worden **altijd** gelogd, ook als je de algemene
stroom van fouten/waarschuwingen hebt uitgezet.

**Het logboek wordt op schijf bewaard.** Het overleeft herstarts, updates en het sluiten van de browser — dus „wat deed
de Toolkit om 3 uur 's nachts?” is een vraag die je de volgende ochtend echt kunt beantwoorden.

**📋 Kopiëren** bij dat logboek is wat je bij een bugmelding voegt.

## Aanbevolen beginconfiguratie

| Bewaking | Aanbevolen |
|---|---|
| Bumperblokkade (E44) automatisch wissen | **Aan** — het is bijna altijd een vals alarm |
| Fout-herstarts | Alles wordt nu standaard opnieuw gestart — zet de fouten **uit** die je liever zelf bekijkt, en houd de globale **Pogingen** bescheiden (een handvol, geen tientallen) |
| Mesweerstand | **Aan** |
| RTK-nauwkeurigheidsbewaking | **Aan**, globaal soepel, streng in zones bij wegen of steile randen |
| RTK-verbindingsbewaking | **Aan** als je maaier ooit midden in een maaibeurt offline is gegaan — en zonder daarna de specifieke dode plekken uit die je op de Verbindingskaart hebt bevestigd |
| Lage accu → laadstation | **Aan** |
| Maaidek omhoog om los te komen | **Aan** als je hoog of oneffen terrein maait — 2 pogingen, 90 s terug |

Begin voorzichtig en kijk na een week in het **Gebeurtenislogboek**. Als een bewaking voortdurend
pauzeert, is de bewaking niet het probleem — hij vertelt je iets echts over die plek.

---

## ⚠️ Help dit beter te maken

Storingsherstel heeft **feedback uit de praktijk** nodig — er bestaan meer foutcodes dan één
gazon ooit zal opleveren. Als je maaier een code geeft en de Toolkit het goed afhandelt, of
juist slecht, laat het dan weten:

- **Welke code** het was (het Gebeurtenislogboek noemt hem)
- **Wat er gebeurde** — herstelde hij, bleef hij in een lus hangen, of gaf hij op?
- **Wat je had verwacht**

Plaats het in de [Facebook-groep](https://www.facebook.com/share/g/1Jc7YfPStf/) of open een
[issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose). Zo wordt de
herstellogica echt beter.
