🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt)

# Diegimas „Windows“

„Windows“ 10 arba 11, 64 bitų. Tai paprasčiausias diegimas — vienas failas, ir jis pats susikonfigūruoja kaip
visada veikianti foninė paslauga.

## 1. Atsisiųskite

Iš **[naujausio leidimo](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
atsisiųskite:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — naudokite šį

`.msi` yra rekomenduojama diegimo programa. „Windows Defender“ jos neliečia.

### `LymowToolkitSetup-vX.Y.Z.exe` — alternatyva

Ta pati programa, kitoks diegimo programos formatas. Ji **nepasirašyta**, todėl „Windows Defender“ gali rodyti
įspėjimą apie virusą (dažnai `Trojan:Script/Wacatac.H!ml`). **Tai klaidingas aliarmas.** Tai
žinoma mašininio mokymosi keistenybė, kuri paveikia tokio tipo nepasirašytas diegimo programas visoje
pramonėje — ji nėra būdinga tik šiai programai ir joje nėra nieko kenkėjiško. Vienintelis tikras
vaistas — mokamas kodo pasirašymo sertifikatas. `.msi` šio įspėjimo visiškai išvengia, būtent
todėl jis ir yra numatytasis. Jei neturite priežasties rinktis `.exe`, naudokite `.msi`.

## 2. Įdiekite

Dukart spustelėkite `.msi` failą ir sekite nurodymus. Reikia administratoriaus teisių, nes
diegiama „Windows“ paslauga.

Štai ką ji iš tikrųjų daro:

| Kas | Kur |
|---|---|
| Programos failai | `C:\Program Files\Lymow Toolkit` |
| Jūsų duomenys (prisijungimas, žemėlapiai, atsarginės kopijos, nustatymai) | `C:\ProgramData\Lymow` |
| Paslaugos žurnalas | `C:\ProgramData\Lymow\logs\service.log` |
| „Windows“ paslauga | **`LymowToolkit`** — pasileidžia automatiškai įjungus kompiuterį |
| Užkarda | Įeinančio ryšio taisyklės **TCP 8787** (valdymo skydeliui) ir **UDP + TCP 8788** (WiFi kameros vaizdui naršyklėms kituose jūsų tinklo kompiuteriuose), kad telefonai ir kiti kompiuteriai jūsų „Wi-Fi“ tinkle galėtų jį pasiekti |
| Nuorodos | Darbalaukyje ir meniu „Pradėti“: **Lymow Toolkit** (atidaro valdymo skydelį), **Lymow Tray** |

Ji turi savo Python, `go2rtc` (tiesioginę kamerą) ir `cloudflared` — daugiau nieko diegti nereikia.

## 3. Atidarykite

Dukart spustelėkite nuorodą **Lymow Toolkit** arba naršyklėje atidarykite:

```
http://localhost:8787
```

Tada vadovaukitės **[Pirmasis paleidimas ir prisijungimas](First-Run-and-Sign-In-lt)**.

Iš **telefono ar kito kompiuterio** tame pačiame „Wi-Fi“ tinkle vietoj to naudokite kompiuterio vietinio tinklo adresą —
„PowerShell“ paleiskite `ipconfig` ir naudokite **IPv4 Address**, pvz., `http://192.168.1.50:8787`.
Žr. **[Nuotolinė prieiga ir jūsų telefonas](Remote-Access-and-Phone-lt)**.

## Sistemos dėklo piktograma

**Lymow Tray** yra nedidelis sistemos dėklo valdiklis — jis pasileidžia kartu su „Windows“ ir leidžia paleisti,
sustabdyti bei iš naujo paleisti paslaugą ir atidaryti valdymo skydelį neliečiant „Services“ konsolės.
Tai tik valdymo pultas: **Toolkit veikia nepriklausomai nuo to, ar dėklo programa atidaryta**,
nes tikrąjį darbą atlieka paslauga `LymowToolkit`.

## Kad veiktų nuolat

Suplanuoti pjovimai, saugos apsaugos ir istorijos įrašymas veikia iš šio kompiuterio. Paslauga
tuo pasirūpina automatiškai — pasileidžia įjungus kompiuterį ir veikia toliau **be atidaryto lango
ir be atidaryto naršyklės skirtuko**. Tik neišjunkite kompiuterio tuo metu, kai suplanavote
pjovimą, ir neužmigdykite jo. (Miegantis kompiuteris tvarkaraščio nepaleis.)

## Paslaugos valdymas rankiniu būdu

Jei kada nors prireiks, **administratoriaus teisėmis** paleistame „PowerShell“:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Žurnalai yra `C:\ProgramData\Lymow\logs\service.log`.

## Atnaujinimas

Atsisiųskite naujesnį `.msi` ir paleiskite jį — diekite tiesiai ant viršaus, bet kurią versiją ant bet kurios
kitos. Jūsų prisijungimas, žemėlapiai ir nustatymai aplanke `C:\ProgramData\Lymow` išsaugomi. Žr.
**[Atnaujinimas](Updating-lt)**.

> **Pereinate nuo senos `.exe` versijos?** Pirmiausia pašalinkite seną `.exe` diegimą per
> „Add/Remove Programs“, tada įdiekite `.msi`.

## Pašalinimas

Settings → Apps → **Lymow Toolkit** → Uninstall. Žr. **[Pašalinimas](Uninstalling-lt)** —
įskaitant tai, kaip ištrinti išsaugotus duomenis, kurių pašalinimo programa sąmoningai neliečia.

## Kilo problemų?

- **Puslapis neįkeliamas / „can't reach this site“** → paslauga gali neveikti. Patikrinkite
  `Get-Service LymowToolkit` ir žr. **[Trikčių šalinimas](Troubleshooting-lt)**.
- **Veikia šiame kompiuteryje, bet ne iš telefono** → užkarda arba neteisingas IP adresas.
  **[Trikčių šalinimas](Troubleshooting-lt)** aprašo abu atvejus.
- **„Defender“ pažymėjo `.exe`** → žr. pastabą 1 žingsnyje; naudokite `.msi`.
