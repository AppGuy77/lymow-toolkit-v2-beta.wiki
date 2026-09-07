🌐 [🇬🇧 English](FAQ) · [🇳🇱 Nederlands](FAQ-nl) · [🇩🇪 Deutsch](FAQ-de) · [🇫🇷 Français](FAQ-fr) · [🇪🇸 Español](FAQ-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](FAQ-fi) · [🇸🇪 Svenska](FAQ-sv) · [🇨🇿 Čeština](FAQ-cs) · [🇸🇰 Slovenčina](FAQ-sk) · [🇭🇺 Magyar](FAQ-hu) · [🇪🇪 Eesti](FAQ-et) · [🇱🇻 Latviešu](FAQ-lv) · [🇱🇹 Lietuvių](FAQ-lt) · [🇮🇹 Italiano](FAQ-it) · [🇵🇹 Português](FAQ-pt)

# FAQ

## Det grundlæggende

**Hvad er det her?**
Et gratis supplerende dashboard til Lymow One. Du kører det på din egen computer; det logger ind med din Lymow-konto og styrer din rigtige plæneklipper — og tilføjer oven i købet en tidsplanlægger, en kalender med klippehistorik, et friskhedskort, varmekort for RTK og radioforbindelsen samt automatiske sikkerhedsvagter.

**Er det lavet af Lymow?**
Nej. Det er et uafhængigt community-projekt — **ikke tilknyttet, godkendt af eller supporteret af Lymow**. Spørg ikke Lymows support om det.

**Koster det noget?**
Nej. Det er gratis og open source (GNU AGPL v3).

**Erstatter det den officielle app?**
Nej — det supplerer den. Kortlægning (at tegne, opdele og sammenlægge zoner) sker stadig i den officielle app. Alt andet er som regel rarere her.

**Ophæver det min garanti?**
Det taler med din plæneklipper på samme måde som den officielle app, med din egen konto. Men du er selv ansvarlig for at overholde dine garantibetingelser og lokale love. Se **[Sikkerhed og ansvarsfraskrivelse](Safety-and-Disclaimer-da)**.

---

### Kan jeg bruge Toolkittet på mit eget sprog?

Ja. Indstillinger → **Sprog** tilbyder 17 sprog, og login-skærmen har samme vælger. Valget gemmes på serveren, så alle enheder, der åbner Toolkittet, følger det. Wiki-sider, der findes på dit sprog, linkes fra 📚-knappen på dit sprog; sider, der endnu ikke er oversat, åbner på engelsk. Se [Indstillinger](Settings-Tab#-language-).

## At køre det

**Skal min computer være tændt hele tiden?**
**Ja, for alt det automatiske.** Tidsplaner, sikkerhedsvagterne, varmekortene og opsamling af historik kører alt sammen fra din computer. **Browserfanen behøver ikke at være åben** — men programmet skal køre.

**Hvilken maskine er bedst at køre det på?**
Noget, der altid er tændt og støjsvagt: en Raspberry Pi, en NAS eller Home Assistant. En stationær pc virker fint, hvis du ikke lader den gå i dvale.

**Skal det være på samme netværk som plæneklipperen?**
**Nej** — alt kører gennem skyen. Den **ene** undtagelse er den gratis Wi-Fi-kameravej. Installerer du det et andet sted, bruger kameraet altid **4G/mobildata**. Se **[Fanen Fjernstyring](Remote-Tab-da)**.

**Kan jeg køre det på to computere samtidig?**
Ikke rigtig — Lymow-skyen tillader **én forbindelse per konto**, så to instanser (eller én instans plus den officielle app) skiftes til at sparke hinanden offline. Vælg én.

**Virker det med flere plæneklippere?**
Ja. Vælg plæneklipperen i toppen. Hver plæneklippers kort holdes strengt adskilt, så en kommando aldrig kan ramme den forkerte.

**Hvilke regioner understøttes?**
US, Europa, Sydney og Hongkong — vælg den, din Lymow-konto hører til.

---

## Sikkerhed og styring

**Kan den klippe, mens jeg er væk?**
Ja — det er det, tidsplaner er til. Men læs venligst **[Sikkerhed og ansvarsfraskrivelse](Safety-and-Disclaimer-da)**: en robot med knive, der kører uden opsyn, er dit valg og dit ansvar.

**Hvad sker der, hvis mit internet falder ud midt i en klipning?**
Plæneklipperen klipper videre — den er selvkørende. Det, der stopper, er Toolkittets *overvågning*: vagterne kan ikke sætte den på pause, og du kan ikke se den. Når forbindelsen kommer tilbage, tilslutter Toolkittet igen og samler historikken op.

**Roterer knivene, hvis kameraet falder ud under fjernstyring?**
Nej. Manuel knivrotation under fanen Fjernstyring er kun tilladt, **mens der modtages et livebillede fra kameraet**, og det håndhæves af Toolkittet selv. Forsvinder videoen, stopper knivene. Normal selvkørende klipning påvirkes ikke.

**Kan den stoppe plæneklipperen, hvis GPS'en bliver dårlig?**
Ja — det er **RTK-præcisionsvagten**, med en separat **forbindelsesvagt** til når radioforbindelsen til basestationen falder ud. Se **[Sikkerhedsvagter](Safety-Guards-and-Auto-Recovery-da)**.

---

## Funktioner

**Hvorfor vises knivhastigheden som Eco/Standard/Power/Turbo i stedet for omdrejninger?**
Fordi det er det, plæneklipperen faktisk accepterer — fire niveauer. Tidligere versioner tilbød et omdrejningstal, som plæneklipperen begrænsede til maksimum, så kniven kørte på **Turbo hele tiden**. At vise navnene er ærligt. Det *målte* omdrejningstal (rpm) findes i diagnostikken under **[Avancerede data](Advanced-Data-Tab-da)**.

**Hvorfor kan jeg ikke ændre klippehastigheden under en klipning?**
Der findes ingen skykommando til det — i den officielle app er den kontrol kun via Bluetooth. Klippehastigheden gælder fra **starten** af en klipning. Toolkittet viser ikke en skyder, der ikke ville gøre noget.

**Hvorfor står der „præcision“ og ikke „nøjagtighed“?**
Fordi det er to forskellige ting, og det tal, plæneklipperen rapporterer, er det første. **Præcision** er, hvor sikkert plæneklipperen mener at kende sin position — tallet ±0,02 m. **Nøjagtighed** er, hvor tæt den position faktisk er på, hvor maskinen virkelig er. Man kan være ekstremt præcis og helt forkert på den: et selvsikkert fix, der ligger en meter ved siden af, er præcist og unøjagtigt. Toolkittet ser kun nogensinde plæneklipperens eget præcisionsestimat, så det er det, det kalder det.

**Kan jeg indstille vagterne forskelligt i forskellige dele af min have?**
Ja — begge to, per zone og per kanal. Præcisionsgrænserne kan være løsere på åbent terræn og strengere ved en vej; forbindelsesvagten kan sættes til at ignorere svage forbindelser, eller slet ikke at sætte på pause, i en bekræftet død LoRa-plet, hvor plæneklipperen fint finder vej på sit kamera. Hvor zoner overlapper, vinder den strengeste indstilling. Se **[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**.

**Min ladestation står i en garage, og plæneklipperen kører ikke ud. Hvad skal jeg indstille?**
Skru op for **Spring over nær ladestationen** — findes for både præcisionsværnet og forbindelsesværnet, op til
15 m. Inden for den radius holder værnene sig i ro, og det er korrekt: Lymows egen docking og afgang bruger kameraet,
ikke satellitfixet.

**Jeg åbnede et indstillingsvindue bare for at kigge, og nu er mine indstillinger ændret.**
Brug **Annuller** i stedet for Færdig — alle indstillingsvinduer har en, og den sætter alt tilbage, præcis som du fandt det, inklusive kortfarver og overlay-kontakter. (Disse vinduer anvender ændringer live, så kortets forhåndsvisning opdateres, mens du trækker, og det er derfor, Annuller findes.)

**Hvorfor bliver en zone ved med at være rød i Friskhed, selvom jeg har klippet den?**
Friskhed krediterer kun zoner, som en **fuldført** klipning faktisk rapporterede at have klippet. Den gætter aldrig. En afbrudt klipning tæller ikke.

**Hvorfor er satellitfotoet forskudt i forhold til mine zoner?**
Satellitbilleder er som regel en meter eller to forskudt. Brug **🔓 Lås / juster luftfoto** til at trække
*fotoet* på plads — **dine zoner flytter sig aldrig**. Justeringen er én indstilling pr. sted, fælles for
alle plæneklippere der, alle browsere og kameraernes minikort.

**Kan jeg klippe zoner fra to forskellige kort i én kørsel?**
Ja — **Brug flere kort**. Begge kort skal dele samme ladestation og RTK-basestation. Den officielle app kan slet ikke det.

**Kan jeg omdøbe en zone uden Bluetooth?**
Ja, over skyen, og Toolkittet læser kortet tilbage for at bekræfte, at det slog igennem. Det nye navn vises også i den officielle app.

**Understøtter det klipning af kun kanten eller kun midten?**
Klipperækkefølge tilbyder **Midten først**, **Kanten først** og **Kun midten**. Se **[Klippeindstillinger](Cutting-Settings-Explained-da)**.

**Kan jeg eksportere mine data?**
Ja — RTK-logs eksporteres til CSV/TXT, hændelsesloggen har en **📋 Kopiér**-knap, og sikkerhedskopier af kortet kan hentes som en `.zip` fra en browser på en computer.

---

### Hvorfor skifter mit Wi-Fi-kamera altid til 4G?

Næsten altid din **routers multicast-indstillinger**. Wi-Fi-billedet går direkte fra din telefon/pc til plæneklipperen, og de to finder hinanden ved hjælp af multicast — så hvis routeren blokerer det, mødes de aldrig, og kameraet falder tilbage til 4G (som i stedet går gennem skyen).

Slå **begge** disse TIL: **multicast routing** (normalt LAN → IPTV) og **IGMP Snooping** (normalt Wireless → Professional). Slår du IGMP Snooping fra, virker Wi-Fi-kameraet ikke.

Du kan se, at det er årsagen, når **den officielle Lymow-apps Wi-Fi-kamera også fejler** — den har brug for det samme. Detaljer og et eksempel, der vides at virke: **[Fejlfinding](Troubleshooting-da)**.

Fra v2.1.8 prøver Toolkittet først sit eget relæ („WiFi via Toolkit“: Toolkittet henter kameraet
over dit hjemmenetværk og sender det videre til dig), så en router, der blokerer multicast, som regel
alligevel får et WiFi-billede — 4G er kun sidste udvej.

## Privatliv og sikkerhed

**Hvor havner mine loginoplysninger?**
Hos Lymow-skyen, ligesom med den officielle app. De gemmes på **din** maskine. Ingen andre modtager dem.

**Sendes mine data nogen steder hen?**
Ingen tredjeparts-analyse, ingen telemetri til projektet. Dit kort, din historik og dine indstillinger bliver i Toolkittets datamappe på din computer.

**Er fjernlinket sikkert?**
Det gør dit dashboard tilgængeligt fra internettet, beskyttet af din dashboard-adgangskode. Brug en stærk, unik adgangskode, eller hold dig til adgang via LAN/VPN. Det er slået fra, medmindre du slår det til. Se **[Fjernadgang](Remote-Access-and-Phone-da)**.

**Hvorfor markerer Windows Defender .exe-filen?**
Falsk alarm på et usigneret installationsprogram. Brug **`.msi`**-filen. Detaljer i **[Installer på Windows](Install-Windows-da)**.

---

## Opdateringer og support

**Hvordan opdaterer jeg?**
Hent igen fra den [nyeste version](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), og installer oven på den gamle. Dine data bevares. Se **[Opdatering](Updating-da)**.

**Hvordan ser jeg, hvad der er ændret?**
**[Versionshistorik](Release-History)** — skrevet i almindeligt sprog.

**Hvor får jeg hjælp?**
[Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/) til spørgsmål, [issues](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose) til fejl og en [privat sikkerhedsmeddelelse](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new) til sikkerhedsproblemer. Se **[Rapportering af fejl](Reporting-Bugs-and-Security-da)**.

**Kan jeg bidrage eller ønske en funktion?**
Ja — opret en [funktionsanmodning](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose). Erfaringer fra virkeligheden med **genopretning efter fejl** er særligt værdifulde: hvilken fejlkode, og hvad der skete.
