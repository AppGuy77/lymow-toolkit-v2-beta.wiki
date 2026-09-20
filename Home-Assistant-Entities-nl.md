🌐 [🇬🇧 English](Home-Assistant-Entities) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Je maaier in Home Assistant

Twee verschillende dingen dragen hier de naam "Home Assistant", en het is handig om te weten welke
je wilt:

| | Wat het is |
|---|---|
| **[De app (add-on)](Install-Home-Assistant-nl)** | Het complete Toolkit-dashboard, draaiend op je Home Assistant-machine. |
| **Deze pagina** | Publiceert je maaier **in** Home Assistant als een apparaat met entiteiten waarop je kunt automatiseren. |

Ze werken samen, en je kunt ze ook elk apart gebruiken. Deze pagina gaat over de tweede.

---

## Wat je krijgt

Een apparaat met ongeveer **70 entiteiten**: accu, status en fouten, RTK-fix, nauwkeurigheid, satellieten
en correctieleeftijd, WiFi of 4G met signaalsterkte, maaihoogte, mes- en rijsnelheid, oppervlakte,
tijd en voortgang van de sessie, totalen over de hele levensduur, kaartoverzicht, firmware en serienummers.

**RTK fix** is het oordeel van de Toolkit, niet de ruwe vlag: de positioneringsvlag van de maaier, verhoogd door de verse eigen meting van de RTK-ontvanger wanneer die Fixed of Float meldt — dezelfde waarde waarop de precisiebewaking oordeelt (v2.2.2). De ruwe vlag is er nog steeds als **Position quality**.

De twee nuttigste zijn **Huidige zone** en **Huidige doorgang**. De maaier meldt geen van beide — de
Toolkit leidt ze af uit zijn positie op je kaart. Waar zones overlappen, is Huidige zone de zone die gemaaid wordt — de zone die de lopende maaibeurt heeft gekozen en nog niet af is — niet zomaar de polygoon waar de maaier toevallig in staat. **In doorgang naar het laadstation** dat aan gaat is een
schone trigger voor de garagedeur, veel beter dan gokken op basis van alleen de status.

**Bediening** aanzetten (standaard uit) voegt toe: Laadstation, Laadstation & annuleren, Taak annuleren, Fout wissen,
Zelftest, een WiFi/4G-schakelaar, een schakelaar voor de lampen, een maaihoogteregeling en rijknoppen.
**Fabrieksinstellingen herstellen wordt nooit beschikbaar gemaakt.**

> Vanaf v1.50.2 is er geen aparte camera-entiteit of cameraschakelaar meer — de livecamera zit in de
> afstandsbedieningskaart van het dashboard (het eigen tabblad Afstandsbediening van de Toolkit, hieronder ingebed). Als je de oude
> camera-entiteit had, verwijdert het bijwerken die voor je.

---

## Je hebt een MQTT-broker nodig

Home Assistant praat via MQTT met apparaten zoals dit, dus je hebt een broker nodig. De gebruikelijke keuze is de
app **Mosquitto broker**, geïnstalleerd vanuit de Home Assistant-store zoals elke andere app.
Noteer de gebruikersnaam en het wachtwoord die je hem geeft.

---

## Instellen

**Instellingen → Home Assistant** in de Toolkit.

1. Zet **Publiceren naar Home Assistant** aan.
2. Vul het adres, de poort, de gebruikersnaam en het wachtwoord van je broker in.
3. Vink eventueel **Home Assistant de maaier laten bedienen** aan. Laat het uit als je alleen metingen
   wilt — met deze optie uit worden de knoppen en schakelaars helemaal niet gepubliceerd.
4. Druk op **Opslaan**.

Dat alleen al levert je het apparaat en zijn entiteiten op: Home Assistant ontdekt ze zelf, en
er hoeft geen YAML geschreven te worden.

### Laat de Toolkit de rest doen

Bovenaan hetzelfde paneel staat **Home Assistant instellen**. Plak een toegangstoken, druk op de knop,
en hij zal:

- **de Mosquitto broker installeren en starten** en de login ervan aanmaken — de stap "Je hebt een
  MQTT-broker nodig" hierboven heb je dan helemaal niet nodig
- de **MQTT-integratie** aan Home Assistant toevoegen
- de maaier onderbrengen in een ruimte **Lawn**
- een **dashboard** voor de maaier bouwen

Hij **controleert eerst wat je al hebt** en somt dat op, en doet daarna alleen wat ontbreekt — dus nog een keer
drukken op een werkende installatie duurt maar seconden. Elke stap toont de **resterende tijd**, en het werk
draait op de Toolkit zelf: je kunt de pagina verlaten, van tabblad wisselen of herladen en hij gaat gewoon door. Op een
Raspberry Pi duurt de eerste keer een paar minuten, bijna allemaal voor het installeren van de broker.

**Een token krijgen:** klik in Home Assistant op je gebruikersnaam onderaan de zijbalk, open
het tabblad **Security** (Beveiliging), scrol naar **Long-lived access tokens** en klik op **Create Token**. Kopieer hem
en plak hem in de Toolkit. Hij wordt alleen op je eigen machine opgeslagen.

**Het adres** mag je leeg laten — dan wordt `homeassistant.local` op poort `8123` gebruikt. Typ in plaats daarvan een IP-adres als
die naam op je netwerk niet wordt gevonden. Je hoeft niet uit te zoeken of het HTTPS gebruikt —
de Toolkit probeert allebei en houdt degene die antwoordt.

Druk op de knop zo vaak je wilt. Hij **werkt bij** wat er al is in plaats van kopieën te maken,
dus je kunt hem veilig opnieuw draaien na een upgrade — en als je meerdere maaiers hebt, krijgt elke maaier
zijn eigen dashboard, genoemd naar de maaier.

---

## Het dashboard dat hij bouwt

Sensoren, bedieningselementen en — bovenaan — het **tabblad Afstandsbediening van de Toolkit zelf**: de livecamera met
de joystick erbovenop, de telemetrie die ertoe doet terwijl je rijdt, de lampen, en dezelfde
maaihoogte- en mesbediening die je in de Toolkit krijgt. Laadstation en Annuleren werken terwijl je rijdt,
en **Stop** stapt uit de afstandsbediening in plaats van de maaier erin te laten staan.

> ### ⚠️ Messen en de camera
> Net als in de Toolkit is rijden op afstand alleen ontgrendeld zolang het beeld van de livecamera binnenkomt,
> en de messen stoppen vanzelf als dat wegvalt. Zie
> **[Veiligheid en disclaimer](Safety-and-Disclaimer-nl)**.

### Als je Home Assistant via HTTPS bereikt

Een browser toont geen `http`-pagina binnen een `https`-pagina — daar is geen weg omheen, en geen
instelling die dat verandert. Dus als je Home Assistant via `https` wordt aangeboden (een DDNS-naam, een
reverse proxy, Nabu Casa), gebruikt de afstandsbedieningskaart je **link voor buitenshuis**, die
`https` is. De Toolkit zoekt dat zelf uit door Home Assistant te vragen hoe hij wordt bereikt.

Als **Toegang onderweg** uitstaat, is er geen `https`-adres om te gebruiken, dus wordt de kaart weggelaten
en vertelt het instellingsrapport je waarom. Al het andere — sensoren, knoppen, maaihoogte —
blijft gewoon werken. Zet Toegang onderweg weer aan en de kaart komt vanzelf terug.

---

## Telefoonmeldingen

Met **Publiceren naar Home Assistant** aan stuurt de Toolkit elke beweging van de maaier als pushmelding naar de Home Assistant-app op je telefoon: begonnen met maaien, een voor de maaibeurt gekozen zone bereikt en begonnen met maaien (zones waar hij onderweg alleen doorheen rijdt, worden niet gemeld), zone klaar, voortgangsmijlpalen, maaien klaar met de totalen, op weg terug naar het laadstation, terug op het laadstation, volledig opgeladen, gepauzeerd, fouten met de naam van de storing, vastgelopen, opgetild, offline — plus wat de Toolkit zelf heeft gedaan (een geplande start, automatisch hervatten, een RTK- of verbindingsbewakingspauze, aankoppelen bij lage batterij, een veiligheidsstop). Elk bericht noemt de maaier, dus bij een vloot lees je ‘Johnny 5: terug op het laadstation, aan het opladen (62%)’.

Ze gaan via Home Assistant zelf naar elke telefoon met de Home Assistant Companion-app (in de add-on is geen
toegangstoken nodig). Onder **Instellingen → Home Assistant → Telefoonmeldingen** kies je de telefoons, zet je de vier
gebeurtenisgroepen aan of uit, stel je de voortgangsmijlpalen en het niveau voor ‘volledig opgeladen’ in, en druk je op
**Testmelding sturen** om precies te zien wat Home Assistant antwoordde.

**Elke melding heeft een eigen schakelaar** (v2.2.0). **Meldingen kiezen…** opent de volledige lijst met de 66 berichten
die de Toolkit kan pushen — één rij per bericht, niet alleen de vier groepen — elk met een aan/uit-schakelaar, de exacte
tekst die de telefoon toont, en een **Test**-knop die dat ene bericht nu naar je telefoons stuurt. Alles aan / Alles uit
per groep, Standaard, en een zoekvak; het aantal naast de knop laat zien hoeveel er aan staan. Het is één lijst voor het
hele account, opgeslagen op de Toolkit, dus elke browser ziet hetzelfde. Een bericht wordt alleen gepusht als
Pushmeldingen aan staat, de groep aan staat en de eigen schakelaar aan staat; de gebeurtenis-entiteit gaat nog steeds af
bij elke gebeurtenis. De berichten, hun actieknoppen en de voorbeeldteksten komen binnen in de taal die in Instellingen
is ingesteld. De knoppen **Pauzeren, Hervatten, Laadstation, Taak annuleren en Fout wissen** staan op de melding en
gebruiken hetzelfde opdrachtpad als de knoppen van het dashboard, dus ze hebben **Home Assistant de maaier laten
bedienen** nodig. Elke gebeurtenis vuurt ook per maaier een Home Assistant-**gebeurtenis-entiteit** af, voor je eigen
automatiseringen en aankondigingen op speakers.

Ook de eigen berichten van de maaier worden gepusht — regen gedetecteerd, laadprobleem, geofence-vergrendeling, nieuwe firmware, zijn eigen geplande start, aangekoppeld vanwege een fout — elk met een eigen rij in de lijst, in de groep waar het bij hoort.

Meldingen hangen niet af van het gebeurtenislog: ze worden ook verstuurd als ‘Gebeurtenissen loggen’ uit staat.

---

## Opnieuw beginnen — Gegevens wissen

Naast Instellen staat **Gegevens wissen**. Dat verwijdert alles wat de Toolkit in Home Assistant heeft gezet — de MQTT-
integratie, het dashboard van deze maaier (en zijn oude camera-entiteit, als je die nog hebt), de ruimte Lawn, de login die hij heeft aangemaakt en de
Mosquitto-add-on — en wist daarna de brokerinstellingen, het adres en het token die op je machine zijn opgeslagen. Hij vraagt
het eerst en somt precies op wat hij gaat verwijderen.

Je maaier, zijn kaarten en zijn geschiedenis worden nooit aangeraakt, en ook niets anders in Home Assistant wordt
aangeraakt. Verbind de maaier voordat je dit gebruikt als je ook het dashboard verwijderd wilt hebben — dat is
genoemd naar een specifieke maaier, dus hij kan het alleen vinden als er een verbonden is.

## Problemen?

**"Home Assistant already has an MQTT integration…"** — Home Assistant staat maar één MQTT-integratie
toe, en geen van de entiteiten van je maaier kwam binnen via de integratie die hij heeft, dus die wijst naar een
andere broker. Verwijder die onder **Settings → Devices & Services → MQTT** en druk opnieuw op Instellen.
Als je de feed net pas hebt aangezet, wacht dan eerst een paar seconden en probeer het opnieuw.

**Er verschijnt niets in Home Assistant** — controleer of **Publiceren naar Home Assistant** aanstaat en het paneel
zegt dat het verbonden is. Het brokeradres, de gebruikersnaam en het wachtwoord zijn de gebruikelijke boosdoeners.

**De knoppen en schakelaars ontbreken** — **Home Assistant de maaier laten bedienen** staat uit.
Met die optie uit worden ze helemaal niet gepubliceerd, dus is er in Home Assistant niets te vinden.

**"Home Assistant rejected the token"** — tokens kunnen worden ingetrokken en overleven sommige herstelacties niet.
Maak een nieuwe aan en plak die opnieuw.

**"Not connected. Check the address, port, username and password."** — meestal is de brokerlogin
in Home Assistant verwijderd. Druk opnieuw op **Home Assistant instellen**: hij merkt dat de login niet meer
werkt, maakt een nieuwe aan en verbindt opnieuw. Een broker van jezelf wordt nooit aangeraakt.

Meer in **[Problemen oplossen](Troubleshooting-nl)**.
