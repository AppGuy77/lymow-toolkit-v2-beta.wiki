🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · [🇪🇪 Eesti](Calendar-and-Scheduling-et) · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt)

# 🗓️ Kalendorius ir tvarkaraščiai

Skirtukas, kurio oficiali programėlė neturi: tikras pjovimo istorijos kalendorius, šviežumo žemėlapis, kuris parodo,
ką reikia pjauti, ir planuoklis su taisyklėmis, kurių pati vejapjovė nemoka.

> ### 🖥️ Tvarkaraščiai vykdomi iš *jūsų kompiuterio*
> Šios pažangios taisyklės — tos pačios dienos seka, lyginės / nelyginės dienos, atskiri kiekvienos užduoties nustatymai, kelių žemėlapių pjovimas,
> kampo sukimas — vejapjovėje neegzistuoja, tad Toolkit kiekvieną pjovimą paleidžia reikiamu laiku
> iš įrenginio, kuriame įdiegtas. **Interneto puslapio atverti nebūtina**, bet
> programa turi veikti. Jei Toolkit numatytu laiku išjungtas (arba kompiuteris miega), tas
> pjovimas nebus pradėtas. Windows ir Linux sistemose diegimo programos tai nustato kaip
> nuolat veikiančią foninę paslaugą; Docker ir Home Assistant tuo pasirūpina veikdami konteineryje.

## Pjovimo istorijos kalendorius 🧰

**Dienos / savaitės / mėnesio** kalendorius su jūsų **užbaigtais pjovimais**, paimtais iš jūsų Lymow paskyros
tikros pjovimo istorijos — tų pačių duomenų, kuriuos naudoja oficiali programėlė.

Kiekviena diena rodo, kurios zonos buvo pjautos. Bakstelėkite vieną, kad pamatytumėte:

- **užbaigimo %**, **plotą**, **veikimo laiką** ir **sunaudotą akumuliatorių**
- **miniatiūrą su tiksliu keliu, kurį važiavo vejapjovė**, su ant jos nupieštu kiekvienos zonos tikru **pjovimo
  kampu**

**Viskas sekama pagal zonas.** Kiekviena pjovimo zona gauna savo žalią / oranžinę / raudoną šviežumo
spalvą — dienos nuo tada, kai *ta* zona buvo paskutinį kartą pjauta, iki šiandien — o bendra elemento spalva seka jo
**labiausiai pradelstą zoną**. Tad zona, iš naujo pjauta vakar, praėjusios savaitės pjovime gali atrodyti žalia.

Pjovimai žymimi **Užbaigta** arba **Nutraukta**, ir **į šviežumą bei istoriją įskaičiuojami tik iš tikrųjų užbaigti
pjovimai**.

## 🌱 Šviežumo perdanga

Žemėlapyje jungiklis **Šviežumas** nuspalvina kiekvieną zoną pagal tai, **kiek laiko praėjo nuo paskutinio pilno
išpjovimo**:

- 🟢 **žalia** — pjauta neseniai
- 🟠 **oranžinė** — netrukus reikės
- 🔴 **raudona** — pradelsta arba niekada nepjauta

Dienų ribas nustatote jūs. Tai greičiausias būdas pamatyti, ką reikia pjauti toliau. Užveskite pelę ant zonos,
kad pamatytumėte 🗓 datą **„Paskutinį kartą pjauta“**.

Įjunkite **Išplėstinį**, kad būtų įtrauktos **visos jūsų paskyros vejapjovės**, tad bendra zona skaičiuojama
pagal tai, kuri vejapjovė ją pjovė paskutinė.

> **Jis niekada nespėlioja.** Šviežumas įskaito tik tas zonas, kurias **užbaigtas** pjovimas iš tikrųjų
> pranešė pjovęs. Pjovimas, nepranešęs jokio zonų sąrašo, nenuspalvina *nieko* — Toolkit nedaro
> prielaidos „tikriausiai jis padarė viską“. Todėl zona gali likti raudona, kol pjovimas iš tikrųjų
> ją padengs.

Jūsų įjungimo / išjungimo pasirinkimas įsimenamas ir iš naujo tikrinamas kaskart, kai prisijungiate ar perjungiate vejapjoves.

> ### ⏳ Kodėl pirmasis įkėlimas užtrunka akimirką
> Kalendorius ir Šviežumas nėra suklastoti — jie skaito jūsų **tikrą pjovimo istoriją iš Lymow
> debesies**, puslapis po puslapio, plius kiekvieno pjovimo detales apie kiekvieną išpjovimą. Toolkit tai atlieka taip greitai,
> kaip gali (vienas pakartotinai naudojamas ryšys, podėlis, lygiagretus įkėlimas) ir **abu paruošia tą pačią akimirką, kai
> prisijungiate**, tad jie paprastai jau būna paruošti, kol juos atveriate. Ką tik baigtas pjovimas pasirodo iš
> karto. Bet pirmą kartą atveriant arba esant lėtam interneto ryšiui, tikėkitės trumpos sukamosios juostos. Palikus
> Toolkit veikti, jis lieka paruoštas.

## 📅 Planuoklis

Pradėkite nuo **Suplanuoti pjovimą** skirtuke Apžvalga arba Kalendorius.

### Kartojimo taisyklės

- **Vieną kartą**, **kas savaitę** arba **lyginėmis / nelyginėmis dienomis**.
- **Keli pjovimai tą pačią dieną**, kurie vyksta **vienas po kito** — kitas prasideda, kai
  ankstesnis baigiasi. (Pjovimo trukmės iš anksto žinoti neįmanoma, tad grandinė yra vienintelis
  būdas tai padaryti teisingai.)

### Atskiri kiekvienos užduoties nustatymai

Kiekviena suplanuota užduotis gali turėti savo pjovimo aukštį, pjovimo greitį, peilių greitį, raštą, tarpą,
perimetro ratus ir kryptį, kliūčių ir koridorių nustatymus, pjovimo kampą bei šachmatų
nustatymus — arba gali tiesiog naudoti jūsų išsaugotus nustatymus. Žr.
**[Pjovimo nustatymai paaiškinti](Cutting-Settings-Explained-lt)**.

> ⚠️ **Patikrinkite peilių greitį tvarkaraščiuose, sukurtuose iki v1.45.2.** Peilių greičio sąrašas čia buvo pagal
> senesnę numeraciją, tad pasirinkus **Power** iš tikrųjų buvo suplanuojamas **Eco**, o **Turbo** suplanuodavo
> **Standard**. Tai pataisyta — bet tvarkaraščio, išsaugoto su senuoju sąrašu, neįmanoma atskirti nuo
> teisingo, tad jis rodomas kaip Eco ar Standard, kol neatversite užduoties ir vėl nepasirinksite greičio.

### Malonios smulkmenos

- **Pasukti pjovimo kampą kiekvieną kartą** jūsų pasirinktu dydžiu (1–179°, anksčiau buvo fiksuotas 30°), kad jis
  kaskart neklotų lygiai tų pačių juostų — geriau vejai ir mažiau pastebimas dėvėjimasis.
- **Suplanuoti per kelis žemėlapius** vienoje užduotyje.
- **Praleisti** vieną pasikartojimą arba **Ištrinti** visą seriją.
- Vykstantį suplanuotą pjovimą galima **saugiai sustabdyti** — jis pirma grįžta į stotelę, kai tai yra teisingas
  veiksmas.

### Jis žino ir apie jūsų oficialios programėlės tvarkaraščius

Toolkit **skaito tvarkaraščius, kuriuos sukūrėte oficialioje Lymow programėlėje**, rodo juos
kalendoriuje, **įspėja, kai vienas persidengia su Toolkit pjovimu**, ir gali **ištrinti** oficialios programėlės
tvarkaraštį už jus. Taip išvengiama klasikinės problemos, kai du planuokliai kaunasi dėl tos pačios
vejapjovės.

## 🔁 Pjauti dar kartą

Bet kuriame kalendoriaus pjovime **Pjauti dar kartą** arba iš naujo paleidžia tas pačias zonas **dabar pat**, arba
atveria planuoklį, **iš anksto užpildytą** to pjovimo zonomis ir nustatymais.

## Tvarkaraščių trikčių šalinimas

**Suplanuotas pjovimas neįvyko.** Pagal tikimybę:

1. **Toolkit tuo metu neveikė** — kompiuteris išjungtas, miega, paslauga sustabdyta arba
   konteineris išjungtas. Tai bene dažniausia priežastis.
2. **Laiko juosta.** Tvarkaraščiai vykdomi **vietiniu** laiku, nustatytu skiltyje **Nustatymai → Laiko juosta** —
   turinčia savo skiltį nuo v1.45.0 ir vertą patikrinti pirmiausia. Ta juosta taip pat nulemia, **kuriai dienai** kiekvienas
   pjovimas priskiriamas šiame kalendoriuje; iki v1.45.0 buvo naudojama naršyklės juosta, tad
   vėlyvo vakaro pjovimas galėjo pasirodyti ne tą dieną.
3. **Vejapjovė negalėjo pradėti** — stovi stotelėje su gedimu, išsikrovęs akumuliatorius arba lyjant išjungtas
   „pjauti lyjant“. Patikrinkite **Įvykių žurnalą** skiltyje **[Išplėstiniai duomenys](Advanced-Data-Tab-lt)**.
4. **Ankstesnė tos pačios dienos užduotis dar nebuvo baigta** — grandinės užduotys laukia ankstesniosios.
5. **Ryšio konkurencija** — jei oficiali programėlė ar antras Toolkit diegimas laikė jūsų
   paskyrai leidžiamą vienintelį ryšį. Žr. **[Trikčių šalinimą](Troubleshooting-lt)**.

**Įvykių žurnalas** paprasta kalba fiksuoja, kas nutiko, ir tai yra tinkama vieta pažiūrėti
pirmiausia.
