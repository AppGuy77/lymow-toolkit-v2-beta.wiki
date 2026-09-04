🌐 [🇬🇧 English](RTK-and-Link-Heat-Maps) · [🇳🇱 Nederlands](RTK-and-Link-Heat-Maps-nl) · [🇩🇪 Deutsch](RTK-and-Link-Heat-Maps-de) · [🇫🇷 Français](RTK-and-Link-Heat-Maps-fr) · [🇪🇸 Español](RTK-and-Link-Heat-Maps-es) · [🇩🇰 Dansk](RTK-and-Link-Heat-Maps-da) · [🇫🇮 Suomi](RTK-and-Link-Heat-Maps-fi) · [🇸🇪 Svenska](RTK-and-Link-Heat-Maps-sv) · [🇨🇿 Čeština](RTK-and-Link-Heat-Maps-cs) · [🇸🇰 Slovenčina](RTK-and-Link-Heat-Maps-sk) · [🇭🇺 Magyar](RTK-and-Link-Heat-Maps-hu) · [🇪🇪 Eesti](RTK-and-Link-Heat-Maps-et) · [🇱🇻 Latviešu](RTK-and-Link-Heat-Maps-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](RTK-and-Link-Heat-Maps-it) · [🇵🇹 Português](RTK-and-Link-Heat-Maps-pt)

# RTK ir ryšio žemėlapiai

Du nepriklausomi šilumos sluoksniai žemėlapyje, kiekvienas su savo ⚙️ nustatymais. Rodykite bet kurį,
abu arba nė vieno. Jie yra 🧰 tik Toolkit funkcija, sudaromi iš **kiekvieno jūsų pjovimo** ir **nesukelia
jokio papildomo** debesies naudojimo — duomenys jau ir taip teka.

Jie atsako į du skirtingus klausimus, ir žinoti, kuris yra kuris, sutaupo daug spėliojimų.

## Pirmiausia — du dalykai, kurie gali sugesti

Jūsų vejapjovė nustato savo padėtį naudodama **RTK GPS**: ji gauna palydovų signalus *ir* pataisų
srautą iš jūsų **RTK bazinės stoties**, siunčiamą per **LoRa radijo ryšį**. Abu turi veikti.

| Sluoksnis | Į kokį klausimą atsako | Būdinga blogos vietos priežastis |
|---|---|---|
| 🛰 **Tikslumo žemėlapis** | *Ar vejapjovė čia pakankamai gerai mato dangų?* | Medžiai, pastatai, tvoros, nuo sienų atsispindintis signalas |
| 📡 **Ryšio žemėlapis** | *Ar vejapjovė čia dar girdi bazinę stotį?* | Atstumas, reljefas, siena ar šlaitas tarp bazės ir vejapjovės |

**Vejapjovė, nuklystanti už ribų, dažniausiai turi ryšio, o ne tikslumo problemą.** Kai
radijo ryšys nutrūksta, pataisos nebeateina ir padėtis nuklysta.

## 🛰 Tikslumo žemėlapis

Spalvotas tinklelis, rodantis, kokia gera yra **palydovinė (RTK) pozicija** visame jūsų sklype —
aiški / prastesnė / prasta.

Naudokite jį, kad:

- **Parinktumėte vietą RTK bazei.** Perkelkite ją, nupjaukite, palyginkite. Tai greičiausias būdas rasti
  tikrai geresnę vietą, o ne spėlioti.
- **Rastumėte probleminius kampus** — tą vieną lysvę po medžiais, kur ji visada ima trūkčioti.
- **Nuspręstumėte, kur atlaisvinti ar sugriežtinti ribas** (žemiau).

## 📡 Ryšio žemėlapis

Kaip sveikas yra **bazės ↔ vejapjovės radijo ryšys** kiekvienoje vietoje. Būtent šis suranda
**ryšio negyvąsias zonas** ir tikrąsias jūsų sistemos **veikimo nuotolio bei reljefo ribas**.

Jei tolimas kampas čia nuolat raudonas, joks GPS derinimas nepadės — vejapjovė ten negirdi
savo bazės. Pakelkite bazę aukščiau ar pastatykite ją centriškiau arba susitaikykite, kad tam kampui
reikia kitokio sprendimo.

## Kaip juos skaityti

- Abu **labiau sveria naujausius praėjimus**, todėl **nuolatinė** negyvoji zona aiškiai išsiskiria,
  o vienkartinis nesklandumas išnyksta. Taip padaryta specialiai — kad viena bloga popietė
  visam laikui neišteptų žemėlapio.
- **Užveskite pelę bet kur**, kad pamatytumėte tikslius tos vietos skaičius.
- **Pasirinkite savo spalvas** kiekvienai juostai iš paletės — jokių šešioliktainių kodų rankinio vedimo.
- Jie piešia tik ten, **kur vejapjovė iš tikrųjų važiavo**. Tušti plotai reiškia, kad dar nėra duomenų,
  o ne gerus duomenis.

## 📡 Automatinis nutrūkimų žurnalas 🧰

Jei jūsų vejapjovė **atsitiktinai praranda RTK ryšį ir dingsta iš tinklo** — o po kelių minučių grįžta,
kartais spėjusi nuklysti už ribų — tai jums tai užfiksuos.

Toolkit **pats įrašo kiekvieną nutrūkimą ir atsistatymą** su:

- **laiko žyma**
- **vieta**, kurioje tai įvyko
- **ryšio reikšmėmis** tuo metu

Taigi retas, atsitiktinis nutrūkimas užfiksuojamas **nesėdint ir nestebint diagnostikos ekrano
laukiant, kada tai įvyks**. Skaitykite jį per **Ryšio žemėlapio ⚙️**.

Tai naudingiausias dalykas, kurį galima pridėti pranešant apie „mano vejapjovė vis dingsta iš tinklo“
problemą.

## 🛰 RTK tikslumo limitai pagal zonas 🧰

Galite nustatyti, **koks tikslus turi būti GPS pozicija, kol Toolkit dar nepristabdo vejapjovės** — ir
nustatyti tai **atskirai kiekvienai zonai ar koridoriui**.

Kodėl tai svarbu: vienas bendras slenkstis verčia rinktis neįmanomą pasirinkimą, jei jūsų sklypas
mišrus. Pakankamai griežtas juostai prie kelio reiškia, kad atviroje pievoje vejapjovė nuolat sustoja;
pakankamai laisvas pievai reiškia jokios realios apsaugos ten, kur ji svarbi.

Taigi:

- **Laisviau** plačiose atvirose vietose, kur trumpas nuklydimas nekenkia.
- **Griežčiau** prie kelio, nuolydžio, tvenkinio ar gėlyno.
- Ten, kur zonos **persidengia**, galioja **griežčiausias** limitas.
- Aplink stotelę yra **spindulys, kuriame patikra praleidžiama**, nes prie pačios stotelės pozicija
  paprastai būna prasta — be šios lengvatinės zonos apsauga neleistų vejapjovei net išvažiuoti.

**Kaip nustatyti:** **pirmiausia** pasirinkite zonas ar koridorius žemėlapyje, tada atidarykite ⚙️, nustatykite
reikšmę ir spauskite **Išsaugoti limitą pasirinktoms**. Išsaugoti įrašai, užvedus ant jų žemėlapyje, rodo
📍 ženkliuką. **Pašalinti pasirinktų perrašymą** grąžina juos prie bendro limito. Kai nieko nepasirinkta,
nustatyta reikšmė *ir yra* bendras limitas.

### Skaičių nustatymas

Limitas ir stotelės spindulys naudoja **▼ ▲ mygtukus su langeliu, į kurį galima įvesti**, o ne slankiklį. Laikykite
mygtuką, kad judėtumėte greitai; žingsnis darosi smulkesnis, kuo skaičius mažesnis, todėl į 0,05 m pataikyti
taip pat lengva kaip į 87 m — o slankiklis, apimantis visą intervalą, to niekada negalėtų, ypač pirštu.

**Abu siekia iki 100 m.** Vejai tai skamba absurdiškai, ir vejai tai tikrai absurdiška. Tai skirta stotelėms
garaže, klojime ar už namo pasislėpusioms, kur vejapjovė gali rodyti *dešimtis metrų* neapibrėžtumo, kol
išvažiuoja į atvirą vietą. Nustatyti tokį aukštą limitą iš esmės reiškia sakyti „čia nesaugoti“ — o tai
tiksliai teisinga vietoje, kurioje vejapjovė ir taip orientuojasi pagal savo kamerą.

> **Jei kažkur nustatėte laisvą limitą, o ji vis tiek pristabdo**, įsitikinkite, kad naudojate v1.39 ar
> naujesnę versiją. Anksčiau labai prastas rodmuo priversdavo Toolkit iš karto įvertinti didžiąją sklypo dalį
> ir pritaikyti griežčiausią bet kur rastą limitą — todėl laisvas limitas, kurį nustatėte būtent tai
> vietai, niekada negalėdavo įsigalioti. Laimi limitas tai vietai, kurioje vejapjovė iš tikrųjų yra dabar.

## 📡 Pristabdymas pagal zonas dėl ryšio (LoRa) 🧰

Ta pati idėja, pritaikyta **radijo ryšiui** — ir daugumai žmonių šis yra naudingesnis.

LoRa negyvosios vietos priklauso nuo **reljefo**, o ne nuo jūsų vejos. Už pašiūrės, nuo šlaito, už akmeninės
sienos: ryšys ten nutrūksta kaskart, o daugelyje tų vietų vejapjovė puikiai toliau orientuojasi pagal kamerą.
Pjovimo sustabdymas ten nėra sauga, tai tiesiog pertraukimas. Bet už dviejų zonų, prie kelio, nutrūkęs ryšys
iš tikrųjų yra priežastis sustoti.

Todėl kiekvienai zonai ir koridoriui galima nustatyti vieną iš trijų elgsenų:

| Elgsena | Kas ten įvyksta |
|---|---|
| **Pristabdyti kaip įprasta** (numatytoji) | Naudoja jūsų bendrą ryšio apsaugos nustatymą |
| **Tik visiškai nutrūkus** | Tikras nutrūkimas vis tiek pristabdo; vien *silpnas* ryšys **čia** ignoruojamas |
| **Čia niekada nepristabdyti** | Ryšio apsauga toje vietoje visiškai išjungta |

- Pasirinkite zonas / koridorius žemėlapyje, atidarykite 📡 **Ryšio žemėlapio ⚙️**, pasirinkite elgseną, spauskite
  **Išsaugoti elgseną pasirinktoms**. Išsaugotos vietos, užvedus pelę, rodo 📡 ženkliuką.
- Ten, kur vejapjovė gali būti keliose iš karto, galioja **griežčiausias** pasirinkimas — išimtis niekada
  nenusveria griežtesnio kaimyno.
- Nustatymas pagal zoną visada gali būti tik *laisvesnis* už jūsų bendrą, niekada griežtesnis.
- **Praleisti prie stotelės** veikia ir čia dėl tos pačios priežasties kaip ir tikslumo apsauga: stotelė
  pastate yra nuolatinė negyvoji vieta, ir pristabdymas ten palieka vejapjovę įstrigusią toje vienintelėje
  vietoje, iš kurios ji privalo sugebėti išvažiuoti.

> **Pradėkite siaurai.** Padarykite išimtį tai konkrečiai negyvajai vietai, kurią patvirtinote Ryšio žemėlapyje — o ne
> visai sklypo pusei. Apsauga egzistuoja todėl, kad vejapjovė, praradusi pataisas, gali nuklysti už
> ribų, ir kiekviena išimtis yra vieta, kur to negalima išvengti.

Apsaugos, kurios veikia pagal visa tai — pristabdo ir tęsia pjovimą — yra
**[Saugos apsaugos ir automatinis atkūrimas](Safety-Guards-and-Auto-Recovery-lt)** puslapyje.

## Praktinė darbo eiga

1. **Pjaukite įprastai savaitę ar dvi.** Leiskite abiem šilumos žemėlapiams užsipildyti.
2. **Pirmiausia pažiūrėkite Ryšio žemėlapį.** Bet kokia nuolat bloga vieta yra bazės vietos ar
   reljefo problema — sutvarkykite tai prieš derindami ką nors kita.
3. **Tada pažiūrėkite Tikslumo žemėlapį.** Nuolatinės prastos vietos po medžiais ar prie namo yra
   fizika; planuokite jas apeidami.
4. **Nustatykite tikslumo limitus pagal zonas** — griežtai, kur klaida brangi, laisvai, kur ne.
5. **Padarykite išimtis patvirtintoms LoRa negyvosioms vietoms** — toms, kurias Ryšio žemėlapis kaskart rodo
   raudonai ir kur žinote, kad vejapjovė toliau puikiai važiuoja. Pirmiausia naudokite *Tik visiškai nutrūkus*;
   *Čia niekada nepristabdyti* imkitės tik ten, kur net visiškas nutrūkimas nesukelia bėdų.
6. **Įjunkite apsaugas** kiekvieno šilumos žemėlapio ⚙️ lange, kad vejapjovė tikrai pristabdytų, o ne pjautų aklai.
   Kiekviena apsauga veikia savarankiškai — Nustatymuose niekas neturi būti įjungta, o langas gyvai rodo, ką apsauga
   mato ir ką darytų.
7. **Patikrinkite nutrūkimų žurnalą** po kiekvieno „vėl dingo iš tinklo“ atvejo.

## Susiję

- Tiesioginiai skaičiai ir RTK įrašymo funkcija: **[Išplėstiniai duomenys](Advanced-Data-Tab-lt)**
- Kas pristabdo ir tęsia pjovimą: **[Saugos apsaugos](Safety-Guards-and-Auto-Recovery-lt)**


## 🛰 Float ir be pozicijos plotai *(v1.46)*

Dvi papildomos spalvos šalia trijų tikslumo spalvų, įjungiamos kartu su **Rodyti Float / be pozicijos
plotus**. Jos atsako į kitokį klausimą nei tikslumo spalvos: ne *kiek tiksli buvo pozicija*, o
*ar apskritai buvo tinkama pozicija*.

- **Float pozicija** — vejapjovė ten pasiekė tik dalinę poziciją, maždaug 40 cm vietoj centimetrų.
  Paprastai medžiai, siena ar stogas, ribojantys jos dangaus matomumą.
- **Nėra fiksacijos** — nėra RTK sprendimo: arba iš palydovų visai nieko, arba tik įprastas GPS,
  metrų tikslumu — pjauti iki ribos toks pat nenaudingas.

**Be pozicijos vietos iki v1.46 niekada nebuvo įrašomos.** Jos neturi tikslumo rodmens, kurį būtų galima
išsaugoti, todėl žemėlapis jas tiesiog atmesdavo — o tai reiškė, kad vienintelis labiausiai vertas dėmesio
dalykas buvo tas, kurio trūko. Dabar jos įrašomos ir **nedaro** įtakos vidutinio bei blogiausio atvejo
tikslumo skaičiams, rodomiems šilumos žemėlapio nustatymuose, nes tikslumo jos niekada nematavo.

Šios dvi spalvos piešiamos **ant** tikslumo spalvų, todėl be pozicijos vieta niekada nepasislepia po jomis.
Jos taip pat veikia savarankiškai: išjunkite tikslumo žemėlapį, palikite šias įjungtas, ir bus rodomi tik Float
bei be pozicijos plotai.
