🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Installera Home Assistant-appen (tillägg)

Hela Toolkit-instrumentpanelen, som en app i Home Assistant. Det är ett utmärkt hem för den: Home Assistant är alltid på, så schemaläggning, säkerhetsvakterna och historikinsamlingen fortsätter fungera dygnet runt.

> **Du behöver Home Assistant OS eller Supervised.** Appar (tillägg) finns inte på **HA Container**
> eller **HA Core** — på dem använder du **[Docker](Install-Docker-sv)**-paketet i stället. Det är samma
> program.

> ### 📛 ”Add-ons” heter nu ”Apps”
> Home Assistant **2026.2** (februari 2026) döpte om **Add-ons** till **Apps** överallt i
> gränssnittet. Inget i hur de fungerar ändrades — bara etiketterna. Den här sidan använder de nya
> namnen, med de gamla inom parentes. Om din Home Assistant är äldre än 2026.2, leta efter
> **Add-ons** och **Add-on Store** där du ser **Apps** och **App Store** nedan.


> **🧪 v2 Beta:** lägg till betaförrådet `https://github.com/AppGuy77/lymow-toolkit-v2-beta` i tilläggsbutiken och
> installera **Lymow Toolkit v2 Beta**. Home Assistant behandlar det som ett andra tillägg med egna data: logga in igen
> i det, och **stoppa v1-tillägget medan betan körs** (båda använder värdnätverket på port 8787). För att gå tillbaka,
> stoppa betatillägget och starta v1-tillägget — dess data har aldrig rörts.

## 1. Lägg till arkivet

1. I Home Assistant går du till **Inställningar → Apps** och väljer **Installera app**.
   *(Före 2026.2: **Inställningar → Add-ons → Add-on Store**.)*
2. Öppna menyn **⋮** (uppe till höger) → **Repositories**.
3. Klistra in den här URL:en och klicka på **Lägg till**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Genväg:** [**öppna appbutiken i din egen Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/) — den länken räknar ut adressen till din instans åt dig, så det finns ingen adress att skriva. Den fortsätter också fungera när Home Assistant flyttar runt saker, vilket är precis vad som hände i 2026.2. Fortsätt sedan från steg 2 ovan.

## 2. Installera

Leta upp **Lymow Toolkit** i butikslistan — uppdatera sidan om den inte dyker upp direkt — och klicka på **Installera**.

Appen **laddas ner färdigbyggd för din maskin** (sedan v2.1.7 byggs den inte längre på enheten), så den första
installationen tar en minut eller två med en bra anslutning. Home Assistant tar bort den tidigare versionens
avbildning vid varje uppdatering. Arkitekturer som stöds: `amd64`, `aarch64`, `armv7`.

## 3. Starta och öppna den

Klicka på **Starta**, sedan **Öppna webbgränssnitt**, och logga in med ditt Lymow-konto.

**”Logga in med Google”** och **”Logga in med Apple”** fungerar här utan extra inställningar — de öppnar en webbläsare på maskinen direkt inne i instrumentpanelen (appen har Chromium inbyggt för detta), du loggar in på Google eller Apple där, och det slutförs av sig självt. Inget kopierande/klistrande. För Apple använder du e-postadressen och lösenordet till ditt Apple-konto plus den 6-siffriga koden. Se sedan **[Första start och inloggning](First-Run-and-Sign-In-sv)**.

> **På ett svagt Home Assistant-system** (en äldre Raspberry Pi, en liten virtuell maskin) kan Google- eller Apple-inloggningen
> vara **långsam eller krånglig** — den kör en riktig webbläsare på maskinen, och begränsat minne eller en långsam disk
> kan göra att den får kämpa. En dator, en Mac eller en snabbare maskin klarar det lätt. Om Google-inloggningen
> inte vill komma upp på en liten maskin, **logga in med e-post och lösenord** i stället — det behöver inget av
> den webbläsaren.

> **Första konfigurationen efter uppdatering till v1.50.0** (versionen som lade till sidopanelen): om
> panelen eller dina klipparentiteter ser fel ut direkt efter uppdateringen, öppna Toolkits **Home
> Assistant**-konfiguration, välj **Rensa data**, sedan **Konfigurera Home Assistant** igen — och **upprepa det
> ett par gånger om det behövs** tills det kommer upp rent. Det är en engångsinkörning efter ingress-
> ändringen, inte ett fel på din klippare.

## Bra att veta

- **Två vägar in, båda aktiva.** Från **v1.50.0** visas Toolkit i Home Assistants sidofält (ingress): klicka på det så öppnas det inuti HA, med din Home Assistant-inloggning — ingen port, inget andra lösenord, och det fungerar via Nabu Casa-fjärråtkomst. Den direkta adressen nedan fortsätter fungera precis som förut, och du behöver den fortfarande för en sak: telefonens QR-länk (en telefon som skannar den befinner sig inte inuti Home Assistant). Den gamla separata kameraentiteten är borttagen från v1.50.2 — livekameran finns i Toolkit-panelen, och uppdateringen tar bort den gamla entiteten åt dig.

- **Port 8787.** Appen körs på Home Assistant-värdens eget nätverk, så allt på ditt lokala
  nätverk kan nå `http://<home-assistant-ip>:8787` direkt — vilket är det som får telefonåtkomst
  att fungera direkt ur lådan. Du kan ändra porten på appens flik **Konfiguration**. WiFi-
  kamerabilden till en Windows-dator som surfar på en vanlig `http://`-sida går över samma nätverk
  på port **8788** (UDP + TCP); ingenting behöver öppnas på Home Assistant OS.
- **Låt den vara startad.** *Starta vid uppstart* är på som standard. Schemalagda klippningar och automatisk återhämtning efter fel körs från appen, så om den är stoppad sker de inte.
- **Dina data består.** Inloggning, inställningar och kartsäkerhetskopior finns i appens beständiga datamapp och överlever varje uppdatering och ombyggnad.
- **Vill du ha entiteter också?** Den här appen är Toolkit-instrumentpanelen. Toolkit kan *även* publicera din klippare i Home Assistant som en enhet med ett 70-tal entiteter och knappar, och bygga en instrumentpanel åt dig för den — se **[Din klippare i Home Assistant](Home-Assistant-Entities-sv)**. Det fungerar oavsett om Toolkit körs som den här appen eller på någon annan maskin. **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** är en annan väg till entiteter; alla dessa kan samexistera, med ett förbehåll nedan.

> ### ⚠️ En anslutning per Lymow-konto
> Lymow-molnet tillåter **en anslutning per konto**. Om den officiella telefonappen, en andra
> Toolkit-installation (säg en NAS *och* den här appen) eller en annan integration är inloggad
> samtidigt, turas de om att sparka ut varandra. Toolkit upptäcker detta och säger det
> rakt ut i sidhuvudet (”en annan app använder det här kontot”) i stället för att slåss om
> anslutningen — men lösningen är att köra **en** Toolkit och stänga den officiella appen när du
> inte använder den. Se **[Felsökning](Troubleshooting-sv)**.

## Automatiska uppdateringar

Home Assistant visar en **Uppdatera**-knapp på tilläggets sida när en ny version finns ute, och Toolkit visar en ⚠️ i sitt eget sidhuvud.

För att uppdatera utan att trycka på något slår du på **Automatisk uppdatering** på tilläggets sida. **Watchdog**, bredvid, startar om tillägget om det någonsin stannar — värt att ha på för en klippare som övervakas.

Tilläggsuppdateringar hör till Supervisor, som redan vet hur de görs på ett säkert sätt, så Toolkit försöker inte uppdatera sig självt här.

## Uppdatera

När en ny Toolkit-version släpps visar Home Assistant en **Uppdatera**-knapp på appens sida. Klicka på den — din inloggning, dina inställningar och säkerhetskopior bevaras.

## Avinstallera

Appens sida → **Avinstallera**. Det tar bort appen och dess data. För att även sluta följa arkivet: **⋮ → Repositories** → ta bort URL:en.

## Problem?

- **Toolkit dyker inte upp i butiken** → uppdatera sidan, och ladda sedan om webbläsaren. Kontrollera att arkivets URL lades till exakt som ovan.
- **Installation eller uppdatering misslyckas under nedladdningen** → en långsam eller avbruten anslutning är
  den vanliga orsaken. Försök igen och se appens logg för det verkliga felet.
- **Sök efter uppdateringar visar inget, och Home Assistants egna sidor Lagring eller Loggar öppnas inte**
  → Home Assistants disk är troligen full: under 2 GB ledigt vägrar Home Assistant tilläggsuppdateringar. Öppna
  Toolkit och titta under **Avancerade data → Toolkit-datorn**, som visar det lediga utrymmet på den disken.
  Versioner före v2.1.7 lämnade en avbildning per uppdatering; rensa dem en gång från Home Assistant-konsolen
  (`login`, sedan `docker image prune -a -f`) och starta om Home Assistant.
- **Webbgränssnittet öppnas inte** → se till att appen är **Startad**, och kontrollera sedan dess flik **Logg**.

Mer i **[Felsökning](Troubleshooting-sv)**.
