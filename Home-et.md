🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Lymow Toolkit v2 Beta wiki

Tasuta abipaneel **Lymow One** robotniidukile. Käivitad selle oma arvutis, logid sisse
**oma Lymow kontoga** ja see juhib sinu päris niidukit — ning oskab lisaks hulga asju, mida
ametlik rakendus ei oska: päris ajakava, niitmisajaloo kalendrit, tsoonide värskuse kaarti,
RTK ja raadioühenduse soojuskaarte ning kaitseid, mis niiduki ise pausile panevad ja taas
käima aitavad.

> **Sõltumatu kogukonnaprojekt — ei ole Lymowiga seotud, Lymowi heaks kiidetud ega Lymowi poolt toetatud.**
> Nimesid „Lymow“ ja „Lymow One“ kasutatakse ainult selleks, et kirjeldada, millega see töötab.

> **🧪 See on v2 BEETA — pargirežiim.** Praegu soovitatav neile, kellel on **kaks või enam niidukit**. Loe
> kõigepealt **[Beeta](Beta-et)**: mis sinu masinas muutub, kuidas tagasi minna, kuidas probleemist teatada. Stabiilne
> tööriistakomplekt on aadressil https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Laadi alla uusim beeta](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Enne alustamist

See tarkvara juhib **päris masinat, millel on pöörlevad terad**, ja seda pakutakse **ilma
garantiita**. Palun loe läbi **[Ohutus ja vastutusest loobumine](Safety-and-Disclaimer-et)** — see on lühike.

---

## Käima 5 minutiga

1. **Paigalda see** — vali allpool oma platvorm.
2. **Ava juhtpaneel** brauseris, tavaliselt aadressil `http://localhost:8787` (või
   telefonist `http://<that-computer's-IP>:8787`).
3. **Määra juhtpaneeli parool** ja seejärel **logi sisse oma Lymow kontoga** — sama e-posti aadress ja
   parool (või Google'i konto), mida kasutad ametlikus Lymow rakenduses.
4. **Jäta see tööle.** Ajakava, kaitsed ja ajaloo salvestamine töötavad kõik *sinu
   arvutist*. Brauseri vahekaart **ei** pea lahti jääma — programm aga peab töötama.
   Iga paigaldaja saab selle seadistada alati töötavaks taustateenuseks.

Täielik juhend: **[Esimene käivitus ja sisselogimine](First-Run-and-Sign-In-et)**

---

## Paigaldusjuhendid

| Platvorm | Juhend | Mida alla laadida |
|---|---|---|
| 🪟 **Windows 10/11** | **[Paigaldamine Windowsis](Install-Windows-et)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel või Apple Silicon) | **[Paigaldamine macOS-is](Install-macOS-et)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Paigaldamine Linuxis](Install-Linux-et)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (mis tahes OS, NAS, Pi) | **[Paigaldamine Dockeriga](Install-Docker-et)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[HA rakenduse (lisandmooduli) paigaldamine](Install-Home-Assistant-et)** | Rakendusepoe repositoorium |

Lisaks: **[Uuendamine](Updating-et)** · **[Eemaldamine](Uninstalling-et)**

---

## Pargirežiim (v2)

Kahe või enama niiduki kasutamine ühena: **[Pargirežiim](Fleet-Mode-et)** — asukohad, pargikaart, pargi juhtnupud, niidukipõhised vahekaardid, pargikalender, kaameraruudustik ja seadete saatmine.

## Kasutamine — viis vahekaarti

Juhtpaneelil on viis vahekaarti. Igaühel on siin oma leht:

| Vahekaart | Mis seal on |
|---|---|
| 📊 **[Ülevaade](Overview-Tab-et)** | Otseolek, kaart, ülekatted ning niitmise, pausi ja laadimisjaama nupud |
| 📷 **[Kaugjuhtimine](Remote-Tab-et)** | Otsekaamera, ise juhtimine, terade pöörlemine, LED, 4G sees/väljas |
| 🗓️ **[Kalender ja ajakava](Calendar-and-Scheduling-et)** | Niitmisajaloo kalender, värskus ja ajakava |
| 📜 **[Täpsemad andmed](Advanced-Data-Tab-et)** | Sündmuste logi, diagnostika, RTK logid, eksport |
| ⚙️ **[Seaded](Settings-Tab-et)** | Kaitsed, kaardi varukoopiad, konto, öövalgustid, **ajavöönd**, ühikud, juurdepääs eemalt |

## Süvenemiseks

- **[Lõikeseaded lahti seletatuna](Cutting-Settings-Explained-et)** — kõrgus, kiirus, muster, niitmise
  järjekord, radade vahe ja see üks reegel, mis otsustab, kas seade kehtib tsooni kohta või globaalselt.
- **[Kaardid, tsoonid ja varukoopiad](Maps-Zones-and-Backups-et)** — tsoonide ümbernimetamine, niitmine kahel kaardil,
  varundamine ja taastamine, kaardi kopeerimine teisele niidukile.
- **[RTK ja ühenduse soojuskaardid](RTK-and-Link-Heat-Maps-et)** — leia surnud kohad, vali RTK tugijaamale asukoht
  ja püüa juhuslikud katkestused automaatselt kinni.
- **[Kaitsed ja automaatne taastumine](Safety-Guards-and-Auto-Recovery-et)** — mis paneb niiduki
  pausile, mis kustutab rikked sinu eest ja mida see meelega ei tee.
- **[Juurdepääs eemalt ja sinu telefon](Remote-Access-and-Phone-et)** — püsiv link, QR-kood
  ja kuidas lisada see avakuvale nagu rakendus.

## 📖 Sisseehitatud sõnastik

Iga rakenduses kasutatav termin on defineeritud **rakenduse sees** — puuduta versiooni kõrval olevat **📖**. See on rühmitatud
vahekaartide kaupa, otsitav, seletab lahti kõik lühendid, selgitab, mida iga seade ja selle valikud teevad, ning katab
kõik 113 niiduki vea- ja hoiatuskoodi. See avaneb sellel vahekaardil, mida parajasti vaatad.

## Kui midagi on valesti

- **[Tõrkeotsing](Troubleshooting-et)** — alusta siit.
- **[KKK](FAQ-et)** — kõige sagedamini esitatavad küsimused.
- **[Vigadest ja turvaprobleemidest teatamine](Reporting-Bugs-and-Security-et)** — kuidas teatada
  ja mida ei tohi kunagi avalikult jagada.
- **[Väljalasete ajalugu](Release-History)** — mis muutus, uusimad eespool.

---

## ☕ Annetused

Kui Toolkit on sulle kasulik, saad selle arendust toetada aadressil
**<https://ko-fi.com/lymow_toolkit>**.

See on tasuta ja jääb alati tasuta — annetused on teretulnud, kuid neid ei oodata kunagi.

## Kogukond

👉 **Facebooki grupp:** https://www.facebook.com/share/g/1Jc7YfPStf/

Küsimused, funktsiooniideed ja „kas sul juhtus ka nii?“ kuuluvad kõik sinna. Veateated on
parem esitada [probleemidena](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Tänud

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — Home Assistanti
integratsioon Lymow One'ile ja autoriteetne teatmeallikas seadme protokolli kohta, millele see
projekt on üles ehitatud. Suur tänu sellele projektile ja selle autoritele.
