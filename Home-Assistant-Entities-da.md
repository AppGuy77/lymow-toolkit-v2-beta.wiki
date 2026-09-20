🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Din plæneklipper i Home Assistant

To forskellige ting deler navnet „Home Assistant“ her, og det er værd at vide, hvilken
du vil have:

| | Hvad det er |
|---|---|
| **[Appen (add-on)](Install-Home-Assistant-da)** | Hele Toolkit-dashboardet, der kører på din Home Assistant-maskine. |
| **Denne side** | Udgiver din plæneklipper **ind i** Home Assistant som en enhed med entiteter, du kan automatisere ud fra. |

De arbejder sammen, og du kan køre hver af dem for sig. Denne side handler om den anden.

---

## Hvad du får

En enhed med omkring **70 entiteter**: batteri, status og fejl, RTK-fix, præcision, satellitter
og korrektionsalder, WiFi eller 4G med signalstyrke, klippehøjde, knivhastighed og kørehastighed, areal,
tid og fremdrift for sessionen, totaler for hele levetiden, kortoversigt, firmware- og serienumre.

**RTK fix** er Toolkittets dom, ikke det rå flag: robottens positioneringsflag, hævet af RTK-modtagerens egen friske måling, når den siger Fast eller Float — den samme værdi, præcisionsovervågningen bedømmer (v2.2.2). Det rå flag findes stadig som **Position quality**.

De to mest nyttige er **Current zone** og **Current channel**. Plæneklipperen rapporterer ingen af dem — 
Toolkit regner dem ud ud fra sin position i forhold til dit kort. Hvor zoner overlapper, er Current zone den zone, der klippes — den zone, den kørende klipning har valgt og ikke er færdig med — ikke den polygon, der tilfældigvis indeholder plæneklipperen. Når **In dock channel** slår til, er det en
ren trigger til garageporten, langt bedre end at gætte ud fra status alene.

Slår du **styring** til (fra som standard), får du desuden: Dock, Dock & cancel task, Cancel task, Clear error,
Self-check, en WiFi/4G-kontakt, en Lights-kontakt, en Cut height-kontrol og
køreknapper. **Fabriksnulstilling er aldrig tilgængelig.**

> Fra v1.50.2 er der ingen separat kameraentitet eller Camera-kontakt — livekameraet findes i
> dashboardets fjernstyringskort (Toolkits egen Fjernstyring-fane, indlejret nedenfor). Havde du den gamle
> kameraentitet, fjerner opdateringen den for dig.

---

## Du skal bruge en MQTT-broker

Home Assistant taler med enheder som denne over MQTT, så du skal bruge en broker. Det sædvanlige valg er
**Mosquitto broker**-appen, som installeres fra Home Assistant-butikken på samme måde som enhver anden app.
Notér det brugernavn og den adgangskode, du giver den.

---

## Sådan sætter du det op

**Indstillinger → Home Assistant** i Toolkit.

1. Slå **Udgiv til Home Assistant** til.
2. Udfyld din brokers adresse, port, brugernavn og adgangskode.
3. Sæt eventuelt flueben ved **Tillad Home Assistant at styre plæneklipperen**. Lad den være slået fra, hvis du kun vil have
   aflæsninger — er den slået fra, udgives knapperne og kontakterne slet ikke.
4. Tryk på **Gem**.

Det alene giver dig enheden og dens entiteter: Home Assistant finder dem selv, og
der er ingen YAML at skrive.

### Lad Toolkit klare resten

Øverst i samme panel er **Opsæt Home Assistant**. Indsæt et adgangstoken, tryk på knappen,
og den vil:

- **installere og starte Mosquitto broker** og oprette dens login — du behøver slet ikke trinnet „Du skal
  bruge en MQTT-broker“ ovenfor
- tilføje **MQTT-integrationen** til Home Assistant
- placere plæneklipperen i et **Lawn**-område
- bygge et **dashboard** til plæneklipperen

Den **tjekker først, hvad du allerede har** og viser det, og gør så kun det, der mangler — så et nyt tryk
på en fungerende installation tager sekunder. Hvert trin viser den **resterende tid**, og arbejdet
kører på Toolkit selv: du kan forlade siden, skifte fane eller genindlæse, og det fortsætter. På en
Raspberry Pi tager første kørsel et par minutter, næsten alt sammen på at installere brokeren.

**Sådan får du et token:** klik i Home Assistant på dit brugernavn nederst i sidebjælken, åbn
fanen **Sikkerhed**, rul ned til **Langtidsholdbare adgangstokens**, og klik på **Opret token**. Kopiér det
og indsæt det i Toolkit. Det gemmes kun på din egen maskine.

**Adressen** kan stå tom — den bruger `homeassistant.local` på port `8123`. Skriv en IP-adresse i stedet, hvis
det navn ikke kan slås op på dit netværk. Du behøver ikke regne ud, om den bruger HTTPS —
Toolkit prøver begge og beholder den, der svarer.

Tryk på knappen igen, når du vil. Den **opdaterer** det, der allerede er der, i stedet for at lave
kopier, så det er trygt at køre den igen efter en opgradering — og har du flere plæneklippere, får hver
sit eget dashboard, opkaldt efter plæneklipperen.

---

## Det dashboard, den bygger

Sensorer, kontroller og — øverst — Toolkits **Fjernstyring-fane selv**: livekameraet med
joysticket ovenpå, den telemetri, der betyder noget, mens du kører, lysene og de samme
klippehøjde- og knivkontroller, som du har i Toolkit. Ladestation og Annuller virker, mens du kører,
og **Stop** træder ud af fjernstyringen i stedet for at efterlade plæneklipperen i den.

> ### ⚠️ Knive og kameraet
> Som i Toolkit låses fjernkørsel kun op, mens livekamerabilledet kommer ind,
> og knivene stopper af sig selv, hvis det stopper. Se
> **[Sikkerhed og ansvarsfraskrivelse](Safety-and-Disclaimer-da)**.

### Hvis du tilgår Home Assistant over HTTPS

En browser viser ikke en `http`-side inde i en `https`-side — det er der ingen vej udenom, og ingen
indstilling ændrer det. Så når din Home Assistant er udgivet over `https` (et DDNS-navn, en
reverse proxy, Nabu Casa), bruger fjernstyringskortet dit **link til adgang hjemmefra**, som er
`https`. Toolkit finder selv ud af dette ved at spørge Home Assistant, hvordan den tilgås.

Er **Adgang hjemmefra** slået fra, er der ingen `https`-adresse at bruge, så kortet udelades,
og opsætningsrapporten fortæller dig hvorfor. Alt andet — sensorer, knapper, klippehøjde —
fungerer fortsat. Slå Adgang hjemmefra til igen, og kortet kommer tilbage af sig selv.

---

## Telefonnotifikationer

Med **Udgiv til Home Assistant** slået til sender Toolkit hver bevægelse, plæneklipperen gør, som push-notifikation til Home Assistant-appen på din telefon: begyndt at klippe, nået en zone, som klipningen har valgt, og begyndt at klippe den (zoner, den kører igennem på vejen, meldes ikke), zone færdig, fremgangsmilepæle, klipning færdig med totalerne, på vej tilbage til ladestationen, tilbage på ladestationen, fuldt opladet, på pause, fejl med fejlens navn, sidder fast, løftet, offline — plus det, Toolkit selv har gjort (en planlagt start, automatisk genoptagelse, en RTK- eller forbindelsesvagt-pause, ladestation ved lavt batteri, et sikkerhedsstop). Hver besked nævner plæneklipperen, så en flåde læses som "Johnny 5: tilbage på ladestationen, lader (62%)".

De går gennem Home Assistant selv til hver telefon med Home Assistant Companion-appen (i add-on'et
kræves intet adgangstoken). Under **Indstillinger → Home Assistant → Telefonnotifikationer** vælger du
telefonerne, slår de fire hændelsesgrupper til eller fra, sætter fremgangsmilepælene og niveauet for fuldt
opladet, og trykker **Send en testnotifikation** for at se præcis, hvad Home Assistant svarede.

**Hver notifikation har sin egen kontakt** (v2.2.0). **Vælg notifikationer…** åbner den fulde liste over de 66
beskeder, Toolkittet kan sende — én række pr. besked, ikke kun de fire grupper — hver med en til/fra-kontakt,
den præcise tekst, telefonen viser, og en **Test**-knap, der sender netop den besked til dine telefoner nu.
Alle til / Alle fra pr. gruppe, Standard og et søgefelt; tallet ved siden af knappen viser, hvor mange der er
slået til. Det er én liste for hele kontoen, gemt på Toolkittet, så alle browsere ser det samme. En besked
sendes kun, når push-notifikationer er slået til, dens gruppe er slået til, og dens egen kontakt er slået til;
hændelsesenheden udløses stadig ved hver hændelse. Beskederne, deres handlingsknapper og eksempelteksterne
kommer på det sprog, der er valgt i Indstillinger. Knapperne **Pause, Genoptag, Ladestation, Annuller opgave
og Ryd fejl** sidder på notifikationen og bruger samme kommandovej som dashboardets knapper, så de kræver
**Tillad Home Assistant at styre plæneklipperen**. Hver hændelse udløser også en Home Assistant-**hændelsesenhed**
pr. plæneklipper til dine egne automatiseringer og højttalerbeskeder.

Plæneklipperens egne beskeder sendes også — regn registreret, unormal opladning, geofence-lås, ny firmware, dens egen planlagte start, sat i ladestationen på grund af en fejl — hver med sin egen række på listen, i den gruppe den hører til.

Notifikationer afhænger ikke af hændelsesloggen: de sendes, selv når „Log hændelser“ er slået fra.

---

## Start forfra — Ryd data

Ved siden af Opsæt er **Ryd data**. Den fjerner alt, hvad Toolkit lagde ind i Home Assistant — MQTT-
integrationen, denne plæneklippers dashboard (og dens gamle kameraentitet, hvis du stadig har en), Lawn-området, det login, den oprettede, og
Mosquitto-add-onnet — og rydder derefter brokerindstillingerne, adressen og det token, der er gemt på din maskine. Den spørger
først og viser præcis, hvad den vil fjerne.

Din plæneklipper, dens kort og dens historik røres aldrig, og intet andet i Home Assistant
røres. Forbind plæneklipperen, før du bruger den, hvis du også vil have dashboardet fjernet — de
er opkaldt efter en bestemt plæneklipper, så den kan kun finde dem, når én er forbundet.

## Problemer?

**„Home Assistant already has an MQTT integration…“** — Home Assistant tillader kun én MQTT-
integration, og ingen af din plæneklippers entiteter kom ind gennem den, den har, så den peger på en
anden broker. Fjern den under **Indstillinger → Enheder og tjenester → MQTT**, og tryk på Opsæt igen.
Hvis du lige har slået feedet til, så vent et par sekunder og prøv igen først.

**Der dukker intet op i Home Assistant** — tjek, at **Udgiv til Home Assistant** er slået til, og at panelet
siger forbundet. Brokeradresse, brugernavn og adgangskode er de sædvanlige syndere.

**Knapperne og kontakterne mangler** — **Tillad Home Assistant at styre plæneklipperen** er slået fra.
Er den slået fra, udgives de slet ikke, så der er intet at finde i Home Assistant.

**„Home Assistant rejected the token“** — tokens kan tilbagekaldes og overlever ikke visse gendannelser.
Opret et nyt og indsæt det igen.

**„Not connected. Check the address, port, username and password.“** — som regel er brokerloginet
blevet slettet i Home Assistant. Tryk på **Opsæt Home Assistant** igen: den bemærker, at loginet ikke længere
virker, opretter et nyt og forbinder igen. En broker, du selv har sat op, røres aldrig.

Mere i **[Fejlfinding](Troubleshooting-da)**.
