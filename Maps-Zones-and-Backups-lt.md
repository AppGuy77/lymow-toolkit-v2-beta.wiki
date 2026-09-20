🌐 [🇬🇧 English](Maps-Zones-and-Backups) · [🇳🇱 Nederlands](Maps-Zones-and-Backups-nl) · [🇩🇪 Deutsch](Maps-Zones-and-Backups-de) · [🇫🇷 Français](Maps-Zones-and-Backups-fr) · [🇪🇸 Español](Maps-Zones-and-Backups-es) · [🇩🇰 Dansk](Maps-Zones-and-Backups-da) · [🇫🇮 Suomi](Maps-Zones-and-Backups-fi) · [🇸🇪 Svenska](Maps-Zones-and-Backups-sv) · [🇨🇿 Čeština](Maps-Zones-and-Backups-cs) · [🇸🇰 Slovenčina](Maps-Zones-and-Backups-sk) · [🇭🇺 Magyar](Maps-Zones-and-Backups-hu) · [🇪🇪 Eesti](Maps-Zones-and-Backups-et) · [🇱🇻 Latviešu](Maps-Zones-and-Backups-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Maps-Zones-and-Backups-it) · [🇵🇹 Português](Maps-Zones-and-Backups-pt)

# Žemėlapiai, zonos ir atsarginės kopijos

Jūsų žemėlapis — zonos, koridoriai, draudžiamos zonos, stotelė ir RTK bazė — saugomas vejapjovėje ir jūsų Lymow paskyroje. Toolkit skaito jį tiesiogiai, tiksliai nupiešia ir suteikia atsarginių kopijų kūrimo bei atkūrimo įrankius, kurių oficiali programėlė neturi.

> **Toolkit nekuria ir neredaguoja žemėlapio geometrijos.** Zonų piešimas, jų skaidymas ir sujungimas
> bei draudžiamų zonų nustatymas vis dar atliekami oficialioje Lymow programėlėje (tai Bluetooth
> žemėlapio sudarymo darbas). Toolkit prideda viską *aplink* žemėlapį: pavadinimus, atsargines kopijas,
> atkūrimą, kopijavimą tarp vejapjovių ir pjovimą per kelis žemėlapius.

## Zonų pasirinkimas ir pjovimas ✅

Palieskite zonas žemėlapyje, kad jas pasirinktumėte, tada naudokite slankųjį mygtuką **Pjauti**.

**Jokių dirbtinių apribojimų.** Toolkit leidžia pasirinkti ir pjauti **bet kurią** zoną — įskaitant zonas iš daugiau nei vieno žemėlapio ir ką tik oficialioje programėlėje sujungtas zonas, kurios dar neturi pavadinimo. Zonos niekada nebūna pilkos kaip „nepasiekiamos“. Zoną galima pjauti visada, kai ją įjungusi pati **vejapjovė** — pagal tą pačią taisyklę kaip oficiali programėlė. Jei vejapjovė tikrai kur nors negali pasiekti, *ji pati* praneša „Zone not reachable“ — tai nustato Lymow programinė aparatinė įranga, o ne Toolkit.

**Jūsų pasirinkimas išlieka uždarius programą.** Nuo v1.46.2, jei pasirenkate zonas, pradedate pjovimą ir tada uždarote Toolkit, iš naujo jį atidarę atgausite pasirinktas zonas **su jų pjovimo tvarkos numeriais** tol, kol pjovimas vyksta. Atkuriamos tik zonos, esančios šiuo metu įkeltame žemėlapyje, o iš oficialios programėlės pradėtas pjovimas atkuriamas iš pačios vejapjovės zonų sąrašo. Pasibaigus pjovimui niekas neatkuriama — baigta užduotis niekada iš naujo nenupiešia savo pasirinkimo.

## Zonos pervadinimas ✅ — Bluetooth nereikia

Pasirinkite **vieną** zoną ir spauskite **Pervadinti…**. Pavadinimas siunčiamas vejapjovei per debesį — tuo pačiu kanalu, kurį naudoja oficiali programėlė — ir tada Toolkit **nuskaito žemėlapį atgal** bei patvirtina, kad naujas pavadinimas iš tikrųjų pritaikytas, prieš pranešdamas, kad pavyko.

Tai ypač patogu ką tik sujungtai zonai, kuri dar neturi pavadinimo, kad vėliau ją būtų lengva pasirinkti. Pervadinimas matomas ir oficialioje programėlėje.

## 🧩 Naudoti kelis žemėlapius — pjauti per kelis žemėlapius 🧰

Vejapjovė vienu metu laiko **vieną aktyvų žemėlapį**, todėl oficiali programėlė iš viso negali pjauti per kelis žemėlapius. Toolkit tai apeina:

1. Įjunkite **Naudoti kelis žemėlapius** ir uždėkite kito išsaugoto žemėlapio zonas ant dabartinio.
2. Palieskite zonas **abiejuose** žemėlapiuose ta tvarka, kuria norite jas pjauti.
3. Pradėkite pjovimą — jis vykdomas kaip **viena užduotis**.

Užkulisiuose Toolkit sugrupuoja zonas pagal žemėlapį ir išrikiuoja jas iš eilės: grįžta į stotelę (visiems žemėlapiams bendrą saugią vietą), perjungia aktyvų žemėlapį, nupjauna tą grupę ir pereina prie kitos.

> **Reikalavimas:** abu žemėlapiai turi naudoti **tą pačią stotelę**. Jie gali naudoti **skirtingas RTK bazes**
> *(v2.6-beta)*: kiekviename išsaugotame žemėlapyje įrašyta bazė, su kuria jis buvo sukurtas, o kai pjovimas persijungia į žemėlapį,
> sukurtą su kita baze, Toolkit susieja vejapjovę su ta baze, laukia, kol vejapjovė tai patvirtins,
> tada prieš pjovimą laukia RTK ryšio. Jei vejapjovė susiejimą atmeta, pjovimas sustabdomas ir
> nurodoma priežastis. Didelę valdą su keliomis bazėmis galima nupjauti per vieną pjovimą.

Kadangi tai valdo Toolkit, jis turi veikti viso pjovimo metu. Jei reikia sustabdyti įpusėjus, yra valdiklis **Nutraukti**.

## 💾 Žemėlapio atsarginės kopijos ✅

Skiltyje **[Nustatymai](Settings-Tab-lt)** → Žemėlapiai:

| Veiksmas | Ką atlieka |
|---|---|
| **Kurti dabartinio žemėlapio kopiją** | Išsaugo vejapjovės dabartinio žemėlapio kopiją |
| **Pavadinti kopiją** | Suteikite prasmingą pavadinimą — „Pavasaris, prieš sujungimą“ |
| **Atkurti** | Įrašo išsaugotą žemėlapį atgal į vejapjovę — ir susieja RTK bazę, su kuria jis buvo sukurtas, jei ji skiriasi nuo dabar susietos |
| **Kopijuoti tarp vejapjovių** | Perkelia žemėlapį į kitą vejapjovę, naudojančią tą pačią RTK bazę |

Taip pat galite pasirinkti, kurį **kanalą** atsarginė kopija naudos atkuriant.

### Kada kurti atsarginę kopiją

- **Prieš iš naujo sudarydami žemėlapį ar sujungdami zonas** oficialioje programėlėje. Žemėlapio klaidas skausminga taisyti, o atsarginė kopija užtrunka kelias sekundes.
- **Prieš programinės aparatinės įrangos atnaujinimą.**
- **Prieš pašalindami Toolkit**, jei norite pasilikti kopijas (žr.
  **[Pašalinimas](Uninstalling-lt)**).
- Kartkartėmis, tiesiog šiaip. Jūsų žemėlapis atspindi realias valandas, praleistas vaikštant palei ribą.

### Atkūrimas

Atkūrimas pakeičia vejapjovės dabartinį žemėlapį. Tai darant vejapjovė turėtų būti **neveikli ir stotelėje**. Po atkūrimo, prieš pradėdami pjovimą, leiskite Toolkit iš naujo nuskaityti žemėlapį — pamatysite, kaip zonos perpiešiamos.

Prie kiekvienos sąrašo atsarginės kopijos rodoma **RTK bazė**, su kuria ji buvo sukurta, ir ar tai bazė, su kuria
vejapjovė susieta dabar *(v2.6-beta)*. Atkuriant žemėlapį, sukurtą su kita baze, ta bazė susiejama
automatiškai — ta pačia komanda, kurią siunčia Lymow programėlė, kai susiejate bazę; Toolkit laukia, kol
vejapjovė tai patvirtins, ir praneša jums rezultatą. Jei vejapjovė atsisako, ji lieka su dabartine
baze.

> ⚠️ **Žemėlapio kopijavimas į kitą vejapjovę veikia tik tada, jei abi vejapjovės naudoja tą pačią RTK bazę**, nes
> žemėlapio koordinatės nurodomos tos bazės padėties realiame pasaulyje atžvilgiu. Nukopijavus žemėlapį į vejapjovę
> su kita baze, zonos atsidurs netinkamoje vietoje.

## Kur saugomi jūsų žemėlapio duomenys ir kodėl jie jautrūs

Jūsų žemėlapis yra **jūsų sklypo GPS riba**. Toolkit laiko jį jūsų pačių kompiuteryje:

| Platforma | Vieta |
|---|---|
| Windows | `C:\ProgramData\Lymow` |
| macOS / Linux | diegimo aplanke |
| Docker | aplankas `./data` šalia `docker-compose.yml` |
| Home Assistant | priedo nuolatinių duomenų aplankas |

> 🔒 **Niekada neįklijuokite neapdorotų žemėlapio ar GPS duomenų į viešą pranešimą apie klaidą, forumo įrašą ar Facebook komentarą.**
> Tai jūsų namų vieta. Žr.
> **[Klaidų ir saugumo problemų pranešimas](Reporting-Bugs-and-Security-lt)**.

## Palydovinės nuotraukos lygiavimas 🧰

Palydovinės nuotraukos paprastai būna pasislinkusios keliomis pėdomis, todėl jūsų zonos atrodo netinkamai, net kai jos tobulos. Žemėlapyje spustelėkite **🔓 Užrakinti / lygiuoti nuotrauką**, tempkite **nuotrauką**, kol ji sutaps su jūsų tikromis zonomis, tada vėl užrakinkite.

**Jūsų zonos niekada nejuda — juda tik fono vaizdas.** Lygiavimas įsimenamas kiekvienai vejapjovei atskirai.


### 🗺️ Kelių pavadinimai palydoviniame žemėlapyje *(v1.46)*

Įjungus abu — **Palydovinis** ir **Gatvių žemėlapis** — gaunate hibridinį vaizdą: keliai ir vietovardžiai užpiešiami ant vaizdo iš oro, todėl matote veją ir vis tiek atskiriate, kuris kelias yra kuris. Išjungus palydovinį, fonu lieka Gatvių žemėlapis kaip anksčiau. Išjungus abu, gaunate paprastą foną, kuris visiškai veikia neprisijungus prie interneto.

Užrašų **🔓 nuotraukos lygiavimas** niekada nepajudina — jis paslenka *nuotrauką*, kad ji sutaptų su jūsų zonomis, o užrašai jau yra tinkamoje vietoje.


## Kelių vejapjovių sauga 🔒

Kiekvienos vejapjovės žemėlapis laikomas griežtai atskirai. **Joks žemėlapio pakeitimas ir joks pjovimas negali būti išsiųstas, kol neatkeliauja tos vejapjovės tiesioginis žemėlapis** — todėl komanda niekada negali paveikti kitos vejapjovės žemėlapio, dėl ko robotas galėtų prarasti savo poziciją.

Nuo v1.46.2 žemėlapio sritis tuo metu nebelieka tuščia. Iškart nupiešiamas jūsų **paskutinis šiai vejapjovei išsaugotas žemėlapis** su užrašu *„Rodomas jūsų paskutinis išsaugotas žemėlapis — prieš atliekant bet kokius pakeitimus laukiama vejapjovės dabartinio žemėlapio…“*, ir jis pakeičiamas, kai tik atkeliauja tiesioginis. Kiekvienas žemėlapio veiksmas iki tol lieka užrakintas, lygiai kaip anksčiau — galite žiūrėti, bet negalite nieko keisti ar pradėti pjovimo pagal žemėlapį, kurio vejapjovė nepatvirtino.

Jei šis srautas nutrūksta, Toolkit dabar **paklausia pats iš naujo**, užuot neribotą laiką likęs ties „Loading this mower's current map…“. Anksčiau ši būsena dažniausiai pasitaikydavo iškart po atnaujinimo ir jai nutraukti reikėdavo atidaryti oficialią programėlę.
