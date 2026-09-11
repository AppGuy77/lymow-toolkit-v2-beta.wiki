🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · [🇪🇪 Eesti](Cutting-Settings-Explained-et) · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Pjovimo nustatymai paaiškinti

Atidarykite **Pjovimo nustatymai** iš žemėlapio **[Apžvalgos kortelėje](Overview-Tab-lt)**. Viskas valdoma
slankikliais (patogu telefone), su **tiesiogine pjovimo kampo peržiūra**, kuri braižo pjovimo juostas ant jūsų
zonų, kol tempiate slankiklį.

Vienas mygtukas **Išsaugoti visus nustatymus** išsaugo visą skydelį, o jūsų pasirinkimai **įsimenami** —
jie neatšoka į senas reikšmes ir išlieka net atidarius naują naršyklę.

> **Niekas čia nekeičia jau vykstančio pjovimo.** *(v1.47.1)* Vejapjovė saugo šiuos
> nustatymus ir naudoja juos nuo **kito** pjovimo — taip veikia pati mašina, tai ne Toolkit
> apribojimas. Jei norite išbandyti kitokį nustatymą ant vejos, kurią pjaunate dabar: sustabdykite pjovimą, išsaugokite ir
> paleiskite jį iš naujo. Ankstesnėse versijose buvo mygtukas **Taikyti vejapjovei**, kuris klaidingai leido manyti kitaip; jis
> pašalintas kartu su padalijimu į „tiesioginius“ ir „žemėlapio“ nustatymus.

---

## 🔑 Viena taisyklė, nulemianti, kur atitenka nustatymas

> **Nieko nepasirinkta → nustatymai yra BENDRIEJI, visoms zonoms.**
> **Žemėlapyje pasirinktos zonos → tik tos reikšmės, kurios SKIRIASI nuo bendrųjų, tampa tų zonų
> individualiais nustatymais.** Visa kita ir toliau seka bendruosius.

Tokią pačią taisyklę naudoja oficiali programėlė. Ji apima aukštį, greitį, kampą, raštą, kryžminį pjovimą,
tarpą, perimetro ir kliūčių nustatymus.

**Išsaugant bendruosius nustatymus, kai kai kurios zonos turi individualius, paklausiama, ką daryti** *(v1.51.7)*:
**Palikti individualius** — kiekviena zona pasilieka tik tas reikšmes, kurias individualiai nustatė; visi kiti kiekvienos
zonos nustatymai seka naujuosius bendruosius. **Perrašyti zonas** — zonų individualūs nustatymai ištrinami
vejapjovėje, kad visos zonos naudotų bendruosius, o rezultatų langelis parodo, ką vejapjovė iš tikrųjų paliko.

**Toolkit ir oficiali programėlė naudoja bendrą nustatymų rinkinį.** Abi skaito ir rašo tą pačią
bendrąją konfigūraciją ir atskirų zonų konfigūracijas vejapjovėje, o kiekvienoje zonoje lemia paskutinis išsaugojimas. Toolkit
išsaugoti bendrieji matomi programėlėje; programėlėje pakeisti bendrieji perimami Toolkit, kai
vejapjovė kitą kartą atsiunčia savo žemėlapį.

Skirtingus nustatymus turinčios zonos **pjaunamos kartu vienu ėjimu** — kiekviena zona vejapjovėje turi savo
nustatymus, todėl ėjimo nereikia skaidyti.

Atskirų zonų nustatymai ✅ **saugomi vejapjovėje**: juostų tarpas, raštas, kryžminio pjovimo kampas, pjovimo
tvarka, perimetro ratai ir kryptis, draudžiamų zonų ratai, kliūčių aptikimas, kraštų sekimas, išorinis
išsikrovimas, pjovimo aukštis, pjovimo greitis ir peilių greitis — visi jie išsaugomi pasirinktoje zonoje. Zonos, kurių
neindividualizavote, seka jūsų bendruosius nustatymus ir keičiasi kartu su jais. **Žemėlapio konfigūracijos peržiūra**
(Nustatymai → Išplėstiniai) kiekvienai zonai išvardija, ką ji saugo savarankiškai ir su kokiais nustatymais pjaus.

---

## Pjovimo nustatymai ✅

Tai tikri vejapjovės nustatymai, todėl oficiali Lymow programėlė juos taip pat mato. Visi jie naudojami nuo
jūsų kito pjovimo.

| Nustatymas | Pastabos |
|---|---|
| **Pjovimo aukštis** | Pjovimo deko aukštis. |
| **Pjovimo greitis** | Kaip greitai ji važiuoja pjaudama. |
| **Juostų tarpas** | **25 / 30 / 35 cm** — reikšmės, kurias vejapjovė priima. |
| **Peilių greitis** | **Eco · Standard · Power · Turbo**, rodomi keturiais mygtukais su paryškintu jūsų nustatymu *(v1.47.1)* — žr. žemiau. |

**Koridorių pravažiavimas** yra skydelio apačioje po savo antrašte: **koridoriaus deko aukštis**,
**koridoriaus kliūčių aptikimas** (numatytasis **Išmanus**) ir **pakelti visakryptius ratukus**. Šie nustato
pačius koridorius, todėl galioja visai mašinai — jie taikomi nepriklausomai nuo to, ar pasirinktos zonos.
Juos išsaugo Toolkit ir **iš naujo pritaiko kiekvieno pjovimo pradžioje**, todėl jie negali tyliai
sugrįžti į gamyklinius vejapjovės nustatymus.

### Peilių greitis yra lygis, o ne RPM

Vejapjovė priima **keturis peilių lygius** — **Eco**, **Standard**, **Power** ir **Turbo**. Nuo
v1.47.1 tai keturi mygtukai per visą skydelį su paryškintu tuo, kurį esate nustatę, todėl galite
matyti savo peilių greitį nieko neatidarę.

Toolkit tyčia rodo tik pavadinimus. Ankstesnės versijos siūlė RPM skaičių (3000–6000),
kurį vejapjovė apribodavo iki savo maksimumo — vadinasi, peilis visą laiką suko
**Turbo** greičiu, nepaisant to, ką nustatydavote. Tai ištaisyta; jei senoje versijoje buvote nustatę RPM, jis
perkeliamas į atitinkamą lygį.

(**Išmatuotas** RPM, kuriuo peilis iš tikrųjų sukasi, yra atskiras, tikras rodmuo — jis yra
**[Išplėstinių duomenų](Advanced-Data-Tab-lt)** diagnostikoje.)

### Peilių greitis atskirai kiekvienai zonai ✅

Peilių lygį galite nustatyti **kiekvienai zonai atskirai**, ir jis saugomas vejapjovėje kartu su kitais tos zonos
nustatymais, paruoštas kitam tos zonos pjovimui.

---

## Žemėlapio nustatymai ✅ *(išsaugomi į žemėlapį, kai nepasirinkta jokių zonų)*

Šie įrašomi į patį žemėlapį tokiu pačiu kruopščiu būdu, kaip tai daro oficiali programėlė:

> **Vejapjovė turi būti neveikli**, ir **įrašoma tik tai, ką pakeitėte** (skaityti-sujungti-įrašyti) — todėl
> išsaugant vieną nustatymą negalima netyčia atstatyti kitų.

| Nustatymas | Parinktys |
|---|---|
| **Pjovimo kampas** | **Optimizuotas** arba fiksuotas kampas 0–180° |
| **Kryžminio pjovimo kampas** | Kirtimo kampas, naudojamas Šachmatų lentos rašte |
| **Kryžminio pjovimo spalva** | Spalva, kuria žemėlapis nudažo kertantį ėjimą (v1.47) |
| **Kryžminio pjovimo permatomumas** | Kiek ta spalva permatoma, kad galėtumėte palyginti abu ėjimus (v1.47) |
| **Juostų tarpas** | **25 / 30 / 35 cm** (reikšmės, kurias vejapjovė priima) |
| **Pjovimo tvarka** | **Pirmiausia vidus**, **Pirmiausia perimetras** arba **Tik vidus** |
| **Perimetro ratai** | Kiek kraštų ratų |
| **Perimetro kryptis** | **Pagal laikrodžio rodyklę**, **Prieš laikrodžio rodyklę** arba **Atsitiktinė** |
| **Draudžiamų zonų kraštų ratai** | Ratai aplink draudžiamas zonas |
| **Kliūčių vengimas** | Įjungta/išjungta |
| **Perimetro kliūčių aptikimas** | Įjungta/išjungta |
| **Kraštų sekimas** | **Tiksli** arba **Poslinkis** |
| **Išorinis išsikrovimas** | Įjungta/išjungta |

**Kiekvienas iš šių nustatymų patvirtinamas vejapjovėje po įrašymo** — įskaitant nustatymus, kuriems parinkta
jų „išjungta“ ar nulinė reikšmė. Tai svarbu: anksčiau jie būdavo tyliai prarandami pakeliui į
vejapjovę, todėl pasirinkus „Pirmiausia perimetras“ (ar ką nors išjungus) atrodydavo, kad išsaugota, bet niekada
iš tikrųjų nebūdavo pritaikyta. Jei įrašymas nepatvirtinamas, Toolkit jums tai pasako, o ne apsimeta, kad pavyko.

---

## 🎨 Pjovimo raštas ✅

| Raštas | Ką jis daro |
|---|---|
| **Zigzagas** | Standartinis pirmyn-atgal. |
| **Šachmatų lenta** | Kryžminis / šachmatų raštas — du kertantys ėjimai jūsų pasirinktu kirtimo kampu. |
| **Adaptyvus zigzagas** | Zigzagas, prisitaikantis prie zonos formos. |

Šachmatų raštas siunčiamas su tiksliu nustatymų deriniu, kurio vejapjovei reikia, kad teisingai išklotų
abu kertančius ėjimus — patikrinta ant tikros mašinos. Jei anksčiau Šachmatų lenta jums niekada neatrodė
veikianti, štai kodėl.

### Matoma, ką padengė kertantis ėjimas *(v1.47)*

Kryžminis pjovimas pjauna tą pačią zoną **du kartus, dviem kryptimis**. Anksčiau abu būdavo nudažomi ta pačia
žalia spalva, todėl nebuvo kaip suprasti, ar antrasis ėjimas nepraleido kurios juostos.

Kertantis ėjimas dabar nudažomas **sava spalva** — pagal numatymą oranžine — ant pirmojo.
Bet kur, kur jis dar nepasiekė, po apačia vis tiek matosi kaip nupjauta, todėl praleista vieta išryškėja, kol
dar verta ką nors dėl to daryti.

Ir spalva, ir **kiek ji permatoma** yra tiesiai šalia žymimojo langelio **Kryžminis pjovimas**, čia ir
kelių praėjimų skydelyje. Tai vienas nustatymas: pakeiskite jį bet kurioje vietoje ir kita seks. Sumažinkite
permatomumą, kad pro antrąjį ėjimą matytumėte pirmąjį ir juos palygintumėte.

Abi spalvos lieka žemėlapyje po pjovimo — po baigto pjovimo, atšaukto ir grįžimo
į stotelę. Naujo pjovimo pradžia išvalo dažus **tik toms zonoms, kurias tas pjovimas iš tikrųjų pjaus**;
visa kita lieka taip, kaip palikote. 🗑️ mygtukas vis tiek išvalo viską tai vejapjovei.

> **Ištaisyta v1.47.1:** versijoje v1.47.0 ši spalva galėjo atsirasti pjovime, kuris **nebuvo** kryžminis —
> žemėlapis dažydavo žaliai, vejapjovei pjaunant, tada dalį jo perdažydavo oranžine už mašinos. Jis
> vertindavo įprastą ėjimo ribą (nuo vidaus prie perimetro ratų arba perėjimą prie kitos
> zonos) kaip kertančio ėjimo pradžią. Kertančio ėjimo spalva dabar naudojama tik ten, kur zonai
> iš tikrųjų nustatytas kryžminis pjovimas. Jei dėl to turite oranžinės, ji išsivalo pati, kai atnaujinate — jūsų
> padengimui tai neturi įtakos.

---

## ⧉ Kelių praėjimų (peraugusiai vejai) pjovimas 🧰

Aukštai užaugusiai ar peraugusiai vejai — pjaukite tas pačias zonas kelis kartus vienu ėjimu, laipsniškai
nuleisdami veją, o ne ją nuskusdami iš karto. Visos detalės **[Apžvalgos kortelės](Overview-Tab-lt)** puslapyje.

**Kiekvienas praėjimas turi savo tris nustatymus:**

| Kiekvienam praėjimui | |
|---|---|
| **Pjovimo aukštis** | kaip žemai eina tas praėjimas |
| **Pjovimo greitis** | lėčiau pjaunama geriau tankioje vejoje ir tausojama peilio variklį |
| **Peilių greitis** | Eco / Standard / Power / Turbo tam praėjimui |
| **Juostų tarpas** | kaip toli viena nuo kitos tas praėjimas kloja linijas (25/30/35 cm) — iš pradžių važiuokite plačiau, kad pašalintumėte pagrindinę masę, o pabaigoje – tankiau |

Taigi dviejų praėjimų ėjimas gali šliaužti per pirmąjį praėjimą Turbo greičiu ir 4" aukštyje, o paskui baigti greičiau ir tyliau
ties 2". Jūsų įprasti nustatymai automatiškai grąžinami, kai ėjimas baigiasi.

**Už vieną įkrovimą didesnės zonos veikia.** Jei akumuliatorius išsikrauna praėjimo viduryje, vejapjovė grįžta į stotelę,
įsikrauna ir baigia tą praėjimą pati (jos automatinio įsikrovimo ir tęsimo elgsena) — ėjimas laikomas, o
kitas praėjimas siunčiamas tik tada, kai dabartinis praėjimas tikrai baigiasi. Apžvalgoje rodoma
„1 praėjimas iš 2 sulaikytas — kraunasi“, kol ji laukia. Jei vejapjovėje automatinis įsikrovimas ir tęsimas išjungti,
ėjimas laukia prie stotelės, kol patys tęsite nebaigtą praėjimą.

### Kryžminis praėjimas

Nustatykite jį **pačiame kelių praėjimų skydelyje**, po Perimetru (kraštu) — pažymėkite **Pridėti kryžminį
(šachmatų) praėjimą** ir pasirinkite:

- **Tik paskutinis praėjimas** — įprastas pasirinkimas. Įprasti praėjimai nuleidžia veją; baigiamasis praėjimas yra
  kryžminis jūsų galutiniame aukštyje.
- **Tik pirmas praėjimas**
- **Kiekvienas praėjimas**

Kirtimo kampas nustatomas čia pat. Kryžminis praėjimas automatiškai perjungiamas į **Optimizuotą** pjovimo
kampą, nes šachmatų raštui to reikia šioje vejapjovėje — su fiksuotu kampu ji nupjauna vieną praėjimą ir grįžta į stotelę.
Jūsų įprastas raštas atkuriamas, kai ėjimas baigiasi.

**Įprasto praėjimo pjovimo kampas** leidžia nekryžminiams praėjimams naudoti fiksuotą kampą net kai
kryžmiškai pjaunate, o **Kiekvieną praėjimą pjauti kitu kampu** išskleidžia praėjimus *nuo* jūsų kampo (o ne
nuo 0°). Tas langelis nepasiekiamas tik tada, kai nėra nuo ko sukti — Optimizuotas kampas be
kryžminio praėjimo.

## 🔄 Reguliuoti pjovimo kampo poslinkį — niekada neklokite tų pačių juostų du kartus 🧰

Žemėlapio kortelėje šalia **Kelių praėjimų pjovimo** yra **Reguliuoti pjovimo kampo poslinkį**. Įjunkite ją, ir vejapjovė
**po kiekvieno užbaigto pjovimo šiek tiek pasuka savo pjovimo kampą**, todėl ji niekada nepjauna ta pačia kryptimi
du kartus iš eilės — rezultatas išsilygina ir provėžos tampa mažiau tikėtinos.

Tai veikia **kiekvienai zonai atskirai, lygiai kaip kiekvienas kitas pjovimo nustatymas**: **pasirinkite zonas** žemėlapyje, kad
nustatytumėte tik toms zonoms, arba **nieko nepasirinkite**, kad nustatytumėte **numatytąją reikšmę visoms kitoms zonoms**. Zona, kurią
tinkinote, visada nusveria numatytąją reikšmę.

- **Pasukti kiekvieną pjovimą** — kiek laipsnių paslinkti kiekvieną pjovimą (**1–179°**). Kampas apsisuka ties 180°.
- Zona, nustatyta kaip **Optimizuota**, sukasi nuo krypties, kurią pasirinktų vejapjovė, todėl net automatinio kampo
  zonos kinta.
- **Šachmatų lentos** ir **Adaptyvaus zigzago** zonos paliekamos nepaliestos — šie raštai patys pasirenka savo
  kryptį.
- **Atstatyti pasukimą** grąžina kiekvieną paveiktą zoną į jos pradinį kampą; paskui pasukimas tęsiasi nuo ten.

Ji veikia **vietoj** Kelių praėjimų pjovimo (peraugusiai vejai), o ne kartu su juo. **[Planuoklis](Calendar-and-Scheduling-lt)**
turi tą pačią idėją pasikartojantiems pjovimams: **Pasukti pjovimo kampą kiekvieną kartą** dabar leidžia pasirinkti pasukimą
kiekvieną kartą (1–179°) vietoj fiksuoto 30°.

## Praktiniai receptai

**„Veja man išsprūdo iš rankų.“**
Kelių praėjimų, 3 praėjimai, aukščiai laipsniškai mažėja (pvz., aukštas → vidutinis → jūsų įprastas aukštis), pažymėkite
*Kiekvieną praėjimą pjauti kitu kampu*, Perimetras = *Tik paskutinis praėjimas*.

**"Noriu juostų, kurios neįmintų rašto į veją."**
Žemėlapio kortelėje įjunkite **Reguliuoti pjovimo kampo poslinkį** ir pasirinkite, kiek laipsnių paslinkti kiekvieną pjovimą; arba
suplanuotiems pjovimams naudokite **[planuoklio](Calendar-and-Scheduling-lt)** nustatymą **Pasukti pjovimo kampą kiekvieną kartą**
su norimu pasukimu.

**„Viena zona nelygi, o kita – parodomoji.“**
Pasirinkite nelygią zoną → nustatykite didesnį pjovimo aukštį, Power peilius, platesnį tarpą → Išsaugoti. Nepasirinkite
nieko → nustatykite įprastus nustatymus kaip bendrąjį numatytąjį → Išsaugoti (paklausus pasirinkite **Palikti individualius**).
Abi zonos pjaunamos vienu ėjimu, kiekviena su savo nustatymais.

**„Nuskuta prie krašto.“**
Išbandykite **Kraštų sekimas: Poslinkis** ir mažiau perimetro ratų, taip pat patikrinkite pjovimo aukštį būtent
toje zonoje.

**„Šachmatų raštas nesimato.“**
Raštas = **Šachmatų lenta**, ir nustatykite **kryžminio pjovimo kampą**, aiškiai besiskiriantį nuo pagrindinio pjovimo
kampo (geriausiai atrodo 45–90° skirtumas).


## Peržiūrose rodomas raštas, kurio niekada nepasirinkote?

Vejapjovė laiko savo nustatymus, kol kas nors jų neperrašo — todėl kryžminis pjovimas, kurį seniai
sukonfigūravote (Toolkit ar oficialioje programėlėje), vis dar gali būti SAUGOMAS vejapjovėje, net jei niekas
Toolkit jo nepasirenka. Nuo v1.51.1 peržiūros ir rašto langelis sąžiningai parodo tą saugomą
būseną. Norėdami ją išvalyti: atžymėkite visas zonas, atidarykite Pjovimo parametrus, pasirinkite **Zigzagas**,
**Išsaugoti** — vejapjovė perrašoma ir kiekviena peržiūra tampa švari visam laikui.
