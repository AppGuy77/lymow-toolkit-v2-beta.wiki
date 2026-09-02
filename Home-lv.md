🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Lymow Toolkit v2 Beta wiki

Bezmaksas papildu informācijas panelis **Lymow One** robotizētajam pļāvējam. Jūs to darbināt savā
datorā, pierakstāties ar **savu Lymow kontu**, un tas vada jūsu īsto pļāvēju — turklāt prot
virkni lietu, ko oficiālā lietotne nevar: īstu plānotāju, pļaušanas vēstures kalendāru,
zonu svaiguma karti katrai zonai, RTK un radiosavienojuma karstuma kartes un drošības aizsargus,
kas paši aptur un atkopj pļāvēju.

> **Neatkarīgs kopienas projekts — nav saistīts ar Lymow, Lymow to neatbalsta un neapstiprina.**
> „Lymow” un „Lymow One” tiek lietoti tikai, lai aprakstītu, ar ko tas darbojas.

> **🧪 Šī ir v2 BETA — flotes režīms.** Pagaidām ieteicama tiem, kam ir **divas vai vairākas pļaujmašīnas**. Vispirms
> izlasiet **[Beta](Beta-lv)**: kas mainās jūsu datorā, kā atgriezties, kā ziņot par problēmu. Stabilā
> rīkkopa ir https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Lejupielādēt jaunāko betu](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Pirms sākat

Šī programmatūra vada **īstu mašīnu ar rotējošiem asmeņiem**, un tā tiek nodrošināta **bez
garantijas**. Lūdzu, izlasiet **[Drošība un atruna](Safety-and-Disclaimer-lv)** — tā ir īsa.

---

## Iedarbiniet to 5 minūtēs

1. **Instalējiet** — izvēlieties savu platformu zemāk.
2. **Atveriet informācijas paneli** pārlūkprogrammā, parasti `http://localhost:8787` (vai
   `http://<tā-datora-IP>:8787` no sava tālruņa).
3. **Iestatiet paneļa paroli**, pēc tam **pierakstieties ar savu Lymow kontu** — ar to pašu e-pastu un
   paroli (vai Google kontu), ko lietojat oficiālajā Lymow lietotnē.
4. **Atstājiet to darbojamies.** Plānošana, drošības aizsargi un vēstures ierakstīšana notiek *no jūsu
   datora*. Pārlūkprogrammas cilnei **nav** jāpaliek atvērtai — bet programmai ir jādarbojas.
   Katrs instalētājs var to iestatīt kā pastāvīgi ieslēgtu fona pakalpojumu.

Pilna pamācība: **[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**

---

## Instalēšanas pamācības

| Platforma | Pamācība | Ko lejupielādēt |
|---|---|---|
| 🪟 **Windows 10/11** | **[Instalēšana Windows](Install-Windows-lv)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel vai Apple Silicon) | **[Instalēšana macOS](Install-macOS-lv)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Instalēšana Linux](Install-Linux-lv)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (jebkura OS, NAS, Pi) | **[Instalēšana ar Docker](Install-Docker-lv)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[HA lietotnes (papildinājuma) instalēšana](Install-Home-Assistant-lv)** | Lietotņu veikala repozitorijs |

Skatiet arī: **[Atjaunināšana](Updating-lv)** · **[Atinstalēšana](Uninstalling-lv)**

---

## Flotes režīms (v2)

Divu vai vairāku pļaujmašīnu darbināšana kā viena: **[Flotes režīms](Fleet-Mode-lv)** — atrašanās vietas, flotes karte, flotes vadība, cilnes katrai pļaujmašīnai, flotes kalendārs, kameru režģis un iestatījumu nosūtīšana.

## Lietošana — piecas cilnes

Informācijas panelim ir piecas cilnes. Katrai šeit ir sava lapa:

| Cilne | Kas tajā atrodams |
|---|---|
| 📊 **[Pārskats](Overview-Tab-lv)** | Tiešais statuss, karte, pārklājumi un vadīklas Pļaut / Pauze / Uz staciju |
| 📷 **[Tālvadība](Remote-Tab-lv)** | Tiešraides kamera, vadiet pļāvēju paši, asmeņu griešanās, LED, 4G ieslēgšana/izslēgšana |
| 🗓️ **[Kalendārs un plānošana](Calendar-and-Scheduling-lv)** | Pļaušanas vēstures kalendārs, svaigums un plānotājs |
| 📜 **[Papildu dati](Advanced-Data-Tab-lv)** | Notikumu žurnāls, diagnostika, RTK žurnāli, eksports |
| ⚙️ **[Iestatījumi](Settings-Tab-lv)** | Drošības aizsargi, kartes rezerves kopijas, konts, nakts gaismas, **laika josla**, mērvienības, attālā piekļuve |

## Padziļināti

- **[Pļaušanas iestatījumu skaidrojums](Cutting-Settings-Explained-lv)** — augstums, ātrums, raksts, pļaušanas
  secība, joslu attālums un viens noteikums, kas izšķir, vai iestatījums ir zonas vai globāls.
- **[Kartes, zonas un rezerves kopijas](Maps-Zones-and-Backups-lv)** — pārdēvējiet zonas, pļaujiet divās kartēs,
  veidojiet rezerves kopijas un atjaunojiet, kopējiet karti uz otru pļāvēju.
- **[RTK un savienojuma karstuma kartes](RTK-and-Link-Heat-Maps-lv)** — atrodiet mirušās zonas, izvietojiet RTK bāzes staciju
  un automātiski notveriet nejaušus savienojuma zudumus.
- **[Drošības aizsargi un automātiskā atkopšana](Safety-Guards-and-Auto-Recovery-lv)** — kas aptur
  pļāvēju, kas notīra kļūmes jūsu vietā un ko tas apzināti nedarīs.
- **[Attālā piekļuve un jūsu tālrunis](Remote-Access-and-Phone-lv)** — pastāvīgā saite, QR
  kods un kā to pievienot sākuma ekrānam kā lietotni.

## 📖 Iebūvētā vārdnīca

Katrs lietotnes termins ir izskaidrots **pašā lietotnē** — pieskarieties **📖** blakus versijai. Tā ir sagrupēta pa
cilnēm, tajā var meklēt, tā atšifrē katru saīsinājumu, paskaidro, ko dara katra iestatījuma opcijas, un aptver
visus 113 pļāvēja kļūdu un brīdinājumu kodus. Tā atveras tajā cilnē, kuru jūs tobrīd skatāt.

## Kad kaut kas nav kārtībā

- **[Problēmu novēršana](Troubleshooting-lv)** — sāciet šeit.
- **[BUJ](FAQ-lv)** — jautājumi, kas rodas visbiežāk.
- **[Kļūdu un drošības problēmu ziņošana](Reporting-Bugs-and-Security-lv)** — kā ziņot un
  ko nekad neielīmēt publiski.
- **[Laidienu vēsture](Release-History)** — kas mainījies, jaunākais vispirms.

---

## ☕ Ziedojumi

Ja Toolkit jums noder, varat atbalstīt tā izstrādi vietnē
**<https://ko-fi.com/lymow_toolkit>**.

Tas ir un vienmēr būs bezmaksas — ziedojumi tiek novērtēti, bet nekad netiek gaidīti.

## Kopiena

👉 **Facebook grupa:** https://www.facebook.com/share/g/1Jc7YfPStf/

Jautājumi, funkciju idejas un „vai jums arī tā gadījās?” — tas viss pieder tur. Kļūdu ziņojumus
labāk iesniegt kā [problēmu pieteikumus](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Pateicības

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — Home Assistant
integrācija Lymow One pļāvējam un autoritatīvā ierīces protokola atsauce, uz kuras šis
projekts ir būvēts. Milzīgs paldies šim projektam un tā autoriem.
