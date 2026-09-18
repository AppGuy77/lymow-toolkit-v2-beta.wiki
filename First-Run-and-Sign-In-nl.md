🌐 [🇬🇧 English](First-Run-and-Sign-In) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Eerste keer starten en inloggen

Er zijn **twee aparte logins**, en die door elkaar halen is de meest voorkomende verwarring bij de eerste start:

1. **Een dashboardwachtwoord** — dit verzin je zelf bij de eerste start. Het beschermt de eigen
   webpagina van de Toolkit, omdat die pagina vanaf je netwerk bereikbaar is.
2. **Je Lymow-account** — hetzelfde e-mailadres en wachtwoord (of Google- of Apple-account) dat je in de
   officiële Lymow-app gebruikt. Hiermee kan de Toolkit je maaier zien en besturen.

## Stap 1 — Open het dashboard

| Waar je het hebt geïnstalleerd | Adres |
|---|---|
| Windows | `http://localhost:8787` (of de snelkoppeling op het bureaublad) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787`, of de link die `install.sh` heeft afgedrukt |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** op de pagina van de add-on |

Vanaf een telefoon of een andere computer gebruik je `http://<that-computer's-IP>:8787`.

## Stap 2 — Stel je dashboardwachtwoord in

Bij de eerste start vraagt het je om een wachtwoord aan te maken. Kies een **sterk** wachtwoord — dit is het enige
dat tussen je maaier en iedereen die dat adres kan bereiken staat, en het is ook wat de
link voor buitenshuis beschermt als je die later aanzet.

Daarna blijf je in die browser ingelogd; je hoeft het niet steeds opnieuw in te typen.

**Hoe het wordt opgeslagen.** Je wachtwoord wordt nooit als tekst opgeslagen. Het gaat door 600.000 rondes
PBKDF2-HMAC-SHA256 met een willekeurige salt, en alleen dat resultaat wordt bewaard — op je eigen computer, in een bestand
dat het installatieprogramma nooit meelevert. Bij een upgrade vanaf een oudere versie blijft je bestaande wachtwoord werken; het wordt
automatisch opnieuw beveiligd zodra je de volgende keer inlogt.

**Blokkering bij een verkeerd wachtwoord.** Na vijf mislukte pogingen wordt dat apparaat 15 minuten geblokkeerd, en het inlogscherm
telt af hoeveel pogingen je nog hebt. Dit is bewust **per apparaat**: als iemand begint te
gokken op je link voor buitenshuis, wordt diegene geblokkeerd terwijl jij thuis nog gewoon kunt inloggen.
De blokkering overleeft een herstart van de Toolkit, dus uit- en aanzetten wist hem niet.

**Vergeten?** Gebruik *Wachtwoord vergeten?* op het inlogscherm — zie [Problemen oplossen](Troubleshooting-nl).
Dit wist het dashboardwachtwoord en logt de Toolkit uit bij je Lymow-account, zodat een vreemde niet
met alleen een nieuw wachtwoord bij je maaier kan.

## Stap 3 — Log in met je Lymow-account

Kies je **regio** en log in. De regio moet overeenkomen met de regio waarin je Lymow-account is
aangemaakt:

- **VS**
- **Europa**
- **Sydney**
- **Hongkong**

> **Zie je je maaier niet?** Negen van de tien keer is het de verkeerde regio. Gebruik **Uitloggen** in
> de kopbalk en log opnieuw in met een andere regio.

### E-mailadres en wachtwoord

Werkt overal, zonder extra stappen. De eenvoudigste optie, zeker op een server zonder scherm.

### Inloggen met Google

Wordt ondersteund op Windows, macOS, Linux, Docker en de Home Assistant-add-on. Hoe het wordt afgerond
hangt af van waar je zit:

- **Aan de computer waarop de Toolkit draait** — er opent een inlogvenster, je kiest je Google-account
  en het rondt zichzelf af. Het venster kan **vanzelf sluiten** op het moment dat Google
  de controle teruggeeft; dat is normaal. Ga terug naar het tabblad van de Toolkit en je bent ingelogd.
- **Vanaf je telefoon of een andere computer** — de inlogbrowser draait **op de computer van de
  Toolkit** en wordt naar het dashboard gestreamd. Twee dingen om rekening mee te houden:
  - De **wachtwoordmanager van je telefoon vult niets automatisch in**, omdat de browser niet op je
    telefoon draait. Houd je Google-wachtwoord bij de hand om het één keer in te typen.
  - Al het andere rondt zichzelf af — niets om te kopiëren of te plakken.

### Log in met Apple *(v2.5)*

Voor Lymow-app-accounts die een Apple Account zijn. Het werkt overal waar inloggen met Google werkt — Windows,
macOS, Linux, Docker en de Home Assistant-add-on — en wordt op dezelfde manier afgerond:

- **Aan de computer waarop de Toolkit draait** — de inlogpagina van Apple opent in je eigen browser. Vul
  het e-mailadres en wachtwoord van je Apple Account in en daarna de 6-cijferige code die Apple op je
  iPhone, iPad of Mac toont. Apples eigen optie **Log in met iPhone** is hier ook beschikbaar.
- **Vanaf je telefoon of een andere computer** — de inlogpagina draait **op de computer van de
  Toolkit** en wordt naar het dashboard gestreamd. Log in met het e-mailadres en wachtwoord van je
  Apple Account en de 6-cijferige code; **Log in met iPhone wordt daar niet aangeboden**, want die
  optie vereist dat de browser het apparaat naast je iPhone is, en dat is deze niet. De
  wachtwoordmanager van je telefoon vult ook niets automatisch in — houd het wachtwoord bij de hand om
  het één keer in te typen.

### Ingelogd blijven *(v1.49)*

Je Lymow-login heeft een levensduur die door de cloud van Lymow zelf wordt bepaald — ongeveer een maand — en niets in de
Toolkit kan die verlengen. Als die verloopt, meldt de Toolkit **"Je token is verlopen, log opnieuw in."**
en laat dit scherm opnieuw zien, met je e-mailadres en regio al ingevuld. Je maaier,
zijn kaart, je zones en elke instelling blijven onaangetast, en je opgeslagen link voor buitenshuis blijft
werken, dus je kunt inloggen waar je ook bent.

Om dit helemaal te voorkomen, vink je **Ingelogd blijven** aan voordat je inlogt. De Toolkit logt
zichzelf vanaf dan weer in. Daarvoor slaat het je Lymow-wachtwoord op die computer op, dus het vraagt
eerst om je bevestiging en vertelt je wat het daar beschermt:

- **Windows en macOS** geven het aan de eigen beveiliging van het besturingssysteem.
- **Al het andere, inclusief elke Raspberry Pi**, koppelt het aan de hardware van die machine — een gekopieerde
  SD-kaart, een gekopieerde map of een back-up opent niets op een andere machine.

Het staat standaard uit. Haal het vinkje weg bij je volgende keer inloggen, of gebruik **Uitloggen**, om het opgeslagen
wachtwoord te verwijderen. **Google- en Apple-accounts kunnen het niet gebruiken** — er is geen wachtwoord om op te slaan, dus Google
en Apple vragen ongeveer eens per maand opnieuw.

Wat iemand met volledige toegang tot die computer kan lezen, kan diegene lezen terwijl het draait; dat
geldt voor elke app die zichzelf inlogt, inclusief de officiële Lymow-app. Wat dit tegenhoudt, is dat een kopie
van je bestanden ergens anders bruikbaar is.

De details per platform staan in elke installatiehandleiding: **[Windows](Install-Windows-nl)** ·
**[macOS](Install-macOS-nl)** · **[Linux](Install-Linux-nl)** · **[Docker](Install-Docker-nl)** ·
**[Home Assistant](Install-Home-Assistant-nl)**.

## Stap 4 — Kies je maaier

Als je account maar **één** maaier heeft, maakt de Toolkit er automatisch verbinding mee. Bij meer dan één
kies je hem in de kopbalk — en de volgende keer opent het met **de maaier die je het laatst gebruikte**.

> **Veiligheid bij meerdere maaiers:** als je van maaier wisselt, toont de Toolkit *"Huidige kaart van deze
> maaier laden…"* totdat de eigen livekaart van die maaier is binnengekomen. Dat is bewust — het maakt het
> onmogelijk om een opdracht te sturen tegen de kaart van de verkeerde maaier, waardoor een robot zijn
> positie zou kunnen kwijtraken.

## Stap 5 — Laat het opwarmen

De **Kalender** en de **Versheid**-kaart lezen je *echte* maaigeschiedenis uit de Lymow-cloud, pagina
voor pagina, plus de details per maaibeurt. De Toolkit begint beide op te warmen zodra je
verbinding maakt, dus ze zijn meestal klaar tegen de tijd dat je ze opent — maar bij een eerste keer openen, of via een
trage verbinding, kun je even een laadicoon verwachten. Daarna zit het in de cache, en zolang de Toolkit
blijft draaien, blijft het warm.

## Stap 6 — Maak het klaar voor echt gebruik

Een verstandige eerste ronde:

1. **[Instellingen](Settings-Tab-nl)** → stel je eenheden in (Imperiaal/Metrisch), daarna **Tijdzone** (een eigen
   sectie) — zet die op de zone waarin de **maaier** staat. Die bepaalt elke tijd die de Toolkit toont en
   elke tijd waarop het handelt: logboeken, de maaikalender, schema's, nachtlampjes en automatische updates.
2. **[Instellingen](Settings-Tab-nl)** → zet de **[veiligheidsbewaking](Safety-Guards-and-Auto-Recovery-nl)**
   aan die je wilt. Dit is de functie waarvoor de meeste mensen de Toolkit installeren.
3. **[Overzicht](Overview-Tab-nl)** → open **Maai-instellingen** en controleer je
   **[maai-instellingen](Cutting-Settings-Explained-nl)**.
4. **[Kalender](Calendar-and-Scheduling-nl)** → stel een schema in.
5. **[Toegang op afstand en je telefoon](Remote-Access-and-Phone-nl)** → scan de QR-code en voeg hem toe aan
   je beginscherm.

## De ene regel om te onthouden

**De Toolkit werkt alleen zolang hij draait.** Schema's, automatische veiligheidspauze en
foutherstel, de heatmaps en het vastleggen van de geschiedenis gebeuren allemaal op *jouw computer*, niet op de maaier.
Het browsertabblad hoeft **niet** open te staan — maar het programma moet wel draaien. Op
Windows en Linux zetten de installatieprogramma's dat op als een achtergrondservice die altijd aanstaat; op macOS
laat je `./lymow` draaien; bij Docker en Home Assistant regelt de container het.

## Kom je er niet uit?

**[Problemen oplossen](Troubleshooting-nl)** behandelt: pagina niet bereikbaar, verkeerde regio, maaier niet
in de lijst, en de melding "een andere app gebruikt dit account".


## Tweestapsverificatie bij de eerste start

Het scherm **Maak een app-wachtwoord** heeft een schakelaar **Tweestapsverificatie inschakelen** (v1.51.0). Zet die aan en de QR-instelling voor je authenticator-app start direct nadat je het wachtwoord hebt ingesteld — zie **[Tweestapsverificatie](Two-Factor-Authentication-nl)** voor de volledige handleiding, inclusief herstelcodes.
