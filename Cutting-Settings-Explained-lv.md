🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Pļaušanas iestatījumi izskaidroti

Atveriet **Pļaušanas iestatījumi** no kartes **[Pārskata cilnē](Overview-Tab-lv)**. Viss ir
slīdņi (ērti telefonā), ar **reāllaika pļaušanas leņķa priekšskatījumu**, kas zīmē pļaušanas joslas uz jūsu
zonām, kamēr velkat.

Viena poga **Saglabāt visus iestatījumus** saglabā visu paneli, un jūsu izvēles tiek **atcerētas** —
tās neatlec atpakaļ uz vecajām vērtībām un pārdzīvo jaunu pārlūkprogrammu.

> **Nekas šeit nemaina jau notiekošu pļaušanu.** *(v1.47.1)* Pļāvējs saglabā šos
> iestatījumus un izmanto tos no **nākamās** pļaušanas — tā mašīna darbojas, tas nav Toolkit
> ierobežojums. Lai izmēģinātu citu iestatījumu uz zāles, ko pļaujat tagad: apturiet pļaušanu, saglabājiet un
> sāciet to no jauna. Agrākās versijās bija poga **Lietot pļāvējam**, kas norādīja citādi; tā ir
> noņemta, kopā ar sadalījumu „reāllaika” un „kartes” iestatījumos.

---

## 🔑 Vienīgais noteikums, kas izlemj, kur iestatījums nonāk

> **Nekas nav atlasīts → iestatījumi ir GLOBĀLI, visām zonām.**
> **Kartē atlasītas zonas → tikai tās vērtības, kas ATŠĶIRAS no globālajām, kļūst par šo zonu
> pielāgotajiem iestatījumiem.** Viss pārējais turpina sekot globālajiem.

Tas ir tas pats noteikums, ko izmanto oficiālā lietotne. Tas attiecas uz augstumu, ātrumu, leņķi, rakstu, šķērspļaušanu,
joslu attālumu, perimetru un šķēršļu iestatījumiem.

**Globālo iestatījumu saglabāšana, kamēr dažām zonām ir pielāgojumi, jautā, ko darīt** *(v1.51.7)*:
**Paturēt pielāgotos** — katra zona patur tikai tās vērtības, ko pielāgojāt; katrs cits iestatījums katrā
zonā seko jaunajam globālajam. **Pārrakstīt zonas** — zonu pielāgotie iestatījumi tiek dzēsti uz
pļāvēja, tā visas zonas izmanto globālos, un rezultātu lodziņš parāda, ko pļāvējs patiešām paturēja.

**Toolkit un oficiālā lietotne koplieto vienu iestatījumu kopumu.** Abi nolasa un ieraksta to pašu
globālo konfigurāciju un katras zonas konfigurācijas uz pļāvēja, un uzvar pēdējais saglabājums katrai zonai. Globālais iestatījums, kas saglabāts
Toolkit, parādās lietotnē; globālais iestatījums, kas mainīts lietotnē, tiek uztverts Toolkit nākamajā
reizē, kad pļāvējs nosūta savu karti.

Zonas ar atšķirīgiem iestatījumiem **pļauj kopā vienā gājienā** — katra zona nes savus iestatījumus
uz pļāvēja, tāpēc gājiens nav jāsadala.

Katras zonas iestatījumi tiek ✅ **glabāti uz pļāvēja**: joslu attālums, raksts, šķērspļaušanas leņķis, pļaušanas
secība, perimetra apļi un virziens, aizliegto zonu apļi, šķēršļu noteikšana, malas sekošana, izlāde ārpus
stacijas, pļaušanas augstums, pļaušanas ātrums un asmeņu ātrums — viss tiek saglabāts atlasītajā zonā. Zonas, ko
neesat pielāgojis, seko jūsu globālajiem iestatījumiem un mainās kopā ar tiem. **Kartes konfigurācijas skenēšana**
(Iestatījumi → Papildu) katrai zonai uzskaita, ko tā glabā pati un ar ko tā pļaus.

---

## Pļaušanas iestatījumi ✅

Šie ir īsti pļāvēja iestatījumi, tāpēc arī oficiālā Lymow lietotne tos redz. Tie visi tiek izmantoti no
jūsu nākamās pļaušanas.

| Iestatījums | Piezīmes |
|---|---|
| **Pļaušanas augstums** | Mehānisma augstums. |
| **Pļaušanas ātrums** | Cik ātri tas brauc, kamēr pļauj. |
| **Joslu attālums** | **25 / 30 / 35 cm** — vērtības, ko pļāvējs pieņem. |
| **Asmeņu ātrums** | **Eco · Standarta · Jaudīgs · Turbo**, parādīts kā četras pogas ar iezīmētu jūsu iestatījumu *(v1.47.1)* — skatiet zemāk. |

**Braukšana pa kanālu** atrodas paneļa apakšā zem sava virsraksta: **kanāla mehānisma augstums**,
**šķēršļu noteikšana kanālā** (noklusējums **Viedā**) un **omni riteņu pacelšana**. Tie konfigurē
pašus kanālus, tāpēc tie attiecas uz visu pļāvēju — tie darbojas neatkarīgi no tā, vai jums ir atlasītas zonas.
Tos saglabā rīkkopums un **atkārtoti lieto katrā pļaušanas sākumā**, tāpēc tie nevar klusi
atgriezties pie pļāvēja noklusējuma vērtībām.

### Asmeņu ātrums ir līmenis, nevis RPM

Pļāvējs pieņem **četrus asmeņu līmeņus** — **Eco**, **Standarta**, **Jaudīgs** un **Turbo**. Kopš
v1.47.1 tās ir četras pogas visā panelī ar iezīmētu to, uz kuru esat iestatījis, tā jūs varat
redzēt savu asmeņu ātrumu, neko neatverot.

Rīkkopums ar nolūku rāda tikai nosaukumus. Agrākās versijas piedāvāja RPM skaitli (3000–6000),
ko pļāvējs ierobežoja līdz savam maksimumam — tas nozīmē, ka asmens darbojās ar **Turbo visu laiku**
neatkarīgi no tā, ko iestatījāt. Tas ir novērsts; ja iestatījāt RPM vecajā versijā, tas tiek pārcelts uz
atbilstošo līmeni.

(**Izmērītais** RPM, ar kādu asmens patiešām griežas, ir atsevišķs, īsts nolasījums — tas ir
**[Papildu datu](Advanced-Data-Tab-lv)** diagnostikā.)

### Asmeņu ātrums katrai zonai ✅

Asmeņu līmeni var iestatīt **katrai zonai atsevišķi**, un tas tiek glabāts uz pļāvēja ar šīs zonas citiem
iestatījumiem, gatavs nākamajai šīs zonas pļaušanai.

---

## Kartes iestatījumi ✅ *(saglabāti kartē, kad nav atlasīta neviena zona)*

Tie tiek ierakstīti pašā kartē, tikpat rūpīgi, kā to dara oficiālā lietotne:

> **Pļāvējam ir jābūt dīkstāvē**, un **tiek ierakstīts tikai tas, ko mainījāt** (lasīt-sapludināt-rakstīt) — tāpēc
> viena iestatījuma saglabāšana nevar nejauši atiestatīt pārējos.

| Iestatījums | Iespējas |
|---|---|
| **Pļaušanas leņķis** | **Optimizēts** vai fiksēts leņķis 0–180° |
| **Šķērspļaušanas leņķis** | Šķērsojošais leņķis, ko izmanto šaha raksts |
| **Šķērspļaušanas krāsa** | Krāsa, ar kādu karte iekrāso šķērsojošo gājienu (v1.47) |
| **Šķērspļaušanas caurspīdīgums** | Cik caurspīdīga ir šī krāsa, lai varētu salīdzināt abus gājienus (v1.47) |
| **Joslu attālums** | **25 / 30 / 35 cm** (vērtības, ko pļāvējs pieņem) |
| **Pļaušanas secība** | **Vispirms vidus**, **Vispirms perimetrs** vai **Tikai vidus** |
| **Perimetra apļi** | Cik malas apļu |
| **Perimetra virziens** | **Pulksteņrādītāja virzienā**, **Pretēji pulksteņrādītājam** vai **Nejaušs** |
| **Aizliegto zonu malas apļi** | Apļi ap aizliegtajām zonām |
| **Šķēršļu apbraukšana** | Ieslēgts/izslēgts |
| **Šķēršļu noteikšana perimetrā** | Ieslēgts/izslēgts |
| **Malas sekošana** | **Precīza** vai **Nobīde** |
| **Izlāde ārpus stacijas** | Ieslēgts/izslēgts |

**Katrs no tiem tiek apstiprināts uz pļāvēja pēc tam, kad ir ierakstīts** — tostarp iestatījumi, kas iestatīti
uz savu „izslēgtu” vai nulles vērtību. Tas ir svarīgi: agrāk tie tika klusi atmesti ceļā uz
pļāvēju, tāpēc „Vispirms perimetrs” izvēle (vai kaut kā izslēgšana) izskatījās kā saglabāta, bet nekad
patiešām netika lietota. Ja ieraksts neapstiprinās, rīkkopums jums to pasaka, nevis apgalvo veiksmi.

---

## 🎨 Pļaušanas raksts ✅

| Raksts | Ko tas dara |
|---|---|
| **Zigzags** | Standarta turp un atpakaļ. |
| **Šaha raksts** | Šķērspļaušana / šaha — divi šķērsojoši gājieni jūsu izvēlētajā šķērsojuma leņķī. |
| **Adaptīvais zigzags** | Zigzags, kas pielāgojas zonas formai. |

Šaha raksts tiek nosūtīts ar precīzu iestatījumu kombināciju, kas pļāvējam vajadzīga, lai pareizi
nopļautu abus šķērsojošos gājienus — pārbaudīts uz īstas mašīnas. Ja šaha raksts jums agrāk
nekad neizskatījās strādājam, tas ir iemesls.

### Redzēt, ko šķērsojošais gājiens nopļāva *(v1.47)*

Šķērspļaušana nopļauj to pašu zonu **divreiz, divos virzienos**. Agrāk abi tika iekrāsoti vienādi
zaļi, tāpēc nebija iespējams pateikt, vai otrais gājiens bija palaidis garām kādu joslu.

Šķērsojošais gājiens tagad tiek iekrāsots **savā krāsā** — pēc noklusējuma oranžā — virs pirmā.
Jebkur, kur tas vēl nav nokļuvis, apakšā joprojām rādās kā nopļauts, tāpēc palaista josla izceļas, kamēr ar to
vēl ir vērts kaut ko darīt.

Gan krāsa, gan **cik caurspīdīga tā ir** atrodas tieši blakus **Šķērspļaušana** izvēles rūtiņai, gan šeit, gan
vairāku gājienu panelī. Tas ir viens iestatījums: mainiet to jebkurā vietā, un otra sekos. Pagrieziet
caurspīdīgumu, lai redzētu pirmo gājienu cauri otrajam un salīdzinātu tos.

Abas krāsas paliek kartē pēc pļaušanas — gan pabeigtā pļaušanā, gan atceltā, gan atgriežoties
stacijā. Jaunas pļaušanas sākšana notīra krāsojumu **tikai tām zonām, ko šī pļaušana patiešām pļaus**;
viss pārējais paliek, kā to atstājāt. 🗑️ poga joprojām notīra visu šim pļāvējam.

> **Novērsts v1.47.1:** versijā v1.47.0 šī krāsa varēja parādīties pļaušanā, kas **nebija** šķērspļaušana —
> karte iekrāsoja zaļu, kamēr pļāvējs pļāva, pēc tam pārkrāsoja daļu no tā oranžā aiz mašīnas. Tas
> uztvēra parastu gājiena robežu (no vidus uz perimetra apļiem vai pāreju uz nākamo
> zonu) kā šķērsojošā gājiena sākumu. Šķērsojošā krāsa tagad tiek izmantota tikai tur, kur zona ir
> patiešām iestatīta uz šķērspļaušanu. Ja jums no tā ir oranža, tā notīrās pati, kad atjaunināt — jūsu
> pārklājums netiek ietekmēts.

---

## ⧉ Vairāku gājienu (ieaugušās zāles) pļaušana 🧰

Garai vai ieaugušai zālei — nopļaujiet tās pašas zonas vairākas reizes vienā gājienā, pakāpeniski
nolaižot zāli, nevis to noskujot. Pilna informācija **[Pārskata cilnes](Overview-Tab-lv)** lapā.

**Katrs gājiens nes savus trīs iestatījumus:**

| Katram gājienam | |
|---|---|
| **Pļaušanas augstums** | cik zemu šis gājiens iet |
| **Pļaušanas ātrums** | lēnāk pļauj labāk biezā zālē un saudzīgāk pret asmeņu motoru |
| **Asmeņu ātrums** | Eco / Standarta / Jaudīgs / Turbo šim gājienam |
| **Joslu attālums** | cik tālu viena no otras šis gājiens liek savas līnijas (25/30/35 cm) — brauciet platāk sākumā, lai notīrītu galveno daudzumu, ciešāk noslēgumā |

Tā divu gājienu pļaušana var lēni izlīst cauri pirmajam gājienam ar Turbo un 4", pēc tam pabeigt ātrāk un klusāk
ar 2". Jūsu parastie iestatījumi tiek automātiski atjaunoti, kad gājiens beidzas.

**Zonas, kas lielākas par vienu uzlādi, darbojas.** Ja akumulators izlādējas gājiena vidū, pļāvējs dodas uz staciju,
uzlādējas un pabeidz šo gājienu pats (tā „Automātiskā uzlāde un turpināšana” uzvedība) — gājiens tiek turēts,
un nākamais gājiens tiek nosūtīts tikai tad, kad pašreizējais gājiens patiešām beidzas. Pārskatā redzams
„Gājiens 1 no 2 pauzē — uzlādējas”, kamēr tas gaida. Ja „Automātiskā uzlāde un turpināšana” uz pļāvēja ir izslēgta,
gājiens gaida stacijā, līdz jūs pats turpināt nepabeigto gājienu.

### Šķērspļaut kādu gājienu

Iestatiet to **pašā vairāku gājienu panelī**, zem Perimetra (malas) — atzīmējiet **Pievienot šķērspļaušanas
(šaha) gājienu** un izvēlieties:

- **Tikai pēdējais gājiens** — parastā izvēle. Parastie gājieni nolaiž zāli; noslēguma gājiens ir
  šķērspļauts jūsu galīgajā augstumā.
- **Tikai pirmajā gājienā**
- **Katrā gājienā**

Šķērsojuma leņķis tiek iestatīts tepat arī. Šķērspļaušanas gājiens tiek automātiski pārslēgts uz **Optimizēto** pļaušanas
leņķi, jo šaha rakstam tas uz šī pļāvēja ir nepieciešams — fiksēts leņķis liek tam
nopļaut vienu gājienu un doties uz staciju. Jūsu parastais raksts tiek atjaunots, kad gājiens beidzas.

**Parastā gājiena pļaušanas leņķis** ļauj gājieniem, kas nav šķērspļaušana, izmantot fiksētu leņķi pat tad, kad
šķērspļaujat, un **Katru gājienu pļaut citā leņķī** izvērš gājienus vēdeklī *no* jūsu leņķa (nevis
no 0°). Šī rūtiņa nav pieejama tikai tad, kad nav no kā rotēt — Optimizēts leņķis bez
šķērspļaušanas gājiena.

## 🔄 Pielāgot pļaušanas leņķa nobīdi — nekad neveidojiet vienas un tās pašas joslas divreiz 🧰

Kartes cilnē blakus **Vairāku gājienu pļaušanai** atrodas **Pielāgot pļaušanas leņķa nobīdi**. Ieslēdziet to, un pļāvējs
**pēc katras pabeigtās pļaušanas nedaudz pagriež savu pļaušanas leņķi**, tāpēc tas nekad nepļauj vienā virzienā
divreiz pēc kārtas — rezultāts izlīdzinās un sliežu veidošanās kļūst mazāk iespējama.

Tas darbojas **katrai zonai atsevišķi, tieši tāpat kā katrs cits pļaušanas iestatījums**: **atlasiet zonas** kartē, lai to iestatītu
tikai tām zonām, vai **neatlasiet neko**, lai iestatītu **noklusējumu visām pārējām zonām**. Zona, kuru
esat pielāgojis, vienmēr uzvar pār noklusējumu.

- **Pagriezt katrā pļaušanā** — par cik grādiem nobīdīt katru pļaušanu (**1–179°**). Leņķis aptinas ap 180°.
- Zona, kas iestatīta kā **Optimizēta**, griežas no virziena, kuru izvēlētos pļāvējs, tāpēc pat automātiskā leņķa
  zonas mainās.
- **Šaha raksta** un **Adaptīvā zigzaga** zonas netiek aiztiktas — šie raksti izvēlas savu
  virzienu paši.
- **Atiestatīt pagriezienu** atgriež katru ietekmēto zonu tās sākotnējā leņķī; pēc tam pagrieziens turpinās no turienes.

Tas darbojas Vairāku gājienu pļaušanas (ieaugušai zālei) **vietā**, nevis līdztekus tai. **[Plānotājam](Calendar-and-Scheduling-lv)**
ir tāda pati doma atkārtotām pļaušanām: **Pagriezt pļaušanas leņķi katrā reizē** tagad ļauj izvēlēties pagriezienu
katrā reizē (1–179°) fiksētā 30° vietā.

## Praktiskas receptes

**„Mana zāle man aizbēga.”**
Vairāku gājienu pļaušana, 3 gājieni, augstumi pakāpeniski lejup (piem., augsts → vidējs → jūsu parastais augstums), atzīmējiet
*Katru gājienu pļaut citā leņķī*, Perimetrs = *Tikai pēdējais gājiens*.

**"Es vēlos joslas, kas nenodilina rakstu zālienā."**
Kartes cilnē ieslēdziet **Pielāgot pļaušanas leņķa nobīdi** un izvēlieties, par cik grādiem nobīdīt katru pļaušanu; vai
ieplānotām pļaušanām izmantojiet **[plānotāja](Calendar-and-Scheduling-lv)** iestatījumu **Pagriezt pļaušanas leņķi katrā reizē**
ar vēlamo pagriezienu.

**„Viena zona ir rupja, un viena ir izstādes gabals.”**
Atlasiet rupjo zonu → iestatiet augstāku pļaušanas augstumu, Jaudīgs asmeni, platāku joslu attālumu → Saglabāt. Neatlasiet
neko → iestatiet savus parastos iestatījumus kā globālo noklusējumu → Saglabāt (izvēlieties **Paturēt pielāgotos**, kad
tas tiek jautāts). Abas zonas pļauj vienā gājienā, katra ar saviem iestatījumiem.

**„Tas noskuj pie malas.”**
Izmēģiniet **Malas sekošana: Nobīde** un mazāk perimetra apļu, un pārbaudiet pļaušanas augstumu tieši
tajā zonā.

**„Šaha izskats neparādās.”**
Raksts = **Šaha raksts**, un iestatiet **šķērspļaušanas leņķi**, kas skaidri atšķiras no galvenā pļaušanas
leņķa (45–90° starpība nolasās vislabāk).


## Priekšskatījumos rādās raksts, ko nekad neatlasījāt?

Pļāvējs patur savus iestatījumus, līdz kaut kas tos pārraksta — tāpēc šķērspļaušana, ko iestatījāt sen
(Toolkit vai oficiālajā lietotnē), joprojām var būt GLABĀTA uz pļāvēja, lai gan nekas
Toolkit to neatlasa. Kopš v1.51.1 priekšskatījumi un raksta lodziņš godīgi rāda šo glabāto
stāvokli. Lai to notīrītu: atlasiet visas zonas atpakaļ, atveriet Pļaušanas parametrus, izvēlieties **Zigzags**,
**Saglabāt** — pļāvējs tiek pārrakstīts, un katrs priekšskatījums kļūst tīrs, pastāvīgi.
