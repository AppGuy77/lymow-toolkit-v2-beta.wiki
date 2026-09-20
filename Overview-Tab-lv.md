🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Overview-Tab-lt) · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Cilne “Pārskats”

Jūsu galvenais ekrāns: tiešais statuss, karte un vadīklas, kas patiešām kustina pļāvēju.

> **Divas atzīmes, ko lieto visā šajā wiki**
> ✅ **Pieejams arī oficiālajā lietotnē** — tas maina īstu iestatījumu pļāvējā vai jūsu kontā, tāpēc
> to redz arī oficiālā Lymow lietotne.
> 🧰 **Tikai Toolkit** — oficiālā lietotne to nevar. Tas tik un tā iedarbojas uz jūsu īsto pļāvēju, bet
> tikai tik ilgi, kamēr Toolkit darbojas.

## Statusa josla 🧰

Kompakta josla ekrāna augšā, kas pārklāj arī pilnekrāna kameru un karti:

- **RTK precizitātes adata** — zaļa = Fiksēts (centimetru precizitāte), oranža = Float (aptuvena), sarkana = nav pozīcijas — ar tiešraides vērtību, piem., ±0,02 m. Krāsa ir Toolkit spriedums no diviem rādījumiem: pļāvēja pozicionēšanas karodziņa un RTK uztvērēja svaigā stāvokļa; ja tie nesakrīt, adatas uzvedne norāda, kurš izšķīra.
- **Akumulatora** rādītājs un procenti.
- **Statusa** vārds — Pļauj, Pauzē, Atgriežas uzlādes stacijā, Uzlādējas, Kļūda un tā tālāk.
- **Wi-Fi** un **4G** ikonas — kuru savienojumu pļāvējs patiešām izmanto.

Statusa kartītes zem kartes rāda to pašu pilnā apjomā. **Statusa** kartītē ir apaļā
💡 gaismas poga — tā pati, kas uz kameras (izgaismota = ieslēgta, tumša = izslēgta, ar pārtrauktu līniju = pļāvējs
vēl nav ziņojis par savu gaismu); pieskarieties tai, lai pārslēgtu gaismu, un skatiet **[cilni “Tālvadība”](Remote-Tab-lv)**,
lai uzzinātu, kā Toolkit to saskaņo ar pļāvēju. **WiFi / 4G** ir viena kartīte: vispirms WiFi rinda,
zem tās 4G rinda.
- **Progress %** pašreizējai pļaušanai.
- **📡 savienojuma ātrums** — tiešie biti sekundē RTK radiosavienojumā.

Ja savienojums ar Lymow mākoni nav labs, galvene to godīgi pasaka —
“reconnecting…” jeb atjauno savienojumu, vai “another app is using this account” (cita lietotne izmanto šo kontu), kad kaut kas cits ir aizņēmis
vienīgo savienojumu, kas jūsu kontam ir atļauts (sk. **[Problēmu novēršana](Troubleshooting-lv)**).

## Karte 🧰

Jūsu īstās RTK zonas, uzzīmētas virs satelīta vai ielu attēliem.

- **Satelīts** un **Ielu karte** ieslēdzas neatkarīgi. Izslēdziet **abus**, lai pilnībā paslēptu
  fonu un rādītu tikai savas zonas — pilnīgi bezsaistē un daudz tīrāk lēna
  savienojuma gadījumā. Tā pati izvēle attiecas uz minikarti kameras skatos.
- **🔓 Bloķēt / izlīdzināt attēlu** — satelīta fotoattēli parasti ir nobīdīti par pāris metriem. Atbloķējiet,
  **velciet fotoattēlu**, līdz tas sakrīt ar jūsu īstajām zonām, un bloķējiet vēlreiz. **Jūsu zonas
  nekad nepārvietojas — tikai fona attēls**. Salāgojums ir **viens iestatījums katrai vietai**:
  visi tā pagalma pļāvēji, katra pārlūkprogramma, kameru minikartes un tālruņa saite izmanto vienu un to pašu (pļāvējs
  bez piešķirtas vietas izmanto vienu kopīgu salāgojumu visam kontam).
- Pļāvējs, uzlādes stacija un RTK bāze tiek zīmēti **īstajā reālajā izmērā** (pļāvējs ir 22 collas
  plats) un paliek pareizā izmērā, kad tuvināt. Pļāvējs vienmērīgi slīd starp GPS atjauninājumiem,
  nevis lēkā.
- **📷 Kameras ikona** (augšējā labajā stūrī) atver tiešraides skatu, neatstājot karti. Kamera vairs nav tikai skatīšanai: **Turpināt / Pauze**, **Uz staciju** (kas kļūmes gadījumā kļūst par **⚠ Notīrīt kļūmi**) un **Atcelt uzdevumu** atrodas tieši uz attēla, tāpēc jūs varat rīkoties pēc tā, ko redzat — notīrīt kļūmi, nosūtīt uz staciju, atcelt — neaizverot kameru. Baneris pasaka, ja pļāvējs ir apstājies kļūmes dēļ. Slēdzis **Turēt kameru ieslēgtu** (uznirstošajā logā un tā pilnekrāna režīmā) uztur tiešraides skatu darbībā, kad noklikšķināt citā logā vai minimizējat, tā vietā, lai apstātos datu taupīšanas dēļ — tas ietekmē tikai šo kameru, nekad tālvadību, un 4G tīklā tas turpina izmantot mobilos datus, kamēr logs ir paslēpts.
- **🎯 Centrēt uz pļāvēju** (tieši zem kameras ikonas) pārvieto karti uz pļāvēju un pietuvina
  tam — noderīgi, kad esat aizvirzījuši skatu, apskatot visu īpašumu, vai esat pietuvinājuši zonu
  un neatrodat mašīnu. Flotes režīmā, kad vienā kartē ir vairāki pļāvēji, tas atver izvēli, lai jūs izvēlētos, uz kuru pļāvēju centrēt; pļāvējs, kas vēl nav ziņojis par tiešraides pozīciju, tiek rādīts, bet pelēkots. Tas pārvieto tikai karti: pļāvējs netiek aiztikts, un jūsu pārklājumi un
  attēlu izlīdzinājums paliek, kā bija. Tas tikai **pietuvina**, tāpēc, uzsitot to, kad jau esat
  tuvu, tas atkārtoti centrē, neatvelkot jūs atpakaļ, un pēc tam neseko līdzi pastāvīgi.

### Kartes pārklājumi

### Pļāvēju atlasītājs

Nolaižamais saraksts augšā izvēlas, kuru pļāvēju Toolkit vada — tam seko katra cilne. Vārds
aiz nosaukuma ir šī pļāvēja sasniedzamība. Kopš **v1.48.2** tā tiek pārbaudīta atkārtoti, kamēr lietojat
Toolkit, un, kamēr esat savienoti, tā nāk no datiem, kas patiešām pienāk no šī pļāvēja; pirms
tam tā tika nolasīta vienreiz palaišanas brīdī un nekad vairs, tāpēc pļāvējs, kas tobrīd gulēja, varēja
rādīt **(offline)** tik ilgi, kamēr Toolkit darbojās, ar tā tiešajiem datiem ekrānā. Ja stāvokli
nevar apstiprināt, nosaukums tiek rādīts atsevišķi, nevis ar vārdu, aiz kura nevar galvot.

Slēdžu rinda vada, kas tiek uzzīmēts virsū. Katrs atceras, vai atstājāt to ieslēgtu.

| Pārklājums | Ko tas rāda |
|---|---|
| **Nopļauts** | Faktiski nopļautā platība, kā to ziņo pats pļāvējs — ieskaitot izlaistos plankumus |
| **🛰 Precizitātes karte** | Cik laba ir GPS/RTK pozīcija visā jūsu īpašumā |
| **📡 Savienojuma karte** | Cik veselīgs ir RTK bāzes ↔ pļāvēja radiosavienojums katrā vietā |
| **🌱 Svaigums** | Katra zona iekrāsota pēc tā, cik sen tā pēdējo reizi pilnībā nopļauta |
| **📍 Kļūdas atzīmēšana** | Novieto marķieri tur, kur pļāvējs sastapa jūsu izvēlēto kļūmes kodu — visā flotē |

**Precizitātes karte** un **Savienojuma karte** ir aprakstītas savā lapā:
**[RTK un savienojuma karstuma kartes](RTK-and-Link-Heat-Maps-lv)**. **Svaigums** ir aprakstīts
**[Kalendārs un plānošana](Calendar-and-Scheduling-lv)**.

### Pārklājums “Nopļauts” sīkāk

Tieši šis parāda jums **izlaistās joslas un pārklāšanos**.

- Tas iekrāso **zemi, ko pļāvējs ziņo kā nopļautu** — nevis minējumu un nevis plānu izlasītu
  punktu taku. Tas izmanto paša pļāvēja pārskatu par nopļauto platību, to pašu, ko zīmē Lymow
  lietotne, un tas ietver **nenopļautos plankumus, kas palikuši zonas iekšpusē**, kuri parādās cauri,
  lai jūs precīzi redzētu, kas palicis neizpļauts.
- Tas **turpina atjaunoties, kamēr pļaušana vēl notiek**, tāpēc varat vērot, kā zāliens aizpildās,
  nevis gaidīt pļaušanas beigas.
- Tikai tur, kur pļāvējs patiešām pļauj (jūsu zonu iekšpusē), **zils** tur, kur tas brauc cauri
  kanālam, un **nekad** aizliegtajās zonās vai pa atklātu zemi.
- **Krāsojums rāda tikai to, ko jūsu pļāvējs ziņoja kā nopļautu.** Līdz v1.48.1 zona tika iekrāsota
  pilnībā tajā brīdī, kad pļāvējs pateica, ka pabeidzis to — kas nosedza zemi, kuru pļāvējs nekad nesasniedza:
  ap šķēršļiem, izlaistās joslas, stūrus, kuros tas nevarēja iekļūt. Kopš **v1.48.2** šis
  visas zonas krāsojums vairs nav, tāpēc pabeigtā zonā var būt redzamas īstas atstarpes. Tas ir apzināti:
  atstarpe kartē ir atstarpe zālienā. Tas attiecas gan uz parastu, gan šķērspļaušanu.
- Tas rāda **pašreizējo pļaušanas sesiju** un saglabājas caur pauzēm un uzlādēm pļaušanas vidū.
- **Kopš v1.47 jauna pļaušana notīra krāsojumu tikai tām zonām, kuras šī pļaušana patiešām pļaus** —
  neatkarīgi no tā, vai tā nāca no Toolkit, oficiālās lietotnes vai grafika. Nopļaujiet priekšpusi, un aizmugure
  paliek tieši tāda, kā to atstājāt. Pirms v1.47 jebkura pļaušana notīrīja visu karti šim pļāvējam.
- **Šķērspļaušanas šķērsgājiens tiek krāsots savā krāsā** (pēc noklusējuma oranžā), virs
  pirmā gājiena, tāpēc josla, kuru tas vēl nav sasniedzis, joprojām rādās kā nopļauta apakšā un izceļas.
  Krāsu un tās caurspīdīgumu iestata blakus izvēles rūtiņai **Cross-cut** — sk.
  [Pļaušanas iestatījumi](Cutting-Settings-Explained-lv). Abas krāsas paliek kartē pēc pļaušanas,
  arī pēc atcelšanas un atgriešanās stacijā.
- **Krāsas paraugs** blakus slēdzim ir tiešais kvadrāts, kas rāda jūsu izvēlēto krāsojuma krāsu;
  uzklikšķiniet uz tā, lai to mainītu. Jūsu izvēle tiek saglabāta visās pārlūkprogrammās.
- **🗑️ poga** izdzēš krāsojumu ar roku. Šī dzēšana ir **neatgriezeniska** — tas neparādīsies
  vēlāk un saglabājas caur restartiem — līdz nopļaujat vēlreiz.
- Slēdža **izslēgšana tikai paslēpj** krāsojumu. Ierakstīšana turpinās fonā.
- Tiek saglabāts **katram pļāvējam** un saglabājas caur bīdīšanu, tuvināšanu, atkārtotiem savienojumiem,
  lietotnes restartiem un pļāvēju pārslēgšanu.

**Pļaušana, kas sākta no oficiālās Lymow lietotnes.** Kad pļaušana tiek sākta no oficiālās lietotnes — vai ar
tajā iestatītu grafiku — pļāvējs nekad nepasaka Toolkit, kuras zonas šī pļaušana aptvers; tas tikai
ziņo zonas, kad tās pabeidz. Pļaušanu, kas sākta no Toolkit, tas neietekmē. Praksē: ja
lietotnē sākta pļaušana tiek atcelta pusceļā, Toolkit nevar pateikt, kurai zonai šis daļējais krāsojums pieder,
tāpēc tas tiek notīrīts, kad sākas nākamā pļaušana, nevis saglabāts. Zonas, kas tiek pabeigtas, tiek ierakstītas
pareizi jebkurā gadījumā.

### Kļūdas atzīmēšana sīkāk 🧰

Slēdzis **📍 Kļūdas atzīmēšana** novieto krāsainu, pieskaramu **marķieri kartē tieši tajā vietā, kur pļāvējs sastapa kļūmi** — tā jūs varat doties tieši uz problēmvietu savā zālienā, nevis minēt, kur radās kļūda.

- Atveriet tā **⚙️** un izvēlieties **kļūdu vai brīdinājumu kodus**, kas jūs interesē (piemēram, *E44 — Buferis iesprūdis*). Saraksts ir tas pats kļūmju katalogs, ko ziņo pļāvējs, tāpēc tas nekad nenovirzās. Nospiediet **＋**, lai pievienotu kodu, **✕**, lai kādu noņemtu, pēc tam **Saglabāt**.
- Kodi un marķiera krāsa ir **globāli — tie attiecas uz katru pļāvēju**. Tas ir Flotes režīms: katra pļāvēja kļūmes parādās **tiešraidē** vienā koplietotā kartē, un katrs marķieris ir **apzīmēts ar pļāvēju**, kas to izraisīja (novietojiet kursoru virs marķiera vai pieskarieties tam, lai redzētu, kurš), tāpēc pārklājušies marķieri nekad nav neviennozīmīgi.
- Tiek atzīmētas tikai tās kļūmes, kas rodas **pēc tam, kad ieslēdzat pārklājumu** — vecākas kļūmes ar atpakaļejošu datumu netiek atzīmētas. Tā izslēgšana un atkārtota ieslēgšana sāk skaitīšanu no jauna.
- Ja pļāvējam kļūmes rašanās brīdī **nav aktīvas satelītu pozīcijas** — dīkstāvē, dokā vai tieši tad, kad tas apstājās —, marķieris izmanto šī pļāvēja **pēdējo zināmo pozīciju** un tiek atzīmēts kā **aptuvens** (punktēta kontūra un `~` uz etiķetes). Tas nekad neizdomā pozīciju.
- Katra atzīmētā kļūme tiek arī ierakstīta **Notikumu žurnālā** ar tās platumu un garumu, tāpēc marķieri **atgriežas pēc atkārtotas ielādes**.
- Viena **marķiera krāsa** visām kļūmēm, iestatīta ⚙️ tāpat kā pārējās kartes krāsas, un saglabāta dažādās pārlūkprogrammās. Pieskarieties marķierim, lai redzētu pļāvēju, kodu, laiku un precīzu pozīciju.

### Karte atceras, kur to atstājāt *(v1.47)*

Jūsu bīdījums un tuvinājums tiek saglabāts **katram pļāvējam**, tāpēc, atverot Toolkit, jūs atgriežaties tur, kur bijāt,
nevis izmetot skatu uz visu pagalmu. **🔄️ poga**, tieši zem pilnekrāna
pogas, atiestata skatu atpakaļ uz visu pagalmu.

### Pļaušanas leņķa priekšskatījums ✔️

Kad atlasāt vairākas zonas vienlaikus, pļaušanas leņķa un šķērspļaušanas priekšskatījumi zīmē **katras
zonas savu leņķi**, nevis uzspiež vienu kopīgu leņķi visām — tāpēc vairāku zonu
šaha priekšskatījums ir patiešām precīzs.

### Zonu atlase pļaušanai ✅

Uzsitiet zonas kartē, lai tās atlasītu.

- **Nekādu mākslīgu ierobežojumu.** Toolkit ļauj atlasīt un pļaut **jebkuru** zonu — ieskaitot zonas
  no vairāk nekā vienas kartes un zonas, ko tikko apvienojāt oficiālajā lietotnē un kurām vēl nav
  nosaukuma. Tas neizgaismo pelēkā krāsā un nebloķē zonas kā “nesasniedzamas”. Zona ir pļaujama vienmēr, kad
  **pļāvējam** tā ir iespējota, kas ir tas pats noteikums, ko izmanto oficiālā lietotne. Ja pļāvējs
  patiešām nevar kaut kur nokļūt, *tas* ziņo “Zone not reachable” (zona nav sasniedzama) — šis lēmums pieder
  Lymow programmaparatūrai, nevis Toolkit.
- **Pārdēvējiet zonu — bez Bluetooth.** Atlasiet vienu zonu un nospiediet **Pārdēvēt…**. Jaunais nosaukums
  aiziet uz pļāvēju caur mākoni (to pašu kanālu, ko izmanto oficiālā lietotne), un Toolkit
  **nolasa karti atpakaļ**, lai apstiprinātu, ka tas piemērots, pirms saka, ka pabeigts. Ērti tikko
  apvienotas zonas nosaukšanai. Pārdēvējums parādās arī oficiālajā lietotnē.

Vairāk: **[Kartes, zonas un rezerves kopijas](Maps-Zones-and-Backups-lv)**.

## Peldošā vadības josla 🧰 — tā kustina īsto pļāvēju

Trīs lielas pogas piestiprinātas ekrāna apakšā, tāpēc tās paliek vietā, kamēr ritināt:

- **Pļaut / Pauze / Turpināt** — viena poga, kas seko pļāvēja stāvoklim. Ja pļaušana **pārtrūka
  pusceļā** — tas devās uzlādēties vai paša atgriešanās kļūdas gadījumā aizveda to mājās — šeit rāda
  **Turpināt**, nevis Sākt pļaušanu, jo uzdevums nav pabeigts. (Sākt pļaušanu tur uzsāktu
  pavisam jaunu pļaušanu un izmestu pārējo cirsto daļu.) Kamēr pļāvējs **brauc uz staciju**,
  vienīgā izvēle ir **Pauze**.
- **🏠 Uz staciju** — sūta to mājās, piedāvājot *uzlādēt un turpināt* vai *doties uz staciju un atcelt*. Tā
  automātiski kļūst par **⚠ Notīrīt kļūmi**, kad pļāvējam ir kļūda, lai jūs varētu to notīrīt
  no tās pašas vietas.
- **Atcelt uzdevumu** — aptur pļaušanu tur, kur tā ir, bez došanās uz staciju. Tas paliek pieejams
  nepabeigtai pļaušanai, kas stāv stacijā, lai jūs varētu to izmest, nevis turpināt.

Nepabeigta pļaušana arī rādās kā **Pļaušana pauzē** ar to, cik tālu tā tika, nevis iepriekšējās pļaušanas
rezultātu.

**Brīdinājumi šajā lapā ir tikai par kļūdām** — kļūdas un brīdinājumi no pļāvēja un Toolkit
mēģinājumi tos notīrīt un no tiem turpināt. Ikdienišķi notikumi (pļaušana sākta, dokots, iestatījumi ierakstīti) nonāk
**[Notikumu žurnālā](Advanced-Data-Tab-lv)**, jūs netraucējot.

Katra svarīga darbība (Sākt, Atcelt, Uz staciju) vispirms prasa ātru apstiprinājumu, un
apstiprinājumi parādās **ekrāna centrā**, lai tie nevarētu paslēpties aiz nekā.

## Pļaušanas iestatījumi ✂️

Poga **Pļaušanas iestatījumi** kartē atver visu par to, *kā* tas pļauj — augstumu,
ātrumu, atstarpes, asmeņu ātrumu, rakstu, leņķi, pļaušanas secību, perimetra apļus, izturēšanos pret šķēršļiem —
ar tiešu pļaušanas joslu priekšskatījumu, kamēr velkat slīdņus. Viena poga **Saglabāt visus iestatījumus**
saglabā visu, un pļāvējs tos izmanto no jūsu nākamās pļaušanas.

Ir viens noteikums, kas izlemj, vai iestatījums tiek saglabāts konkrētām zonām vai visam, un
to ir vērts saprast, pirms jūs kaut ko maināt:

👉 **[Pļaušanas iestatījumi izskaidroti](Cutting-Settings-Explained-lv)**

## Vairāku gājienu (piepļaušanas) pļaušana ⧉ 🧰

Garai vai ieaugušai zālei: nopļaujiet atlasītās zonas **vairākas reizes vienā piegājienā**, katru gājienu
tā **savā pļaušanas augstumā**, lai jūs pakāpeniski notiektu zāli, nevis to noskuvāt.

- Ieslēdziet **⧉ Vairāku gājienu pļaušana (ieaugušai zālei)** zem kartes vadīklām.
- Velciet **Gājienu skaits** (1–9) — parādās tik daudz pļaušanas augstuma joslu, viena katram gājienam.
- Pēc izvēles atzīmējiet **Katru gājienu pļaut citā leņķī**, lai iegūtu tīrāku šķērsraksta apdari.
- **Perimetrs (mala)** vada, kad tiek pļauta mala: **Katrā gājienā** (noklusējums),
  **Tikai pirmajā gājienā** vai **Tikai pēdējais gājiens**.
- Katrs gājiens var nest arī savu **joslu attālumu**, **pļaušanas ātrumu**, **asmeņu ātrumu** un
  **rakstu** — ne tikai augstumu. Katrs gājiens tiek iestatīts pļāvējā un apstiprināts, pirms tas sāk
  pļaut, un, ja gājienu nevar iestatīt, piegājiens **apstājas un pasaka, kurš iestatījums neizdevās**,
  nevis pļaujot to ar iepriekšējā gājiena iestatījumiem.
- Nospiediet **Sākt pļaušanu**. Tas darbojas **jūsu datorā** — lapu varat aizvērt. Progresa
  kartīte rāda **Gājiens X/N** un kopējo procentu.
- **Starp gājieniem tas nebrauc mājās.** Pļāvējs parasti atgriežas stacijā, tiklīdz pļaušana
  beidzas; starp gājieniem šis brauciens neko nepļauj, tāpēc Toolkit paņem nākamo gājienu no vietas, kur
  pļāvējs stāv. Ja akumulators tiešām ir zems, tam ir atļauts doties uzlādēties kā parasti.
- Jūsu saglabātais pļaušanas augstums un leņķis tiek **automātiski atlikti atpakaļ**, kad piegājiens beidzas vai tiek
  atcelts.

## Izmantot vairākas kartes 🧩 🧰

Uzlieciet citas saglabātas kartes zonas virs pašreizējās, uzsitiet zonas **abās** kartēs
tādā secībā, kādā vēlaties, un nopļaujiet tās visas vienā piegājienā. Abām kartēm jāizmanto viena uzlādes stacija un RTK bāze, lai tās
sakristu. Oficiālā lietotne vispār nevar pļaut pāri kartēm.
Sk. **[Kartes, zonas un rezerves kopijas](Maps-Zones-and-Backups-lv)**.

## Vairāku pļāvēju drošība 🔒 🧰

Ja jums ir vairāk nekā viens pļāvējs, katra pļāvēja karte tiek turēta izolēti. Pļāvēju pārslēgšana rāda
**“Ielādē šī pļāvēja pašreizējo karti…”**, līdz ir pienākusi šī pļāvēja paša tiešā karte, tāpēc
komandu nekad nevar nosūtīt pret cita pļāvēja karti — kas varētu likt robotam zaudēt
savu pozīciju.

## Pabeigšana, vēsture un paziņojumi 🧰

- **Precīza pabeigšana.** Kad pļaušana beidzas, Toolkit nolasa pļāvēja **paša uzdevuma beigu
  pārskatu** — tāpēc jūs iegūstat precīzu pabeigšanas procentu un to, vai tas **Pabeidza** vai tika
  **Atcelts**, nevis aplēsi. Katra pabeigtā pļaušana (procenti, platība, darbības laiks) tiek saglabāta jūsu
  vēsturē.
- **Paziņojumi** tajā brīdī, kad pļāvējs sāk pļaut, pauzē, turpina, dodas atpakaļ uz
  staciju vai sāk uzlādēties — plus paša pļāvēja brīdinājumi, piemēram, konstatēts lietus → atgriežas
  stacijā, uzlādes problēmas un pieejama jauna programmaparatūra.

## Tiešā diagnostika 🧰

Zem kartes: **motora un asmeņu statuss** (pārkaršana, iestrēgšana/pretestība, pārstrāva, iestrēdzis,
pacelšana/sasvēršanās) vienkāršā valodā, plus **RTK/GPS** un **tīkla/mobilā tīkla** rādījumi. Pilns komplekts
atrodams **[Papildu dati](Advanced-Data-Tab-lv)**.
