🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt)

# 📜 Fanen Avancerede data

Alt det avancerede samlet ét sted, i sammenfoldelige sektioner. Intet her er nødvendigt for
den daglige klipning — men det er her, du kigger, når noget er gået galt, og det er det, der giver
en god fejlrapport.

## Klippehistorik og samlede totaler 🧰

Dine gennemførte klipninger og de løbende totaler: klippet areal, brugt tid, gennemførte klipninger.

**Hent den.** Afsnittet Klippehistorik har et **Eksportinterval** — I dag, Denne uge, Sidste 30 dage, Alle eller et brugerdefineret fra/til — med **📋 Copy · ⬇ CSV · ⬇ TXT**. Filen er inddelt i tre dele: dine **samlede totaler**, **hver klipning** i intervallet (dato, zoner, areal, %, tid og brugt batteri) og en **opdeling pr. zone**. Indstillingerne pr. zone er dine **nuværende** kortindstillinger, fordi plæneklipperen gemmer, hvilke zoner hver klipning klippede samt dens areal/tid/%, men ikke de indstillinger, den brugte på det tidspunkt. En stor **Alle**-eksport læser hele skyhistorikken, så den kan tage et øjeblik — knapperne viser en spinner og forbliver deaktiverede, indtil filen er klar, så ét tryk er nok.

## Live-diagnostik 🧰

- **Motor og knive** — kørsels- og knivproblemer, som plæneklipperen melder, i almindeligt sprog:
  overophedning, blokering/modstand, overstrøm, fastkørt, løft/hældning. Motortemperatur og strømforbrug
  er her også; høj strøm betyder, at motoren kæmper med noget.
- **Toolkit-computeren** — ledig plads på det drev, hvor Toolkits data ligger, live. Bliver rød under 2 GB:
  på Home Assistant er det grænsen, hvor add-on-opdateringer ikke længere tilbydes, og databasen kan fejle.
  Dette panel åbner stadig, når Home Assistants egen Lager-side ikke vil.
  Det fortæller også, når drevet er **skrivebeskyttet** (det gør Linux efter en diskfejl — drevet kan være ved at
  fejle): så kan intet gemmes, og kommandoer til plæneklipperen sendes stadig, men melder at der ikke blev gemt nogen sikkerhedskopi.
- **RTK / GPS** — fixkvalitet (Intet fix / Float / RTK fast) som Toolkittets dom ud fra robottens positioneringsflag og RTK-modtagerens egen friske måling (en note siger, hvilken der afgjorde det, når de er uenige), vandret præcision i meter, fulgte satellitter pr. bånd, signal-støj-forhold og alderen på korrektionsdata fra basen (lavere er friskere og bedre).
- **Netværk / mobilnet** — hvilken forbindelse plæneklipperen bruger, Wi-Fi-navn og -signal, LTE-signal, SIM-
  status.
- **„Alt“** — hver eneste værdi plæneklipperen sender, råt. Nyttigt, når nogen beder dig tjekke
  noget bestemt.

Hold musen over **?** ved siden af en værdi for at få en forklaring i almindeligt sprog på, hvad den betyder.

## 🔋 Batteri og opladning *(v1.46, ombygget i v1.49)*

Et batteri laver tre forskellige ting, og indtil v1.49 kunne denne log kun se den ene af dem. Den vidste,
om plæneklipperen ladede op, så **alt andet blev registreret som at stå på ladestationen** — inklusive
færdige klipninger. En tur, der brugte 63 % af batteriet over to timer, dukkede op som *„På ladestationen, ikke
opladning — 99 % → 36 %“*, og den trak tallet for parkeringsforbrug med sig.

Klipning, genopladning og det at stå på ladestationen er nu tre separate ting.

**Klipning** — én tur væk fra ladestationen, fra den forlader den til den kommer tilbage, inklusive turen hjem
og al fjernstyret kørsel. Den viser, hvad den tur kostede: batteri brugt per time, og **hvor meget græsplæne det
gav**, i dine egne enheder. Det sidste tal er det, du skal holde øje med over en sæson — hvis klippet græs per procent
batteri falder, er det sådan sløve knive, kraftig vækst eller en aldrende batteripakke viser sig, før de overrasker
dig.

**Genopladning** — én genopfyldning, fra den procent, plæneklipperen dokkede ved, op til fuld, på én linje. En
dokket Lymow lader ikke op til fuld og stopper: den falder et par procent, fylder sig selv op igen og
gentager det, ofte snesevis af gange om dagen. En rigtig genopfyldning er spredt over mange af de cyklusser, så de
sættes sammen igen — huller inklusive, fordi den tid er en del af, hvor længe det tog. En lille opladning på en
allerede fuld batteripakke tælles ikke som en genopladning.

**På ladestationen** — det langsomme forbrug, mens den holder parkeret, målt kun ud fra tid, der reelt er brugt parkeret.

Under dem bevares hele historikken over til- og frakobling præcis som før, for det er det, der
gør en opladningsfejl læsbar: enhver fejl, plæneklipperen meldte i det øjeblik, vises på dens række,
som gør *„fejl 51 igen“* til *„fejl 51 efter den havde ladet op i fyrre minutter“*.

Den åbner med et resumé i almindeligt sprog af det seneste døgn, for eksempel:

> Klipning brugte omkring 27 % af batteriet i timen over 2 kørsler. Genopladning tog omkring 1,2 time at lægge
> 63 % tilbage. Parkeret på ladestationen taber den omkring 3 % i timen. En fejl blev meldt to gange under opladning:
> Opladning ikke registreret.

Rækker, der er optaget **før v1.49**, står som de er og tælles ikke med i nogen af tallene — de kan ikke
sige, hvilken af de to de var, og at gætte ville lægge klipning tilbage i ladestationstallet. At slå
**Optag opladning** fra og til igen starter en ren log.

Én række per **ændring** af opladningstilstand, aldrig én per aflæsning, så en plæneklipper, der er parkeret i en uge, ikke
fylder filen op. Optagelse er slået til som standard: den læser data, plæneklipperen allerede sender, så den lægger ikke
noget til dit skyforbrug. Der er en kontakt til at stoppe nye rækker og en 🗑 til at rydde historikken.

## Hændelseslog 🧰

En tidsstemplet historik over alt, der havde betydning:

- Hver **sikkerhedspause, automatisk genoptagelse og gentagelse** — med stedet og de aflæsninger, der
  udløste den.
- Hver **fejl og advarsel, plæneklipperen melder, oversat til almindeligt sprog** — „Kniv-
  overstrøm“, „Plæneklipper sidder fast“, „Svagt RTK-signal“ og så videre.
- **Forbindelseshændelser** — tabte forbindelser, genforbindelser og kontokonflikt („en anden app
  bruger denne konto“).

**Den gemmes på disken**, så den overlever en genstart, en opdatering eller bare det at lukke browseren — den
log, du læser om morgenen, har stadig i nat i sig.

Du kan slå strømmen af fejl/advarsler til eller fra; **sikkerhedshandlinger logges altid**.
Forbigående koder, der flimrer under opstart (som „Location service init timeout“), logges
sparsomt, så de ikke oversvømmer listen.

**📋 Kopiér** griber hele loggen i ét tryk — det er det mest nyttige, du kan vedhæfte til
en [fejlrapport](Reporting-Bugs-and-Security-da).

## RTK-logfiler 🧰

Til at spore LoRa-radio- eller GPS-navigationsproblemer.

- En live-aflæsning af **bits pr. sekund** og **præcision** i sidehovedet.
- En valgfri **optager**, der logger GPS- og LoRa-data sammen, **én række per hjerteslag**. Den
  fortsætter med at optage **uden en browser åben**.
- Siden **v1.48.2** spørger Toolkit plæneklipperen **cirka hvert 2. sekund**, mens optagelse er slået til,
  i stedet for de sædvanlige 30, når ingen kigger — så hurtigt plæneklipperen vil svare. Det betyder noget:
  før viste loggen, hvor ofte *Toolkit* spurgte, snarere end hvor ofte *din plæneklipper*
  rapporterede, så en plæneklipper, der rapporterede hurtigt, så ud præcis som en, der rapporterede langsomt. **Den bruger
  mærkbart mere data, mens den er slået til — slå den fra, når du er færdig med at optage.**
- Sortér den, filtrér efter GPS eller LoRa, **📋 kopiér** den, eller **eksportér til CSV eller TXT** — downloadet matcher
  den fane, du er på.
- Hver række starter med **Plæneklipper** — hvilken maskine der lavede den, så logfiler fra flere maskiner forbliver
  identificerbare — efterfulgt af **Status**: hvad den plæneklipper lavede i det øjeblik (Klipper, På pause,
  Kører til ladestationen, Oplader, Fjernstyring og så videre). Status er den kontekst, resten af rækken har brug for. Et
  svagt fix, mens plæneklipperen står på ladestationen under tagudhænget, er normalt; de samme tal under
  **Klipning** er den fejl, du jagter. Begge kolonner er også med i CSV- og TXT-downloadene, med
  status skrevet ud i ord.
- Derefter måletidspunktet og målingerne: fixkvalitet som robottens eget flag (**Fix-kv.**) og som Toolkittets dom (**Fix** — flaget hævet af en frisk måling fra RTK-modtageren, den værdi præcisionsovervågningen bedømmer) side om side, præcision, korrektionsalder, LoRa-gennemløb pr. kanal, basestatus og fejlrate, **satellitter i alt og antal pr. bånd (L1/L2/L5)**, **signal-støj-forhold pr. bånd**, **radiointerferens (CW)** og **modtagerforstærkning (PAG)** pr. kanal, samt position.
- Logfiler, du optog **før v1.41.1**, viser også begge kolonner — status blev altid
  optaget, den blev bare ikke vist. Intet skal optages igen.

> I tvivl om, hvad en kolonne betyder? **📖 Ordliste** (ved siden af versionen i sidehovedet) definerer hver
> eneste af dem, forklarer hver forkortelse og redegør for alle 113 fejl- og advarselskoder på plæneklipperen.

Hvis din plæneklipper tilfældigt taber sin RTK-forbindelse og flakker rundt, så slå optageren til og lad den køre —
eksportér derefter tidsrummet omkring hændelsen. Se også den automatiske **droplog** i
**[RTK- og forbindelsesvarmekort](RTK-and-Link-Heat-Maps-da)**, som fanger drop af sig selv, uden at
du kigger.

## Telemetrihistorik og feltscannere 🧰

En løbende historik over plæneklipperens data plus researchværktøjer, der scanner live-dataene for nye eller
ukendte felter — det er sådan, Toolkit bliver ved med at vokse, efterhånden som plæneklipperens firmware ændrer sig.
**📋 Kopiér** griber hele scan-outputtet.

Det er observationsværktøjer, der kun læser. De er sikre at køre, og de ændrer ikke noget på
plæneklipperen.

## Hvad du skal sende med en fejlrapport

1. Din **version** (vist i sidehovedet).
2. Kopien af **Hændelseslog**, der dækker det tidspunkt, hvor det gik galt.
3. Hvad du forventede, kontra hvad der skete, og hvornår det skete.
4. Hvis det handler om RTK/forbindelse: en **RTK-logeksport**.

> ⚠️ **Før du indsætter noget offentligt:** disse eksporter kan indeholde dine **GPS-koordinater**,
> som er placeringen af din ejendom. Indsæt ikke rå kort- eller positionsdata i et offentligt
> problem. Se **[Rapportering af fejl og sikkerhedsproblemer](Reporting-Bugs-and-Security-da)**.
