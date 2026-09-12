🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · [🇫🇮 Suomi](Fleet-Mode-fi) · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt)

# Flotes režīms

Flotes režīms darbina **divas vai vairākas pļaujmašīnas kā vienu**. Tas ir v2 pastāvēšanas iemesls. Visam šeit vajadzīgs 🚜 slēdzis galvenē, kas parādās tikai tad, ja jūsu Lymow kontā ir vairāk nekā viena pļaujmašīna.

## Slēdzis

🚜 galvenē. **Ieslēgts:** katra izvēlētās vietas pļaujmašīna tiek rādīta vienā kartē, un pļaušanas vadība darbojas uz floti. **Izslēgts:** vienas pļaujmašīnas rīkkopa tieši tāpat kā līdz šim, ar pļaujmašīnas atlasītāju galvenē. Izvēle tiek atcerēta serverī, tāpēc tā saglabājas pēc restartiem, citos pārlūkos un pēc atjauninājumiem.

## Atrašanās vietas

**Iestatījumi → Atrašanās vietas.** Izveidojiet nosauktas vietas ("Mājas", "Īre") un piešķiriet katru pļaujmašīnu vienai no tām. Galvenes pļaujmašīnas atlasītājs flotes režīmā kļūst par **atrašanās vietas atlasītāju**: karte, kameras, flotes atlasītāji un katrs pļaujmašīnas atlasītājs rāda tikai šīs vietas pļaujmašīnas. "Visas atrašanās vietas" rāda katru pļaujmašīnu. Nepiešķirta pļaujmašīna ir redzama tikai sadaļā "Visas atrašanās vietas".

**Iestatījumi → Laika josla → Atrašanās vietu laika joslas:** katrai vietai var būt sava josla. Plānotās pļaušanas, nakts gaisma un šīs vietas pļaujmašīnu oficiālās lietotnes grafiki darbojas pēc tās. Atstājiet vietu uz "Rīkkopas laika josla", lai izmantotu joslu augstāk; bez atrašanās vietām šī viena josla attiecas uz katru pļaujmašīnu.

## Flotes karte

Katras pļaujmašīnas zonas vienā kartē, katras pļaujmašīnas kontūra **savā krāsā**, plus tās tiešā atrašanās vieta pļaušanas laikā vai doks miera stāvoklī. Atverot karte pietuvina atrašanās vietu. Ieslēgtie pārklājumi — nopļautā platība, svaigums, precizitātes siltums, savienojuma siltums — tiek zīmēti katrai pļaujmašīnai. Nopļautā platība un svaigums nāk no katras pļaujmašīnas mākoņa vēstures, tāpēc katra instalācija rāda vienu un to pašu ainu.

**Pļaujmašīnu krāsas:** punkts blakus pļaujmašīnas nosaukumam kopsavilkumā ir krāsu atlasītājs. Krāsa, ko jau izmanto cita pļaujmašīna, tiek noraidīta. Krāsa tiek saglabāta serverī un izmantota kartē, leģendā, kalendārā un kameru režģī.

**Statusa josla** virs kartes skaita floti: "1 Pļauj · 1 Uzlādējas · 0 Apturētas", kā arī Gaida, Dokojas, Kļūme vai Tālvadība, kad kāda pļaujmašīna ir šādā stāvoklī.

## Pļaušanas vadība flotes režīmā

Peldošā josla paliek. Mainās tas, kurp nonāk komanda:

- **Sākt pļaušanu:** poga Pļaut vienmēr ir joslā, pat kamēr cita pļaujmašīna ir ārā vai pauzēta, tāpēc pļaujmašīnas var izsūtīt pa vienai. Izvēlieties zonas flotes kartē — no jebkuras pļaujmašīnas — un katra zona tiek nosūtīta pļaujmašīnai, kurai tā pieder. Nekas nav izvēlēts = jūs izvēlaties, kuras pļaujmašīnas pļauj visas savas zonas. Jebkurā gadījumā atlasītājs piedāvā tikai pļaujmašīnas, kas var sākt tagad — tā, kas jau pļauj, dodas uz staciju vai kurai ir nepabeigta pļaušana, kas jāturpina, netiek uzskaitīta.
- **Pauze, Turpināt, Doks, Atcelt uzdevumu, Notīrīt kļūmi:** atveras atlasītājs ar **tikai tām pļaujmašīnām, uz kurām darbība attiecas šobrīd** — pļaujošās Pauzei, apturētās Turpināt, ar kļūmi — Notīrīt kļūmi. Pieskarieties, lai izvēlētos, apstipriniet. Apturētai pļaujmašīnai vienmēr ir poga **Turpināt**, katrā lapā, arī tad, kad cita pļaujmašīna pļauj.
- Uzlādējošai pļaujmašīnai ar **nepabeigtu pļaušanu** tiek piedāvāts **Turpināt**, nekad Sākt pļaušanu (Sākšana izmestu atlikušo pļaušanu). Doks ir paslēpts, kamēr pļaujmašīna dokojas, uzlādējas vai ir uzlādēta.
- **Vairāku gājienu pļaušana** flotes režīmā: izvēlieties zonas, iestatiet gājienus, Sākt — katra pļaujmašīna veic savu vairāku gājienu pļaušanu ar savām zonām.

Katra flotes nosūtītā komanda tiek ierakstīta attiecīgās pļaujmašīnas notikumu žurnālā: "Komanda nosūtīta: Notīrīt kļūmi (flotes atlasītājs)".

## Cilnes katrai pļaujmašīnai

Flotes režīmā **Tālvadība**, **Papildu dati** un **Iestatījumi** augšpusē saņem **Pļaujmašīnas** atlasītāju ar izvēlētās vietas pļaujmašīnām. Izvēlieties pļaujmašīnu, un viss cilnē tiek pārlādēts tai: Tālvadība atkārtoti pieslēdz savu ligzdu un kameru, Papildu dati pārlādē katru žurnālu un paneli, Iestatījumi pārlādē savas pļaujmašīnai specifiskās sadaļas (Brīdinājumi un kļūdas, Automātiskā uzlāde, Parametri, Kartes). Vietas maiņa galvenē no jauna aizpilda atlasītājus un pārslēdz katru cilni uz šīs vietas pļaujmašīnu.

## Kalendārs

Kalendārs uzskaita katras pļaujmašīnas zonas. Izvēlieties zonas no jebkuras pļaujmašīnas — katra pļauj savas — vai ieplānojiet "visas zonas" katrai vietas pļaujmašīnai. Grafiks tiek glabāts katrai pļaujmašīnai (pa vienai kopijai, sasaistītām), tāpēc Iespējot, Palaist tagad, Izlaist un Dzēst darbojas uz katras pļaujmašīnas kopiju. Vairāku karšu izvēles arī tiek grupētas pa pļaujmašīnām.

## Kameras

- **Kameras atlasītājs:** kartes kamerai ir pļaujmašīnu nolaižamais saraksts — vērsiet to uz jebkuru pļaujmašīnu.
- **Kameru režģis:** 📷 kartē flotes režīmā atver visu pļaujmašīnu kameras vienlaikus. Pieskarieties attēlam, lai redzētu tikai šo kameru pilnekrānā (pārējās plūsmas apstājas); ⊞ Režģis atgriež režģi un tās atkal palaiž. Katrai flīzei ir savs **Auto / WiFi / 4G** savienojums (viens iestatījums katram pļāvējam, kopīgs ar cilni Tālvadība un Pārskata kameru, saglabāts serverī), sarkans **✕** plūsmas noņemšanai, slēdzis **Paturēt ieslēgtu** (šī kamera paliek tiešraidē, kad lapa ir fonā; pārējās apstājas un atsāk, kad atgriežaties), gaismas poga, telemetrijas josla un pļaujmašīnas uzdevumu pogas.
- **Ārpus mājām** (attālā saite, Nabu Casa) katra flīze uzreiz izmanto Toolkit releju, nevis mēģina izveidot
  tiešu savienojumu, kas cauri tunelim nevar tikt (v2.1.8) — attēli parādās dažās sekundēs, nevis pēc pusminūtes.
- **Tālruņi:** režģis vertikāli ir viena kolonna, horizontāli — divas; pārējo velciet. Pilnekrāns ir **tikai horizontāli**: pieskarieties ⛶ vertikāli, un attēls tiek rādīts sāniski, līdz pagriežat tālruni; pagrieziet atpakaļ vertikāli, un pilnekrāns beidzas.
- 4G plūsmas izmanto pļaujmašīnas datu plānu. Rīkkopas pusē ierobežojuma nav — katra flīze izlemj pati.

## Pļaušanas parametru nosūtīšana

**Iestatījumi → Nosūtīt** (vai globālā Saglabāt pļaušanas panelī bez izvēlētām zonām): globālie pļaušanas parametri tiek nosūtīti izvēlētajām pļaujmašīnām — sākumā izvēlētas ir visas. **Paturēt pielāgotos** atstāj katras pļaujmašīnas pielāgotās zonas neskartas; **Pārrakstīt zonas** dzēš katru pielāgoto zonu iestatījumu izvēlētajās pļaujmašīnās. Katras pļaujmašīnas ieraksts tiek nolasīts atpakaļ un apstiprināts tās notikumu žurnālā. Zonu iestatījumi nekad netiek nosūtīti: katrai pļaujmašīnai ir savas zonas savā kartē.

## Brīdinājumi un kļūdas (katrai pļaujmašīnai)

**Automātiskā turpināšana pēc apstāšanās** tagad darbojas patstāvīgi. Kļūme aptur pļaujmašīnu, rīkkopa nogaida jūsu aizkavi, notīra kļūmi un nosūta Turpināt, līdz **Mēģinājumi uz kļūmi** reizēm. Kļūmju sarakstā **izslēdzat kļūmi** (pļaujmašīna tad gaida jūs) vai piešķirat tai savu mēģinājumu skaitu. **Iespējot drošības auto-pauzi** nosaka tikai to, vai rīkkopa pati aptur pļaujmašīnu, kad pļaušanas laikā parādās kļūme vai pretestība. Katra kļūme tiek ierakstīta pēc nosaukuma neatkarīgi no slēdžiem, kopā ar to, ko rīkkopa darīja.
