🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Fanen Oversigt

Din hovedskærm: livestatus, kortet og de knapper, der faktisk flytter plæneklipperen.

> **To mærker, der bruges i hele denne wiki**
> ✅ **Også i den officielle app** — det ændrer en rigtig indstilling på plæneklipperen eller din konto, så
> den officielle Lymow-app ser det også.
> 🧰 **Kun i Toolkittet** — den officielle app kan ikke det her. Det virker stadig på din rigtige plæneklipper, men
> kun mens Toolkittet kører.

## Statuslinje 🧰

En kompakt linje hen over toppen, som også lægger sig over kameraet i fuld skærm og kortet:

- **RTK-præcisionsnål** — grøn = Fast (centimeterpræcision), orange = Float (omtrentlig), rød = intet fix — med den aktuelle værdi, f.eks. ±0,02 m. Farven er Toolkittets dom ud fra to målinger, robottens positioneringsflag og RTK-modtagerens egen friske status; når de er uenige, siger nålens hover-tekst, hvilken der afgjorde det.
- **Batteri**-måler og procent.
- **Status**-ord — Klipper, På pause, Kører til ladestationen, Oplader, Fejl og så videre.
- **WiFi**- og **4G**-ikoner — hvilken forbindelse plæneklipperen faktisk bruger.

Statuskortene under kortet viser det samme i fuld længde. **Status**-kortet har den
runde 💡-lysknap, den samme som på kameraet (lyser = tændt, mørk = slukket, stiplet = plæneklipperen
har endnu ikke rapporteret sit lys); tryk på den for at tænde eller slukke lyset, og se **[fanen Fjernstyring](Remote-Tab-da)**
for, hvordan Toolkittet bekræfter det med plæneklipperen. **WiFi / 4G** er ét kort: WiFi-linjen først,
4G-linjen under den.
- **Fremgang i %** for den aktuelle klipning.
- **📡 forbindelseshastighed** — bits per sekund live på RTK-radioforbindelsen.

Er forbindelsen til Lymow-skyen utilfreds, siger toppen det ærligt —
„tilslutter igen…“, eller „en anden app bruger denne konto“, når noget andet har overtaget den
ene forbindelse, din konto har lov til (se **[Fejlfinding](Troubleshooting-da)**).

## Kortet 🧰

Dine rigtige RTK-zoner, tegnet oven på satellit- eller vejkortbilleder.

- **Satellit** og **Vejkort** slås til og fra uafhængigt af hinanden. Slå **begge fra** for at skjule
  baggrunden helt og kun vise dine zoner — helt offline, og meget renere på en langsom
  forbindelse. Samme valg gælder for minikortet i kameravisningerne.
- **🔓 Lås / juster luftfoto** — satellitfotos er som regel en meter eller to forskudt. Lås op,
  **træk fotoet**, til det passer med dine rigtige zoner, og lås det igen. **Dine zoner flytter sig
  aldrig — kun baggrundsbilledet gør**. Justeringen er **én indstilling pr. sted**: alle plæneklippere
  i den have, alle browsere, kameraernes minikort og telefonlinket bruger den samme (en plæneklipper uden
  sted deler én justering for hele kontoen).
- Plæneklipperen, ladestationen og RTK-basen tegnes i **deres rigtige størrelse** (plæneklipperen er 56 cm
  bred) og holder den rigtige størrelse, mens du zoomer. Plæneklipperen glider jævnt mellem GPS-opdateringerne
  i stedet for at hoppe.
- **📷 Kameraikon** (øverst til højre) åbner livevisningen uden at forlade kortet. Kameraet er ikke længere kun til visning: **Genoptag / Pause**, **Ladestation** (som bliver til **⚠ Ryd fejl** ved en fejl) og **Annuller opgave** sidder direkte på billedet, så du kan handle på det, du ser — rydde en fejl, sende til ladestationen, annullere — uden at lukke kameraet. En banner fortæller dig, om plæneklipperen er stoppet på en fejl. En **Hold kameraet tændt**-kontakt (i pop op-vinduet og dets fuldskærm) holder livevisningen kørende, når du klikker over i et andet vindue eller minimerer, i stedet for at stoppe for at spare data — den påvirker kun dette kamera, aldrig fjernstyring, og på 4G bliver den ved med at bruge mobildata, mens vinduet er skjult.
- **🎯 Centrer på plæneklipperen** (lige under kameraikonet) flytter kortet hen til plæneklipperen og zoomer ind
  på den — til når du har panoreret væk for at se hele grunden, eller du er zoomet ind på en zone
  og ikke kan finde maskinen. I flådetilstand, med flere plæneklippere på det ene kort, åbner den en vælger, så du vælger, hvilken plæneklipper der skal centreres på; en plæneklipper, der endnu ikke har meldt en live-position, vises, men er nedtonet. Det flytter kun kortet: plæneklipperen røres ikke, og dine overlejringer og
  justeringen af luftfotoet bliver, som de var. Det zoomer kun **ind**, så et tryk, mens du allerede er
  tæt på, centrerer igen uden at rykke dig ud igen, og det bliver ikke ved med at følge efter bagefter.

### Overlejringer på kortet

### Valg af plæneklipper

Rullemenuen i toppen vælger, hvilken plæneklipper Toolkittet styrer — alle faner følger den. Ordet
efter navnet er den plæneklippers tilgængelighed. Fra **v1.48.2** tjekkes det igen, mens du bruger
Toolkittet, og mens du er tilsluttet, kommer det fra data, der faktisk ankommer fra den plæneklipper; før
det blev det læst én gang ved start og aldrig igen, så en plæneklipper, der sov i det øjeblik, kunne
stå som **(offline)**, så længe Toolkittet kørte, med sine livedata på skærmen. Kan tilstanden
ikke bekræftes, vises navnet alene i stedet for et ord, man ikke kan stå inde for.

En række kontakter styrer, hvad der males ovenpå. Hver af dem husker, om du lod den være slået til.

| Overlejring | Hvad den viser |
|---|---|
| **Klippet** | Det område, der faktisk er klippet, som plæneklipperen selv rapporterer det — inklusive de pletter, der blev sprunget over |
| **🛰 Præcisionsvarmekort** | Hvor godt GPS/RTK-fixet er hen over din grund |
| **📡 Forbindelsesvarmekort** | Hvor sund radioforbindelsen mellem RTK-basen og plæneklipperen er på hvert sted |
| **🌱 Friskhed** | Hver zone farvet efter, hvor lang tid der er gået, siden den sidst blev klippet helt |
| **📍 Markér ved fejl** | Placerer en markør, hvor en plæneklipper ramte en fejlkode, du valgte — på tværs af hele flåden |

**Præcisionsvarmekort** og **Forbindelsesvarmekort** har deres egen side:
**[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**. **Friskhed** er beskrevet i
**[Kalender og tidsplaner](Calendar-and-Scheduling-da)**.

### Overlejringen Klippet i detaljer

Det er den, der viser dig **oversprungne striber og overlap**.

- Den maler **den jord, plæneklipperen rapporterer at have klippet** — ikke et gæt, og ikke et tyndt spor af
  målepunkter. Den bruger plæneklipperens egen opgørelse over det klippede område, det samme som Lymow-
  appen tegner, og det inkluderer de **uklippede pletter, der er efterladt inde i en zone**, som skinner igennem,
  så du kan se præcis, hvad der blev sprunget over.
- Den **følger med, mens klipningen stadig kører**, så du kan se plænen blive fyldt ud i stedet for at
  vente på, at klipningen slutter.
- Kun der, hvor plæneklipperen rigtigt klipper (inde i dine zoner), **blå** hvor den kører gennem en
  kanal, og **aldrig** inde i forbudte zoner eller hen over åben jord.
- **Malingen viser kun det, din plæneklipper har rapporteret at klippe.** Op til v1.48.1 blev en zone fyldt
  helt ud i samme øjeblik, plæneklipperen sagde, at den var færdig med den — hvilket dækkede jord, plæneklipperen aldrig nåede:
  omkring forhindringer, striber den sprang over, hjørner den ikke kunne komme ind i. Fra **v1.48.2** er den
  udfyldning af hele zonen væk, så en færdig zone kan vise rigtige huller. Det er med vilje: et hul på
  kortet er et hul på plænen. Det gælder både almindelige klipninger og krydsklipninger.
- Den viser den **aktuelle klipning** og overlever pauser og genopladninger midt i klipningen.
- **Fra v1.47 rydder en ny klipning kun malingen for de zoner, den klipning rent faktisk vil klippe** —
  uanset om den kom fra Toolkittet, den officielle app eller en tidsplan. Klip forhaven, og baghaven
  bliver præcis, som du forlod den. Før v1.47 ryddede enhver klipning hele kortet for den plæneklipper.
- **En krydsklipnings tværgående omgang males i sin egen farve** (orange som standard) oven på den
  første omgang, så en stribe, den endnu ikke har nået, stadig vises som klippet nedenunder og skiller sig ud.
  Farven og dens gennemsigtighed sættes ved siden af afkrydsningsfeltet **Krydsklipning** — se
  [Klippeindstillinger](Cutting-Settings-Explained-da). Begge farver bliver på kortet efter klipningen,
  også efter en annullering og en tur tilbage til ladestationen.
- **Farveprøven** ved siden af kontakten er den lille firkant, der viser din valgte malingsfarve;
  klik på den for at ændre den. Dit valg gemmes på tværs af browsere.
- **🗑️-knappen** sletter malingen manuelt. Den sletning er **permanent** — den dukker ikke
  op igen senere, og den overlever genstarter — indtil du klipper igen.
- At slå kontakten **fra skjuler kun** malingen. Optagelsen fortsætter i baggrunden.
- Gemmes **pr. plæneklipper** og overlever panorering, zoom, gentilslutninger, genstart af appen og skift af
  plæneklipper.

**Klipninger startet fra den officielle Lymow-app.** Når en klipning startes fra den officielle app — eller af en
tidsplan sat op i den — fortæller plæneklipperen aldrig Toolkittet, hvilke zoner den klipning vil dække; den
rapporterer kun zoner, efterhånden som den bliver færdig med dem. Klipninger startet fra Toolkittet påvirkes ikke. I praksis: hvis en
app-startet klipning annulleres undervejs, kan Toolkittet ikke se, hvilken zone den delvise maling hører
til, så den ryddes, når den næste klipning starter, i stedet for at blive bevaret. Zoner, der bliver færdige, registreres
korrekt uanset hvad.

### Markér ved fejl i detaljer 🧰

**📍 Markér ved fejl**-knappen placerer en farvet markør, du kan trykke på, **på kortet præcis dér, hvor en plæneklipper ramte en fejl** — så du kan gå direkte til problemstedet på din græsplæne i stedet for at gætte, hvor en fejl opstod.

- Åbn dens **⚙️**, og vælg de **fejl- eller advarselskoder**, du er interesseret i (for eksempel *E44 — Kofanger blokeret*). Listen er det samme fejlkatalog, som plæneklipperen rapporterer, så den afviger aldrig. Tryk på **＋** for at tilføje en kode, **✕** for at fjerne en, og derefter **Gem**.
- Koderne og markørfarven er **globale — de gælder for hver plæneklipper**. Dette er Flådetilstand: hver plæneklippers fejl vises **live** på det ene fælles kort, og hver markør er **mærket med den plæneklipper**, der udløste den (hold musen over en markør, eller tryk på den, for at se hvilken), så overlappende markører aldrig er tvetydige.
- Kun fejl, der opstår **efter, at du slår overlejringen til**, markeres — der er ingen tilbagevirkende markering af ældre fejl. Slår du den fra og til igen, starter tællingen forfra.
- Hvis en plæneklipper **ikke har et aktivt satellitfix** i det øjeblik, fejlen opstår — inaktiv, dokket eller lige da den stoppede — bruger markøren plæneklipperens **sidste kendte position** og markeres som **omtrentlig** (en stiplet kant og et `~` på mærkaten). Den opfinder aldrig en position.
- Hver markeret fejl skrives også til **Hændelsesloggen** med sin breddegrad og længdegrad, så markørerne **kommer tilbage efter en genindlæsning**.
- Én **markørfarve** for alle fejl, indstillet i ⚙️ ligesom de andre kortfarver og gemt på tværs af browsere. Tryk på en markør for at se plæneklipperen, koden, tidspunktet og den nøjagtige position.

### Kortet husker, hvor du slap *(v1.47)*

Din panorering og zoom gemmes **pr. plæneklipper**, så når du åbner Toolkittet, kommer du tilbage, hvor du var,
i stedet for at springe ud til hele haven. **🔄️-knappen**, lige under knappen til fuld
skærm, nulstiller visningen til hele haven igen.

### Forhåndsvisning af klippevinkel ✔️

Når du vælger flere zoner på én gang, tegner forhåndsvisningerne af klippevinkel og krydsklipning **hver
zones egen vinkel** i stedet for at tvinge én fælles vinkel på dem alle — så en skakternet forhåndsvisning
over flere zoner faktisk er præcis.

### Vælg zoner, der skal klippes ✅

Tryk på zoner på kortet for at vælge dem.

- **Ingen kunstige begrænsninger.** Toolkittet lader dig vælge og klippe **enhver** zone — også zoner
  på tværs af mere end ét kort, og zoner, du lige har lagt sammen i den officielle app, og som endnu ikke har
  et navn. Det gråner ikke zoner ud eller blokerer dem som „ikke tilgængelige“. En zone kan klippes, når
  **plæneklipperen** har den slået til, hvilket er den samme regel, den officielle app bruger. Kan plæneklipperen
  reelt ikke komme et sted hen, rapporterer *den* „Zone not reachable“ — den afgørelse hører til
  Lymow-firmwaren, ikke Toolkittet.
- **Omdøb en zone — uden Bluetooth.** Vælg én zone, og tryk på **Omdøb…**. Det nye navn
  sendes til plæneklipperen via skyen (samme kanal som den officielle app bruger), og Toolkittet
  **læser kortet tilbage** for at bekræfte, at det er anvendt, før det siger færdig. Praktisk til at navngive en nyligt
  sammenlagt zone. Omdøbningen vises også i den officielle app.

Mere: **[Kort, zoner og sikkerhedskopier](Maps-Zones-and-Backups-da)**.

## Den flydende knaplinje 🧰 — den flytter den rigtige plæneklipper

Tre store knapper fastgjort i bunden af skærmen, så de bliver stående, mens du scroller:

- **Klip / Pause / Genoptag** — én knap, der følger plæneklipperens tilstand. Hvis en klipning **blev afbrudt
  undervejs** — den kørte tilbage for at lade op, eller dens egen fejlhjemkørsel tog den hjem — står der
  **Genoptag**, ikke Start klipning, fordi opgaven ikke er færdig. (Start klipning dér ville begynde en
  helt ny klipning og smide resten af klipningen væk.) Mens plæneklipperen **kører mod ladestationen**,
  er det eneste valg **Pause**.
- **🏠 Ladestation** — sender den hjem og tilbyder *genoplad og genoptag* eller *ladestation og annuller*. Den
  bliver automatisk til **⚠ Ryd fejl**, når plæneklipperen har en fejl, så du kan rydde den
  fra samme sted.
- **Annuller opgave** — stopper klipningen, hvor den er, uden at køre til ladestationen. Den er stadig tilgængelig for en
  ufærdig klipning, der står i ladestationen, så du kan smide den væk i stedet for at genoptage den.

En ufærdig klipning vises også som **Klipning på hold** med, hvor langt den nåede, i stedet for den forrige klipnings
resultat.

**Beskeder på denne side er kun for fejl** — fejl og advarsler fra plæneklipperen og Toolkittets
forsøg på at rydde dem og genoptage. Rutinehændelser (klipning startet, i ladestationen, indstillinger skrevet) går
til **[hændelsesloggen](Advanced-Data-Tab-da)** uden at afbryde dig.

Enhver handling, der betyder noget (Start, Annuller, Ladestation), beder først om en hurtig bekræftelse, og
bekræftelser vises **midt på skærmen**, så de ikke kan gemme sig bag noget.

## Klippeindstillinger ✂️

Knappen **Klippeindstillinger** på kortet åbner alt om, *hvordan* den klipper — højde,
hastighed, baneafstand, knivhastighed, mønster, vinkel, klipperækkefølge, kantrunder, adfærd ved forhindringer —
med en live forhåndsvisning af klippestriberne, mens du trækker i skyderne. Én knap, **Gem alle indstillinger**,
gemmer det hele, og plæneklipperen bruger dem fra din næste klipning.

Der er én regel, der afgør, om en indstilling gemmes til bestemte zoner eller til det hele, og
den er værd at forstå, før du ændrer noget:

👉 **[Klippeindstillinger forklaret](Cutting-Settings-Explained-da)**

## Klipning i flere omgange (indhentning) ⧉ 🧰

Til højt eller tilgroet græs: klip de valgte zoner **flere gange i én kørsel**, hver omgang med
sin **egen klippehøjde**, så du tager græsset gradvist ned i stedet for at skalpere det.

- Slå **⧉ Flere omgange (indhentning)** til under kortknapperne.
- Træk i **Antal omgange** (1–9) — så mange klippehøjde-bjælker vises, én per omgang.
- Sæt eventuelt flueben ved **Klip hver omgang i en anden vinkel** for et pænere krydsmønster.
- **Kant (omkreds)** styrer, hvornår kanten klippes: **Hver omgang** (standard),
  **Kun første omgang** eller **Kun sidste omgang**.
- Hver omgang kan også have sin egen **baneafstand**, **klippehastighed**, **knivhastighed** og
  sit eget **mønster** — ikke kun højde. Hver omgang sættes op på plæneklipperen og bekræftes, før den begynder
  at klippe, og kan en omgang ikke sættes op, **stopper kørslen og fortæller dig, hvilken indstilling der fejlede**,
  i stedet for at klippe den med den forrige omgangs indstillinger.
- Tryk på **Start klipning**. Det kører **på din computer** — du kan lukke siden. Fremgangskortet
  viser **Omgang X/N** og den samlede procent.
- **Den kører ikke hjem mellem omgangene.** Plæneklipperen kører normalt til ladestationen i samme øjeblik, en klipning
  slutter; mellem omgangene klipper den tur ingenting, så Toolkittet tager næste omgang op derfra, hvor
  plæneklipperen står. Er batteriet reelt lavt, får den lov til at køre hjem og lade op som sædvanlig.
- Din gemte klippehøjde og vinkel **sættes automatisk tilbage**, når kørslen er færdig eller
  annulleres.

## Brug flere kort 🧩 🧰

Læg et andet gemt korts zoner oven på det aktuelle, tryk på zoner på tværs af **begge** kort i den
rækkefølge, du ønsker, og klip dem alle i én kørsel. Begge kort skal bruge samme ladestation og RTK-base, så
de flugter. Den officielle app kan slet ikke klippe på tværs af kort.
Se **[Kort, zoner og sikkerhedskopier](Maps-Zones-and-Backups-da)**.

## Sikkerhed med flere plæneklippere 🔒 🧰

Har du mere end én plæneklipper, holdes hver plæneklippers kort adskilt. Når du skifter plæneklipper, vises
**„Indlæser denne plæneklippers aktuelle kort…“**, indtil den plæneklippers eget livekort er ankommet, så en
kommando aldrig kan sendes mod en anden plæneklippers kort — hvilket kunne få en robot til at miste sin
position.

## Fuldførelse, historik og notifikationer 🧰

- **Præcis fuldførelse.** Når en klipning slutter, læser Toolkittet plæneklipperens **egen rapport ved opgavens
  afslutning** — så du får den præcise fuldførelsesprocent, og om den blev **Fuldført** eller
  **Annulleret**, ikke et skøn. Hver færdig klipning (procent, areal, køretid) gemmes i
  din historik.
- **Notifikationer** i samme øjeblik plæneklipperen begynder at klippe, sætter på pause, genoptager, kører tilbage mod
  ladestationen eller begynder at lade — plus plæneklipperens egne beskeder, som regn registreret → kører til
  ladestationen, problemer med opladning og ny firmware tilgængelig.

## Livediagnostik 🧰

Under kortet: **motor- og knivstatus** (overophedning, blokering/modstand, overstrøm, sidder fast,
løft/hældning) i almindeligt sprog, plus aflæsninger for **RTK/GPS** og **netværk/mobilnet**. Det fulde sæt
findes i **[Avancerede data](Advanced-Data-Tab-da)**.
