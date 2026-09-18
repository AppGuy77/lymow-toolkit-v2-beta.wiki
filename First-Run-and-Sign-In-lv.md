🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](First-Run-and-Sign-In-lt) · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Pirmā palaišana un pierakstīšanās

Ir **divas atsevišķas pieteikšanās**, un to sajaukšana ir biežākais pirmās palaišanas pārpratums:

1. **Informācijas paneļa parole** — to izdomājat pirmajā palaišanā. Tā aizsargā paša Toolkit
   tīmekļa lapu, jo lapa ir sasniedzama no jūsu tīkla.
2. **Jūsu Lymow konts** — tas pats e-pasts un parole (vai Google vai Apple konts), ko lietojat
   oficiālajā Lymow lietotnē. Tas ļauj Toolkit redzēt un vadīt jūsu pļāvēju.

## 1. solis — atveriet informācijas paneli

| Kur instalējāt | Adrese |
|---|---|
| Windows | `http://localhost:8787` (vai darbvirsmas saīsne) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787` vai saite, ko izdrukāja `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** papildinājuma lapā |

No tālruņa vai cita datora lietojiet `http://<tā-datora-IP>:8787`.

## 2. solis — iestatiet informācijas paneļa paroli

Pirmajā palaišanā tas lūdz izveidot paroli. Izvēlieties **stipru** — tā ir vienīgā
lieta starp jūsu pļāvēju un jebkuru citu, kas var sasniegt šo adresi, un tā arī
aizsargā saiti piekļuvei no ārpus mājām, ja to vēlāk ieslēgsiet.

Pēc tam jūs šajā pārlūkprogrammā paliekat pierakstījies; parole nav jāraksta nepārtraukti.

**Kā tā tiek glabāta.** Jūsu parole nekad netiek saglabāta kā teksts. Tā tiek izlaista caur 600 000 PBKDF2-HMAC-SHA256
apļiem ar nejaušu sāli, un tiek paturēts tikai šis rezultāts — jūsu ierīcē, failā,
ko instalētājs nekad neizplata. Atjauninot no vecākas versijas, esošā parole turpina darboties; tā
tiek automātiski pārnodrošināta nākamajā pierakstīšanās reizē.

**Bloķēšana pēc nepareizas paroles.** Pieci neveiksmīgi mēģinājumi bloķē šo ierīci uz 15 minūtēm, un pierakstīšanās
ekrāns skaita atlikušos mēģinājumus. Tā ir **katrai ierīcei atsevišķi**, ar nolūku: ja kāds sāk
minēt jūsu saiti piekļuvei no ārpus mājām, viņš tiek bloķēts, bet jūs joprojām varat normāli pierakstīties no
mājām. Bloķēšana pārdzīvo Toolkit restartu, tāpēc to nevar notīrīt ar izslēgšanu un ieslēgšanu.

**Aizmirsāt to?** Lietojiet *Aizmirsāt paroli?* pierakstīšanās ekrānā — skatiet [Problēmu novēršana](Troubleshooting-lv).
Tas notīra informācijas paneļa paroli un izraksta Toolkit no jūsu Lymow konta, lai svešinieks nevarētu
piekļūt jūsu pļāvējam tikai ar jaunu paroli.

## 3. solis — pierakstieties ar savu Lymow kontu

Izvēlieties savu **reģionu** un pierakstieties. Reģionam jāsakrīt ar to, kurā tika izveidots jūsu Lymow
konts:

- **ASV**
- **Eiropa**
- **Sidneja**
- **Honkonga**

> **Pļāvējs neparādās?** Deviņos gadījumos no desmit vainīgs ir nepareizs reģions. Lietojiet **Izrakstīties**
> galvenē un pierakstieties vēlreiz ar citu reģionu.

### E-pasts un parole

Strādā visur bez papildu soļiem. Vienkāršākais variants, īpaši uz servera bez ekrāna.

### Pierakstīties ar Google

Atbalstīts uz Windows, macOS, Linux, Docker un Home Assistant papildinājumā. Kā tā pabeidzas,
atkarīgs no tā, kur jūs atrodaties:

- **Pie datora, kurā darbojas Toolkit** — atveras pierakstīšanās logs, jūs izvēlaties savu Google
  kontu, un tas pabeidzas pats. Logs var **aizvērties pats** brīdī, kad Google
  nodod vadību atpakaļ; tas ir normāli. Atgriezieties Toolkit cilnē, un jūs esat pierakstījies.
- **Skatoties no tālruņa vai cita datora** — pierakstīšanās pārlūkprogramma darbojas **Toolkit
  datorā** un tiek straumēta informācijas panelī. Divas lietas, ar ko rēķināties:
  - Jūsu tālruņa **paroļu pārvaldnieks automātiski neaizpildīs**, jo pārlūkprogramma nav jūsu
    tālrunī. Sagatavojiet savu Google paroli, lai to vienreiz ierakstītu.
  - Viss pārējais pabeidzas pats — nekas nav jākopē vai jāielīmē.

### Pierakstīties ar Apple *(v2.5)*

Paredzēts tiem Lymow lietotnes kontiem, kas ir Apple konti. Tā strādā visur, kur strādā Google pierakstīšanās — uz Windows,
macOS, Linux, Docker un Home Assistant papildinājumā — un noslēdzas tieši tāpat:

- **Pie datora, kurā darbojas Toolkit** — Apple pierakstīšanās lapa atveras jūsu pašu pārlūkprogrammā. Ievadiet
  sava Apple konta e-pasta adresi un paroli, pēc tam 6 ciparu kodu, ko Apple parāda jūsu iPhone, iPad vai
  Mac ierīcē. Šeit ir pieejama arī pašas Apple opcija **Pierakstīties ar iPhone**.
- **Skatoties no tālruņa vai cita datora** — pierakstīšanās lapa darbojas **Toolkit
  datorā** un tiek straumēta informācijas panelī. Pierakstieties ar sava Apple konta e-pasta adresi un paroli
  un 6 ciparu kodu; **opcija Pierakstīties ar iPhone tur netiek piedāvāta**, jo tai ir vajadzīgs, lai
  pārlūkprogramma būtu ierīcē blakus jūsu iPhone, bet šī tāda nav. Arī jūsu tālruņa paroļu pārvaldnieks
  automātiski neaizpildīs — sagatavojiet paroli, lai to vienreiz ierakstītu.

### Palikt pierakstītam *(v1.49)*

Jūsu Lymow pierakstīšanās derīguma termiņu nosaka pats Lymow mākonis — aptuveni mēnesi — un nekas
Toolkit to nevar pagarināt. Kad tas beidzas, Toolkit saka **„Jūsu pilnvara ir beigusies, lūdzu,
pierakstieties vēlreiz.”** un atkal parāda šo ekrānu ar jau aizpildītu e-pastu un reģionu. Jūsu pļāvējs,
tā karte, zonas un visi iestatījumi paliek neskarti, un saglabātā saite piekļuvei no ārpus mājām turpina
strādāt, tāpēc varat pierakstīties, lai kur atrastos.

Lai tas vispār nenotiktu, pirms pierakstīšanās atzīmējiet **Palikt pierakstītam**. Tad Toolkit turpmāk
pierakstās pats. Lai to darītu, tas saglabā jūsu Lymow paroli šajā datorā, tāpēc vispirms lūdz
apstiprinājumu un pasaka, kas to tur aizsargā:

- **Windows un macOS** nodod to operētājsistēmas pašas aizsardzībai.
- **Viss pārējais, ieskaitot katru Raspberry Pi**, piesaista to šīs ierīces aparatūrai — nokopēta
  SD karte, nokopēta mape vai rezerves kopija citā ierīcē neko neatver.

Pēc noklusējuma tas ir izslēgts. Noņemiet atzīmi nākamajā pierakstīšanās reizē vai lietojiet **Izrakstīties**, lai dzēstu saglabāto
paroli. **Google un Apple konti to nevar lietot** — nav paroles, ko saglabāt, tāpēc Google un
Apple jautā atkal aptuveni reizi mēnesī.

To, ko var izlasīt jebkurš ar pilnu piekļuvi šim datoram, viņš var izlasīt, kamēr tas darbojas; tas
attiecas uz jebkuru lietotni, kas pati pierakstās, ieskaitot oficiālo Lymow lietotni. Tas, ko šī aizsardzība novērš, ir jūsu failu
kopijas noderīgums kaut kur citur.

Platformu īpatnības ir katrā instalēšanas pamācībā: **[Windows](Install-Windows-lv)** ·
**[macOS](Install-macOS-lv)** · **[Linux](Install-Linux-lv)** · **[Docker](Install-Docker-lv)** ·
**[Home Assistant](Install-Home-Assistant-lv)**.

## 4. solis — izvēlieties savu pļāvēju

Ja jūsu kontā ir tikai **viens** pļāvējs, Toolkit ar to savienojas automātiski. Ja ir vairāki,
izvēlieties to galvenē — un nākamreiz tas atvērsies ar **pēdējo lietoto pļāvēju**.

> **Vairāku pļāvēju drošība:** kad pārslēdzat pļāvēju, Toolkit rāda *„Ielādē šī pļāvēja
> pašreizējo karti…”*, līdz ir pienākusi šī pļāvēja paša tiešā karte. Tas ir apzināti — tas padara
> neiespējamu nosūtīt komandu pret nepareizā pļāvēja karti, kas varētu likt robotam zaudēt
> savu pozīciju.

## 5. solis — ļaujiet tam iesilt

**Kalendārs** un **Svaiguma** karte nolasa jūsu *īsto* pļaušanas vēsturi no Lymow mākoņa, lapu
pa lapai, plus katras pļaušanas detaļas. Toolkit sāk iesildīt abus brīdī, kad
savienojaties, tāpēc parasti tie ir gatavi, kad tos atverat — bet pirmajā atvēršanā vai lēnā
savienojumā gaidiet īsu ielādes indikatoru. Pēc tam tas ir kešots, un, atstājot Toolkit
darbojamies, tas paliek silts.

## 6. solis — iestatiet to īstai lietošanai

Saprātīgs pirmais gājiens:

1. **[Iestatījumi](Settings-Tab-lv)** → iestatiet mērvienības (Imperiālās/Metriskās), pēc tam **Laika josla** (sava
   sadaļa) — iestatiet to uz joslu, kurā atrodas **pļāvējs**. Tā nosaka katru laiku, ko Toolkit rāda, un
   katru laiku, pēc kura tas rīkojas: žurnāli, pļaušanas kalendārs, grafiki, nakts gaismas un automātiskie atjauninājumi.
2. **[Iestatījumi](Settings-Tab-lv)** → ieslēdziet **[drošības aizsargus](Safety-Guards-and-Auto-Recovery-lv)**,
   kurus vēlaties. Šī ir funkcija, kuras dēļ lielākā daļa instalē Toolkit.
3. **[Pārskats](Overview-Tab-lv)** → atveriet **Pļaušanas iestatījumi** un pārbaudiet savus
   **[pļaušanas iestatījumus](Cutting-Settings-Explained-lv)**.
4. **[Kalendārs](Calendar-and-Scheduling-lv)** → izveidojiet grafiku.
5. **[Attālā piekļuve un jūsu tālrunis](Remote-Access-and-Phone-lv)** → noskenējiet QR un pievienojiet to
   sākuma ekrānam.

## Vienīgais noteikums, kas jāatceras

**Toolkit darbojas tikai tad, kamēr tas ir palaists.** Plānošana, drošības autopauze un kļūdu
atkopšana, karstuma kartes un vēstures ierakstīšana — viss notiek *jūsu datorā*, nevis pļāvējā.
Pārlūkprogrammas cilnei **nav** jāpaliek atvērtai — bet programmai ir jādarbojas. Uz
Windows un Linux instalētāji to iestata kā pastāvīgi ieslēgtu fona pakalpojumu; uz macOS
jūs atstājat `./lymow` darbojamies; ar Docker un Home Assistant par to gādā konteiners.

## Iestrēgāt?

**[Problēmu novēršana](Troubleshooting-lv)** aptver lapas nesasniedzamību, nepareizu reģionu, sarakstā neredzamu
pļāvēju un ziņojumu „šo kontu izmanto cita lietotne”.


## Divpakāpju autentifikācija pirmajā palaišanā

Ekrānā **Izveidot lietotnes paroli** ir slēdzis **Iespējot divpakāpju autentifikāciju** (v1.51.0). Pārslēdziet to, un QR iestatīšana jūsu autentifikatora lietotnei notiek uzreiz pēc paroles iestatīšanas — skatiet **[Divpakāpju autentifikācija](Two-Factor-Authentication-lv)** pilnai pamācībai, ieskaitot atkopšanas kodus.
