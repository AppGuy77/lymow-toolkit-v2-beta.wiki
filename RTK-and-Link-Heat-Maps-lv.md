🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](RTK-and-Link-Heat-Maps-lt) · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# RTK un savienojuma karstuma kartes

Divi neatkarīgi karstuma slāņi kartē, katram savi ⚙️ iestatījumi. Rādiet vienu, abus vai
nevienu. Tie ir 🧰 pieejami tikai Toolkit, tie tiek veidoti no **katras jūsu pļaušanas**, un tie nepalielina
**mākoņa lietojumu** — dati jau tāpat plūst.

Tie atbild uz diviem dažādiem jautājumiem, un zināt, kurš ir kurš, ietaupa daudz minēšanas.

## Vispirms — divas lietas, kas var noiet greizi

Jūsu pļāvējs nosaka savu pozīciju ar **RTK GPS**: tas saņem satelītu signālus *un* korekciju
plūsmu no jūsu **RTK bāzes stacijas**, kas tiek sūtīta pa **LoRa radiosavienojumu**. Abiem jādarbojas.

| Slānis | Jautājums, uz ko tas atbild | Tipisks slikta plankuma cēlonis |
|---|---|---|
| 🛰 **Precizitātes karte** | *Vai pļāvējs šeit pietiekami labi redz debesis?* | Koki, ēkas, žogi, signāls atlecot no sienām |
| 📡 **Savienojuma karte** | *Vai pļāvējs šeit joprojām dzird bāzes staciju?* | Attālums, reljefs, siena vai nogāze starp bāzi un pļāvēju |

**Pļāvējs, kas noklīst ārpus robežām, parasti ir savienojuma, nevis precizitātes problēma.** Kad
radiosavienojums pārtrūkst, korekcijas vairs nepienāk un pozīcija sāk aizdreifēt.

## 🛰 Precizitātes karte

Krāsains režģis, kas rāda, cik laba visā jūsu īpašumā ir **satelītu (RTK) pozīcija** —
asa / pasliktināta / vāja.

Izmantojiet to, lai:

- **Novietotu RTK bāzi.** Pārvietojiet to, pļaujiet, salīdziniet. Šis ir ātrākais veids, kā atrast tiešām
  labāku vietu, nevis minēt.
- **Atrastu problemātiskus stūrus** — to vienu dobi zem kokiem, kur tas vienmēr sāk raustīties.
- **Izlemtu, kur atslābināt vai pastiprināt limitus** (zemāk).

## 📡 Savienojuma karte

Cik veselīgs katrā vietā ir **bāzes ↔ pļāvēja radiosavienojums**. Tieši šī atrod
**sakaru nedzirdes zonas** un jūsu iekārtojuma īstās **darbības attāluma un reljefa robežas**.

Ja tāls stūris šeit ir konsekventi sarkans, nekāda GPS regulēšana nepalīdz — pļāvējs tur nedzird
savu bāzi. Pārvietojiet bāzi augstāk vai centrālāk vai samierinieties, ka šim stūrim vajadzīga cita
pieeja.

## Kā tās lasīt

- Abas piešķir **lielāku svaru nesenajiem gājieniem**, tāpēc **noturīga** mirusī zona skaidri izceļas,
  bet vienreizējs uzplaiksnījums izzūd. Tas ir apzināti — tas neļauj vienai sliktai pēcpusdienai
  neatgriezeniski notraipīt karti.
- **Turiet kursoru jebkur**, lai nolasītu precīzus skaitļus par to vietu.
- **Izvēlieties savas krāsas** katrai joslai no paletes — nekādu hex kodu rakstīšanas.
- Tās iekrāso tikai tur, **kur pļāvējs patiešām ir braucis**. Tukši laukumi nozīmē, ka datu vēl nav, nevis
  labus datus.

## 📡 Automātisks savienojuma zudumu žurnāls 🧰

Ja jūsu pļāvējs **nejauši zaudē RTK savienojumu un pazūd bezsaistē** — un tad pēc dažām minūtēm atgriežas,
dažreiz pēc noklīšanas ārpus robežām — tas to jūsu vietā notver.

Toolkit **pats ieraksta katru zudumu un atkopšanos**, norādot:

- **laika zīmogu**
- **vietu**, kur tas notika
- **savienojuma vērtības** tajā brīdī

Tā rets, nejaušs savienojuma zudums tiek notverts, **jums nesēžot un neskatoties diagnostikas
ekrānā, gaidot to**. Lasiet to sadaļā **Savienojuma karte ⚙️**.

Šī ir visnoderīgākā lieta, ko pievienot, ziņojot par problēmu “mans pļāvējs nepārtraukti pazūd
bezsaistē”.

## 🛰 RTK precizitātes limiti katrai zonai 🧰

Jūs varat iestatīt, **cik precīzai jābūt GPS pozīcijai, pirms Toolkit aptur pļāvēju** — un iestatīt to
**atsevišķi katrai zonai vai kanālam**.

Kāpēc tas ir svarīgi: viens globāls slieksnis uzspiež neiespējamu izvēli, ja jūsu īpašums ir jaukts.
Pietiekami stingrs joslai gar ceļu nozīmē, ka pļāvējs pastāvīgi apstājas atklātā laukā;
pietiekami vaļīgs laukam nozīmē nekādu īstu aizsardzību tur, kur tā ir svarīga.

Tāpēc:

- **Vaļīgāk** plašos, atklātos laukumos, kur mirklis dreifēšanas ir nekaitīgs.
- **Stingrāk** ceļa, nolaiduma, dīķa vai puķu dobes tuvumā.
- Tur, kur zonas **pārklājas**, ir spēkā **stingrākais** limits.
- Ap staciju ir **rādiuss, kurā pārbaude tiek izlaista**, jo tieši pie stacijas pozīcija parasti
  ir vāja — bez šīs atlaides zonas aizsargs neļautu pļāvējam vispār izbraukt.

**Kā to iestatīt:** **vispirms** atlasiet zonas vai kanālus kartē, tad atveriet ⚙️, iestatiet
vērtību un nospiediet **Saglabāt ierobežojumu izvēlētajām**. Saglabātie ieraksti rāda 📍 nozīmīti, kad turat virs tiem kursoru
kartē. **Noņemt pārrakstīšanu izvēlētajām** atgriež tos pie globālā limita. Ja nekas nav atlasīts,
iestatītā vērtība *ir* globālais limits.

### Skaitļu iestatīšana

Limits un stacijas rādiuss izmanto **▼ ▲ pogas ar lodziņu, kurā var ierakstīt**, nevis slīdni. Turiet
pogu, lai pārvietotos ātri; solis kļūst smalkāks, jo mazāks ir skaitlis, tāpēc 0,05 m ir tikpat viegli
trāpīt kā 87 m — ko slīdnis pāri visam diapazonam nekad nespētu, jo īpaši ar īkšķi.

**Abi sniedzas līdz 100 m.** Zālienam tas izklausās absurdi, un zālienam tā arī ir. Tas pastāv stacijām
garāžā, šķūnī vai aiz mājas nostūrī, kur pļāvējs var ziņot *desmitiem metru* nenoteiktības, līdz
izbrauc atklātā vietā. Iestatīt tik augstu limitu būtībā nozīmē pateikt
“šeit nesargā” — kas ir tieši pareizi vietā, kur pļāvējs tik un tā navigē pēc kameras.

> **Ja kaut kur esat iestatījis vaļīgu limitu un tas joprojām apstājas**, pārliecinieties, ka jums ir v1.39 vai
> jaunāka. Pirms tam ļoti vājš rādījums lika Toolkit uzreiz aptvert lielāko daļu jūsu īpašuma
> un pēc tam lietot stingrāko limitu, ko tas jebkur atrada — tāpēc vaļīgais limits, ko iestatījāt tieši
> tai vietai, nekad nevarēja stāties spēkā. Uzvar limits vietai, kurā pļāvējs patiešām atrodas tagad.

## 📡 Savienojuma (LoRa) pauzēšana katrai zonai 🧰

Tā pati doma, attiecināta uz **radiosavienojumu** — un lielākajai daļai cilvēku šī ir noderīgākā.

LoRa mirušie punkti seko **reljefam**, nevis jūsu zālienam. Aiz šķūņa, lejup pa nogāzi, aiz akmens
sienas: savienojums tur pārtrūkst ik reizi, un daudzās no šīm vietām pļāvējs turpina
lieliski sekot līdzi pēc kameras. Apturēt pļaušanu tur nav drošība, tas ir tikai
pārtraukums. Bet divas zonas tālāk, blakus ceļam, savienojuma zudums patiešām ir iemesls apstāties.

Tāpēc katrai zonai un kanālam var iestatīt vienu no trim uzvedībām:

| Uzvedība | Kas tur notiek |
|---|---|
| **Pauzēt kā parasti** (noklusējums) | Izmanto jūsu globālo savienojuma aizsarga iestatījumu |
| **Tikai pie pilnīga pārrāvuma** | Īsts pārrāvums joprojām aptur; tikai *vājš* savienojums **šeit** tiek ignorēts |
| **Nekad neapturēt šeit** | Savienojuma aizsargs šai vietai ir pilnībā izslēgts |

- Atlasiet zonas/kanālus kartē, atveriet 📡 **Savienojuma karte ⚙️**, izvēlieties uzvedību, nospiediet
  **Saglabāt uzvedību izvēlētajām**. Saglabātās vietas, turot virs tām kursoru, rāda 📡 nozīmīti.
- Tur, kur pļāvējs vienlaikus varētu būt vairākās, ir spēkā **stingrākā** izvēle — atbrīvojums
  nekad nepārraksta stingrāku kaimiņu.
- Zonas iestatījums var būt tikai *vaļīgāks* par jūsu globālo, nekad stingrāks.
- **Izlaist stacijas tuvumā** darbojas arī šeit, tā paša iemesla dēļ kā precizitātes aizsargam: stacija
  ēkā ir pastāvīga mirusī vieta, un apturēšana tur atstāj pļāvēju iestrēgušu tieši tajā vienā vietā, no kuras
  tam ir jāspēj izbraukt.

> **Sāciet šauri.** Atbrīvojiet konkrēto mirušo vietu, ko esat apstiprinājis savienojuma kartē — nevis
> veselu īpašuma pusi. Aizsargs pastāv tāpēc, ka pļāvējs, kas zaudē korekcijas, var noklīst ārpus
> robežām, un katrs atbrīvojums ir vieta, kur tas nevar notikt.

Aizsargi, kas rīkojas ar visu šo — apturot un turpinot pļaušanu — ir
**[Drošības aizsargu un automātiskās atkopšanas](Safety-Guards-and-Auto-Recovery-lv)** lapā.

## Praktiska darba gaita

1. **Pļaujiet normāli nedēļu vai divas.** Ļaujiet abām karstuma kartēm aizpildīties.
2. **Vispirms apskatiet savienojuma karti.** Jebkurš konsekventi slikts laukums ir bāzes novietojuma vai reljefa
   problēma — atrisiniet to, pirms regulējat jebko citu.
3. **Tad apskatiet precizitātes karti.** Noturīgi vāji plankumi zem kokiem vai gar māju ir
   fizika; plānojiet ap tiem.
4. **Iestatiet precizitātes limitus katrai zonai** — stingri tur, kur kļūda maksā dārgi, vaļīgi tur, kur ne.
5. **Atbrīvojiet apstiprinātos LoRa mirušos punktus** — tos, ko savienojuma karte katru reizi rāda sarkanus, kur jūs
   zināt, ka pļāvējs turpina bez problēmām. Vispirms izmantojiet *Tikai pie pilnīga pārrāvuma*; ķerieties pie *Nekad neapturēt šeit*
   tikai tur, kur pat pilnīgs pārrāvums nesagādā nepatikšanas.
6. **Ieslēdziet aizsardzības** katras siltuma kartes ⚙️ logā, lai pļāvējs tiešām apstātos, nevis pļautu akli. Katra
   aizsardzība darbojas patstāvīgi — Iestatījumos nekam nav jābūt ieslēgtam, un logs tiešraidē rāda, ko aizsardzība
   redz un ko tā darītu.
7. **Pārbaudiet savienojuma zudumu žurnālu** pēc jebkura “tas atkal pazuda bezsaistē” gadījuma.

## Saistīts

- Tiešraides skaitļi un RTK ierakstītājs: **[Papildu dati](Advanced-Data-Tab-lv)**
- Kas aptur un turpina pļaušanu: **[Drošības aizsargi](Safety-Guards-and-Auto-Recovery-lv)**


## 🛰 Float un bez pozīcijas laukumi *(v1.46)*

Divas papildu krāsas līdzās trim precizitātes krāsām, ko ieslēdz kopā ar **Rādīt Float / bez pozīcijas
laukumus**. Tās atbild uz citu jautājumu nekā precizitātes krāsas: nevis *cik cieša bija pozīcija*, bet
*vai vispār bija izmantojama pozīcija*.

- **Aptuvena (Float) pozīcija** — pļāvējam tur izdevās tikai daļēja pozīcija, aptuveni 40 cm centimetru vietā.
  Parasti koki, siena vai jumts, kas ierobežo debesu redzamību.
- **Nav fiksācijas** — nav RTK risinājuma: vai nu no satelītiem nekā, vai tikai parasts GPS,
  metru precizitātē — pļaušanai līdz robežai tikpat nederīgs.

**Bezpozīcijas vietas pirms v1.46 nekad netika ierakstītas.** Tām nav precizitātes rādījuma, ko saglabāt, tāpēc
karte tās vienkārši atmeta — kas nozīmēja, ka viena lieta, ko visvairāk vērts redzēt, bija tā vienīgā, kā trūka. Tās
tagad tiek ierakstītas, un tās **neietekmē** vidējos un sliktākā gadījuma precizitātes rādītājus, kas parādīti
karstuma kartes iestatījumos, jo tās nekad nemērīja precizitāti.

Šīs divas krāsas tiek zīmētas **virs** precizitātes krāsām, tāpēc bezpozīcijas plankums nekad nav paslēpts zem
kādas no tām. Tās darbojas arī atsevišķi: izslēdziet precizitātes karti un atstājiet šīs ieslēgtas, un būs redzami tikai Float
un bezpozīcijas laukumi.
