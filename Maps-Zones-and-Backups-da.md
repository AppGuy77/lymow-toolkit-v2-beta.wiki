🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Kort, zoner og sikkerhedskopier

Dit kort — zoner, kanaler, forbudte områder, ladestationen og RTK-basen — ligger på plæneklipperen og i din
Lymow-konto. Toolkit læser det live, tegner det præcist og giver dig værktøjer til sikkerhedskopiering og
gendannelse, som den officielle app ikke har.

> **Toolkit opretter eller redigerer ikke kortets geometri.** At tegne zoner, opdele og flette
> dem og angive forbudte områder gøres stadig i den officielle Lymow-app (det er et Bluetooth-
> kortlægningsjob). Det, Toolkit tilføjer, er alt det *omkring* kortet: navngivning, sikkerhedskopiering,
> gendannelse, kopiering mellem plæneklippere og klipning på tværs af kort.

## Vælg og klip zoner ✅

Tryk på zoner på kortet for at vælge dem, og brug så den flydende **Klip**-knap.

**Der er ingen kunstige begrænsninger.** Toolkit lader dig vælge og klippe **enhver** zone — inklusive
zoner på tværs af mere end ét kort og zoner, du lige har flettet i den officielle app, og som endnu ikke har et
navn. Zoner gøres aldrig grå som "kan ikke nås". En zone kan klippes, når **plæneklipperen** har den
slået til — samme regel, som den officielle app bruger. Hvis plæneklipperen reelt ikke kan nå
et sted, rapporterer *den* "Zone not reachable" — den afgørelse hører til Lymow-
firmwaren, ikke Toolkit.

**Dit valg overlever, at du lukker appen.** Fra v1.46.2 gælder: Hvis du vælger zoner, starter klipningen og så
lukker Toolkit, får du de valgte zoner tilbage **med deres klipperækkefølge-numre**, når du åbner igen — så
længe klipningen kører. Kun zoner, der findes på det kort, der er indlæst i øjeblikket, gendannes, og en
klipning, du har startet fra den officielle app, gendannes fra plæneklipperens egen zoneliste. Når klipningen er færdig,
gendannes intet — en afsluttet opgave gentegner aldrig sit valg.

## Omdøb en zone ✅ — uden Bluetooth

Vælg **én** zone, og tryk på **Omdøb…**. Navnet sendes til plæneklipperen via skyen — den
samme kanal, som den officielle app bruger — og Toolkit **læser derefter kortet tilbage** og bekræfter,
at det nye navn faktisk er anvendt, før det fortæller dig, at det lykkedes.

Det er især praktisk til en netop flettet zone, der endnu ikke har et navn, så du nemt kan vælge den
senere. Omdøbningen dukker også op i den officielle app.

## 🧩 Brug flere kort — klip på tværs af mere end ét kort 🧰

Plæneklipperen har **ét aktivt kort ad gangen**, og derfor kan den officielle app slet ikke klippe på tværs af
kort. Toolkit kommer uden om det:

1. Slå **Brug flere kort** til, og læg zonerne fra et andet gemt kort oven på det aktuelle.
2. Tryk på zoner på tværs af **begge** kort, i den rækkefølge du vil have dem klippet.
3. Start klipningen — den kører som **ét job**.

Bag kulisserne grupperer Toolkit zonerne efter kort og sekvenserer dem: kør til ladestationen (et sikkert punkt,
der er fælles for alle kort), skift det aktive kort, klip den gruppe, og videre til den næste.

> **Krav:** begge kort skal bruge **samme ladestation**. De må gerne bruge **forskellige RTK-baser**
> *(v2.6-beta)*: hvert gemt kort registrerer den base, det blev lavet med, og når kørslen skifter til et kort,
> der er lavet med en anden base, tilknytter Toolkittet plæneklipperen til den base, venter på, at plæneklipperen bekræfter
> det, og venter derefter på RTK-forbindelsen, før den klipper. Hvis plæneklipperen afviser tilknytningen, stopper kørslen og
> fortæller hvorfor. En stor grund med flere baser kan klippes i én kørsel.

Fordi det er Toolkit, der orkestrerer det, skal Toolkit blive ved med at køre under hele forløbet. Der er
et **afbryd**-element, hvis du får brug for at stoppe det undervejs.

## 💾 Sikkerhedskopier af kortet ✅

Under **[Indstillinger](Settings-Tab-da)** → Kort:

| Handling | Hvad den gør |
|---|---|
| **Sikkerhedskopiér det aktuelle kort** | Gemmer en kopi af plæneklipperens aktuelle kort |
| **Navngiv en sikkerhedskopi** | Giv den noget meningsfuldt — "Forår, før fletning" |
| **Gendan** | Skub et gemt kort tilbage på plæneklipperen — og tilknyt den RTK-base, det blev lavet med, hvis den er en anden end den, der er tilknyttet nu |
| **Kopiér mellem plæneklippere** | Flyt et kort til en anden plæneklipper, der deler samme RTK-base |

Du kan også vælge, hvilken **kanal** en sikkerhedskopi bruger, når du gendanner.

### Hvornår du bør lave sikkerhedskopi

- **Før du kortlægger igen eller fletter zoner** i den officielle app. Kortlægningsfejl er besværlige at
  fortryde, og en sikkerhedskopi tager få sekunder.
- **Før en firmwareopdatering.**
- **Før du afinstallerer Toolkit**, hvis du gerne vil beholde kopier (se
  **[Afinstallation](Uninstalling-da)**).
- En gang imellem, bare fordi. Dit kort svarer til rigtige timers gang langs kanten.

### Gendannelse

Gendannelse erstatter plæneklipperens aktuelle kort. Plæneklipperen bør være **inaktiv og i ladestationen**, når du gør
det. Efter en gendannelse skal du lade Toolkit læse kortet igen — du vil se zonerne blive tegnet på ny — før du
starter en klipning.

Hver sikkerhedskopi på listen viser den **RTK-base**, den blev lavet med, og om det er den base, plæneklipperen
er tilknyttet nu *(v2.6-beta)*. Gendannes et kort, der er lavet med en anden base, tilknyttes den base
automatisk — samme kommando, som Lymow-appen sender, når du parrer en base; Toolkittet venter på, at
plæneklipperen bekræfter det, og fortæller dig resultatet. Afviser plæneklipperen, bliver den på sin nuværende
base.

> ⚠️ **Kopiering af et kort til en anden plæneklipper virker kun, hvis begge plæneklippere bruger samme RTK-base**, da
> kortets koordinater er relative til den bases position i den virkelige verden. Kopierer du et kort til en plæneklipper
> på en anden base, havner zonerne det forkerte sted på jorden.

## Hvor dine kortdata ligger, og hvorfor de er følsomme

Dit kort er **GPS-grænsen for din ejendom**. Toolkit holder det på din egen computer:

| Platform | Placering |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | inde i installationsmappen |
| Docker | mappen `./data` ved siden af `docker-compose.yml` |
| Home Assistant | add-on'ets vedvarende datamappe |

> 🔒 **Indsæt aldrig rå kort- eller GPS-data i en offentlig issue, et forumindlæg eller en Facebook-kommentar.**
> Det er placeringen af dit hjem. Se
> **[Rapportering af fejl og sikkerhedsproblemer](Reporting-Bugs-and-Security-da)**.

## Justering af satellitfotoet 🧰

Satellitbilleder er som regel et par meter forkert placeret, hvilket får dine zoner til at se forkerte ud, selv
når de er helt korrekte. På kortet klikker du på **🔓 Lås / juster luftfoto**, trækker i **fotoet**, indtil det
passer med dine rigtige zoner, og låser det så igen.

**Dine zoner flytter sig aldrig — kun baggrundsbilledet gør.** Justeringen huskes pr.
plæneklipper.


### 🗺️ Vejnavne på satellitkortet *(v1.46)*

Med både **Satellit** og **Vejkort** slået til får du en hybridvisning: veje og stednavne
tegnet oven på luftfotoet, så du kan se plænen og stadig se, hvilken vej der er hvilken. Med
satellit slået fra er Vejkort baggrunden som før. Med begge slået fra får du en enkel baggrund, der
virker helt offline.

Etiketterne flyttes aldrig af **🔓 justeringen af luftfotoet** — den forskyder *fotoet*, så det passer med dine
zoner, og etiketterne er allerede det rigtige sted.


## Sikkerhed med flere plæneklippere 🔒

Hver plæneklippers kort holdes strengt adskilt. **Ingen kortændring og ingen klipning kan sendes, før netop den
plæneklippers eget live-kort er ankommet** — så en kommando kan aldrig ramme en anden plæneklippers kort, hvilket kunne
få en robot til at miste sin position.

Fra v1.46.2 står kortområdet ikke længere tomt, mens det sker. Dit **senest gemte kort for denne
plæneklipper** tegnes med det samme, mærket *"Viser dit senest gemte kort — venter på plæneklipperens
aktuelle kort, før der ændres noget…"*, og erstattes i det øjeblik, det live streames ind. Hver kort-
handling forbliver låst indtil da, præcis som før — du kan kigge, men du kan ikke ændre noget eller
starte en klipning mod et kort, plæneklipperen ikke har bekræftet.

Hvis den stream afbrydes, **spørger Toolkit nu igen af sig selv** i stedet for at blive stående på
"Indlæser denne plæneklippers aktuelle kort…" i det uendelige. Den tilstand var mest almindelig lige efter
en opdatering og krævede, at den officielle app blev åbnet for at bryde den.
