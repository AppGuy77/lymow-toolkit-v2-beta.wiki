🌐 [🇬🇧 English](Overview-Tab) · [🇳🇱 Nederlands](Overview-Tab-nl) · [🇩🇪 Deutsch](Overview-Tab-de) · [🇫🇷 Français](Overview-Tab-fr) · [🇪🇸 Español](Overview-Tab-es) · [🇩🇰 Dansk](Overview-Tab-da) · [🇫🇮 Suomi](Overview-Tab-fi) · [🇸🇪 Svenska](Overview-Tab-sv) · [🇨🇿 Čeština](Overview-Tab-cs) · [🇸🇰 Slovenčina](Overview-Tab-sk) · [🇭🇺 Magyar](Overview-Tab-hu) · [🇪🇪 Eesti](Overview-Tab-et) · [🇱🇻 Latviešu](Overview-Tab-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Overview-Tab-it) · [🇵🇹 Português](Overview-Tab-pt)

# 📊 Apžvalgos skirtukas

Pagrindinis jūsų ekranas: tiesioginė būsena, žemėlapis ir valdikliai, kurie iš tikrųjų judina vejapjovę.

> **Du žymenys, naudojami visame šiame wiki**
> ✅ **Taip pat ir oficialioje programėlėje** — tai pakeičia tikrą vejapjovės arba jūsų paskyros nustatymą, todėl
> oficiali Lymow programėlė tai irgi mato.
> 🧰 **Tik Toolkit** — oficiali programėlė to negali. Vis dėlto tai veikia jūsų tikrą vejapjovę, tačiau
> tik kol Toolkit veikia.

## Būsenos juosta 🧰

Kompaktiška juosta ekrano viršuje, kuri taip pat matoma virš viso ekrano kameros ir žemėlapio:

- **RTK tikslumo smeigtukas** — žalias = Fiksuota (centimetrų tikslumas), oranžinis = Float (apytikslis), raudonas = nėra pozicijos — su tiesiogine reikšme, pvz., ±0,02 m. Spalva yra Toolkit sprendimas pagal du rodmenis: vejapjovės pozicionavimo žymę ir paties RTK imtuvo šviežią būseną; kai jie nesutampa, smeigtuko užuomina nurodo, kuris nusprendė.
- **Akumuliatoriaus** matuoklis ir procentai.
- **Būsenos** žodis — Pjauna, Pristabdyta, Grįžta į stotelę, Kraunasi, Klaida ir t. t.
- **Wi-Fi** ir **4G** piktogramos — kurį ryšį vejapjovė iš tikrųjų naudoja.

Būsenos kortelės po žemėlapiu rodo tuos pačius dalykus išsamiai. **Būsenos** kortelėje yra
apvalus 💡 šviesos mygtukas, tas pats kaip ir kameroje (šviečia = įjungta, tamsus = išjungta, brūkšniuotas = vejapjovė
dar nepranešė savo šviesos būsenos); palieskite jį, kad perjungtumėte šviesą, o kaip Toolkit tai patvirtina su vejapjove,
žr. **[Nuotolinio valdymo skirtuke](Remote-Tab-lt)**. **WiFi / 4G** yra viena kortelė: pirmiausia WiFi eilutė,
po ja — 4G eilutė.
- Esamo pjovimo **eiga %**.
- **📡 ryšio sparta** — tiesioginiai bitai per sekundę RTK radijo ryšyje.

Jei ryšys su Lymow debesimi nėra sklandus, antraštė tai pasako sąžiningai —
„reconnecting…“ (jungiamasi iš naujo) arba „another app is using this account“ (kita programėlė naudoja šią paskyrą), kai kas nors kita užėmė
vienintelį ryšį, kurį jūsų paskyra gali turėti (žr. **[Trikčių šalinimas](Troubleshooting-lt)**).

## Žemėlapis 🧰

Jūsų tikros RTK zonos, nupieštos ant palydovinių arba gatvių vaizdų.

- **Palydovinis** ir **Gatvių žemėlapis** perjungiami nepriklausomai. Išjunkite **abu**, kad visiškai
  paslėptumėte foną ir rodytumėte tik savo zonas — visiškai neprisijungę ir daug švariau esant lėtam
  ryšiui. Toks pat pasirinkimas taikomas ir mažam žemėlapiui kameros vaizduose.
- **🔓 Užrakinti / sulygiuoti vaizdą** — palydovinės nuotraukos paprastai pasislinkusios per metrą kitą. Atrakinkite,
  **vilkite nuotrauką**, kol ji sutaps su tikromis zonomis, tada vėl užrakinkite. **Jūsų zonos
  niekada nejuda — juda tik fono vaizdas**. Sulygiavimas yra **vienas nustatymas vienai vietai**:
  visos to kiemo vejapjovės, kiekviena naršyklė, kamerų mini žemėlapiai ir telefono nuoroda naudoja tą patį (vejapjovė,
  nepriskirta jokiai vietai, naudoja vieną bendrą sulygiavimą visai paskyrai).
- Vejapjovė, stotelė ir RTK bazė piešiamos **tikru realaus pasaulio dydžiu** (vejapjovė yra 22 colių
  pločio) ir išlieka tinkamo dydžio keičiant mastelį. Vejapjovė sklandžiai slysta tarp GPS atnaujinimų,
  o ne šokinėja.
- **📷 Kameros piktograma** (viršuje dešinėje) atveria tiesioginį vaizdą neišeinant iš žemėlapio. Kamera nebėra skirta tik stebėti: **Tęsti / Pristabdyti**, **Į stotelę** (kuris gedimo atveju tampa **⚠ Pašalinti gedimą**) ir **Atšaukti užduotį** yra tiesiai ant vaizdo, todėl galite veikti pagal tai, ką matote — pašalinti gedimą, siųsti į stotelę, atšaukti — neuždarydami kameros. Juosta praneša, jei vejapjovė sustojo dėl gedimo. Jungiklis **Palikti kamerą įjungtą** (iššokančiame lange ir jo viso ekrano režime) palaiko tiesioginį vaizdą veikiantį, kai perjungiate į kitą langą arba sumažinate, užuot sustabdžius, kad būtų taupomi duomenys — tai veikia tik šią kamerą, niekada nuotolinį valdymą, o per 4G ir toliau naudoja mobiliojo ryšio duomenis, kai langas paslėptas.
- **🎯 Centruoti ties vejapjove** (tik po kameros piktograma) perkelia žemėlapį prie vejapjovės ir priartina
  ją — kai nustūmėte vaizdą apžiūrinėdami visą sklypą arba kai priartinote zoną
  ir nerandate mašinos. Parko režime, kai viename žemėlapyje yra kelios vejapjovės, jis atveria sąrašą, kad pasirinktumėte, ties kuria vejapjove centruoti; vejapjovė, kuri dar nepranešė tiesioginės padėties, rodoma, bet pilka. Jis tik perkelia žemėlapį: vejapjovė nepaliečiama, o jūsų sluoksniai ir
  vaizdo sulygiavimas lieka tokie, kokie buvo. Jis tik **priartina**, todėl paspaudus jį, kai jau esate
  arti, tik iš naujo centruojama, neatitraukiant jūsų atgal, ir po to nesekama toliau.

### Žemėlapio sluoksniai

### Vejapjovės pasirinkiklis

Išskleidžiamasis sąrašas viršuje pasirenka, kurią vejapjovę Toolkit valdo — kiekvienas skirtukas seka paskui jį. Žodis
po pavadinimu rodo tos vejapjovės pasiekiamumą. **Nuo v1.48.2** jis iš naujo patikrinamas, kai naudojate
Toolkit, o kol esate prisijungę, jis remiasi duomenimis, tikrai atkeliaujančiais iš tos vejapjovės; anksčiau
jis buvo nuskaitomas vieną kartą paleidžiant ir daugiau niekada, todėl vejapjovė, tuo metu miegojusi, galėjo
rodyti **(offline)** tiek laiko, kiek veikė Toolkit, nors jos tiesioginiai duomenys būdavo ekrane. Jei būsenos
patvirtinti negalima, rodomas tik pavadinimas, o ne žodis, už kurio negalima atsistoti.

Perjungiklių eilutė valdo, kas piešiama ant viršaus. Kiekvienas įsimena, ar palikote jį įjungtą.

| Sluoksnis | Ką jis rodo |
|---|---|
| **Nupjauta** | Iš tikrųjų nupjautas plotas, kaip jį praneša pati vejapjovė — įskaitant praleistas vietas |
| **🛰 Tikslumo žemėlapis** | Kiek geras GPS/RTK tikslumas visame jūsų sklype |
| **📡 Ryšio žemėlapis** | Kiek sveikas RTK bazės ↔ vejapjovės radijo ryšys kiekvienoje vietoje |
| **🌱 Šviežumas** | Kiekviena zona nuspalvinta pagal tai, kiek laiko praėjo nuo paskutinio visiško nupjovimo |
| **📍 Klaidos žymėjimas** | Uždeda žymeklį ten, kur vejapjovė aptiko jūsų pasirinktą gedimo kodą — visame parke |

**Tikslumo žemėlapis** ir **Ryšio žemėlapis** turi savo puslapį:
**[RTK ir ryšio žemėlapiai](RTK-and-Link-Heat-Maps-lt)**. **Šviežumas** aprašytas
**[Kalendorius ir tvarkaraščiai](Calendar-and-Scheduling-lt)**.

### „Nupjauta“ sluoksnis išsamiai

Būtent šis parodo jums **praleistas juostas ir persidengimą**.

- Jis nudažo **žemę, kurią vejapjovė praneša nupjovusi** — ne spėjimą ir ne ploną atsitiktinių
  taškų pėdsaką. Jis remiasi pačios vejapjovės pranešimu apie nupjautą plotą, tuo pačiu, ką piešia Lymow
  programėlė, o tai apima ir **zonos viduje likusias nenupjautas vietas**, kurios prasišviečia,
  kad galėtumėte tiksliai matyti, kas buvo praleista.
- Jis **spėja neatsilikti, kol pjovimas dar vyksta**, todėl galite stebėti, kaip veja užpildoma, užuot
  laukę pjovimo pabaigos.
- Tik ten, kur vejapjovė tikrai pjauna (jūsų zonų viduje), **mėlyna** ten, kur ji važiuoja per
  koridorių, ir **niekada** draudžiamose zonose ar per atvirą žemę.
- **Dažai rodo tik tai, ką jūsų vejapjovė pranešė nupjovusi.** Iki v1.48.1 zona buvo užpildoma
  vientisai vos vejapjovei pasakius ją baigusi — o tai apimdavo žemę, kurios vejapjovė niekada nepasiekė:
  aplink kliūtis, praleistas juostas, kampus, į kuriuos negalėjo įvažiuoti. **Nuo v1.48.2** tas
  visos zonos užpildymas dingo, todėl baigta zona gali rodyti tikras spragas. Tai padaryta sąmoningai: spraga
  žemėlapyje yra spraga vejoje. Tai galioja ir paprastam, ir kryžminiam pjovimui.
- Jis rodo **esamą pjovimo seansą** ir išlieka per pristabdymus bei įkrovimus pjovimo viduryje.
- **Nuo v1.47 naujas pjovimas išvalo dažus tik toms zonoms, kurias tas pjovimas iš tikrųjų pjaus** —
  nesvarbu, ar jis prasidėjo iš Toolkit, oficialios programėlės, ar tvarkaraščio. Nupjaukite priekį, ir užpakalis
  liks lygiai toks, koks buvo. Iki v1.47 bet koks pjovimas išvalydavo visą tos vejapjovės žemėlapį.
- **Kryžminio pjovimo skersinis praėjimas nudažomas sava spalva** (numatytoji oranžinė), ant
  pirmojo praėjimo, todėl dar nepasiekta juosta vis tiek rodoma kaip nupjauta apačioje ir išsiskiria.
  Spalva ir jos permatomumas nustatomi šalia **Kryžminis pjovimas** žymimojo langelio — žr.
  [Pjovimo nustatymai](Cutting-Settings-Explained-lt). Abi spalvos lieka žemėlapyje po pjovimo,
  taip pat po atšaukimo ir grįžimo į stotelę.
- **Spalvos langelis** šalia perjungiklio yra tiesioginis kvadratas, rodantis jūsų pasirinktą dažų spalvą;
  spustelėkite jį, kad ją pakeistumėte. Jūsų pasirinkimas išsaugomas visose naršyklėse.
- **🗑️ mygtukas** ištrina dažus ranka. Šis ištrynimas yra **nuolatinis** — jis nebeatsiras
  vėliau ir išlieka po perkrovimų — kol vėl nepjausite.
- Perjungiklio **išjungimas tik paslepia** dažus. Įrašymas tęsiasi fone.
- Saugoma **kiekvienai vejapjovei** ir išlieka per vaizdo stūmimą, mastelio keitimą, ryšio atkūrimus, programos
  perkrovimus ir vejapjovių perjungimą.

**Pjovimai, pradėti iš oficialios Lymow programėlės.** Kai pjovimas pradedamas iš oficialios programėlės — arba
tvarkaraščiu, nustatytu joje — vejapjovė niekada nepasako Toolkit, kurias zonas tas pjovimas apims; ji
tik praneša zonas, kai jas baigia. Pjovimams, pradėtiems iš Toolkit, tai neturi įtakos. Praktiškai: jei
iš programėlės pradėtas pjovimas atšaukiamas pusiaukelėje, Toolkit negali pasakyti, kuriai zonai priklauso tie daliniai
dažai, todėl jie išvalomi prasidėjus kitam pjovimui, o ne paliekami. Baigtos zonos abiem atvejais
užrašomos teisingai.

### Klaidos žymėjimas išsamiai 🧰

Jungiklis **📍 Klaidos žymėjimas** uždeda spalvotą, paliečiamą **žymeklį žemėlapyje tiksliai toje vietoje, kur vejapjovė aptiko gedimą** — taip galite nueiti tiesiai į problemišką vietą savo vejoje, užuot spėlioję, kur įvyko klaida.

- Atidarykite jo **⚙️** ir pasirinkite **klaidų ar įspėjimų kodus**, kurie jums rūpi (pavyzdžiui, *E44 — Buferis užstrigo*). Sąrašas yra tas pats gedimų katalogas, kurį praneša vejapjovė, todėl jis niekada nenukrypsta. Paspauskite **＋**, kad pridėtumėte kodą, **✕**, kad pašalintumėte, tada **Išsaugoti**.
- Kodai ir žymeklio spalva yra **visuotiniai — jie taikomi kiekvienai vejapjovei**. Tai Parko režimas: kiekvienos vejapjovės gedimai rodomi **tiesiogiai** viename bendrame žemėlapyje, o kiekvienas žymeklis yra **pažymėtas vejapjove**, kuri jį sukėlė (užveskite pelės žymeklį ant žymeklio arba jį palieskite, kad pamatytumėte, kuri), todėl persidengiantys žymekliai niekada nėra dviprasmiški.
- Žymimi tik gedimai, įvykę **po to, kai įjungiate sluoksnį** — senesni gedimai atgaline data nežymimi. Jį išjungus ir vėl įjungus, skaičiavimas pradedamas iš naujo.
- Jei vejapjovė gedimo atsiradimo metu **neturi aktyvios palydovinės pozicijos** — laukia, yra doke arba kaip tik jai sustojus —, žymeklis naudoja tos vejapjovės **paskutinę žinomą padėtį** ir pažymimas kaip **apytikslis** (brūkšninis kontūras ir `~` etiketėje). Jis niekada nesugalvoja padėties.
- Kiekvienas pažymėtas gedimas taip pat įrašomas į **Įvykių žurnalą** su savo platuma ir ilguma, todėl žymekliai **grįžta po pakartotinio įkėlimo**.
- Viena **žymeklio spalva** visiems gedimams, nustatoma ⚙️ kaip ir kitos žemėlapio spalvos, ir išsaugoma įvairiose naršyklėse. Palieskite žymeklį, kad pamatytumėte vejapjovę, kodą, laiką ir tikslią padėtį.

### Žemėlapis įsimena, kur jį palikote *(v1.47)*

Jūsų vaizdo padėtis ir mastelis saugomi **kiekvienai vejapjovei**, todėl atidarę Toolkit atsiduriate ten,
kur buvote, o ne atšokate į visą kiemą. **🔄️ mygtukas**, tiesiai po viso ekrano
mygtuku, iš naujo nustato vaizdą į visą kiemą.

### Pjovimo kampo peržiūra ✔️

Kai vienu metu pasirenkate kelias zonas, pjovimo kampo ir kryžminio pjovimo peržiūra piešia **kiekvienos
zonos savą kampą**, o ne primeta vieną bendrą kampą visoms — todėl kelių zonų
šachmatų peržiūra iš tikrųjų yra tiksli.

### Zonų pasirinkimas pjovimui ✅

Bakstelėkite zonas žemėlapyje, kad jas pasirinktumėte.

- **Jokių dirbtinių ribojimų.** Toolkit leidžia pasirinkti ir pjauti **bet kurią** zoną — įskaitant zonas
  keliuose žemėlapiuose ir zonas, ką tik sujungtas oficialioje programėlėje, kurios dar neturi
  pavadinimo. Jis nepilkina ir neužblokuoja zonų kaip „nepasiekiamų“. Zoną galima pjauti visada, kai
  **vejapjovė** ją turi įjungtą, o tai ta pati taisyklė, kurią naudoja oficiali programėlė. Jei vejapjovė
  tikrai negali kur nors nuvažiuoti, *ji* praneša „Zone not reachable“ (zona nepasiekiama) — tas sprendimas priklauso
  Lymow programinei aparatinei įrangai, o ne Toolkit.
- **Pervadinkite zoną — Bluetooth nereikia.** Pasirinkite vieną zoną ir paspauskite **Pervadinti…**. Naujas pavadinimas
  keliauja į vejapjovę per debesį (tuo pačiu kanalu, kurį naudoja oficiali programėlė), o Toolkit
  **nuskaito žemėlapį atgal**, kad patvirtintų, jog jis pritaikytas, prieš pasakydamas „atlikta“. Patogu pavadinti ką tik
  sujungtą zoną. Pervadinimas matomas ir oficialioje programėlėje.

Daugiau: **[Žemėlapiai, zonos ir atsarginės kopijos](Maps-Zones-and-Backups-lt)**.

## Slankioji valdymo juosta 🧰 — ji judina tikrą vejapjovę

Trys dideli mygtukai, pritvirtinti ekrano apačioje, todėl jie lieka vietoje, kai slenkate:

- **Pjauti / Pristabdyti / Tęsti** — vienas mygtukas, sekantis vejapjovės būseną. Jei pjovimas
  **nutrūko pusiaukelėje** — grįžo įsikrauti arba jos pačios grįžimas dėl klaidos parvežė ją namo — čia rodoma
  **Tęsti**, o ne „Pradėti pjovimą“, nes užduotis nebaigta. („Pradėti pjovimą“ ten pradėtų
  visiškai naują pjovimą ir išmestų likusią pjovimo dalį.) Kol vejapjovė **važiuoja į stotelę**,
  vienintelis pasirinkimas yra **Pristabdyti**.
- **🏠 Grįžti į stotelę** — siunčia ją namo, siūlant *įsikrauti ir tęsti* arba *grįžti į stotelę ir atšaukti*. Jis
  automatiškai virsta **⚠ Pašalinti gedimą**, kai vejapjovė turi klaidą, kad galėtumėte ją pašalinti
  iš tos pačios vietos.
- **Atšaukti užduotį** — sustabdo pjovimą ten, kur jis yra, negrįžtant į stotelę. Jis lieka pasiekiamas
  nebaigtam pjovimui, stovinčiam ant stotelės, kad galėtumėte jį išmesti, o ne tęsti.

Nebaigtas pjovimas taip pat rodomas kaip **Pjovimas sulaikytas** su tuo, kiek toli jis nuėjo, o ne kaip ankstesnio pjovimo
rezultatas.

**Įspėjimai šiame puslapyje skirti tik klaidoms** — klaidoms ir įspėjimams iš vejapjovės bei Toolkit
bandymams jas pašalinti ir po jų tęsti. Įprasti įvykiai (pjovimas prasidėjo, grįžo į stotelę, įrašyti nustatymai) keliauja
į **[Įvykių žurnalą](Advanced-Data-Tab-lt)** jūsų netrukdydami.

Kiekvienas svarbus veiksmas (Pradėti, Atšaukti, Grįžti į stotelę) pirmiausia prašo greito patvirtinimo, o
patvirtinimai rodomi **ekrano centre**, kad negalėtų pasislėpti už nieko.

## Pjovimo nustatymai ✂️

**Pjovimo nustatymai** mygtukas žemėlapyje atidaro viską apie tai, *kaip* pjaunama — aukštį,
greitį, tarpus, peilių greitį, raštą, kampą, pjovimo tvarką, perimetro ratus, elgesį su kliūtimis —
su tiesiogine pjovimo juostų peržiūra, kai tempiate slankiklius. Vienas **Išsaugoti visus nustatymus**
mygtukas išsaugo viską, ir vejapjovė juos naudoja nuo kito jūsų pjovimo.

Yra viena taisyklė, kuri nulemia, ar nustatymas išsaugomas konkrečioms zonoms, ar viskam, ir
ją verta suprasti prieš ką nors keičiant:

👉 **[Pjovimo nustatymai paaiškinti](Cutting-Settings-Explained-lt)**

## Kelių praėjimų pjovimas (peraugusiai vejai) ⧉ 🧰

Aukštai ar peraugusiai žolei: nupjaukite pasirinktas zonas **kelis kartus per vieną paleidimą**, kiekvieną praėjimą
savo **pjovimo aukščiu**, kad žolę nuleistumėte palaipsniui, o ne nuskustumėte.

- Įjunkite **⧉ Kelių praėjimų pjovimas (peraugusiai vejai)** po žemėlapio valdikliais.
- Tempkite **Praėjimų skaičius** (1–9) — atsiras tiek pjovimo aukščio juostų, po vieną kiekvienam praėjimui.
- Papildomai pažymėkite **Kiekvieną praėjimą pjauti kitu kampu**, kad gautumėte švaresnę kryžminę apdailą.
- **Perimetras (kraštas)** valdo, kada pjaunamas kraštas: **Kiekvienas praėjimas** (numatyta),
  **Tik pirmas praėjimas** arba **Tik paskutinis praėjimas**.
- Kiekvienas praėjimas taip pat gali turėti savo **juostų tarpą**, **pjovimo greitį**, **peilių greitį** ir
  **raštą** — ne vien aukštį. Kiekvienas praėjimas nustatomas vejapjovėje ir patvirtinamas prieš jam pradedant
  pjauti, o jei praėjimo nustatyti nepavyksta, paleidimas **sustoja ir pasako, kuris nustatymas nepavyko**,
  o ne pjauna jį ankstesnio praėjimo nustatymais.
- Paspauskite **Pradėti pjovimą**. Jis vyksta **jūsų kompiuteryje** — puslapį galite užverti. Eigos
  kortelė rodo **Praėjimas X/N** ir bendrą procentą.
- **Tarp praėjimų jis nevažiuoja namo.** Vejapjovė paprastai grįžta į stotelę vos pjovimui
  pasibaigus; tarp praėjimų ta kelionė nieko nenupjautų, todėl Toolkit pradeda kitą praėjimą nuo ten, kur
  vejapjovė stovi. Jei akumuliatorius tikrai išsikrovęs, jai leidžiama nuvažiuoti įsikrauti kaip įprasta.
- Jūsų išsaugotas pjovimo aukštis ir kampas **automatiškai grąžinami**, kai paleidimas baigiasi arba
  atšaukiamas.

## Kelių žemėlapių naudojimas 🧩 🧰

Uždėkite kito išsaugoto žemėlapio zonas ant esamo, bakstelėkite zonas **abiejuose** žemėlapiuose
norima tvarka ir nupjaukite jas visas per vieną paleidimą. Abu žemėlapiai turi naudoti tą pačią stotelę ir RTK bazę, kad
jie sutaptų. Oficiali programėlė iš viso negali pjauti per kelis žemėlapius.
Žr. **[Žemėlapiai, zonos ir atsarginės kopijos](Maps-Zones-and-Backups-lt)**.

## Kelių vejapjovių sauga 🔒 🧰

Jei turite daugiau nei vieną vejapjovę, kiekvienos vejapjovės žemėlapis laikomas atskirai. Perjungus vejapjoves rodoma
**„Loading this mower's current map…“** (įkeliamas šios vejapjovės esamas žemėlapis), kol atkeliauja tos vejapjovės tiesioginis žemėlapis, todėl
komanda niekada negali būti nusiųsta kitos vejapjovės žemėlapiui — dėl ko robotas galėtų prarasti
savo poziciją.

## Užbaigimas, istorija ir pranešimai 🧰

- **Tikslus užbaigimas.** Kai pjovimas baigiasi, Toolkit nuskaito pačios vejapjovės **užduoties pabaigos
  ataskaitą** — todėl gaunate tikslų užbaigimo procentą ir tai, ar ji **Baigta**, ar buvo
  **Atšaukta**, o ne įvertinimą. Kiekvienas baigtas pjovimas (procentas, plotas, veikimo laikas) išsaugomas jūsų
  istorijoje.
- **Pranešimai** vos vejapjovei pradėjus pjauti, pristabdžius, tęsiant, patraukus atgal į
  stotelę ar pradėjus krautis — plius pačios vejapjovės įspėjimai, tokie kaip aptiktas lietus → grįžtama į
  stotelę, įkrovimo bėdos ir prieinamas naujas programinės aparatinės įrangos atnaujinimas.

## Tiesioginė diagnostika 🧰

Po žemėlapiu: **variklio ir peilių būsena** (perkaitimas, užsikirtimas/pasipriešinimas, viršsrovė, įstrigimas,
pakėlimas/pasvirimas) paprasta kalba, plius **RTK/GPS** ir **tinklo/mobiliojo ryšio** rodmenys. Visą rinkinį
rasite **[Išplėstiniuose duomenyse](Advanced-Data-Tab-lt)**.
