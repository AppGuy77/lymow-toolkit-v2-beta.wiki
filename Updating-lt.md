🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt)

# Atnaujinimas

Nuo **v1.44.0** Toolkit praneša, kai išleista nauja versija, o „Windows“, „macOS“ ir
Linux sistemose gali ją įdiegti už jus. Docker ir Home Assistant rodo pranešimą, o atnaujinami
taip, kaip ir visada.

**Jūsų duomenys visada išsaugomi.** Prisijungimas, žemėlapio atsarginės kopijos, nustatymai, istorija, tikslumo
ir ryšio žemėlapiai bei nupjauto ploto spalvinimas išlieka po kiekvieno atnaujinimo visose platformose. Jums niekada
nereikės iš naujo prisijungti ar atkurti tvarkaraščių.

Kas pasikeitė kiekvienoje versijoje, žr. **[Versijų istorija](Release-History)**.

## Beta kanalas

Beta versija atsinaujina tik į naujesnes beta versijas iš šios saugyklos; stabilus Toolkit niekada nesiūlo beta. Norėdami palikti
beta, įdiekite stabilų Toolkit iš https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest – jūsų
duomenys išsaugomi. Home Assistant: beta yra atskiras priedas (žr. [Beta](Beta-lt)).

## Atnaujinimo pranešimas

Kai yra nauja versija, antraštėje šalia **📖** atsiranda mirksintis **⚠️**.
Spustelėkite jį, kad pamatytumėte, kas pasikeitė, tada **Atnaujinti dabar** („Windows“, „macOS“, Linux).

Pamatysite, kaip programa sustoja, įsidiegia ir vėl paleidžiama — baigus puslapis persikrauna pats. Tai trunka
maždaug minutę.

**Atnaujinimas niekada nevyksta, kol vejapjovė dirba.** Jei vejapjovė pjauna, pristabdyta, grįžta į stotelę ar
važiuoja atgal, atnaujinimas laukia, kol ji bus stotelėje arba lauks neveikli. Automatinis atnaujinimas, kuris būtų
vykęs pjovimo metu, atidedamas, o ne praleidžiamas.

## Nustatymai → Atnaujinimai

| Nustatymas | Ką jis daro |
|---|---|
| **Tikrinti, ar yra atnaujinimų** | Patikrinti dabar pat, nelaukiant kito suplanuoto tikrinimo |
| **Kaip dažnai** | Kas kelias valandas, dienas, kas savaitę, kas mėnesį — arba niekada |
| **Diegti atnaujinimus automatiškai** | Pagal numatytuosius nustatymus išjungta. Diegia jūsų pasirinktu laiku |
| **Diegti** | Paros laikas automatiniam diegimui — pasirinkite tokį, kai vejapjovė paprastai stovi stotelėje |
| **Grąžinama versija** | Grįžti prie ankstesnės versijos |

**„Diegti“ laikas naudoja jūsų [Toolkit laiko juostą](Settings-Tab-lt), o ne kompiuterio, kuriame jis veikia,
laikrodį.** Iki v1.45.0 buvo naudojamas pagrindinio kompiuterio laikrodis, todėl „3:00 AM“ NAS įrenginyje ar serveryje,
nustatytame UTC laiku, reiškė visai ką kita. Pirmiausia nustatykite laiko juostą.

Siūlomos tik tikros išleistos versijos. Bandomosios versijos (`-inc` versijos) niekada nerodomos.

## Ankstesnės versijos grąžinimas

**Nustatymai → Atnaujinimai → Grąžinama versija** įdiegia ankstesnę versiją.

**Grįžti galima tik į v1.44.0 ir naujesnes versijas.** Ankstesnėse versijose nėra atnaujinimo įrankio, todėl
grįžę į vieną iš jų neturėtumėte kaip vėl atsinaujinti, nebent iš naujo atsisiųsdami rankiniu būdu.
Pasirinkimo sąraše jų nebus.

Sąrašas tuščias, kol neturite versijos, į kurią galėtumėte grįžti — ką tik įdiegus tai normalu, ir
puslapis tai pasako, o ne slepia parinktį.

Grįžti atgal rizikingiau nei eiti pirmyn: naujesnė versija moka skaityti senesnius nustatymus, bet
senesnė versija nieko naujesnio niekada nėra mačiusi. Grįžkite atgal tik tada, jei nauja versija tikrai sukėlė
jums problemų.

## Windows

Naudokite **Atnaujinti dabar** arba atsisiųskite naujesnį **`.msi`** ir paleiskite jį. Jis įsidiegia tiesiai ant
viršaus — bet kuri versija ant bet kurios kitos — ir po savęs susitvarko. Paslauga pasileidžia iš naujo pati,
o jūsų dėklo piktograma sugrįžta.

Turite seną **`.exe`** diegimą? Pirmiausia pašalinkite jį per Nustatymai → Programos, tada įdiekite
`.msi`.

**Vieta diske.** Iki v1.46.1 kiekvienas kompiuteris, kuris kada nors atsinaujino, saugojo paskutinį naudotą diegimo
failą — apie **143 MB** kartu su diegimo žurnalu — ir niekas jo niekada nepašalindavo. Nuo v1.46.2 abu
ištrinami, kai tik atnaujinimas įsidiegia, o tai, kas jau liko jūsų kompiuteryje, išvaloma per
kitą paleidimą. Nepavykęs atnaujinimas savaitę išsaugo savo diegimo failą ir žurnalą, kad klaidą dar būtų galima
išnagrinėti. Dydis, rodomas **Programų įtraukimas ir šalinimas** lange, dabar taip pat teisingas; anksčiau jis būdavo
gerokai didesnis nei iš tikrųjų įdiegta.

## macOS

Naudokite **Atnaujinti dabar**. Jei norite atnaujinti rankiniu būdu, atsisiųskite naujesnį `lymow-mac` leidimą ir paleiskite:

```bash
sudo bash install.sh
```

Nuo v1.44.0 būtina `sudo` — kodėl, žr. **[Diegimas „macOS“](Install-macOS-lt)**.

## Linux / Ubuntu / Raspberry Pi

Naudokite **Atnaujinti dabar** arba atsisiųskite naujesnį `lymow-ubuntu` leidimą, išpakuokite jį ir dar kartą paleiskite:

```bash
sudo bash install.sh
```

Tai idempotentiška — pakartotinai naudojamas jūsų prisijungimas ir atsarginės kopijos, atnaujinama programa ir iš naujo paleidžiama paslauga.

## Docker

Toolkit rodo pranešimą, bet konteineris negali pats savęs pakeisti — tam reikėtų prieigos prie
Docker lizdo, o tai yra root teisės pagrindiniame kompiuteryje. Atnaujinkite įprastu būdu:

```bash
docker compose pull
docker compose up -d
```

### Atnaujinimas iš versijos, senesnės nei v1.44.0 — atlikite tai vieną kartą

Senesni diegimai **kuria atvaizdą jūsų pačių kompiuteryje**, užuot atsisiuntę paruoštą, todėl
`docker compose pull` jiems nieko nedaro, o kiekvienas atnaujinimas viską kuria iš naujo.

Pakeiskite savo `docker-compose.yml` tuo, kuris yra naujame `lymow-docker` atsisiuntime, arba patys pakeiskite
„build“ eilutę:

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit-v2-beta:latest    # was:  build: .
```

Tada `docker compose pull && docker compose up -d`. Nuo šiol atnaujinimai bus tik atsisiuntimas.
Jūsų `./data` — prisijungimas, nustatymai, žemėlapio atsarginės kopijos — lieka nepaliesti.

**Norėdami atnaujinti automatiškai**, šalia paleiskite [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Jūsų `./data` aplanko visa tai nepaliečia.

## Home Assistant

Kai išleista nauja versija, Home Assistant priedo puslapyje rodo mygtuką **Update**. Spustelėkite
jį — tai ir visas procesas.

**Norėdami atnaujinti automatiškai**, tame pačiame priedo puslapyje įjunkite **Auto update**. Šalia esantis **Watchdog**
iš naujo paleidžia priedą, jei jis kada nors sustotų — verta įjungti, kai stebima vejapjovė.

Priedų atnaujinimais rūpinasi Supervisor, kuris jau moka tai daryti saugiai, todėl Toolkit
nebando to daryti pats.

## Kaip sužinoti, kurią versiją naudoju?

Ji rodoma valdymo skydelio antraštėje. Jei ten kada nors matote **0.0.0**, diegimas nepavyko —
parašykite apie tai [klaidos pranešime](Reporting-Bugs-and-Security-lt).

## Ar verta atnaujinti?

Paprastai taip — dauguma leidimų yra klaidų, su kuriomis žmonės susidūrė naudodami, pataisymai, o
[pakeitimų sąrašas](Release-History) parašytas paprasta kalba, tad matysite, ar pataisymas liečia
jus. Klaidų pranešimai ir saugumo pataisymai palaikomi tik naujausiai versijai.
