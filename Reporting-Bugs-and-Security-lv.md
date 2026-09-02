🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · **🇱🇻 Latviešu** · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Kļūdu un drošības problēmu ziņošana

## 🐞 Atradāt kļūdu vai vēlaties jaunu funkciju?

**[Atveriet problēmu (issue)](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
ir veidlapa, kas jūs izvedīs cauri procesam.

### Kas padara ziņojumu tiešām labojamu

1. **Jūsu versija** — redzama informācijas paneļa galvenē.
2. **Jūsu platforma** — Windows `.msi`, macOS, Linux, Docker vai Home Assistant papildinājums.
3. **Ko sagaidījāt** pret **ko notika**, un aptuveni kad.
4. **Notikumu žurnāls.** Ejiet uz **[Papildu dati](Advanced-Data-Tab-lv)** → Notikumu žurnāls → **📋 Kopēt**,
   aptverot laiku, kad kaut kas nogāja greizi. Tas ir ar lielu pārsvaru visnoderīgākais, ko varat pievienot.
5. RTK, savienojuma vai «pazuda bezsaistē» problēmām: **RTK žurnāla eksports** (CSV vai TXT) un
   **zudumu žurnāls** no Savienojuma kartes ⚙️ — skatiet
   **[RTK un savienojuma karstuma kartes](RTK-and-Link-Heat-Maps-lv)**.

### ⚠️ Pirms kaut ko ielīmējat publiski

> **Nekad neiekļaujiet:**
> - savu **Lymow konta e-pastu vai paroli**
> - **neapstrādātus kartes vai GPS datus** — jūsu karte ir jūsu **īpašuma robeža**, un koordinātas
>   precīzi atklāj, kur jūs dzīvojat
> - ekrānuzņēmumus, kuros redzama jūsu adrese, iela vai atpazīstama apkārtne
>
> Problēmu veidlapā ir privātuma izvēles rūtiņa kā atgādinājums. Aizmiglojiet vai apgrieziet kartes ekrānuzņēmumus un
> aprakstiet vietas relatīvi («tālajā stūrī aiz šķūņa»), nevis pēc koordinātām.

Ja uzturētājam kaut kā diagnosticēšanai vajadzēs koordinātu līmeņa datus, viņš tos palūgs privāti.

---

## 🔒 Atradāt drošības ievainojamību?

**Ziņojiet par to privāti. Nekad publiskā problēmā.**

👉 **[Ziņot par ievainojamību](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

Tas atver **privātu drošības brīdinājumu (advisory)**, redzamu tikai uzturētājam. Pilni noteikumi ir
repozitorija
**[drošības politikā (Security Policy)](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**,
kas aptver:

- **Atbalstītās versijas** — jaunāko laidienu
- **7 dienu apstiprinājuma** mērķi
- **Koordinētu atklāšanu** — laiku labojumam, pirms detaļas kļūst publiskas
- **Drošo ostu (safe harbor)** godprātīgai izpētei
- **Tvērumu** — kas ir svarīgs un kas ne
- **Norādes operatoram** — kā toolkit lietot droši

**Lūdzu, nepublicējiet strādājošus ekspluatācijas paņēmienus (exploits) publiski.** Šī programmatūra vada
mašīnu ar asmeņiem cilvēku pagalmos; publisks exploit apdraud īstus lietotājus, pirms labojums var tos sasniegt.

---

## 💬 Vienkārši ir jautājums?

**[Facebook grupa](https://www.facebook.com/share/g/1Jc7YfPStf/)** ir īstā vieta — aptuveni 5400 Lymow
īpašnieku, un kāds parasti jau ir saskāries ar jūsu problēmu. Vispirms apskatiet
**[Problēmu novēršanu](Troubleshooting-lv)** un **[BUJ](FAQ-lv)**; tie aptver lielāko daļu.

---

## 🙏 Atsauksmes, kas ir īpaši gaidītas

**Kļūmju atkopšanai vajadzīgi reāli dati.** Dabā ir daudz vairāk kļūdu kodu, nekā rada jebkurš viens
zālājs. Ja jūsu pļāvējs izmet kodu un toolkit to apstrādā — labi vai slikti —, lūdzu, pastāstiet:

- **kurš kods** (Notikumu žurnāls to nosauc vienkāršā valodā)
- **ko toolkit izdarīja** — atkopās, riņķoja pa apli, padevās?
- **ko jūs sagaidījāt**

Tieši šīs atsauksmes padara **[drošības aizsargus](Safety-Guards-and-Auto-Recovery-lv)** labākus visiem.

---

## Ar ko šis projekts nevar palīdzēt

- **Aparatūras kļūmes, garantija un remonts** → sazinieties ar Lymow. Šis ir neatkarīgs kopienas
  projekts, un tam nav nekādas saistības ar viņiem.
- **Kartēšanas problēmas** (zonu zīmēšana, sadalīšana, apvienošana) → to dara oficiālajā Lymow
  lietotnē pa Bluetooth.
- **Programmaparatūras kļūdas** → toolkit ziņo to, ko saka pļāvējs; tas nevar mainīt programmaparatūras
  uzvedību.
