🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Diegimas „macOS“

Veikia tiek **Apple Silicon** (M serijos / A serijos), tiek **Intel** kompiuteriuose „Mac“.

## 1. Atsisiųskite ir išpakuokite

Iš **[naujausio leidimo](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
atsisiųskite **`lymow-mac-vX.Y.Z.tar.gz`** ir išpakuokite (dukart spustelėkite arba paleiskite `tar xzf`). Gausite
aplanką `lymow-mac`.

## 2. Įdiekite

Atidarykite **Terminal**, komanda `cd` pereikite į tą aplanką ir paleiskite:

```bash
sudo bash install.sh
```

### Kodėl tam reikia `sudo`

Niekas neturėtų suteikti administratoriaus teisių be priežasties, todėl štai tiksli priežastis.

„macOS“ turi privatumo funkciją **Local Network access** (prieiga prie vietinio tinklo), kuri neleidžia programoms bendrauti su kitais
jūsų tinklo įrenginiais, kol jų nepatvirtinate. Jūsų vejapjovės tiesioginė kamera yra būtent tai:
tiesioginis ryšys iš šio „Mac“ į vejapjovę jūsų „Wi-Fi“ tinkle.

„macOS“ tokio patvirtinimo *prašo* tik tam tikrų rūšių ryšiams, o kamera nėra
viena iš jų. Įdiegus kaip įprastą foninę programą, Toolkit ryšį su vejapjove
sistema atmeta dar jam neišėjus iš „Mac“ — pranešama **„No route to host“** — ir
sistemos nustatymuose nėra nieko, ką būtų galima įjungti. Tada kamera niekada neveikia tinkle, kuris
veikia puikiai.

Foninėms paslaugoms, įdiegtoms su `sudo`, šis apribojimas netaikomas. Tai ir yra visa
priežastis.

`sudo` naudojama **tik** foninei paslaugai (aplanke `/Library/LaunchDaemons`) ir
darbalaukio programai įdiegti. Niekas niekur nesiunčiama, jokia kita programinė įranga nediegiama visoje sistemoje, o
`sudo bash uninstall.sh` viską pašalina.

### Jis gali pats persikelti, ir tai daroma tyčia

Jei išpakavote aplanke **Downloads**, **Desktop** ar **Documents**, diegimo programa nusikopijuoja į
`/usr/local/lymow-toolkit` ir tęsia darbą iš ten. „macOS“ neleidžia foninėms paslaugoms
skaityti tų aplankų — net ir root teisėmis — todėl viename iš jų įdiegtas Toolkit niekada nepasileistų. Persikeldama ji
jums apie tai praneša. Po to tikrasis diegimas yra ten, o išpakuotą kopiją galima
ištrinti.

Diegimo programa taip pat atsisiunčia nedidelę kameros pagalbinę programą **go2rtc** (reikalingą tiesioginei „Wi-Fi“ kamerai) ir palaikomą
**Python** versiją, jei jūsų „Mac“ jos neturi. Daugiau niekas visoje sistemoje nediegiama.

## 3. Atidarykite

Toolkit **jau veikia** — jis pasileidžia įjungus kompiuterį ir pats pasileidžia iš naujo, jei sustoja, lygiai
kaip „Windows“ ir „Linux“ versijos.

Dukart spustelėkite **Lymow Toolkit** darbalaukyje. Jis atidaro **http://127.0.0.1:8787**, o jei paslauga
sustabdyta, pirmiausia ją paleidžia. Tada vadovaukitės
**[Pirmasis paleidimas ir prisijungimas](First-Run-and-Sign-In-lt)**.

Iš savo **iPhone / iPad** tame pačiame „Wi-Fi“ tinkle naudokite nuorodą `http://<your-Mac's-IP>:8787`, kurią
išspausdino `install.sh`, tada naudokite programėlės QR kodą → **Add to Home Screen**, kad ji liktų kaip programėlės
mygtukas. (IP adresą rasite  → System Settings → Wi-Fi → Details.) Jei „macOS“ paprašys leisti
įeinančius ryšius, spustelėkite **Allow**.

## Sustabdymas

Naudokite mygtuką **Išjungti** Toolkit programoje, šalia mygtuko „Atsijungti“. Jis pirmiausia paklausia, nes kol
Toolkit išjungtas, niekas nestebi vejapjovės — nėra įspėjimų, automatinio tęsimo, saugos automatinio pristabdymo.

Vėl paleiskite iš programos **Lymow Toolkit** darbalaukyje. Perkrovus „Mac“ jis taip pat pasileidžia
iš naujo; išjungimas jo neišjungia visam laikui.

## Prisijungimas su „Google“ arba Apple

Prisijungimas el. paštu ir slaptažodžiu tiesiog veikia. Parinktims **„Prisijungti su „Google““** ir **„Prisijungti su Apple“** reikia
naršyklės, kuri priimtų prisijungimo atsakymą, ir `install.sh` tai sutvarko už jus:

- Ji sukuria nedidelę pagalbinę programą — **„Lymow Sign-In.app“**, sukuriamą tiesiog jūsų „Mac“ diegimo
  metu — kuri priima atsakymą. Pirmą kartą naršyklė paprašo leidimo atidaryti
  **„Lymow Sign-In“**: leiskite ir pažymėkite **Always allow**, kad daugiau niekada neklaustų.
  `install.sh` išspausdina `[2b] macOS — Google/Apple sign-in handler registered`.
- Valdymo skydelio atidarymas **iš telefono ar kito kompiuterio** taip pat veikia: Toolkit
  pastebi, kad esate ne pačiame „Mac“, ir vietoj to rodo prisijungimo naršyklę tiesiog
  valdymo skydelyje.

Daugiau informacijos: **[Pirmasis paleidimas ir prisijungimas](First-Run-and-Sign-In-lt)**.

## Pasirinktinai: spustelėjama programos piktograma

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Atidarykite `.dmg` failą ir nutempkite programą į „Applications“.

## Kad veiktų nuolat

Nuo **v1.44.0** „macOS“ versija veikia kaip foninė paslauga, lygiai kaip „Windows“ ir „Linux“. Ji pasileidžia įjungus
kompiuterį, pati pasileidžia iš naujo, jei sustoja, ir jai nereikia atidaryto „Terminal“ lango. Tai svarbu,
nes **suplanuoti pjovimai ir saugos apsaugos veikia tik tol, kol Toolkit veikia**.

Iki v1.44.0 jis veikė tik tol, kol buvo atidarytas „Terminal“ langas, ir po perkrovimo
niekada nepasileisdavo, todėl stebėjimas nutrūkdavo be įspėjimo. Jei naudojate senesnę versiją, atnaujinimas tai
išsprendžia.

Kad stebėjimas nenutrūktų, „Mac“ turi likti nemiegantis. Jei jūsų kompiuteris užmiega, apsvarstykite galimybę paleisti Toolkit
visada įjungtame įrenginyje: „Raspberry Pi“, NAS ar „Home Assistant“. Žr.
**[Diegimas su „Docker“](Install-Docker-lt)** ir
**[HA programos (priedo) diegimas](Install-Home-Assistant-lt)**.

Atkreipkite dėmesį, kad Toolkit nebeturi būti tame pačiame tinkle kaip vejapjovė — viskas, išskyrus
nemokamą „Wi-Fi“ kameros kelią, veikia per debesį. Ką tai reiškia kameros duomenų naudojimui, žr. **[Nuotolinio valdymo skirtukas](Remote-Tab-lt)**.

## Reikalavimai

Tik „macOS“ ir interneto ryšys. Toolkit reikia **Python 3.10 ar naujesnės versijos** ir kameros pagalbinės programos **go2rtc**;
`install.sh` jas suranda, jei turite, ir atsisiunčia, jei neturite — niekas nediegiama
visoje sistemoje ir jūsų niekada neprašoma ko nors ieškoti patiems.

(„Apple“ pateikia Python 3.9, kuri per sena. Diegimo programa tai pastebi ir atsisiunčia palaikomą versiją
į savo aplanką, neliesdama jūsų sistemos.)

Ryšiui ne iš namų reikia nedidelės pagalbinės programos, kuri atsisiunčiama tuo pačiu būdu — fone,
o tai, ką ji padarė, įrašoma į `vendor/cloudflared/install.log`. Jei tas atsisiuntimas nebaigiamas,
Toolkit įdiegia ją pats kitą kartą pasileisdamas (v1.46.3 ir naujesnės), todėl dėl nuotolinės prieigos niekada
nereikia diegti iš naujo. Žr. **[Nuotolinė prieiga ir telefonas](Remote-Access-and-Phone-lt)**.

Labiau patinka konteineris? Vietoj to naudokite **[„Docker“](Install-Docker-lt)** atsisiuntimą.

## Atnaujinimas

Nuo v1.44.0 Toolkit praneša, kai išleidžiama nauja versija, ir gali ją įdiegti už jus —
**Nustatymai → Atnaujinimai** arba ⚠️ antraštėje. Norėdami atnaujinti rankiniu būdu, atsisiųskite naujesnį
`lymow-mac` leidimą ir dar kartą paleiskite `sudo bash install.sh`; jis išsaugo jūsų prisijungimą ir atsargines kopijas.
Žr. **[Atnaujinimas](Updating-lt)**.

## Pašalinimas

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Paleiskite iš tikrojo diegimo aplanko — `/usr/local/lymow-toolkit`, jei diegimo programa persikėlė
ten. Tai pašalina foninę paslaugą ir darbalaukio programą, taip pat failus.

Žr. **[Pašalinimas](Uninstalling-lt)**.
