🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Instalēšana macOS

Darbojas gan uz **Apple Silicon** (M sērijas / A sērijas), gan **Intel** Mac datoriem.

## 1. Lejupielādējiet un izpakojiet

No **[jaunākā laidiena](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
lejupielādējiet **`lymow-mac-vX.Y.Z.tar.gz`** un izpakojiet to (dubultklikšķis vai `tar xzf`). Jūs
iegūsiet mapi `lymow-mac`.

## 2. Instalējiet

Atveriet **Terminal**, ar `cd` pārejiet uz šo mapi un palaidiet:

```bash
sudo bash install.sh
```

### Kāpēc tam vajadzīgs `sudo`

Nevienam nevajadzētu izsniegt administratora tiesības bez iemesla, tāpēc šeit ir precīzs iemesls.

macOS ir privātuma funkcija **Local Network access** (piekļuve lokālajam tīklam), kas neļauj lietotnēm sazināties ar citām
ierīcēm jūsu tīklā, kamēr neesat to apstiprinājis. Jūsu pļāvēja tiešraides kamera ir tieši tas:
tiešs savienojums no šī Mac ar pļāvēju jūsu Wi-Fi tīklā.

macOS šo apstiprinājumu *prasa* tikai noteiktu veidu savienojumiem, un kamera nav
viens no tiem. Ja Toolkit ir instalēts kā parasta fona lietotne, sistēma tā savienojumu ar pļāvēju
noraida, pirms tas vispār pamet Mac — tiek ziņots **„No route to host”** — un
System Settings nav nekā, ko ieslēgt. Kamera tad nedarbojas nekad, lai gan tīkls
strādā nevainojami.

Fona pakalpojumiem, kas instalēti ar `sudo`, šis ierobežojums neattiecas. Tas ir viss
iemesls.

`sudo` tiek lietots **tikai**, lai instalētu fona pakalpojumu (mapē `/Library/LaunchDaemons`) un
darbvirsmas lietotni. Nekas nekur netiek sūtīts, neviena cita programmatūra netiek instalēta sistēmas līmenī, un
`sudo bash uninstall.sh` to visu noņem.

### Tas var pats sevi pārvietot, un tas ir apzināti

Ja izpakojāt to mapē **Downloads**, **Desktop** vai **Documents**, instalētājs nokopē sevi uz
`/usr/local/lymow-toolkit` un turpina no turienes. macOS liedz fona pakalpojumiem
lasīt šīs mapes — pat kā root — tāpēc tajās instalēts Toolkit nekad nevarētu startēt. Tas
paziņo, kad pārvietojas. Pēc tam īstā instalācija atrodas tur, un izpakoto kopiju var
dzēst.

Instalētājs lejupielādē arī mazo kameras palīgu **go2rtc** (vajadzīgs tiešraides Wi-Fi kamerai) un atbalstītu
**Python**, ja jūsu Mac tāda nav. Nekas cits sistēmas līmenī netiek instalēts.

## 3. Atveriet

Toolkit **jau darbojas** — tas startē līdz ar sistēmu un pats restartējas, ja apstājas, tāpat
kā Windows un Linux versijas.

Veiciet dubultklikšķi uz **Lymow Toolkit** darbvirsmā. Tas atver **http://127.0.0.1:8787** un vispirms
startē pakalpojumu, ja tas ir apturēts. Pēc tam sekojiet
**[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**.

No **iPhone/iPad** tajā pašā Wi-Fi tīklā lietojiet saiti `http://<jūsu-Mac-IP>:8787`, ko
izdrukāja `install.sh`, pēc tam lietotnē izmantojiet QR → **Add to Home Screen**, lai paturētu to kā lietotnes
pogu. (IP atradīsiet  → System Settings → Wi-Fi → Details.) Ja macOS jautā, vai atļaut
ienākošos savienojumus, spiediet **Allow**.

## Apturēšana

Lietojiet pogu **Izslēgt** Toolkit lietotnē, blakus pogai Izrakstīties. Tā vispirms pajautā, jo, kamēr
Toolkit ir izslēgts, neviens neuzrauga pļāvēju — nav brīdinājumu, nav automātiskās turpināšanas, nav drošības autopauzes.

Palaidiet to atkal no lietotnes **Lymow Toolkit** darbvirsmā. Mac pārstartēšana arī to palaiž
no jauna; izslēgšana to neatspējo.

## Pierakstīšanās ar Google vai Apple

Pierakstīšanās ar e-pastu un paroli vienkārši strādā. Opcijām **„Pierakstīties ar Google”** un **„Pierakstīties ar Apple”** ir vajadzīga
pārlūkprogramma, kas uztver pierakstīšanās atbildi, un `install.sh` to iestata jūsu vietā:

- Tas izveido mazu palīglietotni — **„Lymow Sign-In.app”**, kas tiek radīta tieši jūsu Mac datorā instalēšanas
  laikā — un tā uztver atbildi. Pirmajā reizē pārlūkprogramma prasa atļauju atvērt
  **„Lymow Sign-In”**: atļaujiet un atzīmējiet **Always allow**, lai tā vairs nejautātu.
  `install.sh` izdrukā `[2b] macOS — Google/Apple sign-in handler registered`.
- Informācijas paneļa atvēršana **no tālruņa vai cita datora** arī strādā: Toolkit
  pamana, ka neesat pašā Mac datorā, un tā vietā parāda pierakstīšanās pārlūkprogrammu tieši
  panelī.

Sīkāk: **[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**.

## Pēc izvēles: klikšķināma lietotnes ikona

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Atveriet `.dmg` un ievelciet lietotni mapē Applications.

## Uzturēšana darbībā

Kopš **v1.44.0** macOS versija darbojas kā fona pakalpojums, tāpat kā Windows un Linux. Tā startē līdz ar
sistēmu, pati restartējas, ja apstājas, un tai nav vajadzīgs atvērts Terminal logs. Tas ir svarīgi,
jo **plānotās pļaušanas un drošības aizsargi darbojas tikai tad, kamēr Toolkit darbojas**.

Pirms v1.44.0 tas darbojās tikai, kamēr bija atvērts Terminal logs, un pēc pārstartēšanas
neatsāka darbu, tāpēc uzraudzība apstājās bez brīdinājuma. Ja lietojat vecāku versiju, atjaunināšana to
novērš.

Mac datoram gan jāpaliek nomodā, lai turpinātu uzraudzīt. Ja jūsējais ieslēdz miega režīmu, apsveriet darbināšanu uz
pastāvīgi ieslēgtas ierīces: Raspberry Pi, NAS vai Home Assistant. Skatiet
**[Instalēšana ar Docker](Install-Docker-lv)** un
**[HA lietotnes (papildinājuma) instalēšana](Install-Home-Assistant-lv)**.

Ņemiet vērā, ka Toolkit vairs nav jābūt tajā pašā tīklā, kur pļāvējs — viss, izņemot
bezmaksas Wi-Fi kameras ceļu, darbojas caur mākoni. Skatiet **[Tālvadības cilne](Remote-Tab-lv)**, lai uzzinātu, ko
tas nozīmē kameras datu patēriņam.

## Prasības

Tikai macOS un interneta savienojums. Toolkit vajadzīgs **Python 3.10 vai jaunāks** un kameras palīgs **go2rtc**;
`install.sh` tos atrod, ja jums tie ir, un lejupielādē, ja nav — nekas netiek instalēts
sistēmas līmenī, un jums nekad netiek prasīts kaut ko iet un sagādāt pašam.

(Apple piegādā Python 3.9, kas ir pārāk vecs. Instalētājs to pamana un lejupielādē atbalstītu versiju
savā mapē, neaiztiekot jūsu sistēmu.)

Saitei piekļuvei no ārpus mājām vajadzīgs mazs palīgs, kas tiek lejupielādēts tāpat — fonā,
un paveiktais tiek ierakstīts failā `vendor/cloudflared/install.log`. Ja šī lejupielāde nepabeidzas,
Toolkit to instalē pats nākamajā startēšanas reizē (v1.46.3 un jaunāks), tāpēc attālās piekļuves dēļ nekad
nav jāpārinstalē. Skatiet **[Attālā piekļuve un tālrunis](Remote-Access-and-Phone-lv)**.

Dodat priekšroku konteineram? Tā vietā lietojiet **[Docker](Install-Docker-lv)** lejupielādi.

## Atjaunināšana

Kopš v1.44.0 Toolkit paziņo, kad iznākusi jauna versija, un var to instalēt jūsu vietā —
**Iestatījumi → Atjauninājumi** vai ⚠️ galvenē. Lai tā vietā atjauninātu manuāli, lejupielādējiet jaunāko
`lymow-mac` laidienu un vēlreiz palaidiet `sudo bash install.sh`; tas atkārtoti izmanto jūsu pieteikšanās datus un rezerves kopijas.
Skatiet **[Atjaunināšana](Updating-lv)**.

## Atinstalēšana

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Palaidiet to no īstās instalācijas mapes — `/usr/local/lymow-toolkit`, ja instalētājs pats tur
pārvietojās. Tas noņem fona pakalpojumu un darbvirsmas lietotni, kā arī failus.

Skatiet **[Atinstalēšana](Uninstalling-lv)**.
