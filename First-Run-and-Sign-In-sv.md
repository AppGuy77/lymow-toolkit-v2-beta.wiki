🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Första start och inloggning

Det finns **två separata inloggningar**, och att blanda ihop dem är den vanligaste förvirringen vid första starten:

1. **Ett lösenord för instrumentpanelen** — det hittar du på själv vid första starten. Det skyddar Toolkits egen webbsida, eftersom sidan är nåbar från ditt nätverk.
2. **Ditt Lymow-konto** — samma e-postadress och lösenord (eller Google- eller Apple-konto) som du använder i den officiella Lymow-appen. Det är det som låter Toolkit se och styra din klippare.

## Steg 1 — Öppna instrumentpanelen

| Var du installerade det | Adress |
|---|---|
| Windows | `http://localhost:8787` (eller skrivbordsgenvägen) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, eller länken som `install.sh` skrev ut |
| Docker | `http://localhost:8787` |
| Home Assistant | **Öppna webbgränssnitt** på tilläggets sida |

Från en telefon eller en annan dator använder du `http://<den-datorns-IP>:8787`.

## Steg 2 — Ange ditt lösenord för instrumentpanelen

Vid första starten ber den dig skapa ett lösenord. Välj ett **starkt** — det är det enda som står mellan din klippare och vem som helst annars som kan nå den adressen, och det är också det som skyddar länken för åtkomst hemifrån om du slår på den senare.

Du förblir inloggad i den webbläsaren efteråt; du behöver inte skriva det hela tiden.

**Så lagras det.** Ditt lösenord sparas aldrig som text. Det körs genom 600 000 rundor av PBKDF2-HMAC-SHA256 med ett slumpmässigt salt, och bara det resultatet behålls — på din egen maskin, i en fil som installationsprogrammet aldrig skickar med. Vid uppgradering från en äldre version fortsätter ditt befintliga lösenord fungera; det säkras om automatiskt nästa gång du loggar in.

**Spärr vid fel lösenord.** Fem misslyckade försök spärrar den enheten i 15 minuter, och inloggningsskärmen räknar ner de försök du har kvar. Den är **per enhet**, med avsikt: om någon börjar gissa på din länk för åtkomst hemifrån blir de spärrade medan du fortfarande kan logga in som vanligt hemifrån. Spärren överlever en omstart av Toolkit, så den kan inte nollställas genom att stänga av och slå på.

**Glömt det?** Använd *Glömt lösenordet?* på inloggningsskärmen — se [Felsökning](Troubleshooting-sv). Det rensar lösenordet för instrumentpanelen och loggar ut Toolkit från ditt Lymow-konto, så att en främling inte kan komma åt din klippare med bara ett nytt lösenord.

## Steg 3 — Logga in med ditt Lymow-konto

Välj din **region** och logga in. Regionen måste stämma med den som ditt Lymow-konto skapades i:

- **US**
- **Europa**
- **Sydney**
- **Hong Kong**

> **Klipparen dyker inte upp?** Nio gånger av tio är det fel region. Använd **Logga ut** i
> sidhuvudet och logga in igen med en annan.

### E-post och lösenord

Fungerar överallt utan extra steg. Enklaste alternativet, särskilt på en huvudlös server.

### Logga in med Google

Stöds på Windows, macOS, Linux, Docker och Home Assistant-tillägget. Hur det slutförs beror på var du sitter:

- **Vid datorn som kör Toolkit** — ett inloggningsfönster öppnas, du väljer ditt Google-konto, och det slutförs av sig självt. Fönstret kan **stängas av sig självt** i samma ögonblick som Google lämnar tillbaka kontrollen; det är normalt. Gå tillbaka till Toolkit-fliken så är du inloggad.
- **Från din telefon eller en annan dator** — inloggningswebbläsaren körs **på Toolkit-datorn** och strömmas in i instrumentpanelen. Två saker att räkna med:
  - Telefonens **lösenordshanterare fyller inte i automatiskt**, eftersom webbläsaren inte finns på din telefon. Ha ditt Google-lösenord redo att skriva in en gång.
  - Allt annat slutförs av sig självt — inget att kopiera eller klistra in.

### Logga in med Apple *(v2.5)*

För Lymow-appkonton som är Apple-konton. Det fungerar överallt där Google-inloggning fungerar — Windows, macOS, Linux, Docker och Home Assistant-tillägget — och slutförs på samma sätt:

- **Vid datorn som kör Toolkit** — Apples inloggningssida öppnas i din egen webbläsare. Ange e-postadressen och lösenordet till ditt Apple-konto och sedan den 6-siffriga koden som Apple visar på din iPhone, iPad eller Mac. Apples eget alternativ **Logga in med iPhone** finns också här.
- **Från din telefon eller en annan dator** — inloggningssidan körs **på Toolkit-datorn** och strömmas in i instrumentpanelen. Logga in med e-postadressen och lösenordet till ditt Apple-konto och den 6-siffriga koden; **”Logga in med iPhone” erbjuds inte där**, eftersom det alternativet kräver att webbläsaren är enheten bredvid din iPhone, vilket den här inte är. Telefonens lösenordshanterare fyller inte heller i automatiskt — ha lösenordet redo att skriva in en gång.

### Förbli inloggad *(v1.49)*

Din Lymow-inloggning har en livslängd som bestäms av Lymows eget moln — ungefär en månad — och inget i Toolkit kan förlänga den. När den går ut säger Toolkit **”Din session har gått ut, logga in igen.”** och visar den här skärmen igen, med din e-postadress och region redan ifyllda. Din klippare, dess karta, dina zoner och varje inställning rörs inte, och din sparade länk för åtkomst hemifrån fortsätter fungera, så du kan logga in var du än är.

För att slippa det helt bockar du i **Förbli inloggad** innan du loggar in. Toolkit loggar då in sig självt igen från och med då. För att göra det sparar det ditt Lymow-lösenord på den datorn, så det ber dig bekräfta först och berättar vad som skyddar det där:

- **Windows och macOS** överlämnar det till operativsystemets eget skydd.
- **Allt annat, inklusive varje Raspberry Pi**, knyter det till den maskinens hårdvara — ett kopierat SD-kort, en kopierad mapp eller en säkerhetskopia öppnar ingenting på en annan maskin.

Det är av som standard. Avmarkera det nästa gång du loggar in, eller använd **Logga ut**, för att ta bort det sparade lösenordet. **Google- och Apple-konton kan inte använda det** — det finns inget lösenord att spara, så Google och Apple frågar igen ungefär en gång i månaden.

Det som någon med full åtkomst till den datorn kan läsa, kan de läsa medan det körs; det gäller alla appar som loggar in sig själva, inklusive den officiella Lymow-appen. Det som det här förhindrar är att en kopia av dina filer är användbar någon annanstans.

Plattformsspecifika detaljer finns i varje installationsguide: **[Windows](Install-Windows-sv)** · **[macOS](Install-macOS-sv)** · **[Linux](Install-Linux-sv)** · **[Docker](Install-Docker-sv)** · **[Home Assistant](Install-Home-Assistant-sv)**.

## Steg 4 — Välj din klippare

Om ditt konto bara har **en** klippare ansluter Toolkit till den automatiskt. Med fler än en väljer du den i sidhuvudet — och nästa gång öppnas **den klippare du använde senast**.

> **Säkerhet med flera klippare:** när du byter klippare visar Toolkit *”Läser in den här klipparens
> aktuella karta…”* tills den klipparens egen livekarta har kommit fram. Det är avsiktligt — det gör det
> omöjligt att skicka ett kommando mot fel klippares karta, vilket skulle kunna få en robot att tappa
> sin position.

## Steg 5 — Låt det värma upp

**Kalendern** och **Fräschhet**-kartan läser din *riktiga* klipphistorik från Lymow-molnet, sida för sida, plus detaljerna för varje enskild klippning. Toolkit börjar värma upp båda i samma stund som du ansluter, så de är vanligtvis klara när du öppnar dem — men vid en första öppning, eller över en långsam anslutning, får du räkna med en kort laddningssnurra. Därefter är det cachat, och att låta Toolkit vara igång håller det varmt.

## Steg 6 — Ställ in det för riktig användning

En vettig första genomgång:

1. **[Inställningar](Settings-Tab-sv)** → ställ in dina enheter (Brittiska/Metriska), sedan **Tidszon** (egen sektion) — ställ in den på den tidszon **klipparen** befinner sig i. Den styr varje tid som Toolkit visar och varje tid det agerar på: loggar, klippkalendern, scheman, nattbelysning och automatiska uppdateringar.
2. **[Inställningar](Settings-Tab-sv)** → slå på de **[säkerhetsvakter](Safety-Guards-and-Auto-Recovery-sv)** du vill ha. Det här är funktionen de flesta installerar Toolkit för.
3. **[Översikt](Overview-Tab-sv)** → öppna **Klippinställningar** och kontrollera dina **[klippinställningar](Cutting-Settings-Explained-sv)**.
4. **[Kalender](Calendar-and-Scheduling-sv)** → skapa ett schema.
5. **[Fjärråtkomst och din telefon](Remote-Access-and-Phone-sv)** → skanna QR-koden och lägg till den på hemskärmen.

## Den enda regeln att komma ihåg

**Toolkit fungerar bara medan det är igång.** Schemaläggning, automatisk säkerhetspaus och felåterhämtning, värmekartorna och historikinsamlingen sker alla på *din dator*, inte på klipparen. Webbläsarfliken behöver **inte** vara öppen — men programmet måste vara igång. På Windows och Linux ställer installationsprogrammen in det som en bakgrundstjänst som alltid är på; på macOS låter du `./lymow` vara igång; med Docker och Home Assistant sköter containern det.

## Kört fast?

**[Felsökning](Troubleshooting-sv)** täcker sidan-går-inte-att-nå, fel region, klipparen finns inte i listan och meddelandet ”en annan app använder det här kontot”.


## Tvåfaktorsautentisering vid första starten

Skärmen **Skapa ett applösenord** har en omkopplare **Aktivera tvåfaktorsautentisering** (v1.51.0). Slå på den så körs QR-konfigurationen för din autentiseringsapp direkt efter att du angett lösenordet — se **[Tvåfaktorsautentisering](Two-Factor-Authentication-sv)** för hela guiden, återställningskoder inkluderade.
