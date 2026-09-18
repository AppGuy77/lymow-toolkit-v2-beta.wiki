🌐 [🇬🇧 English](First-Run-and-Sign-In) · [🇳🇱 Nederlands](First-Run-and-Sign-In-nl) · [🇩🇪 Deutsch](First-Run-and-Sign-In-de) · [🇫🇷 Français](First-Run-and-Sign-In-fr) · [🇪🇸 Español](First-Run-and-Sign-In-es) · [🇩🇰 Dansk](First-Run-and-Sign-In-da) · [🇫🇮 Suomi](First-Run-and-Sign-In-fi) · [🇸🇪 Svenska](First-Run-and-Sign-In-sv) · [🇨🇿 Čeština](First-Run-and-Sign-In-cs) · [🇸🇰 Slovenčina](First-Run-and-Sign-In-sk) · [🇭🇺 Magyar](First-Run-and-Sign-In-hu) · [🇪🇪 Eesti](First-Run-and-Sign-In-et) · [🇱🇻 Latviešu](First-Run-and-Sign-In-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](First-Run-and-Sign-In-it) · [🇵🇹 Português](First-Run-and-Sign-In-pt)

# Pirmasis paleidimas ir prisijungimas

Yra **du atskiri prisijungimai**, ir jų supainiojimas yra dažniausias pirmojo paleidimo nesusipratimas:

1. **Valdymo skydelio slaptažodis** — jį sugalvojate per pirmąjį paleidimą. Jis apsaugo paties Toolkit
   tinklalapį, nes tas puslapis pasiekiamas iš jūsų tinklo.
2. **Jūsų Lymow paskyra** — tas pats el. paštas ir slaptažodis (arba Google ar Apple paskyra), kuriuos naudojate
   oficialioje Lymow programėlėje. Būtent tai leidžia Toolkit matyti ir valdyti jūsų vejapjovę.

## 1 žingsnis — atidarykite valdymo skydelį

| Kur įdiegėte | Adresas |
|---|---|
| Windows | `http://localhost:8787` (arba darbalaukio nuoroda) |
| macOS | `http://127.0.0.1:8787` |
| Linux | `http://127.0.0.1:8787` arba nuoroda, kurią išspausdino `install.sh` |
| Docker | `http://localhost:8787` |
| Home Assistant | **Open Web UI** priedo puslapyje |

Iš telefono ar kito kompiuterio naudokite `http://<that-computer's-IP>:8787`.

## 2 žingsnis — nustatykite valdymo skydelio slaptažodį

Per pirmąjį paleidimą prašoma sukurti slaptažodį. Pasirinkite **stiprų** — tai vienintelis dalykas,
skiriantis jūsų vejapjovę nuo bet ko kito, kas gali pasiekti tą adresą, ir būtent jis apsaugo
nuorodą prieigai ne iš namų, jei vėliau ją įjungsite.

Toje naršyklėje po to liekate prisijungę; jo nuolat vedinėti nereikia.

**Kaip jis saugomas.** Jūsų slaptažodis niekada nesaugomas kaip tekstas. Jis perleidžiamas per 600 000
PBKDF2-HMAC-SHA256 iteracijų su atsitiktine druska (salt), ir saugomas tik tas rezultatas — jūsų kompiuteryje, faile,
kurio diegimo paketas niekada neplatina. Atnaujinus iš senesnės versijos esamas slaptažodis toliau veikia; kitą kartą
prisijungus jis automatiškai apsaugomas iš naujo.

**Užrakinimas dėl neteisingo slaptažodžio.** Po penkių nesėkmingų bandymų tas įrenginys užrakinamas 15 minučių, o prisijungimo
ekranas rodo, kiek bandymų liko. Tai veikia **kiekvienam įrenginiui atskirai**, sąmoningai: jei kas nors ima spėlioti
prie jūsų nuorodos prieigai ne iš namų, jis užrakinamas, o jūs vis tiek galite įprastai prisijungti iš
namų. Užrakinimas išlieka ir paleidus Toolkit iš naujo, tad jo nepanaikinsite išjungę ir vėl įjungę.

**Pamiršote?** Prisijungimo ekrane naudokite *Pamiršote slaptažodį?* — žr. [Trikčių šalinimas](Troubleshooting-lt).
Tai išvalo valdymo skydelio slaptažodį ir atjungia Toolkit nuo jūsų Lymow paskyros, kad pašalinis asmuo negalėtų
pasiekti jūsų vejapjovės vien su nauju slaptažodžiu.

## 3 žingsnis — prisijunkite su savo Lymow paskyra

Pasirinkite savo **regioną** ir prisijunkite. Regionas turi sutapti su tuo, kuriame buvo sukurta jūsų Lymow
paskyra:

- **JAV**
- **Europa**
- **Sidnėjus**
- **Honkongas**

> **Vejapjovė nerodoma?** Devyniais atvejais iš dešimties kaltas neteisingas regionas. Antraštėje spustelėkite **Atsijungti**
> ir prisijunkite iš naujo pasirinkę kitą regioną.

### El. paštas ir slaptažodis

Veikia visur be papildomų žingsnių. Paprasčiausias variantas, ypač serveryje be ekrano.

### Prisijungti su „Google“

Palaikoma Windows, macOS, Linux, Docker ir Home Assistant priede. Kaip prisijungimas užbaigiamas,
priklauso nuo to, kur esate:

- **Prie kompiuterio, kuriame veikia Toolkit** — atsidaro prisijungimo langas, pasirenkate savo Google
  paskyrą, ir viskas užbaigiama savaime. Langas gali **užsidaryti pats** tą akimirką, kai Google
  grąžina valdymą; tai normalu. Grįžkite į Toolkit kortelę — esate prisijungę.
- **Žiūrint iš telefono ar kito kompiuterio** — prisijungimo naršyklė veikia **Toolkit
  kompiuteryje** ir transliuojama į valdymo skydelį. Dviejų dalykų tikėkitės:
  - Telefono **slaptažodžių tvarkyklė automatiškai neužpildys laukų**, nes naršyklė nėra jūsų
    telefone. Turėkite savo Google slaptažodį po ranka, kad įvestumėte jį vieną kartą.
  - Visa kita užbaigiama savaime — nieko kopijuoti ar įklijuoti nereikia.

### Prisijungti su Apple *(v2.5)*

Skirta toms Lymow programėlės paskyroms, kurios yra Apple paskyros. Veikia visur, kur veikia Google prisijungimas — Windows,
macOS, Linux, Docker ir Home Assistant priede — ir užbaigiamas taip pat:

- **Prie kompiuterio, kuriame veikia Toolkit** — Apple prisijungimo puslapis atsidaro jūsų pačių naršyklėje. Įveskite
  savo Apple paskyros el. pašto adresą ir slaptažodį, tada 6 skaitmenų kodą, kurį Apple parodo jūsų iPhone, iPad ar
  Mac. Čia taip pat siūloma pačios Apple parinktis **Prisijungti su iPhone**.
- **Žiūrint iš telefono ar kito kompiuterio** — prisijungimo puslapis veikia **Toolkit
  kompiuteryje** ir transliuojamas į valdymo skydelį. Prisijunkite su savo Apple paskyros el. pašto adresu ir slaptažodžiu
  bei 6 skaitmenų kodu; **parinktis Prisijungti su iPhone ten nesiūloma**, nes jai reikia, kad
  naršyklė būtų įrenginyje šalia jūsų iPhone, o šis toks nėra. Telefono slaptažodžių tvarkyklė taip pat
  automatiškai neužpildys laukų — turėkite slaptažodį po ranka, kad įvestumėte jį vieną kartą.

### Likti prisijungus *(v1.49)*

Jūsų Lymow prisijungimo galiojimo trukmę nustato pats Lymow debesis — maždaug mėnesį — ir niekas
Toolkit negali jos pratęsti. Kai ji baigiasi, Toolkit praneša **„Jūsų prieigos raktas nebegalioja, prisijunkite
iš naujo.“** ir vėl parodo šį ekraną su jau užpildytu jūsų el. paštu ir regionu. Jūsų vejapjovė,
jos žemėlapis, zonos ir visi nustatymai lieka nepaliesti, o išsaugota nuoroda prieigai ne iš namų toliau
veikia, tad galite prisijungti iš bet kur.

Kad tai išvis nebenutiktų, prieš prisijungdami pažymėkite **Likti prisijungus**. Tada Toolkit nuo tol
prisijungia pats. Tam jis išsaugo jūsų Lymow slaptažodį tame kompiuteryje, todėl pirmiausia prašo
patvirtinti ir pasako, kas jį ten saugo:

- **Windows ir macOS** patiki jį pačios operacinės sistemos apsaugai.
- **Visur kitur, įskaitant kiekvieną Raspberry Pi**, jis susiejamas su tos mašinos aparatine įranga — nukopijuota
  SD kortelė, nukopijuotas aplankas ar atsarginė kopija kitoje mašinoje nieko neatveria.

Pagal numatytuosius nustatymus tai išjungta. Kitą kartą prisijungdami nuimkite žymėjimą arba naudokite **Atsijungti**, kad išsaugotas
slaptažodis būtų pašalintas. **Google ir Apple paskyros to naudoti negali** — nėra slaptažodžio, kurį būtų galima išsaugoti, todėl Google ir
Apple klausia iš naujo maždaug kartą per mėnesį.

Ką gali perskaityti bet kas, turintis visišką prieigą prie to kompiuterio, tą jis gali perskaityti, kol programa veikia; tai
galioja bet kuriai programai, kuri prisijungia pati, įskaitant oficialią Lymow programėlę. Tai apsaugo nuo to, kad jūsų failų kopija
būtų naudinga kur nors kitur.

Platformų ypatumai aprašyti kiekviename diegimo vadove: **[Windows](Install-Windows-lt)** ·
**[macOS](Install-macOS-lt)** · **[Linux](Install-Linux-lt)** · **[Docker](Install-Docker-lt)** ·
**[Home Assistant](Install-Home-Assistant-lt)**.

## 4 žingsnis — pasirinkite vejapjovę

Jei jūsų paskyroje yra tik **viena** vejapjovė, Toolkit prie jos prisijungia automatiškai. Jei jų daugiau,
pasirinkite antraštėje — kitą kartą atsidarys **paskutinė naudota vejapjovė**.

> **Kelių vejapjovių sauga:** perjungus vejapjovę Toolkit rodo *„Įkeliamas dabartinis šios vejapjovės
> žemėlapis…“*, kol atkeliauja tos vejapjovės tiesioginis žemėlapis. Tai daroma sąmoningai — taip
> neįmanoma išsiųsti komandos pagal ne tos vejapjovės žemėlapį, dėl ko robotas galėtų prarasti
> savo poziciją.

## 5 žingsnis — leiskite jam įsibėgėti

**Kalendorius** ir **Šviežumo** žemėlapis skaito jūsų *tikrą* pjovimo istoriją iš Lymow debesies puslapis
po puslapio, plius kiekvieno pjovimo detales. Toolkit pradeda juos ruošti vos jums
prisijungus, tad paprastai jie būna paruošti, kai juos atidarote — bet atidarant pirmą kartą arba per
lėtą ryšį tikėkitės trumpo laukimo. Po to duomenys laikomi podėlyje, o veikiantis Toolkit
laiko juos paruoštus.

## 6 žingsnis — nustatykite tikram naudojimui

Protinga pradžia:

1. **[Nustatymai](Settings-Tab-lt)** → nustatykite vienetus (Imperinė / Metrinė), tada **Laiko juosta** (atskiras
   skyrius) — nustatykite juostą, kurioje yra **vejapjovė**. Ji lemia kiekvieną Toolkit rodomą laiką ir
   kiekvieną laiką, pagal kurį jis veikia: žurnalus, pjovimo kalendorių, tvarkaraščius, naktinę šviesą ir automatinius atnaujinimus.
2. **[Nustatymai](Settings-Tab-lt)** → įjunkite norimas **[saugos apsaugas](Safety-Guards-and-Auto-Recovery-lt)**.
   Tai funkcija, dėl kurios dauguma žmonių ir diegia Toolkit.
3. **[Apžvalga](Overview-Tab-lt)** → atidarykite **Pjovimo nustatymai** ir patikrinkite savo
   **[pjovimo nustatymus](Cutting-Settings-Explained-lt)**.
4. **[Kalendorius](Calendar-and-Scheduling-lt)** → sudarykite tvarkaraštį.
5. **[Nuotolinė prieiga ir jūsų telefonas](Remote-Access-and-Phone-lt)** → nuskaitykite QR kodą ir įsidėkite
   į pradžios ekraną.

## Vienintelė taisyklė, kurią reikia atsiminti

**Toolkit veikia tik tol, kol yra paleistas.** Tvarkaraščiai, saugos automatinis pristabdymas ir klaidų
atkūrimas, žemėlapiai ir istorijos įrašymas vyksta *jūsų kompiuteryje*, o ne vejapjovėje.
Naršyklės kortelė **neprivalo** būti atidaryta — bet programa turi veikti. Windows
ir Linux diegimo paketai nustato tai kaip nuolat veikiančią foninę paslaugą; macOS
paliekate veikti `./lymow`; Docker ir Home Assistant atveju tuo pasirūpina konteineris.

## Užstrigote?

**[Trikčių šalinimas](Troubleshooting-lt)** aprašo, ką daryti, kai nepavyksta pasiekti puslapio, neteisingas regionas, vejapjovė
nerodoma sąraše ir rodomas pranešimas „kita programa naudoja šią paskyrą“.


## Dviejų veiksnių autentifikavimas per pirmąjį paleidimą

Ekrane **Sukurti programėlės slaptažodį** yra jungiklis **Įjungti dviejų veiksnių autentifikavimą** (v1.51.0). Įjunkite jį, ir QR sąranka jūsų autentifikavimo programėlei paleidžiama iškart po slaptažodžio nustatymo — išsamų vadovą su atkūrimo kodais rasite **[Dviejų veiksnių autentifikavimas](Two-Factor-Authentication-lt)**.
