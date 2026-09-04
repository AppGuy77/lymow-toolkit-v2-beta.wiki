🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# RTK- og forbindelsesvarmekort

To uafhængige varmeoverlejringer på kortet, hver med sine egne ⚙️-indstillinger. Vis den ene, begge eller
ingen af dem. De findes kun i 🧰 Toolkittet, de bygges op af **hver eneste klipning, du kører**, og de bruger
**ingen ekstra skydata** — dataene strømmer allerede.

De besvarer to forskellige spørgsmål, og at vide, hvilket der er hvilket, sparer en masse gætteri.

## Først: de to ting, der kan gå galt

Din plæneklipper finder sin position med **RTK-GPS**: den modtager satellitsignaler *og* en korrektionsstrøm
fra din **RTK-basestation**, som sendes over en **LoRa-radioforbindelse**. Begge dele skal virke.

| Overlejring | Spørgsmålet den besvarer | Typisk årsag til en dårlig plet |
|---|---|---|
| 🛰 **Præcisionsvarmekort** | *Kan plæneklipperen se himlen godt nok her?* | Træer, bygninger, hegn, signaler der kastes tilbage fra vægge |
| 📡 **Forbindelsesvarmekort** | *Kan plæneklipperen stadig høre basestationen her?* | Afstand, terræn, en mur eller en skråning mellem basestation og plæneklipper |

**En plæneklipper, der vandrer uden for området, har som regel et forbindelsesproblem, ikke et præcisionsproblem.** Når
radioforbindelsen falder ud, holder korrektionerne op med at komme, og positionen driver.

## 🛰 Præcisionsvarmekort

Et farvet gitter, der viser, hvor godt **satellitpositionsfixet (RTK)** er på tværs af din grund —
skarpt / forringet / dårligt.

Brug det til at:

- **Placere din RTK-basestation.** Flyt den, klip, sammenlign. Det er den hurtigste måde at finde et reelt
  bedre sted på i stedet for at gætte.
- **Finde problemhjørner** — det ene bed under træerne, hvor den altid bliver urolig.
- **Beslutte, hvor grænserne skal løsnes eller strammes** (nedenfor).

## 📡 Forbindelsesvarmekort

Hvor sund **radioforbindelsen mellem basestation og plæneklipper** er på hvert sted. Det er det kort, der finder
**døde kommunikationszoner** og de reelle **række- og terrængrænser** for din opsætning.

Er et fjernt hjørne konsekvent rødt her, hjælper ingen GPS-justering — plæneklipperen kan ikke høre
sin basestation dér. Flyt basestationen højere op eller mere centralt, eller acceptér, at det hjørne kræver en anden
tilgang.

## Sådan læser du dem

- Begge vægter **nylige omgange tungere**, så en **vedvarende** død zone træder tydeligt frem,
  mens et enkeltstående udsving toner væk. Det er med vilje — det forhindrer én dårlig eftermiddag i
  permanent at plette kortet.
- **Hold musen over et vilkårligt sted** for at aflæse de nøjagtige tal for netop den plet.
- **Vælg dine egne farver** for hvert bånd fra en palet — ingen indtastning af hex-koder.
- De maler kun **dér, hvor plæneklipperen faktisk har kørt**. Tomme områder betyder ingen data endnu, ikke
  gode data.

## 📡 Automatisk udfaldslog 🧰

Hvis din plæneklipper **tilfældigt mister RTK-forbindelsen og går offline** — og så kommer tilbage nogle minutter senere,
nogle gange efter at have vandret uden for området — så fanger denne det for dig.

Toolkittet registrerer **hvert udfald og hver genopretning helt af sig selv**, med:

- et **tidsstempel**
- **stedet**, hvor det skete
- **forbindelsesværdierne** på det tidspunkt

Så et sjældent, tilfældigt udfald bliver fanget, **uden at du skal sidde og stirre på en diagnostikskærm
og vente på det**. Læs den under **Forbindelsesvarmekort ⚙️**.

Det er det absolut mest nyttige at vedhæfte, når du rapporterer et „min plæneklipper går hele tiden offline“-
problem.

## 🛰 RTK-præcisionsgrænser per zone 🧰

Du kan indstille, **hvor præcist GPS-fixet skal være, før Toolkittet sætter plæneklipperen på pause** — og indstille det
**separat for hver zone eller kanal**.

Hvorfor det betyder noget: én global grænse tvinger dig til et umuligt valg, hvis din grund er blandet.
Streng nok til striben langs vejen betyder, at plæneklipperen konstant stopper på den åbne mark;
løs nok til marken betyder ingen reel beskyttelse dér, hvor det gælder.

Så:

- **Løsere** i store, åbne områder, hvor et øjebliks drift er harmløst.
- **Strengere** nær en vej, et brat fald, en dam eller et blomsterbed.
- Hvor zoner **overlapper**, gælder den **strengeste** grænse.
- Der er en **radius omkring ladestationen, hvor kontrollen springes over**, fordi fixet normalt er
  dårligt lige ved ladestationen — uden den friszone ville vagten forhindre plæneklipperen i nogensinde
  at køre ud.

**Sådan sætter du en:** vælg zonerne eller kanalerne på kortet **først**, åbn derefter ⚙️, sæt
værdien, og tryk på **Gem grænse for de valgte**. Gemte poster viser et 📍-mærke, når du holder musen over dem på
kortet. **Ryd tilsidesættelse for de valgte** sætter dem tilbage på den globale grænse. Er intet valgt,
*er* den værdi, du sætter, den globale grænse.

### Indstilling af tallene

Grænsen og radiussen ved ladestationen bruger **▼ ▲-knapper med et felt, du kan skrive i**, ikke en skyder. Hold en
knap nede for at gå hurtigt; trinstørrelsen bliver finere, jo mindre tallet er, så 0,05 m er lige så let at
ramme som 87 m — hvilket en skyder, der spænder over hele intervallet, aldrig kunne, især med en tommelfinger.

**Begge går op til 100 m.** Det lyder absurd for en græsplæne, og for en græsplæne er det det også. Det findes til ladestationer
inde i en garage, en lade eller gemt bag huset, hvor plæneklipperen kan rapportere *ti-tal af meters*
usikkerhed, indtil den bakker ud i det fri. At sætte en grænse så højt er reelt det samme som at sige
„vogt ikke her“ — hvilket er præcis rigtigt et sted, hvor plæneklipperen alligevel navigerer på sit kamera.

> **Har du sat en løs grænse et sted, og den går stadig på pause**, så sørg for, at du er på v1.39 eller
> nyere. Før det fik en meget dårlig måling Toolkittet til at tage det meste af din grund i betragtning på én gang
> og derefter anvende den strengeste grænse, det fandt nogen steder — så den løse grænse, du havde sat for lige netop
> det sted, kunne aldrig slå igennem. Grænsen for det sted, plæneklipperen faktisk befinder sig på nu, vinder.

## 📡 Forbindelsespause (LoRa) per zone 🧰

Samme idé, anvendt på **radioforbindelsen** — og for de fleste er det denne, der er mest nyttig.

Døde LoRa-pletter følger **terrænet**, ikke din græsplæne. Bag et skur, ned ad en skråning, forbi en stenmur:
forbindelsen falder ud dér hver eneste gang, og mange af de steder bliver plæneklipperen ved med at
holde sporet perfekt på sit kamera. At stoppe klipningen dér er ikke sikkerhed, det er bare en
afbrydelse. Men to zoner længere væk, ved siden af en vej, er en tabt forbindelse virkelig en grund til at stoppe.

Så hver zone og kanal kan sættes til en af tre adfærder:

| Adfærd | Hvad der sker dér |
|---|---|
| **Pause som normalt** (standard) | Bruger din globale indstilling for forbindelsesvagten |
| **Kun ved fuldt udfald** | Et reelt udfald sætter stadig på pause; en blot *svag* forbindelse ignoreres **her** |
| **Sæt aldrig på pause her** | Forbindelsesvagten er helt slået fra for det sted |

- Vælg zoner/kanaler på kortet, åbn 📡 **Forbindelsesvarmekort ⚙️**, vælg adfærden, og tryk på
  **Gem adfærd for de valgte**. Gemte steder viser et 📡-mærke, når du holder musen over dem.
- Hvor plæneklipperen kan befinde sig i mere end én på samme tid, gælder det **strengeste** valg — en
  undtagelse tilsidesætter aldrig en strengere nabo.
- En per-zone-indstilling kan kun nogensinde være *løsere* end din globale, aldrig strengere.
- **Spring over nær ladestationen** virker også her, af samme grund som ved præcisionsvagten: en ladestation i en
  bygning er en permanent død plet, og at sætte på pause dér strander plæneklipperen på det ene sted, den er
  nødt til at kunne køre ud fra.

> **Start småt.** Undtag den specifikke døde plet, du har bekræftet på forbindelsesvarmekortet — ikke en
> hel halvdel af grunden. Vagten findes, fordi en plæneklipper, der mister korrektionerne, kan drive uden for
> området, og hver undtagelse er et sted, hvor det ikke kan ske.

Vagterne, der handler på alt dette — at sætte klipningen på pause og genoptage den — er beskrevet på siden
**[Sikkerhedsvagter og automatisk genopretning](Safety-Guards-and-Auto-Recovery-da)**.

## En praktisk arbejdsgang

1. **Klip normalt i en uge eller to.** Lad begge varmekort fylde sig op.
2. **Kig på forbindelsesvarmekortet først.** Ethvert konsekvent dårligt område er et problem med basestationens placering eller
   terrænet — ret det, før du justerer noget som helst andet.
3. **Kig derefter på præcisionsvarmekortet.** Vedvarende dårlige pletter under træer eller op ad huset er
   fysik; planlæg uden om dem.
4. **Sæt præcisionsgrænser per zone** — strenge, hvor en fejl er dyr, løse, hvor den ikke er.
5. **Undtag de bekræftede døde LoRa-pletter** — dem, forbindelsesvarmekortet viser røde hver gang, og hvor du
   ved, at plæneklipperen kører fint videre. Brug *Kun ved fuldt udfald* først; grib kun til *Sæt aldrig på pause her*
   dér, hvor selv et fuldt udfald ikke giver problemer.
6. **Slå værnene til** i hvert varmekorts ⚙️-vindue, så plæneklipperen faktisk holder pause i stedet for at klippe i
   blinde. Hvert værn virker af sig selv — intet i Indstillinger behøver at være slået til, og vinduet viser live,
   hvad værnet ser og ville gøre.
7. **Tjek udfaldsloggen** efter enhver „den gik offline igen“-hændelse.

## Relateret

- Livetal og RTK-optageren: **[Avancerede data](Advanced-Data-Tab-da)**
- Hvad der sætter klipningen på pause og genoptager den: **[Sikkerhedsvagter](Safety-Guards-and-Auto-Recovery-da)**


## 🛰 Float- og intet-fix-områder *(v1.46)*

To ekstra farver ved siden af de tre præcisionsfarver, som slås til sammen med **Vis Float-/intet-fix-områder**.
De besvarer et andet spørgsmål end præcisionsfarverne: ikke *hvor stramt var fixet*, men
*var der overhovedet et brugbart fix*.

- **Float-fix** — plæneklipperen opnåede kun et delvist fix dér, cirka 40 cm i stedet for centimeter.
  Som regel træer, en mur eller et tag, der skærer ned på dens udsyn til himlen.
- **Intet fix** — ingen RTK-løsning: enten slet intet fra satellitterne eller kun almindelig GPS,
  præcis på meter — lige så ubrugelig til at klippe til en grænse.

**Intet-fix-steder blev aldrig registreret før v1.46.** De har ingen præcisionsmåling at gemme, så
kortet smed dem simpelthen væk — hvilket betød, at det, der var allermest værd at se, var det, der manglede. De
registreres nu, og de påvirker **ikke** gennemsnits- og værst-tænkelige-præcisionstallene, der vises i
varmekortets indstillinger, fordi de aldrig har målt præcision.

De to farver males **oven på** præcisionsfarverne, så en intet-fix-plet aldrig gemmer sig under
en af dem. De virker også alene: slå præcisionsvarmekortet fra, og lad disse være slået til, så vises kun Float-
og intet-fix-områderne.
