🌐 [🇬🇧 English](FAQ) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · [🇩🇰 Dansk](FAQ-da) · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt)

# Veelgestelde vragen

## De basis

**Wat is dit?**
Een gratis begeleidend dashboard voor de Lymow One. Je draait het op je eigen computer; het logt in
met je Lymow-account en bestuurt je echte maaier — en voegt daarbovenop een planner, een kalender met
maaigeschiedenis, een versheidskaart, RTK- en radioverbindingskaarten en automatische veiligheidsbewaking toe.

**Is het door Lymow gemaakt?**
Nee. Het is een onafhankelijk communityproject — **niet gelieerd aan, goedgekeurd door of ondersteund door
Lymow**. Stel er geen vragen over aan de klantenservice van Lymow.

**Kost het iets?**
Nee. Het is gratis en open source (GNU AGPL v3).

**Vervangt het de officiële app?**
Nee — het is een aanvulling. Kaarten maken (zones tekenen, splitsen, samenvoegen) doe je nog steeds in de
officiële app. Al het andere is hier over het algemeen fijner.

**Vervalt hiermee mijn garantie?**
Het praat met je maaier op dezelfde manier als de officiële app, met je eigen account. Maar jij bent
verantwoordelijk voor het naleven van je garantievoorwaarden en de plaatselijke wetgeving. Zie
**[Veiligheid en disclaimer](Safety-and-Disclaimer-nl)**.

---

### Kan ik de Toolkit in mijn eigen taal gebruiken?

Ja. Instellingen → **Taal** biedt 17 talen, en het inlogscherm heeft dezelfde keuzelijst.
De keuze wordt op de server opgeslagen, dus elk apparaat dat de Toolkit opent volgt hem. Wikipagina's
die in jouw taal bestaan, worden via de 📚-knop in jouw taal gelinkt; pagina's die nog niet vertaald zijn,
openen in het Engels. Zie [Instellingen](Settings-Tab#-language-).

## Het draaien

**Moet mijn computer aan blijven staan?**
**Ja, voor alles wat automatisch is.** Plannen, de veiligheidsbewaking, de heatmaps en het vastleggen van de
geschiedenis draaien allemaal vanaf je computer. Het **browsertabblad hoeft niet open te staan** — maar het
programma moet wel draaien.

**Wat is de beste machine om het op te draaien?**
Iets wat altijd aan staat en stil is: een Raspberry Pi, een NAS of Home Assistant. Een desktop-pc werkt
prima zolang je hem niet in de slaapstand zet.

**Moet het op hetzelfde netwerk zitten als de maaier?**
**Nee** — alles loopt via de cloud. De **enige** uitzondering is het gratis camerapad via Wi-Fi.
Installeer je het ergens anders, dan gebruikt de camera altijd **4G/mobiele data**. Zie
**[Tabblad Afstandsbediening](Remote-Tab-nl)**.

**Kan ik het op twee computers tegelijk draaien?**
Niet echt — de Lymow-cloud staat **één verbinding per account** toe, dus twee instanties (of één
instantie plus de officiële app) gooien elkaar om de beurt offline. Kies er één.

**Werkt het met meerdere maaiers?**
Ja. Kies de maaier in de kopbalk. De kaart van elke maaier wordt strikt gescheiden gehouden, zodat een opdracht
nooit bij de verkeerde terechtkomt.

**Welke regio's worden ondersteund?**
VS, Europa, Sydney en Hongkong — kies de regio waar je Lymow-account bij hoort.

---

## Veiligheid en bediening

**Kan hij maaien terwijl ik weg ben?**
Ja — daar is de planner voor. Maar lees
**[Veiligheid en disclaimer](Safety-and-Disclaimer-nl)**: een robot met messen die zonder toezicht draait is
jouw keuze en jouw verantwoordelijkheid.

**Wat gebeurt er als mijn internet wegvalt tijdens het maaien?**
De maaier maait gewoon door — hij is autonoom. Wat stopt is het *toezicht* van de Toolkit: de bewaking
kan hem niet pauzeren en je kunt hem niet zien. Zodra de verbinding terug is, maakt de Toolkit opnieuw verbinding en
haalt hij de geschiedenis op.

**Draaien de messen door als de camera wegvalt tijdens de afstandsbediening?**
Nee. Handmatig laten draaien van de messen in het tabblad Afstandsbediening mag alleen **zolang er een live camerabeeld
binnenkomt**, afgedwongen door de Toolkit zelf. Valt het beeld weg, dan stoppen de messen. Normaal
autonoom maaien wordt hier niet door beïnvloed.

**Kan hij de maaier stoppen als de GPS slecht wordt?**
Ja — dat is de **RTK-nauwkeurigheidsbewaking**, met een aparte **verbindingsbewaking** voor wanneer de radioverbinding
met het basisstation wegvalt. Zie
**[Veiligheidsbewaking](Safety-Guards-and-Auto-Recovery-nl)**.

---

## Functies

**Waarom wordt de messnelheid als Eco/Standaard/Power/Turbo getoond in plaats van als rpm?**
Omdat dat is wat de maaier daadwerkelijk accepteert — vier niveaus. Eerdere versies boden een rpm-getal
dat de maaier afkapte op het maximum, waardoor de messen **de hele tijd op Turbo** draaiden.
Namen tonen is eerlijk. Het *gemeten* toerental staat in de
diagnose van **[Geavanceerde gegevens](Advanced-Data-Tab-nl)**.

**Waarom kan ik de maaisnelheid niet aanpassen tijdens een maaibeurt?**
Daar bestaat geen cloudopdracht voor — in de officiële app werkt die knop alleen via Bluetooth. De maaisnelheid
geldt bij de **start** van een maaibeurt. De Toolkit toont geen schuifregelaar die niets zou doen.

**Waarom staat er "nauwkeurigheid" (precision) en niet "accuraatheid" (accuracy)?**
Omdat het twee verschillende dingen zijn, en het getal dat de maaier meldt het eerste is. **Precisie**
is hoe zeker de maaier denkt zijn positie te kennen — het cijfer van ±0,02 m. **Accuraatheid** is hoe
dicht die positie werkelijk bij de echte plek van de machine ligt. Je kunt uiterst precies zijn en
toch helemaal verkeerd zitten: een zelfverzekerde fix die een meter ernaast zit, is precies en onnauwkeurig. De Toolkit
ziet alleen de eigen precisieschatting van de maaier, dus dat is wat hij weergeeft.

**Kan ik de bewaking anders instellen voor verschillende delen van mijn tuin?**
Ja — allebei, per zone en per doorgang. De nauwkeurigheidsgrens kan ruimer zijn in het open veld en
strenger langs een weg; de verbindingsbewaking kun je zwakke verbindingen laten negeren, of helemaal niet laten pauzeren, in een
bevestigd LoRa-dood punt waar de maaier prima op zijn camera navigeert. Waar zones overlappen, wint de
strengste instelling. Zie **[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)**.

**Mijn laadstation staat in een garage en de maaier vertrekt niet. Wat stel ik in?**
Zet **Overslaan bij het laadstation** hoger — beschikbaar voor de precisiebeveiliging en de verbindingsbeveiliging, tot
15 m. Binnen die straal blijven de beveiligingen stil, en dat klopt: Lymows eigen aankoppelen en
vertrekken gebruiken de camera, niet de satellietfix.

**Ik heb een instellingenvenster alleen even opengedaan om te kijken en nu zijn mijn instellingen veranderd.**
Gebruik **Annuleren** in plaats van Klaar — elk instellingenvenster heeft die knop, en die zet alles precies
terug zoals je het aantrof, inclusief kaartkleuren en overlayschakelaars. (Deze vensters passen wijzigingen live toe, zodat
de kaartvoorvertoning meebeweegt terwijl je sleept — daarom bestaat Annuleren.)

**Waarom blijft een zone rood in Versheid, ook al heb ik hem gemaaid?**
Versheid rekent alleen zones mee waarvan een **voltooide** maaibeurt daadwerkelijk heeft gemeld dat ze gemaaid zijn. Er wordt nooit
gegokt. Een onderbroken maaibeurt telt niet.

**Waarom zit de satellietfoto verschoven ten opzichte van mijn zones?**
Satellietbeelden zitten er meestal een meter of wat naast. Gebruik **🔓 Beeld vastzetten / uitlijnen** om de
*foto* op zijn plaats te slepen — **je zones bewegen nooit**. De uitlijning is één instelling per locatie, gedeeld
door alle maaiers daar, elke browser en de minikaarten van de camera.

**Kan ik zones van twee verschillende kaarten in één beurt maaien?**
Ja — **Meerdere kaarten gebruiken**. Beide kaarten moeten hetzelfde laadstation en hetzelfde RTK-basisstation delen. De officiële app
kan dit helemaal niet.

**Kan ik een zone hernoemen zonder Bluetooth?**
Ja, via de cloud, en de Toolkit leest de kaart terug om te bevestigen dat het is toegepast. De nieuwe naam
verschijnt ook in de officiële app.

**Ondersteunt het maaien van alleen de rand of alleen de binnenkant?**
Maaivolgorde biedt **Binnenkant eerst**, **Rand eerst** en **Alleen binnenkant**. Zie
**[Maai-instellingen](Cutting-Settings-Explained-nl)**.

**Kan ik mijn gegevens exporteren?**
Ja — RTK-logs exporteer je naar CSV/TXT, het Gebeurtenislogboek heeft een **📋 Kopiëren**, en kaartback-ups kun je
als `.zip` downloaden vanuit een desktopbrowser.

---

### Waarom schakelt mijn Wi-Fi-camera altijd over naar 4G?

Bijna altijd de **multicast-instellingen van je router**. Het Wi-Fi-beeld gaat rechtstreeks van je
telefoon/pc naar de maaier, en die twee vinden elkaar via multicast — blokkeert de router dat, dan
ontmoeten ze elkaar nooit en valt de camera terug op 4G (dat in plaats daarvan via de cloud loopt).

Zet **allebei** deze opties AAN: **multicast routing** (meestal LAN → IPTV) en **IGMP Snooping**
(meestal Wireless → Professional). IGMP Snooping uitzetten breekt de Wi-Fi-camera.

Je herkent deze oorzaak eraan dat de **Wi-Fi-camera van de officiële Lymow-app ook niet werkt** — die
heeft hetzelfde nodig. Details en een voorbeeld dat bewezen werkt: **[Problemen oplossen](Troubleshooting-nl)**.

Sinds v2.1.8 probeert de Toolkit eerst zijn eigen relay ("WiFi via Toolkit": de Toolkit haalt het camerabeeld
op via je thuisnetwerk en geeft het aan je door), dus ook met een router die multicast blokkeert krijg je
meestal toch een WiFi-beeld — 4G is pas het laatste redmiddel.

## Privacy en beveiliging

**Waar gaan mijn inloggegevens naartoe?**
Naar de Lymow-cloud, net als bij de officiële app. Ze worden op **jouw** machine opgeslagen. Niemand
anders ontvangt ze.

**Worden mijn gegevens ergens naartoe gestuurd?**
Geen analytics van derden, geen telemetrie naar het project. Je kaart, geschiedenis en instellingen blijven in
de gegevensmap van de Toolkit op je computer.

**Is de link voor toegang op afstand veilig?**
Hij maakt je dashboard bereikbaar vanaf het internet, beschermd door je dashboardwachtwoord. Gebruik een sterk,
uniek wachtwoord, of houd het bij toegang via LAN/VPN. Hij staat uit tenzij je hem inschakelt. Zie
**[Toegang op afstand](Remote-Access-and-Phone-nl)**.

**Waarom markeert Windows Defender de .exe?**
Een vals alarm door een niet-ondertekend installatieprogramma. Gebruik de **`.msi`**. Details in
**[Installeren op Windows](Install-Windows-nl)**.

---

## Updates en ondersteuning

**Hoe werk ik bij?**
Download de [nieuwste versie](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest) opnieuw
en installeer hem over de bestaande versie heen. Je gegevens blijven behouden. Zie **[Bijwerken](Updating-nl)**.

**Hoe weet ik wat er veranderd is?**
**[Releasegeschiedenis](Release-History)** — in gewone taal geschreven.

**Waar kan ik hulp krijgen?**
De [Facebook-groep](https://www.facebook.com/share/g/1Jc7YfPStf/) voor vragen,
[issues](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) voor bugs, en
een [privé-advisory](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)
voor beveiligingsproblemen. Zie **[Bugs melden](Reporting-Bugs-and-Security-nl)**.

**Kan ik bijdragen of een functie aanvragen?**
Ja — open een
[functieverzoek](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
Praktijkervaringen met **storingsherstel** zijn extra waardevol: welke foutcode, en wat er
gebeurde.
