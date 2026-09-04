🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# RTK- och länkvärmekartor

Två oberoende värmelager på kartan, vart och ett med sina egna ⚙️-inställningar. Visa det ena, båda eller
inget. De finns 🧰 bara i Toolkit, de byggs upp av **varje klippning du gör**, och de ger **ingen
extra molnanvändning** — datan flödar redan.

De svarar på två olika frågor, och att veta vilken som är vilken sparar en hel del gissande.

## Först: de två saker som kan gå fel

Din klippare positionerar sig med **RTK-GPS**: den tar emot satellitsignaler *och* en korrektionsström
från din **RTK-basstation**, som skickas över en **LoRa-radiolänk**. Båda måste fungera.

| Lager | Frågan det svarar på | Vanlig orsak till en dålig fläck |
|---|---|---|
| 🛰 **Precisionsvärme** | *Ser klipparen himlen tillräckligt bra här?* | Träd, byggnader, staket, signal som studsar mot väggar |
| 📡 **Länkvärme** | *Hör klipparen fortfarande basstationen här?* | Avstånd, terräng, en vägg eller sluttning mellan bas och klippare |

**En klippare som kör utanför gränsen har oftast ett länkproblem, inte ett precisionsproblem.** När
radiolänken bryts slutar korrektionerna komma fram och positionen driver iväg.

## 🛰 Precisionsvärme

Ett färgat rutnät som visar hur bra **satellitpositionens (RTK) fix** är över hela din tomt —
skarp / försämrad / dålig.

Använd den för att:

- **Placera din RTK-bas.** Flytta den, klipp, jämför. Det är det snabbaste sättet att hitta en verkligt
  bättre plats i stället för att gissa.
- **Hitta problemhörn** — den där rabatten under träden där den alltid blir ryckig.
- **Avgöra var du ska lätta på eller strama åt gränserna** (nedan).

## 📡 Länkvärme

Hur frisk **radiolänken bas ↔ klippare** är på varje plats. Det är den här som hittar
**döda kommunikationszoner** och de verkliga **räckvidds- och terränggränserna** för din installation.

Om ett avlägset hörn konsekvent är rött här hjälper ingen GPS-finjustering i världen — klipparen hör inte
sin bas där. Flytta basen högre upp eller mer centralt, eller acceptera att det hörnet behöver en annan
lösning.

## Så läser du dem

- Båda väger **nyare klippningar tyngre**, så en **ihållande** död zon syns tydligt
  medan en enstaka störning bleknar bort. Det är med flit — det hindrar en dålig eftermiddag från att
  fläcka kartan för alltid.
- **Håll muspekaren var som helst** för att läsa av de exakta värdena för den platsen.
- **Välj dina egna färger** för varje band från en palett — ingen hexkod behövs.
- De målar bara **där klipparen faktiskt har kört**. Tomma ytor betyder ingen data ännu, inte
  bra data.

## 📡 Automatisk avbrottslogg 🧰

Om din klippare **slumpmässigt tappar RTK-länken och går offline** — och sedan kommer tillbaka några minuter senare,
ibland efter att ha kört utanför gränsen — fångar den här upp det åt dig.

Verktyget registrerar **varje avbrott och återhämtning på egen hand**, med:

- en **tidsstämpel**
- **platsen** där det hände
- **länkvärdena** vid tillfället

Så ett sällsynt, slumpmässigt bortfall fångas **utan att du sitter och tittar på en diagnostik-
skärm och väntar på det**. Läs det i **Länkvärme ⚙️**.

Det här är det enskilt mest användbara att bifoga när du rapporterar ett problem med att "min klippare
går hela tiden offline".

## 🛰 Precisionsgränser för RTK per zon 🧰

Du kan ställa in **hur exakt GPS-fixen måste vara innan verktyget pausar klipparen** — och ställa in den
**separat för varje zon eller passage**.

Varför det spelar roll: en enda global tröskel tvingar fram ett omöjligt val om din tomt är blandad.
Striktnog för remsan intill vägen betyder att klipparen stannar hela tiden på det öppna fältet;
löst nog för fältet betyder inget verkligt skydd där det räknas.

Så:

- **Lösare** i vidöppna områden där ett ögonblick av drift är ofarligt.
- **Striktare** nära en väg, en avsats, en damm eller en rabatt.
- Där zoner **överlappar** gäller den **striktaste** gränsen.
- Det finns en **radie runt laddstationen där kontrollen hoppas över**, eftersom fixen normalt är
  dålig precis vid laddstationen — utan den frizonen skulle vakten hindra klipparen från att någonsin
  åka ut.

**Så ställer du in en:** markera zonerna eller passagerna på kartan **först**, öppna sedan ⚙️, ställ in
värdet och tryck på **Spara gräns för valda**. Sparade poster visar en 📍-symbol när du för muspekaren över dem på
kartan. **Rensa åsidosättning för valda** sätter tillbaka dem på den globala gränsen. Utan något markerat
är värdet du ställer in *det* globala gränsvärdet.

### Ställa in siffrorna

Gränsen och laddstationsradien använder **▼ ▲-knappar med en ruta du kan skriva i**, inte ett skjutreglage. Håll
en knapp nedtryckt för att flytta snabbt; stegstorleken blir finare ju mindre talet är, så 0,05 m är lika lätt att
pricka in som 87 m — vilket ett skjutreglage som spänner över hela intervallet aldrig kunde, särskilt med en tumme.

**Båda går upp till 100 m.** Det låter absurt för en gräsmatta, och för en gräsmatta är det det. Det finns för laddstationer
inuti ett garage, en lada eller instucken bakom huset, där klipparen kan rapportera *tiotals meter* av
osäkerhet tills den backar ut i det öppna. Att sätta en så hög gräns är i praktiken att säga
"vakta inte här" — vilket är precis rätt på en plats som klipparen ändå navigerar på sin kamera.

> **Om du har satt en lös gräns någonstans och den ändå pausar**, se till att du är på v1.39 eller
> nyare. Före det fick en mycket dålig avläsning verktyget att betrakta större delen av din tomt på en gång
> och sedan tillämpa den striktaste gräns det hittade någonstans — så den lösa gränsen du satte för just den
> platsen kunde aldrig träda i kraft. Gränsen för platsen där klipparen faktiskt befinner sig nu vinner.

## 📡 Länk (LoRa)-pausning per zon 🧰

Samma idé, tillämpad på **radiolänken** — och för de flesta är det här den mer användbara.

LoRa-döda punkter följer **terrängen**, inte din gräsmatta. Bakom ett skjul, nerför en sluttning, förbi en sten-
mur: länken faller där varenda gång, och på massor av de platserna fortsätter klipparen att
spåra alldeles utmärkt på sin kamera. Att stoppa klippningen där handlar inte om säkerhet, det är bara ett
avbrott. Men två zoner bort, intill en väg, är en tappad länk verkligen ett skäl att stanna.

Så varje zon och passage kan ställas in på ett av tre beteenden:

| Beteende | Vad som händer där |
|---|---|
| **Pausa som vanligt** (standard) | Använder din globala inställning för länkvakt |
| **Endast vid fullständigt avbrott** | Ett verkligt bortfall pausar fortfarande; en enbart *svag* länk ignoreras **här** |
| **Pausa aldrig här** | Länkvakten är helt av för den platsen |

- Markera zoner/passager på kartan, öppna 📡 **Länkvärme ⚙️**, välj beteende, tryck på
  **Spara beteende för valda**. Sparade platser visar en 📡-symbol när du för muspekaren över.
- Där klipparen kan befinna sig i mer än en åt gången gäller det **striktaste** valet — ett
  undantag åsidosätter aldrig en striktare granne.
- En inställning per zon kan bara någonsin vara *lösare* än din globala, aldrig striktare.
- **Hoppa över nära laddstationen** fungerar här också, av samma skäl som precisionsvakten: en laddstation i en
  byggnad är en permanent död punkt, och att pausa där strandar klipparen på den enda plats den
  måste kunna köra ut från.

> **Börja snävt.** Undanta den specifika döda punkt du har bekräftat på länkvärmekartan — inte en
> hel halva av tomten. Vakten finns eftersom en klippare som tappar korrektionsdata kan driva ut
> över gränsen, och varje undantag är en plats där det inte kan hända.

Vakterna som agerar på allt detta — pausar och återupptar klippningen — finns på sidan
**[Säkerhetsvakter och automatisk återhämtning](Safety-Guards-and-Auto-Recovery-sv)**.

## Ett praktiskt arbetsflöde

1. **Klipp normalt i en vecka eller två.** Låt båda värmekartorna fyllas i.
2. **Titta på Länkvärme först.** Ett område som är genomgående dåligt är ett problem med basplacering
   eller terräng — åtgärda det innan du finjusterar något annat.
3. **Titta sedan på Precisionsvärme.** Ihållande dåliga fläckar under träd eller bredvid huset är
   fysik; planera runt dem.
4. **Sätt precisionsgränser per zon** — strikt där ett misstag är dyrt, löst där det inte är det.
5. **Undanta de bekräftade LoRa-döda punkterna** — de som Länkvärme visar röda varje gång, där du
   vet att klipparen fortsätter fint. Använd *Endast vid fullständigt avbrott* först; ta till *Pausa aldrig här*
   bara där inte ens ett fullständigt avbrott orsakar problem.
6. **Slå på skydden** i varje värmekartas ⚙️-fönster så att klipparen faktiskt pausar i stället för att klippa i
   blindo. Varje skydd fungerar på egen hand — inget i Inställningar behöver vara på, och fönstret visar live vad
   skyddet ser och skulle göra.
7. **Kolla avbrottsloggen** efter varje incident med att "den gick offline igen".

## Relaterat

- Livesiffror och RTK-inspelaren: **[Avancerade data](Advanced-Data-Tab-sv)**
- Vad som pausar och återupptar klippningen: **[Säkerhetsvakter](Safety-Guards-and-Auto-Recovery-sv)**


## 🛰 Områden med flytande och ingen fix *(v1.46)*

Två extra färger vid sidan av de tre precisionsfärgerna, påslagna tillsammans med **Visa områden med
flytande/ingen fix**. De svarar på en annan fråga än precisionsfärgerna: inte *hur snäv var fixen*, utan
*fanns det någon användbar fix alls*.

- **Flytande fix** — klipparen lyckades bara med en delvis fix där, ungefär 40 cm i stället för centimeter.
  Vanligen träd, en vägg eller ett tak som skär ner dess sikt mot himlen.
- **Ingen fix** — ingen RTK-lösning: antingen inget alls från satelliterna eller bara vanlig GPS,
  noggrann på meternivå — lika oanvändbar för att klippa mot en gräns.

**Punkter utan fix registrerades aldrig före v1.46.** De har ingen precisionsavläsning att lagra, så
kartan släppte dem helt enkelt — vilket innebar att det enda mest sevärda var det enda som saknades. De
registreras nu, och de påverkar **inte** siffrorna för genomsnittlig och värsta precision som visas i
värmekartsinställningarna, eftersom de aldrig mätte precision.

De två färgerna målar **ovanpå** precisionsfärgerna, så en fläck utan fix döljs aldrig under
en. De fungerar också på egen hand: stäng av precisionsvärmen och lämna dessa på, så visas bara områdena med
flytande och ingen fix.
