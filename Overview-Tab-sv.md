🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Fliken Översikt

Din huvudskärm: livestatus, kartan och de reglage som faktiskt flyttar klipparen.

> **Två markeringar som används i hela den här wikin**
> ✅ **Finns även i den officiella appen** — ändrar en riktig inställning på klipparen eller ditt konto, så
> den officiella Lymow-appen ser den också.
> 🧰 **Endast Toolkit** — den officiella appen kan inte göra detta. Det påverkar fortfarande din riktiga klippare, men
> bara medan Toolkit är igång.

## Statusfältet 🧰

Ett kompakt fält längst upp, som också läggs över helskärmskameran och kartan:

- **RTK-precisionsnål** — grön = Fast (centimeterprecision), orange = Flytande (ungefärlig), röd = ingen fix — med det aktuella värdet, t.ex. ±0,02 m. Färgen är Toolkitens utslag från två avläsningar, robotens positioneringsflagga och RTK-mottagarens egen färska status; när de inte stämmer överens säger nålens hovertext vilken som avgjorde.
- **Batteri**-mätare och procent.
- **Status**-ord — Klipper, Pausad, Återgår till laddstationen, Laddar, Fel och så vidare.
- **Wi-Fi**- och **4G**-ikoner — vilken länk klipparen faktiskt använder.

Statuskorten under kartan visar samma saker i sin helhet. **Status**-kortet har den
runda 💡-belysningsknappen, samma som på kameran (tänd = på, mörk = av, streckad = klipparen
har inte rapporterat sin belysning ännu); tryck på den för att tända eller släcka, och se **[Fliken Fjärrstyrning](Remote-Tab-sv)**
för hur Toolkit bekräftar det med klipparen. **WiFi / 4G** är ett enda kort: WiFi-raden först,
4G-raden under den.
- **Förlopp i %** för den pågående klippningen.
- **📡 länkhastighet** — bitar per sekund i realtid på RTK-radiolänken.

Om anslutningen till Lymows moln inte mår bra säger rubriken det rakt ut —
”reconnecting…” eller ”another app is using this account” när något annat har tagit den
enda anslutning ditt konto får ha (se **[Felsökning](Troubleshooting-sv)**).

## Kartan 🧰

Dina riktiga RTK-zoner, ritade över satellit- eller kartbilder.

- **Satellit** och **Vägkarta** slås på och av oberoende av varandra. Stäng av **båda** för att dölja
  bakgrunden helt och bara visa dina zoner — helt offline, och mycket renare på en långsam
  anslutning. Samma val gäller minikartan i kameravyerna.
- **🔓 Lås / justera bilden** — satellitfoton ligger oftast någon meter fel. Lås upp,
  **dra fotot** tills det stämmer med dina riktiga zoner, och lås det igen. **Dina zoner
  flyttas aldrig — bara bakgrundsbilden**. Justeringen är **en enda inställning per plats**:
  alla klippare på den tomten, varje webbläsare, kamerornas minikartor och telefonlänken använder samma (en klippare
  utan plats delar en justering för hela kontot).
- Klipparen, laddstationen och RTK-basen ritas i **verklig storlek** (klipparen är 56 cm
  bred) och behåller rätt storlek när du zoomar. Klipparen glider mjukt mellan GPS-uppdateringarna
  i stället för att hoppa.
- **📷 Kameraikon** (uppe till höger) öppnar livevyn utan att lämna kartan. Kameran är inte längre bara för visning: **Återuppta / Pausa**, **Docka** (som blir **⚠ Kvittera fel** vid ett fel) och **Avbryt uppdrag** sitter direkt på bilden, så att du kan agera på det du ser — kvittera ett fel, docka, avbryta — utan att stänga kameran. En banner talar om för dig om klipparen har stannat på ett fel. En **Håll kameran på**-brytare (i popup-fönstret och dess helskärm) håller livevyn igång när du klickar in i ett annat fönster eller minimerar, i stället för att stanna för att spara data — den påverkar bara den här kameran, aldrig fjärrstyrning, och på 4G fortsätter den använda mobildata medan fönstret är dolt.
- **🎯 Centrera på klipparen** (strax under kameraikonen) hoppar med kartan till klipparen och zoomar in
  på den — för när du har panorerat iväg för att titta på hela tomten, eller är inzoomad i en zon
  och inte hittar maskinen. I flottläge, med flera klippare på samma karta, öppnar den en väljare så att du väljer vilken klippare som ska centreras; en klippare som ännu inte har rapporterat någon live-position visas men är nedtonad. Den flyttar bara kartan: klipparen rörs inte, och dina lager och
  bildjusteringen ligger kvar som de var. Den zoomar bara **in**, så trycker du på den när du redan är
  nära centreras vyn utan att du rycks ut igen, och den fortsätter inte följa efteråt.

### Kartlager

### Klipparväljaren

Rullgardinsmenyn längst upp väljer vilken klippare Toolkit styr — alla flikar följer den. Ordet
efter namnet är den klipparens nåbarhet. Sedan **v1.48.2** kontrolleras den om medan du använder
Toolkit, och medan du är ansluten kommer den från data som faktiskt anländer från den klipparen; innan
dess lästes den en gång vid start och aldrig mer, så en klippare som råkade sova i det ögonblicket kunde
visa **(offline)** så länge Toolkit kördes, med sina livedata på skärmen. Om tillståndet inte
kan bekräftas visas namnet ensamt i stället för ett ord som ingen kan gå i god för.

En rad med reglage styr vad som ritas ovanpå. Vart och ett kommer ihåg om du lämnade det på.

| Lager | Vad det visar |
|---|---|
| **Klippt** | Den yta som faktiskt klippts, så som klipparen själv rapporterar den — missade fläckar inräknade |
| **🛰 Precisionsvärme** | Hur bra GPS-/RTK-fixen är över hela tomten |
| **📡 Länkvärme** | Hur frisk radiolänken RTK-bas ↔ klippare är på varje ställe |
| **🌱 Fräschhet** | Varje zon färgad efter hur länge sedan den senast klipptes helt |
| **📍 Felmarkering** | Släpper en markör där en klippare stötte på en felkod du valt — i hela flottan |

**Precisionsvärme** och **Länkvärme** har en egen sida:
**[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)**. **Fräschhet** beskrivs i
**[Kalender och schemaläggning](Calendar-and-Scheduling-sv)**.

### Lagret Klippt i detalj

Det här är lagret som visar dig **missade remsor och överlapp**.

- Det målar **den mark klipparen rapporterar att den har klippt** — ingen gissning, och inte ett tunt
  spår av samplade punkter. Det använder klipparens egen redovisning av den klippta ytan, samma sak som Lymow-
  appen ritar, och det inkluderar de **oklippta fläckarna som blivit kvar inne i en zon**, som lyser igenom
  så att du ser exakt vad som missades.
- Det **hänger med medan klippningen fortfarande pågår**, så du kan se gräsmattan fyllas i i stället för att
  vänta på att klippningen ska ta slut.
- Bara där klipparen verkligen klipper (inne i dina zoner), **blått** där den kör genom en
  passage, och **aldrig** inne i förbjudna zoner eller över öppen mark.
- **Målningen visar bara det din klippare rapporterat att den klippt.** Fram till v1.48.1 fylldes en zon
  helt i samma ögonblick som klipparen sa att den var klar med den — vilket täckte mark klipparen aldrig nådde:
  runt hinder, remsor den hoppade över, hörn den inte kom in i. Sedan **v1.48.2** är den
  helzonsfyllningen borta, så en färdig zon kan visa riktiga luckor. Det är avsiktligt: en lucka på
  kartan är en lucka på gräsmattan. Det gäller vanliga klippningar och korsklippningar lika.
- Det visar den **pågående klippsessionen** och överlever pauser och laddningar mitt i klippningen.
- **Sedan v1.47 rensar en ny klippning målningen bara för de zoner som klippningen faktiskt kommer att klippa** —
  oavsett om den startades från Toolkit, den officiella appen eller ett schema. Klipp framsidan så
  förblir baksidan exakt som du lämnade den. Före v1.47 rensade varje klippning hela kartan för den klipparen.
- **En korsklippnings tvärsvep målas i en egen färg** (orange som standard), ovanpå det
  första svepet, så att en remsa den ännu inte nått fortfarande visas som klippt under och sticker ut.
  Färgen och dess genomskinlighet ställs in bredvid kryssrutan **Korsklippning** — se
  [Klippinställningar](Cutting-Settings-Explained-sv). Båda färgerna ligger kvar på kartan efter klippningen,
  även efter ett avbrott och en återgång till laddstationen.
- **Färgrutan** bredvid reglaget är den lilla rutan som visar din valda målningsfärg;
  klicka på den för att byta. Ditt val sparas mellan webbläsare.
- **🗑️-knappen** raderar målningen för hand. Den raderingen är **permanent** — den dyker inte
  upp igen senare och överlever omstarter — tills du klipper igen.
- Att slå **av** reglaget **döljer bara** målningen. Inspelningen fortsätter i bakgrunden.
- Sparas **per klippare** och överlever panorering, zoomning, återanslutningar, omstarter av programmet och byte
  av klippare.

**Klippningar som startats från den officiella Lymow-appen.** När en klippning startas från den officiella appen — eller av ett
schema som lagts in där — berättar klipparen aldrig för Toolkit vilka zoner klippningen kommer att täcka; den
rapporterar bara zoner allteftersom den blir klar med dem. Klippningar som startats från Toolkit påverkas inte. I praktiken: om en
app-startad klippning avbryts halvvägs kan Toolkit inte avgöra vilken zon den ofullständiga målningen hör
till, så den rensas när nästa klippning startar i stället för att behållas. Zoner som blir klara registreras
korrekt i båda fallen.

### Felmarkering i detalj 🧰

Reglaget **📍 Felmarkering** släpper en färgad, tryckbar **markör på kartan exakt där en klippare stötte på ett fel** — så att du kan gå rakt till problemstället på din gräsmatta i stället för att gissa var ett fel inträffade.

- Öppna dess **⚙️** och välj de **fel- eller varningskoder** du bryr dig om (till exempel *E44 — Stötfångare fastnat*). Listan är samma felkatalog som klipparen rapporterar, så den avviker aldrig. Tryck på **＋** för att lägga till en kod, **✕** för att ta bort en, och sedan **Spara**.
- Koderna och markörfärgen är **globala — de gäller varje klippare**. Detta är Flottläge: varje klippares fel visas **live** på den enda delade kartan, och varje markör är **märkt med den klippare** som utlöste det (håll muspekaren över en markör, eller tryck på den, för att se vilken), så att överlappande markörer aldrig är tvetydiga.
- Endast fel som inträffar **efter att du slår på lagret** markeras — det sker ingen retroaktiv markering av äldre fel. Att slå av det och på igen startar om räkningen.
- Om en klippare **inte har någon aktiv satellitfix** i det ögonblick felet uppstår — inaktiv, dockad eller precis när den stannade — använder markören klipparens **senast kända position** och markeras som **ungefärlig** (en streckad kontur och ett `~` på etiketten). Den hittar aldrig på en position.
- Varje markerat fel skrivs också till **Händelseloggen** med sin latitud och longitud, så att markörerna **kommer tillbaka efter en omladdning**.
- En **markörfärg** för alla fel, inställd i ⚙️ som de andra kartfärgerna, och sparad mellan webbläsare. Tryck på en markör för klipparen, koden, tiden och den exakta positionen.

### Kartan kommer ihåg var du var *(v1.47)*

Din panorering och zoom sparas **per klippare**, så när du öppnar Toolkit hamnar du där du var
i stället för att kastas ut till hela tomten. **🔄️-knappen**, direkt under helskärms-
knappen, återställer vyn till hela tomten igen.

### Förhandsvisning av klippvinkel ✔️

När du väljer flera zoner samtidigt ritar förhandsvisningarna av klippvinkel och korsklippning **varje
zons egen vinkel** i stället för att tvinga på alla en gemensam vinkel — så en förhandsvisning av schackmönster
över flera zoner blir faktiskt korrekt.

### Välja zoner att klippa ✅

Tryck på zoner på kartan för att välja dem.

- **Inga konstgjorda begränsningar.** Toolkit låter dig välja och klippa **vilken** zon som helst — inklusive zoner
  över mer än en karta, och zoner du just slagit ihop i den officiella appen som ännu inte har något
  namn. Den gråar inte ut eller spärrar zoner som ”onåbara”. En zon går att klippa så länge
  **klipparen** har den aktiverad, vilket är samma regel som den officiella appen använder. Om klipparen
  verkligen inte kan ta sig någonstans rapporterar *den* ”Zon ej nåbar” — det avgörandet tillhör
  Lymows firmware, inte Toolkit.
- **Byt namn på en zon — utan Bluetooth.** Välj en zon och tryck på **Byt namn…**. Det nya namnet
  går till klipparen via molnet (samma kanal som den officiella appen använder), och Toolkit
  **läser tillbaka kartan** för att bekräfta att det slog igenom innan den säger klart. Praktiskt för att namnge en nyss
  ihopslagen zon. Namnbytet syns i den officiella appen också.

Mer: **[Kartor, zoner och säkerhetskopior](Maps-Zones-and-Backups-sv)**.

## Det flytande knappfältet 🧰 — det här flyttar den riktiga klipparen

Tre stora knappar fästa längst ned på skärmen, så att de ligger kvar medan du bläddrar:

- **Klipp / Pausa / Återuppta** — en knapp som följer klipparens tillstånd. Om en klippning **bröts
  halvvägs** — den åkte tillbaka för att ladda, eller dess egen återgång-vid-fel tog den hem — står det
  **Återuppta**, inte Starta klippning, eftersom uppdraget inte är klart. (Starta klippning där skulle påbörja en
  helt ny klippning och kasta bort resten av klippningen.) Medan klipparen **kör mot laddstationen**
  är det enda valet **Pausa**.
- **🏠 Docka** — skickar hem den, med valet *ladda och återuppta* eller *docka och avbryt*. Den
  blir automatiskt **⚠ Kvittera fel** när klipparen har ett fel, så att du kan kvittera det
  från samma ställe.
- **Avbryt uppdrag** — stoppar klippningen där den är, utan att docka. Den finns kvar för en
  oavslutad klippning som står på laddstationen, så att du kan kasta den i stället för att återuppta den.

En oavslutad klippning visas också som **Klippning pausad** med hur långt den kom, i stället för den förra klippningens
resultat.

**Aviseringarna på den här sidan gäller bara fel** — fel och varningar från klipparen, och Toolkits
försök att kvittera dem och återuppta. Rutinhändelser (klippning startad, dockad, inställningar skrivna) går
till **[Händelseloggen](Advanced-Data-Tab-sv)** utan att störa dig.

Varje åtgärd som betyder något (Starta, Avbryt, Docka) ber först om en snabb bekräftelse, och
bekräftelserna visas **mitt på skärmen** så att de inte kan gömma sig bakom något.

## Klippinställningar ✂️

Knappen **Klippinställningar** på kartan öppnar allt som handlar om *hur* den klipper — höjd,
hastighet, banavstånd, knivhastighet, mönster, vinkel, klippordning, kantvarv, beteende vid hinder —
med en direkt förhandsvisning av klippränderna medan du drar i reglagen. En enda knapp **Spara alla inställningar**
sparar alltihop, och klipparen använder dem från och med din nästa klippning.

Det finns en regel som avgör om en inställning sparas till specifika zoner eller till allt, och
den är värd att förstå innan du ändrar något:

👉 **[Klippinställningar förklarade](Cutting-Settings-Explained-sv)**

## Klippning i flera omgångar (ikappklippning) ⧉ 🧰

För högt eller förvuxet gräs: klipp de valda zonerna **flera gånger i en och samma körning**, varje omgång med
sin **egen klipphöjd**, så att du tar ned gräset gradvis i stället för att skalpera det.

- Slå på **⧉ Flera omgångar (ikappklippning)** under kartreglagen.
- Dra **Antal omgångar** (1–9) — lika många klipphöjdsstaplar dyker upp, en per omgång.
- Bocka eventuellt i **Klipp varje omgång i en annan vinkel** för ett snyggare korsmönster.
- **Kant (yttre)** styr när kanten klipps: **Varje omgång** (standard),
  **Endast första omgången** eller **Endast sista omgången**.
- Varje omgång kan också ha sitt eget **banavstånd**, sin egen **klipphastighet**, **knivhastighet** och
  sitt eget **mönster** — inte bara höjd. Varje omgång ställs in på klipparen och bekräftas innan den börjar
  klippa, och om en omgång inte kan ställas in **stoppar körningen och talar om vilken inställning som misslyckades**
  i stället för att klippa den med den förra omgångens inställningar.
- Tryck på **Starta klippning**. Den körs **på din dator** — du kan stänga sidan. Förlopps-
  kortet visar **Omgång X/N** och den totala procenten.
- **Den kör inte hem mellan omgångarna.** Klipparen återgår normalt till laddstationen så fort en klippning
  är klar; mellan omgångarna klipper den resan ingenting, så Toolkit tar upp nästa omgång där
  klipparen står. Om batteriet verkligen är lågt får den åka och ladda som vanligt.
- Din sparade klipphöjd och vinkel **återställs automatiskt** när körningen är klar eller
  avbryts.

## Använd flera kartor 🧩 🧰

Lägg en annan sparad kartas zoner över den aktuella, tryck på zoner från **båda** kartorna i den
ordning du vill, och klipp dem alla i en körning. Båda kartorna måste använda samma laddstation och RTK-bas så
att de stämmer överens. Den officiella appen kan inte alls klippa över flera kartor.
Se **[Kartor, zoner och säkerhetskopior](Maps-Zones-and-Backups-sv)**.

## Säkerhet med flera klippare 🔒 🧰

Om du har mer än en klippare hålls varje klippares karta isolerad. När du byter klippare visas
**”Läser in den här klipparens aktuella karta…”** tills den klipparens egen livekarta har kommit fram, så att ett
kommando aldrig kan skickas mot en annan klippares karta — vilket skulle kunna få en robot att tappa sin
position.

## Slutförande, historik och aviseringar 🧰

- **Korrekt slutförande.** När en klippning avslutas läser Toolkit klipparens **egen slutrapport
  för uppdraget** — så du får den exakta slutförandeprocenten och om den blev **Slutförd** eller
  **Avbruten**, inte en uppskattning. Varje avslutad klippning (procent, yta, körtid) sparas i
  din historik.
- **Aviseringar** i samma stund som klipparen börjar klippa, pausar, återupptar, åker tillbaka till
  laddstationen eller börjar ladda — plus klipparens egna larm, som regn upptäckt → återgår till
  laddstationen, laddningsproblem och ny firmware tillgänglig.

## Livediagnostik 🧰

Under kartan: **motor- och knivstatus** (överhettning, stopp/motstånd, överström, fastkörd,
lyft/lutning) på vanlig svenska, plus avläsningar för **RTK/GPS** och **nätverk/mobildata**. Hela uppsättningen
finns i **[Avancerade data](Advanced-Data-Tab-sv)**.
