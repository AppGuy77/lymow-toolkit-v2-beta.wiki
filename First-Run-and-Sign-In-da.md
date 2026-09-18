🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Første start og login

Der er **to forskellige logins**, og at blande dem sammen er den mest almindelige forvirring ved første start:

1. **En adgangskode til dashboardet** — den finder du selv på ved første start. Den beskytter Toolkittets egen webside, fordi siden kan nås fra dit netværk.
2. **Din Lymow-konto** — samme e-mail og adgangskode (eller Google- eller Apple-konto), som du bruger i den officielle Lymow-app. Det er den, der lader Toolkittet se og styre din plæneklipper.

## Trin 1 — Åbn dashboardet

| Hvor du installerede det | Adresse |
|---|---|
| Windows | `http://localhost:8787` (eller genvejen på skrivebordet) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, eller det link, `install.sh` udskrev |
| Docker | `http://localhost:8787` |
| Home Assistant | **Åbn web-UI** på add-on'ets side |

Fra en telefon eller en anden computer bruger du `http://<that-computer's-IP>:8787`.

## Trin 2 — Sæt din adgangskode til dashboardet

Ved første start beder det dig om at oprette en adgangskode. Vælg en **stærk** en — det er det eneste, der står mellem din plæneklipper og enhver anden, der kan nå den adresse, og det er også det, der beskytter linket til adgang hjemmefra, hvis du slår det til senere.

Du forbliver logget ind i den browser bagefter; du skal ikke skrive den hele tiden.

**Sådan gemmes den.** Din adgangskode gemmes aldrig som tekst. Den køres gennem 600.000 runder PBKDF2-HMAC-SHA256 med et tilfældigt salt, og kun resultatet gemmes — på din egen maskine, i en fil, installationsprogrammet aldrig sender med. Opgraderer du fra en ældre version, virker din eksisterende adgangskode stadig; den sikres automatisk igen, næste gang du logger ind.

**Spærring ved forkert adgangskode.** Fem mislykkede forsøg spærrer den enhed i 15 minutter, og login-skærmen tæller ned, hvor mange forsøg du har tilbage. Det er **per enhed**, med vilje: hvis nogen begynder at gætte på dit link til adgang hjemmefra, bliver de spærret, mens du stadig kan logge ind normalt hjemmefra. Spærringen overlever en genstart af Toolkittet, så den kan ikke ryddes ved at slukke og tænde.

**Glemt den?** Brug *Glemt adgangskode?* på login-skærmen — se [Fejlfinding](Troubleshooting-da). Det rydder dashboard-adgangskoden og logger Toolkittet ud af din Lymow-konto, så en fremmed ikke kan nå din plæneklipper med bare en ny adgangskode.

## Trin 3 — Log ind med din Lymow-konto

Vælg din **region**, og log ind. Regionen skal matche den, din Lymow-konto blev oprettet i:

- **US**
- **Europa**
- **Sydney**
- **Hongkong**

> **Dukker plæneklipperen ikke op?** Ni ud af ti gange er det den forkerte region. Brug **Log ud** i
> toppen, og log ind igen med en anden.

### E-mail og adgangskode

Virker overalt uden ekstra trin. Den enkleste mulighed, især på en server uden skærm.

### Log ind med Google

Understøttes på Windows, macOS, Linux, Docker og Home Assistant-add-on'et. Hvordan det fuldføres, afhænger af, hvor du sidder:

- **Ved den computer, der kører Toolkittet** — et login-vindue åbner, du vælger din Google-konto, og det fuldføres af sig selv. Vinduet kan **lukke af sig selv** i det øjeblik, Google giver kontrollen tilbage; det er normalt. Gå tilbage til Toolkit-fanen, så er du logget ind.
- **Når du kigger fra din telefon eller en anden computer** — login-browseren kører **på Toolkit-computeren** og streames ind i dashboardet. To ting, du kan forvente:
  - Din telefons **adgangskodeadministrator udfylder ikke automatisk**, fordi browseren ikke er på din telefon. Hav din Google-adgangskode klar til at skrive én gang.
  - Alt andet fuldføres af sig selv — intet at kopiere eller indsætte.

### Log ind med Apple *(v2.5)*

Til Lymow-app-konti, der er Apple-konti. Det virker alle de steder, hvor login med Google virker — Windows, macOS, Linux, Docker og Home Assistant-add-on'et — og fuldføres på samme måde:

- **Ved den computer, der kører Toolkittet** — Apples login-side åbner i din egen browser. Indtast e-mailadressen og adgangskoden til din Apple-konto og derefter den 6-cifrede kode, Apple viser på din iPhone, iPad eller Mac. Apples egen mulighed **Log ind med iPhone** er også tilgængelig her.
- **Når du kigger fra din telefon eller en anden computer** — login-siden kører **på Toolkit-computeren** og streames ind i dashboardet. Log ind med e-mailadressen og adgangskoden til din Apple-konto og den 6-cifrede kode; **Log ind med iPhone tilbydes ikke dér**, fordi den mulighed kræver, at browseren er den enhed, der står ved siden af din iPhone, og det er denne ikke. Din telefons adgangskodeadministrator udfylder heller ikke automatisk — hav adgangskoden klar til at skrive én gang.

### Forbliv logget ind *(v1.49)*

Dit Lymow-login har en levetid, der er sat af Lymows egen sky — cirka en måned — og intet i Toolkittet kan forlænge den. Når den udløber, siger Toolkittet **„Dit token er udløbet, log venligst ind igen.“** og viser denne skærm igen med din e-mail og region allerede udfyldt. Din plæneklipper, dens kort, dine zoner og alle indstillinger er urørte, og dit gemte link til adgang hjemmefra virker stadig, så du kan logge ind, hvor du end er.

Vil du undgå, at det overhovedet sker, så sæt flueben ved **Forbliv logget ind**, før du logger ind. Toolkittet logger derefter selv ind igen fremover. For at gøre det gemmer det din Lymow-adgangskode på den computer, så det beder dig først om at bekræfte og fortæller, hvad der beskytter den dér:

- **Windows og macOS** overlader den til styresystemets egen beskyttelse.
- **Alt andet, inklusive alle Raspberry Pi'er**, binder den til maskinens egen hardware — et kopieret SD-kort, en kopieret mappe eller en sikkerhedskopi åbner intet på en anden maskine.

Det er slået fra som standard. Fjern fluebenet, næste gang du logger ind, eller brug **Log ud** for at fjerne den gemte adgangskode. **Google- og Apple-konti kan ikke bruge det** — der er ingen adgangskode at gemme, så Google og Apple spørger igen cirka en gang om måneden.

Alt, hvad en person med fuld adgang til den computer kan læse, kan de læse, mens den kører; det gælder for enhver app, der selv logger ind, inklusive den officielle Lymow-app. Det, dette forhindrer, er, at en kopi af dine filer kan bruges et andet sted.

Detaljer for hver platform findes i installationsvejledningerne: **[Windows](Install-Windows-da)** · **[macOS](Install-macOS-da)** · **[Linux](Install-Linux-da)** · **[Docker](Install-Docker-da)** · **[Home Assistant](Install-Home-Assistant-da)**.

## Trin 4 — Vælg din plæneklipper

Har din konto kun **én** plæneklipper, tilslutter Toolkittet automatisk til den. Med flere end én vælger du den i toppen — og næste gang åbner det på **den plæneklipper, du sidst brugte**.

> **Sikkerhed med flere plæneklippere:** når du skifter plæneklipper, viser Toolkittet *„Indlæser denne plæneklippers
> aktuelle kort…“*, indtil den plæneklippers eget livekort er ankommet. Det er med vilje — det gør det
> umuligt at sende en kommando mod den forkerte plæneklippers kort, hvilket kunne få en robot til at miste
> sin position.

## Trin 5 — Lad det varme op

**Kalender** og kortet **Friskhed** læser din *rigtige* klippehistorik fra Lymow-skyen, side for side, plus detaljerne for hver enkelt klipning. Toolkittet begynder at varme begge op, i det øjeblik du tilslutter, så de er som regel klar, når du åbner dem — men ved første åbning, eller over en langsom forbindelse, må du regne med en kort ventetid. Derefter er det cachet, og lader du Toolkittet køre, holdes det varmt.

## Trin 6 — Sæt det op til rigtig brug

En fornuftig første runde:

1. **[Indstillinger](Settings-Tab-da)** → vælg dine enheder (Imperial/Metrisk), derefter **Tidszone** (sit eget afsnit) — sæt den til den zone, **plæneklipperen** står i. Den styrer alle tidspunkter, Toolkittet viser, og alle tidspunkter, det handler på: logs, klippekalenderen, tidsplaner, natlys og automatiske opdateringer.
2. **[Indstillinger](Settings-Tab-da)** → slå de **[sikkerhedsvagter](Safety-Guards-and-Auto-Recovery-da)** til, du vil have. Det er den funktion, de fleste installerer Toolkittet for.
3. **[Oversigt](Overview-Tab-da)** → åbn **Klippeindstillinger**, og tjek dine **[klippeindstillinger](Cutting-Settings-Explained-da)**.
4. **[Kalender](Calendar-and-Scheduling-da)** → opret en tidsplan.
5. **[Fjernadgang og din telefon](Remote-Access-and-Phone-da)** → scan QR-koden, og føj den til din hjemmeskærm.

## Den ene regel, du skal huske

**Toolkittet virker kun, mens det kører.** Tidsplaner, automatisk sikkerhedspause og genopretning efter fejl, varmekortene og opsamling af historik sker alt sammen på *din computer*, ikke på plæneklipperen. Browserfanen behøver **ikke** at være åben — men programmet skal køre. På Windows og Linux sætter installationsprogrammerne det op som en baggrundstjeneste, der altid kører; på macOS lader du `./lymow` køre; med Docker og Home Assistant klarer containeren det.

## Sidder du fast?

**[Fejlfinding](Troubleshooting-da)** dækker „kan ikke nå siden“, forkert region, plæneklipper ikke på listen og beskeden „en anden app bruger denne konto“.


## Totrinsbekræftelse ved første start

Skærmen **Opret en app-adgangskode** har en kontakt **Slå totrinsbekræftelse til** (v1.51.0). Slå den til, så kører QR-opsætningen til din autentificeringsapp lige efter, at du har sat adgangskoden — se **[Totrinsbekræftelse](Two-Factor-Authentication-da)** for den fulde vejledning, inklusive gendannelseskoder.
