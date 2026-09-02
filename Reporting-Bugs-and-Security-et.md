🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt)

# Vigadest ja turvaprobleemidest teatamine

## 🐞 Leidsid vea või soovid funktsiooni?

**[Ava probleem (issue)](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose)** —
seal on vorm, mis juhatab su sellest läbi.

### Mis teeb teate tegelikult parandatavaks

1. **Sinu versioon** — näidatud juhtpaneeli päises.
2. **Sinu platvorm** — Windowsi `.msi`, macOS, Linux, Docker või Home Assistanti lisandmoodul.
3. **Mida sa ootasid** vs **mis juhtus** ja umbes millal.
4. **Sündmuste logi.** Mine **[Täpsemad andmed](Advanced-Data-Tab-et)** → Sündmuste logi → **📋 Kopeeri**,
   kattes aja, mil asi valesti läks. See on kaugelt kõige kasulikum, mida saad lisada.
5. RTK, ühenduse või „läks võrgust ära“ probleemide puhul: **RTK logi eksport** (CSV või TXT) ja
   **katkestuste logi** ühenduse soojuskaardi ⚙️ alt — vaata
   **[RTK ja ühenduse soojuskaardid](RTK-and-Link-Heat-Maps-et)**.

### ⚠️ Enne kui midagi avalikult kleebid

> **Ära kunagi lisa:**
> - oma **Lymow konto e-posti või parooli**
> - **toorest kaardi- või GPS-andmeid** — sinu kaart on **sinu kinnistu piir** ja koordinaadid
>   annavad täpselt teada, kus sa elad
> - ekraanipilte, millel on näha su aadress, tänav või äratuntav ümbrus
>
> Probleemivormil on meeldetuletuseks privaatsuse märkeruut. Uduta või kärbi kaardi ekraanipilte ja
> kirjelda asukohti suhteliselt („kauge nurk kuuri taga“) selle asemel et koordinaadi järgi.

Kui hooldajal on millegi diagnoosimiseks vaja koordinaaditäpsusega andmeid, palub ta neid
privaatselt.

---

## 🔒 Leidsid turvanõrkuse?

**Teata sellest privaatselt. Mitte kunagi avalikus probleemis (issue).**

👉 **[Teata turvanõrkusest](https://github.com/AppGuy77/lymow-toolkit-v2-beta/security/advisories/new)**

See avab **privaatse turvateate (security advisory)**, mida näeb ainult hooldaja. Täielikud
tingimused on hoidla
**[turvapoliitikas](https://github.com/AppGuy77/lymow-toolkit-v2-beta/blob/main/SECURITY.md)**,
mis hõlmab:

- **Toetatud versioonid** — uusim väljalase
- **7-päevane kinnituse** eesmärk
- **Kooskõlastatud avalikustamine** — aeg parandamiseks enne, kui üksikasjad avalikuks lähevad
- **Turvasadam (safe harbor)** heausksele uurimistööle
- **Ulatus** — mis loeb ja mis mitte
- **Käitusjuhised operaatorile** — kuidas Toolkiti turvaliselt käitada

**Palun ära avalda töötavaid ründeid (exploite) avalikult.** See tarkvara juhib masinat, millel on
terad, inimeste õuedes; avalik rünne seab päris kasutajad ohtu enne, kui parandus nendeni jõuab.

---

## 💬 Lihtsalt küsimus?

**[Facebooki grupp](https://www.facebook.com/share/g/1Jc7YfPStf/)** on selleks õige koht —
umbes 5400 Lymowi omanikku, ja keegi on tavaliselt su probleemiga juba kokku puutunud. Vaata
esmalt **[Tõrkeotsing](Troubleshooting-et)** ja **[KKK](FAQ-et)**; need katavad enamiku sellest.

---

## 🙏 Tagasiside, mida eriti oodatakse

**Rikete taastumine vajab päriselulisi andmeid.** Looduses on palju rohkem veakoode, kui üks murulapp
kunagi tekitab. Kui su niiduk viskab koodi ja Toolkit tegeleb sellega — hästi või halvasti —
palun ütle:

- **milline kood** (Sündmuste logi nimetab selle lihtsas keeles)
- **mida Toolkit tegi** — taastus, jäi silmusesse, andis alla?
- **mida sa ootasid**

See tagasiside teebki **[turvakaitsed](Safety-Guards-and-Auto-Recovery-et)** kõigi jaoks paremaks.

---

## Millega see projekt aidata ei saa

- **Riistvararikked, garantii ja remont** → võta ühendust Lymowiga. See on sõltumatu
  kogukonnaprojekt ja sellel ei ole nendega mingit seost.
- **Kaardistamise probleemid** (tsoonide joonistamine, jagamine, ühendamine) → seda tehakse
  ametlikus Lymow rakenduses Bluetoothi kaudu.
- **Püsivara vead** → Toolkit teatab, mida niiduk ütleb; see ei saa muuta püsivara käitumist.
