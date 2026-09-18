🌐 [🇬🇧 English](Troubleshooting) · [🇳🇱 Nederlands](Troubleshooting-nl) · [🇩🇪 Deutsch](Troubleshooting-de) · [🇫🇷 Français](Troubleshooting-fr) · [🇪🇸 Español](Troubleshooting-es) · [🇩🇰 Dansk](Troubleshooting-da) · [🇫🇮 Suomi](Troubleshooting-fi) · [🇸🇪 Svenska](Troubleshooting-sv) · [🇨🇿 Čeština](Troubleshooting-cs) · [🇸🇰 Slovenčina](Troubleshooting-sk) · [🇭🇺 Magyar](Troubleshooting-hu) · [🇪🇪 Eesti](Troubleshooting-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Troubleshooting-lt) · [🇮🇹 Italiano](Troubleshooting-it) · [🇵🇹 Português](Troubleshooting-pt)

# Problēmu novēršana

Sāciet šeit. Lielākā daļa problēmu iekrīt kādā no šīm grupām.

---

## Karte izskatās nepareiza, vai mans pļāvējs tajā nav redzams

**Pirms v1.49.1**, ja jūsu pļāvēja paša karte vēl nebija pienākusi, Toolkit varēja uzzīmēt **agrāk saglabātu
rezerves kopiju** — dažkārt vairākus mēnešus vecu — neko par to nenorādot. Tā vairs nenotiek:
rezerves kopijas tiek izmantotas tikai atjaunošanai. Ja karti nevar parādīt, Toolkit tagad pasaka, kāpēc
(pļāvējs guļ, atjauno savienojumu, cita lietotne tur jūsu konta mākoņa savienojumu vai pierakstīšanās beigusies),
un, kad tas rāda kopiju no jūsu Lymow konta, tas pasaka, cik veca šī kopija ir.

**Trūkstoša pļāvēja ikona** uz citādi pareizas kartes bija atsevišķa kļūme, arī novērsta v1.49.1:
pļāvējs, kas stāvēja savas kartes sākumpunktā, ziņoja pozīciju tā, ka karte to atmeta. Ja ikonas
pēc atjaunināšanas joprojām nav, karte tagad pasaka, ka pozīcija nav ziņota — daži
pļāvēji to ziņo tikai pļaušanas laikā.

## „Refresh Token has expired” / Toolkit izskatās savienots, bet nekas nestrādā

Jūsu Lymow pierakstīšanās derīgums beidzās. Lymow mākonis katrai pierakstīšanās reizei dod aptuveni mēneša derīguma termiņu, un
nekas šeit to nevar pagarināt.

**Kopš v1.49** Toolkit to pasaka un pats parāda pierakstīšanās ekrānu ar aizpildītu e-pastu un
reģionu — pierakstieties, un viss. Atzīmējiet **Palikt pierakstītam**, kamēr esat tur, un tas
vairs nejautās ([kā tas tiek aizsargāts](First-Run-and-Sign-In-lv)).

**Uz v1.48.2 un vecākām** tam nebija iespējas jums to pateikt: pļāvēju saraksts neielādējās, pogas neko nedarīja,
un risinājums bija **Izrakstīties** (augšējā labajā stūrī) un pierakstīties no jauna — vienīgā darbība, kas notīrīja saglabāto
pierakstīšanos.

Nekas pļāvējā netiek ietekmēts, un saglabātā saite piekļuvei no ārpus mājām turpina strādāt, tāpēc varat
pierakstīties, lai kur atrastos.

## 🌐 Nevaru atvērt informācijas paneli vispār

**1. Vai tas patiešām darbojas?**

| Platforma | Pārbaude |
|---|---|
| Windows | `Get-Service LymowToolkit` programmā PowerShell — vai lietojiet ikonu **Lymow Tray** |
| Linux | `sudo systemctl status lymow` |
| macOS | vai `./lymow` Terminal logs joprojām ir atvērts? |
| Docker | `docker compose ps` un `docker compose logs --tail 50` |
| Home Assistant | papildinājuma lapā jābūt **Started** |

**2. Vai pats resursdators to sasniedz?**

```bash
curl -v http://localhost:8787
```

- **Strādā lokāli, neizdodas no citām ierīcēm** → ugunsmūris vai nepareiza IP → sadaļa zemāk.
- **Neizdodas arī lokāli** → pārbaudiet žurnālus:
  - Windows: `C:\ProgramData\Lymow\logs\service.log`
  - Linux: `sudo journalctl -u lymow -n 50`
  - Docker / HA: `docker compose logs --tail 50` / papildinājuma cilne **Log**
  - Meklējiet `Uvicorn running on http://0.0.0.0:8787` — ja šīs rindas nav, tas nekad
    nestartēja, un kļūda virs tās pasaka, kāpēc.

**3. Lietojat Docker, un tas strādā uz `localhost`, bet no tālruņa tiek noraidīts?**
Gandrīz noteikti lietojat nepareizo compose failu. Linux/NAS/Pi lieto `docker-compose.yml`;
macOS/Windows Docker Desktop lieto `docker-compose.desktop.yml`. Skatiet
**[Instalēšana ar Docker](Install-Docker-lv)**.

---

## 📱 Strādā datorā, bet ne no mana tālruņa

1. **Pareizā adrese?** Lietojiet datora **lokālā tīkla IP**, nevis `localhost`:
   `ipconfig` (Windows) · `hostname -I` (Linux) · System Settings → Wi-Fi → Details (macOS).
2. **Tas pats Wi-Fi?** Tālruņiem patīk klusām pārslēgties uz mobilo tīklu vai uz viesu tīklu, kas
   ir izolēts no pārējā lokālā tīkla.
3. **Ugunsmūris** — parastais vaininieks:
   - **Linux:** `sudo ufw status verbose`; ja 8787 nav atļauts:
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
   - **Windows:** apstipriniet Docker/Windows uzvedni vai paaugstinātā PowerShell:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`
     (`.msi` instalētājs šīs kārtulas pievieno jūsu vietā — ja tās noņēmāt, šī komanda tās atjauno.
     8788 pārnes WiFi kameras attēlu uz pārlūkiem citos jūsu tīkla datoros.)
   - **macOS:** System Settings → Network → Firewall → atļaut ienākošos savienojumus.

---

## 🔑 Pierakstīšanās problēmas

**Mans pļāvējs neparādās sarakstā.**
Deviņos gadījumos no desmit vainīgs ir **nepareizs reģions**. Lietojiet **Izrakstīties** galvenē, pēc tam pierakstieties
vēlreiz, izvēloties **ASV**, **Eiropa**, **Sidneja** vai **Honkonga** — atkarībā no tā, kurā tika izveidots jūsu Lymow
konts.

**Pierakstīšanās ar Google vai Apple nepabeidzas.**
- Skatāties no **tālruņa vai cita datora**? Pierakstīšanās pārlūkprogramma darbojas **Toolkit
  datorā**, tāpēc jūsu tālruņa paroļu pārvaldnieks nevar automātiski aizpildīt — ierakstiet paroli vienreiz.
- **Apple no tālruņa vai cita datora:** izmantojiet sava Apple konta e-pasta adresi un paroli, kā arī
  6 ciparu kodu. Apple opcija **Pierakstīties ar iPhone** tiek piedāvāta tikai tad, ja pierakstāties
  pašā Toolkit datorā.
- Tas, ka pierakstīšanās logs **aizveras pats**, ir normāli. Atgriezieties Toolkit cilnē; parasti
  jūs jau esat pierakstījies.
- Uz **Linux servera bez ekrāna** pierakstīšanās izmanto iebūvētu Chromium. Ja to nevarēja instalēt,
  tā vietā lietojiet **e-pastu/paroli** — tai nekas no tā nav vajadzīgs.
- Skatiet **[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**.

**Aizmirsu informācijas paneļa paroli.**
Lietojiet **Aizmirsāt paroli?** bloķēšanas ekrānā. Tas notīra paroli, lai varētu iestatīt jaunu, un drošības
nolūkos arī izraksta Toolkit no jūsu Lymow konta — lai neviens nevarētu piekļūt jūsu pļāvējam tikai ar
jaunu paroli. Pēc tam jūs no jauna pierakstāties Lymow; jūsu kartes, rezerves kopijas un iestatījumi tiek saglabāti.

Kamēr neesat atkal pierakstījies Lymow, plānotās pļaušanas un drošības aizsargi ir apturēti.

---

## 🔌 „Šo kontu izmanto cita lietotne” / tas visu laiku atvienojas

**Lymow mākonis atļauj vienu savienojumu uz kontu.** Ja oficiālā tālruņa lietotne, otra
Toolkit instalācija (piemēram, NAS *un* Home Assistant papildinājums) vai cita integrācija ir pierakstījusies
vienlaikus, tās pamīšus izmet viena otru bezsaistē.

Toolkit to atpazīst un rīkojas saudzīgi — pasaka to galvenē, atkāpjas,
nevis cīnās par savienojumu, un ieraksta katru pārrāvumu **Notikumu žurnālā**. Tādas komandas
kā gaismas slēdzis pārdzīvo īsu pārrāvumu, nevis neizdodas.

**Risinājums:** darbiniet **vienu** Toolkit instanci un aizveriet oficiālo Lymow lietotni, kad to
aktīvi nelietojat.

Galvene arī atšķir **„atjauno savienojumu…”** no vesela dīkstāves savienojuma, lai varētu
atšķirt īstu problēmu no vienkārši klusa brīža.

---

## 🎯 Zona pļauj ar nepareizu rakstu vai iestatījumiem

Pirms v1.50.3 pļaušanas sākšana varēja klusām izdzēst daļu no zonas saglabātajiem iestatījumiem
pļāvējā (pļāvējs aizstāj zonas iestatījumus pilnībā, bet Toolkit rakstīja tikai daļu) —
zona ar pielāgotu leņķi tā vietā pļāva globālo rakstu. v1.50.3 labo rakstīšanu, bet zona,
kas jau bija izdzēsta, paliek izdzēsta, līdz to ieraksta vēlreiz: **atveriet šīs zonas iestatījumus un
vienreiz nospiediet Saglabāt**. Notikumu žurnāls tad rāda „Zonas iestatījumi nosūtīti” un „Zonas iestatījumi apstiprināti
pļāvējā” ar visu, ko zona patiešām izmantos.

## 📷 Kamera neieslēdzas

1. **Vai pļāvējs ir nomodā?** Stacijā guļošs pļāvējs nevar barot kameru. Pamodiniet to un mēģiniet,
   kad pļāvējs ir **ārpus stacijas**.
2. **Wi-Fi vai 4G.** Bezmaksas Wi-Fi kameras ceļš darbojas tikai tad, kad **Toolkit ir tajā pašā
   tīklā, kur pļāvējs**. Instalēts citur, kamera vienmēr izmanto **4G — mobilos datus**.
   Statusa rinda pasaka, kuru lietojat.

2b. **JŪSU RŪTERIM JĀATĻAUJ MULTIRAIDE.** Tas ir vienīgais biežākais cēlonis tam, ka „Wi-Fi kamera
   nekad nesavienojas, tā vienmēr pāriet uz 4G” — un tas izskatās tieši kā sabojāta kamera, gan
   Toolkit, **gan** oficiālajā Lymow lietotnē. Wi-Fi kamera ir **tiešs savienojums starp jūsu
   tālruni/datoru un pļāvēju**, un abi atrod viens otru ar **multiraidi** (mDNS). Ja jūsu rūteris
   bloķē vai apgriež multiraidi starp bezvadu ierīcēm, tie nekad nevar satikties, tāpēc attēls nekad
   nesākas. Pārbaudiet rūterī šos iestatījumus (nosaukumi atšķiras pēc zīmola):

   | Iestatījums | Iestatiet uz |
   |---|---|
   | **Enable multicast routing** (LAN → IPTV) | **Enable** |
   | **IGMP Snooping** (Wireless → Professional) | **Enable** |
   | Default IGMP version | IGMP v3 |
   | Enable Fast Leave | Enable |

   Strādājošs piemērs (Asus/Asuswrt-Merlin): *multicast routing = Enable, IGMP Snooping = Enable,
   IGMP v3, Fast Leave = Enable, UDP Proxy = 0*. **IGMP Snooping IZSLĒGŠANA salauž Wi-Fi
   kameru** — tam jābūt IESLĒGTAM kopā ar multicast routing.

   Pārliecinieties arī, ka pļāvējs un jūsu tālrunis/dators ir **vienā tīklā** — nevis viesu vai IoT
   tīklā, ko lielākā daļa rūteru apzināti izolē no visa pārējā.

   Kad tā notiek, ne ar jūsu pļāvēju, ne ar Toolkit nekas nav nepareizi: **4G turpina strādāt**, jo
   tas iet ārā caur mākoni, nevis pa jūsu tīklu.

2c. **VĀJŠ Wi-Fi signāls ir cita problēma.** Ja Toolkit saka *„WiFi signāls pārāk vājš video”*
   ar rādījumu **-75 dBm** vai zemāku, neviens rūtera iestatījums nepalīdzēs — pļāvēja paša
   Wi-Fi ir pārāk vājš, lai pārraidītu video no vietas, kur tas stāv. Pārvietojiet pļāvēju tuvāk, pievienojiet
   piekļuves punktu / pastiprinātāju pie zāliena vai kamerai lietojiet 4G. (Telemetrija un komandas ir
   niecīgas un pārdzīvo vāju savienojumu ilgi pēc tam, kad video apstājas.)
3. **Piespiedu izvēle.** Vadīkla **Kameras savienojums** (Auto / WiFi / 4G) ļauj izvēlēties. Ja jūsu
   pļāvējs vienmēr darbojas tikai mobilajā tīklā, iestatiet **4G**. Izvēle attiecas uz katru pļāvēju atsevišķi un
   ir kopīga cilnei Tālvadība, Pārskata kamerai un režģim, katrā ierīcē, no kuras piesakāties.
3b. **Noraidīts attēls pasaka, kāpēc.** Kad Toolkit WiFi attēlu nerāda, statuss nosauc iemeslu — piemēram, ka
   pļāvējs vēl nav ziņojis savu adresi un mākoņa ieraksts par to ir cita pļāvēja adrese — un tas mēģina vēlreiz
   pats, tiklīdz pļāvējs atbild. Vispārīgais padoms „tas pats tīkls / multicast“ parādās tikai tad, ja nekas
   vispār neatbildēja.
3c. **„Caur Toolkit” ir relejs** (v2.1.8). Ārpus mājām, caur Home Assistant vai Nabu Casa, kā arī tad, kad
   tiešais savienojums neizveidojās, Toolkit paņem kameras attēlu jūsu mājas tīklā un pārraida to jums.
   Ja statuss saka *„WiFi caur Toolkit noraidīts: …”*, vārdi aiz tā ir paša Toolkit iemesls — piemēram,
   ka datu disks ir pilns (Toolkit nosauc savu brīvo vietu). Ja iPhone rāda **„Pieskarieties, lai sāktu
   tiešraides attēlu”**, tas nozīmē, ka pats tālrunis bloķēja automātisko atskaņošanu (enerģijas taupīšanas
   režīms): pieskarieties tam. Windows dators, kas lapu atver ar vienkāršu `http://`, releju atskaņo pa WebRTC
   caur Toolkit datora portu 8788; *„nevarēja sasniegt Toolkit datora video portu”* nozīmē, ka šis ports ir
   bloķēts Toolkit datora ugunsmūrī (Windows instalētājs to atver; Docker Desktop vajag `8788` kartējumus no
   compose faila).
4. **Tas pats vienreiz mēģina vēlreiz** uz 4G, pēc tam skaidri pasaka, ka nevarēja startēt, nevis
   griežas mūžīgi. Straume, kas pārtrūkst vidū, saka **„savienojums zudis”**.
5. **Uz macOS vai Linux pirms v1.44.0 Wi-Fi kamera nedarbojās nemaz.** Tai vajadzīgs
   komponents (ffmpeg) netika instalēts, tāpēc tā klusām pārgāja uz **4G — mobilajiem datiem** katrā
   sesijā. Atjaunināšana to novērš — un kopš v1.50.2 ffmpeg vispār netiek lietots: Wi-Fi kamera darbojas ar
   daudz mazāku palīgu (go2rtc), ko instalētājs iestata jūsu vietā un pasaka, ja nevar.
6. **Uz macOS instalējiet ar `sudo`.** Bez tā Toolkit darbojas kā parasta fona lietotne,
   un macOS liedz tādām sasniegt ierīces jūsu tīklā — kamera neizdodas ar
   **„No route to host”**, lai gan pļāvējs ir sasniedzams. Skatiet
   **[Instalēšana macOS](Install-macOS-lv)**.

Kopš v1.44.0 Toolkit pasaka, *kāpēc* kamera neizdevās, nevis vienmēr vaino Wi-Fi — trūkstošs
komponents, nesasniedzams pļāvējs un noraidīta straume tagad tiek aprakstīti atšķirīgi.

Skatiet **[Tālvadības cilne](Remote-Tab-lv)**.

---

## 🌍 QR kods rāda tikai manu lokālo IP adresi

Tālruņa ekrāns rāda `http://192.168.x.x:8787`, un saite piekļuvei no ārpus mājām nekad neparādās.

Attālajai saitei vajadzīga maza palīgprogramma. Tā ir iekļauta Windows, Docker un Home Assistant,
un tiek lejupielādēta, instalējot uz **Linux vai macOS** — tāpēc, ja šī lejupielāde nepabeidzās, attālā
piekļuve nekad nevarēja sākties. Pirms **v1.46.3** nekas to nepateica, un tāpēc tas izskatījās tā, it kā
saite vienkārši būtu lēna.

**Atjauniniet uz v1.46.3 vai jaunāku.** Toolkit instalē palīgu pats startējot un katru reizi, kad
atkal ieslēdzat attālo piekļuvi, pārbauda, ka tas strādā, pirms to lieto, un tālruņa ekrāns tagad pasaka,
vai tas lejupielādējas vai kāpēc nevar startēt. Manuāli nekas nav jāinstalē.

Vēl divas lietas, ko vērts pārbaudīt: lai saite tiktu izveidota, jums jābūt **pierakstījušamies savā Lymow kontā**,
un slēdzim **Attālā piekļuve** (blakus QR pogai) jābūt ieslēgtam. Pilnas detaļas sadaļā
**[Attālā piekļuve un tālrunis](Remote-Access-and-Phone-lv)**.

---

## 🔁 Attālās piekļuves zīme nepārtraukti mainās starp „Sāk“ un „Pakalpojums nedarbojas“

Zīme pie slēdža **Attālā piekļuve** ik pa pāris sekundēm mainās starp ⌛ Sāk un ❌ Pakalpojums nedarbojas — un tomēr mower-xxxx adrese jūsu tālrunī joprojām atveras.

Pirms **v2.5.1-beta** relejs glabāja tikai vienu atslēgu uz Lymow kontu. Ja vienā kontā bija pierakstījušies divi Toolkit — Home Assistant papildinājums un dators, vai jauns dators, kamēr vecais vēl darbojas —, katrs apmēram katras 30 sekundes izmeta otru no releja, un jūsu adrese turpināja darboties no tā, kurš tajā brīdī to turēja. Mirgojošais Toolkit bija tas, kuru noraidīja.

**Atjauniniet uz v2.5.1-beta vai jaunāku.** Tagad abi Toolkit paliek reģistrēti, un zīme pasaka, kas patiesībā notiek: „**Relejs noraidīja atslēgu — reģistrē atkal**“ apmēram 30 sekunžu laikā sakārtojas pats; „**Adresi izmanto cits šī konta Toolkit**“ nozīmē, ka jūsu adresi tur otrs Toolkit (vienlaikus to var turēt tikai viens, un šis pārbauda atkal katras 30 sekundes); „**Relejs nav sasniedzams**“ nozīmē, ka šis dators šobrīd nevar sasniegt releja serveri. Ja gribējāt darbināt tikai vienu Toolkit, izrakstieties no tā, kuru vairs nelietojat, vai atinstalējiet to. Visa informācija: **[Attālā piekļuve un tālrunis](Remote-Access-and-Phone-lv)**.

---

## 🗓️ Plānotā pļaušana nenotika

Iespējamības secībā:

1. **Toolkit nedarbojās** — dators izslēgts, miega režīmā, pakalpojums apturēts, konteiners nedarbojas.
   Grafiki tiek izpildīti no *jūsu datora*. Tas ir cēlonis numur viens.
2. **Laika josla** — **Iestatījumi → Laika josla** (sava sadaļa kopš v1.45.0); grafiki tiek izpildīti
   šajā vietējā laikā, nevis pārlūkprogrammas vai Toolkit ierīces laika joslā.
3. **Pļāvējs nevarēja startēt** — stacijā ar kļūmi, zems uzlādes līmenis vai lietus ar izslēgtu „pļaut lietū”.
4. **Ķēdē saistīts tās pašas dienas uzdevums** joprojām gaidīja, kad beigsies iepriekšējā pļaušana.
5. **Savienojuma konflikts** — skatiet sadaļu augstāk.

**Notikumu žurnāls** sadaļā **[Papildu dati](Advanced-Data-Tab-lv)** pasaka, kurš no tiem tas bija.

---

## 🌱 Svaigums / Kalendārs izskatās nepareizi vai ir lēns

**Pirmajā atvēršanā tas aizņem laiku.** Tas nolasa jūsu **īsto** pļaušanas vēsturi no Lymow
mākoņa, lapu pa lapai. Tas sāk iesilt, tiklīdz savienojaties, un pēc tam kešo. Atstājot
Toolkit darbojamies, tas paliek silts.

**Zona, ko nopļāvu, joprojām ir sarkana.** Svaigums ieskaita tikai zonas, kuru nopļaušanu patiešām ziņojusi **pabeigta**
pļaušana — tas nekad neminas. Pārtraukta pļaušana vai pļaušana, kas neziņoja zonu sarakstu,
neko neiekrāso. Tas ir apzināti: pārlieku optimistisks zaļais ir sliktāks par novecojušu sarkano.

**Viss ir zaļš / viss ir sarkans.** Pārbaudiet dienu sliekšņus sadaļā
**[Iestatījumi](Settings-Tab-lv)** un pamēģiniet pārslēgt **Papildu** (kas iekļauj katru pļāvēju
kontā). Ja joprojām ir acīmredzami nepareizi, to ir vērts
[ziņot](Reporting-Bugs-and-Security-lv).

---

## 🖌️ Nopļautās platības krāsojums izskatās nepareizi

- **Gandrīz nekas nav iekrāsots, lai gan progress rāda 50–60 %?** Tā bija kļūda, novērsta
  **v1.45.1** — [atjauniniet](Updating-lv). Pirms tam Toolkit zīmēja pļāvēja ziņojumu kā tievu
  punktu pēdu, nevis kā tajā aprakstītās platības, tāpēc aizpildījās tikai šauras joslas un
  atklātais zāliens izskatījās neskarts.
- **Krāsojums izskatās daudz tievāks nekā agrāk?** Tas ir apzināti, kopš **v1.45.2**. Agrāk tas tika
  zīmēts apmēram četras reizes par platu — aptuveni 1,7 m plata josla pļāvējam, kas pļauj 16 collas (≈40 cm) —
  un tas paslēpa spraugas. Tagad tas tiek zīmēts pļāvēja īstajā pļaušanas platumā, tāpēc izlaistās joslas un pārklāšanās
  redzamas godīgi. Pati aizpildītā nopļautā platība nav mainījusies; tā nāk tieši no pļāvēja.
- **Viss zaļš, izņemot dažus plankumus zonas iekšpusē?** Šie plankumi ir pareizi — pļāvējs
  ziņo vietas, kas tam bija jāizlaiž (šķēršļi, nesasniedzama zeme), un Toolkit tās
  rāda, nevis izliekas, ka zona ir vienlaidus.
- **Pabeigta zona tagad rāda spraugas, kur agrāk kļuva vienlaidus zaļa?** Tas ir apzināti, kopš
  **v1.48.2**. Agrāk zonas pabeigšana aizpildīja visu tās formu, kas pārkrāsoja arī zemi, kuru
  pļāvējs nekad nesasniedza. Karte tagad rāda tikai to, ko pļāvējs ziņojis nopļāvis, tāpēc
  pabeigta zona var izskatīties plankumaina — un, kur tā ir, arī zāliens ir plankumains.
- Tas rāda **pašreizējo pļaušanas sesiju** un **automātiski notīrās, kad sākas jauna pļaušana** —
  no Toolkit, oficiālās lietotnes vai grafika.
- **Poga 🗑️** to dzēš neatgriezeniski, līdz pļaujat atkal; šī dzēšana pārdzīvo restartus.
- Slēdža **Nopļauts** izslēgšana to tikai **paslēpj** — ierakstīšana turpinās.
- Krāsošana notiek tikai tur, kur pļāvējs patiešām pļauj, tāpēc kanāli ir zili un aizliegtās zonas
  paliek tukšas. Tas ir pareizi, nevis kļūda.

---

## ⏸️ Pļāvējs visu laiku apstājas (vai nekad neapstājas)

**Tas nepārtraukti apstājas vienā vietā.** Šī vieta jums stāsta kaut ko īstu — pārbaudiet
**[Savienojuma karti un Precizitātes karti](RTK-and-Link-Heat-Maps-lv)** šai vietai. Ja pļāvējs tur patiešām labi
orientējas pēc kameras, iestatiet šai zonai vai kanālam **Tikai pie pilna pārrāvuma** vai **Nekad neapturēt
šeit** (savienojuma aizsargs) vai dodiet tai brīvāku precizitātes robežu. Iestatiet to *šai vietai*, nevis globāli.

**Tas apstājas brīdī, kad sākas pļaušana, pat ar iestatītu „Izlaist stacijas tuvumā”.** Novērsts v1.41. Divas
atsevišķas kļūmes: iestatījums stacijā nekad netika piemērots, un precizitātes aizsarga vērtība nekad netika
saglabāta, tāpēc tā atiestatījās uz 0 pie katras atkārtotas savienošanās un restarta. Atjauniniet, pēc tam pārbaudiet, vai vērtība joprojām ir
pēc restarta.

**Tas neizbrauc no stacijas.** Ja stacija atrodas garāžā, šķūnī vai cieši pie mājas,
tieši tur gan pozīcija, gan radiosavienojums ir vāji. Palieliniet **Izlaist stacijas tuvumā** — abiem aizsargiem tāds
ir, līdz 100 m.

**Dažas sekundes pēc izbraukšanas no bāzes tas apstājās ar „Tikai GPS“ uz ekrāna, un oficiālā lietotne rādīja Fiksēts.** Pirms v2.2.2 precizitātes uzraugs vērtēja tikai pļāvēja pozicionēšanas karodziņu, un šis karodziņš pēc katras izbraukšanas 5–30 sekundes rāda Tikai GPS, kamēr RTK uztvērējs paliek Fiksēts ar centimetru precizitāti. Kopš v2.2.2 spriedums nāk no abiem rādījumiem, tāpēc atjauniniet. Ja tas turpinās, atveriet RTK žurnālus: rinda ar **Poz. kval.** 1 un **RTK** 2 ir tieši šis iekritums, par ko uztvērējs galvoja; rinda ar **Fiksācija** 0 vai 1 un **RTK** 0 ir īsts fiksācijas zudums tajā vietā.

**Iestatīju brīvu robežu, un tas joprojām apstājas.** Versijās pirms v1.39 ļoti slikts rādījums lika
Toolkit vērtēt lielāko daļu īpašuma uzreiz un piemērot stingrāko robežu, ko tas atrada jebkur, tāpēc
brīva robeža, kas iestatīta tieši šai vietai, nekad nevarēja stāties spēkā. Atjauniniet. Pārbaudiet arī, vai nekam, kas
*pārklājas* ar šo vietu, nav stingrāks iestatījums — stingrākais vienmēr uzvar.

**Tas nekad neapstājas.** Pārliecinieties, ka aizsarga galvenais slēdzis ⚙️ logā ir ieslēgts un ka Toolkit
patiešām darbojas — aizsargi strādā tikai, kamēr tas darbojas.

**Nejaušas pauzes, abi RTK sargi izslēgti, nekas no oficiālās lietotnes, Turpināt vienmēr darbojas.** Tas bija pretestības noteikums. Pļāvējs ziņo „iestrēdzis – atbrīvojas“ ikreiz, kad tas atkāpjas un pagriežas, lai tiktu kam garām, un katra versija pirms v2.2.3 to pauzēja tajā pašā brīdī, kad šis stāvoklis parādījās — pārtraucot manevru, ko pļāvējs būtu pabeidzis pats —, un ar izslēgtu automātisko turpināšanu tas pēc tam stāvēja pauzēts bez kļūdas koda (tātad bez lietotnes paziņojuma). Vietas ar sliktu RTK to pasliktina: tur pļāvējs vairāk novirzās un slīd. Kopš v2.2.3 noteikums vispirms dod pļāvējam **30 sekundes**, lai tas atbrīvotos pats, kā to dara oficiālā lietotne. Atjauniniet un tad atveriet notikumu žurnālu: katra rinda **Pļaušana pauzēta** tagad pasaka, **kas pauzēja** — Toolkit (un kurš noteikums, sargs vai poga) vai „Toolkit nav devis komandu“, kas nozīmē, ka pļāvējs pauzēja pats vai to izdarīja cita lietotne. Šī rinda ir pirmā, kas jālasa pie jebkuras negaidītas pauzes.

## 🎮 Tālvadība pārtrauca manu pļaušanu

Novērsts v1.41. Agrāk manuālās vadības pamešana atcēla pļaušanu un atmeta tās progresu. Tagad tā vietā
tā pļaušanu **aptur pauzē**, tāpēc jūs nospiežat **Turpināt**, un tā turpinās.

Kopš v2.2.3 šī pauze notiek tikai tad, kad pļāvējs tiešām bija tālvadībā. Home Assistant darbības apturēt, dokot un atcelt drošības pēc arī izved pļāvēju no tālvadības režīma, un pirms v2.2.3 šis solis pauzēja pļāvēju, kas vienkārši pļāva. Notikumu žurnāls saka vai nu **Tālvadība pamesta — pļaušana pauzēta**, vai **Tālvadība pamesta — pļaušana netika pauzēta**.

## 🔒 „Update check failed — certificate verify failed”

Novērsts **v1.48.2**. Ja lietojat agrāku versiju, vienreiz būs jāatjaunina manuāli (paņemiet
instalētāju no [jaunākā laidiena](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest));
pēc tam atjauninājumi lietotnē strādā normāli.

Toolkit varēja pierakstīties, rādīt jūsu pļāvēju un darboties nevainojami, tomēr nespēja pārbaudīt vai instalēt
atjauninājumus sertifikāta kļūdas dēļ — un tā paša ziņojums nevietā ieteica, ka vainīgs antivīruss vai starpniekserveris.
Parasti nebija ne viens, ne otrs. Dažādas Toolkit daļas pārbaudīja interneta sertifikātus
pret dažādiem sarakstiem, un atjauninājumu daļa lietoja tādu, kas dažās instalācijās ir tukšs.
Tagad katrs savienojums izmanto to pašu pārbaudīto sarakstu, **pievienotu tam, kam jūsu dators jau
uzticas**, tāpēc nekas, kas strādāja agrāk, nepārstāj strādāt.

Ja jūsu darbavieta vai antivīruss patiešām pārbauda drošos savienojumus, tā sertifikāts nav
nevienā standarta sarakstā. Saglabājiet šo sertifikātu failā un iestatiet **`LYMOW_CA_BUNDLE`** uz tā ceļu:

- **Windows:** `setx /M LYMOW_CA_BUNDLE "C:\ProgramData\Lymow\corporate-root.pem"`, pēc tam restartējiet
  Lymow pakalpojumu.
- **Linux/macOS:** pievienojiet `LYMOW_CA_BUNDLE=/path/to/root.pem` pakalpojuma videi un restartējiet to.
- **Docker:** `-e LYMOW_CA_BUNDLE=/data/root.pem`, ar failu jūsu piemontētajā `./data`.

Ja failu nevar nolasīt, Toolkit to pasaka, nevis klusām ignorē.

---

## ⚙️ Iestatījums nesaglabājas

- **Kartes iestatījumiem vajadzīgs dīkstāvē esošs pļāvējs.** Pļaušanas leņķis, joslu attālums, pļaušanas secība, perimetra apļi un
  līdzīgi tiek ierakstīti kartē, un pļāvējs tobrīd nedrīkst pļaut.
- **Pārbaudiet zonu noteikumu.** Nekas nav atlasīts = **globālie**. Atlasītas zonas = tikai vērtības,
  kas atšķiras no globālajām, kļūst par **šo zonu** pielāgotajiem iestatījumiem. Ja iestatījums šķietami
  „atgriežas”, iespējams, skatāties citu tvērumu nekā saglabājāt, vai globālā saglabāšana izvēlējās
  **Pārrakstīt zonas**. Skatiet **[Pļaušanas iestatījumi](Cutting-Settings-Explained-lv)**.
- **Zonu iestatījumi tiek glabāti pļāvējā**, tāpēc tie saglabājas neatkarīgi no tā, vai Toolkit
  darbojas. **Map config scan** (Iestatījumi → Papildu) katrai zonai uzskaita, ko tā glabā pati
  un ar ko tā pļaus.
- Katrs kartes ieraksts tiek **nolasīts atpakaļ un apstiprināts**. Ja tas netika piemērots, Toolkit to pasaka,
  nevis apgalvo, ka izdevās.

---

## 🪟 Windows Defender atzīmēja instalētāju

Neparakstītais **`.exe`** var izraisīt viltus trauksmi (bieži `Trojan:Script/Wacatac.H!ml`). Tā ir
zināma mašīnmācīšanās īpatnība, kas skar neparakstītus instalētājus visā nozarē. **Lietojiet `.msi`**
— tieši tāpēc tas ir noklusējums. Skatiet **[Instalēšana Windows](Install-Windows-lv)**.

---

## Versija rāda 0.0.0

Instalēšanā vai konteinera būvēšanā kaut kas nogāja greizi. Pārinstalējiet no
[jaunākā laidiena](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest), un, ja
tas atkārtojas, [ziņojiet](Reporting-Bugs-and-Security-lv).

---

## Joprojām iestrēdzis?

1. Paņemiet savu **versiju** (galvenē) un **📋 Kopēt** no **Notikumu žurnāla** sadaļā
   **[Papildu dati](Advanced-Data-Tab-lv)**.
2. Jautājiet [Facebook grupā](https://www.facebook.com/share/g/1Jc7YfPStf/) vai atveriet
   [problēmas pieteikumu](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).
3. **Neielīmējiet** sava konta pieteikšanās datus vai neapstrādātus kartes/GPS datus nekur publiski.
