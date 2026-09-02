🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Klaidų ir saugumo problemų pranešimas

## 🐞 Radote klaidą ar norite naujos funkcijos?

**[Sukurkite pranešimą (issue)](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
yra forma, kuri jus pravedžios per visą procesą.

### Kas padaro pranešimą tikrai pataisomą

1. **Jūsų versija** — rodoma valdymo skydelio antraštėje.
2. **Jūsų platforma** — Windows `.msi`, macOS, Linux, Docker arba Home Assistant priedas.
3. **Ko tikėjotės** ir **kas įvyko**, ir maždaug kada.
4. **Įvykių žurnalas.** Eikite į **[Išplėstiniai duomenys](Advanced-Data-Tab-lt)** → Įvykių žurnalas → **📋 Kopijuoti**,
   apimdami laiką, kai kažkas nutiko ne taip. Tai bene naudingiausias dalykas, kurį galite pridėti.
5. RTK, ryšio ar „nutrūko ryšys“ problemoms: **RTK žurnalo eksportas** (CSV arba TXT) ir
   **ryšio nutrūkimų žurnalas** iš Ryšio žemėlapio ⚙️ — žr.
   **[RTK ir ryšio žemėlapiai](RTK-and-Link-Heat-Maps-lt)**.

### ⚠️ Prieš viešai ką nors įklijuodami

> **Niekada neįtraukite:**
> - savo **Lymow paskyros el. pašto ar slaptažodžio**
> - **neapdorotų žemėlapio ar GPS duomenų** — jūsų žemėlapis yra **jūsų sklypo riba**, o koordinatės
>   tiksliai atskleidžia, kur gyvenate
> - ekrano nuotraukų, kuriose matomas jūsų adresas, gatvė ar atpažįstama aplinka
>
> Pranešimo formoje kaip priminimas yra privatumo žymimasis langelis. Suliekite arba apkarpykite žemėlapio ekrano nuotraukas ir
> vietas apibūdinkite santykinai („tolimame kampe už pašiūrės“), o ne pagal koordinates.

Jei prižiūrėtojui kažkam diagnozuoti prireiks koordinačių lygio duomenų, jis jų paprašys
privačiai.

---

## 🔒 Radote saugumo pažeidžiamumą?

**Praneškite apie jį privačiai. Niekada viešame pranešime (issue).**

👉 **[Pranešti apie pažeidžiamumą](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Tai atveria **privatų saugumo pranešimą (security advisory)**, matomą tik prižiūrėtojui. Visos sąlygos yra
saugyklos
**[saugumo politikoje](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**,
kuri apima:

- **Palaikomos versijos** — naujausią leidimą
- **7 dienų patvirtinimo** tikslą
- **Koordinuotą atskleidimą** — laiką pataisyti, kol detalės taps viešos
- **Saugų prieglobstį (safe harbor)** sąžiningiems tyrimams
- **Apimtį** — kas įskaičiuojama ir kas ne
- **Nurodymus operatoriui** — kaip saugiai naudoti Toolkit

**Prašome viešai neskelbti veikiančių išnaudojimų (exploit).** Ši programinė įranga valdo mašiną su peiliais
žmonių kiemuose; viešas išnaudojimas kelia realų pavojų naudotojams dar prieš tai, kai pataisa juos pasiekia.

---

## 💬 Tiesiog turite klausimą?

**[Facebook grupė](https://www.facebook.com/share/g/1Jc7YfPStf/)** yra tinkama vieta —
maždaug 5 400 Lymow savininkų, ir kažkas paprastai jau bus susidūręs su jūsų problema. Pirmiausia peržiūrėkite
**[Trikčių šalinimą](Troubleshooting-lt)** ir **[DUK](FAQ-lt)**; juose aprašyta dauguma dalykų.

---

## 🙏 Ypač laukiamas atsiliepimas

**Gedimų atkūrimui reikia realaus pasaulio duomenų.** Klaidų kodų realiame gyvenime pasitaiko kur kas daugiau, nei
viena veja jų sukelia. Jei jūsų vejapjovė pateikia kodą, o Toolkit jį apdoroja — gerai ar prastai —
prašome parašyti:

- **kurį kodą** (Įvykių žurnalas jį įvardija paprasta kalba)
- **ką Toolkit padarė** — atkūrė, ėjo ratais, ar pasidavė?
- **ko tikėjotės**

Būtent toks atsiliepimas ir daro **[saugos apsaugas](Safety-Guards-and-Auto-Recovery-lt)** geresnes
visiems.

---

## Kuo šis projektas negali padėti

- **Aparatinės įrangos gedimai, garantija ir remontas** → kreipkitės į Lymow. Tai nepriklausomas bendruomenės
  projektas ir neturi su jais jokių ryšių.
- **Žemėlapių sudarymo problemos** (zonų braižymas, skaidymas, sujungimas) → tai daroma oficialioje Lymow
  programėlėje per Bluetooth.
- **Programinės aparatinės įrangos klaidos** → Toolkit praneša, ką sako vejapjovė; jis negali pakeisti programinės aparatinės
  įrangos veikimo.
