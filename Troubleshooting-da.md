🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · [🇱🇻 Latviešu](Troubleshooting-lv) · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Fejlfinding

Start her. De fleste problemer falder i en af disse kategorier.

---

## Kortet ser forkert ud, eller min plæneklipper mangler på det

**Før v1.49.1** kunne Toolkittet, hvis din plæneklippers eget kort endnu ikke var ankommet, tegne en **sikkerhedskopi, du havde gemt tidligere** — nogle gange måneder gammel — uden noget, der markerede det. Det gør det ikke længere: sikkerhedskopier bruges kun til gendannelse. Kan kortet ikke vises, fortæller Toolkittet dig nu hvorfor (i dvale, tilslutter igen, en anden app holder din kontos skyforbindelse, eller et udløbet login), og når det viser kopien fra din Lymow-konto, siger det, hvor gammel den kopi er.

**Et manglende plæneklipper-ikon** på et ellers korrekt kort var en separat fejl, også rettet i v1.49.1: en plæneklipper parkeret i sit korts nulpunkt rapporterede sin position på en måde, kortet kasserede. Er ikonet stadig væk efter opdatering, siger kortet nu, at der ikke er rapporteret nogen position — nogle plæneklippere rapporterer kun en, mens de klipper.

## „Refresh Token has expired“ / Toolkittet ser tilsluttet ud, men intet virker

Dit Lymow-login er udløbet. Lymows sky giver hvert login en levetid på cirka en måned, og intet her kan forlænge den.

**Fra v1.49** siger Toolkittet det og viser selv login-skærmen med din e-mail og region udfyldt — log ind, så er du færdig. Sæt flueben ved **Forbliv logget ind**, mens du er der, så spørger det ikke igen ([sådan beskyttes det](First-Run-and-Sign-In-da)).

**På v1.48.2 og tidligere** havde det ingen måde at fortælle dig det på: listen over plæneklippere fejlede, knapperne gjorde ingenting, og løsningen var **Log ud** (øverst til højre) og log ind igen — den ene handling, der ryddede det gemte login.

Intet på plæneklipperen påvirkes, og dit gemte link til adgang hjemmefra virker stadig, så du kan logge ind, hvor du end er.

## 🌐 Jeg kan slet ikke åbne dashboardet

**1. Kører det overhovedet?**

| Platform | Tjek |
|---|---|
| Windows | `Get-Service LymowToolkit` i PowerShell — eller brug ikonet **Lymow Tray** |
| Linux | `sudo systemctl status lymow` |
| macOS | er Terminal-vinduet med `./lymow` stadig åbent? |
| Docker | `docker compose ps` og `docker compose logs --tail 50` |
| Home Assistant | add-on'ets side skal sige **Startet** |

**2. Kan værtsmaskinen selv nå det?**

```bash
curl -v http://localhost:8787
```

- **Virker lokalt, fejler fra andre enheder** → firewall eller forkert IP → afsnittet nedenfor.
- **Fejler også lokalt** → tjek logfilerne:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / add-on'ets fane **Log**
  - Kig efter `Uvicorn running on http://0.0.0.0:8787` — mangler den linje, startede det aldrig, og fejlen ovenover siger hvorfor.

**3. Bruger du Docker, og virker det på `localhost`, men afvises fra din telefon?**
Du bruger næsten helt sikkert den forkerte compose-fil. Linux/NAS/Pi bruger `docker-compose.yml`; macOS/Windows Docker Desktop bruger `docker-compose.desktop.yml`. Se **[Installer med Docker](Install-Docker-da)**.

---

## 📱 Virker på computeren, ikke fra min telefon

1. **Rigtig adresse?** Brug computerens **LAN-IP**, ikke `localhost`: `ipconfig` (Windows) · `hostname -I` (Linux) · Systemindstillinger → Wi-Fi → Detaljer (macOS).
2. **Samme Wi-Fi?** Telefoner elsker at skifte i det stille til mobilnettet eller til et gæstenetværk, der er isoleret fra resten af LAN'et.
3. **Firewall** — den sædvanlige synder:
   - **Linux:** `sudo ufw status verbose`; hvis 8787 ikke er tilladt:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** acceptér Docker/Windows-prompten, eller i en PowerShell kørt som administrator:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (`.msi`-installationsprogrammet tilføjer disse regler for dig — har du fjernet dem, sætter dette dem tilbage.
     8788 bærer WiFi-kamerabilledet ud til browsere på andre pc'er i dit netværk.)
   - **macOS:** Systemindstillinger → Netværk → Firewall → tillad indgående forbindelser.

---

## 🔑 Login-problemer

**Min plæneklipper dukker ikke op på listen.**
Ni ud af ti gange er det den **forkerte region**. Brug **Log ud** i toppen, og log derefter ind igen med **US**, **Europa**, **Sydney** eller **Hongkong** — alt efter hvilken din Lymow-konto blev oprettet i.

**Log ind med Google eller Apple bliver ikke færdig.**
- Kigger du fra en **telefon eller en anden computer**? Login-browseren kører på **Toolkit-computeren**, så din telefons adgangskodeadministrator kan ikke udfylde automatisk — skriv adgangskoden én gang.
- **Apple fra en telefon eller en anden computer:** brug e-mailadressen og adgangskoden til din Apple-konto plus den 6-cifrede kode. Apples mulighed **Log ind med iPhone** tilbydes kun, når du logger ind ved selve Toolkit-computeren.
- At login-vinduet **lukker af sig selv**, er normalt. Gå tilbage til Toolkit-fanen; du er som regel allerede logget ind.
- På en **Linux-server uden skærm** bruger login en Chromium på maskinen. Kunne den ikke installeres, så brug **e-mail/adgangskode** i stedet — det kræver intet af dette.
- Se **[Første start og login](First-Run-and-Sign-In-da)**.

**Jeg har glemt min dashboard-adgangskode.**
Brug **Glemt adgangskode?** på låseskærmen. Det rydder adgangskoden, så du kan sætte en ny, og af sikkerhedshensyn logger det også Toolkittet ud af din Lymow-konto — så ingen kan nå din plæneklipper med bare en ny adgangskode. Du logger ind på Lymow igen bagefter; dine kort, sikkerhedskopier og indstillinger bevares.

Indtil du logger ind på Lymow igen, er planlagte klipninger og sikkerhedsvagterne stoppet.

---

## 🔌 „En anden app bruger denne konto“ / det bliver ved med at miste forbindelsen

**Lymow-skyen tillader én forbindelse per konto.** Hvis den officielle telefonapp, en ekstra Toolkit-installation (f.eks. en NAS *og* et Home Assistant-add-on) eller en anden integration er logget ind på samme tid, skiftes de til at sparke hinanden offline.

Toolkittet opdager det og håndterer det pænt — det siger det i toppen, trækker sig i stedet for at kæmpe om forbindelsen og registrerer hvert udfald i **hændelsesloggen**. Kommandoer som lyskontakten rider et kort udfald af i stedet for at fejle.

**Løsningen:** kør **én** Toolkit-instans, og luk den officielle Lymow-app, når du ikke aktivt bruger den.

Toppen skelner også mellem **„tilslutter igen…“** og en sund, inaktiv forbindelse, så du kan se forskel på et reelt problem og en stille forbindelse.

---

## 🎯 En zone klippes med det forkerte mønster eller de forkerte indstillinger

Før v1.50.3 kunne start af en klipning i det stille slette en del af en zones gemte indstillinger på plæneklipperen (plæneklipperen erstatter en zones indstillinger i ét hug, og Toolkittet skrev kun en delmængde) — en zone med tilpasset vinkel klippede så med det globale mønster i stedet. v1.50.3 retter skrivningerne, men en zone, der allerede var slettet, forbliver slettet, indtil den skrives igen: **åbn den zones indstillinger, og tryk på Gem én gang**. Hændelsesloggen viser derefter „Zoneindstillinger sendt“ og „Zoneindstillinger bekræftet på plæneklipperen“ med alt det, zonen faktisk vil bruge.

## 📷 Kameraet vil ikke starte

1. **Er plæneklipperen vågen?** En sovende plæneklipper i ladestationen kan ikke forsyne kameraet med strøm. Væk den, og prøv med plæneklipperen **ude af ladestationen**.
2. **Wi-Fi kontra 4G.** Den gratis Wi-Fi-kameravej virker kun, når **Toolkittet er på samme netværk som plæneklipperen**. Installeret et andet sted bruger kameraet altid **4G — mobildata**. Statuslinjen fortæller dig, hvilken du er på.

2b. **DIN ROUTER SKAL TILLADE MULTICAST.** Det er den absolut mest almindelige årsag til „Wi-Fi-kameraet tilslutter aldrig, det falder altid tilbage til 4G“ — og det ligner præcis et ødelagt kamera, både i Toolkittet **og** i den officielle Lymow-app. Wi-Fi-kameraet er en **direkte forbindelse mellem din telefon/pc og plæneklipperen**, og de to finder hinanden ved hjælp af **multicast** (mDNS). Hvis din router blokerer eller beskærer multicast mellem trådløse enheder, kan de aldrig mødes, så billedet starter aldrig. Tjek disse på din router (navnene varierer fra mærke til mærke):

   | Indstilling | Sæt den til |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Et eksempel, der virker (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable, IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **Slås IGMP Snooping FRA, virker Wi-Fi-kameraet ikke** — det skal være TIL, sammen med multicast routing.

   Sørg også for, at plæneklipperen og din telefon/pc er på **samme netværk** — ikke et gæste- eller IoT-netværk, som de fleste routere med vilje isolerer fra alt andet.

   Der er intet galt med din plæneklipper eller Toolkittet, når det sker: **4G virker stadig**, fordi det går ud gennem skyen i stedet for hen over dit eget netværk.

2c. **Et SVAGT Wi-Fi-signal er et andet problem.** Siger Toolkittet *„WiFi-signalet er for svagt til video“* med en måling på eller under **-75 dBm**, hjælper ingen routerindstilling — plæneklipperens eget Wi-Fi er for svagt til at bære en videostream fra der, hvor den står. Flyt plæneklipperen tættere på, tilføj et adgangspunkt/en forstærker nær plænen, eller brug 4G til kameraet. (Telemetri og kommandoer fylder næsten intet og overlever en svag forbindelse længe efter, at videoen stopper.)
3. **Tving det.** Kontrollen **Kameraforbindelse** (Auto / Wi-Fi / 4G) lader dig vælge. Kører din
   plæneklipper kun nogensinde på mobilnettet, så sæt **4G**. Valget er pr. klipper og deles af fanen
   Fjernstyring, Oversigtskameraet og gitteret, på alle enheder du logger ind fra.
3b. **Et afvist billede fortæller hvorfor.** Når Toolkittet ikke vil vise et WiFi-billede, nævner status
   årsagen — for eksempel at klipperen endnu ikke har meldt sin egen adresse, og at cloud-posten for den er
   en anden klippers adresse — og den prøver igen af sig selv, så snart klipperen svarer. Det generelle råd
   "samme netværk / multicast" vises kun, når intet svarede overhovedet.
3c. **„Via Toolkit“ er relæet** (v2.1.8). Uden for hjemmet, gennem Home Assistant eller Nabu Casa, eller når
   den direkte forbindelse ikke blev oprettet, henter Toolkittet kameraet over dit hjemmenetværk og sender det
   videre til dig. Siger status *„WiFi via Toolkit afvist: …“*, er ordene efter Toolkittets egen årsag —
   for eksempel at datadrevet er fuldt (Toolkittet oplyser sin ledige plads). Viser en iPhone **„Tryk for at
   starte livebilledet“**, har telefonen selv blokeret automatisk afspilning (Low Power Mode): tryk på det. En
   Windows-pc på en almindelig `http://`-side afspiller relæet over WebRTC gennem Toolkit-computerens port 8788;
   *„kunne ikke nå Toolkit-computerens videoport“* betyder, at den port er blokeret i firewallen på
   Toolkit-computeren (Windows-installationsprogrammet åbner den; Docker Desktop skal bruge `8788`-tilknytningerne
   fra compose-filen).
4. **Det prøver én gang igen af sig selv** på 4G og siger derefter ligeud, at det ikke kunne starte, i stedet for at snurre for evigt. En stream, der falder ud undervejs, siger **„forbindelsen blev afbrudt“**.
5. **På macOS eller Linux, før v1.44.0, virkede Wi-Fi-kameraet aldrig overhovedet.** En komponent, det har brug for (ffmpeg), var ikke installeret, så det faldt i det stille tilbage til **4G — mobildata**, hver eneste gang. En opdatering løser det — og fra v1.50.2 bruges ffmpeg slet ikke: Wi-Fi-kameraet kører på et meget mindre hjælpeprogram (go2rtc), som installationsprogrammet sætter op for dig og fortæller dig, hvis det ikke kan.
6. **På macOS: installer med `sudo`.** Uden det kører Toolkittet som en almindelig baggrundsapp, og macOS forhindrer sådanne i at nå enheder på dit eget netværk — kameraet fejler med **„No route to host“**, selvom plæneklipperen kan nås. Se **[Installer på macOS](Install-macOS-da)**.

Fra v1.44.0 siger Toolkittet, *hvorfor* kameraet fejlede, i stedet for altid at give Wi-Fi skylden — en manglende komponent, en plæneklipper, der ikke kan nås, og en afvist stream læses nu forskelligt.

Se **[Fanen Fjernstyring](Remote-Tab-da)**.

---

## 🌍 QR-koden viser kun min lokale IP-adresse

Telefonskærmen viser `http://192.168.x.x:8787`, og linket til adgang hjemmefra dukker aldrig op.

Linket til adgang hjemmefra kræver et lille hjælpeprogram. Det er inkluderet på Windows, Docker og Home Assistant og hentes, når du installerer på **Linux eller macOS** — så hvis den download ikke blev færdig, kunne adgang hjemmefra aldrig starte. Før **v1.46.3** sagde intet det, og det var det, der fik det til at se ud, som om linket bare var langsomt.

**Opdater til v1.46.3 eller nyere.** Toolkittet installerer selv hjælpeprogrammet ved opstart og hver gang, du slår adgang hjemmefra til igen, tjekker at det virker, før det bruges, og telefonskærmen fortæller dig nu, om det henter, eller hvorfor det ikke kan starte. Der er intet at installere manuelt.

To andre ting, der er værd at tjekke: du skal være **logget ind på din Lymow-konto**, for at linket kan oprettes, og kontakten **Adgang hjemmefra** (ved siden af QR-knappen) skal være slået til. Alle detaljer i **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)**.

---

## 🔁 Mærket ved Adgang udefra skifter hele tiden mellem Starter og Tjenesten kører ikke

Mærket ved siden af kontakten **Adgang udefra** skifter med få sekunders mellemrum mellem ⌛ Starter og ❌ Tjenesten kører ikke — og alligevel åbner mower-xxxx-adressen stadig på din telefon.

Før **v2.5.1-beta** gemte relæet kun én nøgle pr. Lymow-konto. Med to Toolkits logget ind på samme konto — et Home Assistant-add-on og en pc, eller en ny pc mens den gamle stadig kører — smed hver af dem den anden af relæet cirka hvert 30. sekund, og din adresse blev ved med at virke fra det, der holdt den i det øjeblik. Det blinkende Toolkit var det, der blev afvist.

**Opdatér til v2.5.1-beta eller nyere.** Begge Toolkits forbliver nu registrerede, og mærket siger, hvad der faktisk sker: **Nøgle afvist af relæet — registrerer igen** heler sig selv inden for cirka 30 sekunder; **Adressen bruges af et andet Toolkit på denne konto** betyder, at det andet Toolkit holder din adresse (kun ét kan ad gangen, og dette tjekker igen hvert 30. sekund); **Relæet kan ikke nås** betyder, at denne computer ikke kan nå relæserveren lige nu. Ville du kun køre ét Toolkit, så log ud af — eller afinstallér — det, du ikke længere bruger. Alle detaljer i **[Fjernadgang og telefon](Remote-Access-and-Phone-da)**.

---

## 🗓️ En planlagt klipning kørte ikke

I rækkefølge efter sandsynlighed:

1. **Toolkittet kørte ikke** — computeren slukket, i dvale, tjenesten stoppet, containeren nede. Tidsplaner udløses fra *din computer*. Det er den hyppigste årsag.
2. **Tidszone** — **Indstillinger → Tidszone** (sit eget afsnit siden v1.45.0); tidsplaner udløses på det lokale tidspunkt, ikke i browserens tidszone eller tidszonen på den maskine, der kører Toolkittet.
3. **Plæneklipperen kunne ikke starte** — i ladestationen med en fejl, lavt batteri, eller regn med „klip i regnvejr“ slået fra.
4. **En kædet opgave samme dag** ventede stadig på, at den forrige klipning blev færdig.
5. **Kamp om forbindelsen** — se afsnittet ovenfor.

**Hændelsesloggen** under **[Avancerede data](Advanced-Data-Tab-da)** fortæller, hvilken af dem det var.

---

## 🌱 Friskhed / Kalender ser forkert ud eller er langsom

**Det tager lidt tid ved første åbning.** Den læser din **rigtige** klippehistorik fra Lymow-skyen, side for side. Den varmer op, så snart du tilslutter, og cacher bagefter. Lader du Toolkittet køre, holdes det varmt.

**En zone, jeg har klippet, er stadig rød.** Friskhed krediterer kun zoner, som en **fuldført** klipning faktisk rapporterede at have klippet — den gætter aldrig. En afbrudt klipning, eller en klipning, der ikke rapporterede nogen zoneliste, farver intet. Det er med vilje: en overoptimistisk grøn er værre end en forældet rød.

**Alt er grønt / alt er rødt.** Tjek dine dagsgrænser under **[Indstillinger](Settings-Tab-da)**, og prøv at slå **Avanceret** til/fra (som tager alle plæneklippere på kontoen med). Er det stadig tydeligt forkert, er det værd at [rapportere](Reporting-Bugs-and-Security-da).

---

## 🖌️ Det malede klippede område ser forkert ud

- **Næsten intet malet, selvom fremgangen siger 50-60 %?** Det var en fejl, rettet i **v1.45.1** — [opdater](Updating-da). Før det tegnede Toolkittet plæneklipperens rapport som et tyndt spor af punkter i stedet for de områder, den beskriver, så kun smalle striber blev udfyldt, og den åbne plæne så urørt ud.
- **Malingen ser meget tyndere ud end før?** Det er med vilje, fra **v1.45.2**. Den blev tidligere tegnet cirka fire gange for bred — et bånd på omkring 1,7 m for en plæneklipper, der klipper 40 cm (16 tommer) — hvilket dækkede over huller. Den tegnes nu i plæneklipperens sande klippebredde, så oversprungne striber og overlap vises ærligt. Selve det udfyldte klippede område er uændret; det kommer direkte fra plæneklipperen.
- **Grønt overalt undtagen nogle få pletter inde i en zone?** De pletter er korrekte — plæneklipperen rapporterer de stykker, den måtte springe over (forhindringer, jord den ikke kunne nå), og Toolkittet viser dem i stedet for at lade som om, zonen er helt dækket.
- **En færdig zone viser nu huller, hvor den før blev helt grøn?** Det er med vilje, fra **v1.48.2**. At gøre en zone færdig udfyldte tidligere hele dens form, hvilket malede hen over jord, plæneklipperen aldrig faktisk nåede. Kortet viser nu kun det, plæneklipperen rapporterede at have klippet, så en færdig zone kan se plettet ud — og hvor den gør det, er plænen også plettet.
- Det viser den **aktuelle klippesession** og **viskes automatisk ud, når en ny klipning starter** — fra Toolkittet, den officielle app eller en tidsplan.
- **🗑️-knappen** sletter det permanent, indtil du klipper igen; den sletning overlever genstarter.
- At slå kontakten **Klippet** fra **skjuler** det kun — optagelsen fortsætter.
- Der males kun, hvor plæneklipperen faktisk klipper, så kanaler vises blå, og forbudte zoner forbliver tomme. Det er korrekt, ikke en fejl.

---

## ⏸️ Plæneklipperen bliver ved med at gå på pause (eller går aldrig på pause)

**Den går konstant på pause på ét sted.** Det sted fortæller dig noget reelt — tjek **[Forbindelsesvarmekort og Præcisionsvarmekort](RTK-and-Link-Heat-Maps-da)** for det. Hvis plæneklipperen virkelig finder vej fint dér på sit kamera, så sæt den zone eller kanal til **Kun ved fuldt udfald** eller **Sæt aldrig på pause her** (forbindelsesvagten), eller giv den en løsere præcisionsgrænse. Sæt det for *det sted*, ikke globalt.

**Den går på pause, i det øjeblik en klipning starter, selv med „Spring over nær ladestationen“ sat.** Rettet i v1.41. To separate fejl: indstillingen blev aldrig anvendt ved ladestationen, og præcisionsvagtens værdi blev aldrig gemt, så den blev nulstillet til 0 ved hver gentilslutning og genstart. Opdater, og tjek derefter, at værdien stadig er der efter en genstart.

**Den vil ikke forlade ladestationen.** Står ladestationen i en garage, en lade eller helt op ad huset, er både fixet og radioforbindelsen dårlige lige dér. Skru op for **Spring over nær ladestationen** — begge vagter har en, op til 100 m.

**Den gik på pause få sekunder efter at have forladt ladestationen med „Kun GPS“ på skærmen, og den officielle app sagde Fast.** Før v2.2.2 bedømte præcisionsovervågningen kun robottens positioneringsflag, og det flag viser Kun GPS i 5 til 30 sekunder efter hver afgang, mens RTK-modtageren bliver på Fast med centimeterpræcision. Fra v2.2.2 kommer dommen fra begge målinger, så opdater. Sker det stadig, så åbn RTK-loggene: en række med **Fix-kv.** 1 og **RTK** 2 er det dyk, som modtageren stod inde for; en række med **Fix** 0 eller 1 og **RTK** 0 er et reelt tab af fix på det sted.

**Jeg har sat en løs grænse, og den går stadig på pause.** På versioner før v1.39 fik en meget dårlig måling Toolkittet til at vægte det meste af ejendommen på én gang og anvende den strengeste grænse, det fandt nogen steder, så en løs grænse sat for lige det sted kunne aldrig slå igennem. Opdater. Tjek også, at intet, der *overlapper* det sted, har en strengere indstilling — strengeste vinder altid.

**Den går aldrig på pause.** Bekræft, at vagtens hovedkontakt er slået til i ⚙️-vinduet, og at Toolkittet faktisk kører — vagterne virker kun, mens det gør.

**Tilfældige pauser, begge RTK-vagter slået fra, intet fra den officielle app, Genoptag virker altid.** Det var modstandsreglen. Plæneklipperen melder »sidder fast – slipper fri«, hver gang den bakker og drejer for at komme forbi noget, og alle versioner før v2.2.3 satte den på pause i samme øjeblik, den tilstand dukkede op — og afbrød dermed en manøvre, plæneklipperen selv ville have fuldført — og med automatisk genoptagelse slået fra stod den derefter på pause uden fejlkode (og dermed uden app-besked). Steder med dårlig RTK gør det værre: der afviger og glider plæneklipperen mere. Siden v2.2.3 giver reglen først plæneklipperen **30 sekunder** til at slippe fri selv, som den officielle app gør. Opdatér, og åbn så hændelsesloggen: hver linje **Klipning på pause** siger nu, **hvem der satte den på pause** — Toolkit (og hvilken regel, vagt eller knap), eller »ikke beordret af Toolkit«, som betyder, at plæneklipperen selv holdt pause, eller at en anden app gjorde det. Den linje er det første, man læser ved enhver uventet pause.

## 🎮 Fjernstyring afsluttede min klipning

Rettet i v1.41. At forlade manuel styring annullerede tidligere klipningen og smed dens fremgang væk. Nu sætter det i stedet klipningen **på pause**, så du trykker på **Genoptag**, og den fortsætter.

Siden v2.2.3 sker den pause kun, når plæneklipperen virkelig var under fjernstyring. Home Assistants handlinger stop, dock og annullér tager også plæneklipperen ud af fjernstyringstilstand for en sikkerheds skyld, og før v2.2.3 satte det trin en plæneklipper på pause, som blot klippede. Hændelsesloggen siger enten **Forlod fjernstyring — klipning på pause** eller **Forlod fjernstyring — klipningen blev ikke sat på pause**.

## 🔒 „Opdateringstjek mislykkedes — certificate verify failed“

Rettet i **v1.48.2**. Er du på en tidligere version, skal du opdatere manuelt én gang (hent installationsprogrammet fra den [nyeste version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)); derefter virker opdateringer i appen normalt.

Toolkittet kunne logge ind, vise din plæneklipper og køre perfekt, men alligevel fejle ved tjek for eller installation af opdateringer med en certifikatfejl — og dets egen besked foreslog ikke særlig hjælpsomt, at et antivirusprogram eller en proxy var skyld i det. Det var som regel ingen af delene. Forskellige dele af Toolkittet kontrollerede internetcertifikater mod forskellige lister, og den del, der håndterer opdateringer, brugte en, der er tom på nogle installationer. Alle forbindelser bruger nu den samme verificerede liste, **føjet til det, din computer allerede stoler på**, så intet, der virkede før, holder op med at virke.

Hvis din arbejdsplads eller dit antivirusprogram virkelig inspicerer sikre forbindelser, står dets certifikat ikke på nogens standardliste. Gem det certifikat i en fil, og sæt **`LYMOW_CA_BUNDLE`** til dens sti:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"`, og genstart derefter Lymow-tjenesten.
- **Linux/macOS:** føj `LYMOW_CA_BUNDLE=/path/to/root.pem` til tjenestens miljø, og genstart den.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem` med filen inde i din monterede `./data`.

Kan filen ikke læses, siger Toolkittet det i stedet for at ignorere den i det stille.

---

## ⚙️ En indstilling vil ikke blive hængende

- **Kortindstillinger kræver en inaktiv plæneklipper.** Klippevinkel, baneafstand, klipperækkefølge, kantrunder og lignende skrives ind i kortet, og plæneklipperen må ikke være i gang med at klippe.
- **Tjek per-zone-reglen.** Intet valgt = **globalt**. Zoner valgt = kun de værdier, der afviger fra det globale, bliver **de zoners** tilpassede indstillinger. Ser en indstilling ud til at „falde tilbage“, kigger du måske på et andet niveau end det, du gemte, eller en global gemning valgte **Overskriv zoner**. Se **[Klippeindstillinger](Cutting-Settings-Explained-da)**.
- **Per-zone-indstillinger gemmes på plæneklipperen**, så de holder, uanset om Toolkittet kører eller ej. **Scanning af kortkonfiguration** (Indstillinger → Avanceret) viser for hver zone, hvad den selv gemmer, og hvad den vil klippe med.
- Hver skrivning til kortet **læses tilbage og bekræftes**. Slog den ikke igennem, fortæller Toolkittet dig det i stedet for at påstå succes.

---

## 🪟 Windows Defender markerede installationsprogrammet

Den usignerede **`.exe`** kan udløse en falsk alarm (ofte `Trojan:Script/Wacatac.H!ml`). Det er en kendt særhed i maskinlæringsmodellen, som rammer usignerede installationsprogrammer i hele branchen. **Brug `.msi`-filen** — det er præcis derfor, den er standardvalget. Se **[Installer på Windows](Install-Windows-da)**.

---

## Versionen viser 0.0.0

Noget gik galt med installationen eller opbygningen af containeren. Geninstaller fra den [nyeste version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), og fortsætter det, så [rapportér det](Reporting-Bugs-and-Security-da).

---

## Sidder du stadig fast?

1. Find din **version** (i toppen) og tag en **📋 Kopiér** af **hændelsesloggen** under **[Avancerede data](Advanced-Data-Tab-da)**.
2. Spørg i [Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/), eller opret en [issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Indsæt ikke** dit kontologin eller rå kort-/GPS-data noget offentligt sted.
