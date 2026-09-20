🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Kartor, zoner och säkerhetskopior

Din karta — zoner, passager, förbjudna zoner, laddstationen och RTK-basen — finns på klipparen och i ditt
Lymow-konto. Toolkit läser den live, ritar upp den korrekt och ger dig verktyg för säkerhetskopiering och
återställning som den officiella appen saknar.

> **Toolkit skapar eller redigerar inte kartans geometri.** Att rita zoner, dela och slå ihop
> dem och ställa in förbjudna zoner görs fortfarande i den officiella Lymow-appen (det är ett Bluetooth-
> kartläggningsjobb). Det Toolkit lägger till är allt *runt* kartan: namngivning, säkerhetskopiering,
> återställning, kopiering mellan klippare och klippning över flera kartor.

## Att välja och klippa zoner ✅

Tryck på zoner på kartan för att välja dem, och använd sedan den flytande **Klipp**-knappen.

**Det finns inga konstlade begränsningar.** Toolkit låter dig välja och klippa **vilken** zon som helst — inklusive
zoner över mer än en karta, och zoner du precis slagit ihop i den officiella appen som ännu inte har något
namn. Zoner gråmarkeras aldrig som "onåbara". En zon går att klippa så snart **klipparen**
har den aktiverad, samma regel som den officiella appen använder. Om klipparen verkligen inte kan nå
någonstans rapporterar *den* "Zonen kan inte nås" — det avgörandet hör till Lymows
firmware, inte Toolkit.

**Ditt urval överlever att appen stängs.** Från v1.46.2 gäller att om du väljer zoner, startar klippningen och sedan
stänger Toolkit, så tar en omstart tillbaka de valda zonerna **med sina klippordningsnummer**, så
länge klippningen pågår. Bara zoner som finns på den karta som just nu är laddad återställs, och en
klippning du startat från den officiella appen återställs från klipparens egen zonlista. När klippningen är klar
återställs ingenting — ett avslutat uppdrag målar aldrig om sitt urval.

## Byt namn på en zon ✅ — inget Bluetooth behövs

Välj **en** zon och tryck på **Byt namn…**. Namnet skickas till klipparen via molnet — samma
kanal som den officiella appen använder — och Toolkit **läser sedan tillbaka kartan** och bekräftar
att det nya namnet verkligen tillämpades innan den säger att det fungerade.

Det är särskilt praktiskt för en nyss sammanslagen zon som ännu inte har något namn, så att du kan hitta den
lätt senare. Namnbytet syns i den officiella appen också.

## 🧩 Använd flera kartor — klipp över mer än en karta 🧰

Klipparen håller **en aktiv karta i taget**, vilket är anledningen till att den officiella appen inte kan klippa över
kartor alls. Toolkit går runt det:

1. Slå på **Använd flera kartor** och lägg en annan sparad kartas zoner över den aktuella.
2. Tryck på zoner på **båda** kartorna, i den ordning du vill ha dem klippta.
3. Starta klippningen — den körs som **ett uppdrag**.

Bakom kulisserna grupperar Toolkit zonerna per karta och sekvenserar dem: dockar (en säker punkt
som är gemensam för alla kartor), byter aktiv karta, klipper den gruppen, och vidare till nästa.

> **Krav:** båda kartorna måste använda **samma laddstation**. De får använda **olika RTK-baser**
> *(v2.6-beta)*: varje sparad karta registrerar vilken bas den gjordes med, och när körningen byter till en karta
> som gjorts med en annan bas kopplar Toolkit klipparen till den basen, väntar på att klipparen bekräftar
> det, och väntar sedan på RTK-länken innan klippningen. Om klipparen vägrar kopplingen stoppas körningen och
> talar om varför. En stor tomt med flera baser kan klippas i en enda körning.

Eftersom det här styrs av Toolkit måste Toolkit förbli igång under hela körningen. Det finns
en **avbryt**-kontroll om du behöver stoppa den halvvägs.

## 💾 Kartsäkerhetskopior ✅

I **[Inställningar](Settings-Tab-sv)** → Kartor:

| Åtgärd | Vad den gör |
|---|---|
| **Säkerhetskopiera aktuell karta** | Sparar en kopia av klipparens aktuella karta |
| **Namnge en säkerhetskopia** | Ge den något meningsfullt — "Vår, före sammanslagning" |
| **Återställ** | Skjut tillbaka en sparad karta till klipparen — och koppla den RTK-bas den gjordes med, om den skiljer sig från den som är kopplad nu |
| **Kopiera mellan klippare** | Flytta en karta till en andra klippare som delar samma RTK-bas |

Du kan också välja vilken **passage** en säkerhetskopia använder vid återställning.

### När du bör säkerhetskopiera

- **Innan du kartlägger om eller slår ihop zoner** i den officiella appen. Kartläggningsmisstag är jobbiga att
  ångra, och en säkerhetskopia tar sekunder.
- **Före en firmware-uppdatering.**
- **Innan du avinstallerar Toolkit**, om du vill behålla kopior (se
  **[Avinstallera](Uninstalling-sv)**).
- Då och då, bara för säkerhets skull. Din karta representerar verkliga timmar av att gå kanten.

### Att återställa

Att återställa ersätter klipparens aktuella karta. Klipparen bör vara **inaktiv och dockad** när du gör
det. Efter en återställning, låt Toolkit läsa om kartan — du ser zonerna ritas om — innan du
startar en klippning.

Varje säkerhetskopia i listan visar vilken **RTK-bas** den gjordes med och om det är den bas som
klipparen är kopplad till nu *(v2.6-beta)*. Att återställa en karta som gjorts med en annan bas kopplar den basen
automatiskt, samma kommando som Lymow-appen skickar när du parar en bas; Toolkit väntar på
att klipparen bekräftar det och talar om resultatet för dig. Om klipparen vägrar stannar den kvar på sin nuvarande
bas.

> ⚠️ **Att kopiera en karta till en annan klippare fungerar bara om båda klipparna använder samma RTK-bas**, eftersom
> kartans koordinater är relativa till den basens position i verkligheten. Kopiera en karta till en klippare
> på en annan bas och zonerna hamnar på fel plats på marken.

## Var dina kartdata finns, och varför de är känsliga

Din karta är din tomts **GPS-gräns**. Toolkit håller den på din egen dator:

| Plattform | Plats |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | i installationsmappen |
| Docker | mappen `./data` bredvid `docker-compose.yml` |
| Home Assistant | tilläggets mapp för beständiga data |

> 🔒 **Klistra aldrig in rå kart- eller GPS-data i ett offentligt ärende, foruminlägg eller en Facebook-kommentar.**
> Det är platsen för ditt hem. Se
> **[Rapportera buggar och säkerhetsproblem](Reporting-Bugs-and-Security-sv)**.

## Att rikta in satellitfotot 🧰

Satellitbilder ligger oftast någon meter fel, vilket gör att dina zoner ser fel ut även
när de är perfekta. På kartan, klicka på **🔓 Lås / justera bild**, dra **fotot** tills
det stämmer med dina riktiga zoner, och lås det sedan igen.

**Dina zoner flyttas aldrig — bara bakgrundsbilden gör det.** Inriktningen kommer ihåg per
klippare.


### 🗺️ Vägnamn på satellitkartan *(v1.46)*

Med både **Satellit** och **Vägkarta** påslagna får du en hybridvy: vägar och ortnamn
ritade över flygfotot, så att du kan se gräsmattan och ändå se vilken väg som är vilken. Med
satellit av är Vägkartan bakgrunden som förut. Med båda av får du en enkel bakgrund som
fungerar helt offline.

Etiketterna flyttas aldrig av **🔓 bildjusteringen** — den förskjuter *fotot* så att det stämmer med dina
zoner, och etiketterna ligger redan på rätt plats.


## Säkerhet med flera klippare 🔒

Varje klippares karta hålls strikt isolerad. **Ingen kartändring, och ingen klippning, kan skickas förrän den
klipparens egen live-karta har kommit** — så ett kommando kan aldrig verka på en annan klippares karta, vilket skulle
kunna få en robot att tappa sin position.

Från v1.46.2 sitter kartområdet inte längre tomt medan det pågår. Din **senast sparade karta för den här
klipparen** ritas upp med en gång, märkt *"Visar din senast sparade karta — väntar på klipparens
aktuella karta innan några ändringar…"*, och ersätts i samma stund som live-kartan strömmar in. Varje kart-
åtgärd förblir låst till dess, precis som förut — du kan titta, men du kan inte ändra något eller
starta en klippning mot en karta som klipparen inte bekräftat.

Om den strömmen avbryts **frågar Toolkit nu igen på egen hand** i stället för att fastna på
"Laddar den här klipparens aktuella karta…" i all oändlighet. Det tillståndet brukade vara vanligast direkt efter
en uppdatering, och krävde att den officiella appen öppnades för att brytas.
