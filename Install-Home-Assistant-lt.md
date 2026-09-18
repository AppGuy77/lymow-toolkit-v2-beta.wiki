🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt)

# Home Assistant programos (priedo) diegimas

Visas Toolkit valdymo skydelis, veikiantis kaip Home Assistant programa. Tai puiki vieta jam:
Home Assistant veikia nuolat, todėl tvarkaraštis, saugos apsaugos ir istorijos įrašymas
veikia visą parą.

> **Jums reikia Home Assistant OS arba Supervised.** Programų (priedų) nėra **HA Container**
> ir **HA Core** versijose — jose vietoj to naudokite **[Docker](Install-Docker-lt)** paketą. Tai ta pati
> programa.

> ### 📛 „Add-ons“ dabar vadinasi „Apps“
> Home Assistant **2026.2** (2026 m. vasaris) visoje sąsajoje pervadino **Add-ons** į **Apps**.
> Jų veikimas nepasikeitė — tik pavadinimai. Šiame puslapyje naudojami nauji
> pavadinimai, o senieji nurodyti skliaustuose. Jei jūsų Home Assistant senesnis nei 2026.2, ten, kur žemiau matote
> **Apps** ir **App Store**, ieškokite **Add-ons** ir **Add-on Store**.


> **🧪 v2 Beta:** priedų parduotuvėje pridėkite beta saugyklą `https://github.com/AppGuy77/lymow-toolkit-v2-beta` ir
> įdiekite **Lymow Toolkit v2 Beta**. Home Assistant ją laiko antru priedu su savo duomenimis: prisijunkite iš naujo
> jame ir **sustabdykite v1 priedą, kol veikia beta** (abu naudoja pagrindinio kompiuterio tinklą 8787 prievade). Norėdami grįžti,
> sustabdykite beta priedą ir paleiskite v1 – jo duomenys nebuvo paliesti.

## 1. Pridėkite saugyklą

1. Home Assistant sistemoje eikite į **Settings → Apps**, tada pasirinkite **Install app**.
   *(Iki 2026.2: **Settings → Add-ons → Add-on Store**.)*
2. Atidarykite **⋮** meniu (viršuje dešinėje) → **Repositories**.
3. Įklijuokite šį URL ir spustelėkite **Add**:

   ```
   https://github.com/AppGuy77/lymow-toolkit-v2-beta
   ```

**Trumpesnis kelias:** [**atidarykite programų parduotuvę savo Home Assistant sistemoje**](https://my.home-assistant.io/redirect/supervisor_store/)
— ši nuoroda pati nustato jūsų sistemos adresą, todėl nieko rašyti nereikia. Ji
taip pat veikia ir tada, kai Home Assistant ką nors perkelia — būtent taip nutiko
2026.2 versijoje. Tada tęskite nuo 2 žingsnio aukščiau.

## 2. Įdiekite

Parduotuvės sąraše raskite **Lymow Toolkit** — jei iš karto nematote, atnaujinkite puslapį —
ir spustelėkite **Install**.

Programa **atsisiunčiama jau paruošta jūsų įrenginiui** (nuo v2.1.7 ji nebekuriama pačiame įrenginyje), todėl
pirmasis diegimas su geru ryšiu trunka minutę ar dvi. Home Assistant per kiekvieną atnaujinimą pašalina
ankstesnės versijos atvaizdą. Palaikomos architektūros: `amd64`, `aarch64`, `armv7`.

## 3. Paleiskite ir atidarykite

Spustelėkite **Start**, tada **Open Web UI** ir prisijunkite su savo Lymow paskyra.

**„Prisijungti su „Google““** ir **„Prisijungti su Apple“** čia veikia be jokių papildomų nustatymų — tiesiai valdymo skydelyje
atsidaro vietinė naršyklė (tam programoje yra Chromium), joje prisijungiate prie Google arba Apple, ir
viskas užbaigiama savaime. Nieko kopijuoti nereikia. Jungdamiesi su Apple naudokite savo Apple paskyros el. pašto adresą ir
slaptažodį bei 6 skaitmenų kodą. Tada žr. **[Pirmasis paleidimas ir prisijungimas](First-Run-and-Sign-In-lt)**.

> **Silpnoje Home Assistant sistemoje** (senesniame Raspberry Pi, mažoje virtualioje mašinoje) Google arba Apple prisijungimas
> gali būti **lėtas ar sudėtingas** — įrenginyje paleidžiama tikra naršyklė, o ribota atmintis ar lėtas diskas
> gali ją stabdyti. Kompiuteris, Mac ar greitesnė mašina su tuo susidoroja lengvai. Jei Google prisijungimas
> mažame įrenginyje neatsidaro, **prisijunkite el. paštu ir slaptažodžiu** — tam nereikia jokios
> naršyklės.

> **Pirmasis nustatymas atnaujinus į v1.50.0** (laida, kuri pridėjo šoninės juostos skydelį): jei
> skydelis ar jūsų vejapjovės objektai iškart po atnaujinimo atrodo netinkamai, atidarykite Toolkit **Home
> Assistant** sąranką, pasirinkite **Clear Data**, tada vėl **Nustatyti Home Assistant** — ir **prireikus pakartokite tai
> kelis kartus**, kol viskas atsidarys tvarkingai. Tai vienkartinis nusistovėjimas po ingress
> pakeitimo, o ne jūsų vejapjovės gedimas.

## Vertos žinoti pastabos

- **Du keliai į vidų, abu veikia.** Nuo **v1.50.0** Toolkit rodomas Home Assistant šoninėje juostoje
  (ingress): spustelėkite jį, ir jis atsidarys HA viduje, naudodamas jūsų Home Assistant prisijungimą — jokio prievado, jokio antro
  slaptažodžio, ir tai veikia per Nabu Casa nuotolinę prieigą. Toliau nurodytas tiesioginis adresas veikia
  lygiai kaip anksčiau, ir jo vis dar reikia vienam dalykui: telefono QR nuorodai (telefonas, kuris ją nuskaito,
  nėra Home Assistant viduje). Senasis atskiras kameros objektas nuo v1.50.2 nebenaudojamas — tiesioginė
  kamera yra Toolkit skydelyje, o atnaujinimas senąjį objektą pašalina už jus.

- **Prievadas 8787.** Programa veikia paties Home Assistant kompiuterio tinkle, todėl bet kas jūsų
  vietiniame tinkle gali tiesiogiai pasiekti `http://<home-assistant-ip>:8787` — būtent dėl to prieiga iš telefono
  veikia iš karto. Prievadą galite pakeisti programos kortelėje **Configuration**. WiFi kameros vaizdas
  Windows kompiuteriui, naršančiam paprastame `http://` puslapyje, tuo pačiu tinklu keliauja **8788**
  prievadu (UDP + TCP); Home Assistant OS nieko atidaryti nereikia.
- **Palikite paleistą.** *Start on boot* įjungta pagal numatymą. Suplanuoti pjovimai ir automatinis atkūrimas
  po gedimų vykdomi iš programos, todėl jai sustojus jie nevyksta.
- **Jūsų duomenys išsaugomi.** Prisijungimas, nustatymai ir žemėlapio atsarginės kopijos laikomos programos nuolatiniame
  duomenų aplanke ir išlieka po kiekvieno atnaujinimo ar perkūrimo.
- **Norite ir objektų?** Ši programa yra Toolkit valdymo skydelis. Toolkit gali *taip pat* paskelbti jūsų
  vejapjovę Home Assistant sistemoje kaip įrenginį su maždaug 70 objektų ir mygtukų ir sukurti
  jums valdymo skydelį — žr. **[Jūsų vejapjovė Home Assistant sistemoje](Home-Assistant-Entities-lt)**. Tai
  veikia nesvarbu, ar Toolkit veikia kaip ši programa, ar bet kurioje kitoje mašinoje.
  **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** yra dar vienas kelias prie
  objektų; visi jie gali veikti kartu, su viena išlyga žemiau.

> ### ⚠️ Vienas ryšys vienai Lymow paskyrai
> Lymow debesis leidžia **vieną ryšį vienai paskyrai**. Jei oficiali telefono programėlė, antras
> Toolkit egzempliorius (tarkime, NAS *ir* ši programa) arba kita integracija prisijungę tuo
> pačiu metu, jie paeiliui išmeta vienas kitą iš ryšio. Toolkit tai aptinka ir aiškiai pasako
> antraštėje („šią paskyrą naudoja kita programa“), užuot kovojęs dėl
> ryšio — bet sprendimas yra naudoti **vieną** Toolkit ir uždaryti oficialią programėlę, kai jos
> nenaudojate. Žr. **[Trikčių šalinimas](Troubleshooting-lt)**.

## Automatiniai atnaujinimai

Kai išleidžiama nauja versija, Home Assistant priedo puslapyje rodo mygtuką **Update**, o
Toolkit savo antraštėje rodo ⚠️.

Kad atnaujinimai vyktų nieko nespaudžiant, priedo puslapyje įjunkite **Auto update**. Šalia esantis **Watchdog**
iš naujo paleidžia priedą, jei jis kada nors sustoja — verta įjungti, kai stebima vejapjovė.

Priedų atnaujinimai priklauso Supervisor, kuris jau moka juos saugiai atlikti, todėl Toolkit
čia nebando atsinaujinti pats.

## Atnaujinimas

Kai išleidžiama nauja Toolkit versija, Home Assistant programos puslapyje rodo mygtuką **Update**.
Spustelėkite jį — jūsų prisijungimas, nustatymai ir atsarginės kopijos išsaugomi.

## Pašalinimas

Programos puslapis → **Uninstall**. Tai pašalina programą ir jos duomenis. Kad nebebūtų sekama ir
saugykla: **⋮ → Repositories** → pašalinkite URL.

## Problemų?

- **Toolkit nerodomas parduotuvėje** → atnaujinkite puslapį, tada iš naujo įkelkite naršyklę. Patikrinkite,
  ar saugyklos URL pridėtas tiksliai taip, kaip nurodyta aukščiau.
- **Diegimas arba atnaujinimas nepavyksta atsisiunčiant** → įprasta priežastis – lėtas arba nutrūkęs ryšys.
  Bandykite dar kartą ir tikrąją klaidą rasite programos žurnale.
- **Tikrinti atnaujinimus nieko nerodo, o paties Home Assistant puslapiai Saugykla ar Žurnalai neatsidaro**
  → Home Assistant diskas greičiausiai pilnas: kai laisva mažiau nei 2 GB, Home Assistant atsisako atnaujinti
  priedus. Atidarykite Toolkit ir pažiūrėkite **Išplėstiniai duomenys → Toolkit kompiuteris** – ten matoma laisva
  vieta tame diske. Versijos iki v2.1.7 po kiekvieno atnaujinimo palikdavo po vieną atvaizdą; vieną kartą
  atlaisvinkite juos iš Home Assistant konsolės (`login`, tada `docker image prune -a -f`) ir paleiskite Home
  Assistant iš naujo.
- **Web UI neatsidaro** → įsitikinkite, kad programa yra **Started**, tada patikrinkite jos kortelę **Log**.

Daugiau — **[Trikčių šalinimas](Troubleshooting-lt)**.
