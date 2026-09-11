🌐 [🇬🇧 English](Calendar-and-Scheduling) · [🇳🇱 Nederlands](Calendar-and-Scheduling-nl) · [🇩🇪 Deutsch](Calendar-and-Scheduling-de) · [🇫🇷 Français](Calendar-and-Scheduling-fr) · [🇪🇸 Español](Calendar-and-Scheduling-es) · [🇩🇰 Dansk](Calendar-and-Scheduling-da) · [🇫🇮 Suomi](Calendar-and-Scheduling-fi) · [🇸🇪 Svenska](Calendar-and-Scheduling-sv) · [🇨🇿 Čeština](Calendar-and-Scheduling-cs) · [🇸🇰 Slovenčina](Calendar-and-Scheduling-sk) · [🇭🇺 Magyar](Calendar-and-Scheduling-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Calendar-and-Scheduling-lv) · [🇱🇹 Lietuvių](Calendar-and-Scheduling-lt) · [🇮🇹 Italiano](Calendar-and-Scheduling-it) · [🇵🇹 Português](Calendar-and-Scheduling-pt)

# 🗓️ Kalender ja ajastamine

Vaheleht, mida ametlikul rakendusel ei ole: päris niitmisajaloo kalender, värskuskaart, mis ütleb
sulle, mis on niitmiseks valmis, ning ajakava reeglitega, mida niiduk ise teha ei oska.

> ### 🖥️ Ajakavad käivituvad *sinu arvutist*
> Neid täpsemaid reegleid — sama päeva järjestamine, paaris-/paaritud päevad, tööpõhised seaded, mitme kaardi niitmine,
> nurga pööramine — niidukil ei ole, nii et Toolkit käivitab iga niitmise õigel ajal
> masinast, kuhu see on paigaldatud. **Veebilehte ei pea lahti hoidma**, kuid
> programm peab töötama. Kui Toolkit on väljas (või arvuti magab) määratud
> ajal, see niitmine ei käivitu. Windowsis ja Linuxis seavad paigaldajad selle üles
> pidevalt töötava taustateenusena; Docker ja Home Assistant tegelevad sellega konteinerit käitades.

## Niitmisajaloo kalender 🧰

**Päev / Nädal / Kuu** kalender sinu **lõpetatud niitmistest**, tõmmatud sinu Lymow konto
pärisniitmisajaloost — samad andmed, mida kasutab ametlik rakendus.

Iga päev näitab, millised tsoonid niideti. Puuduta ühte, et näha:

- **lõpetatuse %**, **pindala**, **tööaeg** ja **kasutatud aku**
- **pisipilt täpsest teest, mida niiduk sõitis**, kus igal tsoonil on peal selle päris **niitmisnurk**

**Kõike jälgitakse tsoonipõhiselt.** Iga niitmises osalenud tsoon saab oma rohelise/oranži/punase
värskusvärvi — päevade arv sellest, kui *seda* tsooni viimati niideti, tänase seisuga — ja kirje
üldvärv järgib selle **kõige rohkem üle aja läinud tsooni**. Nii võib eelmisel nädalal niidetud
niitmises paista eile uuesti niidetud tsoon rohelisena.

Niitmised on märgistatud **Lõpetatud** või **Katkestatud**, ja **värskuse ja ajaloo arvestusse
lähevad ainult tõeliselt lõpetatud niitmised**.

## 🌱 Värskuse ülekate

Kaardil värvib lüliti **Värskus** iga tsooni selle järgi, **kui kaua on möödas sellest, kui seda
viimati täielikult niideti**:

- 🟢 **roheline** — hiljuti niidetud
- 🟠 **oranž** — hakkab niitmiseks valmima
- 🔴 **punane** — üle aja läinud või kunagi tegemata

Sina määrad päevade lävendid. See on kiireim viis näha, mida on järgmisena vaja niita. Vii kursor
tsooni kohale, et näha 🗓 **„Viimati niidetud“** kuupäeva.

Lülita sisse **Täpsem**, et võtta arvesse **kõik sinu konto niidukid**, nii et jagatud tsooni puhul
loeb see, milline niiduk seda viimati niitis.

> **See ei oleta kunagi.** Värskus arvestab ainult tsoone, mille **lõpetatud** niitmine tegelikult
> niitmisena teatas. Niitmine, mis ei teatanud ühtegi tsooni, ei värvi *midagi* — Toolkit ei
> eelda, et „ilmselt tegi kõik ära“. Just seepärast võib tsoon jääda punaseks seni, kuni mõni niitmine
> selle tõesti katab.

Sinu sees/väljas valik jäetakse meelde ja kontrollitakse iga kord üle, kui ühendud või niidukit vahetad.

> ### ⏳ Miks esimene laadimine võtab hetke
> Kalender ja Värskus ei ole võltsitud — need loevad sinu **päris niitmisajalugu Lymow
> pilvest**, lehekülg lehekülje haaval, pluss iga niitmise tööpõhise detaili. Toolkit teeb selle nii kiireks
> kui suudab (üks taaskasutatud ühendus, vahemällu salvestamine, paralleelne laadimine) ja **soojendab mõlemat kohe, kui
> ühendud**, nii et need on tavaliselt valmis enne, kui sa need avad. Äsja lõppenud niitmine ilmub kohe
> kohale. Kuid esimesel avamisel või aeglase internetiühenduse korral oota lühikest laadimisringi. Toolkiti
> töös hoidmine hoiab selle soojana.

## 📅 Ajastaja

Alusta valikust **Ajasta niitmine** kas Ülevaate või Kalendri vahelehel.

### Kordamisreeglid

- **Üks kord**, **iganädalane** või **paaris-/paaritud päevad**.
- **Mitu niitmist samal päeval**, mis käivad **üksteise järel** — järgmine algab, kui eelmine
  lõpeb. (Niitmise pikkust ei ole ette teada, nii et ahelasse sidumine on ainus viis seda õigesti teha.)

### Tööpõhised seaded

Igal ajastatud tööl võib olla oma lõikekõrgus, niitmiskiirus, terade kiirus, muster, radade vahe,
servaringid ja suund, takistuste ja koridori seaded, niitmisnurk ja malelaua seaded — või see võib
lihtsalt kasutada sinu salvestatud seadeid. Vaata
**[Lõikeseaded lahti seletatuna](Cutting-Settings-Explained-et)**.

> ⚠️ **Kontrolli terade kiirust ajakavades, mis on tehtud enne v1.45.2.** Terade kiiruse loend oli siin
> vanemal numeratsioonil, nii et **Power** valimine ajastas tegelikult **Eco** ja **Turbo** ajastas
> **Standard**. See on parandatud — kuid vana loendiga salvestatud ajakava ei saa õigest eristada,
> nii et see näib Eco või Standard, kuni avad töö ja valid kiiruse uuesti.

### Toredad pisiasjad

- **Pööra niitmisnurka igal korral** enda valitud võrra (1–179°, oli fikseeritud 30°), nii et see
  ei tee iga kord täpselt samu ribasid — parem murule ja vähem märgatav kulumine.
- **Ajasta üle mitme kaardi** ühes töös.
- **Jäta vahele** üksik kord või **Kustuta** terve seeria.
- Käiva ajastatud niitmise saab **turvaliselt peatada** — see sõidab enne laadimisjaama, kui see on
  õige samm.

### See teab ka sinu ametliku rakenduse ajakavadest

Toolkit **loeb ajakavad, mille tegid ametlikus Lymow rakenduses**, näitab neid kalendris,
**hoiatab sind, kui mõni kattub Toolkiti niitmisega**, ja saab ametliku rakenduse ajakava sinu eest
**kustutada**. See väldib klassikalist probleemi, kus kaks ajastajat sama niiduki pärast kraaklevad.

## 🔁 Niida uuesti

Kalendri mis tahes niitmise juures kas käivitab **Niida uuesti** need samad tsoonid **kohe uuesti**
või avab ajastaja, mis on **eeltäidetud** selle niitmise tsoonide ja seadetega.

## Ajakavade tõrkeotsing

**Ajastatud niitmine ei käivitunud.** Tõenäosuse järjekorras:

1. **Toolkit ei töötanud** sel ajal — arvuti väljas, magab, teenus peatatud või konteiner maas.
   See on kaugelt kõige sagedasem põhjus.
2. **Ajavöönd.** Ajakavad käivituvad oma **kohaliku** aja järgi, mis on seatud jaotises
   **Seaded → Ajavöönd** — alates v1.45.0 oma eraldi jaotis, ja seda tasub kõigepealt kontrollida.
   See vöönd otsustab ka, **millise päeva** alla iga niitmine sellel kalendril paigutatakse; enne
   v1.45.0 kasutas see brauseri vööndit, nii et hilisõhtune niitmine võis ilmuda vale päeva alla.
3. **Niiduk ei saanud käivituda** — laadimisjaamas rikkega, tühi aku või „niida vihmaga“ välja
   lülitatud vihma ajal. Kontrolli **Sündmuste logi** vahelehel **[Täpsemad andmed](Advanced-Data-Tab-et)**.
4. **Eelmine sama päeva töö ei olnud lõppenud** — ahelasse seotud tööd ootavad eelnevat.
5. **Ühenduse konkurents** — kui ametlik rakendus või teine Toolkiti paigaldus hoidis sinu konto
   ainsat lubatud ühendust. Vaata **[Tõrkeotsing](Troubleshooting-et)**.

**Sündmuste logi** salvestab, mis juhtus, lihtsas keeles, ja see on õige koht, kust kõigepealt vaadata.
