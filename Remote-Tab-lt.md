🌐 [🇬🇧 English](Remote-Tab) · [🇳🇱 Nederlands](Remote-Tab-nl) · [🇩🇪 Deutsch](Remote-Tab-de) · [🇫🇷 Français](Remote-Tab-fr) · [🇪🇸 Español](Remote-Tab-es) · [🇩🇰 Dansk](Remote-Tab-da) · [🇫🇮 Suomi](Remote-Tab-fi) · [🇸🇪 Svenska](Remote-Tab-sv) · [🇨🇿 Čeština](Remote-Tab-cs) · [🇸🇰 Slovenčina](Remote-Tab-sk) · [🇭🇺 Magyar](Remote-Tab-hu) · [🇪🇪 Eesti](Remote-Tab-et) · [🇱🇻 Latviešu](Remote-Tab-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Remote-Tab-it) · [🇵🇹 Português](Remote-Tab-pt)

# 📷 Nuotolinio valdymo kortelė

Stebėkite vaizdą per vejapjovės kamerą ir vairuokite ją patys.

> ⚠️ **Peiliai.** Rankinis peilių sukimas suka tikrus peilius. Laikykite žmones, gyvūnus ir rankas atokiau ir
> niekada to nedarykite, kai vejapjovė apversta arba pakelta. Žr.
> **[Sauga ir atsakomybės apribojimas](Safety-and-Disclaimer-lt)**.

## Tiesioginė kamera ir vairavimas 🧰

Stebėkite tiesioginį kameros vaizdą ir vairuokite ekrano vairalazde. **Rodyklės atsirakina tik tada, kai
kamera iš tikrųjų veikia**, todėl visada matote, kur ją siunčiate. Pasukite telefoną —
arba kompiuteryje spustelėkite mygtuką **⛶** ant vaizdo — kad matytumėte vaizdą per visą ekraną su padėties
mini žemėlapiu. Telefonuose tai yra jūsų telefono **tikrasis viso ekrano režimas** (naršyklės juostos dingsta;
iPhone gali paprašyti vieno bakstelėjimo). Jei telefonas išeina iš viso ekrano režimo — klaviatūra, pranešimas ar
atsitiktinis brūkštelėjimas — vaizdo centre esantis mygtukas **⛶** grąžins jus tiesiai atgal. Paspaudus
**✕ Išeiti**, liekama išėjus tol, kol vėl pasuksite telefoną arba patys bakstelėsite **⛶**.

**Važiavimo greitį** galima reguliuoti čia pat, Nuotolinio valdymo kortelėje.

> **Pastaba apie „judėjimo greitį“:** vejapjovės *pjovimo* greitis nustatomas pjovimo pradžioje, o ne
> gyvai. Nėra debesies komandos, kuria būtų galima keisti važiavimo greitį pjovimo metu — ta komanda
> oficialioje programėlėje veikia tik per Bluetooth — todėl Toolkit ir neapsimeta, kad ją siūlo. Nuotolinio valdymo
> kortelės važiavimo greitis valdo rankinį vairavimą, o pjovimo greitis nustatomas čia:
> **[Pjovimo nustatymai](Cutting-Settings-Explained-lt)**.

## Wi-Fi ar 4G — ir jūsų duomenų sąskaita

Kamera transliuoja vaizdą tiek tada, kai vejapjovė yra prijungta prie namų **Wi-Fi**, tiek tada, kai ji yra lauke ir naudoja **4G / mobilųjį ryšį**.

- Ji **pirmiausia naudoja Wi-Fi** (be mobiliųjų duomenų) ir pati pereina prie 4G, o vos tik vejapjovė vėl
  pasiekiama per Wi-Fi, iškart grįžta prie jo.
- Būsena **visada nurodo, kurį ryšį naudojate**, todėl žinote, kada naudojami mobilieji
  duomenys.
- **Būnant ne namuose arba kai tiesioginis ryšys neužsimezga, vaizdas ateina „per Toolkit“** (v2.1.8):
  Toolkit paima vejapjovės kameros vaizdą per jūsų namų tinklą ir perduoda jį jums savo paties prisijungusiu
  ryšiu — per išorinę nuorodą, Home Assistant ir Nabu Casa. Saugūs puslapiai jį dekoduoja programine įranga,
  iPhone telefonai groja jį kaip Apple HLS, o Windows kompiuteris paprastame `http://` puslapyje (Home Assistant
  vietiniame tinkle, `http://<address>:8787`) groja jį per WebRTC pro Toolkit kompiuterio **8788** prievadą (UDP + TCP),
  kurį atidaro Windows diegimo programa. Kai relė vaizdo parodyti negali, būsena tiksliai pasako kodėl.
- Valdiklis **Kameros ryšys** (**Auto / Wi-Fi / 4G**) leidžia jį priverstinai pasirinkti. Palikite **Auto**
  arba pasirinkite **4G**, jei jūsų vejapjovė visada veikia tik per mobilųjį ryšį. Jis yra abiejuose kameros
  rodiniuose, per visą ekraną ir prie kiekvienos tinklelio kameros — vienas nustatymas kiekvienai vejapjovei,
  išsaugotas serveryje, todėl vienodas kiekviename įrenginyje, iš kurio prisijungiate, ir visada grįžta prie
  paskutinio jūsų pasirinkimo. Niekada nenustatyta vejapjovė naudoja Auto.
- **Signalo lygiai yra jūsų** (v2.1.5). Pagal numatytuosius nustatymus vaizdas prisijungia iš naujo, kai vejapjovės WiFi rodo -70 dBm ar geriau, o Auto palieka WiFi, kai vaizdas praranda apie pusę kadrų. Jei jūsų vejapjovė dalyje kiemo dirba su silpnesniu signalu, atidarykite **Nustatymai → Kamera** ir perkelkite slankiklius: WiFi pakartotinio prisijungimo lygį (nuo -95 iki -65 dBm), pasirinktinį minimalų 4G signalą prieš kiekvieną 4G bandymą, taisyklę, pagal kurią Auto palieka WiFi (prarasti kadrai per sekundę arba WiFi signalo lygis), ir lygį, prie kurio Auto grįžta. Nustatomi kiekvienai vejapjovei ir saugomi Toolkit, tad kiekvienas įrenginys, iš kurio prisijungiate, naudoja tuos pačius lygius, o atnaujinimas juos išlaiko. Tiesioginė eilutė renkantis rodo dabartinį vejapjovės signalą.

> ### 📍 Kur įdiegsite Toolkit, svarbu — bet tik kamerai
> Visa kita veikia per debesį, todėl Toolkit gali būti bet kuriame nuolat įjungtame kompiuteryje
> su internetu. Vienintelė išimtis yra **nemokamas Wi-Fi kameros ryšys**, kuris veikia tik tada, kai
> Toolkit yra **tame pačiame tinkle kaip ir vejapjovė**. Įdiekite jį kitur ir kamera
> **visada naudos 4G — o tai mobilieji duomenys jūsų vejapjovės SIM kortelėje**. Daugumai žmonių geriausia
> jį paleisti namuose šalia vejapjovės: nemokama Wi-Fi kamera namuose, 4G tik tada, kai vejapjovė
> nuklysta už Wi-Fi ryšio ribų.

### Jei kamera nepasileidžia

- **Wi-Fi kamera visada persijungia į 4G? Pirmiausia patikrinkite maršruto parinktuvo multicast nustatymus.**
  Wi-Fi vaizdas yra tiesioginis ryšys tarp jūsų telefono / kompiuterio ir vejapjovės, o vienas kitą
  jie randa naudodami multicast. ĮJUNKITE **multicast routing** (LAN → IPTV) *ir* **IGMP Snooping**
  (Wireless → Professional). Išjungus bent vieną iš jų, Wi-Fi kamera niekada negalės prisijungti — nei
  Toolkit, nei oficialioje Lymow programėlėje — o 4G veiks toliau. Žinomai veikiantį pavyzdį rasite
  **[Trikčių šalinimo](Troubleshooting-lt)** puslapyje.
- Vejapjovė turi būti **pabudusi**. Kamera, kuri rodo „starting…“ ir taip ir neatsiranda, dažniausiai
  yra miegančioje arba prie stotelės prijungtoje vejapjovėje, kurioje kamera neįjungta — pažadinkite ją ir bandykite,
  kai vejapjovė nuimta nuo stotelės.
- 4G paleidimas stebimas: jei vaizdas neatkeliauja, jis automatiškai bando **dar kartą** ir tada
  aiškiai pasako, kad nepavyko pasileisti, užuot suksis be galo.
- Srautas, kuris nutrūksta transliacijos metu, praneša **„connection lost“**, o ne atrodo, tarsi vis dar
  būtų paleidžiamas.

Daugiau — **[Trikčių šalinimas](Troubleshooting-lt)**.

## Vis tiek matote, ką vejapjovė daro 🧰

Vejapjovė vienu metu praneša tik **vieną** būseną, todėl vos tik perimate nuotolinį valdymą, ji praneša
„Nuotolinis valdymas“ ir nieko daugiau — anksčiau tai nuslėpdavo, ar ji kraunasi, ar pjovimas
laikomas sulaikytas laukiant jūsų.

Toolkit dabar rodo **tikrąją** būseną, kol vairuojate:

- **Kraunasi** arba **Įkrauta**, kai ji stovi ant stotelės ir naudoja energiją.
- **Grįžta į stotelę**, kai ji keliauja namo pasikrauti.
- **Pjovimas sulaikytas**, kai apačioje yra nebaigtas pjovimas — su vis dar pasiekiama komanda **Tęsti**.
- **Laukia**, kai iš tikrųjų nieko kito nevyksta.

Neapdorotas būsenos kodas vis tiek rodomas apačioje, todėl nuo jūsų niekas neslepiama.

Šalia akumuliatoriaus, visur, kur jis rodomas, taip pat yra **⚡ įkrovimo žaibas**. Vejapjovė praneša apie
įkrovimą atskirai nuo savo būsenos, todėl žaibas lieka teisingas ir nuotolinio valdymo metu, ir keliaujant į
stotelę, ir pjovimo viduryje — jo negali nuslėpti joks režimas, kuriame esate.

---

## Rankinis peilių sukimas 🧰

Sukite peilius pagal poreikį pasirinktu greičiu — **Eco, Standard, Power, Turbo** — tai patogu
norint patikrinti, ar peilių variklis sveikas.

> ### 🛟 Įmontuota saugos taisyklė
> **Nuotolinio valdymo kortelėje peiliai sukasi tik tol, kol atkeliauja tiesioginis kameros vaizdas.** Jei
> vaizdas nutrūksta — nutrūkęs ryšys, uždarytas puslapis, kameros gedimas — peiliai sustoja. Tai
> užtikrina pati Toolkit, o ne naršyklė, todėl uždarius nešiojamąjį kompiuterį ar dingus Wi-Fi
> peiliai negali likti besisukantys ant mašinos, kurios niekas nestebi.
>
> Tai galioja tik **rankiniam** peilių sukimui. Įprasto savarankiško pjovimo tai neliečia.

**Peilių greitis yra lygis, o ne RPM skaičius.** Vejapjovė priima keturis lygius — Eco, Standard,
Power, Turbo — todėl Toolkit rodo pavadinimus, o ne prasimanytas RPM reikšmes. (*Išmatuotą*
RPM, kuriuo peilis iš tikrųjų sukasi, galima pamatyti
**[Išplėstinių duomenų](Advanced-Data-Tab-lt)** diagnostikoje.)

**Ką matote, tą peiliai ir daro.** Peilių greičio rodmuo rodo tikrąją vejapjovės būseną, o ne tai,
kas šiuo metu pasirinkta išskleidžiamajame sąraše — pasirinkus Turbo ir nepaspaudus Taikyti, nėra
teigiama, kad peiliai sukasi Turbo greičiu. Kai greičio tikrai negalima žinoti, kol peiliai sukasi
rankiniu būdu, Toolkit juos **sustabdo**, užuot rodžiusi nežinomą reikšmę.

### Valdikliai viso ekrano kameroje (tik Nuotolinio valdymo kortelėje)

Rankinis vairavimas nebereiškia, kad reikia palikti vaizdą. Šios kortelės viso ekrano režime turite:

- **Peilių greičio mygtukai** dešinėje, šalia vairalazdės — Eco, Std, Pwr, Turbo ir **Išjungta**.
  Jei peiliai jau sukasi, bakstelėjus greitį jis iškart pakeičiamas. Jei jie išjungti,
  bakstelėjus vieną iš jų peiliai **paleidžiami**, todėl pirmiausia paklausiama ir vis tiek reikia tiesioginės kameros.
- **Važiavimo greitis** ir **pjovimo aukštis** apačioje. Važiavimo greitis įsigalioja iškart (vejapjovei
  nieko nesiunčiama, kol iš tikrųjų nevairuojate); pjovimo aukštis siunčiamas atleidus slankiklį.
- **Užduočių mygtukai** — **Tęsti / Pristabdyti**, **Į stotelę** ir **Atšaukti užduotį** — kad galėtumėte sustabdyti vejapjovę, nusiųsti ją į stotelę arba tęsti jos darbą neišeidami iš vaizdo. Jei vejapjovė sustojo dėl gedimo, juosta praneša kodėl, o mygtukas „Į stotelę“ tampa **⚠ Pašalinti gedimą**. Tie patys mygtukai yra ir Apžvalgos puslapio iššokančioje kameroje, kuri nebėra skirta tik stebėti.

**Nuotolinis valdymas pašalina gedimą už jus.** Dėl klaidos sustojusi vejapjovė nejudės stumiant vairalazdę, kol klaida nebus pašalinta. Nuo **v1.53.0** kameros atvėrimas, kad vejapjovę vairuotumėte rankiniu būdu, automatiškai pašalina gedimą, kuris ją buvo sustabdęs, todėl ji pajuda vos tik pradedate vairuoti — gausite pranešimą, kad tai įvyko.

Nuo **v1.50.2** pjovimo aukščio slankiklis **seka vejapjovės būseną** — jis rodo pjovimo, koridoriaus ar
prie stotelės naudojamą aukštį, kurį vejapjovė iš tikrųjų naudoja, ir nustatomas vejapjovėje, kai pasileidžia nuotolinė kamera.
Pasirinktinis jungiklis **Įsiminti mano nuotolinio valdymo nustatymus** vietoj to naudoja aukštį, kurį čia paskutinį kartą pritaikėte. Dekas
niekada nejudinamas, kol aktyviai vyksta pjovimas.

**Išjungta** sustabdo peilius ir išeina iš nuotolinio valdymo — kamera toliau transliuoja, o
vairalazdė lieka aktyvi, todėl ją pajudinus iškart grįžtate atgal.

### Kaip patraukti valdiklius į šalį *(v1.49)*

Po kelių sekundžių be prisilietimo žemėlapio jungikliai ir Važiavimo / Deko juosta **išnyksta**, todėl matote
tik kamerą. **Naudojant vairalazdę jie iškart pasišalina** — būtent tada labiausiai reikia matyti, kur
važiuojate. Bakstelėjus vaizdą jie tuoj pat grįžta, o **Palikti valdiklius matomus**
(kartu su žemėlapio jungikliais) išnykimą išjungia visam laikui.

**Peilių mygtukai, Išeiti ir tiesioginės būsenos eilutė niekada neišnyksta.** Sustabdymo valdiklis ant mašinos su
besisukančiais peiliais lieka ten, kur galite jį pasiekti.

Kai vaizdas neužpildo viso ekrano, žemėlapio jungikliai atsiduria juodoje juostoje šalia jo, o ne
virš žolės, o Važiavimo / Deko juosta yra pačiame apatiniame krašte, kur vejapjovės pačios dekas
jau užstoja vaizdą.

**Didžiausias važiavimo greitis** yra kartu su kitais vejapjovės nustatymais ir tai yra greitis, kuriuo vejapjovė važiuoja,
kai stumiate vairalazdę. Tai nėra pjovimo greitis — jis nustatomas kiekvienai zonai
**[Pjovimo nustatymuose](Cutting-Settings-Explained-lt)**.

## Ryšys ✅

Taip pat yra oficialioje programėlėje, todėl tai tikri vejapjovės nustatymai:

- **4G / mobilusis atsarginis ryšys** — įjunkite arba išjunkite vejapjovės mobilųjį ryšį.
- **Šviesa** — apvalus 💡 mygtukas kameroje įjungia arba išjungia šviesas. Jis rodo tai, ką praneša
  **pati vejapjovė**: jūsų paspaudimas laikomas galiojančiu, kol vėlesnis pačios vejapjovės pranešimas jį patvirtina, o jei
  vejapjovė komandą atmeta, Toolkit siunčia ją iš naujo, iki trijų kartų, ir tik tada parodo vejapjovės
  būseną bei pažymi tai įvykių žurnale. Greiti paspaudimai baigiasi ten, kur paliko paskutinis jūsų paspaudimas, o mygtukas
  pulsuoja, kol komanda keliauja. Brūkšniuotas mygtukas reiškia, kad vejapjovė dar nepranešė savo šviesos
  būsenos ir jos to klausiama. **Kol vejapjovė kraunasi stotelėje, ji pati laiko savo šviesą išjungtą**, todėl
  paspaudimas tada atsako „Įkrovimo metu šviesos lieka išjungtos“, užuot siuntęs komandą; būsenoje „Laukia“, pjaunant
  ir nuotolinio valdymo metu šviesa veikia. Vejapjovė pati įsijungia šviesą kiekvieną kartą grįždama į
  stotelę; Toolkit niekada jos neišjungia — vejapjovei jos reikia, kad matytų stotelę. *(v2.6-beta)*

Tas pats mygtukas yra šalia vejapjovės būsenos **[Apžvalgoje](Overview-Tab-lt)**. Apie šviesas
pagal laikmatį žr. **Naktį važiuoti su šviesomis** puslapyje **[Nustatymai](Settings-Tab-lt)** — tas tvarkaraštis
saugomas pačioje vejapjovėje.
