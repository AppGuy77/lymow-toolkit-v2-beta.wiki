🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Maps-Zones-and-Backups-lt) · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Kartes, zonas un rezerves kopijas

Jūsu karte — zonas, kanāli, aizliegtās zonas, uzlādes stacija un RTK bāze — glabājas pļāvējā un jūsu
Lymow kontā. Toolkit to nolasa tiešraidē, precīzi uzzīmē un dod jums rezerves kopiju un
atjaunošanas rīkus, kādu oficiālajai lietotnei nav.

> **Toolkit neveido un nerediģē kartes ģeometriju.** Zonu zīmēšana, to sadalīšana un apvienošana
> un aizliegto zonu iestatīšana joprojām notiek oficiālajā Lymow lietotnē (tas ir Bluetooth
> kartēšanas uzdevums). Toolkit pievieno visu *ap* karti: nosaukumu piešķiršanu, dublēšanu,
> atjaunošanu, kopēšanu starp pļāvējiem un pļaušanu vairākās kartēs.

## Zonu atlasīšana un pļaušana ✅

Pieskarieties zonām kartē, lai tās atlasītu, pēc tam izmantojiet peldošo pogu **Pļaut**.

**Nekādu mākslīgu ierobežojumu nav.** Toolkit ļauj atlasīt un pļaut **jebkuru** zonu — arī
zonas vairākās kartēs un zonas, ko tikko apvienojāt oficiālajā lietotnē un kurām vēl nav
nosaukuma. Zonas nekad netiek attēlotas pelēkā krāsā kā “nesasniedzamas”. Zonu var pļaut vienmēr, kad **pļāvējam**
tā ir iespējota — tas pats noteikums, ko lieto oficiālā lietotne. Ja pļāvējs kaut kur patiešām nevar
aizkļūt, *tas* pats ziņo “Zona nav sasniedzama” — šo lēmumu pieņem Lymow
programmaparatūra, nevis Toolkit.

**Jūsu atlase saglabājas pēc lietotnes aizvēršanas.** Sākot ar v1.46.2, ja atlasāt zonas, sākat pļaušanu un pēc tam
aizverat Toolkit, tā atvēršana no jauna atgriež atlasītās zonas **ar to pļaušanas secības numuriem**
tik ilgi, kamēr pļaušana turpinās. Tiek atjaunotas tikai tās zonas, kas pastāv pašlaik ielādētajā kartē, un
pļaušana, ko sākāt no oficiālās lietotnes, tiek atjaunota no paša pļāvēja zonu saraksta. Kad pļaušana beidzas,
nekas netiek atjaunots — pabeigts uzdevums nekad no jauna neiekrāso savu atlasi.

## Pārdēvēt zonu ✅ — Bluetooth nav vajadzīgs

Atlasiet **vienu** zonu un nospiediet **Pārdēvēt…**. Nosaukums tiek nosūtīts pļāvējam pa mākoni — pa
to pašu kanālu, ko lieto oficiālā lietotne — un pēc tam Toolkit **nolasa karti atpakaļ** un apstiprina,
ka jaunais nosaukums tiešām tika lietots, pirms paziņo jums, ka tas izdevies.

Tas ir īpaši noderīgi tikko apvienotai zonai, kurai vēl nav nosaukuma, lai vēlāk to varētu viegli
izvēlēties. Pārdēvēšana parādās arī oficiālajā lietotnē.

## 🧩 Izmantot vairākas kartes — pļaut vairākās kartēs 🧰

Pļāvējs vienlaikus glabā **vienu aktīvo karti**, tāpēc oficiālā lietotne vispār nevar pļaut vairākās
kartēs. Toolkit to apiet:

1. Ieslēdziet **Izmantot vairākas kartes** un uzlieciet citas saglabātas kartes zonas virs pašreizējās.
2. Pieskarieties zonām **abās** kartēs tādā secībā, kādā vēlaties tās nopļaut.
3. Sāciet pļaušanu — tā notiek kā **viens uzdevums**.

Aizkulisēs Toolkit sagrupē zonas pēc kartes un sarindo tās: dodas uz staciju (drošs punkts,
kas ir kopīgs visām kartēm), pārslēdz aktīvo karti, nopļauj to grupu un pāriet pie nākamās.

> **Prasība:** abām kartēm jāizmanto **viena un tā pati uzlādes stacija**. Tās var izmantot **dažādas RTK bāzes**
> *(v2.6-beta)*: katrā saglabātajā kartē ir ierakstīta bāze, ar kuru tā tika izveidota, un, kad pļaušana pārslēdzas uz karti,
> kas veidota ar citu bāzi, Toolkit piesaista pļāvēju šai bāzei, gaida, līdz pļāvējs to apstiprina,
> un tad pirms pļaušanas gaida RTK savienojumu. Ja pļāvējs piesaisti noraida, pļaušana apstājas un
> pasaka iemeslu. Lielu īpašumu ar vairākām bāzēm var nopļaut vienā reizē.

Tā kā to organizē Toolkit, tam visa uzdevuma laikā jāpaliek ieslēgtam. Ir
**pārtraukšanas** vadīkla, ja to vajag apturēt pusceļā.

## 💾 Kartes rezerves kopijas ✅

Sadaļā **[Iestatījumi](Settings-Tab-lv)** → Kartes:

| Darbība | Ko tā dara |
|---|---|
| **Dublēt pašreizējo karti** | Saglabā pļāvēja pašreizējās kartes kopiju |
| **Nosaukt rezerves kopiju** | Piešķiriet tai kaut ko jēgpilnu — “Pavasaris, pirms apvienošanas” |
| **Atjaunot** | Nosūta saglabātu karti atpakaļ pļāvējam — un piesaista RTK bāzi, ar kuru tā tika izveidota, ja tā atšķiras no pašlaik piesaistītās |
| **Kopēt starp pļāvējiem** | Pārvieto karti uz otru pļāvēju, kuram ir tā pati RTK bāze |

Atjaunojot varat arī izvēlēties, kuru **kanālu** rezerves kopija izmanto.

### Kad veidot rezerves kopiju

- **Pirms pārkartējat vai apvienojat zonas** oficiālajā lietotnē. Kartēšanas kļūdas ir sāpīgi
  atsaucamas, bet rezerves kopija ir dažu sekunžu jautājums.
- **Pirms programmaparatūras atjaunināšanas.**
- **Pirms Toolkit atinstalēšanas**, ja vēlaties saglabāt kopijas (skatiet
  **[Atinstalēšana](Uninstalling-lv)**).
- Ik pa laikam, vienkārši tāpat. Jūsu karte ir īstas stundas, ko pavadījāt, ejot gar robežu.

### Atjaunošana

Atjaunošana aizstāj pļāvēja pašreizējo karti. To darot, pļāvējam jābūt **dīkstāvē un pie stacijas**.
Pēc atjaunošanas ļaujiet Toolkit no jauna nolasīt karti — jūs redzēsiet, kā zonas pārzīmējas — pirms
sākat pļaušanu.

Katra rezerves kopija sarakstā rāda **RTK bāzi**, ar kuru tā tika izveidota, un to, vai tā ir bāze, kurai
pļāvējs pašlaik ir piesaistīts *(v2.6-beta)*. Atjaunojot karti, kas veidota ar citu bāzi, šī bāze tiek piesaistīta
automātiski — ar to pašu komandu, ko sūta Lymow lietotne, kad savienojat pārī bāzi; Toolkit gaida, līdz
pļāvējs to apstiprina, un paziņo jums rezultātu. Ja pļāvējs noraida, tas paliek pie savas pašreizējās
bāzes.

> ⚠️ **Kartes kopēšana uz citu pļāvēju darbojas tikai tad, ja abi pļāvēji izmanto vienu un to pašu RTK bāzi**, jo
> kartes koordinātas ir relatīvas pret šīs bāzes reālo atrašanās vietu. Nokopējiet karti uz pļāvēju
> uz citas bāzes, un zonas atradīsies nepareizā vietā zemē.

## Kur glabājas jūsu kartes dati un kāpēc tie ir jutīgi

Jūsu karte ir **jūsu īpašuma GPS robeža**. Toolkit to glabā jūsu paša datorā:

| Platforma | Atrašanās vieta |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | instalācijas mapē |
| Docker | mapē `./data` blakus `docker-compose.yml` |
| Home Assistant | papildinājuma pastāvīgo datu mapē |

> 🔒 **Nekad neievietojiet neapstrādātus kartes vai GPS datus publiskā kļūdu ziņojumā, foruma ierakstā vai Facebook komentārā.**
> Tā ir jūsu mājas atrašanās vieta. Skatiet
> **[Kļūdu un drošības problēmu ziņošana](Reporting-Bugs-and-Security-lv)**.

## Satelītfoto salāgošana 🧰

Satelītattēls parasti ir dažas pēdas nobīdīts, un tāpēc jūsu zonas izskatās nepareizas pat tad,
kad tās ir nevainojamas. Kartē noklikšķiniet uz **🔓 Fiksēt / salāgot attēlu**, velciet **fotoattēlu**, līdz
tas sakrīt ar jūsu īstajām zonām, un pēc tam to atkal fiksējiet.

**Jūsu zonas nekad nekustas — kustas tikai fona attēls.** Salāgojums tiek atcerēts katram
pļāvējam atsevišķi.


### 🗺️ Ceļu nosaukumi satelītkartē *(v1.46)*

Ja ir ieslēgts gan **Satelīts**, gan **Ielu karte**, jūs iegūstat hibrīdskatu: ceļi un vietu nosaukumi
uzzīmēti virs gaisa fotoattēla, lai varētu redzēt zālienu un tomēr saprast, kurš ceļš ir kurš. Ja
satelīts ir izslēgts, fons ir Ielu karte tāpat kā agrāk. Ja abi ir izslēgti, jūs iegūstat vienkāršu fonu, kas
strādā pilnībā bezsaistē.

Attēla **🔓 salāgošana** nekad nepārvieto uzrakstus — tā pārbīda *fotoattēlu*, lai tas sakristu ar jūsu
zonām, bet uzraksti jau ir pareizajā vietā.


## Vairāku pļāvēju drošība 🔒

Katra pļāvēja karte tiek stingri nošķirta. **Nevienu kartes izmaiņu un nevienu pļaušanu nevar nosūtīt, kamēr nav pienākusi tā
paša pļāvēja tiešraides karte** — tāpēc komanda nekad nevar iedarboties uz cita pļāvēja karti, kas varētu
likt robotam pazaudēt savu pozīciju.

Sākot ar v1.46.2, kartes apgabals tikmēr vairs nepaliek tukšs. Jūsu **pēdējā šim pļāvējam saglabātā karte**
tiek uzzīmēta uzreiz, ar uzrakstu *“Rāda jūsu pēdējo saglabāto karti — pirms jebkādām izmaiņām gaida pļāvēja
pašreizējo karti…”*, un to nomaina, tiklīdz sāk pienākt tiešraides karte. Visas kartes
darbības paliek bloķētas līdz tam, tieši tāpat kā agrāk — varat skatīties, bet nevarat neko mainīt vai
sākt pļaušanu kartē, ko pļāvējs nav apstiprinājis.

Ja šī plūsma tiek pārtraukta, Toolkit tagad **jautā vēlreiz pats** tā vietā, lai bezgalīgi paliktu pie
“Ielādē šī pļāvēja pašreizējo karti…”. Šis stāvoklis mēdza būt visbiežāk tieši pēc
atjaunināšanas, un tā pārtraukšanai vajadzēja atvērt oficiālo lietotni.
