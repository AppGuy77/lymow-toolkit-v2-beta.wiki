🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Felsökning

Börja här. De flesta problem hamnar i någon av de här kategorierna.

---

## Kartan ser fel ut, eller så saknas min klippare på den

**Före v1.49.1** kunde Toolkit, om klipparens egen karta ännu inte kommit fram, rita en **säkerhetskopia du sparat tidigare** — ibland månader gammal — utan något som markerade det. Det gör den inte längre: säkerhetskopior används bara för återställning. Om kartan inte kan visas talar Toolkit nu om varför (i viloläge, återansluter, en annan app håller ditt kontos molnanslutning, eller en utgången inloggning), och när den visar kopian från ditt Lymow-konto säger den hur gammal den kopian är.

**En saknad klipparikon** på en i övrigt korrekt karta var ett separat fel, också åtgärdat i v1.49.1: en klippare parkerad vid kartans origo rapporterade sin position på ett sätt som kartan förkastade. Om ikonen fortfarande saknas efter uppdateringen säger kartan nu att ingen position har rapporterats — vissa klippare rapporterar bara en position medan de klipper.

## ”Refresh Token has expired” / Toolkit ser anslutet ut men inget fungerar

Din Lymow-inloggning har gått ut. Lymows moln ger varje inloggning en livslängd på ungefär en månad och inget här kan förlänga den.

**Från v1.49** säger Toolkit det och visar inloggningsskärmen av sig självt, med din e-postadress och region ifyllda — logga in så är du klar. Bocka i **Förbli inloggad** medan du ändå är där så frågar den inte igen ([så skyddas det](First-Run-and-Sign-In-sv)).

**På v1.48.2 och tidigare** hade den inget sätt att tala om det: klipparlistan misslyckades, knapparna gjorde ingenting, och lösningen var **Logga ut** (uppe till höger) och logga in igen — den enda åtgärden som rensade den sparade inloggningen.

Inget på klipparen påverkas, och din sparade länk för åtkomst hemifrån fortsätter fungera, så du kan logga in var du än är.

## 🌐 Jag kan inte öppna instrumentpanelen alls

**1. Körs det faktiskt?**

| Plattform | Kontroll |
|---|---|
| Windows | `Get-Service LymowToolkit` i PowerShell — eller använd ikonen **Lymow Tray** |
| Linux | `sudo systemctl status lymow` |
| macOS | är `./lymow`-fönstret i Terminal fortfarande öppet? |
| Docker | `docker compose ps` och `docker compose logs --tail 50` |
| Home Assistant | tilläggets sida måste säga **Startad** |

**2. Kan värden själv nå det?**

```bash
curl -v http://localhost:8787
```

- **Fungerar lokalt, misslyckas från andra enheter** → brandvägg eller fel IP → avsnittet nedan.
- **Misslyckas även lokalt** → kontrollera loggarna:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / tilläggets flik **Logg**
  - Leta efter `Uvicorn running on http://0.0.0.0:8787` — om den raden saknas startade det aldrig, och felet ovanför säger varför.

**3. Använder du Docker och det fungerar på `localhost` men avvisas från din telefon?**
Du använder nästan säkert fel compose-fil. Linux/NAS/Pi använder `docker-compose.yml`; macOS/Windows Docker Desktop använder `docker-compose.desktop.yml`. Se **[Installera med Docker](Install-Docker-sv)**.

---

## 📱 Fungerar på datorn, inte från min telefon

1. **Rätt adress?** Använd datorns **IP-adress i det lokala nätverket**, inte `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Systeminställningar → Wi-Fi → Detaljer (macOS).
2. **Samma Wi-Fi?** Telefoner älskar att i tysthet byta till mobildata, eller till ett gästnätverk som är isolerat från resten av det lokala nätverket.
3. **Brandvägg** — den vanliga boven:
   - **Linux:** `sudo ufw status verbose`; om 8787 inte är tillåten:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** acceptera frågan från Docker/Windows, eller i en PowerShell med förhöjda rättigheter:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (`.msi`-installationsprogrammet lägger till de här reglerna åt dig — om du tagit bort dem lägger detta tillbaka dem.
     8788 bär WiFi-kamerabilden till webbläsare på andra datorer i ditt nätverk.)
   - **macOS:** Systeminställningar → Nätverk → Brandvägg → tillåt inkommande anslutningar.

---

## 🔑 Inloggningsproblem

**Min klippare dyker inte upp i listan.**
Nio gånger av tio är det **fel region**. Använd **Logga ut** i sidhuvudet, och logga sedan in igen med **US**, **Europa**, **Sydney** eller **Hong Kong** — den som ditt Lymow-konto skapades i.

**Logga in med Google eller Apple slutförs inte.**
- Tittar du från en **telefon eller en annan dator**? Inloggningswebbläsaren körs på **Toolkit-datorn**, så telefonens lösenordshanterare kan inte fylla i automatiskt — skriv in lösenordet en gång.
- **Apple från en telefon eller en annan dator:** använd e-postadressen och lösenordet till ditt Apple-konto plus den 6-siffriga koden. Apples alternativ **Logga in med iPhone** erbjuds bara när du loggar in vid själva Toolkit-datorn.
- Att inloggningsfönstret **stängs av sig självt** är normalt. Gå tillbaka till Toolkit-fliken; du är vanligtvis redan inloggad.
- På en **huvudlös Linux-server** använder inloggningen en Chromium på maskinen. Om den inte kunde installeras, använd **e-post/lösenord** i stället — det behöver inget av det här.
- Se **[Första start och inloggning](First-Run-and-Sign-In-sv)**.

**Jag har glömt mitt lösenord till instrumentpanelen.**
Använd **Glömt lösenordet?** på låsskärmen. Det rensar lösenordet så att du kan ange ett nytt, och för säkerhets skull loggar det också ut Toolkit från ditt Lymow-konto — så att ingen kan nå din klippare med bara ett nytt lösenord. Du loggar in på Lymow igen efteråt; dina kartor, säkerhetskopior och inställningar behålls.

Tills du loggat in på Lymow igen är schemalagda klippningar och säkerhetsvakterna stoppade.

---

## 🔌 ”En annan app använder det här kontot” / det kopplar hela tiden ner

**Lymow-molnet tillåter en anslutning per konto.** Om den officiella telefonappen, en andra Toolkit-installation (säg en NAS *och* ett Home Assistant-tillägg) eller en annan integration är inloggad samtidigt, turas de om att sparka ut varandra.

Toolkit upptäcker detta och hanterar det snyggt — det säger det i sidhuvudet, backar i stället för att slåss om anslutningen, och registrerar varje avbrott i **Händelseloggen**. Kommandon som belysningsomkopplingen rider ut ett kort avbrott i stället för att misslyckas.

**Lösningen:** kör **en** Toolkit-instans, och stäng den officiella Lymow-appen när du inte aktivt använder den.

Sidhuvudet skiljer också på **”återansluter…”** och en frisk inaktiv anslutning, så att du kan se skillnad på ett verkligt problem och en lugn stund.

---

## 🎯 En zon klipps med fel mönster eller inställningar

Före v1.50.3 kunde starten av en klippning i tysthet radera en del av en zons lagrade inställningar på klipparen (klipparen byter ut en zons inställningar i sin helhet, och Toolkit skrev bara en delmängd) — en zon med anpassad vinkel klippte då det globala mönstret i stället. v1.50.3 rättar skrivningarna, men en zon som redan raderats förblir raderad tills den skrivs igen: **öppna den zonens inställningar och tryck på Spara en gång**. Händelseloggen visar sedan ”Zoninställningar skickade” och ”Zoninställningar bekräftade på klipparen” med allt som zonen faktiskt kommer att använda.

## 📷 Kameran startar inte

1. **Är klipparen vaken?** En dockad, sovande klippare kan inte driva kameran. Väck den, och försök med klipparen **utanför laddstationen**.
2. **Wi-Fi eller 4G.** Den kostnadsfria Wi-Fi-kameravägen fungerar bara när **Toolkit är på samma nätverk som klipparen**. Installerat någon annanstans använder kameran alltid **4G — mobildata**. Statusraden talar om vilken du använder.

2b. **DIN ROUTER MÅSTE TILLÅTA MULTICAST.** Det här är den överlägset vanligaste orsaken till ”Wi-Fi-kameran ansluter aldrig, den faller alltid tillbaka på 4G” — och det ser precis ut som en trasig kamera, i Toolkit **och** i den officiella Lymow-appen. Wi-Fi-kameran är en **direkt länk mellan din telefon/dator och klipparen**, och de två hittar varandra via **multicast** (mDNS). Om din router blockerar eller beskär multicast mellan trådlösa enheter kan de aldrig mötas, så bilden startar aldrig. Kontrollera dessa på din router (namnen varierar mellan märken):

   | Inställning | Sätt den till |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Ett fungerande exempel (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable, IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Att stänga AV IGMP Snooping gör att Wi-Fi-kameran slutar fungera** — det måste vara PÅ, tillsammans med multicast routing.

   Se också till att klipparen och din telefon/dator är på **samma nätverk** — inte ett gäst- eller IoT-nätverk, som de flesta routrar medvetet isolerar från allt annat.

   Inget är fel på din klippare eller Toolkit när det här händer: **4G fortsätter fungera** eftersom det går ut via molnet i stället för över ditt eget nätverk.

2c. **En SVAG Wi-Fi-signal är ett annat problem.** Om Toolkit säger *”WiFi-signalen är för svag för video”* med ett värde på eller under **-75 dBm** hjälper ingen routerinställning — klipparens eget Wi-Fi är för svagt för att bära en videoström från där den står. Flytta klipparen närmare, sätt upp en accesspunkt/förlängare nära gräsmattan, eller använd 4G för kameran. (Telemetri och kommandon är små och överlever en svag länk långt efter att videon slutat.)
3. **Tvinga det.** Kontrollen **Kameralänk** (Auto / Wi-Fi / 4G) låter dig välja. Om din
   klippare bara någonsin kör på mobildata, sätt **4G**. Valet gäller per klippare och delas av
   fliken Fjärrstyrning, Översiktskameran och rutnätet, på varje enhet du loggar in från.
3b. **En nekad bild säger varför.** När Toolkit inte visar en WiFi-bild anger statusen orsaken —
   till exempel att klipparen ännu inte rapporterat sin egen adress och att molnposten för den
   är en annan klippares — och den försöker igen av sig själv så snart klipparen svarar.
   Det allmänna rådet ”samma nätverk / multicast” visas bara när ingenting alls svarade.
3c. **”Via Toolkit” är reläet** (v2.1.8). Borta hemifrån, genom Home Assistant eller Nabu Casa, eller
   när den direkta länken inte kom till stånd, hämtar Toolkit kameran över ditt hemnätverk och reläar
   den till dig. Om statusen säger *”WiFi via Toolkit nekades: …”* är orden efter den Toolkits egen
   förklaring — till exempel att datadisken är full (Toolkit anger sitt lediga utrymme). En iPhone som
   visar **”Tryck för att starta livebilden”** betyder att telefonen själv blockerade automatisk
   uppspelning (Lågeffektläge): tryck på den. En Windows-dator på en vanlig `http://`-sida spelar upp
   reläet över WebRTC via Toolkit-datorns port 8788; *”kunde inte nå Toolkit-datorns videoport”* betyder
   att porten är blockerad i brandväggen på Toolkit-datorn (Windows-installationsprogrammet öppnar den;
   Docker Desktop behöver `8788`-mappningarna från compose-filen).
4. **Den försöker igen en gång av sig själv** på 4G, och säger sedan rakt ut att den inte kunde starta i stället för att snurra för evigt. En ström som bryts mitt i säger **”anslutningen bröts”**.
5. **På macOS eller Linux, före v1.44.0, fungerade Wi-Fi-kameran aldrig över huvud taget.** En komponent den behöver (ffmpeg) var inte installerad, så den föll i tysthet tillbaka på **4G — mobildata**, vid varje session. En uppdatering löser det — och från v1.50.2 används ffmpeg inte alls: Wi-Fi-kameran körs på en mycket mindre hjälpare (go2rtc) som installationsprogrammet sätter upp åt dig, och säger till om det inte går.
6. **På macOS, installera med `sudo`.** Utan det körs Toolkit som en vanlig bakgrundsapp, och macOS hindrar sådana från att nå enheter på ditt eget nätverk — kameran misslyckas med **”No route to host”** trots att klipparen är nåbar. Se **[Installera på macOS](Install-macOS-sv)**.

Från v1.44.0 säger Toolkit *varför* kameran misslyckades i stället för att alltid skylla på Wi-Fi — en saknad komponent, en onåbar klippare och en avvisad ström läses nu olika.

Se **[fliken Fjärrstyrning](Remote-Tab-sv)**.

---

## 🌍 QR-koden visar bara min lokala IP-adress

Telefonskärmen visar `http://192.168.x.x:8787` och länken för åtkomst hemifrån dyker aldrig upp.

Bortalänken behöver ett litet hjälpprogram. Det ingår på Windows, Docker och Home Assistant, och laddas ner när du installerar på **Linux eller macOS** — så om den nedladdningen inte blev klar kunde bortaåtkomsten aldrig starta. Före **v1.46.3** sa inget det, vilket är vad som fick det att se ut som att länken bara var långsam.

**Uppdatera till v1.46.3 eller nyare.** Toolkit installerar hjälparen självt vid start och varje gång du slår på bortaåtkomsten igen, kontrollerar att den fungerar innan den används, och telefonskärmen talar nu om ifall den laddar ner eller varför den inte kan starta. Det finns inget att installera för hand.

Två andra saker värda att kontrollera: du måste vara **inloggad på ditt Lymow-konto** för att länken ska skapas, och omkopplaren **Bortaåtkomst** (bredvid QR-knappen) måste vara på. Alla detaljer i **[Fjärråtkomst och din telefon](Remote-Access-and-Phone-sv)**.

---

## 🔁 Markeringen vid Bortaåtkomst växlar hela tiden mellan Startar och Tjänsten körs inte

Markeringen bredvid brytaren **Bortaåtkomst** växlar med några sekunders mellanrum mellan ⌛ Startar och ❌ Tjänsten körs inte — och ändå öppnas mower-xxxx-adressen fortfarande på din telefon.

Före **v2.5.1-beta** sparade reläet bara en nyckel per Lymow-konto. Med två Toolkit inloggade på samma konto — ett Home Assistant-tillägg och en pc, eller en ny pc medan den gamla fortfarande kör — kastade varje av dem det andra av reläet ungefär var 30:e sekund, och din adress fortsatte fungera från det som höll den i det ögonblicket. Det blinkande Toolkit var det som nekades.

**Uppdatera till v2.5.1-beta eller nyare.** Båda Toolkit förblir nu registrerade, och markeringen säger vad som faktiskt händer: **Nyckeln avvisad av reläet — registrerar om** läker sig självt inom ungefär 30 sekunder; **Adressen används av ett annat Toolkit på det här kontot** betyder att det andra Toolkit håller din adress (bara ett kan åt gången, och det här kontrollerar igen var 30:e sekund); **Reläet kan inte nås** betyder att den här datorn inte når reläservern just nu. Om du bara tänkte köra ett Toolkit, logga ut från — eller avinstallera — det du inte längre använder. Alla detaljer i **[Fjärråtkomst och telefon](Remote-Access-and-Phone-sv)**.

---

## 🗓️ En schemalagd klippning kördes inte

I sannolikhetsordning:

1. **Toolkit var inte igång** — datorn av, i viloläge, tjänsten stoppad, containern nere. Scheman körs från *din dator*. Det här är den vanligaste orsaken.
2. **Tidszon** — **Inställningar → Tidszon** (egen sektion sedan v1.45.0); scheman körs vid den lokala tiden, inte webbläsarens tidszon eller den för maskinen som kör Toolkit.
3. **Klipparen kunde inte starta** — dockad med ett fel, lågt batteri, eller regn med ”klipp i regn” av.
4. **Ett kedjat uppdrag samma dag** väntade fortfarande på att den föregående klippningen skulle bli klar.
5. **Konkurrens om anslutningen** — se avsnittet ovan.

**Händelseloggen** i **[Avancerade data](Advanced-Data-Tab-sv)** säger vilken av dem det var.

---

## 🌱 Fräschhet / Kalender ser fel ut eller är långsam

**Det tar en stund första gången.** Den läser din **riktiga** klipphistorik från Lymow-molnet, sida för sida. Den värmer upp så fort du ansluter och cachar därefter. Att låta Toolkit vara igång håller den varm.

**En zon jag klippt är fortfarande röd.** Fräschhet krediterar bara zoner som en **slutförd** klippning faktiskt rapporterade som klippta — den gissar aldrig. En avbruten klippning, eller en klippning som inte rapporterade någon zonlista, färgar ingenting. Det är avsiktligt: ett överoptimistiskt grönt är värre än ett inaktuellt rött.

**Allt är grönt / allt är rött.** Kontrollera dina dagtrösklar i **[Inställningar](Settings-Tab-sv)**, och prova att växla **Avancerat** (som räknar in varje klippare på kontot). Om det fortfarande är uppenbart fel är det värt att [rapportera](Reporting-Bugs-and-Security-sv).

---

## 🖌️ Målningen av klippt yta ser fel ut

- **Nästan inget målat, trots att förloppet säger 50–60 %?** Det var en bugg, åtgärdad i **v1.45.1** — [uppdatera](Updating-sv). Före det ritade Toolkit klipparens rapport som ett tunt spår av punkter i stället för de ytor den beskriver, så bara smala remsor fylldes i och den öppna gräsmattan såg orörd ut.
- **Målningen ser mycket tunnare ut än förut?** Det är avsiktligt, från **v1.45.2**. Den brukade ritas ungefär fyra gånger för bred — ett band på ungefär 1,7 m för en klippare som klipper 40 cm — vilket dolde luckor. Den ritas nu i klipparens verkliga klippbredd, så missade remsor och överlapp syns ärligt. Den ifyllda klippta ytan i sig är oförändrad; den kommer direkt från klipparen.
- **Grönt överallt utom några fläckar inne i en zon?** De fläckarna är korrekta — klipparen rapporterar de bitar den var tvungen att hoppa över (hinder, mark den inte kunde nå), och Toolkit visar dem i stället för att låtsas att zonen är heltäckt.
- **En färdig zon visar nu luckor där den förut blev helgrön?** Det är avsiktligt, från **v1.48.2**. Att slutföra en zon brukade fylla i hela dess form, vilket målade över mark som klipparen aldrig faktiskt nådde. Kartan visar nu bara det klipparen rapporterade som klippt, så en färdig zon kan se fläckig ut — och där den gör det är gräsmattan också fläckig.
- Den visar den **aktuella klippsessionen** och **rensas automatiskt när en ny klippning startar** — från Toolkit, den officiella appen eller ett schema.
- **🗑️-knappen** raderar den permanent tills du klipper igen; den raderingen överlever omstarter.
- Att stänga av omkopplaren **Klippt** **döljer** den bara — registreringen fortsätter.
- Målning sker bara där klipparen faktiskt klipper, så passager visas blå och förbjudna zoner förblir tomma. Det är korrekt, inte en bugg.

---

## ⏸️ Klipparen pausar hela tiden (eller pausar aldrig)

**Den pausar ständigt på ett och samma ställe.** Det stället berättar något verkligt — kontrollera **[Länkvärme och Precisionsvärme](RTK-and-Link-Heat-Maps-sv)** för det. Om klipparen verkligen navigerar bra där på kameran, sätt den zonen eller passagen till **Endast vid fullständigt avbrott** eller **Pausa aldrig här** (länkvakt), eller ge den en lösare precisionsgräns. Ställ in det för *det stället*, inte globalt.

**Den pausar i samma ögonblick som en klippning startar, även med ”Hoppa över nära laddstationen” inställt.** Åtgärdat i v1.41. Två separata fel: inställningen tillämpades aldrig vid laddstationen, och precisionsvaktens värde sparades aldrig så det återställdes till 0 vid varje återanslutning och omstart. Uppdatera, och kontrollera sedan att värdet fortfarande finns kvar efter en omstart.

**Den vägrar lämna laddstationen.** Om laddstationen står i ett garage, en lada eller tätt intill huset är både fixen och radiolänken dåliga precis där. Höj **Hoppa över nära laddstationen** — båda vakterna har en, upp till 100 m.

**Den pausade några sekunder efter att ha lämnat laddstationen med ”Endast GPS” på skärmen, och den officiella appen sa Fast.** Före v2.2.2 bedömde precisionsskyddet bara robotens positioneringsflagga, och den flaggan visar Endast GPS i 5 till 30 sekunder efter varje avfärd medan RTK-mottagaren stannar på Fast med centimeterprecision. Från v2.2.2 kommer utslaget från båda avläsningarna, så uppdatera. Händer det fortfarande, öppna RTK-loggarna: en rad med **Fixkval.** 1 och **RTK** 2 är den svackan, som mottagaren gick i god för; en rad med **Fix** 0 eller 1 och **RTK** 0 är en verklig förlust av fixen på den platsen.

**Jag satte en lös gräns och den pausar ändå.** På versioner före v1.39 fick en mycket dålig avläsning Toolkit att väga in större delen av tomten på en gång och tillämpa den strängaste gräns den hittade någonstans, så en lös gräns satt för just det stället kunde aldrig få effekt. Uppdatera. Kontrollera också att inget som *överlappar* det stället har en strängare inställning — strängast vinner alltid.

**Den pausar aldrig.** Bekräfta att vaktens huvudomkopplare är på i ⚙️-fönstret, och att Toolkit faktiskt är igång — vakterna fungerar bara medan det är det.

**Slumpmässiga pauser, båda RTK-vakterna av, inget från den officiella appen, Återuppta fungerar alltid.** Det var motståndsregeln. Klipparen rapporterar ”fast – tar sig loss” varje gång den backar och svänger för att komma förbi något, och alla versioner före v2.2.3 pausade den i samma ögonblick som det tillståndet dök upp — och avbröt därmed en manöver som klipparen hade klarat själv — och med automatisk återupptagning av stod den sedan pausad utan felkod (alltså utan app-avisering). Platser med dålig RTK gör det värre: där viker klipparen av och slirar mer. Sedan v2.2.3 ger regeln först klipparen **30 sekunder** att ta sig loss själv, som den officiella appen gör. Uppdatera och öppna sedan händelseloggen: varje rad **Klippning pausad** säger nu **vem som pausade** — Toolkit (och vilken regel, vakt eller knapp), eller ”inte beordrat av Toolkit”, vilket betyder att klipparen pausade själv eller att en annan app gjorde det. Den raden är det första att läsa vid varje oväntad paus.

## 🎮 Fjärrstyrningen avslutade min klippning

Åtgärdat i v1.41. Att lämna manuell styrning brukade avbryta klippningen och kasta bort dess förlopp. Nu **pausar** den klippningen i stället, så du trycker på **Återuppta** och den fortsätter.

Sedan v2.2.3 sker den pausen bara när klipparen verkligen var fjärrstyrd. Home Assistants åtgärder stopp, docka och avbryt tar också klipparen ur fjärrstyrningsläget för säkerhets skull, och före v2.2.3 pausade det steget en klippare som helt enkelt klippte. Händelseloggen säger antingen **Lämnade fjärrstyrning — klippning pausad** eller **Lämnade fjärrstyrning — klippningen pausades inte**.

## 🔒 ”Uppdateringskontrollen misslyckades — certificate verify failed”

Åtgärdat i **v1.48.2**. Om du har en tidigare version behöver du uppdatera manuellt en gång (hämta installationsprogrammet från den [senaste versionen](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)); därefter fungerar uppdateringar i appen som vanligt.

Toolkit kunde logga in, visa din klippare och köra perfekt, men ändå misslyckas med att söka efter eller installera uppdateringar med ett certifikatfel — och dess eget meddelande föreslog föga hjälpsamt att ett antivirusprogram eller en proxy var boven. Oftast var det ingetdera. Olika delar av Toolkit kontrollerade internetcertifikat mot olika listor, och delen som sköter uppdateringar använde en som är tom på vissa installationer. Varje anslutning använder nu samma verifierade lista, **utöver det din dator redan litar på**, så inget som fungerade förut slutar fungera.

Om din arbetsplats eller ditt antivirusprogram verkligen inspekterar säkra anslutningar finns dess certifikat inte i någons standardlista. Spara det certifikatet till en fil och sätt **`LYMOW_CA_BUNDLE`** till dess sökväg:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` och starta sedan om Lymow-tjänsten.
- **Linux/macOS:** lägg till `LYMOW_CA_BUNDLE=/path/to/root.pem` i tjänstens miljö och starta om den.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` med filen inuti din monterade `./data`.

Om filen inte kan läsas säger Toolkit det i stället för att tyst ignorera den.

---

## ⚙️ En inställning fastnar inte

- **Kartinställningar kräver en inaktiv klippare.** Klippvinkel, avstånd, klippordning, kantvarv och liknande skrivs in i kartan, och klipparen får inte hålla på att klippa.
- **Kontrollera per-zon-regeln.** Inget valt = **globalt**. Zoner valda = bara de värden som skiljer sig från det globala blir **de zonernas** anpassade inställningar. Om en inställning verkar ”återgå” kan det vara att du tittar på en annan omfattning än den du sparade, eller att en global sparning valde **Skriv över zoner**. Se **[Klippinställningar](Cutting-Settings-Explained-sv)**.
- **Inställningar per zon lagras på klipparen**, så de består oavsett om Toolkit är igång eller inte. **Kartkonfigurationsskanning** (Inställningar → Avancerat) listar, för varje zon, vad den lagrar själv och vad den kommer att klippa med.
- Varje kartskrivning **läses tillbaka och bekräftas**. Om den inte tillämpades talar Toolkit om det i stället för att påstå att det lyckades.

---

## 🪟 Windows Defender flaggade installationsprogrammet

Den osignerade **`.exe`**-filen kan utlösa ett falskt larm (ofta `Trojan:Script/Wacatac.H!ml`). Det är en känd egenhet i maskininlärningen som drabbar osignerade installationsprogram i hela branschen. **Använd `.msi`** — det är precis därför den är standardvalet. Se **[Installera på Windows](Install-Windows-sv)**.

---

## Versionen visar 0.0.0

Något gick fel med installationen eller containerbygget. Installera om från den [senaste versionen](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), och om det kvarstår, [rapportera det](Reporting-Bugs-and-Security-sv).

---

## Fortfarande fast?

1. Ta fram din **version** (sidhuvudet) och en **📋 Kopiera** av **Händelseloggen** från **[Avancerade data](Advanced-Data-Tab-sv)**.
2. Fråga i [Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/), eller öppna ett [ärende](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Klistra inte in** din kontoinloggning eller råa kart-/GPS-data någonstans offentligt.
