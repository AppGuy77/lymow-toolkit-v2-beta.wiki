🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt)

# 📜 Fliken Avancerade data

Allt avancerat på ett ställe, i hopfällbara sektioner. Inget här behövs för
den dagliga klippningen — men det är hit du går när något har gått fel, och det är det som gör
en bra felrapport.

## Klipphistorik och totalsummor 🧰

Dina slutförda klippningar och de löpande totalsummorna: klippt yta, nedlagd tid, slutförda klippningar.

**Ladda ner den.** Avsnittet Klipphistorik har ett **Exportintervall** — I dag, Denna vecka, Senaste 30 dagarna, Alla eller ett anpassat från/till — med **📋 Copy · ⬇ CSV · ⬇ TXT**. Filen är indelad i tre delar: dina **löpande totalsummor**, **varje klippning** i intervallet (datum, zoner, yta, %, tid och förbrukat batteri) och en **uppdelning per zon**. Inställningarna per zon är dina **nuvarande** kartinställningar, eftersom klipparen lagrar vilka zoner varje klippning klippte och dess yta/tid/%, men inte de inställningar den använde vid tillfället. En stor **Alla**-export läser hela molnhistoriken, så den kan ta en stund — knapparna visar en spinner och förblir inaktiverade tills filen är klar, så en tryckning räcker.

## Livediagnostik 🧰

- **Motor och kniv** — drivnings- och knivproblem som klipparen rapporterar, på vanlig svenska:
  överhettning, stopp/motstånd, överström, fastkörd, lyft/lutning. Motortemperatur och strömförbrukning
  finns också här; hög ström betyder att motorn kämpar mot något.
- **Toolkit-datorn** — ledigt utrymme på enheten där Toolkits data ligger, live. Blir röd under 2 GB: på Home
  Assistant är det gränsen där tilläggsuppdateringar inte längre erbjuds och databasen kan gå sönder. Panelen
  öppnas även när Home Assistants egen Lagring-sida inte gör det.
  Den säger också när disken är **skrivskyddad** (det gör Linux efter ett diskfel — disken kan vara på väg att gå
  sönder): då kan inget sparas, och kommandon till klipparen skickas ändå men rapporterar att ingen säkerhetskopia sparades.
- **RTK / GPS** — fixkvalitet (Ingen fix / Flytande / RTK fast) som Toolkitens utslag från robotens positioneringsflagga och RTK-mottagarens egen färska avläsning (en notering säger vilken som avgjorde när de inte stämmer överens), horisontell precision i meter, följda satelliter per band, signal-brus-förhållande och åldern på korrektionsdata från basen (lägre är färskare och bättre).
- **Nätverk / mobildata** — vilken länk klipparen använder, Wi-Fi-namn och signal, LTE-signal, SIM-
  status.
- **”Allt”** — varje värde klipparen skickar, i råformat. Användbart när någon ber dig kontrollera
  något specifikt.

Håll muspekaren över **?** bredvid ett värde för en förklaring på vanlig svenska av vad det betyder.

## 🔋 Batteri och laddning *(v1.46, ombyggd i v1.49)*

Ett batteri gör tre olika saker, och fram till v1.49 kunde den här loggen bara se en av dem. Den visste
om klipparen laddade, så **allt annat registrerades som stillastående på laddstationen** — inklusive
avslutade klippningar. En körning som använde 63 % av batteriet under två timmar visades som *”På laddstationen, laddar
inte — 99 % → 36 %”*, och den drog med sig siffran för urladdning under parkering.

Klippning, laddning och att stå på laddstationen är nu tre separata saker.

**Klippning** — en tur bort från laddstationen, från att den lämnar den tills den kommer tillbaka, inklusive resan hem
och eventuell fjärrstyrd körning. Den visar vad den turen kostade: batteri per timme, och **hur mycket gräsmatta det
gav**, i dina egna enheter. Den sista siffran är den att hålla ögonen på över en säsong — att klippt yta per procent
batteri sjunker är hur slöa knivar, tjock tillväxt eller ett åldrande batteripaket visar sig innan de överraskar
dig.

**Laddning** — en påfyllning, från den procentnivå klipparen dockade på upp till full, på en enda rad. En
dockad Lymow laddar inte till full och stannar sedan: den sjunker några procent, fyller på igen och
upprepar, ofta dussintals gånger per dag. En riktig påfyllning är utspridd över många sådana cykler, så de
sätts ihop igen — luckorna inräknade, eftersom den tiden är en del av hur lång tid det tog. En liten påfyllning av ett
redan fullt batteripaket räknas inte som en laddning.

**På laddstationen** — den långsamma urladdningen under parkering, mätt enbart från tid som faktiskt tillbringats parkerad.

Under dem behålls hela historiken över anslutningar och frånkopplingar exakt som förut, för det är det som
gör ett laddningsfel läsbart: varje fel klipparen rapporterade i det ögonblicket visas på sin rad,
vilket förvandlar *”fel 51 igen”* till *”fel 51 efter att den hade laddat i fyrtio minuter”*.

Den öppnas med en sammanfattning av det senaste dygnet på vanlig svenska, till exempel:

> Klippning använde ungefär 27 % av batteriet per timme under 2 körningar. Laddning tog ungefär 1,2 timmar för att
> fylla på 63 %. Parkerad på laddstationen förlorar den ungefär 3 % per timme. Ett fel rapporterades två gånger under laddning:
> Charging not detected.

Rader som registrerades **före v1.49** lämnas som de är och räknas inte in i någon av siffrorna — de kan
inte säga vilken av de två de var, och att gissa skulle lägga tillbaka klippning i laddstationssiffran. Att slå
**Registrera laddning** av och på igen startar en ren logg.

En rad per **ändring** av laddningstillstånd, aldrig en per avläsning, så en klippare som står parkerad en vecka
fyller inte filen. Registreringen är på som standard: den läser data som klipparen redan skickar, så den medför ingen
extra molnanvändning. Det finns ett reglage för att stoppa nya rader och en 🗑 för att rensa historiken.

## Händelselogg 🧰

En tidsstämplad historik över allt som spelade roll:

- Varje **säkerhetspaus, automatisk återupptagning och nytt försök** — med platsen och avläsningarna som
  utlöste den.
- Varje **fel och varning klipparen rapporterar, översatt till vanlig svenska** — ”Blade
  Over-Current”, ”Mower Stuck”, ”Weak RTK Signal” och så vidare.
- **Anslutningshändelser** — tappade länkar, återanslutningar och kontokonflikter (”en annan app
  använder det här kontot”).

**Den sparas på disk**, så den överlever en omstart, en uppdatering eller att du helt enkelt stänger webbläsaren — den
logg du läser på morgonen har fortfarande kvar gårdagskvällen.

Du kan slå flödet av fel/varningar på eller av; **säkerhetsåtgärder loggas alltid**.
Tillfälliga koder som fladdrar under uppstarten (som ”Location service init timeout”) loggas
sparsamt så att de inte översvämmar listan.

**📋 Kopiera** tar hela loggen med ett tryck — det är det enskilt mest användbara att bifoga
en [felrapport](Reporting-Bugs-and-Security-sv).

## RTK-loggar 🧰

För att spåra problem med LoRa-radion eller GPS-navigeringen.

- En liveavläsning av **bitar per sekund** och **precision** i sidhuvudet.
- En valfri **inspelning** som loggar GPS- och LoRa-data tillsammans, **en rad per hjärtslag**. Den
  fortsätter spela in **utan att någon webbläsare är öppen**.
- Sedan **v1.48.2** frågar Toolkit klipparen **ungefär varannan sekund** medan inspelningen är på
  i stället för de vanliga 30 när ingen tittar — så snabbt som klipparen svarar. Det spelar roll:
  förut visade loggen hur ofta *Toolkit* frågade snarare än hur ofta *din klippare*
  rapporterade, så en klippare som rapporterade snabbt såg likadan ut som en som rapporterade långsamt. **Den använder
  märkbart mer data medan den är påslagen — stäng av den när du är klar med inspelningen.**
- Sortera den, filtrera på GPS eller LoRa, **📋 kopiera** den eller **exportera till CSV eller TXT** — nedladdningen motsvarar
  den flik du står på.
- Varje rad börjar med **Klippare** — vilken maskin som producerade den, så att loggar från flera maskiner går
  att skilja åt — följt av **Status**: vad den klipparen gjorde i det ögonblicket (Klipper, Pausad,
  Dockar, Laddar, Fjärrstyrning och så vidare). Status är det sammanhang resten av raden behöver. En
  svag fix medan klipparen står på laddstationen under takfoten är normalt; samma siffror under
  **Klipper** är felet du jagar. Båda kolumnerna finns även i CSV- och TXT-nedladdningarna, med
  statusen utskriven i ord.
- Sedan provtidpunkten och avläsningarna: fixkvalitet som robotens egen flagga (**Fixkval.**) och som Toolkitens utslag (**Fix** — flaggan höjd av en färsk avläsning från RTK-mottagaren, värdet som precisionsskyddet bedömer) sida vid sida, precision, korrektionsålder, LoRa-genomströmning per kanal, basstatus och felfrekvens, **satelliter totalt och antal per band (L1/L2/L5)**, **signal-brus-förhållande per band**, **radiostörning (CW)** och **mottagarförstärkning (PAG)** per kanal, samt position.
- Loggar du spelade in **före v1.41.1** visar också båda kolumnerna — statusen registrerades alltid,
  den visades bara inte. Inget behöver spelas in på nytt.

> Osäker på vad en kolumn betyder? **📖 Ordlistan** (bredvid versionen i sidhuvudet) definierar varenda
> en av dem, skriver ut varje förkortning och förklarar alla 113 fel- och varningskoder för klipparen.

Om din klippare slumpmässigt tappar sin RTK-länk och irrar iväg, slå på inspelningen och låt den gå —
exportera sedan fönstret kring händelsen. Se även den automatiska **avbrottsloggen** i
**[RTK- och länkvärmekartor](RTK-and-Link-Heat-Maps-sv)**, som fångar avbrott på egen hand utan att
du behöver titta.

## Telemetrihistorik och fältskannrar 🧰

En rullande historik över klipparens data, plus forskningsverktyg som skannar livedata efter nya eller
okända fält — det är så Toolkit fortsätter växa i takt med att klipparens firmware ändras.
**📋 Kopiera** tar hela skanningsresultatet.

Det här är rena observationsverktyg. De är säkra att köra och ändrar ingenting på
klipparen.

## Vad du ska skicka med en felrapport

1. Din **version** (visas i sidhuvudet).
2. En kopia av **Händelseloggen** som täcker tiden då det gick fel.
3. Vad du förväntade dig jämfört med vad som hände, och när det hände.
4. Om det rör RTK/länken: en **export av RTK-loggen**.

> ⚠️ **Innan du klistrar in något offentligt:** de här exporterna kan innehålla dina **GPS-koordinater**,
> som är platsen för din fastighet. Klistra inte in rå kart- eller positionsdata i ett offentligt
> ärende. Se **[Rapportera buggar och säkerhetsproblem](Reporting-Bugs-and-Security-sv)**.
