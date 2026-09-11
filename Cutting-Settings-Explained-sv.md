🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Klippinställningar förklarade

Öppna **Klippinställningar** från kartan på **[Översikt-fliken](Overview-Tab-sv)**. Allt styrs med
reglage (enkelt på en telefon), med en **live-förhandsvisning av klippvinkeln** som ritar ut klippränderna på dina
zoner medan du drar.

En enda **Spara alla inställningar**-knapp sparar hela panelen, och dina val **kommer ihåg** —
de studsar inte tillbaka till gamla värden, och de överlever en ny webbläsare.

> **Ingenting här ändrar en klippning som redan pågår.** *(v1.47.1)* Klipparen lagrar dessa
> inställningar och använder dem från **nästa** klippning — så fungerar maskinen, det är inte en begränsning
> i Toolkit. Vill du prova en annan inställning på gräs du klipper just nu: stoppa klippningen, spara och
> starta den igen. Tidigare versioner hade en **Tillämpa på klipparen**-knapp som antydde annat; den har
> tagits bort, tillsammans med uppdelningen i ”live”- och ”kart”-inställningar.

---

## 🔑 Den enda regel som avgör vart en inställning hamnar

> **Inget markerat → inställningarna är GLOBALA, för alla zoner.**
> **Zoner markerade på kartan → bara de värden som SKILJER sig från det globala blir de zonernas
> anpassade inställningar.** Allt annat fortsätter att följa det globala.

Det är samma regel som den officiella appen använder. Den gäller höjd, hastighet, vinkel, mönster, korsklippning,
banavstånd, kant och hinderinställningar.

**Om du sparar globala inställningar medan vissa zoner är anpassade får du frågan vad som ska göras** *(v1.51.7)*:
**Behåll anpassade** — varje zon behåller bara de värden den anpassat; alla andra inställningar på varje
zon följer det nya globala. **Skriv över zoner** — zonernas anpassade inställningar raderas på
klipparen så att alla zoner använder det globala, och en resultatruta visar vad klipparen faktiskt behöll.

**Toolkit och den officiella appen delar en enda uppsättning inställningar.** Båda läser och skriver samma
globala konfiguration och konfigurationer per zon på klipparen, och den senaste sparningen vinner, per zon. Ett globalt värde som sparas
i Toolkit visas i appen; ett globalt värde som ändras i appen plockas upp av Toolkit nästa
gång klipparen skickar sin karta.

Zoner med olika inställningar **klipps tillsammans i en och samma körning** — varje zon bär sina egna inställningar
på klipparen, så körningen behöver inte delas upp.

Inställningar per zon lagras ✅ **på klipparen**: banavstånd, mönster, korsklippningsvinkel, klippordning,
kantvarv och kantriktning, kantvarv runt förbjudna zoner, hinderdetektering, kantföljning, urladdning
utomhus, klipphöjd, klipphastighet och knivhastighet sparas alla till den zon du markerade. Zoner du
inte anpassat följer dina globala inställningar och ändras med dem. **Skanning av kartkonfiguration**
(Inställningar → Avancerat) listar, för varje zon, vad den lagrar på egen hand och vad den kommer att klippa med.

---

## Klippinställningarna ✅

Det här är riktiga inställningar på klipparen, så den officiella Lymow-appen ser dem också. Alla används från
din nästa klippning.

| Inställning | Anmärkningar |
|---|---|
| **Klipphöjd** | Klippaggregatets höjd. |
| **Klipphastighet** | Hur fort den kör medan den klipper. |
| **Banavstånd** | **25 / 30 / 35 cm** — de värden klipparen accepterar. |
| **Knivhastighet** | **Eco · Standard · Power · Turbo**, visas som fyra knappar med din inställning markerad *(v1.47.1)* — se nedan. |

**Färd i passager** ligger längst ned i panelen under sin egen rubrik: **klipphöjd i passager**,
**hinderdetektering i passager** (standard **Smart**) och **höj omnihjulen**. Dessa konfigurerar
passagerna själva, så de gäller hela maskinen — de tillämpas oavsett om du har zoner
markerade eller inte. De sparas av Toolkit och **tillämpas på nytt vid varje klippstart**, så de kan inte
smygvägen återgå till klipparens standardvärden.

### Knivhastighet är en nivå, inte ett varvtal

Klipparen accepterar **fyra knivnivåer** — **Eco**, **Standard**, **Power** och **Turbo**. Sedan
v1.47.1 är de fyra knappar tvärs över panelen med den du är inställd på markerad, så du kan
se din knivhastighet utan att öppna någonting.

Toolkit visar bara namnen, med flit. Tidigare versioner erbjöd ett varvtal (3000–6000 rpm),
som klipparen kapade till sitt maxvärde — vilket innebar att kniven gick på **Turbo hela tiden**
oavsett vad du ställde in. Det är åtgärdat; om du ställde in ett varvtal i en gammal version migreras det till
motsvarande nivå.

(Det **uppmätta** varvtalet kniven faktiskt roterar med är en separat, verklig avläsning — den finns i
diagnostiken under **[Avancerade data](Advanced-Data-Tab-sv)**.)

### Knivhastighet per zon ✅

Du kan ställa in en knivnivå **per zon**, och den lagras på klipparen med zonens övriga
inställningar, redo för nästa klippning av den zonen.

---

## Kartinställningarna ✅ *(sparas in i kartan när inga zoner är markerade)*

Dessa skrivs in i själva kartan, på samma varsamma sätt som den officiella appen gör:

> **Klipparen måste vara inaktiv**, och **bara det du ändrat skrivs** (läs-slå ihop-skriv) — så
> att en sparning av en inställning inte av misstag kan nollställa de andra.

| Inställning | Alternativ |
|---|---|
| **Klippvinkel** | **Optimerad**, eller en fast vinkel 0–180° |
| **Korsklippningsvinkel** | Korsningsvinkeln som Schackbräde använder |
| **Färg för korsklippning** | Färgen som kartan målar korsningssvepet med (v1.47) |
| **Genomskinlighet för korsklippning** | Hur genomskinlig den färgen är, så att du kan jämföra de två svepen (v1.47) |
| **Banavstånd** | **25 / 30 / 35 cm** (de värden klipparen accepterar) |
| **Klippordning** | **Mitten först**, **Kanten först**, eller **Endast mitten** |
| **Kantvarv** | Hur många kantvarv |
| **Kantriktning** | **Medurs**, **Moturs**, eller **Slumpmässigt** |
| **Kantvarv runt förbjudna zoner** | Varv runt förbjudna områden |
| **Hinderundvikning** | På/av |
| **Hinderdetektering vid kanten** | På/av |
| **Kantföljning** | **Exakt** eller **Förskjutning** |
| **Urladdning utomhus** | På/av |

**Var och en av dessa bekräftas på klipparen efter att den skrivits** — inklusive inställningar satta till
sitt ”avstängda” värde eller noll. Det spelar roll: de brukade tyst tappas bort på vägen till
klipparen, så att välja ”Kanten först” (eller stänga av något) verkade sparas men aldrig
tillämpades i verkligheten. Om en skrivning inte bekräftas säger Toolkit till i stället för att påstå att det lyckades.

---

## 🎨 Klippmönster ✅

| Mönster | Vad det gör |
|---|---|
| **Sicksack** | Den vanliga fram-och-tillbaka. |
| **Schackbräde** | Korsklippning / schackmönster — två korsande omgångar, i din valda korsningsvinkel. |
| **Adaptiv sicksack** | Sicksack som anpassar sig efter zonens form. |

Schackmönstret skickas med exakt den kombination av inställningar klipparen behöver för att lägga
ut båda de korsande omgångarna korrekt — verifierat på en riktig maskin. Om Schackbräde aldrig verkade
fungera för dig förut är det därför.

### Se vad korsningssvepet täckte *(v1.47)*

En korsklippning klipper samma zon **två gånger, i två riktningar**. Båda brukade målas i samma
gröna, så det gick inte att avgöra om det andra svepet hade missat en rand.

Korsningssvepet målas nu i **sin egen färg** — orange som standard — ovanpå det första.
Överallt där det ännu inte nått fram visas det som klippt undertill, så en miss syns tydligt medan det
fortfarande är värt att göra något åt.

Både färgen och **hur genomskinlig den är** ligger precis intill **Korsklippning**-kryssrutan, här och
i panelen för flera omgångar. Det är en och samma inställning: ändra den på ena stället och det andra följer med. Skruva
ned genomskinligheten för att se det första svepet genom det andra och jämföra dem.

Båda färgerna ligger kvar på kartan efter klippningen — genom en slutförd klippning, en avbruten, och en återgång
till laddstationen. När en ny klippning startar rensas färgen **bara för de zoner den klippningen faktiskt kommer att klippa**;
allt annat ligger kvar som du lämnade det. 🗑️-knappen rensar fortfarande allt för den klipparen.

> **Åtgärdat i v1.47.1:** i v1.47.0 kunde den här färgen dyka upp på en klippning som **inte** var en korsklippning —
> kartan målade grönt medan klipparen klippte, och färgade sedan om en del av det orange bakom maskinen. Den
> behandlade en vanlig omgångsgräns (från mitten till kantvarven, eller att gå vidare till nästa
> zon) som början på ett korsningssvep. Korsningsfärgen används nu bara där zonen faktiskt
> är inställd på korsklippning. Om du har orange från detta rensas det av sig självt när du uppdaterar — din
> täckning påverkas inte.

---

## ⧉ Klippning i flera omgångar (ikapp) 🧰

För högt eller förvuxet gräs — klipp samma zoner flera gånger i en och samma körning och ta ned gräset
gradvis i stället för att skalpera det. Fullständig beskrivning på sidan **[Översikt-fliken](Overview-Tab-sv)**.

**Varje omgång bär sina egna tre inställningar:**

| Per omgång | |
|---|---|
| **Klipphöjd** | hur lågt den omgången går |
| **Klipphastighet** | långsammare klipper bättre i tjockt gräs och är skonsammare mot knivmotorn |
| **Knivhastighet** | Eco / Standard / Power / Turbo för den omgången |
| **Banavstånd** | hur långt isär den omgången lägger sina linjer (25/30/35 cm) — kör bredare tidigt för att ta bort huvudmassan, tätare på finishen |

Så en körning i två omgångar kan krypa genom den första omgången på Turbo och 4", för att sedan avsluta snabbare och tystare
på 2". Dina vanliga inställningar återställs automatiskt när körningen tar slut.

**Zoner som är större än en laddning fungerar.** Om batteriet tar slut mitt i en omgång dockar klipparen,
laddar och slutför den omgången själv (dess beteende Automatisk laddning och återupptagning) — körningen håller kvar
och nästa omgång skickas först när den nuvarande omgången verkligen tar slut. Översikten visar
”Omgång 1 av 2 pausad — laddar” medan den väntar. Om Automatisk laddning och återupptagning är avstängt på klipparen
väntar körningen vid laddstationen tills du själv återupptar den oavslutade omgången.

### Korsklippa en omgång

Ställ in det **i själva panelen för flera omgångar**, under Kant — kryssa i **Lägg till en korsklippning
(schackmönster)** och välj:

- **Endast sista omgången** — det vanliga valet. Vanliga omgångar tar ned gräset; finishomgången är
  korsklippt på din slutliga höjd.
- **Endast första omgången**
- **Varje omgång**

Korsningsvinkeln ställs in där också. En korsklippt omgång växlas automatiskt till klippvinkeln **Optimerad**,
eftersom schackmönstret kräver det på den här klipparen — en fast vinkel gör att den
klipper en omgång och dockar. Ditt vanliga mönster återställs när körningen är klar.

**Klippvinkel för vanliga omgångar** låter de icke-korsande omgångarna använda en fast vinkel även medan du
korsklipper, och **Klipp varje omgång i en annan vinkel** fördelar ut omgångarna *från* din vinkel (inte
från 0°). Den rutan är otillgänglig bara när det inte finns något att rotera från — en Optimerad vinkel utan
någon korsklippningsomgång.

## 🔄 Justera klippvinkelförskjutning — lägg aldrig samma ränder två gånger 🧰

Bredvid **Klippning i flera omgångar** på Karta-fliken finns **Justera klippvinkelförskjutning**. Slå på den så
**förskjuter klipparen sin klippvinkel en aning efter varje slutförd klippning**, så att den aldrig klipper i samma
riktning två gånger i rad — resultatet jämnas ut och hjulspår blir mindre troliga.

Den fungerar **per zon, precis som alla andra klippinställningar**: **markera zoner** på kartan för att ställa in
den för bara de zonerna, eller **markera ingenting** för att ställa in **standard för alla andra zoner**. En zon
som du har anpassat vinner alltid över standarden.

- **Rotera varje klippning med** — hur många grader varje klippning ska förskjutas (**1–179°**). Vinkeln slår runt vid 180°.
- En zon som är inställd på **Optimerad** roterar från den riktning klipparen skulle välja, så att även
  zoner med automatisk vinkel varierar.
- **Schackbräde**- och **Adaptiv sicksack**-zoner lämnas ifred — de mönstren väljer sin egen
  riktning.
- **Återställ rotation** återför varje berörd zon till dess ursprungliga vinkel; rotationen fortsätter sedan därifrån.

Den körs **i stället för** en ikapp-körning med flera omgångar, inte vid sidan av. **[Schemaläggaren](Calendar-and-Scheduling-sv)**
har samma idé för återkommande klippningar: **Rotera klippvinkeln varje körning** låter dig nu välja rotationen
per körning (1–179°) i stället för fasta 30°.

## Praktiska recept

**”Gräset växte mig över huvudet.”**
Flera omgångar, 3 omgångar, höjder som trappas ned (t.ex. hög → mellan → din vanliga höjd), kryssa i
*Klipp varje omgång i en annan vinkel*, Kant = *Endast sista omgången*.

**”Jag vill ha ränder som inte sliter in ett mönster i gräsmattan.”**
Slå på **Justera klippvinkelförskjutning** på Karta-fliken och välj hur många grader varje klippning ska förskjutas; eller använd för
schemalagda klippningar **[schemaläggarens](Calendar-and-Scheduling-sv)** **Rotera klippvinkeln varje körning**
med den rotation du vill ha.

**”En zon är sträv och en är ett paradnummer.”**
Markera den sträva zonen → sätt en högre klipphöjd, Power-kniv, bredare banavstånd → Spara. Markera
inget → sätt dina vanliga inställningar som globalt standardvärde → Spara (välj **Behåll anpassade** när
frågan kommer). Båda zonerna klipps i en och samma körning, var och en med sina egna inställningar.

**”Den skalperar nära kanten.”**
Prova **Kantföljning: Förskjutning** och färre kantvarv, och kontrollera klipphöjden i just den
zonen.

**”Schackmönstret syns inte.”**
Mönster = **Schackbräde**, och sätt en **korsklippningsvinkel** som tydligt skiljer sig från
huvudklippvinkeln (45–90° isär läses bäst).


## Ett mönster du aldrig valt visas i förhandsvisningar?

Klipparen behåller sina inställningar tills något skriver om dem — så en korsklippning du ställde in för
länge sedan (i Toolkit eller den officiella appen) kan fortfarande vara LAGRAD på klipparen även om ingenting
i Toolkit väljer den. Sedan v1.51.1 visar förhandsvisningarna och mönsterrutan det lagrade
tillståndet ärligt. Så här rensar du det: avmarkera alla zoner, öppna Klippinställningar, välj **Sicksack**,
**Spara** — klipparen skrivs om och alla förhandsvisningar blir rena, permanent.
