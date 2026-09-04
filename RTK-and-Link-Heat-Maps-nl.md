🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# RTK- en verbindingskaarten

Twee onafhankelijke heat-overlays op de kaart, elk met zijn eigen ⚙️-instellingen. Toon er één, allebei of
geen van beide. Ze zijn 🧰 alleen in de Toolkit, ze worden opgebouwd uit **elke maaibeurt die je doet**, en ze kosten
**geen extra cloudverkeer** — de gegevens stromen toch al binnen.

Ze beantwoorden twee verschillende vragen, en weten welke welke is scheelt een hoop giswerk.

## Eerst: de twee dingen die mis kunnen gaan

Je maaier bepaalt zijn positie met **RTK-GPS**: hij ontvangt satellietsignalen *én* een correctiestroom
van je **RTK-basisstation**, verzonden via een **LoRa-radioverbinding**. Allebei moeten ze werken.

| Overlay | Vraag die hij beantwoordt | Typische oorzaak van een slechte plek |
|---|---|---|
| 🛰 **Nauwkeurigheidskaart** | *Ziet de maaier hier genoeg van de hemel?* | Bomen, gebouwen, schuttingen, signaal dat tegen muren weerkaatst |
| 📡 **Verbindingskaart** | *Hoort de maaier hier het basisstation nog?* | Afstand, terrein, een muur of helling tussen basisstation en maaier |

**Een maaier die buiten zijn grenzen gaat dwalen heeft meestal een verbindingsprobleem, geen nauwkeurigheidsprobleem.** Als
de radioverbinding wegvalt, komen er geen correcties meer binnen en gaat de positie drijven.

## 🛰 Nauwkeurigheidskaart

Een gekleurd raster dat laat zien hoe goed de **satelliet-positiefix (RTK)** overal op je terrein is —
scherp / verminderd / slecht.

Gebruik hem om:

- **Je RTK-basisstation te plaatsen.** Verplaats het, maai, vergelijk. Dit is de snelste manier om een écht
  betere plek te vinden in plaats van te gokken.
- **Probleemhoeken te vinden** — dat ene perk onder de bomen waar hij altijd zenuwachtig wordt.
- **Te bepalen waar je limieten losser of strenger maakt** (hieronder).

## 📡 Verbindingskaart

Hoe gezond de **radioverbinding tussen basisstation en maaier** op elke plek is. Dit is de kaart die
**dode zones zonder verbinding** vindt, en de echte **bereik- en terreingrenzen** van je opstelling.

Als een verre hoek hier steevast rood is, helpt geen enkele GPS-afstelling — de maaier hoort daar
zijn basisstation niet. Zet het basisstation hoger of centraler, of accepteer dat die hoek een andere
aanpak nodig heeft.

## Hoe je ze leest

- Beide wegen **recente beurten zwaarder mee**, dus een **hardnekkige** dode zone springt er duidelijk uit
  terwijl een eenmalige dip wegtrekt. Dat is bewust — zo kan één slechte middag de kaart niet
  blijvend bevlekken.
- **Beweeg ergens overheen** om de exacte cijfers van die plek te lezen.
- **Kies je eigen kleuren** voor elke band uit een palet — geen hexcodes typen.
- Ze kleuren alleen **waar de maaier daadwerkelijk gereden heeft**. Lege plekken betekenen nog geen gegevens, niet
  goede gegevens.

## 📡 Automatisch uitvallogboek 🧰

Als je maaier **willekeurig de RTK-verbinding verliest en offline gaat** — en minuten later weer terugkomt,
soms nadat hij buiten zijn grenzen heeft gedwaald — dan betrapt dit het voor je.

De Toolkit legt **elke uitval en elk herstel vanzelf vast**, met:

- een **tijdstempel**
- de **locatie** waar het gebeurde
- de **verbindingswaarden** op dat moment

Zo wordt een zeldzame, willekeurige uitval vastgelegd **zonder dat jij voor een diagnosescherm hoeft te zitten
wachten tot het gebeurt**. Je leest het in de **Verbindingskaart ⚙️**.

Dit is veruit het nuttigste om mee te sturen als je een probleem van het type "mijn maaier gaat steeds offline"
meldt.

## 🛰 RTK-nauwkeurigheidslimieten per zone 🧰

Je kunt instellen **hoe nauwkeurig de GPS-fix moet zijn voordat de Toolkit de maaier pauzeert** — en dat
**apart per zone of doorgang**.

Waarom dat belangrijk is: één globale drempel dwingt tot een onmogelijke keuze als je terrein gemengd is.
Streng genoeg voor de strook langs de weg betekent dat de maaier in het open veld constant stopt;
los genoeg voor het veld betekent geen echte bescherming waar het erop aankomt.

Dus:

- **Losser** in wijd open gebied waar een moment van afdrijven geen kwaad kan.
- **Strenger** bij een weg, een steile rand, een vijver of een bloemperk.
- Waar zones **overlappen**, geldt de **strengste** limiet.
- Er is een **straal rond het laadstation waar de controle wordt overgeslagen**, omdat de fix vlak bij het
  laadstation normaal gesproken slecht is — zonder die tolerantiezone zou de bewaking de maaier nooit laten
  vertrekken.

**Zo stel je er een in:** selecteer **eerst** de zones of doorgangen op de kaart, open dan de ⚙️, stel de
waarde in en druk op **Limiet opslaan voor geselecteerde**. Opgeslagen items tonen een 📍-badge als je er op de
kaart overheen beweegt. **Overschrijving wissen voor geselecteerde** zet ze terug op de globale limiet. Als er niets geselecteerd is,
*is* de waarde die je instelt de globale limiet.

### De getallen instellen

De limiet en de straal rond het laadstation gebruiken **▼ ▲-knoppen met een vak waarin je kunt typen**, geen schuifregelaar. Houd een
knop ingedrukt om snel te bewegen; de stapgrootte wordt fijner naarmate het getal kleiner is, dus 0,05 m is net zo makkelijk
te raken als 87 m — iets wat een schuifregelaar over het hele bereik nooit zou kunnen, zeker niet met een duim.

**Beide gaan tot 100 m.** Dat klinkt absurd voor een gazon, en voor een gazon is het dat ook. Het bestaat voor laadstations
in een garage, een schuur of weggestopt achter het huis, waar de maaier *tientallen meters* onzekerheid
kan melden tot hij achteruit de open lucht in rijdt. Zo'n hoge limiet instellen komt in feite neer op
"hier niet bewaken" — wat precies goed is op een plek waar de maaier toch al op zijn camera navigeert.

> **Als je ergens een losse limiet hebt ingesteld en hij toch pauzeert**, controleer dan of je op v1.39 of
> nieuwer zit. Daarvóór liet een heel slechte meting de Toolkit het grootste deel van je terrein tegelijk in aanmerking nemen
> en vervolgens de strengste limiet toepassen die hij waar dan ook vond — zodat de losse limiet die je voor precies die
> plek had ingesteld nooit kon ingaan. Nu wint de limiet van de plek waar de maaier op dat moment echt is.

## 📡 Verbindingspauze (LoRa) per zone 🧰

Hetzelfde idee, toegepast op de **radioverbinding** — en voor de meeste mensen is dit de nuttigere van de twee.

Dode LoRa-plekken volgen het **terrein**, niet je gazon. Achter een schuurtje, onder aan een helling, voorbij een stenen
muur: daar valt de verbinding elke keer weer weg, en op veel van die plekken blijft de maaier
prima doorrijden op zijn camera. De maaibeurt daar stoppen is geen veiligheid, het is gewoon een
onderbreking. Maar twee zones verderop, naast een weg, is een weggevallen verbinding wél een echte reden om te stoppen.

Daarom kan elke zone en doorgang op een van drie gedragingen worden ingesteld:

| Gedrag | Wat er daar gebeurt |
|---|---|
| **Normaal pauzeren** (standaard) | Gebruikt je globale instelling van de verbindingsbewaking |
| **Alleen bij een volledige uitval** | Een echte uitval pauzeert nog steeds; een alleen maar *zwakke* verbinding wordt **hier** genegeerd |
| **Hier nooit pauzeren** | De verbindingsbewaking staat voor die plek helemaal uit |

- Selecteer zones/doorgangen op de kaart, open de 📡 **Verbindingskaart ⚙️**, kies het gedrag en druk op
  **Gedrag opslaan voor geselecteerde**. Opgeslagen plekken tonen een 📡-badge als je eroverheen beweegt.
- Waar de maaier in meer dan één tegelijk kan zijn, geldt de **strengste** keuze — een
  uitzondering overstemt nooit een strengere buur.
- Een instelling per zone kan alleen ooit *losser* zijn dan je globale, nooit strenger.
- **Bij het laadstation overslaan** werkt hier ook, om dezelfde reden als bij de nauwkeurigheidsbewaking: een laadstation in een
  gebouw is een permanente dode plek, en daar pauzeren laat de maaier stranden op de ene plek waar hij
  juist moet kunnen wegrijden.

> **Begin klein.** Zonder alleen de specifieke dode plek uit die je op de verbindingskaart hebt bevestigd — niet
> een hele helft van het terrein. De bewaking bestaat omdat een maaier die zijn correcties verliest buiten zijn grenzen
> kan drijven, en elke uitzondering is een plek waar dat niet gevangen wordt.

De bewakingen die hierop reageren — de maaibeurt pauzeren en hervatten — staan op de pagina
**[Veiligheidsbewakingen en automatisch herstel](Safety-Guards-and-Auto-Recovery-nl)**.

## Een praktische werkwijze

1. **Maai een week of twee gewoon normaal.** Laat beide heatmaps zich vullen.
2. **Kijk eerst naar de verbindingskaart.** Elk gebied dat steeds slecht is, is een probleem van de plaatsing van het basisstation
   of van het terrein — los dat op voordat je iets anders afstelt.
3. **Kijk daarna naar de nauwkeurigheidskaart.** Hardnekkig slechte plekken onder bomen of naast het huis zijn
   natuurkunde; plan eromheen.
4. **Stel nauwkeurigheidslimieten per zone in** — streng waar een fout duur is, los waar dat niet zo is.
5. **Zonder de bevestigde dode LoRa-plekken uit** — de plekken die de verbindingskaart elke keer rood toont, waar je
   weet dat de maaier gewoon doorgaat. Gebruik eerst *Alleen bij een volledige uitval*; grijp alleen naar *Hier nooit pauzeren*
   waar zelfs een volledige uitval geen problemen geeft.
6. **Zet de beveiligingen aan** in het ⚙️-venster van elke hittekaart, zodat de maaier echt pauzeert in plaats van
   blind te maaien. Elke beveiliging werkt op zichzelf — er hoeft niets in Instellingen aan te staan, en het
   venster laat live zien wat de beveiliging ziet en zou doen.
7. **Bekijk het uitvallogboek** na elk voorval van het type "hij ging weer offline".

## Gerelateerd

- Livecijfers en de RTK-recorder: **[Geavanceerde gegevens](Advanced-Data-Tab-nl)**
- Wat de maaibeurt pauzeert en hervat: **[Veiligheidsbewakingen](Safety-Guards-and-Auto-Recovery-nl)**


## 🛰 Float- en geen-fix-gebieden *(v1.46)*

Twee extra kleuren naast de drie nauwkeurigheidskleuren, die je samen aanzet met **Float-/Geen-fix-gebieden
tonen**. Ze beantwoorden een andere vraag dan de nauwkeurigheidskleuren: niet *hoe scherp was de fix*, maar
*was er überhaupt een bruikbare fix*.

- **Float-fix** — de maaier haalde daar maar een gedeeltelijke fix, ruwweg 40 cm in plaats van centimeters.
  Meestal bomen, een muur of een dak die zijn zicht op de hemel beperken.
- **Geen fix** — geen RTK-oplossing: of helemaal niets van de satellieten, of alleen gewone gps,
  op meters nauwkeurig — net zo onbruikbaar om tot aan een grens te maaien.

**Geen-fix-plekken werden vóór v1.46 nooit vastgelegd.** Ze hebben geen nauwkeurigheidsmeting om op te slaan, dus de
kaart liet ze gewoon vallen — waardoor juist het ene dat het meest de moeite waard was om te zien, ontbrak. Ze
worden nu vastgelegd, en ze hebben **geen** invloed op de gemiddelde en slechtste nauwkeurigheidscijfers in de
instellingen van de heatmap, omdat ze nooit nauwkeurigheid hebben gemeten.

De twee kleuren worden **bovenop** de nauwkeurigheidskleuren getekend, zodat een geen-fix-plek er nooit onder verborgen
blijft. Ze werken ook op zichzelf: zet de nauwkeurigheidskaart uit en laat deze aan, en alleen de Float- en
geen-fix-gebieden worden getoond.
