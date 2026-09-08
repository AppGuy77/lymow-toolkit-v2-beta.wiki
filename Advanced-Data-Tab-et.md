🌐 [🇬🇧 English](Advanced-Data-Tab) · [🇳🇱 Nederlands](Advanced-Data-Tab-nl) · [🇩🇪 Deutsch](Advanced-Data-Tab-de) · [🇫🇷 Français](Advanced-Data-Tab-fr) · [🇪🇸 Español](Advanced-Data-Tab-es) · [🇩🇰 Dansk](Advanced-Data-Tab-da) · [🇫🇮 Suomi](Advanced-Data-Tab-fi) · [🇸🇪 Svenska](Advanced-Data-Tab-sv) · [🇨🇿 Čeština](Advanced-Data-Tab-cs) · [🇸🇰 Slovenčina](Advanced-Data-Tab-sk) · [🇭🇺 Magyar](Advanced-Data-Tab-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Advanced-Data-Tab-lv) · [🇱🇹 Lietuvių](Advanced-Data-Tab-lt) · [🇮🇹 Italiano](Advanced-Data-Tab-it) · [🇵🇹 Português](Advanced-Data-Tab-pt)

# 📜 Täpsemate andmete vaheleht

Kõik täpsem ühes kohas, kokkuvolditavates sektsioonides. Miski siin ei ole igapäevaseks niitmiseks
vajalik — kuid siit vaatad siis, kui midagi läks valesti, ja just see teeb hea vearaporti.

## Niitmisajalugu ja kogusummad 🧰

Sinu lõpetatud niitmised ja jooksvad kogusummad: niidetud pindala, kulunud aeg, lõpetatud niitmiste arv.

**Laadi see alla.** Niitmisajaloo sektsioonis on **ekspordivahemik** — Täna, See nädal, Viimased 30 päeva, Kõik või kohandatud alates/kuni — koos valikutega **📋 Copy · ⬇ CSV · ⬇ TXT**. Fail on jaotatud kolme ossa: sinu **kogusummad**, **iga niitmine** vahemikus (kuupäev, tsoonid, pindala, %, aeg ja kulutatud aku) ning **tsoonipõhine jaotus**. Tsoonipõhised seaded on sinu **praegused** kaardiseaded, sest niiduk salvestab, millised tsoonid iga niitmine niitis, ning selle pindala/aja/%, aga mitte seadeid, mida ta tol ajal kasutas. Suur **Kõik**-eksport loeb kogu pilveajaloo, seega võib see veidi aega võtta — nupud näitavad laadimisikooni ja jäävad keelatuks, kuni fail on valmis, nii et üks puudutus on piisav.

## Reaalaja diagnostika 🧰

- **Mootor ja terad** — veo- ja teraprobleemid, millest niiduk teatab, lihtsas keeles:
  ülekuumenemine, kinnijäämine/takistus, ülevool, kinni jäänud, tõstmine/kalle. Siin on ka mootori
  temperatuur ja voolutarve; kõrge vool tähendab, et mootor võitleb millegagi.
- **Toolkiti arvuti** — vaba ruum kettal, kus on Toolkiti andmed, reaalajas. Alla 2 GB muutub punaseks: Home
  Assistantis on see piir, millest allpool lisandmoodulite uuendusi enam ei pakuta ja andmebaas võib üles öelda.
  See paneel avaneb ka siis, kui Home Assistanti enda Salvestusruumi leht ei avane.
  See ütleb ka, kui ketas on **kirjutuskaitstud** (Linux teeb seda pärast kettaviga — ketas võib olla rikkis):
  siis ei saa midagi salvestada, niiduki käsud lähevad ikka välja, aga teatavad, et varukoopiat ei tehtud.
- **RTK / GPS** — fikseeringu kvaliteet (Fikseering puudub / Ujuv / RTK fikseeritud) Toolkiti otsusena niiduki positsioneerimislipu ja RTK-vastuvõtja enda värske näidu põhjal (märkus ütleb, kumb otsustas, kui need lahku lähevad), horisontaalne täpsus meetrites, jälgitavad satelliidid sageduste kaupa, signaali-müra suhe ja tugijaama parandusandmete vanus (väiksem on värskem ja parem).
- **Võrk / mobiilne** — millisel ühendusel niiduk on, WiFi nimi ja signaal, LTE signaal, SIM-i olek.
- **„Kõik“** — kõik niiduki saadetud väärtused, töötlemata kujul. Kasulik, kui keegi palub sul midagi
  konkreetset kontrollida.

Hoia kursorit iga väärtuse kõrval oleval **?**-il, et saada lihtne selgitus, mida see tähendab.

## 🔋 Aku ja laadimine *(v1.46, ümber ehitatud v1.49)*

Aku teeb kolme eri asja ja kuni versioonini v1.49 nägi see logi neist ainult ühte. See teadis, kas
niiduk laeb, seega **kõik muu kirjutati üles kui laadimisjaamas seismine** — kaasa arvatud lõpetatud
niitmised. Kahe tunni jooksul 63% akut kulutanud niitmine ilmus kui *„Laadimisjaamas, ei lae — 99% →
36%“* ja tõmbas paigalseisu tühjenemise numbri endaga kaasa.

Niitmine, taaslaadimine ja laadimisjaamas seismine on nüüd kolm eraldi asja.

**Niitmine** — üks väljasõit laadimisjaamast, lahkumisest tagasitulekuni, kaasa arvatud kojusõit ja
iga kaugjuhtimisel sõit. See näitab, mida see väljasõit maksis: kulunud aku tunnis ja **kui palju muru
see ostis**, sinu enda ühikutes. Just seda viimast numbrit tasub jälgida läbi hooaja — protsendi aku
kohta niidetud muru vähenemine on see, kuidas nürid terad, tihe kasv või vananev aku end näitavad, enne
kui sind üllatavad.

**Taaslaadimine** — üks täitmine, protsendist, millel niiduk dokkis, kuni täis, ühel real. Dokitud
Lymow ei lae täis ja jää seisma: see triivib mõne protsendi alla, laeb end tagasi täis ja kordab seda,
tihti kümneid kordi päevas. Päris täitmine on jaotatud paljude selliste tsüklite peale, seega pannakse
need kokku — koos pausidega, sest see aeg on osa sellest, kui kaua see võttis. Väikest lisalaadimist
juba täis akule ei loeta taaslaadimiseks.

**Laadimisjaamas** — aeglane tühjenemine paigal seistes, mõõdetud ainult ajast, mis tegelikult paigal
veedeti.

Nende all hoitakse täielikku ühendamise ja lahtiühendamise ajalugu täpselt nagu varem, sest just see
teeb laadimisrikke loetavaks: iga rike, millest niiduk sel hetkel teatas, kuvatakse selle real, mis muudab
*„jälle viga 51“* selleks, et *„viga 51 pärast seda, kui see oli nelikümmend minutit laadinud“*.

See avaneb viimase päeva lihtsa kokkuvõttega, näiteks:

> Niitmine kulutas 2 väljasõidu jooksul umbes 27% akut tunnis. Taaslaadimine võttis umbes 1,2 tundi,
> et panna tagasi 63%. Laadimisjaamas paigal seistes kaotab see umbes 3% tunnis. Laadimise ajal teatati
> rikkest kaks korda: Laadimist ei tuvastatud.

**Enne versiooni v1.49** salvestatud read jäetakse nii, nagu need on, ja neid ei arvestata kummagi
numbri sisse — need ei oska öelda, kumb neist kahest need olid, ja oletamine paneks niitmise tagasi
laadimisjaama numbrisse. Lülita **Salvesta laadimine** välja ja uuesti sisse, et alustada puhast logi.

Üks rida iga laadimisoleku **muutuse** kohta, mitte kunagi üks iga lugemi kohta, nii et nädalaks paigale
jäetud niiduk ei täida faili. Salvestamine on vaikimisi sees: see loeb andmeid, mida niiduk niigi saadab,
seega ei lisa see pilvekasutust. On lüliti uute ridade peatamiseks ja 🗑 ajaloo kustutamiseks.

## Sündmuste logi 🧰

Ajatempliga ajalugu kõigest, mis oli oluline:

- Iga **turvapaus, automaatne jätkamine ja korduskatse** — koos asukoha ja seda vallandanud lugemitega.
- Iga **viga ja hoiatus, millest niiduk teatab, lihtsasse keelde tõlgituna** — „Tera ülevool“,
  „Niiduk kinni“, „Nõrk RTK signaal“ jne.
- **Ühendussündmused** — ühenduse katkemised, taasühendumised ja konto konkurents („mõni teine
  rakendus kasutab seda kontot“).

**Seda hoitakse kettal**, nii et see püsib üle taaskäivituse, uuenduse või lihtsalt brauseri sulgemise —
logi, mida hommikul loed, sisaldab endiselt eilset ööd.

Vea/hoiatuse voo saad sisse või välja lülitada; **turvatoimingud logitakse alati**. Mööduvaid koode,
mis käivitumisel vilguvad (nagu „Asukohateenuse käivituse ajalõpp“), logitakse säästlikult, et need
loendit ei uputaks.

**📋 Kopeeri** haarab kogu logi ühe puudutusega — see on ainuke kõige kasulikum asi, mille saad lisada
[vearaportile](Reporting-Bugs-and-Security-et).

## RTK logid 🧰

LoRa raadio või GPS-navigatsiooni probleemide jälitamiseks.

- Reaalajas **bitti sekundis** ja **täpsuse** näit päises.
- Valikuline **salvesti**, mis logib GPS-i ja LoRa andmeid koos, **üks rida iga südamelöögi kohta**. See
  jätkab salvestamist **ilma avatud brauserita**.
- Alates versioonist **v1.48.2** küsib Toolkit salvestamise ajal niidukilt **umbes iga 2 sekundi järel**
  tavapärase 30 asemel, kui keegi ei vaata — nii kiiresti, kui niiduk vastab. See on oluline: varem
  näitas logi, kui tihti *Toolkit* küsis, mitte kui tihti *sinu niiduk* teatas, nii et kiiresti teatav
  niiduk nägi välja täpselt nagu aeglaselt teatav. **See kasutab sisselülitatuna märgatavalt rohkem
  andmesidet — lülita see välja, kui oled salvestamise lõpetanud.**
- Sordi seda, filtreeri GPS-i või LoRa järgi, **📋 kopeeri** see või **ekspordi CSV- või TXT-vormingus** —
  allalaadimine vastab sellele, millisel vahelehel parasjagu oled.
- Iga rida algab veeruga **Mower** — milline masin selle tekitas, nii et mitme masina logid jäävad
  eristatavaks —, millele järgneb **Status**: mida see niiduk sel hetkel tegi (Niidab, Pausil, Sõidab
  laadimisjaama, Laeb, Kaugjuhtimine jne). Olek on kontekst, mida rea ülejäänud osa vajab. Nõrk
  fikseering, kui niiduk seisab räästa all laadimisjaamas, on normaalne; samad numbrid **niitmise** ajal
  on rike, mida jälitad. Mõlemad veerud on ka CSV- ja TXT-allalaadimistes, kus olek on sõnadega välja
  kirjutatud.
- Seejärel näidu aeg ja näidud: fikseeringu kvaliteet niiduki enda lipuna (**Fiks. kval.**) ja Toolkiti otsusena (**Fikseering** — lipp, mida RTK-vastuvõtja värske näit tõstab; väärtus, mida täpsusvalvur hindab) kõrvuti, täpsus, paranduste vanus, LoRa läbilaskevõime kanali kohta, tugijaama olek ja veamäär, **satelliite kokku ja arv sageduste kaupa (L1/L2/L5)**, **signaali-müra suhe sageduste kaupa**, **raadiohäired (CW)** ja **vastuvõtja võimendus (PAG)** kanali kohta ning asukoht.
- Logid, mille salvestasid **enne versiooni v1.41.1**, näitavad samuti mõlemat veergu — olekut salvestati
  alati, seda lihtsalt ei kuvatud. Midagi pole vaja uuesti salvestada.

> Pole kindel, mida mõni veerg tähendab? **📖 sõnastik** (päises versiooni kõrval) määratleb neist iga
> ühe,
> selgitab lahti iga lühendi ja seletab kõiki 113 niiduki vea- ja hoiatuskoodi.

Kui su niiduk kaotab juhuslikult RTK ühenduse ja hulgub ringi, lülita salvesti sisse ja lase sel
töötada — seejärel ekspordi intsidenti ümbritsev ajaaken. Vaata ka automaatset **katkestuste logi**
lehel **[RTK ja ühenduse soojuskaardid](RTK-and-Link-Heat-Maps-et)**, mis püüab katkestused ise kinni,
ilma et sina vaataksid.

## Telemeetria ajalugu ja väljaskannerid 🧰

Niiduki andmete jooksev ajalugu, pluss uurimistööriistad, mis skannivad reaalaja andmeid uute või
tundmatute väljade leidmiseks — nii Toolkit aina kasvab, kui niiduki püsivara muutub. **📋 Kopeeri**
haarab kogu skanni väljundi.

Need on ainult lugemiseks mõeldud vaatlustööriistad. Neid on ohutu käivitada ja need ei muuda niidukis
midagi.

## Mida vearaportiga kaasa saata

1. Sinu **versioon** (näidatud päises).
2. **Sündmuste logi** koopia, mis katab aja, mil asi valesti läks.
3. Mida ootasid vs mis juhtus, ja millal see juhtus.
4. Kui see puudutab RTK-d/ühendust: **RTK logi eksport**.

> ⚠️ **Enne kuhugi avalikku kleepimist:** need eksportfailid võivad sisaldada sinu **GPS-koordinaate**,
> mis on sinu kinnistu asukoht. Ära kleebi töötlemata kaardi- või asukohaandmeid avalikku
> vearaportisse. Vaata **[Vigadest ja turvaprobleemidest teatamine](Reporting-Bugs-and-Security-et)**.
