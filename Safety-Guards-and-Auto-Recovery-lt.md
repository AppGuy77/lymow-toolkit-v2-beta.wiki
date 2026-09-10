🌐 [🇬🇧 English](Safety-Guards-and-Auto-Recovery) · [🇳🇱 Nederlands](Safety-Guards-and-Auto-Recovery-nl) · [🇩🇪 Deutsch](Safety-Guards-and-Auto-Recovery-de) · [🇫🇷 Français](Safety-Guards-and-Auto-Recovery-fr) · [🇪🇸 Español](Safety-Guards-and-Auto-Recovery-es) · [🇩🇰 Dansk](Safety-Guards-and-Auto-Recovery-da) · [🇫🇮 Suomi](Safety-Guards-and-Auto-Recovery-fi) · [🇸🇪 Svenska](Safety-Guards-and-Auto-Recovery-sv) · [🇨🇿 Čeština](Safety-Guards-and-Auto-Recovery-cs) · [🇸🇰 Slovenčina](Safety-Guards-and-Auto-Recovery-sk) · [🇭🇺 Magyar](Safety-Guards-and-Auto-Recovery-hu) · [🇪🇪 Eesti](Safety-Guards-and-Auto-Recovery-et) · [🇱🇻 Latviešu](Safety-Guards-and-Auto-Recovery-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Safety-Guards-and-Auto-Recovery-it) · [🇵🇹 Português](Safety-Guards-and-Auto-Recovery-pt)

# Saugos apsaugos ir automatinis atkūrimas

🧰 **Tik Toolkit.** Tai veikia fone, stebi ir vejapjovės **būseną**, ir jos
**klaidų bei įspėjimų kodus**, ir įsikiša automatiškai — pristabdo pjovimą, kai sąlygos pablogėja,
o pašalina gedimus ir tęsia, kai tai kasdieniai klaidingi pavojaus signalai.

Viską nustatykite **[Nustatymuose](Settings-Tab-lt)**. Kiekviena parinktis turi **?** užvedimo paaiškinimą
paprasta kalba, o kiekvieną dalį galima įjungti ar išjungti atskirai.

> ### ⚠️ Perskaitykite tai, prieš pasikliaudami bet kuo iš to
> - **Tai veikia tik tol, kol Toolkit veikia.** Būtent todėl svarbi visada įjungta foninė
>   paslauga. Toolkit išjungtas = jokių apsaugų.
> - **Tai nepakeičia priežiūros.** Niekas čia nepadaro vejapjovės saugios paliekamos
>   šalia žmonių, gyvūnų ar rankų. Žr. **[Sauga ir atsakomybės apribojimas](Safety-and-Disclaimer-lt)**.
> - **Galutinį sprendimą vis tiek priima pačios vejapjovės programinė aparatinė įranga.** Ji atsisakys judėti, kol tęsiasi tikras
>   pavojus — pavyzdžiui, kai ji pakelta ar pasvirusi — nesvarbu, ko prašo Toolkit. Taip
>   ir turi būti.

---

## Kiekvienas gedimas turi savą paleidimo iš naujo nustatymą

*(v1.46)* Skiltyje **Nustatymai → Įspėjimai ir klaidos** vejapjovės pranešamos klaidos ir įspėjimai
sugrupuoti pagal mašinos dalį, iš kurios jie kyla — **Peiliai ir pjovimas, Pavara ir ratai, Įstrigimas /
praslydimas / kliūtys, Grįžimas į stotelę / įkrovimas / akumuliatorius, Navigacija ir kelias, Jutikliai ir kamera, Vidiniai**.
Atverkite kategoriją, kad pamatytumėte, ką reiškia kiekvienas gedimas, ir pasirinkite du dalykus: ar Toolkit paleidžia pjovimą iš naujo
dėl jo, ir **kiek kartų**.

Tai reiškia, kad buferio smūgis gali būti bandomas iš naujo tuziną kartų, o dėl mirusios kameros nebandoma iš naujo visai. Iki
v1.46 vienas jungiklis ir vienas „maks. paleidimų iš naujo bandymų“ laukas apėmė visus gedimus iškart.

**Išjungtas gedimas nėra ignoruojamas.** Vejapjovė vis tiek sustoja, jūs vis tiek esate įspėjami, ir jis
vis tiek patenka į Įvykių žurnalą. Toolkit tiesiog nepaleidžia jo iš naujo už jus — būtent taip
vejapjovė elgiasi be įdiegto Toolkit.

### Numatytai įjungta

Užstrigimai ir kliūtys, kur paleidimas iš naujo vietoje iš tikrųjų padeda: **Vejapjovė įstrigo (#21, #66), Peilis
užstrigo (#45), Buferis užstrigo (#44), Praslysta (#19, #84), Praslysta koridoriuje (#83), Koridoriaus
kliūtis (#74, #75), Perimetro kliūtis (#76, #77), Robotas bando išsilaisvinti (W#24), Ratų praslydimas (W#30), Peilis
įstrigo (W#32), Peilio viršsrovis (W#12)** ir pačios vejapjovės būsena „įstrigo — laisvinasi“.

Visa kita yra **išjungta**, kol to neįjungiate.

### Gedimai, kuriems visada reikia jūsų

**Pakelta, pakėlimas blokuojamas, nesaugus kritimas, per didelis pasvirimas ir už ribų.** Kol vienas iš šių aktyvus,
Toolkit vejapjovei nesiunčia **visiškai nieko** — ji nepašalins klaidos ir nepaleis iš naujo.
Programinė aparatinė įranga sustojo ne šiaip sau, o pakelta vejapjovė, paleista iš naujo, reiškia besisukančius peilius ten, kur yra rankos.
Jie nepateikti kategorijose, nes nėra ko konfigūruoti.

### Kaip veikia paleidimas iš naujo

Toolkit **pašalina klaidą**, palaukia jūsų **Laukti prieš paleidžiant iš naujo** atgalinį skaičiavimą, siunčia **Tęsti** ir
kartoja iki to gedimo savo skaičiaus, tada pasiduoda ir jus įspėja. Įspėjimai įvardija tikrą gedimą —
pvz. *„Camera signal lost (#32)“*.

Paleidimas iš naujo negali priversti tikro gedimo dingti. Jei priežastis vis dar yra, vejapjovė tiesiog vėl sustoja —
būtent tam skirtas bandymų skaičius.

**Tęsimas yra patvirtinamas, o ne laikomas savaime suprantamu** (v1.45.0). Komandos išsiuntimas ir pranešimas apie sėkmę nėra
tas pats, kas vejapjovės judėjimas — iki v1.45.0 Toolkit darė pirmąjį, ir po pakelto
pjovimo deko iš tikrųjų vėl pajudėdavo tik maždaug viena vejapjovė iš keturių. Dabar jis stebi
pačios vejapjovės būseną ir **siunčia iš naujo, kol vejapjovė iš tikrųjų dirba**, tada įrašo
rezultatą į įvykių žurnalą: **`resume_confirmed`** su prireikusių bandymų skaičiumi arba
**`resume_not_confirmed`** su būsena, kurioje vejapjovė įstrigusi. Jei jūsų vejapjovė nepaleidžia iš naujo,
būtent to antrojo įrašo ieškokite — ir verta jį pridėti, jei apie tai pranešate.

### Kas pasikeitė v1.46

Šie turėjo savus laukelius, o dabar tai nustatymas savo gedimo eilutėje. Jūsų esami pasirinkimai
perkelti.

| Buvo | Dabar |
|---|---|
| Įtraukti peilių įspėjimus į stebėjimą | W#11 / W#12 / W#13 / W#32 eilutės skiltyje **Peiliai ir pjovimas** |
| Automatiškai šalinti buferio užstrigimą (E44) + Maks. E44 šalinimo bandymai | Eilutė **Buferis užstrigo (#44)** skiltyje Kliūtys ir buferis |
| Maks. paleidimų iš naujo bandymai (viena riba viskam) | Kiekvieno gedimo savas skaičius |
| Išsikrovus akumuliatoriui (#31) grįžti į stotelę | Eilutė **Akumuliatorius senka (#31)** — ji grįžta krautis, todėl neturi bandymų skaičiaus |

**Variklio perkaitimas (#2)** ir **Peilio per aukšta temperatūra (W#11)** iki v1.46 buvo bandomi iš naujo kaip ir bet kas
kita, o dabar laukia jūsų, nebent juos įjungtumėte.

### RTK gedimų atkūrimas

Programinės aparatinės įrangos pačios RTK ir pozicionavimo **klaidos** dabar yra įprastos eilutės klaidų sąraše skiltyje **RTK ir pozicionavimas**, paleidžiamos iš naujo, nebent jas atmesite — Žemėlapio kortelėje nebėra atskiro jungiklio. Kas jose ypatinga, nesikeičia: blogas fix yra **būsena, o ne įvykis**, todėl jo išvalymas, kol fix vis dar blogas, tik jį vėl sukelia. Todėl Toolkit prieš kiekvieną bandymą laukia, kol fix grįš ir **išliks**, o sulaikytas bandymas nieko nekainuoja. Tai kitkas nei tikslumo ir ryšio sargai žemiau — jie stebi išmatuotą kokybę ir laukia, kol ji **atsigaus**, neskaičiuodami.

## 🛟 Pakelti deką, kad išsilaisvintų

Sunkioje žolėje įklimpusi vejapjovė paprastai praneša **peilio užstrigimą**; užvažiavusi ant reljefo
praneša **įstrigimą** arba **ratų praslydimą**. Abiem atvejais pjovimo deko pakėlimo paprastai užtenka,
kad ji išvažiuotų.

Kai tai įjungta, atkūrimas tampa toks: **pašalinti klaidą → pakelti deką iki aukščiausio nustatymo → tęsti**.
Tada ji grįžta į įprastą aukštį, kai vejapjovė **švariai** pjovė jūsų nustatytą laiką —
bet koks naujas gedimas iš naujo paleidžia tą laikrodį, todėl dekas niekada nenuleidžiamas tiesiai atgal į lopinėlį,
kuris jį įstrigdė.

| Nustatymas | |
|---|---|
| **Pakelti deką, kad išsilaisvintų** | Įjungta/išjungta — **numatytai išjungta**, nes tai keičia pjovimo aukštį jūsų vejoje |
| **Deko pakėlimo bandymai** | 1–5, numatytoji **2** |
| **Grįžti į įprastą aukštį po** | Švaraus pjovimo sekundžių, numatytoji **90** |

- Naudojama **tik** užstrigimo / įstrigimo / praslydimo gedimams. Buferio, akumuliatoriaus, GPS ar kameros gedimas niekada nepakelia
  deko — aukštesnis dekas nė vieno iš jų neišsprendžia.
- **Ribojama tyčia.** Kai jūsų bandymai išnaudojami, Toolkit sustoja, palieka vejapjovę pristabdytą ir
  jus įspėja. Iš tikrųjų užstrigęs peilis arba vejapjovė, tikrai įstrigusi net esant maksimaliam aukščiui, neturi
  būti bandoma iš naujo be galo.
- Aukštis **visada grąžinamas** — įskaitant atvejus, kai pjovimas baigiasi, jūs atšaukiate arba Toolkit
  paleidžiamas iš naujo gelbėjimo viduryje. Jis niekada nepaliekamas pakeltas.
- Kiekvienas pakėlimas ir grįžimas patenka į **Įvykių žurnalą** su aukščiais ir bandymo numeriu.

## Peilio pasipriešinimas — užstrigimas, įstrigimas, viršsrovis, per aukšta temperatūra

Pagauna vargstantį ar sustojusį peilį **net kai vejapjovė vis dar praneša, kad „Pjauna“**.
Ji pristabdo vejapjovę ir atkuria tais pačiais nustatymais kaip aukščiau.

Būtent ši apsaugo peilio variklį nuo perkaitimo šlapioje, tankioje žolėje.

## Buferio užstrigimas (klaida 44 / „E44“)

Dažniausias **klaidingas pavojaus signalas** šiose mašinose. Kai įjungta, Toolkit jį **pašalina ir
tęsia**, bandydamas kas kelias sekundes — jūs nustatote, kiek bandymų, arba neribotai.

Nuo v1.45.0 jis pirmiausia palaukia **Laukti prieš paleidžiant iš naujo (sekundės)**, kaip ir kiekvienas kitas gedimas. Anksčiau
jis pašalindavo iškart, kad ir ką ten būtumėte nustatę, dėl to nustatymas atrodydavo sugedęs.

## Įstrigimas / pasipriešinimas („laisvinasi“)

„Įstrigo – laisvinasi“ yra **pačios vejapjovės manevras**: ji į kažką atsitrenkė, pavažiuoja atgal, pasisuka ir bando dar kartą — paprastai išsilaisvina per kelias sekundes. **Sustabdyti vejapjovę, kai ji susiduria su pasipriešinimu** pirmiausia duoda jai **30 sekundžių** išsilaisvinti pačiai, kaip daro oficiali programėlė, ir pristabdo ją tik tada, jei po to ji vis dar įstrigusi. Kiekviena versija iki v2.2.3 ją pristabdydavo tą pačią akimirką, kai ši būsena atsirasdavo. Peilio užsikirtimo kodas (užstrigęs peilis) vis tiek apdorojamas iš karto. Ar paskui paleisti iš naujo, sprendžia eilutė „Vejapjovė įstrigo – bando išsilaisvinti“ skiltyje Įstrigimas, slydimas ir kliūtys.

Įvykių žurnale įrašoma akimirka, kai tai prasideda: **Vejapjovė susidūrė su pasipriešinimu — leidžiama jai išsilaisvinti pačiai**. Jei tai matote kelis kartus per dieną vienoje vietoje, ten yra kliūtis arba kraštas, už kurio vejapjovė vis užkliūva.

## 🛰 RTK tikslumo apsauga

Pristabdo pjovimą, kai **pozicijos kokybė pablogėja** — blogas dangaus matomumas, dreifuojanti pozicija — ir tęsia,
kai ji atsigauna, kad nepjautų, kol nėra tikra, kur yra.

Apsauga veikia savarankiškai: Nustatymuose niekas neturi būti įjungta. Paleidiklius renkatės jūs:

- **„blogiau nei“ tikslumo** slankiklis
- **pauzė esant Float** fiksacijai (vejapjovės Float rodmuo, maždaug 40 cm)
- **pauzė, kai Nėra pozicijos** (visai nėra palydovinės fiksacijos arba tik paprastas GPS metrų tikslumu). Vertinama pagal du rodmenis: vejapjovės pozicionavimo žymę ir paties RTK imtuvo būseną, kurios apsauga klausia kas kelias sekundes — šviežias imtuvo rodmuo Fiksuota arba Float laikomas fiksacija, nes vien žymė po kiekvieno išvažiavimo iš stotelės 5–30 sekundžių rodo Tik GPS, kol imtuvas lieka Fiksuota centimetrų tikslumu (v2.2.2)

Dvi papildomos taisyklės lieka pilkos, kol neįjungta pati apsauga — parinkties niekada negalima įjungti be jai
reikalingo jungiklio, o palietus pilką parinktį nurodomas tas jungiklis. Langas gyvai rodo, ką apsauga mato ir ką
darytų, kiekviena pauzė patvirtinama pačios vejapjovės būsena Pristabdyta, o pauzė, kurią apsauga sulaikė (stotelės
praleidimo spindulyje, jungiantis prie stotelės) arba negalėjo patvirtinti, įrašoma į įvykių žurnalą.

Slenksčius galima nustatyti **kiekvienai zonai ar koridoriui** — griežtai šalia kelio, laisvai atvirame lauke —
su **atlaidumo spinduliu aplink stotelę**, kur patikra praleidžiama (pozicija prie pat stotelės paprastai būna
prasta, ir be atlaidumo vejapjovė niekada negalėtų išvažiuoti). Žr.
**[RTK ir ryšio žemėlapiai](RTK-and-Link-Heat-Maps-lt)**.

Kiekvienas pristabdymas ir tęsimas **užregistruojamas su vieta ir to meto tikslumu**.

## 📡 RTK ryšio apsauga

**Atskira, nepriklausoma** apsauga, kuri pristabdo pjovimą vos **radijo ryšiui tarp RTK bazinės
stoties ir vejapjovės nutrūkus**.

Tai gedimo būdas, kai vejapjovė nustoja gauti pataisas ir **nudreifuoja už ribų**,
ir tai kita problema nei prasta palydovinė pozicija — todėl tai atskira apsauga.

- Ji **pristabdo vietoje**, laukia ir **automatiškai tęsia**, kai ryšys stabiliai grįžta.
- Ji sąmoningai **negrįš automatiškai į stotelę**, nes grįžimui į stotelę ryšys taip pat reikalingas.
- Pasirinktinai: *pristabdyti ir tada, kai ryšys tik silpnas*, ne tik visiškai nutrūkęs.
- **Kiekvienai zonai ir kiekvienam koridoriui:** LoRa mirusios zonos priklauso nuo reljefo, ir daugelyje jų vejapjovė
  puikiai orientuojasi savo kamera — todėl kiekvieną zoną ar koridorių galima nustatyti **pristabdyti kaip įprasta**, **tik
  visiškai nutrūkus** (ten ignoruoti silpną ryšį) arba **niekada čia nepristabdyti**. Kur jie persidengia, laimi griežčiausias,
  o kiekvienos zonos nustatymas gali būti tik laisvesnis už jūsų bendrąjį.
- **Praleisti šalia stotelės:** stotelė garaže ar tvarte yra nuolatinė mirusi zona; galite nurodyti
  apsaugai palikti vejapjovę ramybėje nustatytu atstumu nuo jos, kad ji nebeliktų įstrigusi vienintelėje
  vietoje, iš kurios ji būtinai turi galėti išvažiuoti.

Abu nustatomi žemėlapio 📡 **Ryšio žemėlapyje ⚙️** — žr.
**[RTK ir ryšio žemėlapiai](RTK-and-Link-Heat-Maps-lt)**.

Naudokite ją kartu su tikslumo apsauga, vieną, arba nė vienos — jos bendradarbiauja, todėl niekada nesivaržo
dėl to, kada tęsti. Kiekvienas pristabdymas ir tęsimas užregistruojamas su vieta ir
ryšio reikšmėmis.

## Senkantis akumuliatorius (#31) → grįžti į stotelę

Senkančio akumuliatoriaus klaida siunčia vejapjovę **įsikrauti ir tada automatiškai tęsti**, užuot palikusi ją
kažkur kieme.

---

## 🏠 Pačios vejapjovės „grįžti į stotelę įvykus klaidai“

Jūsų vejapjovė turi **savo** nustatymą, kuris siunčia ją namo vos jai įvykus bet kuriai klaidai. Tai tas pats
nustatymas kaip oficialioje Lymow programėlėje, ir Toolkit dabar jį rodo bei nustato (**Nustatymai → Sauga**),
kad juodu niekada negalėtų nesutarti.

**Jis nusveria automatinį tęsimą ir visada laimi.** Vejapjovė sureaguoja per kelias sekundes nuo klaidos, o
automatinis tęsimas sąmoningai laukia (numatytai 15 sekundžių) prieš pašalindamas ir tęsdamas. Todėl jam esant
įjungtam įprastas rezultatas yra vejapjovė, randama **besikraunanti ant stotelės su nebaigtu pjovimu**, o ne
tokia, kuri vėl pati pajudėjo.

- Palikite jį **įjungtą**, jei labiau norite, kad bėdoje atsidūrusi vejapjovė saugiai pastatytų save namuose.
- Išjunkite jį, jei norite, kad automatinis tęsimas vėl paleistų ją ten, kur ji sustojo.

Kadangi juodu abu veikti negali, **įjungus „Įjungti saugos automatinį pristabdymą“ tai išjungiama pačioje
vejapjovėje** — iš tikrųjų nusiunčiama, ir perjungiklis rodomas užrakintas išjungtas su priežastimi. Iki v1.45.0
Toolkit sakydavo tai padaręs, bet nieko nesiųsdavo, todėl vejapjovė toliau varydavo save namo, nors
ekranas tvirtino kitaip.

Bet kuriuo atveju Toolkit užregistruoja perdavimą įvykių žurnale.

**Ar ji tada vėl išsiunčiama pjauti, sprendžiate jūs, o ne Toolkit.** Nuo v1.46.2 nebaigtas
pjovimas po įkrovimo tęsiamas tik tada, kai įjungta **Įjungti automatinį įkrovimą ir tęsimą**
(**Nustatymai → Automatinis įkrovimas**, saugoma vejapjovėje) — ir ji išvažiuoja jūsų **„Tęsti įkrovus iki“**
lygiu. Šiam nustatymui esant išjungtam, pjovimas lieka nejudinamas, kol patys jo netęsiate.

**Grįžimas į stotelę yra nurodymas.** Jei nusiunčiate vejapjovę namo mygtuku Į stotelę, ji lieka namuose net
esant įjungtam automatiniam įkrovimui ir tęsimui. Tik **Tęsti** arba naujo pjovimo pradėjimas vėl išsiunčia ją
laukan. Iki v1.46.2 Toolkit galėdavo pats vėl ją išvaryti, kai ji būdavo įsikrovusi — įskaitant tada,
kai ją sąmoningai buvote pastatę į stotelę, kad ištrauktumėte iš lietaus.

## 📡 Silpnas RTK signalas (#15)

Silpnas RTK signalas yra **būsena, o ne vienkartinis įvykis**. Gedimo pašalinimas signalui vis dar esant
silpnam tiesiog vėl jį iškelia, todėl nuo v1.46.2 atkūrimas **laukia, kol pozicija grįš ir liks
grįžusi**, prieš šalindamas. Bandymai, sulaikyti belaukiant, **neįskaičiuojami į jūsų bandymų ribą**, todėl
vejapjovė, kelioms minutėms praradusi poziciją po medžiu, nenurašoma po trijų bandymų.

Jos jungiklis ir bandymų skaičius yra su kitais RTK valdikliais, **Tikslumo žemėlapyje** žemėlapyje — o ne
sąraše Įspėjimai ir klaidos.

## Kas registruojama

Kiekvienas saugos pristabdymas, automatinis tęsimas ir pakartotinis bandymas patenka į **Įvykių žurnalą** skiltyje
**[Išplėstiniai duomenys](Advanced-Data-Tab-lt)** su laiko žyma, vieta ir rodmenimis, kurie jį
sukėlė. Saugos veiksmai **visada** registruojami, net jei esate išjungę bendrą
klaidų/įspėjimų srautą.

**Žurnalas saugomas diske.** Jis išlieka po paleidimo iš naujo, atnaujinimų ir naršyklės uždarymo — todėl „ką
Toolkit darė 3 val. nakties?“ yra klausimas, į kurį kitą rytą iš tikrųjų galite atsakyti.

**📋 Kopijuoti** ties tuo žurnalu — tai, ką reikia pridėti prie klaidos pranešimo.

## Siūloma pradinė konfigūracija

| Apsauga | Siūloma |
|---|---|
| Buferio užstrigimo (E44) automatinis šalinimas | **Įjungta** — beveik visada tai klaidingas pavojaus signalas |
| Klaidų paleidimai iš naujo | Dabar viskas pagal numatytuosius nustatymus paleidžiama iš naujo — išjunkite klaidas, kurias verčiau apžiūrėsite patys, ir laikykite globalius **Bandymus** saikingus (sauja, ne dešimtys) |
| Peilio pasipriešinimas | **Įjungta** |
| RTK tikslumo apsauga | **Įjungta**, laisvai bendrai, griežtai zonose prie kelių ar nuolydžių |
| RTK ryšio apsauga | **Įjungta**, jei vejapjovė kada nors dingo iš ryšio pjovimo metu — tada atleiskite konkrečias mirusias zonas, kurias patvirtinote Ryšio žemėlapyje |
| Senkantis akumuliatorius → stotelė | **Įjungta** |
| Pakelti deką, kad išsilaisvintų | **Įjungta**, jei pjaunate aukštą ar nelygią žemę — 2 bandymai, 90 s grįžimas |

Pradėkite atsargiai, tada po savaitės pažiūrėkite į **Įvykių žurnalą**. Jei apsauga pristabdo
be perstojo, problema ne apsauga — ji pasako jums kažką tikra apie tą vietą.

---

## ⚠️ Padėkite tai pagerinti

Gedimų atkūrimui reikia **realaus pasaulio atsiliepimų** — klaidų kodų yra daugiau, nei bet kuri
viena veja kada nors sukels. Jei jūsų vejapjovė meta kodą, o Toolkit su juo susitvarko gerai arba
susitvarko blogai, prašome tai pasakyti:

- **Koks kodas** tai buvo (Įvykių žurnalas jį įvardija)
- **Kas nutiko** — ar ji atsigavo, ėjo ratu, ar pasidavė?
- **Ko tikėjotės**

Paskelbkite tai [Facebook grupėje](https://www.facebook.com/share/g/1Jc7YfPStf/) arba atverkite
[problemą](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose). Būtent taip
atkūrimo logika iš tikrųjų tobulėja.
