🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Din klippare i Home Assistant

Två olika saker delar namnet "Home Assistant" här, och det är värt att veta vilken
du vill ha:

| | Vad det är |
|---|---|
| **[Appen (tillägget)](Install-Home-Assistant-sv)** | Hela Toolkit-instrumentpanelen, som körs på din Home Assistant-maskin. |
| **Den här sidan** | Publicerar din klippare **till** Home Assistant som en enhet med entiteter du kan automatisera på. |

De fungerar tillsammans, och du kan köra endera för sig. Den här sidan handlar om den andra.

---

## Vad du får

En enhet med omkring **70 entiteter**: batteri, status och fel, RTK-fix, precision, satelliter
och korrektionsdatans ålder, WiFi eller 4G med signalstyrka, klipphöjd, kniv- och körhastighet, sessionens
yta, tid och förlopp, livstidstotaler, kartinventering, firmware- och serienummer.

**RTK fix** är Toolkitens utslag, inte den råa flaggan: robotens positioneringsflagga, höjd av RTK-mottagarens egen färska avläsning när den säger Fast eller Flytande — samma värde som precisionsskyddet bedömer (v2.2.2). Den råa flaggan finns kvar som **Position quality**.

De två mest användbara är **Aktuell zon** och **Aktuell passage**. Klipparen rapporterar ingen av dem — det är
Toolkit som räknar ut dem från sin position mot din karta. Där zoner överlappar är Aktuell zon den zon som klipps — den zon som den pågående klippningen valde och inte är klar med — inte vilken polygon som helst som råkar innehålla klipparen. **I laddningspassagen** som slås på är en
ren utlösare för garageporten, långt bättre än att gissa utifrån enbart status.

Att slå på **styrning** (av som standard) lägger till: Docka, Docka och avbryt uppdrag, Avbryt uppdrag, Kvittera fel,
Självtest, en WiFi/4G-brytare, en Ljus-brytare, en Klipphöjd-kontroll och kör-
knappar. **Fabriksåterställning exponeras aldrig.**

> Från v1.50.2 finns ingen separat kameraentitet eller Kamera-brytare — livekameran finns i
> instrumentpanelens fjärrstyrningskort (Toolkits egen Fjärrstyrning-flik, inbäddad nedan). Om du hade den gamla
> kameraentiteten tar uppdateringen bort den åt dig.

---

## Du behöver en MQTT-mäklare

Home Assistant kommunicerar med enheter som den här över MQTT, så du behöver en mäklare. Det vanliga valet är
appen **Mosquitto broker**, installerad från Home Assistant-butiken på samma sätt som vilken annan app som helst.
Notera användarnamnet och lösenordet du ger den.

---

## Ställa in det

**Inställningar → Home Assistant** i Toolkit.

1. Slå på **Publicera till Home Assistant**.
2. Fyll i din mäklares adress, port, användarnamn och lösenord.
3. Kryssa eventuellt i **Låt Home Assistant styra klipparen**. Lämna det av om du bara vill ha
   avläsningar — med det av publiceras knapparna och brytarna inte alls.
4. Tryck på **Spara**.

Det ensamt ger dig enheten och dess entiteter: Home Assistant upptäcker dem själv, och
det finns ingen YAML att skriva.

### Låt Toolkit sköta resten

Överst i samma panel finns **Konfigurera Home Assistant**. Klistra in en åtkomsttoken, tryck på knappen,
så kommer den att:

- **installera och starta Mosquitto-mäklaren** och skapa dess inloggning — du behöver inte steget "Du behöver
  en MQTT-mäklare" ovan alls
- lägga till **MQTT-integrationen** i Home Assistant
- placera klipparen under ett **Lawn**-område
- bygga en **instrumentpanel** åt klipparen

Den **kontrollerar först vad du redan har** och listar det, och gör sedan bara det som saknas — så att trycka på
den igen på en fungerande installation tar några sekunder. Varje steg visar **återstående tid**, och arbetet
körs på Toolkit själv: du kan lämna sidan, byta flik eller ladda om och det fortsätter. På en
Raspberry Pi tar den första körningen några minuter, nästan allt av det att installera mäklaren.

**Skaffa en token:** i Home Assistant, klicka på ditt användarnamn längst ner i sidofältet, öppna
fliken **Security**, bläddra till **Long-lived access tokens** och klicka på **Create Token**. Kopiera den
och klistra in den i Toolkit. Den lagras endast på din maskin.

**Adressen** kan lämnas tom — den använder `homeassistant.local` på port `8123`. Skriv en IP-adress i stället om
det namnet inte kan slås upp i ditt nätverk. Du behöver inte lista ut om den använder HTTPS —
Toolkit provar båda och behåller den som svarar.

Tryck på knappen igen när du vill. Den **uppdaterar** det som redan finns i stället för att göra
kopior, så det är säkert att köra om efter en uppgradering — och om du har flera klippare får var och en
sin egen instrumentpanel, uppkallad efter klipparen.

---

## Instrumentpanelen den bygger

Sensorer, kontroller och — överst — **Toolkits egen Fjärrstyrning-flik**: livekameran med
joysticken ovanpå den, telemetrin som betyder något medan du kör, ljusen, och samma
klipphöjds- och knivkontroller som du har i Toolkit. Docka och Avbryt fungerar medan du kör,
och **Stop** kliver ur fjärrstyrningen i stället för att lämna klipparen i den.

> ### ⚠️ Knivarna och kameran
> Precis som i Toolkit låses fjärrkörning bara upp medan livekamerabilden kommer in,
> och knivarna stannar av sig själva om den upphör. Se
> **[Säkerhet och ansvarsfriskrivning](Safety-and-Disclaimer-sv)**.

### Om du når Home Assistant över HTTPS

En webbläsare visar inte en `http`-sida inuti en `https`-sida — det går inte att komma runt, och ingen
inställning ändrar det. Så när din Home Assistant publiceras över `https` (ett DDNS-namn, en
omvänd proxy, Nabu Casa) använder fjärrstyrningskortet din **bortalänk**, som är
`https`. Toolkit räknar ut detta på egen hand genom att fråga Home Assistant hur den nås.

Om **Bortaåtkomst** är avstängd finns det ingen `https`-adress att använda, så kortet utelämnas
och installationsrapporten talar om varför. Allt annat — sensorer, knappar, klipphöjd —
fortsätter att fungera. Slå på Bortaåtkomst igen så kommer kortet tillbaka av sig själv.

---

## Telefonaviseringar

Med **Publicera till Home Assistant** på skickar Toolkit varje rörelse klipparen gör som push-avisering till Home Assistant-appen på din telefon: började klippa, nådde en zon som klippningen valt och började klippa den (zoner den bara kör igenom på vägen meddelas inte), zon klar, framstegsmilstolpar, klippning klar med totalerna, på väg tillbaka till dockan, tillbaka i dockan, fulladdad, pausad, fel med felets namn, fastnat, lyft, offline — plus det Toolkit själv gjorde (en schemalagd start, automatisk återupptagning, en paus för RTK eller länkvakt, dockning vid lågt batteri, ett säkerhetsstopp). Varje meddelande namnger klipparen, så en flotta läses ”Johnny 5: tillbaka i dockan, laddar (62%)”.

De går genom Home Assistant själv till varje telefon med Home Assistant Companion-appen (i tillägget behövs ingen åtkomsttoken). Under **Inställningar → Home Assistant → Telefonaviseringar** väljer du telefonerna, slår på eller av de fyra händelsegrupperna, ställer in framstegsmilstolparna och nivån för fulladdad, och trycker **Skicka en testavisering** för att se exakt vad Home Assistant svarade.

**Varje avisering har sitt eget reglage** (v2.2.0). **Välj aviseringar…** öppnar hela listan över de 66 meddelanden Toolkit kan skicka — en rad per meddelande, inte bara de fyra grupperna — var och en med ett på/av-reglage, den exakta text telefonen kommer att visa, och en **Testa**-knapp som skickar just det meddelandet till dina telefoner nu. Alla på / Alla av per grupp, Standard och en sökruta; siffran bredvid knappen visar hur många som är på. Det är en lista för hela kontot, sparad på Toolkit, så alla webbläsare ser samma sak. Ett meddelande skickas bara när Push-aviseringar är på, dess grupp är på och dess eget reglage är på; händelseentiteten utlöses fortfarande för varje händelse. Meddelandena, deras åtgärdsknappar och exempeltexterna kommer på det språk som är valt under Inställningar. Knapparna **Pausa, Återuppta, Docka, Avbryt uppdrag och Kvittera fel** sitter på aviseringen och använder samma kommandoväg som panelens knappar, så de kräver **Låt Home Assistant styra klipparen**. Varje händelse utlöser också en Home Assistant-**händelseentitet** per klippare, för dina egna automationer och högtalarmeddelanden.

Klipparens egna meddelanden skickas också — regn upptäckt, onormal laddning, geofence-lås, ny firmware, dess egen schemalagda start, dockad på grund av ett fel — vart och ett med en egen rad i listan, i den grupp det hör till.

Aviseringar beror inte på händelseloggen: de skickas även när ”Logga händelser” är av.

---

## Börja om — Rensa data

Bredvid Konfigurera finns **Rensa data**. Den tar bort allt som Toolkit lade in i Home Assistant — MQTT-
integrationen, den här klipparens instrumentpanel (och dess gamla kameraentitet, om du fortfarande har en), Lawn-området, inloggningen den skapade och
Mosquitto-tillägget — och rensar sedan mäklarinställningarna, adressen och token som sparats på din maskin. Den frågar
först och listar exakt vad den kommer att ta bort.

Din klippare, dess kartor och dess historik rörs aldrig, och inget annat i Home Assistant
rörs. Anslut klipparen innan du använder den om du vill att instrumentpanelen också tas bort — de
är uppkallade efter en specifik klippare, så den kan bara hitta dem när en är ansluten.

## Problem?

**"Home Assistant already has an MQTT integration…"** — Home Assistant tillåter bara en MQTT-
integration, och inga av din klippares entiteter kom in genom den som finns, så den pekar mot en
annan mäklare. Ta bort den under **Settings → Devices & Services → MQTT** och tryck på Konfigurera igen.
Om du just slog på flödet, vänta några sekunder och försök igen först.

**Inget dyker upp i Home Assistant** — kontrollera att **Publicera till Home Assistant** är på och att panelen
säger ansluten. Mäklaradress, användarnamn och lösenord är de vanliga bovarna.

**Knapparna och brytarna saknas** — **Låt Home Assistant styra klipparen** är av.
Med det av publiceras de inte alls, så det finns inget i Home Assistant att hitta.

**"Home Assistant rejected the token"** — token kan återkallas och överlever inte vissa återställningar.
Skapa en ny och klistra in den igen.

**"Not connected. Check the address, port, username and password."** — vanligen har mäklarinloggningen
raderats i Home Assistant. Tryck på **Konfigurera Home Assistant** igen: den märker att inloggningen inte längre
fungerar, skapar en ny och återansluter. En egen mäklare rörs aldrig.

Mer i **[Felsökning](Troubleshooting-sv)**.
