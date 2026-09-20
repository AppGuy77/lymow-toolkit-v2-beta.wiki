🌐 [🇬🇧 English](Remote-Tab) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · [🇱🇹 Lietuvių](Remote-Tab-lt) · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Tabblad Afstandsbediening

Kijk mee door de camera van de maaier en bestuur hem zelf.

> ⚠️ **Messen.** Handmatig de messen laten draaien zet echte messen in beweging. Houd mensen, huisdieren en handen uit de buurt, en
> doe het nooit als de maaier ondersteboven ligt of is opgetild. Zie
> **[Veiligheid en disclaimer](Safety-and-Disclaimer-nl)**.

## Livecamera en rijden 🧰

Bekijk de livecamera en rij met een joystick op het scherm. De **pijlen worden pas vrijgegeven zodra de
camera echt live is**, zodat je altijd kunt zien waar je hem naartoe stuurt. Draai je telefoon —
of klik op een computer op de knop **⛶** op het beeld — voor een volledig scherm met een
mini-kaart van de positie. Op telefoons is dit het **echte volledige scherm** van je telefoon (de balken van de
browser verdwijnen; een iPhone vraagt mogelijk om één tik). Als de telefoon het volledige scherm verlaat — toetsenbord,
melding, een onbedoelde veeg — brengt een gecentreerde knop **⛶** op het beeld je meteen terug. Druk je op
**✕ Afsluiten**, dan blijft het uit tot je weer draait of zelf op **⛶** tikt.

De **rijsnelheid** pas je direct aan in het tabblad Afstandsbediening.

> **Opmerking over „maaisnelheid”:** de *maai*snelheid van de maaier wordt aan het begin van een maaibeurt ingesteld, niet
> live. Er bestaat geen cloudopdracht om halverwege een maaibeurt te veranderen hoe snel hij rijdt — die is
> in de officiële app alleen via Bluetooth beschikbaar — dus de Toolkit doet niet alsof hij dat kan. De rijsnelheid in het tabblad
> Afstandsbediening geldt voor handmatig rijden, en de maaisnelheid vind je in
> **[Maai-instellingen](Cutting-Settings-Explained-nl)**.

## WiFi versus 4G — en je datarekening

De camera streamt of de maaier nu op je **WiFi** thuis zit of buiten op **4G/mobiel** is.

- Hij **gebruikt eerst WiFi** (geen mobiele data) en valt zelf terug op 4G, en schakelt weer
  terug naar WiFi zodra de maaier daar weer bereikbaar is.
- De status **zegt altijd welke van de twee je gebruikt**, zodat je weet wanneer je mobiele
  data verbruikt.
- **Buitenshuis, of als de directe verbinding niet tot stand komt, komt het beeld "via Toolkit"** (v2.1.8): de
  Toolkit haalt het camerabeeld van de maaier op via je thuisnetwerk en geeft het aan je door over zijn eigen
  aangemelde verbinding — via de link voor buitenshuis, Home Assistant en Nabu Casa. Beveiligde pagina's decoderen
  het in software, iPhones spelen het af als Apple HLS, en een Windows-pc op een gewone `http://`-pagina
  (Home Assistant op het LAN, `http://<address>:8787`) speelt het af via WebRTC over poort **8788** (UDP + TCP)
  van de Toolkit-computer, die het Windows-installatieprogramma openzet. Kan de relay geen beeld tonen, dan zegt de status precies waarom.
- Met de instelling **Cameraverbinding** (**Auto / WiFi / 4G**) kun je het afdwingen. Laat hem op **Auto** staan,
  of kies **4G** als je maaier altijd alleen op mobiel draait. Je vindt hem op beide cameraweergaven, op
  volledig scherm en bij elke camera in het raster — één instelling per maaier, opgeslagen op de server, dus
  dezelfde op elk apparaat waarmee je je aanmeldt, en altijd weer je laatste keuze. Een maaier die je nooit
  hebt ingesteld gebruikt Auto.
- **De signaalniveaus zijn van u** (v2.1.5). Standaard verbindt het beeld opnieuw zodra de wifi van de maaier -70 dBm of beter meldt, en verlaat Auto wifi wanneer het beeld ongeveer de helft van zijn beelden verliest. Werkt uw maaier in een deel van de tuin met een zwakker signaal, open dan **Instellingen → Camera** en verschuif de regelaars: het wifi-herverbindingsniveau (-95 tot -65 dBm), een optioneel minimum 4G-signaal vóór elke 4G-poging, de regel waarmee Auto wifi verlaat (verloren beelden per seconde of een wifi-signaalniveau) en het niveau waarop Auto terugkeert. Per maaier ingesteld en op de Toolkit opgeslagen, zodat elk apparaat waarop u zich aanmeldt dezelfde niveaus gebruikt en een update ze bewaart. Een live regel toont het huidige signaal van de maaier terwijl u kiest.

> ### 📍 Waar je de Toolkit installeert maakt uit — alleen voor de camera
> Al het andere loopt via de cloud, dus de Toolkit kan op **elke altijd-aan computer
> met internet** draaien. De enige uitzondering is het **gratis WiFi-camerapad**, dat alleen werkt als
> de Toolkit op **hetzelfde netwerk als de maaier** zit. Installeer hem ergens anders en de camera
> gebruikt **altijd 4G — dat is mobiele data op de simkaart van je maaier**. Voor de meeste mensen is
> thuis draaien, naast de maaier, het beste: gratis WiFi-camera thuis, en 4G alleen als de maaier
> buiten WiFi-bereik komt.

### Als de camera niet start

- **Valt de WiFi-camera altijd terug op 4G? Controleer eerst de multicast-instellingen van je router.** Het
  WiFi-beeld is een directe verbinding tussen je telefoon/pc en de maaier, en ze vinden elkaar
  via multicast. Zet **multicast routing** (LAN → IPTV) *en* **IGMP Snooping**
  (Wireless → Professional) AAN. Staat een van beide uit, dan kan de WiFi-camera nooit verbinden — in de
  Toolkit *én* in de officiële Lymow-app — terwijl 4G blijft werken. Zie
  **[Problemen oplossen](Troubleshooting-nl)** voor een voorbeeld waarvan bekend is dat het werkt.
- De maaier moet **wakker** zijn. Een camera die „camera starten…” meldt en nooit beeld geeft, is meestal
  een maaier die slaapt of op het laadstation staat met de camera zonder stroom — maak hem wakker en probeer het
  met de maaier van het laadstation af.
- Het opstarten via 4G wordt bewaakt: komt er geen video, dan probeert hij het **één keer** automatisch opnieuw en zegt
  daarna gewoon dat het niet gelukt is, in plaats van eindeloos te blijven draaien.
- Een beeld dat midden in de stream wegvalt, meldt **„cameraverbinding verbroken”** in plaats van eruit te zien alsof hij
  nog aan het starten is.

Meer in **[Problemen oplossen](Troubleshooting-nl)**.

## Je ziet nog steeds wat de maaier doet 🧰

De maaier meldt maar **één** status tegelijk, dus zodra je de afstandsbediening overneemt meldt hij
„Afstandsbediening” en niets anders — dat verborg vroeger of hij aan het opladen was, of dat er een maaibeurt
in de wacht stond tot jij verderging.

De Toolkit toont nu de **echte** toestand terwijl je rijdt:

- **Aan het opladen** of **Opgeladen** als hij op het laadstation staat en stroom krijgt.
- **Terug naar laadstation** als hij op weg naar huis is om op te laden.
- **Maaibeurt in de wacht** als er daaronder een onafgemaakte maaibeurt zit — met **Hervatten** nog steeds beschikbaar.
- **Wachten** als er echt verder niets aan de hand is.

De ruwe statuscode staat er nog steeds onder, dus er wordt niets voor je verborgen.

Overal waar de accu wordt getoond staat er ook een **⚡ laadbliksem** naast. De maaier meldt het
opladen los van zijn status, dus de bliksem klopt ook in de afstandsbediening, op weg naar het
laadstation en halverwege een maaibeurt — hij kan niet worden verhuld door de modus waarin je zit.

---

## Messen handmatig laten draaien 🧰

Laat de messen op verzoek draaien op een gekozen snelheid — **Eco, Standaard, Power, Turbo** — handig
om te testen of de mesmotor in orde is.

> ### 🛟 Ingebouwde veiligheidsregel
> **In het tabblad Afstandsbediening draaien de messen alleen zolang er een live camerabeeld binnenkomt.** Als de
> video stopt — verbinding weggevallen, pagina gesloten, camerastoring — stoppen de messen. Dit wordt
> afgedwongen door de Toolkit zelf, niet door de browser, dus je laptop dichtklappen of je WiFi verliezen
> kan nooit draaiende messen achterlaten op een machine waar niemand naar kijkt.
>
> Dit geldt alleen voor het **handmatig** laten draaien van de messen. Normaal zelfstandig maaien blijft onaangetast.

**Messnelheid is een niveau, geen toerental.** De maaier kent vier niveaus — Eco, Standaard,
Power, Turbo — dus de Toolkit toont namen in plaats van verzonnen rpm-waarden. (Het *gemeten*
toerental waarmee het mes werkelijk draait zie je in de diagnose onder
**[Geavanceerde gegevens](Advanced-Data-Tab-nl)**.)

**Wat je ziet is wat de messen doen.** De weergave van de messnelheid toont de werkelijke toestand van de
maaier, niet wat er toevallig in het keuzemenu is geselecteerd — Turbo kiezen zonder op Toepassen te drukken
beweert niet dat de messen op Turbo staan. Waar de snelheid echt niet bekend kan zijn terwijl de messen
handmatig draaien, **stopt de Toolkit ze** in plaats van je een onbekende waarde te tonen.

### Bediening op de camera in volledig scherm (alleen tabblad Afstandsbediening)

Handmatig rijden betekent niet meer dat je het beeld moet verlaten. In de volledig-schermweergave van dit tabblad krijg je:

- **Messnelheidsknoppen** aan de rechterkant, naast de joystick — Eco, Std, Pwr, Turbo en **Uit**.
  Draaien de messen al, dan verandert een tik op een snelheid die meteen. Staan ze uit, dan
  **start** een tik ze, dus wordt eerst om bevestiging gevraagd en blijft de livecamera vereist.
- **Rijsnelheid** en **maaihoogte** onderaan. De rijsnelheid geldt meteen (er wordt niets naar de maaier
  gestuurd tot je echt stuurt); de maaihoogte wordt verstuurd zodra je de schuifregelaar loslaat.
- **Taakknoppen** — **Hervatten / Pauzeren**, **Laadstation** en **Taak annuleren** — zodat je de maaier kunt stoppen, naar het laadstation kunt sturen of kunt hervatten zonder de video te verlaten. Als de maaier op een storing is gestopt, vertelt een banner je waarom en wordt de knop Laadstation **⚠ Storing wissen**. Dezelfde knoppen staan ook op de pop-upcamera van het tabblad Overzicht, die niet meer alleen om te kijken is.

**De afstandsbediening wist een storing voor je.** Een maaier die op een fout is gestopt, beweegt niet als je de joystick bedient totdat de fout is gewist. Vanaf **v1.53.0** wist het openen van de camera om de maaier handmatig te besturen automatisch een storing die hem had stilgezet, zodat hij beweegt zodra je stuurt — je krijgt een melding dat het is gebeurd.

Vanaf **v1.50.2** **volgt** de schuifregelaar voor de maaihoogte **de toestand van de maaier** — hij toont de maai-, doorgang- of
laadstationhoogte die de maaier op dat moment echt gebruikt, en wordt op de maaier ingesteld zodra de camera van de afstandsbediening
start. Een optionele schakelaar **Mijn afstandsbedieningsinstellingen onthouden** gebruikt in plaats daarvan de hoogte die je hier
het laatst hebt toegepast. Het maaidek wordt nooit verplaatst terwijl een maaibeurt actief bezig is.

**Uit** stopt de messen en verlaat de afstandsbediening — de camera blijft streamen en de
joystick blijft actief, dus zodra je hem beweegt zit je er meteen weer in.

### De bediening uit beeld halen *(v1.49)*

Na een paar seconden zonder aanraking **vervagen** de kaartschakelaars en de balk Rijden/Maaidek, zodat je
niets anders ziet dan de camera. **De joystick gebruiken haalt ze meteen weg** — dat is het moment waarop je het beste
moet zien waar je heen gaat. Een tik op het beeld brengt ze meteen terug, en **Bediening zichtbaar houden**
(bij de kaartschakelaars) zet het vervagen voorgoed uit.

De **messenknoppen, Afsluiten en de live statusregel vervagen nooit.** Een stopknop op een machine met
draaiende messen blijft waar je erbij kunt.

Waar de video het scherm niet vult, staan de kaartschakelaars in de zwarte balk ernaast in plaats van
over het gras, en zit de balk Rijden/Maaidek helemaal onderaan, waar het maaidek van de maaier
het zicht toch al blokkeert.

**Max. rijsnelheid** staat bij de andere maaierinstellingen en is de snelheid waarmee de maaier rijdt als
je de joystick induwt. Het is niet de maaisnelheid — die stel je per zone in onder
**[Maai-instellingen](Cutting-Settings-Explained-nl)**.

## Verbindingen ✅

Zitten ook in de officiële app, dus dit zijn echte maaierinstellingen:

- **4G / mobiele back-upverbinding** — zet de mobiele verbinding van de maaier aan of uit.
- **Lamp** — de ronde 💡-knop op de camera zet de verlichting aan of uit. Hij toont wat de
  **maaier zelf** meldt: je tik wordt aangehouden totdat de eigen latere melding van de maaier ermee overeenkomt, en als de
  maaier het commando laat vallen, verstuurt de Toolkit het opnieuw, tot drie keer toe, voordat hij de status van de
  maaier toont en dat in het gebeurtenislogboek vermeldt. Snelle tikken eindigen waar je laatste tik hem liet, en de knop
  pulseert terwijl een commando onderweg is. Een gestreepte knop betekent dat de maaier zijn lamp nog niet heeft
  gemeld en ernaar wordt gevraagd. **Terwijl de maaier op het laadstation oplaadt, houdt hij zijn eigen lamp uit**, dus een
  tik antwoordt dan “Lampen blijven uit tijdens het opladen” in plaats van het commando te versturen; bij Wachten, tijdens
  het maaien en in de afstandsbediening werkt de lamp. De maaier zet zijn lamp zelf aan bij elke rit terug naar het
  laadstation; de Toolkit zet die nooit uit — de maaier heeft hem nodig om het laadstation te zien. *(v2.6-beta)*

Dezelfde knop zit naast de status van de maaier op het **[Overzicht](Overview-Tab-nl)**. Voor verlichting
op een timer, zie **'s Nachts rijden met verlichting** in **[Instellingen](Settings-Tab-nl)** — dat schema wordt
op de maaier zelf opgeslagen.
