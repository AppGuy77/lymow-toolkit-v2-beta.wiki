🌐 [🇬🇧 English](Cutting-Settings-Explained) · [🇳🇱 Nederlands](Cutting-Settings-Explained-nl) · [🇩🇪 Deutsch](Cutting-Settings-Explained-de) · [🇫🇷 Français](Cutting-Settings-Explained-fr) · [🇪🇸 Español](Cutting-Settings-Explained-es) · [🇩🇰 Dansk](Cutting-Settings-Explained-da) · [🇫🇮 Suomi](Cutting-Settings-Explained-fi) · [🇸🇪 Svenska](Cutting-Settings-Explained-sv) · [🇨🇿 Čeština](Cutting-Settings-Explained-cs) · [🇸🇰 Slovenčina](Cutting-Settings-Explained-sk) · [🇭🇺 Magyar](Cutting-Settings-Explained-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Cutting-Settings-Explained-lv) · [🇱🇹 Lietuvių](Cutting-Settings-Explained-lt) · [🇮🇹 Italiano](Cutting-Settings-Explained-it) · [🇵🇹 Português](Cutting-Settings-Explained-pt)

# Lõikeseaded selgitatuna

Ava **[Ülevaate vahelehel](Overview-Tab-et)** kaardilt **Niitmise seaded**. Kõik on liugurid (telefonis mugavad), koos **niitmisnurga elava eelvaatega**, mis joonistab niitmisribad sinu tsoonidele, kui lohistad.

Üks nupp **Salvesta kõik seaded** salvestab kogu paneeli ja sinu valikud **jäetakse meelde** — need ei põrka vanadele väärtustele tagasi ja jäävad püsima ka värskes brauseris.

> **Miski siin ei muuda juba käimasolevat niitmist.** *(v1.47.1)* Niiduk salvestab need
> seaded ja kasutab neid alates **järgmisest** niitmisest — nii masin töötab, mitte Toolkiti
> piirang. Et proovida teistsugust seadet murul, mida praegu niidad: peata niitmine, salvesta ja
> alusta uuesti. Varasematel versioonidel oli nupp **Rakenda niidukile**, mis vihjas vastupidisele; see on
> eemaldatud, koos jaotusega „elavateks“ ja „kaardi“ seadeteks.

---

## 🔑 See üks reegel, mis otsustab, kuhu seade läheb

> **Midagi pole valitud → seaded on GLOBAALSED, kõigi tsoonide jaoks.**
> **Kaardil on tsoonid valitud → nende tsoonide kohandatud seadeteks saavad ainult need väärtused, mis ERINEVAD globaalsest.**
> Kõik muu järgib edasi globaalset.

See on sama reegel, mida kasutab ametlik rakendus. See hõlmab kõrgust, kiirust, nurka, mustrit, ristniitmist, vahet, perimeetrit ja takistuste seadeid.

**Globaalsete seadete salvestamine, kui mõned tsoonid on kohandatud, küsib, mida teha** *(v1.51.7)*:
**Jäta kohandatud** — iga tsoon hoiab ainult neid väärtusi, mille kohandas; iga muu seade igas tsoonis järgib uut globaalset. **Kirjuta tsoonid üle** — tsoonide kohandatud seaded kustutatakse niidukilt, nii et kõik tsoonid kasutavad globaalset, ja tulemuskast näitab, mida niiduk tegelikult alles jättis.

**Toolkit ja ametlik rakendus jagavad ühte seadete komplekti.** Mõlemad loevad ja kirjutavad niidukil sama globaalset konfiguratsiooni ja tsoonipõhiseid konfiguratsioone ning viimane salvestus võidab, tsooni kaupa. Toolkitis salvestatud globaalne paistab rakenduses; rakenduses muudetud globaalse võtab Toolkit üles järgmine kord, kui niiduk oma kaardi saadab.

Erinevate seadetega tsoonid **niidetakse koos ühe käiguga** — iga tsoon kannab niidukil oma seadeid, seega ei pea käiku tükeldama.

Tsoonipõhised seaded ✅ **salvestatakse niidukile**: radade vahe, muster, ristniitmise nurk, niitmise järjekord, servaringid ja -suund, keeluala servaringid, takistuste tuvastus, serva järgimine, väline tühjenemine, lõikekõrgus, niitmiskiirus ja terade kiirus — kõik salvestuvad valitud tsooni. Tsoonid, mida sa pole kohandanud, järgivad su globaalseid seadeid ja muutuvad koos nendega. **Kaardiseadete skann** (Seaded → Täpsem) loetleb iga tsooni kohta, mida ta ise salvestab ja millega ta niidab.

---

## Lõikeseaded ✅

Need on päris niiduki seaded, seega näeb neid ka ametlik Lymow rakendus. Kõiki kasutatakse alates järgmisest niitmisest.

| Seade | Märkused |
|---|---|
| **Lõikekõrgus** | Lõikepea kõrgus. |
| **Niitmiskiirus** | Kui kiiresti ta niites sõidab. |
| **Radade vahe** | **25 / 30 / 35 cm** — väärtused, mida niiduk aktsepteerib. |
| **Terade kiirus** | **Eco · Standard · Power · Turbo**, näidatud nelja nupuna, kus su seade on esile tõstetud *(v1.47.1)* — vaata allpool. |

**Koridori läbimine** asub paneeli allservas oma pealkirja all: **koridori lõikepea kõrgus**, **koridori takistuste tuvastus** (vaikimisi **Nutikas**) ja **omnirataste tõstmine**. Need seadistavad koridorid ise, seega on need kogu niiduki ülesed — need kehtivad, olgu sul tsoone valitud või mitte. Toolkit salvestab need ja **rakendab uuesti iga niitmise alguses**, nii et need ei saa vaikselt niiduki vaikeseadetele tagasi pöörduda.

### Terade kiirus on tase, mitte RPM

Niiduk aktsepteerib **nelja terade taset** — **Eco**, **Standard**, **Power** ja **Turbo**. Alates v1.47.1 on need paneelil neli nuppu, kus see, millele oled seatud, on esile tõstetud, nii et näed oma terade kiirust ilma midagi avamata.

Toolkit näitab meelega ainult nimesid. Varasemad versioonid pakkusid RPM-numbrit (3000–6000), mille niiduk piiras oma maksimumini — mis tähendas, et tera töötas **kogu aeg Turbo peal**, olenemata sellest, mille seadsid. See on parandatud; kui seadsid vanas versioonis RPM-i, migreeritakse see vastavale tasemele.

(**Mõõdetud** RPM, millega tera tegelikult keerleb, on eraldi, päris näit — see on **[Täpsemate andmete](Advanced-Data-Tab-et)** diagnostikas.)

### Tsoonipõhine terade kiirus ✅

Terade taseme saad määrata **tsooni kaupa** ja see salvestatakse niidukile koos selle tsooni muude seadetega, valmis selle tsooni järgmiseks niitmiseks.

---

## Kaardi seaded ✅ *(salvestatakse kaarti, kui ühtki tsooni pole valitud)*

Need kirjutatakse kaardi endasse, sama hoolikalt, nagu teeb ametlik rakendus:

> **Niiduk peab olema ootel** ja **kirjutatakse ainult see, mida muutsid** (loe-liida-kirjuta) — nii et
> ühe seade salvestamine ei saa kogemata teisi lähtestada.

| Seade | Valikud |
|---|---|
| **Niitmisnurk** | **Optimeeritud** või fikseeritud nurk 0–180° |
| **Ristniitmise nurk** | Malelaua kasutatav ristsuunaline nurk |
| **Ristniitmise värv** | Värv, millega kaart värvib ristsuunalise läbimise (v1.47) |
| **Ristniitmise läbipaistvus** | Kui läbipaistev see värv on, et saaksid kahte läbimist võrrelda (v1.47) |
| **Radade vahe** | **25 / 30 / 35 cm** (väärtused, mida niiduk aktsepteerib) |
| **Niitmise järjekord** | **Sisemus enne**, **Perimeeter enne** või **Ainult sisemus** |
| **Servaringid** | Mitu servaringi |
| **Perimeetri suund** | **Päripäeva**, **Vastupäeva** või **Juhuslik** |
| **Keeluala servaringid** | Ringid ümber keelualade |
| **Takistuste vältimine** | Sees/väljas |
| **Takistuste tuvastus perimeetril** | Sees/väljas |
| **Serva järgimine** | **Täpne** või **Nihe** |
| **Väline tühjenemine** | Sees/väljas |

**Iga üht neist kinnitatakse niidukil pärast selle kirjutamist** — sealhulgas seadeid, mis on seatud oma „väljas“ või nullväärtusele. See on oluline: neid loobiti varem vaikselt teel niidukini ära, nii et „Perimeeter enne“ valimine (või millegi väljalülitamine) näis salvestuvat, kuid ei rakendunud kunagi tegelikult. Kui kirjutamine ei kinnitu, ütleb Toolkit seda sulle, selle asemel et väita edukust.

---

## 🎨 Niitmismuster ✅

| Muster | Mida see teeb |
|---|---|
| **Siksak** | Tavaline edasi-tagasi. |
| **Malelaud** | Ristniitmine / malelaud — kaks ristuvat läbimist sinu valitud ristsuunalise nurga all. |
| **Kohanduv siksak** | Siksak, mis kohandub tsooni kujule. |

Malelaua muster saadetakse täpselt selle seadete kombinatsiooniga, mida niiduk vajab, et mõlemad ristuvad läbimised õigesti maha panna — kontrollitud päris masinal. Kui Malelaud ei tundunud sul varem kunagi toimivat, siis see on põhjus.

### Selle nägemine, mida ristsuunaline läbimine kattis *(v1.47)*

Ristniitmine niidab sama tsooni **kaks korda, kahes suunas**. Mõlemat värviti varem sama rohelisega, seega ei olnud võimalik öelda, kas teine läbimine oli mõne riba vahele jätnud.

Ristsuunaline läbimine värvitakse nüüd **oma värviga** — vaikimisi oranž — esimese peale. Kõikjal, kuhu ta pole veel jõudnud, näitab all endiselt niidetuna, nii et vahelejäämine paistab silma, kuni sellega on veel mõtet midagi ette võtta.

Nii värv kui ka **see, kui läbipaistev ta on** asuvad otse ruudu **Ristniitmine** kõrval, siin ja mitmekordse niitmise paneelis. See on üks seade: muuda seda ühes kohas ja teine järgib. Keera läbipaistvus alla, et näha esimest läbimist läbi teise ja neid võrrelda.

Mõlemad värvid jäävad pärast niitmist kaardile — üle lõpetatud niitmise, tühistatud niitmise ja laadimisjaama naasmise. Uue niitmise alustamine tühjendab värvi **ainult nende tsoonide osas, mida see niitmine tegelikult niidab**; kõik muu jääb nii, nagu jätsid. 🗑️ nupp tühjendab endiselt selle niiduki jaoks kõik.

> **Parandatud versioonis v1.47.1:** versioonis v1.47.0 võis see värv ilmuda niitmisel, mis **ei olnud** ristniitmine —
> kaart värvis niiduki niites roheliseks ja värvis seejärel masina taga osa sellest oranžiks. See
> käsitles tavalist läbimise piiri (sisemuselt servaringidele või järgmisele tsoonile
> liikumist) kui ristsuunalise läbimise algust. Ristsuunalist värvi kasutatakse nüüd ainult seal, kus tsoon on
> päriselt ristniitmisele seatud. Kui sul on sellest oranžit, tühjeneb see uuendamisel ise — sinu
> kaetust see ei mõjuta.

---

## ⧉ Mitmekordne (järelejõudmise) niitmine 🧰

Kõrge või kinnikasvanud muru jaoks — niida samu tsoone ühe käiguga mitu korda, lastes muru järk-järgult alla, selle asemel et see paljaks niita. Täielik kirjeldus **[Ülevaate vahelehe](Overview-Tab-et)** lehel.

**Iga läbimine kannab oma kolme seadet:**

| Läbimise kohta | |
|---|---|
| **Lõikekõrgus** | kui madalale see läbimine läheb |
| **Niitmiskiirus** | aeglasem niidab tihedas murus paremini ja on teramootorile õrnem |
| **Terade kiirus** | Eco / Standard / Power / Turbo selle läbimise jaoks |
| **Radade vahe** | kui kaugele see läbimine oma read paneb (25/30/35 cm) — sõida alguses laiemalt, et põhimass ära koristada, ja lõpus tihedamalt |

Nii saab kaheläbimiseline käik roomata läbi esimese läbimise Turbo peal ja 4 tolli kõrgusel ning seejärel lõpetada kiiremini ja vaiksemalt 2 tolli peal. Sinu tavaseaded pannakse käigu lõppedes automaatselt tagasi.

**Ühest laadimisest suuremad tsoonid toimivad.** Kui aku saab poole läbimise pealt tühjaks, sõidab niiduk laadimisjaama, laeb end täis ja lõpetab selle läbimise ise (tema automaatse laadimise ja jätkamise käitumine) — käik jääb ootele ja järgmine läbimine saadetakse alles siis, kui praegune läbimine päriselt lõpeb. Ülevaade näitab „Läbimine 1/2 ootel — laeb“, kuni ta ootab. Kui automaatne laadimine ja jätkamine on niidukil väljas, ootab käik laadimisjaamas, kuni jätkad lõpetamata läbimist ise.

### Läbimise ristniitmine

Määra see **mitmekordse niitmise paneelis endas**, jaotise Perimeeter (serv) all — märgi **Lisa ristniitmise (malelaua) läbimine** ja vali:

- **Ainult viimane läbimine** — tavaline valik. Tavalised läbimised toovad muru alla; viimistlusläbimine on ristniidetud sinu lõppkõrgusel.
- **Ainult esimene läbimine**
- **Iga läbimine**

Ristsuunaline nurk seatakse sealsamas ka. Ristniitmise läbimine lülitatakse automaatselt **Optimeeritud** niitmisnurgale, sest malelaua muster vajab seda sellel niidukil — fikseeritud nurk paneb ta niitma ühe läbimise ja sõitma laadimisjaama. Sinu tavamuster taastatakse, kui käik lõpeb.

**Tavaläbimise niitmisnurk** laseb mitte-ristuvatel läbimistel kasutada fikseeritud nurka isegi ajal, mil ristniidad, ja **Niida iga läbimine erineva nurga all** hajutab läbimised laiali *sinu* nurgast (mitte 0°-st). See ruut on kättesaamatu ainult siis, kui pole millestki pöörata — Optimeeritud nurk ilma ristniitmise läbimiseta.

## 🔄 Reguleeri niitmisnurga nihet — ära kunagi tee samu ribasid kaks korda 🧰

**Mitmekordse niitmise** kõrval Kaardi vahekaardil on **Reguleeri niitmisnurga nihet**. Lülita see sisse ja niiduk
**nihutab oma niitmisnurka pärast iga lõpetatud niitmist veidi**, nii et ta ei niida kunagi samas suunas
kaks korda järjest — tulemus ühtlustub ja roobaste teke on vähem tõenäoline.

See toimib **tsoonipõhiselt, täpselt nagu iga teine niitmise seade**: **vali tsoonid** kaardil, et määrata see
ainult neile tsoonidele, või **ära vali midagi**, et määrata **vaikeväärtus kõigile teistele tsoonidele**. Tsoon, mille
oled kohandanud, võidab alati vaikeväärtuse.

- **Pööra igal niitmisel** — mitu kraadi iga niitmist nihutada (**1–179°**). Nurk keerdub 180° juures ümber.
- **Optimeerituks** määratud tsoon pöördub suunast, mille niiduk valiks, nii et isegi automaatse nurgaga
  tsoonid varieeruvad.
- **Malelaua** ja **Kohanduva siksaki** tsoonid jäetakse puutumata — need mustrid valivad ise oma
  suuna.
- **Lähtesta pööre** taastab iga mõjutatud tsooni tema algsesse nurka; seejärel pööre jätkub sealt edasi.

See töötab Mitmekordse niitmise (järelejõudmine) **asemel**, mitte selle kõrval. **[Ajastajal](Calendar-and-Scheduling-et)**
on sama mõte korduvate niitmiste jaoks: **Pööra niitmisnurka igal korral** laseb nüüd valida pöörde
korra kohta (1–179°) fikseeritud 30° asemel.

## Praktilised retseptid

**„Mu muru kasvas mul üle pea.“**
Mitmekordne niitmine, 3 läbimist, kõrgused astmeliselt alla (nt kõrge → keskmine → sinu tavakõrgus), märgi *Niida iga läbimine erineva nurga all*, Perimeeter = *Ainult viimane läbimine*.

**"Tahan ribasid, mis ei kuluta murusse mustrit."**
Lülita Kaardi vahekaardil sisse **Reguleeri niitmisnurga nihet** ja vali, mitu kraadi iga niitmist nihutada; või
ajastatud niitmiste jaoks kasuta **[ajastaja](Calendar-and-Scheduling-et)** valikut **Pööra niitmisnurka igal korral**
soovitud pöördega.

**„Üks tsoon on karm ja teine on uhkeeksemplar.“**
Vali karm tsoon → sea kõrgem lõikekõrgus, Power tera, laiem vahe → Salvesta. Ära vali midagi → sea oma tavaseaded globaalseks vaikeväärtuseks → Salvesta (küsimisel vali **Jäta kohandatud**). Mõlemad tsoonid niidetakse ühe käiguga, kumbki oma seadetega.

**„See niidab servas paljaks.“**
Proovi **Serva järgimine: Nihe** ja vähem servaringe ning kontrolli lõikekõrgust just selles tsoonis.

**„Malelaua ilme ei paista.“**
Muster = **Malelaud** ja sea **ristniitmise nurk** selgelt erinevaks põhilisest niitmisnurgast (45–90° vahe loeb kõige paremini).


## Eelvaadetes paistab muster, mida sa kunagi ei valinud?

Niiduk hoiab oma seadeid, kuni miski need üle kirjutab — nii et ristniitmine, mille seadsid ammu (Toolkitis või ametlikus rakenduses), võib olla niidukile endiselt SALVESTATUD, kuigi miski Toolkitis seda ei vali. Alates v1.51.1 näitavad eelvaated ja mustrikast seda salvestatud olekut ausalt. Selle tühjendamiseks: tühista kõigi tsoonide valik, ava Lõikeparameetrid, vali **Siksak**, **Salvesta** — niiduk kirjutatakse üle ja iga eelvaade läheb puhtaks, jäädavalt.
