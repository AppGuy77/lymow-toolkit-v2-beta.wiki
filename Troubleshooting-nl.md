🌐 [🇬🇧 English](Troubleshooting) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Problemen oplossen

Begin hier. De meeste problemen vallen in een van deze categorieën.

---

## De kaart ziet er verkeerd uit, of mijn maaier ontbreekt erop

**Vóór v1.49.1** kon de Toolkit, als de eigen kaart van je maaier nog niet was binnengekomen, een **back-up
die je eerder had opgeslagen** tekenen — soms maanden oud — zonder dat daar iets op wees. Dat doet hij niet meer:
back-ups worden alleen nog gebruikt om te herstellen. Als de kaart niet getoond kan worden, vertelt de Toolkit nu waarom
(in slaapstand, opnieuw aan het verbinden, een andere app die de cloudverbinding van je account vasthoudt, of een verlopen login),
en als hij de kopie uit je Lymow-account laat zien, zegt hij hoe oud die kopie is.

**Een ontbrekend maaier-icoon** op een verder correcte kaart was een aparte fout, ook opgelost in v1.49.1: een
maaier die op het nulpunt van zijn kaart geparkeerd stond, meldde zijn positie op een manier die de kaart weggooide. Als het icoon
na het bijwerken nog steeds ontbreekt, zegt de kaart nu dat er geen positie is gemeld — sommige
maaiers melden er alleen een tijdens het maaien.

## "Refresh Token has expired" / de Toolkit lijkt verbonden, maar niets werkt

Je Lymow-login is verlopen. De cloud van Lymow geeft elke login een levensduur van ongeveer een maand en
niets hier kan dat verlengen.

**Vanaf v1.49** zegt de Toolkit dat zelf en toont hij vanzelf het inlogscherm, met je e-mailadres en
regio al ingevuld — log in en je bent klaar. Vink meteen **Ingelogd blijven** aan, dan
vraagt hij het niet nog een keer ([hoe dat beveiligd is](First-Run-and-Sign-In-nl)).

**Op v1.48.2 en eerder** kon hij het je niet vertellen: de maaierlijst mislukte, knoppen deden niets,
en de oplossing was **Uitloggen** (rechtsboven) en opnieuw inloggen — de enige actie die de opgeslagen
login wiste.

Op de maaier zelf verandert er niets, en je opgeslagen link voor buitenshuis blijft werken, dus je kunt
inloggen waar je ook bent.

## 🌐 Ik kan het dashboard helemaal niet openen

**1. Draait het eigenlijk wel?**

| Platform | Controle |
|---|---|
| Windows | `Get-Service LymowToolkit` in PowerShell — of gebruik het **Lymow Tray**-icoon |
| Linux | `sudo systemctl status lymow` |
| macOS | staat het `./lymow`-Terminalvenster nog open? |
| Docker | `docker compose ps` en `docker compose logs --tail 50` |
| Home Assistant | de add-onpagina moet **Started** (Gestart) tonen |

**2. Kan de computer zelf erbij?**

```bash
curl -v http://localhost:8787
```

- **Werkt lokaal, maar niet vanaf andere apparaten** → firewall of verkeerd IP-adres → zie de sectie hieronder.
- **Werkt lokaal ook niet** → bekijk de logs:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / het tabblad **Log** van de add-on
  - Zoek naar `Uvicorn running on http://0.0.0.0:8787` — als die regel ontbreekt, is hij nooit
    gestart, en de fout erboven zegt waarom.

**3. Gebruik je Docker en werkt het op `localhost`, maar wordt de verbinding vanaf je telefoon geweigerd?**
Dan gebruik je vrijwel zeker het verkeerde compose-bestand. Linux/NAS/Pi gebruiken `docker-compose.yml`;
Docker Desktop op macOS/Windows gebruikt `docker-compose.desktop.yml`. Zie
**[Installeren met Docker](Install-Docker-nl)**.

---

## 📱 Werkt op de computer, niet vanaf mijn telefoon

1. **Juiste adres?** Gebruik het **LAN-IP** van de computer, niet `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · Systeeminstellingen → Wi-Fi → Details (macOS).
2. **Zelfde Wi-Fi?** Telefoons schakelen graag stilletjes over naar mobiel internet, of naar een gastnetwerk dat
   is afgeschermd van de rest van het LAN.
3. **Firewall** — de gebruikelijke boosdoener:
   - **Linux:** `sudo ufw status verbose`; als 8787 niet is toegestaan:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** accepteer de melding van Docker/Windows, of in een PowerShell als beheerder:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (Het `.msi`-installatieprogramma voegt deze regels voor je toe — als je ze hebt verwijderd, zet dit ze terug.
     8788 brengt het WiFi-camerabeeld naar browsers op andere pc's in je netwerk.)
   - **macOS:** Systeeminstellingen → Netwerk → Firewall → inkomende verbindingen toestaan.

---

## 🔑 Problemen met inloggen

**Mijn maaier staat niet in de lijst.**
Negen van de tien keer is het de **verkeerde regio**. Gebruik **Uitloggen** in de kopbalk en log daarna
opnieuw in met **US**, **Europe**, **Sydney** of **Hong Kong** — de regio waarin je Lymow-account
is aangemaakt.

**Inloggen met Google of Apple komt niet tot een einde.**
- Kijk je vanaf een **telefoon of een andere computer**? De inlogbrowser draait op de **computer met
  de Toolkit**, dus de wachtwoordmanager van je telefoon kan niet automatisch invullen — typ het wachtwoord één keer.
- **Apple vanaf een telefoon of een andere computer:** gebruik het e-mailadres en wachtwoord van je
  Apple Account plus de 6-cijferige code. Apples optie **Log in met iPhone** wordt alleen aangeboden
  als je inlogt op de computer met de Toolkit zelf.
- Dat het inlogvenster **vanzelf sluit** is normaal. Ga terug naar het tabblad van de Toolkit; meestal ben
  je al ingelogd.
- Op een **headless Linux-server** gebruikt het inloggen een Chromium op de machine zelf. Als die niet geïnstalleerd kon worden,
  gebruik dan **e-mail/wachtwoord** — daar is dit allemaal niet voor nodig.
- Zie **[Eerste keer starten en inloggen](First-Run-and-Sign-In-nl)**.

**Ik ben mijn dashboardwachtwoord vergeten.**
Gebruik **Wachtwoord vergeten?** op het vergrendelscherm. Dat wist het wachtwoord zodat je een nieuw kunt instellen, en voor de
veiligheid logt het de Toolkit ook uit bij je Lymow-account — zodat niemand met alleen een nieuw wachtwoord
bij je maaier kan. Daarna log je opnieuw in bij Lymow; je kaarten, back-ups en instellingen blijven bewaard.

Totdat je weer bij Lymow bent ingelogd, staan geplande maaibeurten en de veiligheidsbewaking stil.

---

## 🔌 "Een andere app gebruikt dit account" / de verbinding valt steeds weg

**De Lymow-cloud staat één verbinding per account toe.** Als de officiële telefoon-app, een tweede
Toolkit-installatie (bijvoorbeeld een NAS *en* een Home Assistant-add-on) of een andere integratie tegelijk
is ingelogd, gooien ze elkaar om de beurt offline.

De Toolkit merkt dit en gaat er netjes mee om — hij meldt het in de kopbalk, doet een stap terug
in plaats van om de verbinding te vechten, en legt elke uitval vast in het **Gebeurtenislogboek**. Opdrachten
zoals het aan- of uitzetten van het lampje overleven een korte uitval in plaats van te mislukken.

**De oplossing:** draai **één** Toolkit-instantie, en sluit de officiële Lymow-app als je hem niet
actief gebruikt.

De kopbalk maakt ook onderscheid tussen **"opnieuw verbinden…"** en een gezonde, rustige verbinding, zodat je
het verschil ziet tussen een echt probleem en een stil moment.

---

## 🎯 Een zone maait met het verkeerde patroon of de verkeerde instellingen

Vóór v1.50.3 kon het starten van een maaibeurt stilletjes een deel van de opgeslagen instellingen van een zone op de
maaier wissen (de maaier vervangt de instellingen van een zone in hun geheel, en de Toolkit schreef er maar een deel van) — een
zone met een aangepaste hoek maaide dan met het globale patroon. v1.50.3 lost het schrijven op, maar een zone
die al gewist was, blijft gewist tot ze opnieuw wordt geschreven: **open de instellingen van die zone en
druk één keer op Opslaan**. Het gebeurtenislogboek toont dan "Zone-instellingen verzonden" en "Zone-instellingen bevestigd op
de maaier" met alles wat de zone daadwerkelijk gaat gebruiken.

## 📷 De camera start niet

1. **Is de maaier wakker?** Een slapende maaier in het laadstation kan de camera niet van stroom voorzien. Maak hem wakker en probeer
   het met de maaier **uit het laadstation**.
2. **Wi-Fi vs 4G.** De gratis Wi-Fi-cameraroute werkt alleen als de **Toolkit op hetzelfde
   netwerk zit als de maaier**. Is hij ergens anders geïnstalleerd, dan gebruikt de camera altijd **4G — mobiele data**.
   De statusregel vertelt je welke van de twee je gebruikt.

2b. **JE ROUTER MOET MULTICAST TOESTAAN.** Dit is veruit de meest voorkomende oorzaak van "de Wi-Fi-camera
   verbindt nooit, hij valt altijd terug op 4G" — en het ziet er precies uit als een kapotte camera, in de
   Toolkit **én** in de officiële Lymow-app. De Wi-Fi-camera is een **rechtstreekse verbinding tussen je
   telefoon/pc en de maaier**, en die twee vinden elkaar via **multicast** (mDNS). Als je router
   multicast tussen draadloze apparaten blokkeert of wegsnoeit, kunnen ze elkaar nooit vinden, dus start het beeld nooit.
   Controleer dit op je router (de namen verschillen per merk):

   | Instelling | Zet op |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Een werkend voorbeeld (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **IGMP Snooping UIT zetten maakt de Wi-Fi-camera
   kapot** — het moet AAN staan, samen met multicast routing.

   Zorg er ook voor dat de maaier en je telefoon/pc op **hetzelfde netwerk** zitten — niet op een gast- of IoT-netwerk,
   want dat schermen de meeste routers bewust af van al het andere.

   Er is niets mis met je maaier of de Toolkit als dit gebeurt: **4G blijft werken** omdat
   dat via de cloud loopt in plaats van over je eigen netwerk.

2c. **Een ZWAK Wi-Fi-signaal is een ander probleem.** Als de Toolkit *"Wi-Fi-signaal te zwak voor
   video"* meldt met een waarde van **-75 dBm** of lager, helpt geen enkele routerinstelling — de eigen
   Wi-Fi van de maaier is te zwak om vanaf die plek een videostream te dragen. Zet de maaier dichterbij, plaats
   een accesspoint/versterker bij het gazon, of gebruik 4G voor de camera. (Telemetrie en opdrachten zijn
   piepklein en overleven een zwakke verbinding nog lang nadat de video stopt.)
3. **Forceren.** Met de instelling **Cameraverbinding** (Auto / Wi-Fi / 4G) kies je zelf. Als je
   maaier alleen maar op mobiel internet werkt, kies dan **4G**. De keuze geldt per maaier en is dezelfde op het
   tabblad Afstandsbediening, de Overzichtscamera en het raster, op elk apparaat waarmee je je aanmeldt.
3b. **Een geweigerd beeld zegt waarom.** Als de Toolkit geen WiFi-beeld toont, noemt de status de reden —
   bijvoorbeeld dat de maaier zijn eigen adres nog niet heeft gemeld en het cloudrecord voor hem het adres van
   een andere maaier is — en probeert hij het vanzelf opnieuw zodra de maaier antwoordt. Het algemene advies
   "zelfde netwerk / multicast" verschijnt alleen als er helemaal niets antwoordde.
3c. **"Via Toolkit" is de relay** (v2.1.8). Buitenshuis, via Home Assistant of Nabu Casa, of als de
   directe verbinding niet tot stand kwam, haalt de Toolkit het camerabeeld op via je thuisnetwerk en geeft het aan je door.
   Staat er in de status *"WiFi via Toolkit geweigerd: …"*, dan zijn de woorden daarachter de eigen reden van de
   Toolkit — bijvoorbeeld dat de gegevensschijf vol is (de Toolkit noemt de vrije ruimte). Toont een iPhone **"Tik om
   het livebeeld te starten"**, dan heeft de telefoon zelf het automatisch afspelen geblokkeerd (Low Power Mode): tik erop.
   Een Windows-pc op een gewone `http://`-pagina speelt de relay af via WebRTC over poort 8788 van de
   Toolkit-computer; *"kon de videopoort van de Toolkit-computer niet bereiken"* betekent dat die poort wordt
   geblokkeerd door de firewall van de Toolkit-computer (het Windows-installatieprogramma zet hem open;
   Docker Desktop heeft de `8788`-toewijzingen uit het compose-bestand nodig).
4. **Hij probeert het op 4G zelf één keer opnieuw** en zegt daarna gewoon dat het niet is gelukt in plaats van
   eindeloos te blijven draaien. Een beeld dat halverwege wegvalt, meldt **"verbinding verbroken"**.
5. **Op macOS of Linux werkte de Wi-Fi-camera vóór v1.44.0 helemaal nooit.** Een onderdeel dat hij
   nodig heeft (ffmpeg) was niet geïnstalleerd, dus viel hij stilletjes terug op **4G — mobiele data**, bij elke
   sessie. Bijwerken lost dit op — en vanaf v1.50.2 wordt ffmpeg helemaal niet meer gebruikt: de Wi-Fi-camera draait op
   een veel kleinere hulpcomponent (go2rtc) die het installatieprogramma voor je instelt en die het je vertelt als dat niet lukt.
6. **Installeer op macOS met `sudo`.** Zonder dat draait de Toolkit als een gewone achtergrond-app,
   en macOS blokkeert die bij het bereiken van apparaten op je eigen netwerk — de camera mislukt dan met
   **"No route to host"**, ook al is de maaier bereikbaar. Zie
   **[Installeren op macOS](Install-macOS-nl)**.

Vanaf v1.44.0 vertelt de Toolkit *waarom* de camera mislukte in plaats van altijd de Wi-Fi de schuld te geven — een ontbrekend
onderdeel, een onbereikbare maaier en een geweigerde stream lezen nu allemaal anders.

Zie **[Tabblad Afstandsbediening](Remote-Tab-nl)**.

---

## 🌍 De QR-code toont alleen mijn lokale IP-adres

Het telefoonscherm toont `http://192.168.x.x:8787` en de link voor buitenshuis verschijnt nooit.

De link voor buitenshuis heeft een klein hulpprogramma nodig. Dat zit ingebouwd op Windows, Docker en Home Assistant,
en wordt gedownload als je installeert op **Linux of macOS** — dus als die download niet is afgemaakt, kon
toegang van buitenaf nooit starten. Vóór **v1.46.3** zei niets dat, waardoor dit eruitzag alsof de
link gewoon traag was.

**Werk bij naar v1.46.3 of nieuwer.** De Toolkit installeert het hulpprogramma zelf bij het opstarten en elke keer dat je
toegang van buitenaf weer inschakelt, controleert of het werkt voordat hij het gebruikt, en het telefoonscherm vertelt je nu
of het aan het downloaden is of waarom het niet kan starten. Je hoeft niets met de hand te installeren.

Twee andere dingen om te controleren: je moet **ingelogd zijn bij je Lymow-account** om de link te laten
aanmaken, en de schakelaar **Toegang onderweg** (naast de QR-knop) moet aan staan. Alle details staan in
**[Toegang op afstand en je telefoon](Remote-Access-and-Phone-nl)**.

---

## 🔁 Het teken bij Toegang onderweg wisselt steeds tussen Starten en Service draait niet

Het teken naast de schakelaar **Toegang onderweg** wisselt om de paar seconden tussen ⌛ Starten en ❌ Service draait niet — en toch opent het mower-xxxx-adres gewoon op je telefoon.

Vóór **v2.5.1-beta** bewaarde de relay maar één sleutel per Lymow-account. Met twee toolkits ingelogd op hetzelfde account — een Home Assistant-add-on en een pc, of een nieuwe pc terwijl de oude nog draait — gooide elk de ander ongeveer elke 30 seconden van de relay, en je adres bleef werken vanaf de toolkit die het op dat moment vasthield. De flikkerende toolkit was de geweigerde.

**Update naar v2.5.1-beta of nieuwer.** Beide toolkits blijven nu geregistreerd, en het teken zegt wat er echt gebeurt: **Sleutel geweigerd door de relay — opnieuw registreren** herstelt zichzelf binnen ongeveer 30 seconden; **Adres in gebruik door een andere Toolkit op dit account** betekent dat de andere toolkit je adres vasthoudt (er kan er maar één tegelijk, en deze probeert het elke 30 seconden opnieuw); **Relay niet bereikbaar** betekent dat deze computer de relayserver nu niet kan bereiken. Wilde je maar één toolkit draaien, log dan uit bij — of verwijder — de toolkit die je niet meer gebruikt. Alle details in **[Toegang op afstand & telefoon](Remote-Access-and-Phone-nl)**.

---

## 🗓️ Een geplande maaibeurt is niet uitgevoerd

In volgorde van waarschijnlijkheid:

1. **De Toolkit draaide niet** — computer uit, in slaapstand, service gestopt, container gestopt.
   Schema's worden uitgevoerd vanaf *je computer*. Dit is de nummer één oorzaak.
2. **Tijdzone** — **Instellingen → Tijdzone** (sinds v1.45.0 een eigen sectie); schema's gaan af op
   die lokale tijd, niet op de tijdzone van de browser of van de machine waarop de Toolkit draait.
3. **De maaier kon niet starten** — in het laadstation met een storing, lage accu, of regen terwijl "maaien in de regen"
   uit staat.
4. **Een gekoppelde taak op dezelfde dag** wachtte nog tot de vorige maaibeurt klaar was.
5. **Strijd om de verbinding** — zie de sectie hierboven.

Het **Gebeurtenislogboek** in **[Geavanceerde gegevens](Advanced-Data-Tab-nl)** vertelt welke het was.

---

## 🌱 Versheid / Kalender ziet er verkeerd uit of is traag

**De eerste keer openen duurt even.** Hij leest je **echte** maaigeschiedenis uit de Lymow-cloud,
pagina voor pagina. Dat begint zodra je verbinding maakt en wordt daarna in de cache bewaard. Laat je de
Toolkit draaien, dan blijft die warm.

**Een zone die ik heb gemaaid is nog steeds rood.** Versheid rekent alleen zones mee waarvan een **voltooide** maaibeurt
daadwerkelijk heeft gemeld dat ze gemaaid zijn — hij gokt nooit. Een onderbroken maaibeurt, of een maaibeurt zonder zonelijst,
kleurt niets. Dat is bewust: een te optimistisch groen is erger dan een verouderd rood.

**Alles is groen / alles is rood.** Controleer je dagdrempels in
**[Instellingen](Settings-Tab-nl)** en probeer **Geavanceerd** aan of uit te zetten (dat neemt elke maaier op het
account mee). Als het dan nog steeds duidelijk fout is, is het de moeite waard om het
[te melden](Reporting-Bugs-and-Security-nl).

---

## 🖌️ Het gemaaide gebied wordt verkeerd ingekleurd

- **Bijna niets ingekleurd, terwijl de voortgang 50-60% zegt?** Dat was een bug, opgelost in
  **v1.45.1** — [bijwerken](Updating-nl). Daarvoor tekende de Toolkit de melding van de maaier als een dun
  spoor van punten in plaats van de gebieden die ze beschrijft, dus alleen smalle stroken werden gevuld en het
  open gazon leek onaangeraakt.
- **Ziet de inkleuring er veel dunner uit dan vroeger?** Dat is bewust, vanaf **v1.45.2**. Ze werd
  ongeveer vier keer te breed getekend — een band van ruwweg 1,7 m breed voor een maaier die 16 inch maait — waardoor
  gaten werden verdoezeld. Ze wordt nu op de echte maaibreedte van de maaier getekend, zodat gemiste stroken en overlap eerlijk
  zichtbaar zijn. Het ingevulde gemaaide gebied zelf is ongewijzigd; dat komt rechtstreeks van de maaier.
- **Overal groen, behalve een paar plekken binnen een zone?** Die plekken kloppen — de maaier
  meldt de stukjes die hij moest overslaan (obstakels, grond die hij niet kon bereiken), en de Toolkit laat
  ze zien in plaats van te doen alsof de zone helemaal gedekt is.
- **Een afgeronde zone toont nu gaten waar ze vroeger egaal groen werd?** Dat is bewust, vanaf
  **v1.48.2**. Het afronden van een zone vulde vroeger de hele vorm in, waardoor ook grond werd ingekleurd die de
  maaier nooit had bereikt. De kaart toont nu alleen wat de maaier heeft gemeld te hebben gemaaid, dus een
  afgeronde zone kan er vlekkerig uitzien — en waar dat zo is, is het gazon ook vlekkerig.
- Ze toont de **huidige maaisessie** en **wordt automatisch gewist als een nieuwe maaibeurt start** —
  vanuit de Toolkit, de officiële app of een schema.
- De **🗑️-knop** wist ze definitief tot je weer maait; dat wissen overleeft een herstart.
- De schakelaar **Gemaaid** uitzetten **verbergt** ze alleen — het vastleggen gaat door.
- Er wordt alleen ingekleurd waar de maaier echt maait, dus doorgangen zijn blauw en verboden zones
  blijven leeg. Dat klopt, het is geen bug.

---

## ⏸️ De maaier blijft pauzeren (of pauzeert nooit)

**Hij pauzeert voortdurend op één plek.** Die plek vertelt je iets echts — bekijk er de
**[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)** voor. Als de maaier daar met zijn camera werkelijk
prima zijn weg vindt, zet die zone of doorgang dan op **Alleen bij een volledige uitval** of **Hier nooit
pauzeren** (verbindingsbewaking), of geef hem een ruimere nauwkeurigheidslimiet. Stel het in voor *die plek*, niet globaal.

**Hij pauzeert zodra een maaibeurt start, zelfs met "Bij het laadstation overslaan" ingesteld.** Opgelost in v1.41. Twee
aparte fouten: de instelling werd bij het laadstation nooit toegepast, en de waarde van de nauwkeurigheidsbewaking werd nooit
opgeslagen, waardoor die bij elke herverbinding en herstart terugviel op 0. Werk bij en controleer daarna of de waarde er na
een herstart nog staat.

**Hij komt het laadstation niet uit.** Als het laadstation in een garage of schuur staat, of strak tegen het huis, zijn
de fix en de radioverbinding precies daar allebei slecht. Zet **Bij het laadstation overslaan** hoger — beide bewakingen hebben
er een, tot 100 m.

**Hij pauzeerde seconden na het vertrek van het dock met „Alleen gps” op het scherm, en de officiële app zei Fixed.** Vóór v2.2.2 oordeelde de precisiebewaking alleen op de positioneringsvlag van de maaier, en die vlag toont na elk vertrek 5 tot 30 seconden Alleen gps terwijl de RTK-ontvanger met centimeterprecisie op Fixed blijft. Sinds v2.2.2 komt het oordeel uit beide metingen, dus werk bij. Gebeurt het nog steeds, open dan de RTK-logs: een rij met **Fixkwal.** 1 en **RTK** 2 is die dip, waar de ontvanger voor instond; een rij met **Fix** 0 of 1 en **RTK** 0 is een echt verlies van de fix op die plek.

**Ik heb een ruime limiet ingesteld en hij pauzeert nog steeds.** Op versies vóór v1.39 liet een heel slechte meting de
Toolkit het grootste deel van het terrein in één keer meewegen en de strengste limiet toepassen die hij ergens vond, zodat een
ruime limiet voor precies die plek nooit effect kon hebben. Werk bij. Controleer ook of niets dat die plek *overlapt*
een strengere instelling heeft — de strengste wint altijd.

**Hij pauzeert nooit.** Controleer of de hoofdschakelaar van de bewaking aan staat in het ⚙️-venster, en of de Toolkit
echt draait — bewakingen werken alleen zolang dat zo is.

**Willekeurige pauzes, beide RTK-bewakers uit, niets van de officiële app, Hervatten werkt altijd.** Dat was de weerstandsregel. De maaier meldt 'vast – werkt zich los' telkens als hij achteruit rijdt en draait om ergens langs te komen, en elke versie vóór v2.2.3 pauzeerde hem op het moment dat die toestand verscheen — waarmee een manoeuvre werd afgebroken die de maaier zelf had afgemaakt — en met automatisch hervatten uit stond hij daarna gepauzeerd zonder storingscode (dus zonder app-melding). Plekken met slechte RTK maken het erger: daar wijkt de maaier vaker af en slipt hij meer. Sinds v2.2.3 geeft de regel de maaier eerst **30 seconden** om zich los te werken, zoals de officiële app doet. Werk bij en open het gebeurtenislogboek: elke regel **Maaien gepauzeerd** zegt nu **wie hem pauzeerde** — de Toolkit (en welke regel, bewaker of knop), of 'niet door de Toolkit opgedragen', wat betekent dat de maaier zelf pauzeerde of een andere app dat deed. Die regel is het eerste wat je leest bij elke onverwachte pauze.

## 🎮 De afstandsbediening heeft mijn maaibeurt beëindigd

Opgelost in v1.41. Handmatige besturing verlaten annuleerde vroeger de maaibeurt en gooide de voortgang weg. Nu wordt
de maaibeurt **gepauzeerd**, zodat je op **Hervatten** drukt en hij verdergaat.

Sinds v2.2.3 gebeurt die pauze alleen als de maaier echt onder afstandsbediening stond. De acties stop, dock en annuleren van Home Assistant halen de maaier voor de zekerheid ook uit de afstandsbedieningsmodus, en vóór v2.2.3 pauzeerde die stap een maaier die gewoon aan het maaien was. Het gebeurtenislogboek zegt **Afstandsbediening verlaten — maaien gepauzeerd** of **Afstandsbediening verlaten — het maaien is niet gepauzeerd**.

## 🔒 "Update check failed — certificate verify failed"

Opgelost in **v1.48.2**. Zit je op een eerdere versie, dan moet je één keer handmatig bijwerken (haal
het installatieprogramma van de [nieuwste release](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
daarna werken de updates in de app weer normaal.

De Toolkit kon inloggen, je maaier tonen en perfect draaien, maar toch niet controleren op updates of ze installeren
vanwege een certificaatfout — en de eigen melding suggereerde weinig behulpzaam dat een antivirus of proxy
de schuldige was. Meestal was dat geen van beide. Verschillende onderdelen van de Toolkit controleerden internetcertificaten
tegen verschillende lijsten, en het onderdeel dat updates afhandelt gebruikte er een die op sommige installaties leeg is.
Elke verbinding gebruikt nu dezelfde geverifieerde lijst, **toegevoegd aan wat je computer al
vertrouwt**, zodat niets dat eerder werkte ermee ophoudt.

Als je werkgever of antivirus beveiligde verbindingen écht inspecteert, staat dat certificaat in
niemands standaardlijst. Sla dat certificaat op in een bestand en zet **`LYMOW_CA_BUNDLE`** op het pad ervan:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"` en herstart daarna
  de Lymow-service.
- **Linux/macOS:** voeg `LYMOW_CA_BUNDLE=/path/to/root.pem` toe aan de omgeving van de service en herstart die.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` met het bestand in je gekoppelde `./data`.

Als het bestand niet gelezen kan worden, zegt de Toolkit dat in plaats van het stilletjes te negeren.

---

## ⚙️ Een instelling blijft niet staan

- **Kaartinstellingen vereisen een inactieve maaier.** Maaihoek, baanafstand, maaivolgorde, randrondes en
  dergelijke worden in de kaart geschreven, en de maaier mag dan niet aan het maaien zijn.
- **Controleer de per-zone-regel.** Niets geselecteerd = **globaal**. Zones geselecteerd = alleen de waarden
  die afwijken van de globale instelling worden de aangepaste instellingen van **die zones**. Als een instelling lijkt
  "terug te springen", kijk je misschien naar een ander bereik dan je hebt opgeslagen, of heeft een globale opslag
  **Zones overschrijven** gekozen. Zie **[Maai-instellingen](Cutting-Settings-Explained-nl)**.
- **Instellingen per zone staan op de maaier**, dus ze blijven staan of de Toolkit nu draait
  of niet. **Kaartconfiguratie scannen** (Instellingen → Geavanceerd) toont voor elke zone wat ze zelf
  opslaat en waarmee ze gaat maaien.
- Elke kaartschrijfactie wordt **teruggelezen en bevestigd**. Als ze niet is toegepast, vertelt de Toolkit je dat
  in plaats van succes te claimen.

---

## 🪟 Windows Defender heeft het installatieprogramma gemarkeerd

De niet-ondertekende **`.exe`** kan een vals alarm veroorzaken (vaak `Trojan:Script/Wacatac.H!ml`). Het is
een bekende eigenaardigheid van machine learning die niet-ondertekende installatieprogramma's in de hele branche treft. **Gebruik de `.msi`**
— dat is precies waarom die de standaard is. Zie **[Installeren op Windows](Install-Windows-nl)**.

---

## De versie toont 0.0.0

Er is iets misgegaan bij de installatie of het bouwen van de container. Installeer opnieuw vanaf de
[nieuwste release](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), en als
het aanhoudt, [meld het](Reporting-Bugs-and-Security-nl).

---

## Kom je er nog steeds niet uit?

1. Noteer je **versie** (kopbalk) en maak een **📋 Kopie** van het **Gebeurtenislogboek** in
   **[Geavanceerde gegevens](Advanced-Data-Tab-nl)**.
2. Vraag het in de [Facebook-groep](https://www.facebook.com/share/g/1Jc7YfPStf/), of open een
   [issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Plak nooit** je accountgegevens of ruwe kaart-/GPS-data ergens openbaar.
