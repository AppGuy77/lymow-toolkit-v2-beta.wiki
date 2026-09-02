🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Lymow Toolkit v2 Beta Wiki

Nemokamas papildomas valdymo skydelis **Lymow One** robotui vejapjovei. Jį paleidžiate savo
kompiuteryje, prisijungiate su **savo Lymow paskyra**, ir jis valdo jūsų tikrą vejapjovę — be to,
moka daugybę dalykų, kurių oficiali programėlė nemoka: tikrą tvarkaraštį, pjovimo istorijos
kalendorių, kiekvienos zonos šviežumo žemėlapį, RTK ir radijo ryšio žemėlapius bei saugos apsaugas,
kurios pačios pristabdo ir atkuria vejapjovę.

> **Nepriklausomas bendruomenės projektas — nesusijęs su Lymow, Lymow jo nepatvirtino ir nepalaiko.**
> „Lymow“ ir „Lymow One“ vartojami tik apibūdinti, su kuo jis veikia.

> **🧪 Tai v2 BETA — Fleet Mode.** Kol kas rekomenduojama žmonėms, turintiems **du ar daugiau robotų**. Pirmiausia perskaitykite
> **[Beta](Beta-lt)**: kas pasikeičia jūsų kompiuteryje, kaip grįžti atgal, kaip pranešti apie problemą. Stabilus
> Toolkit yra https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Atsisiųsti naujausią beta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Prieš pradedant

Ši programinė įranga valdo **tikrą mašiną su besisukančiais peiliais** ir teikiama **be jokios
garantijos**. Perskaitykite **[Sauga ir atsakomybės apribojimas](Safety-and-Disclaimer-lt)** — tai trumpa.

---

## Paleiskite per 5 minutes

1. **Įdiekite** — pasirinkite savo platformą žemiau.
2. **Atidarykite valdymo skydelį** naršyklėje, paprastai `http://localhost:8787` (arba
   `http://<that-computer's-IP>:8787` iš telefono).
3. **Nustatykite valdymo skydelio slaptažodį**, tada **prisijunkite su savo Lymow paskyra** — tuo pačiu
   el. paštu ir slaptažodžiu (arba Google paskyra), kuriuos naudojate oficialioje Lymow programėlėje.
4. **Palikite veikti.** Tvarkaraščiai, saugos apsaugos ir istorijos įrašymas veikia *jūsų
   kompiuteryje*. Naršyklės kortelė **neprivalo** likti atidaryta — bet programa turi veikti.
   Kiekvienas diegimo paketas gali ją nustatyti kaip nuolat veikiančią foninę paslaugą.

Išsamus aprašymas: **[Pirmasis paleidimas ir prisijungimas](First-Run-and-Sign-In-lt)**

---

## Diegimo vadovai

| Platforma | Vadovas | Ką atsisiunčiate |
|---|---|---|
| 🪟 **Windows 10/11** | **[Diegimas Windows](Install-Windows-lt)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel arba Apple Silicon) | **[Diegimas macOS](Install-macOS-lt)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Diegimas Linux](Install-Linux-lt)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (bet kuri OS, NAS, Pi) | **[Diegimas su Docker](Install-Docker-lt)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[HA programėlės (priedo) diegimas](Install-Home-Assistant-lt)** | Programėlių parduotuvės saugykla |

Taip pat: **[Atnaujinimas](Updating-lt)** · **[Pašalinimas](Uninstalling-lt)**

---

## Fleet Mode (v2)

Dviejų ar daugiau robotų valdymas kaip vieno: **[Fleet Mode](Fleet-Mode-lt)** – vietos, parko žemėlapis, parko valdikliai,
atskirų robotų skirtukai, parko Kalendorius, kamerų tinklelis ir transliuojami nustatymai.

## Naudojimas — penkios kortelės

Valdymo skydelyje yra penkios kortelės. Kiekviena turi savo puslapį čia:

| Kortelė | Kas joje yra |
|---|---|
| 📊 **[Apžvalga](Overview-Tab-lt)** | Tiesioginė būsena, žemėlapis, sluoksniai ir valdikliai Pjauti / Pristabdyti / Į stotelę |
| 📷 **[Nuotolinis valdymas](Remote-Tab-lt)** | Tiesioginė kamera, vairavimas patiems, peilių sukimas, LED, 4G įjungimas / išjungimas |
| 🗓️ **[Kalendorius ir tvarkaraščiai](Calendar-and-Scheduling-lt)** | Pjovimo istorijos kalendorius, šviežumas ir tvarkaraštis |
| 📜 **[Išplėstiniai duomenys](Advanced-Data-Tab-lt)** | Įvykių žurnalas, diagnostika, RTK žurnalai, eksportas |
| ⚙️ **[Nustatymai](Settings-Tab-lt)** | Saugos apsaugos, žemėlapio atsarginės kopijos, paskyra, naktinė šviesa, **laiko juosta**, vienetai, nuotolinė prieiga |

## Gilyn

- **[Pjovimo nustatymų paaiškinimas](Cutting-Settings-Explained-lt)** — aukštis, greitis, raštas, pjovimo
  tvarka, juostų tarpas ir vienintelė taisyklė, lemianti, ar nustatymas yra zonos, ar bendrasis.
- **[Žemėlapiai, zonos ir atsarginės kopijos](Maps-Zones-and-Backups-lt)** — pervadinkite zonas, pjaukite per du
  žemėlapius, darykite atsargines kopijas ir atkurkite, nukopijuokite žemėlapį į antrą vejapjovę.
- **[RTK ir ryšio žemėlapiai](RTK-and-Link-Heat-Maps-lt)** — raskite „mirtingas“ vietas, parinkite vietą RTK bazinei
  stočiai ir automatiškai pagaukite atsitiktinius ryšio nutrūkimus.
- **[Saugos apsaugos ir automatinis atkūrimas](Safety-Guards-and-Auto-Recovery-lt)** — kas pristabdo
  vejapjovę, kas už jus pašalina gedimus ir ko sąmoningai nedaroma.
- **[Nuotolinė prieiga ir jūsų telefonas](Remote-Access-and-Phone-lt)** — nuolatinė nuoroda, QR
  kodas ir kaip įsidėti į pradžios ekraną kaip programėlę.

## 📖 Įmontuotas žodynėlis

Kiekvienas programėlės terminas paaiškintas **pačioje programėlėje** — bakstelėkite **📖** šalia versijos. Jis
sugrupuotas pagal korteles, jame galima ieškoti, iššifruotos visos santrumpos, paaiškinta, ką daro kiekvieno nustatymo
parinktys, ir aprašyti visi 113 vejapjovės klaidų ir įspėjimų kodai. Jis atsidaro toje kortelėje, kurią tuo metu žiūrite.

## Kai kas nors negerai

- **[Trikčių šalinimas](Troubleshooting-lt)** — pradėkite čia.
- **[DUK](FAQ-lt)** — dažniausiai kylantys klausimai.
- **[Pranešimas apie klaidas ir saugumo problemas](Reporting-Bugs-and-Security-lt)** — kaip pranešti ir
  ko niekada neskelbti viešai.
- **[Versijų istorija](Release-History)** — kas pasikeitė, naujausia viršuje.

---

## ☕ Parama

Jei Toolkit jums naudingas, galite paremti jo kūrimą adresu
**<https://ko-fi.com/lymow_toolkit>**.

Jis nemokamas ir visada toks bus — už paramą dėkojame, bet jos niekada nesitikime.

## Bendruomenė

👉 **Facebook grupė:** https://www.facebook.com/share/g/1Jc7YfPStf/

Klausimai, idėjos naujoms funkcijoms ir „ar jums irgi taip nutiko?“ — viskas ten. Pranešimus apie klaidas
geriau teikti kaip [problemas (issues)](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Padėka

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — Home Assistant integracija
Lymow One vejapjovei ir autoritetingas įrenginio protokolo šaltinis, kuriuo remiasi šis projektas.
Didžiulis ačiū tam projektui ir jo autoriams.
