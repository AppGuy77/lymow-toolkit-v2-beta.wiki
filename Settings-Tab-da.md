🌐 [🇬🇧 English](Settings-Tab) · [🇳🇱 Nederlands](Settings-Tab-nl) · [🇩🇪 Deutsch](Settings-Tab-de) · [🇫🇷 Français](Settings-Tab-fr) · [🇪🇸 Español](Settings-Tab-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Settings-Tab-fi) · [🇸🇪 Svenska](Settings-Tab-sv) · [🇨🇿 Čeština](Settings-Tab-cs) · [🇸🇰 Slovenčina](Settings-Tab-sk) · [🇭🇺 Magyar](Settings-Tab-hu) · [🇪🇪 Eesti](Settings-Tab-et) · [🇱🇻 Latviešu](Settings-Tab-lv) · [🇱🇹 Lietuvių](Settings-Tab-lt) · [🇮🇹 Italiano](Settings-Tab-it) · [🇵🇹 Português](Settings-Tab-pt)

# ⚙️ Fanen Indstillinger

Alt det, du konfigurerer. Hver kontrol her har et **?**-hover ved siden af sig, som med almindelige
ord forklarer præcis, hvad den gør — kan en værdi ændres, har den hjælp.

> **Indstillinger træder i kraft, mens du laver dem**, så kortvisningen opdateres, mens du trækker. Det betyder, at du
> ikke skal lede efter en Gem-knap — men det betyder også, at det ville ændre ting bare at åbne et vindue
> for at kigge. Hvert indstillingsvindue har derfor en **Annuller**-knap, som sætter alt tilbage præcis,
> som du fandt det, inklusive kortfarver og overlejringsknapper. **Færdig** beholder det, du ændrede.

Fra **v1.44.0** er Indstillinger delt op i **sektioner ned langs venstre side** i stedet for én lang rulleliste —
klik på en sektion for at hoppe direkte til den. På en telefon bliver sektionerne til en række chips øverst.
Toolkittet husker, hvilken du sidst var i.

## 🚜 Kopiér indstillinger til andre plæneklippere 🧰

Kopierer denne plæneklippers Toolkit-indstillinger til **én anden plæneklipper eller alle på én gang** — til dig,
der kører flere maskiner på samme kort, så du sætter én op og kopierer i stedet for at gentage arbejdet.

Sæt flueben ved det, der skal med:

| | |
|---|---|
| **Zone- og klippeindstillinger** | præcisionsgrænser per zone, forbindelsesvagtens tilstande og klippeindstillinger (højde, klippehastighed, kniv, mønster, afstand, kant) samt dine globale klippeindstillinger |
| **Sikkerhed, vagter, varmebånd og friskhed** | hele Sikkerhed-panelet samt varmekortenes båndtærskler og friskhedens dagstærskler |
| **Kørselsindstillinger for kanaler** | forhindringstilstand, klippedækkets højde i kanaler, hjulløft |
| **Justering af satellitbillede** | den billedforskydning, du trak på plads |

**Se, hvad der kopieres** viser planen, før du bekræfter. Intet sendes til nogen plæneklipper — en plæneklipper,
der ikke er tilsluttet, samler indstillingerne op, næste gang den tilslutter. Ladestationen, fjernlinket, login,
klippehistorik og dækning kopieres aldrig, og det gør registreret varme og klippet-farvelægning heller ikke: det er
det, hver maskine faktisk har målt.

Zoneindstillinger matches per zone, så plæneklipperne skal være på samme kort.

## 🩹 Advarsler og fejl 🧰

Den store, og grunden til at mange installerer Toolkittet. Den overvåger plæneklipperens status
*og* dens fejlkoder i baggrunden og griber ind automatisk — rydder fejl, sætter på pause
ved dårlig GPS, genoptager, når tingene kommer sig. Den ændrer aldrig, hvad plæneklipperen *registrerer*; den bestemmer,
hvad der sker derefter.

*(v1.46)* **Hver fejl har sin egen kontakt og sit eget antal genstartsforsøg**, grupperet efter den
del af maskinen, den kommer fra. Åbn en kategori for at se, hvad hver fejl betyder, og vælg, hvad
Toolkittet gør ved den. En fejl, der er slået **fra**, ignoreres ikke — plæneklipperen stopper stadig, og du bliver
stadig advaret; den bliver bare ikke genstartet for dig.

**Nogle fejl kræver altid dig** — løftet, vippet, usikkert fald, uden for grænsen. Toolkittet sender
slet ingenting til plæneklipperen, mens en af dem er aktiv.

Det virker kun, mens Toolkittet kører, og derfor betyder den altid kørende tjeneste noget.

Det er også her, **🛟 Hæv klippedækket for at komme fri** bor — ved en blokeret kniv, en fastsiddende plæneklipper eller
hjulspind hæver den klippedækket, genoptager og vender tilbage til din højde efter en ren kørsel, med et loft over antallet af forsøg.

**🏠 Plæneklipperen kører til ladestationen ved en fejl** er også her. Den er en indstilling **på selve plæneklipperen** —
den samme, som den officielle Lymow-app har — vist og sat her, så begge apps altid er enige. I praksis tilsidesætter den
automatisk genoptagelse: plæneklipperen kører hjem få sekunder efter en fejl, længe før den automatiske genoptagelses
ventetid er gået. Slå den fra, hvis du hellere vil have, at Toolkittet får en stoppet plæneklipper i gang igen, hvor den står.

👉 Alle detaljer, hver eneste valgmulighed, og hvad den bevidst ikke gør:
**[Sikkerhedsvagter og automatisk genopretning](Safety-Guards-and-Auto-Recovery-da)**

## 💾 Kort — sikkerhedskopiér og gendan ✅

Sikkerhedskopiér dit aktuelle kort, **navngiv** dine sikkerhedskopier, **gendan** et gemt kort, og **kopiér et kort
mellem to plæneklippere**, der deler samme RTK-basestation. Sikkerhedskopier er gendannelsespunkter i skyen, så du kan
gendanne dem på den samme plæneklipper eller på en anden, du ejer.

👉 **[Kort, zoner og sikkerhedskopier](Maps-Zones-and-Backups-da)**

## 📷 Kamera — signalniveauer 🧰

Når livekameraet taber billedet, forbinder det igen af sig selv, og Auto skifter selv mellem WiFi og 4G. Niveauerne, der styrer begge dele, sætter du her, **pr. robot**, og de gemmes på selve Toolkit, så alle browsere og enheder, du logger ind fra, bruger de samme niveauer, og en opdatering beholder dem. Standardværdierne er præcis det, Toolkit gjorde, før disse indstillinger fandtes.

- **Kun WiFi — forbind igen, når WiFi-signalet er mindst** (standard -70 dBm). Sænk det mod -95 dBm, hvis din robot arbejder med svagt signal i en del af haven, og kameraet aldrig kom tilbage af sig selv der.
- **Vent på et minimum af 4G-signal før hvert 4G-forsøg** (fra som standard: et tabt 4G-billede prøves igen hvert 5. sekund). Slå det til, så hvert forsøg venter på 4G-niveauet på den skyder, der kommer frem.
- **Auto — forlad WiFi for 4G ud fra**: **Tabte billeder** (standard, 5 i sekundet i forhold til billedets normale hastighed) eller **WiFi-signal (dBm)**. Hvert valg viser sin egen skyder. Et billede under 3 billeder i sekundet er altid en grund til at skifte.
- **Auto — tilbage til WiFi, når WiFi-signalet er mindst** (standard -70 dBm). Det bliver altid mindst 5 dBm over forlad-niveauet, så Auto ikke kan hoppe frem og tilbage; Toolkit siger det, når det flytter et af dem for at holde afstanden.

En live-linje over skyderne viser robottens aktuelle WiFi- og 4G-signal og, mens et Auto-WiFi-billede kører, dets billedhastighed og tabte billeder, så du vælger et niveau med det rigtige tal foran dig. **Gendan standard** sætter én robot tilbage til opførslen før 2.1.5. dBm er signalstyrke: tættere på 0 er stærkere, -65 dBm stærkt, -95 dBm meget svagt.

## 🌍 Konto ✅

Log ind fra **enhver region** — US, Europa, Sydney, Hongkong — og der er en **Log ud**-knap
i toppen til at skifte region eller konto. Hvis din plæneklipper ikke dukker op på listen, er
regionen næsten altid grunden. Se **[Første start og login](First-Run-and-Sign-In-da)**.

## 🌙 Kør om natten med lys 🧰

Det er plæneklipperens egen **Lygtetilstand** (samme indstilling som i Lymow-appen), sat herfra.
Toolkittet skriver vinduet **til plæneklipperen**, kontrollerer, at plæneklipperen tog imod det, og plæneklipperen
kører det derefter selv — uanset om Toolkittet er åbent eller ej. *(v2.6-beta)*

Vælg en **Tilstand**:

- **Faste tider** — det Fra og Til, du sætter.
- **Solnedgang til solopgang** — beregnes hver dag ud fra plæneklipperens egen position (kortets nulpunkt eller
  seneste GPS-fix), fordi plæneklipperen ikke har nogen dagslyssensor. **Margen** lægger minutter af mørke til på
  hver side: vinduet åbner så mange minutter før solnedgang og lukker så mange minutter efter
  solopgang (20–30 dækker skumring og daggry). Panelet viser dagens beregnede solnedgang, solopgang og vindue.

Uanset hvad tændes lyset **kun, mens plæneklipperen faktisk klipper eller kører** inden for
vinduet — aldrig mens den venter, oplader eller står i ladestationen. **Kørsel tilbage til ladestationen tæller som
kørsel**: plæneklipperen tænder selv lyset hele vejen hjem, fordi det er der, den skal kunne se
ladestationens QR-kode, og lyset slukker, når den er fremme.

Plæneklipperen holder sit vindue i UTC-tid; Toolkittet omregner fra din Toolkit-**tidszone**
(næste afsnit) den dag, den skriver, og skriver igen, når sommertid ændrer det. Linjen
**Gemt på plæneklipperen** under tidsplanen viser, hvad plæneklipperen faktisk har gemt, i din tid, og
siger, når en skrivning ikke blev bekræftet. Slår du tidsplanen fra, ryddes kun et vindue, Toolkittet
skrev; et vindue, du har sat i Lymow-appen, røres ikke.

Et **manuelt** tryk på lyset tænder eller slukker det nu, på kameraet eller på **[Oversigt](Overview-Tab-da)**.

## 🕐 Tidszone 🧰

**Sæt den tidligt — den påvirker langt mere, end det ser ud til.** Én zone styrer hvert tidspunkt,
Toolkittet *viser* dig, og hvert tidspunkt, det *handler på*:

- tidsstempler i log og hændelser
- **[klippekalenderen](Calendar-and-Scheduling-da)** — inklusive hvilken dag hver klipning lander på
- de tidspunkter, dine **tidsplaner** udløses
- natlysets Fra/Til-vindue ovenfor
- tidspunktet, automatiske **[opdateringer](Updating-da)** installeres

Sæt den til den zone, din **plæneklipper** er i. Det er ikke altid zonen for den telefon eller computer,
du tilfældigvis kigger på Toolkittet fra, og det er ikke zonen for den maskine, der kører det —
en NAS eller en server er meget ofte sat til UTC.

**Juster for sommertid** — lad denne stå **til**, så følger uret årstiderne, sådan som
din region gør, så kl. 20:00 forbliver kl. 20:00 sommer og vinter. Slå den **fra**, og
Toolkittet holder én fast forskydning fra UTC hele året: New York bliver på UTC−05:00 selv i juli.
Panelet viser den forskydning, det står på lige nu, og advarer dig, når en fast forskydning er drevet en time
væk fra din regions ure.

## 🔋 Genoplad automatisk ✅

Kør til ladestationen ved lavt batteri, og genoptag derefter klipningen, når der er ladet op. Det er en rigtig plæneklipper-indstilling, så
den officielle app ser den også.

## 🌐 Sprog 🧰

**Vis Toolkittet på** et af 17 sprog: engelsk (US), engelsk (UK), nederlandsk, tysk, fransk,
spansk, dansk, finsk, svensk, tjekkisk, slovakisk, ungarsk, estisk, lettisk, litauisk, italiensk
og portugisisk. Hver fane, hjælpe-hover, besked og wiki-linkene følger det, og datoer og klokkeslæt
skrives, sådan som dit sprog skriver dem.

Valget **gemmes på serveren**, så det er standarden for hele installationen — hver
browser, telefon og hvert Home Assistant-panel, der åbner Toolkittet, viser det samme sprog. Du kan
også vælge det på login-skærmen, før du er logget ind. Ændres det, genindlæses siden.

Oversættelserne gennemgås af ejere i fællesskabet. Læses en formulering forkert, så brug **Foreslå en
bedre formulering** i Sprog-panelet — det åbner en forudfyldt rapport med den pågældende tekst.

## 📏 Enheder ✅

**Imperial eller Metrisk** for alt, der vises — præcision i yards kontra meter, areal, klippehøjde
og så videre.

## ⚙️ Klippeindstillinger ✅

Tre rigtige plæneklipper-indstillinger, som hver viser, **hvad din plæneklipper er sat til lige nu**, så du kan sammenligne
dem med den officielle app.

| Indstilling | Hvad den gør |
|---|---|
| **Klip i regnvejr** | Om plæneklipperen klipper i regnvejr. Når den er slået fra, og der registreres regn, kører plæneklipperen til ladestationen, og du får en notifikation — og en tidsplan, der udløses under regn, starter ikke en klipning. |
| **Parkeringsbremse ved opladning** | En parkeringsbremse til ladestationen: **Til** låser plæneklipperens hjul, mens den lader, så den ikke kan rulle eller blive skubbet af ladekontakterne. **Fra** lader dem være fri. *(Hed „Ladelås“ før v1.48.1.)* |
| **Rute til ladestationen** | Vejen hjem. **Direkte rute** kører lige tilbage over plænen; **Følg kanten** følger zonens kant i stedet — længere, men den holder sig til grænsen. *(Ny i v1.48.1.)* |

Alle tre gemmes **på plæneklipperen**, så de gælder også for planlagte klipninger og klipninger startet fra den
officielle app. Når du ændrer en af dem, læser Toolkittet den tilbage fra plæneklipperen og melder først, at den er
gemt, når plæneklipperen bekræfter det.

> **Rettet i v1.48.1:** enhver af disse indstillinger, hvis værdi er et „nul“ — **Klip i regnvejr → Fra**,
> **Parkeringsbremse ved opladning** og **Følg kanten** — blev tabt på vejen til plæneklipperen, som
> så beholdt det, den allerede havde. At vælge dem så ud til at virke og ændrede ingenting. Nu gælder de
> korrekt.

Rullelisterne viser ikke længere „Vælg…“ — hver starter på din plæneklippers faktiske indstilling. Indtil plæneklipperen
har rapporteret en, venter kontrollen i stedet for at vise en værdi, den ikke har bekræftet.

## 📱 Telefon og fjernadgang 🧰

Et gratis, sikkert link til at nå Toolkittet hvor som helst fra — **ingen konto at oprette, ingen router-opsætning,
ingen port forwarding** — plus en **QR-kode** til at føje det til din telefons hjemmeskærm som
en app.

Adressen er **permanent**: den forbliver den samme, efter plæneklipperen eller Toolkittet genstarter, og
det er **verificeret, at den faktisk kan tilsluttes, før QR-koden vises**, så du aldrig scanner et dødt link.

👉 **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)** — inklusive hvad det betyder for
sikkerheden, og hvordan du slår det fra.

## 🌱 Friskhedstærskler 🧰

Hvor mange dage der går, før en zone bliver orange, og hvor mange før den bliver rød. Dækket i
**[Kalender og tidsplaner](Calendar-and-Scheduling-da)**.

## 🛰 RTK-præcision og forbindelsesgrænser 🧰

Hvor præcist GPS-fixet skal være, før Toolkittet sætter plæneklipperen på pause, og hvad en tabt radioforbindelse
gør — begge kan sættes **per zone eller kanal**, ikke kun globalt, plus en „spring over nær ladestationen“-afstand
for hver. Disse kontroller bor i kortets indstillinger for **Præcisionsvarmekort (🛰)** og **Forbindelsesvarmekort (📡)**,
hvor du kan se og vælge zonerne.

👉 **[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**

## 🔑 Dashboard-adgangskode

Adgangskoden, der beskytter selve websiden — adskilt fra din Lymow-konto. Det er den, der
forhindrer alle andre på dit netværk (eller på internettet, hvis du har slået fjernlinket til) i at
køre din plæneklipper. Vælg en stærk en.

## 🔔 Opdateringer ✅

Ny i **v1.44.0**. Fortæller dig, når en ny version er ude, og kan på Windows, macOS og Linux
installere den for dig.

| Kontrol | Hvad den gør |
|---|---|
| **Søg efter opdateringer** | Kig efter lige nu i stedet for at vente på det næste planlagte tjek |
| **Hvor ofte** | Timer, dage, ugentligt, månedligt — eller aldrig |
| **Installer opdateringer automatisk** | Slået fra som standard. Installerer på det tidspunkt, du sætter nedenfor |
| **Installer kl.** | Tidspunkt på dagen for automatiske installationer — vælg et, hvor plæneklipperen normalt står i ladestationen |
| **Tilbagerulningsversion** | Gå tilbage til en tidligere version (kun v1.44.0 og nyere) |

Den **installerer aldrig, mens plæneklipperen arbejder** — hvis den klipper, er på pause, er på vej til ladestationen eller
vender hjem, venter opdateringen, til den står i ladestationen eller er inaktiv, i stedet for at springe dagen over.

**Installer kl.** følger din sektion **Tidszone** ovenfor, ikke
uret på den maskine, der hoster det — en NAS eller server er meget ofte sat til UTC. Rettet i v1.45.0.

På **Docker** og **Home Assistant** kan Toolkittet ikke udskifte sig selv, så kontrollerne til automatisk installation
er skjult dér i stedet for at blive vist uden at gøre noget: Docker opdateres med
`docker compose pull`, og add-on'et opdateres fra sin egen side i Home Assistant.

Kun rigtige udgivelser tilbydes; testbuilds annonceres aldrig. Et tjek spørger GitHubs offentlige
udgivelsesside, hvad den nyeste version er — intet om dig eller din plæneklipper sendes, og du kan
slå det helt fra.

Docker og Home Assistant viser meddelelsen, men opdateres på deres egen måde — se
**[Opdatering](Updating-da)**.

## Kan du ikke finde en indstilling?

Nogle ting bor der, hvor du bruger dem, i stedet for i Indstillinger:

| Leder du efter | Den er her |
|---|---|
| Klippehøjde, hastighed, mønster, vinkel, afstand, klipperækkefølge | **Klippeindstillinger** på kortet — **[Klippeindstillinger](Cutting-Settings-Explained-da)** |
| Knivhastighed per zone, RTK-grænser per zone | Kortets overlejringsindstillinger — **[RTK-varmekort](RTK-and-Link-Heat-Maps-da)** |
| Farve på klippet-farvelægning og rydning | Overlejringsrækken på kortet — **[Oversigt](Overview-Tab-da)** |
| Kameraets valg af Wi-Fi/4G | **[Fanen Fjernstyring](Remote-Tab-da)** |
| Kameraets signalniveauer — genforbindelsesniveau, minimum 4G, hvornår Auto går og kommer tilbage | Afsnittet **Kamera** ovenfor |
| Tidsplaner | **[Kalender](Calendar-and-Scheduling-da)** |
