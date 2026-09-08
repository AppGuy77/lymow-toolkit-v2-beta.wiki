🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · [🇪🇪 Eesti](Advanced-Data-Tab-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt)

# 📜 Papildu datu cilne

Viss padziļinātais vienuviet, sakļaujamās sadaļās. Nekas no tā nav vajadzīgs
ikdienas pļaušanai — bet tieši šeit jūs skatāties, kad kaut kas ir nogājis greizi, un tieši tas ļauj
sagatavot labu kļūdu ziņojumu.

## Pļaušanas vēsture un kopējie rādītāji 🧰

Jūsu pabeigtās pļaušanas un kopējie rādītāji: nopļautā platība, patērētais laiks, pabeigtās pļaušanas.

**Lejupielādējiet to.** Pļaušanas vēstures sadaļā ir **eksportēšanas diapazons** — Šodien, Šonedēļ, Pēdējās 30 dienas, Visi vai pielāgots no/līdz — ar **📋 Copy · ⬇ CSV · ⬇ TXT**. Fails ir sakārtots trīs daļās: jūsu **kopsummas**, **katra pļaušana** diapazonā (datums, zonas, platība, %, laiks un patērētais akumulators) un **sadalījums pa zonām**. Zonu iestatījumi ir jūsu **pašreizējie** kartes iestatījumi, jo pļāvējs saglabā, kuras zonas nopļāva katra pļaušana, un tās platību/laiku/%, bet ne iestatījumus, ko tas izmantoja tajā laikā. Liels **Visi** eksports nolasa visu mākoņa vēsturi, tāpēc tas var aizņemt brīdi — pogas rāda ielādes ikonu un paliek atspējotas, līdz fails ir gatavs, tāpēc pietiek ar vienu pieskārienu.

## Diagnostika reāllaikā 🧰

- **Motors un asmeņi** — piedziņas un asmeņu problēmas, ko pļāvējs ziņo, vienkāršā valodā:
  pārkaršana, iesprūšana/pretestība, pārstrāva, iestrēgšana, pacelšana/sasvēršanās. Šeit ir arī motora temperatūra un strāvas patēriņš;
  augsta strāva nozīmē, ka motors ar kaut ko cīnās.
- **Toolkit dators** — brīvā vieta diskā, kur atrodas Toolkit dati, reāllaikā. Kļūst sarkans zem 2 GB: Home
  Assistant vidē tā ir robeža, zem kuras papildinājumu atjauninājumi vairs netiek piedāvāti un datubāze var
  sabojāties. Šis panelis atveras arī tad, kad paša Home Assistant lapa Krātuve neatveras.
  Tas arī paziņo, kad disks ir **tikai lasāms** (Linux tā dara pēc diska kļūdas — disks, iespējams, bojājas):
  tad nekas nevar tikt saglabāts, un pļāvēja komandas joprojām tiek nosūtītas, bet ziņo, ka dublējums netika saglabāts.
- **RTK / GPS** — fiksācijas kvalitāte (Nav pozīcijas / Float / RTK fiksēts) kā Toolkit spriedums no pļāvēja pozicionēšanas karodziņa un paša RTK uztvērēja svaigā rādījuma (piezīme norāda, kurš izšķīra, ja tie nesakrīt), horizontālā precizitāte metros, sekotie satelīti pa joslām, signāla un trokšņa attiecība un bāzes korekcijas datu vecums (mazāks ir svaigāks un labāks).
- **Tīkls / mobilais tīkls** — kurā savienojumā pļāvējs atrodas, Wi-Fi nosaukums un signāls, LTE signāls, SIM
  statuss.
- **„Viss”** — katra vērtība, ko pļāvējs sūta, neapstrādāta. Noder, kad kāds lūdz jums pārbaudīt
  kaut ko konkrētu.

Novietojiet peli virs **?** blakus jebkurai vērtībai, lai vienkāršā valodā uzzinātu, ko tā nozīmē.

## 🔋 Akumulators un uzlāde *(v1.46, pārbūvēts v1.49)*

Akumulators dara trīs dažādas lietas, un līdz v1.49 šis žurnāls varēja saskatīt tikai vienu no tām. Tas zināja,
vai pļāvējs uzlādējas, tāpēc **viss pārējais tika ierakstīts kā stāvēšana stacijā** — tostarp
pabeigtas pļaušanas. Gājiens, kas divās stundās izmantoja 63 % akumulatora, parādījās kā *„Uz stacijas, neuzlādējas — 99 % → 36 %”*, un tas vilka sev līdzi arī novietotā pļāvēja izlādes rādītāju.

Pļaušana, atkārtota uzlāde un stāvēšana stacijā tagad ir trīs atsevišķas lietas.

**Pļaušana** — viens brauciens prom no stacijas, no izbraukšanas līdz atgriešanās brīdim, ieskaitot braucienu atpakaļ
un jebkādu tālvadību. Tā rāda, ko šis brauciens izmaksāja: patērētais akumulators stundā un **cik daudz zāliena par to
tika nopļauts**, jūsu pašu mērvienībās. Tieši šo pēdējo skaitli ir vērts vērot sezonas laikā — nopļautais zāliens uz vienu akumulatora procentu, kas krītas, ir veids, kā truli asmeņi, biezs zāles augums vai novecojošs akumulators parādās, pirms tie jūs pārsteidz.

**Atkārtota uzlāde** — viena uzpilde, no procenta, ar kādu pļāvējs pieslēdzās stacijā, līdz pilnam, vienā rindā. Stacijā pieslēgts Lymow neuzlādējas līdz pilnam un neapstājas: tas nedaudz noslīd lejup dažus procentus, uzpildās atpakaļ un atkārto to, bieži desmitiem reižu dienā. Reāla uzpilde ir sadalīta pa daudziem šādiem cikliem, tāpēc tie tiek salikti kopā — ieskaitot pārtraukumus, jo šis laiks ir daļa no tā, cik ilgi tas prasīja. Neliela uzpilde jau pilnam akumulatoram netiek uzskatīta par atkārtotu uzlādi.

**Uz stacijas** — lēnā izlāde, kamēr pļāvējs stāv, mērīta tikai no laika, kas patiešām pavadīts stacijā.

Zem tiem pilnā pieslēgšanās un atslēgšanās vēsture tiek saglabāta tieši tāpat kā agrāk, jo tieši tā padara uzlādes kļūmi salasāmu: jebkura kļūme, ko pļāvējs ziņoja tajā brīdī, ir parādīta savā rindā, un tas pārvērš *„atkal kļūda 51”* par *„kļūda 51 pēc tam, kad tas bija lādējies četrdesmit minūtes”*.

Tā sākas ar vienkāršā valodā rakstītu pēdējās dienas kopsavilkumu, piemēram:

> Pļaušana 2 gājienos izmantoja aptuveni 27 % akumulatora stundā. Atkārtota uzlāde aizņēma aptuveni 1,2 stundas, lai
> atgūtu 63 %. Stāvot stacijā, tas zaudē aptuveni 3 % stundā. Uzlādes laikā divreiz tika ziņota kļūme:
> Uzlāde nav konstatēta.

Rindas, kas ierakstītas **pirms v1.49**, tiek atstātas tādas, kādas tās ir, un netiek ieskaitītas nevienā no rādītājiem — tās nevar pateikt, kura no divām tās bija, un minēšana ieliktu pļaušanu atpakaļ stacijas skaitlī. **Ierakstīt uzlādi** izslēgšana un ieslēgšana no jauna sāk tīru žurnālu.

Viena rinda uz katru uzlādes stāvokļa **maiņu**, nekad viena uz katru nolasījumu, tāpēc nedēļu novietots pļāvējs nepiepilda failu. Ierakstīšana ir ieslēgta pēc noklusējuma: tā nolasa datus, ko pļāvējs jau sūta, tāpēc nerada papildu mākoņa noslodzi. Ir slēdzis, lai apturētu jaunas rindas, un 🗑, lai notīrītu vēsturi.

## Notikumu žurnāls 🧰

Ar laika zīmogiem apzīmēta vēsture par visu, kas bija svarīgs:

- Katra **drošības pauze, automātiska turpināšana un atkārtots mēģinājums** — ar atrašanās vietu un nolasījumiem, kas to izraisīja.
- Katra **kļūda un brīdinājums, ko pļāvējs ziņo, pārtulkots vienkāršā valodā** — „Asmeņu pārstrāva”, „Pļāvējs iestrēdzis”, „Vājš RTK signāls” un tā tālāk.
- **Savienojuma notikumi** — savienojuma zudumi, atkārtotas pieslēgšanās un konta konflikti („cita lietotne izmanto šo kontu”).

**Tas tiek glabāts diskā**, tāpēc tas pārdzīvo restartu, atjauninājumu vai vienkārši pārlūkprogrammas aizvēršanu — žurnālā, ko lasāt no rīta, joprojām ir vakarnakts.

Kļūdu/brīdinājumu plūsmu var ieslēgt vai izslēgt; **drošības darbības tiek reģistrētas vienmēr**.
Īslaicīgi kodi, kas mirgo palaišanas laikā (piemēram, „Location service init timeout”), tiek reģistrēti taupīgi, lai tie nepārpludinātu sarakstu.

**📋 Kopēt** paņem visu žurnālu vienā pieskārienā — tas ir noderīgākais, ko pievienot [kļūdu ziņojumam](Reporting-Bugs-and-Security-lv).

## RTK žurnāli 🧰

LoRa radio vai GPS navigācijas problēmu izsekošanai.

- Reāllaika **bitu sekundē** un **precizitātes** rādījums galvenē.
- Neobligāts **ierakstītājs**, kas kopā reģistrē GPS un LoRa datus, **vienu rindu uz katru sirdspukstu**. Tas turpina ierakstīt **arī tad, kad pārlūkprogramma nav atvērta**.
- Kopš **v1.48.2**, kamēr ierakstīšana ir ieslēgta, Toolkit vaicā pļāvējam **aptuveni reizi 2 sekundēs** ierastā 30 vietā, kad neviens neskatās, — tik ātri, cik pļāvējs atbild. Tas ir svarīgi: agrāk žurnāls rādīja, cik bieži vaicāja *Toolkit*, nevis cik bieži *jūsu pļāvējs* ziņoja, tāpēc ātri ziņojošs pļāvējs izskatījās identisks lēni ziņojošam. **Kamēr tas ir ieslēgts, tas patērē manāmi vairāk datu — izslēdziet to, kad esat beiguši tvert.**
- Šķirojiet to, filtrējiet pēc GPS vai LoRa, **📋 kopējiet** to vai **eksportējiet uz CSV vai TXT** — lejupielāde atbilst tam, kurā cilnē atrodaties.
- Katra rinda sākas ar **Pļāvējs** — kura mašīna to radīja, lai vairāku mašīnu žurnāli paliktu atšķirami — kam seko **Statuss**: ko šis pļāvējs darīja tajā brīdī (Pļauj, Pauzē, Dodas uz staciju, Uzlādējas, Tālvadība un tā tālāk). Statuss ir konteksts, kas nepieciešams pārējai rindai. Vāja pozīcija, kamēr pļāvējs stāv stacijā zem jumta karnīzes, ir normāla; tie paši skaitļi **pļaušanas** laikā ir tā kļūme, ko jūs meklējat. Abas kolonnas ir arī CSV un TXT lejupielādēs, ar statusu, kas izrakstīts vārdiem.
- Tad parauga laiks un rādījumi: fiksācijas kvalitāte kā pļāvēja paša karodziņš (**Poz. kval.**) un kā Toolkit spriedums (**Fiksācija** — karodziņš, ko paceļ svaigs RTK uztvērēja rādījums; vērtība, ko vērtē precizitātes uzraugs) blakus, precizitāte, korekciju vecums, LoRa caurlaidība katram kanālam, bāzes stāvoklis un kļūdu līmenis, **satelītu kopskaits un skaits pa joslām (L1/L2/L5)**, **signāla un trokšņa attiecība pa joslām**, **radio traucējumi (CW)** un **uztvērēja pastiprinājums (PAG)** katram kanālam, kā arī pozīcija.
- Žurnāli, ko ierakstījāt **pirms v1.41.1**, arī rāda abas kolonnas — statuss vienmēr tika ierakstīts, tas vienkārši netika parādīts. Nekas nav jāieraksta no jauna.

> Neesat drošs, ko kolonna nozīmē? **📖 glosārijs** (blakus versijai galvenē) definē katru
> no tām, atšifrē katru saīsinājumu un izskaidro visus 113 pļāvēja kļūdu un brīdinājumu kodus.

Ja jūsu pļāvējs nejauši zaudē savu RTK savienojumu un klīst, ieslēdziet ierakstītāju un ļaujiet tam darboties —
pēc tam eksportējiet laika logu ap notikumu. Skatiet arī automātisko **zudumu žurnālu**
**[RTK un savienojuma karstuma kartēs](RTK-and-Link-Heat-Maps-lv)**, kas fiksē zudumus pats, jums neskatoties.

## Telemetrijas vēsture un lauku skeneri 🧰

Ritoša pļāvēja datu vēsture, kā arī izpētes rīki, kas skenē reāllaika datus, meklējot jaunus vai
nezināmus laukus — tā šis rīkkopums turpina augt, mainoties pļāvēja programmaparatūrai.
**📋 Kopēt** paņem pilnu skenēšanas izvadi.

Tie ir tikai nolasīšanas novērošanas rīki. Tos ir droši palaist, un tie neko nemaina uz pļāvēja.

## Ko sūtīt ar kļūdu ziņojumu

1. Jūsu **versija** (parādīta galvenē).
2. **Notikumu žurnāla** kopija, kas aptver laiku, kad radās kļūme.
3. Ko jūs sagaidījāt salīdzinājumā ar to, kas notika, un laiks, kad tas notika.
4. Ja tas ir saistīts ar RTK/savienojumu: **RTK žurnāla eksports**.

> ⚠️ **Pirms ielīmēšanas kaut kur publiski:** šie eksporti var saturēt jūsu **GPS koordinātas**,
> kas ir jūsu īpašuma atrašanās vieta. Neielīmējiet neapstrādātus kartes vai pozīcijas datus publiskā
> problēmas ziņojumā. Skatiet **[Kļūdu un drošības problēmu ziņošana](Reporting-Bugs-and-Security-lv)**.
