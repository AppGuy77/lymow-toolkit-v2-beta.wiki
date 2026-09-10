🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · [🇱🇹 Lietuvių](Safety-Guards-and-Auto-Recovery-lt) · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Sikkerhedsvagter og automatisk genopretning

🧰 **Kun Toolkit.** Dette kører i baggrunden, holder øje med både plæneklipperens **status** og dens
**fejl- og advarselskoder** og griber automatisk ind — sætter klipningen på pause, når forholdene bliver
dårlige, og rydder fejl og genoptager, når det er de daglige falske alarmer.

Konfigurer det hele i **[Indstillinger](Settings-Tab-da)**. Hver indstilling har et **?**-hover, der forklarer den
i almindeligt sprog, og hver del kan slås til eller fra uafhængigt af de andre.

> ### ⚠️ Læs dette, før du stoler på noget af det
> - **Det virker kun, mens Toolkit kører.** Det er derfor den altid-tændte baggrunds-
>   tjeneste betyder noget. Toolkit slukket = ingen vagter.
> - **Det er ikke en erstatning for opsyn.** Intet her gør det sikkert at efterlade plæneklipperen
>   i nærheden af mennesker, kæledyr eller hænder. Se **[Sikkerhed og ansvarsfraskrivelse](Safety-and-Disclaimer-da)**.
> - **Plæneklipperens egen firmware har stadig det sidste ord.** Den vil nægte at køre, mens en reel
>   fare — som at blive løftet eller vippet — varer ved, uanset hvad Toolkit beder om. Det
>   er præcis, som det skal være.

---

## Hver fejl har sin egen genstartsindstilling

*(v1.46)* Under **Indstillinger → Advarsler og fejl** er de fejl og advarsler, plæneklipperen kan melde,
grupperet efter den del af maskinen, de kommer fra — **Kniv og klipning, Drev og hjul, Sidder fast /
spin / forhindringer, Ladestation / opladning / batteri, Navigation og rute, Sensorer og kamera, Interne**.
Åbn en kategori for at se, hvad hver fejl betyder, og vælg to ting: om Toolkit genstarter
klipningen for den, og **hvor mange gange**.

Det betyder, at et kofangerstød kan prøve igen et dusin gange, mens et dødt kamera slet ikke prøver igen. Før
v1.46 dækkede én kontakt og ét felt til „maks. antal genstartsforsøg“ alle fejl på én gang.

**En fejl, der er slået FRA, ignoreres ikke.** Plæneklipperen stopper stadig, du bliver stadig adviseret, og den
kommer stadig i Hændelsesloggen. Toolkit genstarter den bare ikke for dig — hvilket er præcis, som
plæneklipperen opfører sig, uden at Toolkit er installeret.

### Slået til som standard

De blokeringer og hængere, hvor genstart på stedet faktisk virker: **Klipper sidder fast (#21, #66), Kniv
blokeret (#45), Kofanger blokeret (#44), Hjulspin (#19, #84), Hjulspin i kanalen (#83), Forhindring i
kanal (#74, #75), Forhindring på kanten (#76, #77), Robotten frigør sig (W#24), Hjulspin (W#30), Kniv
sidder fast (W#32), Overstrøm i kniv (W#12)**, og plæneklipperens egen „sidder fast — frigør sig“-tilstand.

Alt andet er **fra**, indtil du slår det til.

### Fejl, der altid kræver dig

**Løftet, løft blokeret, usikkert fald, for kraftig hældning og uden for området.** Mens en af disse er aktiv,
sender Toolkit **slet intet** til plæneklipperen — den vil hverken rydde fejlen eller genstarte den.
Firmwaren stoppede af en grund, og en løftet plæneklipper, der genstarter, betyder knive, der kører, hvor hænder
er. De står ikke i kategorierne, fordi der ikke er noget at konfigurere.

### Sådan fungerer en genstart

Toolkit **rydder fejlen**, venter din **Vent før genstart**-nedtælling, sender **Genoptag** og
gentager op til den fejls eget antal, før den giver op og adviserer dig. Adviseringer navngiver den faktiske fejl —
f.eks. *„Kamerasignal tabt (#32)“*.

En genstart kan ikke tvinge en reel fejl væk. Hvis årsagen stadig er der, stopper plæneklipperen bare igen,
og det er det, antallet af forsøg er til for.

**Genoptagelsen bekræftes, den antages ikke** (v1.45.0). At sende kommandoen og melde succes er
ikke det samme som, at plæneklipperen bevæger sig — før v1.45.0 gjorde Toolkit det første, og efter et
hævet klippedæk kom kun cirka én plæneklipper ud af fire faktisk i gang igen. Den holder nu øje med
plæneklipperens egen status og **bliver ved med at sende igen, indtil plæneklipperen virkelig arbejder**, og registrerer derefter
resultatet i hændelsesloggen: **`resume_confirmed`** med det antal forsøg, det tog, eller
**`resume_not_confirmed`** med den tilstand, plæneklipperen sidder fast i. Hvis din plæneklipper ikke genstarter,
er det den anden post, du skal kigge efter — og værd at tage med, hvis du rapporterer det.

### Hvad der flyttede i v1.46

Disse havde deres egne felter og er nu indstillingen på deres egen fejls række. Dine eksisterende valg
blev overført.

| Før | Nu |
|---|---|
| Medtag knivadvarsler i overvågning | Rækkerne W#11 / W#12 / W#13 / W#32 under **Kniv og klipning** |
| Ryd kofangerblokering automatisk (E44) + Maks. antal E44-rydningsforsøg | Rækken **Kofanger blokeret (#44)** under Forhindringer og kofanger |
| Maks. antal genstartsforsøg (ét loft for alt) | Hver fejls eget antal |
| Ved lavt batteri (#31): kør til ladestationen | Rækken **Lavt batteri (#31)** — den kører tilbage for at lade, så den har intet antal forsøg |

**Motor overophedet (#2)** og **Kniv overophedet (W#11)** blev prøvet igen ligesom alt andet før
v1.46 og venter nu på dig, medmindre du slår dem til.

### RTK-fejlgenopretning

Firmwarens egne RTK- og positionerings-**fejl** er nu almindelige rækker i fejllisten, under **RTK & positionering**, genstartet medmindre du udelukker dem — der er ikke længere en separat kontakt på Kort-fanen. Det særlige ved dem er uændret: et dårligt fix er en **tilstand, ikke en hændelse**, så at rydde et mens fixet stadig er dårligt får det bare til at dukke op igen. Toolkit venter derfor på, at fixet kommer tilbage og **bliver**, før hvert forsøg, og et tilbageholdt forsøg koster ingenting. Det er noget andet end præcisions- og forbindelsesvagterne nedenfor — de holder øje med den målte kvalitet og venter på, at den **retter sig**, uden at tælle.

## 🛟 Hæv klippedækket for at komme fri

En plæneklipper, der sidder fast i tungt græs, melder som regel en **knivblokering**; en, der har taget grunden på terrænet,
melder **sidder fast** eller **hjulspin**. I begge tilfælde er det normalt nok at hæve klippedækket
til at lade den køre fri.

Med dette slået til bliver genopretningen: **ryd fejlen → hæv klippedækket til dets højeste indstilling → genoptag**.
Den vender så tilbage til din normale højde, når plæneklipperen har klippet **rent** i den tid, du
indstiller — enhver ny fejl nulstiller det ur, så klippedækket aldrig sænkes direkte tilbage ned i det stykke,
der blokerede det.

| Indstilling | |
|---|---|
| **Hæv klippedækket for at komme fri** | Til/fra — **fra som standard**, da det ændrer klippehøjden på din græsplæne |
| **Forsøg på at hæve klippedækket** | 1–5, standard **2** |
| **Tilbage til normal højde efter** | Sekunders ren klipning, standard **90** |

- Bruges **kun** til blokerings-/fastkørt-/spin-fejl. En kofanger-, batteri-, GPS- eller kamerafejl hæver aldrig
  klippedækket — et højere klippedæk løser ingen af dem.
- **Loft med vilje.** Når dine forsøg er brugt op, stopper Toolkit, lader plæneklipperen stå på pause og
  adviserer dig. En kniv, der virkelig er blokeret, eller en plæneklipper, der virkelig sidder fast selv ved maksimal højde, må
  ikke prøves igen i det uendelige.
- Højden **sættes altid tilbage** — også hvis klipningen slutter, du annullerer, eller Toolkit genstarter
  midt i en redning. Den efterlades aldrig hævet.
- Hver hævning og tilbagevenden lander i **Hændelsesloggen** med højderne og forsøgsnummeret.

## Knivmodstand — blokering, fastkørt, overstrøm, overophedning

Fanger en kniv, der kæmper eller er stoppet, **selv når plæneklipperen stadig melder, at den „Klipper“**.
Den sætter plæneklipperen på pause og genopretter med de samme indstillinger som ovenfor.

Det er den, der redder en knivmotor fra at koge sig selv i vådt, tykt græs.

## Kofangerblokering (fejl 44 / „E44“)

Den mest almindelige **falske alarm** på disse maskiner. Når den er slået til, **rydder Toolkit den og
genoptager**, med nyt forsøg hvert par sekunder — du bestemmer hvor mange forsøg, eller ubegrænset.

Siden v1.45.0 venter den først **Vent før genstart (sekunder)** ud, ligesom alle andre fejl. Den
plejede at rydde med det samme, uanset hvad du havde sat der, hvilket fik indstillingen til at se defekt ud.

## Sidder fast / modstand („Frigør sig“)

»Sidder fast – slipper fri« er plæneklipperens **egen manøvre**: den er kørt ind i noget, bakker, drejer og prøver igen — som regel fri inden for få sekunder. **Stop plæneklipperen, når den møder modstand** giver den først **30 sekunder** til at arbejde sig fri, som den officielle app gør, og sætter den kun på pause, hvis den stadig sidder fast derefter. Alle versioner før v2.2.3 satte den på pause i samme øjeblik, den tilstand dukkede op. En kniv-blokeringskode (en fastklemt kniv) håndteres stadig straks. Om den genstartes bagefter, afgøres af rækken »Plæneklipper sidder fast – prøver at slippe fri« under Fastkørt, glider & forhindringer.

Hændelsesloggen registrerer det øjeblik, det begynder: **Plæneklipperen mødte modstand — den får lov at slippe fri selv**. Ser du det flere gange om dagen på ét sted, har det sted en forhindring eller en kant, som plæneklipperen bliver ved med at hænge i.

## 🛰 RTK-præcisionsvagt

Sætter klipningen på pause, når **positionskvaliteten forringes** — dårligt udsyn til himlen, driftende fix — og genoptager,
når den genopretter sig, så den ikke klipper, mens den er usikker på, hvor den er.

Værnet virker af sig selv: intet i Indstillinger behøver at være slået til. Du vælger udløserne:

- en **„dårligere end“-præcisions**skyder
- **pause ved Float**-fix (plæneklipperens Float-måling, cirka 40 cm)
- **pause ved Intet fix** (slet intet satellitfix, eller kun almindelig GPS med meters præcision). Bedømt ud fra to målinger: robottens positioneringsflag og RTK-modtagerens egen status, som overvågningen spørger om med få sekunders mellemrum — en frisk Fast- eller Float-måling fra modtageren tæller som fix, fordi flaget alene viser Kun GPS i 5 til 30 sekunder efter hver afgang fra ladestationen, mens modtageren bliver på Fast med centimeterpræcision (v2.2.2)

De to ekstra regler er nedtonede, indtil selve værnet er slået til — en indstilling kan aldrig slås til uden den
kontakt, den kræver, og et tryk på en nedtonet indstilling nævner den kontakt. Vinduet viser live, hvad værnet ser og
ville gøre, hver pause bekræftes af plæneklipperens egen Pause-tilstand, og en pause, som værnet holdt tilbage (inden
for undtagelsesradius, under docking) eller ikke kunne bekræfte, skrives i hændelsesloggen.

Tærskler kan sættes **per zone eller kanal** — strenge ved en vej, løse på den åbne mark —
med en **friradius omkring ladestationen**, hvor kontrollen springes over (fixet er normalt dårligt
lige ved ladestationen, og uden friradiussen kunne plæneklipperen aldrig køre af sted). Se
**[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**.

Hver pause og genoptagelse **logges med stedet og præcisionen** på det tidspunkt.

## 📡 RTK-forbindelsesvagt

En **separat, uafhængig** vagt, der sætter klipningen på pause i det øjeblik, **radioforbindelsen mellem
RTK-basen og plæneklipperen falder bort**.

Det er den fejltilstand, hvor en plæneklipper holder op med at modtage korrektioner og **driver uden for området**,
og det er et andet problem end et dårligt satellitfix — og derfor er det en anden vagt.

- Den **sætter på pause på stedet**, venter og **genoptager automatisk**, når forbindelsen er stabilt tilbage.
- Den vil bevidst **ikke køre til ladestationen automatisk**, fordi det også kræver forbindelsen at dokke.
- Valgfrit: *sæt også på pause, når forbindelsen kun er svag*, ikke kun helt væk.
- **Per zone og per kanal:** LoRa-dødzoner følger terrænet, og i mange af dem klarer plæneklipperen sig
  fint på sit kamera — så hver zone eller kanal kan sættes til **pause som normalt**, **kun ved
  et fuldt bortfald** (ignorér en svag forbindelse der) eller **aldrig pause her**. Strengest vinder, hvor de
  overlapper, og en per-zone-indstilling kan aldrig være andet end løsere end din globale.
- **Spring over nær ladestationen:** en ladestation i en garage eller lade er en permanent dødzone; du kan bede
  vagten om at lade plæneklipperen være inden for en fastsat afstand af den, så den holder op med at strande netop det
  ene sted, den skal kunne køre ud fra.

Begge sættes i kortets 📡 **Forbindelsesvarmekort ⚙️** — se
**[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**.

Kør den sammen med præcisionsvagten, hver for sig, eller ingen af dem — de samarbejder, så de aldrig
kæmper mod hinanden om, hvornår der skal genoptages. Hver pause og genoptagelse logges med stedet og
forbindelsesværdierne.

## Lavt batteri (#31) → kør til ladestationen

En fejl om lavt batteri sender plæneklipperen til at **lade op og derefter genoptage automatisk**, i stedet for at lade den strande
et sted i haven.

---

## 🏠 Plæneklipperens egen „kør til ladestationen ved en fejl“

Din plæneklipper har sin **egen** indstilling, der sender den hjem i det øjeblik, den rammer en hvilken som helst fejl. Det er den samme
indstilling som i den officielle Lymow-app, og Toolkit viser og sætter den nu (**Indstillinger → Sikkerhed**),
så de to aldrig kan være uenige.

**Den tilsidesætter automatisk genoptagelse og vinder altid.** Plæneklipperen handler inden for sekunder efter en fejl, mens
automatisk genoptagelse bevidst venter (15 sekunder som standard), før den rydder og genoptager. Så med dette
slået til er det sædvanlige udfald en plæneklipper, der findes **opladende på ladestationen med en ufærdig klipning**, snarere end
en, der kom i gang igen af sig selv.

- Lad den være **slået til**, hvis du hellere vil have, at en plæneklipper i vanskeligheder parkerer sig selv sikkert hjemme.
- Slå den **fra**, hvis du vil have automatisk genoptagelse til at få den i gang igen, hvor den stoppede.

Fordi de to ikke kan virke samtidig, **slår det at aktivere Slå automatisk sikkerhedspause til dette fra på
plæneklipperen** — sender det faktisk og viser kontakten låst fra med begrundelsen. Før v1.45.0 sagde
Toolkit, at den havde gjort det, men sendte aldrig noget, så plæneklipperen blev ved med at køre hjem, mens
skærmen sagde noget andet.

Uanset hvad registrerer Toolkit overdragelsen i hændelsesloggen.

**Om den så sender plæneklipperen ud igen, er din beslutning, ikke Toolkits.** Fra v1.46.2 genoptages en
ufærdig klipning først efter opladning, når **Slå Genoplad og genoptag automatisk til** er slået til
(**Indstillinger → Genoplad automatisk**, gemt på plæneklipperen) — og den kører ud ved **dit** „Genoptag efter
opladning til“-niveau. Med den indstilling slået fra bliver klipningen parkeret, indtil du selv genoptager den.

**At sende til ladestationen er en instruktion.** Hvis du sender plæneklipperen hjem med Ladestation-knappen, bliver den hjemme selv
med Genoplad og genoptag automatisk slået til. Kun **Genoptag** eller det at starte en ny klipning sender den ud
igen. Før v1.46.2 kunne Toolkit selv bringe den ud igen, når den havde ladet op — også
når du bevidst havde sendt den til ladestationen for at få den ud af regnen.

## 📡 Svagt RTK-signal (#15)

Svagt RTK-signal er en **tilstand, ikke en engangshændelse**. At rydde fejlen, mens signalet stadig er
svagt, rejser den bare igen, så fra v1.46.2 **venter genopretningen på, at fixet kommer tilbage og bliver
tilbage**, før den rydder. Forsøg, der holdes tilbage under ventetiden, **tæller ikke mod din forsøgsgrænse**, så en
plæneklipper, der mister sit fix under et træ i et par minutter, ikke afskrives efter tre forsøg.

Dens kontakt og antal forsøg findes sammen med de andre RTK-kontroller, i **Præcisionsvarmekort** på Kortet — ikke
i listen Advarsler og fejl.

## Hvad der logges

Hver sikkerhedspause, automatisk genoptagelse og gentagelse går til **Hændelsesloggen** i
**[Avancerede data](Advanced-Data-Tab-da)**, med et tidsstempel, stedet og de aflæsninger, der
udløste den. Sikkerhedshandlinger logges **altid**, også hvis du har slået den generelle
strøm af fejl/advarsler fra.

**Loggen gemmes på disken.** Den overlever genstarter, opdateringer og at lukke browseren — så „hvad gjorde
Toolkit kl. 3 om natten?“ er et spørgsmål, du faktisk kan besvare næste morgen.

**📋 Kopiér** på den log er det, du skal vedhæfte til en fejlrapport.

## Foreslået startkonfiguration

| Vagt | Foreslået |
|---|---|
| Automatisk rydning af kofangerblokering (E44) | **Til** — det er næsten altid en falsk alarm |
| Fejl-genstarter | Alt genstartes nu som standard — slå de fejl **fra**, du hellere selv vil se på, og hold de globale **Forsøg** beskedne (en håndfuld, ikke snesevis) |
| Knivmodstand | **Til** |
| RTK-præcisionsvagt | **Til**, løs globalt, streng på zoner nær veje eller afsatser |
| RTK-forbindelsesvagt | **Til**, hvis du nogensinde har oplevet, at plæneklipperen gik offline midt i en klipning — undtag så de bestemte dødzoner, du har bekræftet på forbindelsesvarmekortet |
| Lavt batteri → ladestation | **Til** |
| Hæv klippedækket for at komme fri | **Til**, hvis du klipper højt eller ujævnt terræn — 2 forsøg, 90 s tilbagevenden |

Start konservativt, og kig så på **Hændelsesloggen** efter en uge. Hvis en vagt sætter på pause
hele tiden, er vagten ikke problemet — den fortæller dig noget reelt om det sted.

---

## ⚠️ Hjælp med at gøre dette bedre

Fejlgenopretning har brug for **feedback fra den virkelige verden** — der er flere fejlkoder derude, end nogen
enkelt græsplæne nogensinde frembringer. Hvis din plæneklipper kaster en kode, og Toolkit håndterer den godt eller
håndterer den dårligt, så sig venligst til:

- **Hvilken kode** det var (Hændelsesloggen navngiver den)
- **Hvad der skete** — kom den sig, gik den i løkke, eller gav den op?
- **Hvad du forventede**

Slå det op i [Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/) eller åbn et
[issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose). Det er
virkelig sådan, genopretningslogikken bliver bedre.
