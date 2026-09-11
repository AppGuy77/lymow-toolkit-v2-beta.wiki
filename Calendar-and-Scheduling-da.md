🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt)

# 🗓️ Kalender og planlægning

Den fane, den officielle app ikke har: en rigtig kalender med klippehistorik, et friskhedskort, der viser dig,
hvad der trænger, og en planlægger med regler, plæneklipperen selv ikke kan.

> ### 🖥️ Tidsplaner udløses fra *din computer*
> Disse avancerede regler — rækkefølge samme dag, lige/ulige dage, indstillinger pr. opgave, multikort,
> vinkelrotation — findes ikke på plæneklipperen, så Toolkittet udløser hver klipning på det rette tidspunkt
> fra den maskine, det er installeret på. **Websiden behøver ikke være åben**, men
> programmet skal køre. Hvis Toolkittet er slukket (eller computeren sover) på det
> planlagte tidspunkt, starter den klipning ikke. På Windows og Linux sætter installationsprogrammerne dette op som en
> altid-kørende baggrundstjeneste; Docker og Home Assistant klarer det ved at køre containeren.

## Kalender med klippehistorik 🧰

En kalender med **Dag / Uge / Måned** over dine **fuldførte klipninger**, hentet fra din Lymow-kontos
rigtige klippehistorik — de samme data, den officielle app bruger.

Hver dag viser, hvilke zoner der blev klippet. Tryk på en for at se:

- **fuldført %**, **areal**, **køretid** og **brugt batteri**
- en **miniature af den præcise bane, plæneklipperen kørte**, med hver zones rigtige **klippevinkel** tegnet
  ind på den

**Alt spores pr. zone.** Hver zone i en klipning får sin egen grønne/orange/røde friskhedsfarve
— dage siden *den* zone sidst blev klippet, pr. i dag — og elementets samlede farve følger
dens **mest overskredne zone**. Så en zone, der er klippet igen i går, kan vise grønt inde i sidste uges klipning.

Klipninger mærkes **Fuldført** eller **Afbrudt**, og **kun helt fuldførte klipninger tæller med**
i friskhed og historik.

## 🌱 Friskhedsoverlejring

På kortet farver kontakten **Friskhed** hver zone efter, **hvor længe siden den sidst blev klippet
helt**:

- 🟢 **grøn** — klippet for nylig
- 🟠 **orange** — ved at trænge
- 🔴 **rød** — overskredet eller aldrig gjort

Du sætter selv dagsgrænserne. Det er den hurtigste måde at se, hvad der skal klippes næste gang. Hold musen over en zone
for en 🗓 **„Sidst klippet“**-dato.

Slå **Avanceret** til for at regne **alle plæneklippere på din konto** med, så en delt zone tæller,
uanset hvilken plæneklipper der sidst klippede den.

> **Den gætter aldrig.** Friskhed krediterer kun zoner, som en **fuldført** klipning faktisk
> rapporterede at have klippet. En klipning, der ikke rapporterede nogen zoneliste, farver *ingenting* — Toolkittet vil ikke
> antage, at „den nok gjorde det hele“. Derfor kan en zone forblive rød, indtil en klipning reelt
> dækker den.

Dit til/fra-valg huskes og tjekkes igen, hver gang du forbinder eller skifter plæneklipper.

> ### ⏳ Hvorfor den første indlæsning tager et øjeblik
> Kalenderen og Friskhed er ikke opdigtede — de læser din **rigtige klippehistorik fra Lymow-
> skyen**, side for side, plus detaljerne for hver enkelt klipning. Toolkittet gør det så hurtigt,
> det kan (én genbrugt forbindelse, cachelagring, parallel indlæsning) og **varmer begge op, i det øjeblik du
> forbinder**, så de som regel er klar, før du åbner dem. En netop afsluttet klipning dukker op med det
> samme. Men ved en første åbning eller en langsom internetforbindelse må du forvente en kort ventecirkel. At lade
> Toolkittet køre holder det varmt.

## 📅 Planlæggeren

Start fra **Planlæg en klipning** på enten fanen Oversigt eller Kalender.

### Gentagelsesregler

- **Én gang**, **ugentligt** eller **lige/ulige dage**.
- **Flere klipninger samme dag**, som kører **én efter én** — den næste starter, når
  den forrige er færdig. (En klipnings længde kan ikke kendes på forhånd, så kædning er den
  eneste måde at gøre dette korrekt på.)

### Indstillinger pr. opgave

Hver planlagt opgave kan bære sin egen klippehøjde, klippehastighed, knivhastighed, mønster, baneafstand,
kantrunder og -retning, forhindrings- og kanalindstillinger, klippevinkel og skakbræt-
indstillinger — eller den kan bare bruge dine gemte indstillinger. Se
**[Klippeindstillinger forklaret](Cutting-Settings-Explained-da)**.

> ⚠️ **Tjek knivhastigheden på tidsplaner lavet før v1.45.2.** Listen over knivhastigheder her var på en
> ældre nummerering, så valget **Power** planlagde i virkeligheden **Eco**, og **Turbo** planlagde
> **Standard**. Det er rettet — men en tidsplan gemt med den gamle liste kan ikke skelnes fra en
> korrekt, så den læses som Eco eller Standard, indtil du åbner opgaven og vælger hastigheden igen.

### Fine detaljer

- **Drej klippevinklen ved hver kørsel** med en værdi, du vælger (1–179°, var fast 30°),
  så den ikke lægger præcis de samme striber hver gang — bedre for plænen og mindre synligt slid.
- **Planlæg på tværs af flere kort** i én enkelt opgave.
- **Spring** en enkelt forekomst over, eller **Slet** en hel serie.
- En kørende planlagt klipning kan **stoppes sikkert** — den kører først til ladestationen, når det er det rigtige
  at gøre.

### Den kender også dine tidsplaner fra den officielle app

Toolkittet **læser de tidsplaner, du lavede i den officielle Lymow-app**, viser dem på
kalenderen, **advarer dig, når en overlapper en Toolkit-klipning**, og kan **slette** en tidsplan
fra den officielle app for dig. Det undgår det klassiske problem med to planlæggere, der slås om den samme
plæneklipper.

## 🔁 Klip igen

På enhver klipning i kalenderen kører **Klip igen** enten de samme zoner **med det samme**, eller
åbner planlæggeren **udfyldt på forhånd** med den klipnings zoner og indstillinger.

## Fejlfinding af tidsplaner

**En planlagt klipning kørte ikke.** I rækkefølge efter sandsynlighed:

1. **Toolkittet kørte ikke** på det tidspunkt — computeren slukket, i dvale, tjenesten stoppet eller
   containeren nede. Dette er langt den mest almindelige årsag.
2. **Tidszone.** Tidsplaner udløses på deres **lokale** tid, sat i **Indstillinger → Tidszone** — sit
   eget afsnit siden v1.45.0 og værd at tjekke først. Den zone afgør også, **hvilken dag** hver
   klipning arkiveres under i denne kalender; før v1.45.0 brugte den browserens zone, så en
   klipning sent om aftenen kunne dukke op på den forkerte dag.
3. **Plæneklipperen kunne ikke starte** — stod i ladestationen med en fejl, lavt batteri eller „klip i regnvejr“ slået
   fra under regn. Tjek **Hændelsesloggen** i **[Avancerede data](Advanced-Data-Tab-da)**.
4. **En tidligere opgave samme dag var ikke færdig** — kædede opgaver venter på den foregående.
5. **Kamp om forbindelsen** — hvis den officielle app eller en anden Toolkit-installation holdt
   din kontos eneste tilladte forbindelse. Se **[Fejlfinding](Troubleshooting-da)**.

**Hændelsesloggen** registrerer, hvad der skete, i almindeligt sprog, og det er det rette sted at kigge
først.
