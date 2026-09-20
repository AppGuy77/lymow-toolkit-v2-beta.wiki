🌐 [🇬🇧 English](Settings-Tab) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · [🇩🇰 Dansk](Settings-Tab-da) · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Tabblad Instellingen

Alles wat je instelt. Elke instelling hier heeft een **?**-hover ernaast die in gewone taal
precies uitlegt wat hij doet — als een waarde te veranderen is, heeft hij uitleg.

> **Instellingen gelden meteen zodra je ze maakt**, dus het kaartvoorbeeld verandert mee terwijl je sleept. Dat betekent dat je
> niet naar een Opslaan-knop hoeft te zoeken — maar ook dat een venster openen om alleen even te kijken dingen zou
> veranderen. Elk instellingenvenster heeft daarom een knop **Annuleren** die alles precies terugzet
> zoals je het aantrof, inclusief kaartkleuren en overlay-schakelaars. **Klaar** bewaart wat je hebt veranderd.

Vanaf **v1.44.0** zijn de Instellingen opgedeeld in **secties aan de linkerkant** in plaats van één lange
scrollpagina — klik op een sectie om er direct naartoe te springen. Op een telefoon worden de secties een rij
chips bovenaan. De Toolkit onthoudt in welke sectie je het laatst was.

## 🚜 Instellingen kopiëren naar andere maaiers 🧰

Kopieert de Toolkit-instellingen van deze maaier naar **één andere maaier of alle maaiers tegelijk** — voor wie
meerdere machines op dezelfde kaart gebruikt, zodat je er één instelt en die kopieert in plaats van alles te herhalen.

Vink aan wat er meegaat:

| | |
|---|---|
| **Zone- & maai-instellingen** | nauwkeurigheidslimieten per zone, modi van de verbindingsbewaking en maai-instellingen (hoogte, maaisnelheid, messen, patroon, baanafstand, rand), plus je globale maai-instellingen |
| **Veiligheid, bewaking, kleurbanden & versheid** | het hele Veiligheidspaneel, plus de banddrempels van de heatmaps en de dagdrempels voor versheid |
| **Instellingen voor doorgangen** | obstakelmodus, maaidekhoogte in doorgangen, wiel optillen |
| **Uitlijning satellietbeeld** | de verschuiving van het satellietbeeld die je op zijn plaats hebt gesleept |

**Bekijk wat er wordt gekopieerd** laat het plan zien voordat je bevestigt. Er wordt niets naar een maaier gestuurd — een
maaier die niet verbonden is, pikt de instellingen op zodra hij weer verbinding maakt. Het laadstation, de externe link, de login,
de maaigeschiedenis en de dekking worden nooit gekopieerd, en de vastgelegde heatmaps en de gemaaide verf ook niet: dat is
wat elke machine zelf daadwerkelijk heeft gemeten.

Zone-instellingen worden per zone gekoppeld, dus de maaiers moeten op dezelfde kaart staan.

## 🩹 Waarschuwingen & fouten 🧰

De grote, en de reden waarom veel mensen de Toolkit installeren. Hij houdt op de achtergrond de status van de maaier
*en* zijn foutcodes in de gaten en grijpt automatisch in — storingen wissen, pauzeren bij
slechte GPS, hervatten zodra het weer goed is. Hij verandert nooit wat de maaier *detecteert*; hij bepaalt
wat er daarna gebeurt.

*(v1.46)* **Elke storing heeft zijn eigen schakelaar en zijn eigen aantal herstartpogingen**, gegroepeerd naar het
onderdeel van de machine waar hij vandaan komt. Open een categorie om te zien wat elke storing betekent en kies wat de
Toolkit eraan doet. Een storing die **uit** staat wordt niet genegeerd — de maaier stopt nog steeds en je wordt
nog steeds gewaarschuwd; hij wordt alleen niet voor je herstart.

**Sommige storingen hebben altijd jou nodig** — opgetild, gekanteld, onveilige afdaling, buiten de grenzen. De Toolkit stuurt de
maaier helemaal niets zolang zo'n storing actief is.

Het werkt alleen zolang de Toolkit draait, en daarom is de altijd-aan-service zo belangrijk.

Hier vind je ook **🛟 Maaidek omhoog om los te komen** — bij een geblokkeerd mes, een vastgelopen maaier of wielslip
tilt hij het maaidek op, hervat, en gaat na een geslaagde rit terug naar jouw hoogte, met een maximum aan pogingen.

**🏠 Maaier gaat bij een fout terug naar het laadstation** staat hier ook. Dat is een instelling **op de maaier zelf** —
dezelfde die de officiële Lymow-app heeft — hier getoond en ingesteld zodat beide apps altijd hetzelfde zeggen. In de praktijk gaat
hij vóór automatisch hervatten: de maaier rijdt binnen enkele seconden na een fout naar huis, lang voordat de wachttijd van
automatisch hervatten om is. Zet hem uit als je liever hebt dat de Toolkit een gestopte maaier ter plekke weer op gang brengt.

👉 Alle details, elke optie, en wat hij bewust niet doet:
**[Veiligheidsbewakingen en automatisch herstel](Safety-Guards-and-Auto-Recovery-nl)**

## 💾 Kaarten — back-up & herstel ✅

Maak een back-up van je huidige kaart, geef je back-ups een **naam**, **herstel** een opgeslagen kaart en **kopieer een kaart
tussen twee maaiers** die hetzelfde RTK-basisstation delen. Back-ups zijn cloudherstelpunten, dus je kunt
ze herstellen op dezelfde maaier of op een andere die je bezit.

👉 **[Kaarten, zones en back-ups](Maps-Zones-and-Backups-nl)**

## 📷 Camera — signaalniveaus 🧰

Als de livecamera haar beeld verliest, verbindt ze vanzelf opnieuw, en Auto schakelt zelf tussen wifi en 4G. De niveaus die beide sturen stelt u hier in, **per maaier**, en ze worden op de Toolkit zelf opgeslagen, zodat elke browser en elk apparaat waarop u zich aanmeldt dezelfde niveaus gebruikt en een update ze bewaart. De standaardwaarden zijn precies wat de Toolkit deed voordat deze regelaars bestonden.

- **Alleen wifi — opnieuw verbinden als het wifi-signaal minstens** (standaard -70 dBm). Verlaag het richting -95 dBm als uw maaier in een deel van de tuin met een zwak signaal werkt en de camera daar nooit vanzelf terugkwam.
- **Wacht op een minimum 4G-signaal vóór elke 4G-poging** (standaard uit: een verloren 4G-beeld wordt elke 5 seconden opnieuw geprobeerd). Zet het aan om elke poging te laten wachten op het 4G-niveau van de schuifregelaar die verschijnt.
- **Auto — wifi verlaten voor 4G op**: **Verloren beelden** (standaard, 5 per seconde ten opzichte van de normale snelheid van het beeld) of **Wifi-signaal (dBm)**. Elke keuze toont zijn eigen schuifregelaar. Een beeld onder 3 beelden per seconde is altijd een reden om te schakelen.
- **Auto — terug naar wifi als het wifi-signaal minstens** (standaard -70 dBm). Het blijft altijd minstens 5 dBm boven het verlaatniveau, zodat Auto niet heen en weer kan springen; de Toolkit zegt het wanneer hij er een verplaatst om de afstand te bewaren.

Een live regel boven de regelaars toont het huidige wifi- en 4G-signaal van de maaier en, zolang een Auto-wifi-beeld loopt, zijn beeldsnelheid en verloren beelden, zodat u een niveau kiest met het echte getal voor u. **Standaardwaarden herstellen** zet één maaier terug naar het gedrag van vóór 2.1.5. dBm is signaalsterkte: dichter bij 0 is sterker, -65 dBm sterk, -95 dBm heel zwak.

## 🌍 Account ✅

Log in vanuit **elke regio** — VS, Europa, Sydney, Hongkong — en er zit een knop **Uitloggen**
in de kop om van regio of account te wisselen. Als je maaier niet in de lijst verschijnt, is de
regio bijna altijd de oorzaak. Zie **[Eerste keer starten en inloggen](First-Run-and-Sign-In-nl)**.

## 🌙 's Nachts rijden met verlichting 🧰

Dit is de eigen **Headlight Mode** (koplampmodus) van de maaier (dezelfde instelling als in de Lymow-app), vanaf hier ingesteld.
De Toolkit schrijft het venster **naar de maaier**, controleert of de maaier het heeft overgenomen, en de maaier voert het
daarna zelf uit — met de Toolkit open of niet. *(v2.6-beta)*

Kies een **Modus**:

- **Vaste tijden** — de Van en Tot die je instelt.
- **Zonsondergang tot zonsopgang** — elke dag berekend uit de eigen positie van de maaier (zijn kaartoorsprong of
  laatste GPS-fix), omdat de maaier geen daglichtsensor heeft. **Marge** voegt minuten duisternis toe aan
  weerszijden: het venster opent zoveel minuten vóór zonsondergang en sluit zoveel minuten na
  zonsopgang (20–30 dekt de schemering ’s avonds en ’s ochtends). Het paneel toont de berekende zonsondergang, zonsopgang en het venster van vandaag.

In beide gevallen gaan de lampen **alleen aan terwijl de maaier binnen het venster ook echt aan het maaien of rijden is**
— nooit terwijl hij wacht, oplaadt of op het laadstation staat. **Terugrijden naar het laadstation telt als
rijden**: de maaier zet zijn lamp zelf aan voor de hele rit naar huis, want juist dan moet hij de
QR-code van het laadstation kunnen zien, en de lamp gaat uit zodra hij is aangekomen.

De maaier houdt zijn venster bij op de UTC-klok; de Toolkit rekent het om vanuit je Toolkit-**tijdzone**
(volgende sectie) op de dag dat hij schrijft, en schrijft het opnieuw wanneer de zomertijd het verandert. De regel
**Opgeslagen op de maaier** onder het schema toont wat de maaier werkelijk bevat, in jouw tijd, en
meldt wanneer een schrijfactie niet is bevestigd. Het schema uitzetten wist alleen een venster dat de Toolkit
heeft geschreven; een venster dat je in de Lymow-app hebt ingesteld blijft ongemoeid.

Een **handmatige** tik op de lamp schakelt hem meteen, op de camera of het **[Overzicht](Overview-Tab-nl)**.

## 🕐 Tijdzone 🧰

**Stel dit vroeg in — het heeft veel meer invloed dan het lijkt.** Eén tijdzone bepaalt elke tijd die
de Toolkit je *laat zien* en elke tijd waarop hij *handelt*:

- tijdstempels in logboeken en gebeurtenissen
- de **[maaikalender](Calendar-and-Scheduling-nl)** — inclusief op welke dag elke maaibeurt terechtkomt
- de tijden waarop je **schema's** afgaan
- het Van/Tot-venster van het nachtlampje hierboven
- het tijdstip waarop automatische **[updates](Updating-nl)** worden geïnstalleerd

Stel hem in op de tijdzone waarin je **maaier** staat. Dat is niet altijd de tijdzone van de telefoon of computer
waarop je toevallig naar de Toolkit kijkt, en het is ook niet de tijdzone van de machine waarop hij draait —
een NAS of server staat heel vaak op UTC.

**Aanpassen aan zomertijd** — laat dit **aan** en de klok verschuift met de seizoenen mee zoals
in jouw regio, zodat 20:00 zomer en winter 20:00 blijft. Zet je het **uit**, dan houdt de
Toolkit het hele jaar één vaste afwijking van UTC aan: New York blijft op UTC−05:00, ook in juli. Het
paneel toont de afwijking waarop hij nu staat, en waarschuwt je wanneer een vaste afwijking een uur
is gaan afwijken van de klokken in jouw regio.

## 🔋 Automatisch bijladen ✅

Bij een lage accu naar het laadstation, en de maaibeurt hervatten zodra hij is opgeladen. Dit is een echte maaierinstelling, dus de
officiële app ziet hem ook.

## 🌐 Taal 🧰

**Toolkit weergeven in** een van 17 talen: Engels (VS), Engels (VK), Nederlands, Duits, Frans,
Spaans, Deens, Fins, Zweeds, Tsjechisch, Slowaaks, Hongaars, Ests, Lets, Litouws, Italiaans
en Portugees. Elk tabblad, elke hulp-hover, elke melding en de wikilinks volgen die keuze, en datums en tijden worden
geschreven zoals jouw taal dat doet.

De keuze wordt **op de server opgeslagen**, dus hij geldt voor de hele installatie — elke
browser, telefoon en elk Home Assistant-paneel dat de Toolkit opent, toont dezelfde taal. Je kunt hem
ook op het inlogscherm kiezen voordat je bent ingelogd. Na een wijziging wordt de pagina opnieuw geladen.

Vertalingen worden nagekeken door eigenaren uit de community. Leest een zin verkeerd, gebruik dan **Stel een betere
formulering voor** in het Taalpaneel — dat opent een vooraf ingevuld rapport met de tekst in kwestie.

## 📏 Eenheden ✅

**Imperiaal of Metrisch** voor alles wat wordt weergegeven — nauwkeurigheid in yards of meters, oppervlakte, maaihoogte,
enzovoort.

## ⚙️ Maaiopties ✅

Drie echte maaierinstellingen, elk met **waarop je maaier nu staat**, zodat je ze kunt vergelijken
met de officiële app.

| Instelling | Wat hij doet |
|---|---|
| **Maaien in de regen** | Of de maaier in de regen maait. Staat dit uit en wordt er regen gedetecteerd, dan gaat de maaier terug naar het laadstation en krijg je een melding — en een schema dat tijdens regen afgaat, start geen maaibeurt. |
| **Parkeerrem bij opladen** | Een parkeerrem voor het laadstation: **Aan** blokkeert de wielen van de maaier terwijl hij oplaadt, zodat hij niet van de laadcontacten kan rollen of worden geduwd. **Uit** laat ze vrij. *(Heette "Laadvergrendeling" vóór v1.48.1.)* |
| **Route terug naar het laadstation** | De weg naar huis. **Directe route** rijdt rechtstreeks over het gazon terug; **Rand volgen** gaat in plaats daarvan langs de rand van de zone — langer, maar hij blijft bij de grens. *(Nieuw in v1.48.1.)* |

Alle drie worden **op de maaier** opgeslagen, dus ze gelden ook voor geplande maaibeurten en voor maaibeurten die vanuit de
officiële app worden gestart. Als je er een verandert, leest de Toolkit hem terug van de maaier en meldt hij pas
dat hij is opgeslagen zodra de maaier het bevestigt.

> **Opgelost in v1.48.1:** elke van deze instellingen waarvan de waarde een "nul" is — **Maaien in de regen → Uit**, de
> **Parkeerrem bij opladen** en **Rand volgen** — ging onderweg naar de maaier verloren, die
> dan gewoon hield wat hij al had. Ze kiezen leek te werken, maar veranderde niets. Ze worden nu
> correct toegepast.

De keuzelijsten tonen niet langer "Kies…" — elk begint op de echte instelling van je maaier. Zolang de maaier
nog geen waarde heeft gemeld, wacht de instelling in plaats van een waarde te tonen die hij niet heeft bevestigd.

## 📱 Telefoon en toegang op afstand 🧰

Een gratis beveiligde link om de Toolkit overal vandaan te bereiken — **geen account aanmaken, geen
routerinstellingen, geen port forwarding** — plus een **QR-code** om hem als een app aan het beginscherm van je
telefoon toe te voegen.

Het adres is **permanent**: het blijft hetzelfde nadat de maaier of de Toolkit opnieuw is gestart, en
er wordt **gecontroleerd of het echt verbinding maakt voordat de QR-code wordt getoond**, zodat je nooit een dode link scant.

👉 **[Toegang op afstand en je telefoon](Remote-Access-and-Phone-nl)** — inclusief wat het betekent voor
de beveiliging, en hoe je het uitzet.

## 🌱 Versheidsdrempels 🧰

Na hoeveel dagen een zone oranje wordt, en na hoeveel dagen rood. Beschreven in
**[Kalender en planning](Calendar-and-Scheduling-nl)**.

## 🛰 RTK-nauwkeurigheid en verbindingslimieten 🧰

Hoe nauwkeurig de GPS-fix moet zijn voordat de Toolkit de maaier pauzeert, en wat een weggevallen radioverbinding
doet — allebei instelbaar **per zone of doorgang**, niet alleen globaal, plus voor elk een afstand "bij het laadstation
overslaan". Deze instellingen zitten in de instellingen van de **Nauwkeurigheidskaart (🛰)** en de **Verbindingskaart (📡)**
op de kaart, waar je de zones kunt zien en selecteren.

👉 **[RTK- en verbindingskaarten](RTK-and-Link-Heat-Maps-nl)**

## 🔑 Dashboardwachtwoord

Het wachtwoord dat de webpagina zelf beschermt — los van je Lymow-account. Het is wat
voorkomt dat iemand anders op je netwerk (of op internet, als je de externe link hebt ingeschakeld) je maaier
kan besturen. Kies een sterk wachtwoord.

## 🔔 Updates ✅

Nieuw in **v1.44.0**. Laat je weten wanneer er een nieuwe versie uit is en kan die op Windows, macOS en Linux
voor je installeren.

| Instelling | Wat hij doet |
|---|---|
| **Controleren op updates** | Nu meteen kijken in plaats van op de volgende geplande controle te wachten |
| **Hoe vaak** | Uren, dagen, wekelijks, maandelijks — of nooit |
| **Updates automatisch installeren** | Standaard uit. Installeert op het tijdstip dat je hieronder instelt |
| **Installeren om** | Tijdstip voor automatische installaties — kies er een waarop de maaier normaal op het laadstation staat |
| **Versie om naar terug te draaien** | Terug naar een eerdere versie (alleen v1.44.0 en nieuwer) |

Hij installeert **nooit terwijl de maaier bezig is** — als hij aan het maaien is, gepauzeerd is, aan het aankoppelen is of
terugkeert, wacht de update tot hij op het laadstation staat of inactief is, in plaats van de dag over te slaan.

**Installeren om** gebruikt je sectie **Tijdzone** hierboven, niet de
klok van de machine waarop hij draait — een NAS of server staat heel vaak op UTC. Opgelost in v1.45.0.

Op **Docker** en **Home Assistant** kan de Toolkit zichzelf niet vervangen, dus daar zijn de instellingen voor automatisch
installeren verborgen in plaats van getoond zonder dat ze iets doen: Docker werk je bij met
`docker compose pull`, en de add-on werk je bij vanaf zijn eigen pagina in Home Assistant.

Alleen echte releases worden aangeboden; testbuilds worden nooit aangekondigd. Bij het controleren wordt aan de openbare
releasepagina van GitHub gevraagd wat de nieuwste versie is — er wordt niets over jou of je maaier verstuurd, en je kunt
het helemaal uitzetten.

Docker en Home Assistant tonen de melding wel, maar worden op hun eigen manier bijgewerkt — zie
**[Bijwerken](Updating-nl)**.

## Kun je een instelling niet vinden?

Sommige dingen zitten op de plek waar je ze gebruikt in plaats van in Instellingen:

| Zoek je | Hier zit het |
|---|---|
| Maaihoogte, snelheid, patroon, hoek, baanafstand, maaivolgorde | **Maai-instellingen** op de kaart — **[Maai-instellingen uitgelegd](Cutting-Settings-Explained-nl)** |
| Messnelheid per zone, RTK-limieten per zone | Overlay-instellingen op de kaart — **[RTK-kaarten](RTK-and-Link-Heat-Maps-nl)** |
| Kleur van de gemaaide verf en wissen | De overlay-rij op de kaart — **[Overzicht](Overview-Tab-nl)** |
| Keuze camera via WiFi/4G | **[Tabblad Afstandsbediening](Remote-Tab-nl)** |
| Camera-signaalniveaus — herverbindingsniveau, minimum 4G, wanneer Auto vertrekt en terugkeert | Sectie **Camera** hierboven |
| Schema's | **[Kalender](Calendar-and-Scheduling-nl)** |
