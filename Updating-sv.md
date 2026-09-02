🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Uppdatera

Från **v1.44.0** talar Toolkit om när en ny version finns ute, och på Windows, macOS och Linux kan det installera den åt dig. Docker och Home Assistant visar meddelandet och uppdateras på samma sätt som alltid.

**Dina data behålls alltid.** Inloggning, kartsäkerhetskopior, inställningar, historik, värmekartor och målningen av klippt yta överlever varje uppdatering på alla plattformar. Du behöver aldrig logga in igen eller bygga om dina scheman.

Se **[Versionshistorik](Release-History)** för vad som ändrats i varje version.

## Betakanal

Ett betabygge uppdateras bara till nyare betor från det här förrådet; den stabila verktygslådan erbjuder aldrig en beta. För att lämna betan installerar du den stabila verktygslådan från https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest — dina data behålls. Home Assistant: betan är ett separat tillägg (se [Beta](Beta-sv)).

## Uppdateringsmeddelandet

En blinkande **⚠️** visas bredvid **📖** i sidhuvudet när en ny version finns tillgänglig. Klicka på den för att se vad som ändrats, och sedan **Uppdatera nu** (Windows, macOS, Linux).

Du ser det stanna, installera och komma tillbaka — sidan laddas om av sig själv när det är klart. Det tar ungefär en minut.

**Det uppdaterar aldrig medan klipparen arbetar.** Om klipparen klipper, är pausad, dockar eller är på väg tillbaka väntar uppdateringen tills den är dockad eller inaktiv. En automatisk uppdatering som skulle ha körts under en klippning skjuts upp, inte hoppas över.

## Inställningar → Uppdateringar

| Inställning | Vad den gör |
|---|---|
| **Sök efter uppdateringar** | Kolla nu direkt, i stället för att vänta på nästa schemalagda kontroll |
| **Hur ofta** | Timmar, dagar, varje vecka, varje månad — eller aldrig |
| **Installera uppdateringar automatiskt** | Av som standard. Installerar vid en tid du väljer |
| **Installera kl.** | Tiden på dygnet för automatiska installationer — välj en då klipparen normalt är dockad |
| **Version att återgå till** | Gå tillbaka till en tidigare version |

**”Installera kl.” använder din [Toolkit-tidszon](Settings-Tab-sv), inte klockan på maskinen som kör det.** Före v1.45.0 användes värddatorns klocka, så ”03:00” på en NAS eller server inställd på UTC betydde något helt annat. Ställ in tidszonen först.

Bara riktiga versioner erbjuds. Testbyggen (`-inc`-versioner) annonseras aldrig.

## Återgå till en tidigare version

**Inställningar → Uppdateringar → Version att återgå till** installerar en tidigare version.

**Det går bara att återgå till v1.44.0 och nyare.** Tidigare versioner har ingen uppdaterare inbyggd, så att gå tillbaka till en av dem skulle lämna dig utan något sätt att uppdatera igen annat än att ladda ner manuellt. Väljaren erbjuder dem inte.

Listan är tom tills du har en version att gå tillbaka till — det är normalt på en ny installation, och sidan säger det i stället för att dölja alternativet.

Att gå bakåt är mer riskabelt än att gå framåt: en nyare version kan läsa äldre inställningar, men en äldre version har aldrig sett något nyare. Gå bara tillbaka om en ny version faktiskt har orsakat dig problem.

## Windows

Använd **Uppdatera nu**, eller ladda ner den nyare **`.msi`**-filen och kör den. Den installeras rakt över den gamla — vilken version som helst över vilken annan som helst — och städar upp efter sig. Tjänsten startar om av sig själv, och din ikon i meddelandefältet kommer tillbaka.

Kommer du från en gammal **`.exe`**-installation? Avinstallera den först i Inställningar → Appar, och installera sedan `.msi`.

**Diskutrymme.** Fram till v1.46.1 behöll varje maskin som någonsin uppdaterat det installationsprogram den senast använde — ungefär **143 MB**, plus installationsloggen — och inget tog någonsin bort det. Från v1.46.2 tas båda bort när uppdateringen har landat, och sådant som redan lämnats kvar på din maskin städas upp vid nästa start. En misslyckad uppdatering behåller sitt installationsprogram och sin logg i en vecka så att felet fortfarande kan diagnostiseras. Storleken som visas i **Lägg till eller ta bort program** är också korrekt nu; den brukade rapporteras långt över vad som faktiskt är installerat.

## macOS

Använd **Uppdatera nu**. För att uppdatera manuellt i stället laddar du ner den nyare `lymow-mac`-versionen och kör:

```bash
sudo bash install.sh
```

`sudo` krävs från v1.44.0 — se **[Installera på macOS](Install-macOS-sv)** för varför.

## Linux / Ubuntu / Raspberry Pi

Använd **Uppdatera nu**, eller ladda ner den nyare `lymow-ubuntu`-versionen, packa upp den och kör igen:

```bash
sudo bash install.sh
```

Det är idempotent — det återanvänder din inloggning och dina säkerhetskopior, uppdaterar appen och startar om tjänsten.

## Docker

Toolkit visar meddelandet, men en container kan inte byta ut sig själv — det skulle kräva åtkomst till Docker-socketen, vilket är root på värden. Uppdatera på vanligt sätt:

```bash
docker compose pull
docker compose up -d
```

### Uppdatera från en version äldre än v1.44.0 — gör det här en gång

Äldre installationer **bygger avbilden på din egen maskin** i stället för att hämta en färdigbyggd, så `docker compose pull` gör inget för dem och varje uppdatering bygger om från grunden.

Byt ut din `docker-compose.yml` mot den i den nya `lymow-docker`-nedladdningen, eller ändra build-raden själv:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Sedan `docker compose pull && docker compose up -d`. Från och med då är uppdateringar bara en nedladdning. Din `./data` — inloggning, inställningar, kartsäkerhetskopior — rörs inte.

**För att uppdatera automatiskt** kör du [Watchtower](https://containrrr.dev/watchtower/) vid sidan av:

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Din `./data`-mapp rörs inte av något av detta.

## Home Assistant

Home Assistant visar en **Uppdatera**-knapp på tilläggets sida när en ny version finns ute. Klicka på den — det är hela processen.

**För att uppdatera automatiskt** slår du på **Automatisk uppdatering** på samma tilläggssida. **Watchdog**, bredvid, startar om tillägget om det någonsin stannar — värt att ha på för en klippare som övervakas.

Tilläggsuppdateringar hör till Supervisor, som redan vet hur de görs på ett säkert sätt, så Toolkit försöker inte göra det självt.

## Hur vet jag vilken version jag har?

Den visas i instrumentpanelens sidhuvud. Om det någonsin står **0.0.0** gick något fel med installationen — säg det i en [buggrapport](Reporting-Bugs-and-Security-sv).

## Ska jag uppdatera?

Ja, i regel — de flesta versioner är buggfixar för saker som folk har stött på i verkligheten, och [ändringsloggen](Release-History) är skriven på vanlig engelska så att du kan se om en fix berör dig. Bara den senaste versionen får support för buggrapporter och säkerhetsfixar.
