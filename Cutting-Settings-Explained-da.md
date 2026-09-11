🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · **🇩🇰 Dansk** · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Klippeindstillinger forklaret

Åbn **Klippeindstillinger** fra kortet på **[fanen Oversigt](Overview-Tab-da)**. Alt er
skydere (nemt på en telefon), med en **live-forhåndsvisning af klippevinklen**, der tegner klippestriberne på dine
zoner, mens du trækker.

Én **Gem alle indstillinger**-knap gemmer hele panelet, og dine valg **huskes** —
de springer ikke tilbage til gamle værdier, og de overlever en ny browser.

> **Intet her ændrer en klipning, der allerede er i gang.** *(v1.47.1)* Plæneklipperen gemmer disse
> indstillinger og bruger dem fra den **næste** klipning — sådan fungerer maskinen, ikke en Toolkit-
> begrænsning. Vil du prøve en anden indstilling på græs, du klipper lige nu: stop klipningen, gem, og
> start den igen. Tidligere versioner havde en **Anvend på plæneklipperen**-knap, der antydede andet; den er
> blevet fjernet sammen med opdelingen i „live“- og „kort“-indstillinger.

---

## 🔑 Den ene regel, der afgør, hvor en indstilling havner

> **Intet valgt → indstillingerne er GLOBALE, for alle zoner.**
> **Zoner valgt på kortet → kun de værdier, der ADSKILLER sig fra de globale, bliver de zoners
> tilpassede indstillinger.** Alt andet fortsætter med at følge de globale.

Det er den samme regel, som den officielle app bruger. Den dækker højde, hastighed, vinkel, mønster, krydsklipning,
afstand, kant og forhindringsindstillinger.

**Gemmer du globale indstillinger, mens nogle zoner er tilpasset, bliver du spurgt, hvad der skal ske** *(v1.51.7)*:
**Behold tilpasninger** — hver zone beholder kun de værdier, den har tilpasset; alle andre indstillinger på hver
zone følger den nye globale. **Overskriv zoner** — zonernes tilpassede indstillinger slettes på
plæneklipperen, så alle zoner bruger den globale, og en resultatboks viser, hvad plæneklipperen faktisk beholdt.

**Toolkit og den officielle app deler ét sæt indstillinger.** Begge læser og skriver den samme
globale konfiguration og de zonevise konfigurationer på plæneklipperen, og den seneste gemning vinder, pr. zone. En global værdi gemt
i Toolkit vises i appen; en global værdi ændret i appen opfanges af Toolkit, næste
gang plæneklipperen sender sit kort.

Zoner med forskellige indstillinger **klippes sammen i én kørsel** — hver zone bærer sine egne indstillinger
på plæneklipperen, så kørslen ikke skal deles op.

Zonevise indstillinger ✅ **gemmes på plæneklipperen**: baneafstand, mønster, krydsvinkel, klippe-
rækkefølge, kantrunder og -retning, runder langs forbudte zoner, forhindringsregistrering, kantfølgning, ydre
afladning, klippehøjde, klippehastighed og knivhastighed gemmes alle til den zone, du valgte. Zoner, du
ikke har tilpasset, følger dine globale indstillinger og ændres med dem. **Kortkonfigurationsscanning**
(Indstillinger → Avanceret) viser for hver zone, hvad den selv gemmer, og hvad den vil klippe med.

---

## Klippeindstillingerne ✅

Det er ægte plæneklipperindstillinger, så den officielle Lymow-app ser dem også. De bruges alle fra
din næste klipning.

| Indstilling | Bemærkninger |
|---|---|
| **Klippehøjde** | Klippedækkets højde. |
| **Klippehastighed** | Hvor hurtigt den kører, mens den klipper. |
| **Baneafstand** | **25 / 30 / 35 cm** — de værdier, plæneklipperen accepterer. |
| **Knivhastighed** | **Eco · Standard · Power · Turbo**, vist som fire knapper med din indstilling fremhævet *(v1.47.1)* — se nedenfor. |

**Kanalkørsel** ligger nederst i panelet under sin egen overskrift: **klippehøjde i kanal**,
**forhindringsregistrering i kanal** (standard **Smart**) og **hæv omnihjulene**. Disse konfigurerer
selve kanalerne, så de gælder for hele maskinen — de gælder, uanset om du har zoner
valgt eller ej. De gemmes af Toolkit og **anvendes igen ved hver klipnings start**, så de kan ikke
stille og roligt falde tilbage til plæneklipperens standardværdier.

### Knivhastighed er et niveau, ikke en rpm-værdi

Plæneklipperen accepterer **fire knivniveauer** — **Eco**, **Standard**, **Power** og **Turbo**. Siden
v1.47.1 er de fire knapper på tværs af panelet med den, du er indstillet til, fremhævet, så du kan
se din knivhastighed uden at åbne noget.

Toolkit viser med vilje kun navnene. Tidligere versioner tilbød et rpm-tal (3000–6000),
som plæneklipperen begrænsede til sit maksimum — hvilket betød, at kniven kørte på **Turbo hele tiden**
uanset hvad du indstillede. Det er rettet; hvis du indstillede en rpm-værdi i en gammel version, overføres den til
det tilsvarende niveau.

(Den **målte** rpm, kniven faktisk drejer med, er en separat, ægte aflæsning — den findes i
diagnostikken under **[Avancerede data](Advanced-Data-Tab-da)**.)

### Zonevis knivhastighed ✅

Du kan indstille et knivniveau **pr. zone**, og det gemmes på plæneklipperen sammen med zonens øvrige
indstillinger, klar til den næste klipning af den zone.

---

## Kortindstillingerne ✅ *(gemmes i kortet, når ingen zoner er valgt)*

Disse skrives ind i selve kortet, på samme omhyggelige måde som den officielle app gør det:

> **Plæneklipperen skal være inaktiv**, og **kun det, du har ændret, skrives** (læs-flet-skriv) — så
> gemning af én indstilling ikke ved et uheld kan nulstille de andre.

| Indstilling | Muligheder |
|---|---|
| **Klippevinkel** | **Optimeret** eller en fast vinkel 0–180° |
| **Krydsvinkel** | Den krydsende vinkel, Skakbræt bruger |
| **Farve på krydsklipning** | Den farve, kortet tegner den krydsende omgang med (v1.47) |
| **Gennemsigtighed for krydsklipning** | Hvor gennemsigtig den farve er, så du kan sammenligne de to omgange (v1.47) |
| **Baneafstand** | **25 / 30 / 35 cm** (de værdier, plæneklipperen accepterer) |
| **Klipperækkefølge** | **Midten først**, **Kanten først** eller **Kun midten** |
| **Kantrunder** | Antal kantrunder |
| **Kantretning** | **Med uret**, **Mod uret** eller **Tilfældig** |
| **Runder langs forbudte zoner** | Runder omkring forbudte områder |
| **Undvig forhindringer** | Til/fra |
| **Forhindringsregistrering på kanten** | Til/fra |
| **Kantfølgning** | **Præcis** eller **Forskydning** |
| **Ydre afladning** | Til/fra |

**Hver eneste af disse bekræftes på plæneklipperen, efter den er skrevet** — inklusive indstillinger sat til
deres „fra“- eller nulværdi. Det betyder noget: de blev tidligere stille og roligt droppet på vej til
plæneklipperen, så det at vælge „Kanten først“ (eller slå noget fra) så ud til at blive gemt, men blev aldrig
rigtigt anvendt. Hvis en skrivning ikke bekræftes, siger Toolkit det til dig i stedet for at hævde, at det lykkedes.

---

## 🎨 Klippemønster ✅

| Mønster | Hvad det gør |
|---|---|
| **Zigzag** | Den almindelige frem-og-tilbage. |
| **Skakbræt** | Krydsklipning / skakbræt — to krydsende omgange, i din valgte krydsvinkel. |
| **Adaptiv zigzag** | Zigzag, der tilpasser sig zonens form. |

Skakbrætmønstret sendes med den præcise kombination af indstillinger, plæneklipperen skal bruge for at lægge
begge krydsende omgange korrekt — verificeret på en rigtig maskine. Hvis Skakbræt aldrig så ud til
at virke for dig før, er det derfor.

### Se, hvad den krydsende omgang dækkede *(v1.47)*

En krydsklipning klipper den samme zone **to gange, i to retninger**. Begge blev tidligere tegnet i samme
grønne farve, så der var ingen måde at se, om den anden omgang havde sprunget en stribe over.

Den krydsende omgang tegnes nu i **sin egen farve** — orange som standard — oven på den første.
Steder, den endnu ikke har nået, vises stadig som klippet nedenunder, så et sprunget stykke er tydeligt, mens det
stadig er værd at gøre noget ved.

Både farven og **hvor gennemsigtig den er** ligger lige ved siden af afkrydsningsfeltet **Krydsklipning**, både her og
i panelet for flere omgange. Det er én indstilling: ændr den ét sted, og det andet følger med. Skru
gennemsigtigheden ned for at se den første omgang gennem den anden og sammenligne dem.

Begge farver bliver på kortet efter klipningen — gennem en fuldført klipning, en annulleret og en tur
tilbage til ladestationen. Når du starter en ny klipning, ryddes farven **kun for de zoner, den klipning faktisk klipper**;
alt andet forbliver, som du efterlod det. 🗑️-knappen rydder stadig alt for den plæneklipper.

> **Rettet i v1.47.1:** på v1.47.0 kunne denne farve dukke op på en klipning, der **ikke** var en krydsklipning —
> kortet tegnede grønt, mens plæneklipperen klippede, og farvede så en del af det orange bag maskinen. Det
> behandlede en almindelig omgangsovergang (fra midten til kantrunder eller videre til den næste
> zone) som starten på en krydsende omgang. Krydsfarven bruges nu kun, hvor zonen er
> faktisk indstillet til krydsklipning. Har du orange fra dette, rydder det sig selv, når du opdaterer — din
> dækning påvirkes ikke.

---

## ⧉ Klipning med flere omgange (indhentning) 🧰

Til højt eller tilgroet græs — klip de samme zoner flere gange i én kørsel, så græsset bringes
gradvist ned i stedet for at blive skalperet. Alle detaljer på siden **[fanen Oversigt](Overview-Tab-da)**.

**Hver omgang bærer sine egne tre indstillinger:**

| Pr. omgang | |
|---|---|
| **Klippehøjde** | hvor lavt den omgang går |
| **Klippehastighed** | langsommere klipper bedre i tykt græs og er mere skånsom mod knivmotoren |
| **Knivhastighed** | Eco / Standard / Power / Turbo for den omgang |
| **Baneafstand** | hvor langt fra hinanden den omgang lægger sine baner (25/30/35 cm) — kør bredere tidligt for at tage det grove, tættere på finishen |

Så en kørsel med to omgange kan kravle gennem den første omgang på Turbo og 4", og så afslutte hurtigere og mere stille
på 2". Dine normale indstillinger sættes automatisk tilbage, når kørslen slutter.

**Zoner større end én opladning virker.** Løber batteriet tør midt i en omgang, kører plæneklipperen til ladestationen,
lader op og afslutter selv den omgang (dens Genoplad og genoptag-adfærd) — kørslen holdes,
og den næste omgang sendes først, når den aktuelle omgang reelt slutter. Oversigten viser
„Omgang 1 af 2 på hold — lader op“, mens den venter. Er Genoplad og genoptag slået fra på plæneklipperen,
venter kørslen ved ladestationen, indtil du selv genoptager den uafsluttede omgang.

### Krydsklip en omgang

Indstil det **i selve panelet for flere omgange**, under Kant — sæt flueben ved **Tilføj en krydsklipning
(skakbræt)** og vælg:

- **Kun sidste omgang** — det sædvanlige valg. Almindelige omgange bringer græsset ned; den afsluttende omgang
  krydsklippes i din sluthøjde.
- **Kun første omgang**
- **Hver omgang**

Krydsvinklen indstilles også lige der. En krydsklipningsomgang skiftes automatisk til klippevinklen **Optimeret**,
fordi skakbrætmønstret kræver det på denne plæneklipper — en fast vinkel får den til at
klippe én omgang og køre til ladestationen. Dit normale mønster gendannes, når kørslen slutter.

**Klippevinkel for almindelige omgange** lader de omgange, der ikke krydser, bruge en fast vinkel, selv mens du
krydsklipper, og **Klip hver omgang i en anden vinkel** spreder omgangene ud *fra* din vinkel (ikke
fra 0°). Det felt er kun utilgængeligt, når der ikke er noget at dreje fra — en Optimeret vinkel uden
nogen krydsklipningsomgang.

## 🔄 Justér klippevinkel-forskydning — læg aldrig de samme striber to gange 🧰

Ved siden af **Klipning med flere omgange** på Kort-fanen finder du **Justér klippevinkel-forskydning**. Slå den til,
og plæneklipperen **forskyder sin klippevinkel en smule efter hver fuldført klipning**, så den aldrig klipper i samme
retning to gange i træk — resultatet bliver mere ensartet, og hjulspor er mindre sandsynlige.

Den fungerer **pr. zone, præcis som alle andre klippeindstillinger**: **vælg zoner** på kortet for kun at sætte den
for de zoner, eller **vælg ingenting** for at sætte **standarden for alle andre zoner**. En zone,
du har tilpasset, vinder altid over standarden.

- **Drej hver klipning med** — hvor mange grader hver klipning skal forskydes (**1–179°**). Vinklen går rundt ved 180°.
- En zone, der er sat til **Optimeret**, drejer ud fra den retning, plæneklipperen ville vælge, så selv
  zoner med automatisk vinkel varierer.
- **Skakbræt**- og **Adaptiv zigzag**-zoner røres ikke — de mønstre vælger deres egen
  retning.
- **Nulstil drejning** sætter hver berørt zone tilbage til dens oprindelige vinkel; drejningen fortsætter så derfra.

Den kører **i stedet for** en indhentning med flere omgange, ikke ved siden af. **[Planlæggeren](Calendar-and-Scheduling-da)**
har den samme idé for tilbagevendende klipninger: **Drej klippevinklen ved hver kørsel** lader dig nu vælge drejningen
pr. kørsel (1–179°) i stedet for faste 30°.

## Praktiske opskrifter

**„Mit græs voksede mig over hovedet.“**
Flere omgange, 3 omgange, højder, der trappes ned (f.eks. høj → mellem → din normale højde), sæt flueben ved
*Klip hver omgang i en anden vinkel*, Kant = *Kun sidste omgang*.

**„Jeg vil have striber, der ikke sliber et mønster ned i græsplænen.“**
Slå **Justér klippevinkel-forskydning** til på Kort-fanen, og vælg hvor mange grader hver klipning skal forskydes; eller brug til
planlagte klipninger **[planlæggerens](Calendar-and-Scheduling-da)** **Drej klippevinklen ved hver kørsel**
med den drejning, du vil have.

**„Én zone er grov, og én er et udstillingsstykke.“**
Vælg den grove zone → sæt en højere klippehøjde, Power-kniv, bredere afstand → Gem. Vælg
intet → sæt dine normale indstillinger som den globale standard → Gem (vælg **Behold tilpasninger**, når du
bliver spurgt). Begge zoner klippes i én kørsel, hver med sine egne indstillinger.

**„Den skalperer nær kanten.“**
Prøv **Kantfølgning: Forskydning** og færre kantrunder, og tjek klippehøjden i netop den
zone.

**„Skakbrætlooket vises ikke.“**
Mønster = **Skakbræt**, og sæt en **krydsvinkel**, der er tydeligt forskellig fra hovedklippe-
vinklen (45–90° imellem ser bedst ud).


## Et mønster, du aldrig har valgt, vises i forhåndsvisninger?

Plæneklipperen beholder sine indstillinger, indtil noget overskriver dem — så en krydsklipning, du opsatte for lang
tid siden (i Toolkit eller den officielle app), kan stadig være GEMT på plæneklipperen, selvom intet
i Toolkit vælger den. Siden v1.51.1 viser forhåndsvisningerne og mønsterfeltet den gemte
tilstand ærligt. Sådan rydder du den: fravælg alle zoner, åbn Klippeparametre, vælg **Zigzag**,
**Gem** — plæneklipperen overskrives, og hver forhåndsvisning bliver ren, permanent.
