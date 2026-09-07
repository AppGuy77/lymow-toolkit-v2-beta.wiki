🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Diegimas Linux / Ubuntu / Raspberry Pi sistemose

Įdiegiama kaip **visą parą veikianti foninė paslauga** Ubuntu, Debian, Raspberry Pi OS ir panašiose sistemose.
Veikia Intel/AMD ir ARM mašinose. Tai geriausia konfigūracija tvarkaraščiui, nes tokia
mašina paprastai visada įjungta.

Pageidaujate konteinerio? Vietoj to naudokite **[Docker](Install-Docker-lt)** — ta pati programa.

## 1. Atsisiųskite ir išpakuokite

Iš **[naujausios laidos](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Įdiekite

```bash
sudo bash install.sh
```

Tai visas diegimas. Jis sukuria vietinę Python aplinką, įdiegia nedidelę kameros pagalbinę programą **go2rtc** (reikalingą
tiesioginei Wi-Fi kamerai), įdiegia foninę paslaugą, atidaro užkardą, pasirinktinai atsisiunčia
nuotolinės prieigos pagalbinę programą ir tada išspausdina jūsų **vietinę nuorodą ir QR kodą**.

Kiekvienas žingsnis praneša, kas iš tikrųjų įvyko — jei ko nors nepavyko įdiegti, jis tai pasako ir
parodo tikrąją klaidą, o ne bendrą pranešimą. Išspausdinama nuoroda patikrinama prieš ją
parodant.

Nuotolinės prieigos pagalbinė programa atsisiunčiama fone, todėl ji niekada nesulaiko diegimo, o kas
buvo padaryta, įrašoma į `vendor/cloudflared/install.log`. Jei tas atsisiuntimas nebaigiamas, Toolkit
kitą kartą paleidžiamas įdiegia pagalbinę programą pats (v1.46.3 ir naujesnės) — perdiegti nereikia.

Saugu paleisti pakartotinai — jis idempotentinis, ir pakartotinis paleidimas yra būtent tai, kaip atnaujinama.

## 3. Atidarykite

- Šiame kompiuteryje: **http://127.0.0.1:8787**
- Iš telefono ar kito įrenginio tame pačiame Wi-Fi tinkle: nuoroda `http://<this-ip>:8787`, kurią
  išspausdino `install.sh`.

Telefone naudokite **Pridėti prie pradžios ekrano**, kad turėtumėte jį kaip programos mygtuką. Tada sekite
**[Pirmasis paleidimas ir prisijungimas](First-Run-and-Sign-In-lt)**.

## Prisijungimas su Google — darbalaukyje *ir* serveryje be ekrano

Prisijungimas el. paštu ir slaptažodžiu visur veikia vienodai, be papildomų žingsnių. **„Prisijungti su
„Google““** reikia tikros naršyklės Google atsakymui pagauti, o `install.sh` nustato tą
atvejį, kuris tinka jums:

- **Ubuntu darbalaukis** (šioje mašinoje yra grafinė aplinka): užregistruojama prisijungimo tvarkyklė,
  todėl Google prisijungimas užbaigiamas savaime — spustelėkite, pasirinkite paskyrą, ir viskas. Pamatysite
  `[2b] Desktop detected — Google sign-in handler registered`.
  Valdymo skydelio atidarymas iš **telefono ar kito kompiuterio** taip pat veikia: Toolkit pastebi, kad
  žiūrintysis nėra šioje mašinoje, ir parodo prisijungimo naršyklę tiesiai valdymo skydelyje.
- **Serveris be ekrano** (Ubuntu Server, Pi be darbalaukio): nėra vietinės naršyklės atsakymui
  pagauti, todėl `install.sh` įdiegia nedidelę vietinę naršyklę (Chromium), ir „Prisijungti
  su „Google““ atsidaro **tiesiai valdymo skydelyje** — ten prisijungiate, ir viskas užbaigiama
  savaime, nieko kopijuoti ar įklijuoti nereikia. Pamatysite
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Jei Chromium įdiegti nepavyksta, grįžtama prie grąžinto adreso įklijavimo — o
  **prisijungimas el. paštu ir slaptažodžiu viso to išvengia** serveryje.

## Paslauga

Diegimo programa sukuria systemd paslaugą, kuri paleidžiama įjungus sistemą ir po gedimo paleidžiama iš naujo:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Palikite ją veikti.** Suplanuoti pjovimai, saugos apsaugos ir istorijos įrašymas vykdomi iš
šios mašinos — naršyklės kortelės atidaryti nereikia, bet paslauga turi veikti.

## Parinktys

| Kintamasis | Poveikis |
|---|---|
| `LYMOW_PORT=8791` | Pakeičia prievadą, kurio klausomasi — užkardos taisyklė, išspausdinama nuoroda ir paslauga prisitaiko |
| `LYMOW_NO_REMOTE=1` | Diegiant praleisti nuotolinės prieigos pagalbinės programos atsisiuntimą |

Pavyzdžiui: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Atnaujinimas

Nuo **v1.44.0** Toolkit praneša, kai išleista nauja versija, ir gali ją įdiegti už jus —
**Nustatymai → Atnaujinimai** arba ⚠️ antraštėje. Norėdami atnaujinti rankiniu būdu, atsisiųskite naujesnę
laidą, išpakuokite ją ant senojo aplanko arba šalia jo ir vėl paleiskite `sudo bash install.sh`. Jis panaudos
jūsų prisijungimą ir atsargines kopijas. Žr. **[Atnaujinimas](Updating-lt)**.

## Sustabdymas

Naudokite Toolkit mygtuką **Išjungti**, esantį šalia „Atsijungti“. Jis pirmiausia paklausia, nes kol
Toolkit išjungtas, niekas nestebi vejapjovės.

Serveryje be ekrano nepamirškite, kad norint paleisti iš naujo reikės terminalo ar SSH prieigos:

```bash
sudo systemctl start lymow
```

Mašinos perkrovimas taip pat paleidžia jį iš naujo — išjungimas paslaugos neišjungia.

## Pašalinimas

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Žr. **[Pašalinimas](Uninstalling-lt)**.

## Problemų?

- **Pasiekiamas per `localhost`, bet atmetamas iš kitų įrenginių** → užkarda. Patikrinkite
  `sudo ufw status verbose`; jei 8787 neleidžiamas:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, perduoda WiFi kameros vaizdą naršyklėms kituose jūsų tinklo kompiuteriuose.)
- **Visai nepasiekiamas** → patikrinkite `sudo systemctl status lymow` ir
  `sudo journalctl -u lymow -n 50`.

Daugiau — **[Trikčių šalinimas](Troubleshooting-lt)**.
