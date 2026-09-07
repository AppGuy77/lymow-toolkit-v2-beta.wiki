🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt)

# Instalēšana Windows

Windows 10 vai 11, 64 bitu. Šī ir vienkāršākā instalēšana — viens fails, un tas pats iestatās kā
pastāvīgi ieslēgts fona pakalpojums.

## 1. Lejupielādējiet

No **[jaunākā laidiena](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
paņemiet:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — lietojiet šo

`.msi` ir ieteicamais instalētājs. Windows Defender to netraucē.

### `LymowToolkitSetup-vX.Y.Z.exe` — alternatīva

Tā pati programma, cits instalētāja formāts. Tas ir **neparakstīts**, tāpēc Windows Defender var parādīt
vīrusa brīdinājumu (bieži `Trojan:Script/Wacatac.H!ml`). **Tas ir viltus trauksmes signāls.** Tā ir
zināma mašīnmācīšanās īpatnība, kas skar šāda tipa neparakstītus instalētājus visā
nozarē — tā nav raksturīga tieši šai programmai, un tajā nav nekā ļaunprātīga. Vienīgais īstais
risinājums ir maksas koda parakstīšanas sertifikāts. `.msi` šo brīdinājumu pilnībā apiet, un tieši
tāpēc tas ir noklusējums. Ja jums nav iemesla dot priekšroku `.exe`, lietojiet `.msi`.

## 2. Instalējiet

Veiciet dubultklikšķi uz `.msi` un sekojiet norādēm. Tam vajadzīgas administratora tiesības, jo tas
instalē Windows pakalpojumu.

Lūk, ko tas patiesībā dara:

| Kas | Kur |
|---|---|
| Programmas faili | `C:\Program Files\Lymow Toolkit` |
| Jūsu dati (pieteikšanās, kartes, rezerves kopijas, iestatījumi) | `C:\ProgramData\Lymow` |
| Pakalpojuma žurnāls | `C:\ProgramData\Lymow\logs\service.log` |
| Windows pakalpojums | **`LymowToolkit`** — startē automātiski līdz ar sistēmu |
| Ugunsmūris | Ienākošās kārtulas **TCP 8787** (informācijas panelis) un **UDP + TCP 8788** (WiFi kameras attēls pārlūkiem citos jūsu tīkla datoros), lai tālruņi un citi datori jūsu Wi-Fi tīklā to varētu sasniegt |
| Saīsnes | Darbvirsma + izvēlne Sākt: **Lymow Toolkit** (atver informācijas paneli), **Lymow Tray** |

Tas ietver savu Python, `go2rtc` (tiešraides kamera) un `cloudflared` — jums nekas cits nav jāinstalē.

## 3. Atveriet

Veiciet dubultklikšķi uz saīsnes **Lymow Toolkit** vai pārlūkprogrammā atveriet:

```
http://localhost:8787
```

Pēc tam sekojiet **[Pirmā palaišana un pierakstīšanās](First-Run-and-Sign-In-lv)**.

No **tālruņa vai cita datora** tajā pašā Wi-Fi tīklā lietojiet datora lokālā tīkla adresi —
palaidiet `ipconfig` programmā PowerShell un izmantojiet **IPv4 Address**, piemēram, `http://192.168.1.50:8787`.
Skatiet **[Attālā piekļuve un jūsu tālrunis](Remote-Access-and-Phone-lv)**.

## Ikona sistēmas teknē

**Lymow Tray** ir mazs sistēmas teknes pārvaldnieks — tas startē kopā ar Windows un ļauj startēt,
apturēt un restartēt pakalpojumu, kā arī atvērt informācijas paneli, neaiztiekot pakalpojumu konsoli.
Tas ir tikai vadības panelis: **Toolkit turpina darboties neatkarīgi no tā, vai teknes ikona ir atvērta**,
jo īsto darbu veic pakalpojums `LymowToolkit`.

## Uzturiet to darbībā

Plānotās pļaušanas, drošības aizsargi un vēstures ierakstīšana notiek no šī datora. Pakalpojums
to kārto automātiski — tas startē līdz ar sistēmu un turpina darboties **bez atvērta loga
un bez atvērtas pārlūkprogrammas cilnes**. Tikai neizslēdziet datoru laikā, kad esat ieplānojis
pļaušanu, un neieslēdziet miega režīmu. (Dators miega režīmā grafiku neizpildīs.)

## Pakalpojuma pārvaldība manuāli

Ja kādreiz nepieciešams, **paaugstinātā** (administratora) PowerShell:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Žurnāli atrodas `C:\ProgramData\Lymow\logs\service.log`.

## Atjaunināšana

Lejupielādējiet jaunāko `.msi` un palaidiet to — instalējiet tieši pa virsu, jebkuru versiju pār jebkuru
citu. Jūsu pieteikšanās dati, kartes un iestatījumi mapē `C:\ProgramData\Lymow` tiek saglabāti. Skatiet
**[Atjaunināšana](Updating-lv)**.

> **Nākat no vecas `.exe` versijas?** Vispirms atinstalējiet veco `.exe` instalāciju sadaļā
> Pievienot/noņemt programmas, pēc tam instalējiet `.msi`.

## Atinstalēšana

Iestatījumi → Programmas → **Lymow Toolkit** → Atinstalēt. Skatiet **[Atinstalēšana](Uninstalling-lv)** —
tostarp kā dzēst saglabātos datus, kurus atinstalētājs apzināti neaiztiek.

## Problēmas?

- **Lapa neielādējas / „can't reach this site”** → pakalpojums, iespējams, nedarbojas. Pārbaudiet ar
  `Get-Service LymowToolkit` un skatiet **[Problēmu novēršana](Troubleshooting-lv)**.
- **Strādā šajā datorā, bet ne no tālruņa** → ugunsmūris vai nepareiza IP adrese.
  **[Problēmu novēršana](Troubleshooting-lv)** izskaidro abus gadījumus.
- **Defender atzīmēja `.exe`** → skatiet piezīmi 1. solī; lietojiet `.msi`.
