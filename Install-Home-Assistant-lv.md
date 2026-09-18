🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Home Assistant lietotnes (papildinājuma) instalēšana

Pilns Toolkit informācijas panelis, kas darbojas kā Home Assistant lietotne. Tā ir lieliska vieta tam:
Home Assistant ir vienmēr ieslēgts, tāpēc plānošana, drošības aizsargi un vēstures ierakstīšana
strādā visu diennakti.

> **Jums vajadzīgs Home Assistant OS vai Supervised.** Lietotnes (papildinājumi) nepastāv uz **HA Container**
> vai **HA Core** — tur tā vietā izmantojiet **[Docker](Install-Docker-lv)** komplektu. Tā ir tā pati
> lietotne.

> ### 📛 „Add-ons” (papildinājumi) tagad saucas „Apps” (lietotnes)
> Home Assistant **2026.2** (2026. gada februāris) visā saskarnē pārdēvēja **Add-ons** par
> **Apps**. Darbības princips nav mainījies — tikai nosaukumi. Šajā lapā lietoti jaunie
> nosaukumi, ar vecajiem iekavās. Ja jūsu Home Assistant ir vecāks par 2026.2, meklējiet
> **Add-ons** un **Add-on Store** visur, kur zemāk redzat **Apps** un **App Store**.


> **🧪 v2 Beta:** papildinājumu veikalā pievienojiet beta repozitoriju `https://github.com/AppGuy77/lymow-toolkit-v2-beta` un
> instalējiet **Lymow Toolkit v2 Beta**. Home Assistant to uzskata par otru papildinājumu ar saviem datiem: pierakstieties tajā no jauna
> un **apturiet v1 papildinājumu, kamēr darbojas beta** (abi izmanto resursdatora tīklu portā 8787). Lai atgrieztos,
> apturiet beta papildinājumu un palaidiet v1 papildinājumu — tā dati nav aiztikti.

## 1. Pievienojiet repozitoriju

1. Home Assistant atveriet **Settings → Apps**, pēc tam izvēlieties **Install app**.
   *(Pirms 2026.2: **Settings → Add-ons → Add-on Store**.)*
2. Atveriet izvēlni **⋮** (augšējā labajā stūrī) → **Repositories**.
3. Ielīmējiet šo URL un spiediet **Add**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Saīsne:** [**atvērt lietotņu veikalu jūsu Home Assistant**](https://my.home-assistant.io/redirect/supervisor_store/)
— šī saite pati nosaka jūsu instances adresi, tāpēc nekas nav jāraksta. Tā
turpina strādāt arī tad, kad Home Assistant pārkārto lietas, kas tieši notika
2026.2. Pēc tam turpiniet no 2. soļa augstāk.

## 2. Instalējiet

Atrodiet **Lymow Toolkit** veikala sarakstā — atsvaidziniet lapu, ja tas uzreiz neparādās —
un spiediet **Install**.

Lietotne tiek **lejupielādēta jau sagatavota jūsu ierīcei** (kopš v2.1.7 tā vairs netiek būvēta uz ierīces), tāpēc
pirmā instalēšana ar labu savienojumu aizņem minūti vai divas. Home Assistant katrā atjauninājumā noņem
iepriekšējās versijas attēlu. Atbalstītās arhitektūras: `amd64`, `aarch64`, `armv7`.

## 3. Palaidiet un atveriet

Spiediet **Start**, pēc tam **Open Web UI** un pierakstieties ar savu Lymow kontu.

**„Pierakstīties ar Google”** un **„Pierakstīties ar Apple”** šeit strādā bez papildu iestatīšanas — tās atver iebūvētu
pārlūkprogrammu tieši informācijas panelī (lietotne šim nolūkam ietver Chromium), jūs tur pierakstāties Google
vai Apple, un tas pabeidzas pats. Nekas nav jākopē/jāielīmē. Apple gadījumā izmantojiet sava Apple konta e-pasta adresi un
paroli, kā arī 6 ciparu kodu. Pēc tam skatiet **[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**.

> **Uz vājas jaudas Home Assistant sistēmas** (vecāks Raspberry Pi, maza virtuālā mašīna) Google vai Apple pierakstīšanās
> var būt **lēna vai apgrūtināta** — tā darbina īstu pārlūkprogrammu uz ierīces, un ierobežota atmiņa vai lēns disks
> var to bremzēt. Dators, Mac vai ātrāka ierīce ar to tiek galā viegli. Ja Google pierakstīšanās
> uz mazas ierīces neparādās, tā vietā **pierakstieties ar e-pastu un paroli** — tai nav vajadzīga
> šī pārlūkprogramma.

> **Pirmreizējā iestatīšana pēc atjaunināšanas uz v1.50.0** (laidiens, kas pievienoja sānjoslas paneli): ja
> panelis vai jūsu pļāvēja entītijas uzreiz pēc atjaunināšanas izskatās nepareizi, atveriet Toolkit **Home
> Assistant** iestatīšanu, izvēlieties **Dzēst datus**, pēc tam vēlreiz **Iestatīt Home Assistant** — un **atkārtojiet to
> pāris reizes, ja nepieciešams**, līdz viss parādās pareizi. Tā ir vienreizēja nostabilizēšanās pēc ingress
> izmaiņām, nevis jūsu pļāvēja kļūme.

## Piezīmes, ko vērts zināt

- **Divi ceļi iekšā, abi aktīvi.** Kopš **v1.50.0** Toolkit parādās Home Assistant sānjoslā
  (ingress): noklikšķiniet, un tas atveras HA iekšienē, izmantojot jūsu Home Assistant pieteikšanos — bez porta, bez otras
  paroles, un tas strādā caur Nabu Casa attālo piekļuvi. Tiešā adrese zemāk turpina strādāt
  tieši tāpat kā līdz šim, un tā joprojām vajadzīga vienai lietai: tālruņa QR saitei (tālrunis, kas to skenē,
  neatrodas Home Assistant iekšienē). Vecā atsevišķā kameras entītija ir izņemta kopš v1.50.2 — tiešraides
  kamera atrodas Toolkit panelī, un atjaunināšana veco entītiju noņem jūsu vietā.

- **Ports 8787.** Lietotne darbojas paša Home Assistant resursdatora tīklā, tāpēc jebkas jūsu
  lokālajā tīklā var tieši sasniegt `http://<home-assistant-ip>:8787` — tieši tāpēc piekļuve no tālruņa
  strādā uzreiz. Portu var mainīt lietotnes cilnē **Configuration**. WiFi kameras attēls
  Windows datoram, kas lapu atver ar vienkāršu `http://`, iet pa to pašu tīklu portā
  **8788** (UDP + TCP); Home Assistant OS nekas nav jāatver.
- **Atstājiet to palaistu.** *Start on boot* pēc noklusējuma ir ieslēgts. Plānotās pļaušanas un kļūmju
  automātiskā atkopšana darbojas no lietotnes, tāpēc, ja tā ir apturēta, tās nenotiek.
- **Jūsu dati saglabājas.** Pieteikšanās dati, iestatījumi un kartes rezerves kopijas atrodas lietotnes pastāvīgajā
  datu mapē un pārdzīvo katru atjauninājumu un pārbūvi.
- **Vēlaties arī entītijas?** Šī lietotne ir Toolkit informācijas panelis. Toolkit var *arī* publicēt jūsu
  pļāvēju Home Assistant kā ierīci ar aptuveni 70 entītijām un pogām un izveidot
  jums informācijas paneli — skatiet **[Jūsu pļāvējs Home Assistant](Home-Assistant-Entities-lv)**. Tas
  strādā neatkarīgi no tā, vai Toolkit darbojas kā šī lietotne vai uz jebkuras citas ierīces.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** ir vēl viens ceļš uz
  entītijām; visi šie var pastāvēt vienlaikus, ar vienu atrunu zemāk.

> ### ⚠️ Viens savienojums uz Lymow kontu
> Lymow mākonis atļauj **vienu savienojumu uz kontu**. Ja oficiālā tālruņa lietotne, otra
> Toolkit instalācija (piemēram, NAS *un* šī lietotne) vai cita integrācija ir pierakstījusies
> vienlaikus, tās pamīšus izmet viena otru bezsaistē. Toolkit to atpazīst un skaidri
> pasaka galvenē („šo kontu izmanto cita lietotne”), nevis cīnās par
> savienojumu — bet risinājums ir darbināt **vienu** Toolkit un aizvērt oficiālo lietotni, kad to
> nelietojat. Skatiet **[Problēmu novēršana](Troubleshooting-lv)**.

## Automātiskie atjauninājumi

Home Assistant papildinājuma lapā rāda pogu **Update**, kad iznākusi jauna versija, un
Toolkit rāda ⚠️ savā galvenē.

Lai atjauninātu, neko nespiežot, ieslēdziet **Auto update** papildinājuma lapā. **Watchdog**
blakus tam restartē papildinājumu, ja tas kādreiz apstājas — vērts ieslēgt, ja pļāvējs tiek uzraudzīts.

Papildinājumu atjaunināšana ir Supervisor ziņā, kas jau prot to darīt droši, tāpēc Toolkit
šeit nemēģina atjaunināt pats sevi.

## Atjaunināšana

Kad iznāk jauna Toolkit versija, Home Assistant lietotnes lapā rāda pogu **Update**.
Spiediet to — jūsu pieteikšanās dati, iestatījumi un rezerves kopijas tiek saglabāti.

## Atinstalēšana

Lietotnes lapa → **Uninstall**. Tas noņem lietotni un tās datus. Lai arī pārtrauktu sekot
repozitorijam: **⋮ → Repositories** → noņemiet URL.

## Problēmas?

- **Toolkit neparādās veikalā** → atsvaidziniet lapu, pēc tam pārlādējiet pārlūkprogrammu. Pārliecinieties,
  ka repozitorija URL pievienots tieši tā, kā norādīts augstāk.
- **Instalēšana vai atjaunināšana neizdodas lejupielādes laikā** → parasti vainojams lēns vai pārtraukts
  savienojums. Mēģiniet vēlreiz un īsto kļūdu meklējiet lietotnes žurnālā.
- **Pārbaudīt atjauninājumus neko nerāda, un paša Home Assistant lapas Krātuve vai Žurnāli neatveras**
  → Home Assistant disks visticamāk ir pilns: ja brīvi mazāk par 2 GB, Home Assistant atsakās atjaunināt
  papildinājumus. Atveriet Toolkit un skatiet **Papildu dati → Toolkit dators**, kur redzama brīvā vieta šajā diskā.
  Versijas pirms v2.1.7 pēc katra atjauninājuma atstāja vienu attēlu; atbrīvojiet tos vienreiz no Home Assistant
  konsoles (`login`, tad `docker image prune -a -f`) un restartējiet Home Assistant.
- **Web UI neatveras** → pārliecinieties, ka lietotne ir **Started** (palaista), pēc tam pārbaudiet tās cilni **Log**.

Vairāk sadaļā **[Problēmu novēršana](Troubleshooting-lv)**.
