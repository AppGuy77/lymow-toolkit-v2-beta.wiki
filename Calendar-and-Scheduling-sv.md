🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt)

# 🗓️ Kalender och schemaläggning

Fliken som den officiella appen saknar: en riktig kalender med klipphistorik, en fräschhetskarta som talar
om vad som står på tur, och en schemaläggare med regler som klipparen själv inte klarar.

> ### 🖥️ Scheman körs från *din dator*
> De här avancerade reglerna — sekvenser samma dag, jämna/udda dagar, inställningar per uppdrag, flera kartor,
> vinkelrotation — finns inte på klipparen, så Toolkit startar varje klippning vid rätt tidpunkt
> från den maskin den är installerad på. **Webbsidan behöver inte vara öppen**, men
> programmet måste vara igång. Om Toolkit är avstängd (eller datorn sover) vid den
> schemalagda tiden startar den klippningen inte. På Windows och Linux ställer installationsprogrammen in detta som en
> bakgrundstjänst som alltid är på; Docker och Home Assistant löser det genom att köra containern.

## Kalender med klipphistorik 🧰

En **Dag / Vecka / Månad**-kalender över dina **slutförda klippningar**, hämtad från ditt Lymow-kontos
riktiga klipphistorik — samma data som den officiella appen använder.

Varje dag visar vilka zoner som klipptes. Tryck på en för att se:

- **slutförd andel i %**, **yta**, **körtid** och **använt batteri**
- en **miniatyrbild av exakt den bana klipparen körde**, med varje zons verkliga **klippvinkel** inritad
  på den

**Allt spåras per zon.** Varje zon i en klippning får sin egen gröna/orange/röda fräschhetsfärg
— dagar sedan *just den* zonen senast klipptes, räknat från i dag — och postens övergripande färg följer
dess **mest försenade zon**. Så en zon som klipptes om i går kan visas grön inuti förra veckans klippning.

Klippningar märks **Slutförd** eller **Avbruten**, och **bara verkligt slutförda klippningar räknas**
in i fräschhet och historik.

## 🌱 Fräschhetslager

På kartan färgar reglaget **Fräschhet** varje zon efter **hur länge sedan den senast klipptes
helt**:

- 🟢 **grön** — nyligen klippt
- 🟠 **orange** — börjar bli dags
- 🔴 **röd** — försenad, eller aldrig klippt

Du bestämmer dagströsklarna. Det är det snabbaste sättet att se vad som behöver klippas härnäst. Håll muspekaren över en zon
för ett 🗓 **”Senast klippt”**-datum.

Slå på **Avancerat** för att räkna in **alla klippare på ditt konto**, så att en delad zon räknas
oavsett vilken klippare som klippte den senast.

> **Den gissar aldrig.** Fräschhet räknar bara zoner som en **slutförd** klippning faktiskt
> rapporterade att den klippte. En klippning som inte rapporterade någon zonlista färgar *ingenting* — Toolkit
> antar inte att ”den gjorde nog allt”. Därför kan en zon förbli röd tills en klippning verkligen
> täcker den.

Ditt på/av-val kommer ihåg och kontrolleras på nytt varje gång du ansluter eller byter klippare.

> ### ⏳ Varför första laddningen tar en stund
> Kalendern och Fräschhet är inte fejkade — de läser din **riktiga klipphistorik från Lymows
> moln**, sida för sida, plus detaljerna per klippning för varje klippning. Toolkit gör det så snabbt
> den kan (en återanvänd anslutning, cachning, parallell laddning) och **värmer upp båda i samma stund som du
> ansluter**, så de brukar vara redo redan innan du öppnar dem. En nyss avslutad klippning dyker upp
> direkt. Men vid en första öppning, eller en långsam internetlänk, får du räkna med en kort laddningssnurra. Att låta
> Toolkit vara igång håller den varm.

## 📅 Schemaläggaren

Börja med **Schemalägg en klippning** på antingen fliken Översikt eller Kalender.

### Upprepningsregler

- **En gång**, **veckovis** eller **jämna/udda dagar**.
- **Flera klippningar samma dag**, som körs **en efter en** — nästa startar när
  den föregående är klar. (Hur lång en klippning blir går inte att veta i förväg, så att kedja dem är det
  enda sättet att göra det här på rätt sätt.)

### Inställningar per uppdrag

Varje schemalagt uppdrag kan bära sina egna inställningar för klipphöjd, klipphastighet, knivhastighet, mönster, banavstånd,
kantvarv och riktning, hinder och passager, klippvinkel och
schackmönster — eller så använder det bara dina sparade inställningar. Se
**[Klippinställningar förklarade](Cutting-Settings-Explained-sv)**.

> ⚠️ **Kontrollera knivhastigheten på scheman som skapats före v1.45.2.** Knivhastighetslistan här låg på en
> äldre numrering, så att välja **Power** schemalade i själva verket **Eco**, och **Turbo** schemalade
> **Standard**. Det är åtgärdat — men ett schema som sparats med den gamla listan går inte att skilja från ett
> korrekt, så det läses som Eco eller Standard tills du öppnar uppdraget och väljer hastigheten på nytt.

### Trevliga detaljer

- **Rotera klippvinkeln varje körning** med ett värde du väljer (1–179°, var fast 30°),
  så att den inte lägger exakt samma ränder varje gång — bättre för gräsmattan och mindre synligt slitage.
- **Schemalägg över flera kartor** i ett och samma uppdrag.
- **Hoppa över** ett enskilt tillfälle, eller **Ta bort** en hel serie.
- En pågående schemalagd klippning kan **stoppas på ett säkert sätt** — den dockar först när det är det rätta
  att göra.

### Den känner till dina scheman i den officiella appen också

Toolkit **läser de scheman du skapat i den officiella Lymow-appen**, visar dem i
kalendern, **varnar dig när ett krockar med en klippning i Toolkit**, och kan **ta bort** ett
schema från den officiella appen åt dig. Det undviker det klassiska problemet med att två schemaläggare slåss om samma
klippare.

## 🔁 Klipp igen

På vilken klippning som helst i kalendern kör **Klipp igen** antingen om exakt samma zoner **nu**, eller
öppnar schemaläggaren **förifylld** med den klippningens zoner och inställningar.

## Felsökning av scheman

**En schemalagd klippning kördes inte.** I sannolikhetsordning:

1. **Toolkit var inte igång** vid den tidpunkten — datorn avstängd, i viloläge, tjänsten stoppad eller
   containern nere. Det här är den överlägset vanligaste orsaken.
2. **Tidszon.** Scheman utlöses vid sin **lokala** tid, inställd i **Inställningar → Tidszon** — en
   egen sektion sedan v1.45.0, och värd att kontrollera först. Den zonen avgör också **vilken dag** varje
   klippning hamnar under i den här kalendern; före v1.45.0 användes webbläsarens zon, så en
   klippning sent på kvällen kunde hamna på fel dag.
3. **Klipparen kunde inte starta** — dockad med ett fel, lågt batteri, eller att "klipp i regn" var avstängt
   under regn. Kontrollera **Händelseloggen** i **[Avancerade data](Advanced-Data-Tab-sv)**.
4. **Ett tidigare uppdrag samma dag hade inte avslutats** — kedjade uppdrag väntar på det föregående.
5. **Konkurrens om anslutningen** — om den officiella appen eller en andra Toolkit-installation höll
   ditt kontos enda tillåtna anslutning. Se **[Felsökning](Troubleshooting-sv)**.

**Händelseloggen** registrerar vad som hände, på vanlig svenska, och det är rätt ställe att titta
först.
