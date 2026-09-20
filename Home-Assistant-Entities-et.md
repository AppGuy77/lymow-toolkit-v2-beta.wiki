🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Sinu niiduk Home Assistantis

Kaks eri asja jagavad siin nime „Home Assistant“ ja tasub teada, kumba sa soovid:

| | Mis see on |
|---|---|
| **[Rakendus (lisandmoodul)](Install-Home-Assistant-et)** | Kogu Toolkiti töölaud, mis töötab sinu Home Assistanti masinas. |
| **See leht** | Avaldab sinu niiduki **Home Assistanti** seadmena olemitega, mille põhjal saad automatiseerida. |

Need töötavad koos ja mõlemat saab kasutada ka eraldi. See leht käib teise kohta.

---

## Mida sa saad

Seade umbes **70 olemiga**: aku, olek ja vead, RTK fikseering, täpsus, satelliidid ja korrektsiooni
vanus, WiFi või 4G koos signaalitugevusega, lõikekõrgus, terade ja sõidukiirus, seansi pindala, aeg
ja edenemine, kogusummad, kaartide loend, püsivara ja seerianumbrid.

**RTK fix** on Toolkiti otsus, mitte toorlipp: niiduki positsioneerimislipp, mida RTK-vastuvõtja enda värske näit tõstab, kui see ütleb Fikseeritud või Ujuv — sama väärtus, mida täpsusvalvur hindab (v2.2.2). Toorlipp on endiselt olemas nimega **Position quality**.

Kaks kõige kasulikumat on **Praegune tsoon** ja **Praegune koridor**. Niiduk ei teata kumbagi — Toolkit
arvutab need välja oma asukohast sinu kaardil. Kus tsoonid kattuvad, on Praegune tsoon see, mida parajasti niidetakse — tsoon, mille käimasolev niitmine valis ja pole veel lõpetanud — mitte suvaline hulknurk, kuhu niiduk juhtub jääma. **Laadimisjaama koridoris**, mis lülitub sisse, on puhas
garaažiukse käivitaja, palju parem kui pelgalt olekust oletamine.

**Juhtimise** sisselülitamine (vaikimisi väljas) lisab: Laadimisjaama, Laadimisjaama ja tühista töö,
Tühista töö, Kustuta viga, Enesekontroll, WiFi/4G lüliti, tulede lüliti, lõikekõrguse juhtnupu ja
sõidunupud. **Tehaseseadete taastamist ei avata kunagi.**

> Alates versioonist v1.50.2 pole eraldi kaamera olemit ega kaamera lülitit — otsekaamera asub
> töölaua kaugjuhtimise kaardil (Toolkiti enda vaheleht „Kaugjuhtimine“, allpool põimituna). Kui sul oli vana
> kaamera olem, siis uuendus eemaldab selle sinu eest.

---

## Sul on vaja MQTT brokerit

Home Assistant suhtleb selliste seadmetega MQTT kaudu, seega on sul vaja brokerit. Tavaline valik on
rakendus **Mosquitto broker**, mis paigaldatakse Home Assistanti poest samamoodi nagu iga teine
rakendus. Pane tähele kasutajanime ja parooli, mille sellele annad.

---

## Seadistamine

Toolkitis **Seaded → Home Assistant**.

1. Lülita sisse **Avalda Home Assistantis**.
2. Täida oma brokeri aadress, port, kasutajanimi ja parool.
3. Soovi korral märgi **Luba Home Assistantil niidukit juhtida**. Jäta see välja, kui soovid ainult
   näite — väljas olekus ei avaldata nuppe ja lüliteid üldse.
4. Vajuta **Salvesta**.

Juba see üksi annab sulle seadme ja selle olemid: Home Assistant avastab need ise ja mingit YAML-i
pole vaja kirjutada.

### Lase Toolkitil ülejäänu ära teha

Sama paneeli ülaosas on **Seadista Home Assistant**. Kleebi juurdepääsuvõti, vajuta nuppu ja see:

- **paigaldab ja käivitab Mosquitto brokeri** ning loob selle sisselogimise — ülaltoodud sammu „Sul on
  vaja MQTT brokerit“ ei ole sul üldse vaja
- lisab Home Assistanti **MQTT integratsiooni**
- paigutab niiduki alasse **Muru**
- ehitab niidukile **töölaua**

See **kontrollib esmalt, mis sul juba olemas on** ja loetleb selle, seejärel teeb ainult selle, mis
puudub — nii et selle uuesti vajutamine töötaval paigaldusel võtab sekundeid. Iga samm näitab
**järelejäänud aega** ja töö jookseb Toolkitis endas: võid lehelt lahkuda, vahelehti vahetada või
lehe uuesti laadida ja see jätkab. Raspberry Pi peal võtab esimene kord mõne minuti, millest peaaegu
kogu kulub brokeri paigaldamisele.

**Võtme hankimine:** Home Assistantis vajuta külgriba allosas oma kasutajanime, ava vaheleht
**Turvalisus**, keri jaotiseni **Pikaajalised juurdepääsuvõtmed** ja vajuta **Loo võti**. Kopeeri see
ja kleebi Toolkitisse. Seda hoitakse ainult sinu masinas.

**Aadressi** võib jätta tühjaks — kasutatakse `homeassistant.local` pordil `8123`. Kui see nimi sinu
võrgus ei lahene, tipi selle asemel IP-aadress. Sul pole vaja välja mõelda, kas see kasutab HTTPS-i —
Toolkit proovib mõlemat ja jätab alles selle, mis vastab.

Vajuta nuppu uuesti, millal iganes soovid. See **uuendab** juba olemasolevat, mitte ei tee koopiaid,
seega on ohutu seda pärast uuendust uuesti käivitada — ja kui sul on mitu niidukit, saab igaüks oma
töölaua, mis on niiduki järgi nimetatud.

---

## Töölaud, mille see ehitab

Andurid, juhtnupud ja — ülaosas — Toolkiti **vaheleht „Kaugjuhtimine“ ise**: otsekaamera koos peal
oleva juhtkangiga, telemeetria, mis on sõites oluline, tuled ning samad lõikekõrguse ja terade
juhtnupud, mis saad Toolkitis. Laadimisjaama ja Tühista töötavad sõidu ajal ning **Peata** väljub
kaugjuhtimisest, selle asemel et jätta niiduk sellesse.

> ### ⚠️ Terad ja kaamera
> Nagu Toolkitiski, on kaugjuhtimisel sõitmine avatud ainult siis, kui otsekaamera pilt tuleb,
> ja terad peatuvad iseenesest, kui see peatub. Vaata
> **[Ohutus ja vastutusest loobumine](Safety-and-Disclaimer-et)**.

### Kui jõuad Home Assistantini HTTPS-i kaudu

Brauser ei näita `http`-lehte `https`-lehe sees — sellest ei saa mööda ja pole ka seadet, mis seda
muudaks. Nii et kui sinu Home Assistant on avaldatud `https` kaudu (DDNS-nimi, pöördproksi, Nabu Casa),
kasutab kaugjuhtimise kaart sinu **kodust eemal oleku linki**, mis on `https`. Toolkit arvutab selle ise
välja, küsides Home Assistantilt, kuidas selleni jõutakse.

Kui **Kaugjuurdepääs** on välja lülitatud, pole `https`-aadressi, mida kasutada, seega jäetakse kaart
välja ja seadistuse aruanne ütleb sulle miks. Kõik muu — andurid, nupud, lõikekõrgus — töötab edasi.
Lülita kaugjuurdepääs uuesti sisse ja kaart tuleb iseenesest tagasi.

---

## Telefoniteavitused

Kui **Avalda Home Assistantis** on sees, saadab Toolkit niiduki iga liigutuse tõuketeavitusena sinu telefoni Home Assistanti rakendusse: niitmine alustatud, jõudis niitmiseks valitud alasse ja alustas selle niitmist (alasid, millest ta teel vaid läbi sõidab, ei teatata), ala valmis, edenemise vahe-eesmärgid, niitmine valmis koos kokkuvõtetega, naaseb laadimisjaama, tagasi laadimisjaamas, täis laetud, peatatud, vead koos rikke nimega, kinni, üles tõstetud, võrguühenduseta — pluss see, mida Toolkit ise tegi (ajastatud käivitus, automaatne jätkamine, RTK- või ühendusevalve paus, laadimisjaama tühja aku tõttu, turvaseiskamine). Iga sõnum nimetab niidukit, nii et pargi puhul loed „Johnny 5: tagasi laadimisjaamas, laeb (62%)“.

Need lähevad Home Assistanti enda kaudu igasse telefoni, kus on Home Assistant Companion rakendus (lisandmoodulis pääsutunnust vaja pole). **Seaded → Home Assistant → Telefoniteavitused** all valid telefonid, lülitad neli sündmuste rühma sisse või välja, sead edenemise vahe-eesmärgid ja täis laetud taseme ning vajutad **Saada testteavitus**, et näha täpselt, mida Home Assistant vastas.

**Igal teavitusel on oma lüliti** (v2.2.0). **Vali teavitused…** avab täisloendi 66 sõnumist, mida Toolkit saata saab — iga sõnumi kohta üks rida, mitte ainult neli rühma — igaühel sisse/välja lüliti, täpne tekst, mida telefon näitab, ja nupp **Testi**, mis saadab selle ühe sõnumi kohe sinu telefonidesse. Rühma kaupa „Kõik sisse“ / „Kõik välja“, „Vaikeväärtused“ ja otsingukast; nupu kõrval olev loendur näitab, mitu on sees. See on üks loend kogu konto kohta, salvestatud Toolkitisse, nii et kõik brauserid näevad sama. Sõnum saadetakse ainult siis, kui tõuketeavitused on sees, selle rühm on sees ja tema enda lüliti on sees; sündmuse olem käivitub endiselt iga sündmuse peale. Sõnumid, nende tegevusnupud ja näidistekstid saabuvad seadetes valitud keeles. Nupud **Paus, Jätka, Laadimisjaama, Tühista töö ja Kustuta viga** on teavitusel ja kasutavad sama käsuteed nagu armatuurlaua nupud, seega vajavad valikut **Luba Home Assistantil niidukit juhtida**. Iga sündmus käivitab lisaks niiduki kohta Home Assistanti **sündmuse olemi** sinu enda automatiseerimiste ja kõlariteadaannete jaoks.

Ka niiduki enda sõnumid saadetakse — vihm tuvastatud, laadimishäire, geopiirde lukk, uus püsivara, tema enda ajastatud käivitus, laadimisjaamas vea tõttu — igaüks oma reaga loendis, rühmas, kuhu see kuulub.

Teavitused ei sõltu sündmuste logist: need saadetakse ka siis, kui „Logi sündmused“ on väljas.

---

## Otsast alustamine — Kustuta andmed

Seadistamise kõrval on **Kustuta andmed**. See eemaldab kõik, mille Toolkit Home Assistanti pani —
MQTT integratsiooni, selle niiduki töölaua (ja selle vana kaamera olemi, kui see sul veel on), ala
Muru, tema loodud sisselogimise ja Mosquitto lisandmooduli — seejärel kustutab brokeri seaded, aadressi
ja sinu masinasse salvestatud võtme. See küsib kõigepealt ja loetleb täpselt, mida eemaldatakse.

Sinu niidukit, tema kaarte ja ajalugu ei puudutata kunagi ning midagi muud Home Assistantis ei
puudutata. Kui soovid, et ka töölaud eemaldataks, ühenda niiduk enne selle kasutamist — need on
nimetatud kindla niiduki järgi, seega leiab see need üles ainult siis, kui mõni on ühendatud.

## Probleeme?

**„Home Assistant already has an MQTT integration…“** — Home Assistant lubab ainult ühte MQTT
integratsiooni ja ükski sinu niiduki olemitest ei jõudnud kohale läbi selle, mis tal on, seega osutab
see teisele brokerile. Eemalda see menüüst **Settings → Devices & Services → MQTT** ja vajuta uuesti
Seadista. Kui just lülitasid voo sisse, oota esmalt paar sekundit ja proovi uuesti.

**Home Assistantis ei ilmu midagi** — kontrolli, et **Avalda Home Assistantis** oleks sees ja paneel
ütleks „ühendatud“. Brokeri aadress, kasutajanimi ja parool on tavalised süüdlased.

**Nupud ja lülitid on puudu** — **Luba Home Assistantil niidukit juhtida** on väljas. Väljas olekus ei
avaldata neid üldse, seega pole Home Assistantis midagi leida.

**„Home Assistant rejected the token“** — võtmed saab tühistada ja need ei püsi mõne taastamise järel.
Loo uus ja kleebi see uuesti.

**„Not connected. Check the address, port, username and password.“** — tavaliselt on brokeri
sisselogimine Home Assistantis kustutatud. Vajuta uuesti **Seadista Home Assistant**: see märkab, et
sisselogimine enam ei tööta, loob uue ja ühendub uuesti. Sinu enda brokerit ei puudutata kunagi.

Rohkem leiad lehelt **[Tõrkeotsing](Troubleshooting-et)**.
