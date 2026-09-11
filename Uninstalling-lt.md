🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt)

# Pašalinimas

Kiekvienoje platformoje **programos pašalinimas** yra atskirtas nuo **jūsų duomenų ištrynimo** (prisijungimo, žemėlapių
atsarginių kopijų, nustatymų, istorijos). Pašalinus programą jūsų duomenys sąmoningai paliekami, kad iš naujo
įdiegus galėtumėte tęsti nuo tos vietos, kurioje baigėte. Duomenų ištrynimas yra sąmoningas, atskiras veiksmas — ir
jis yra **negrįžtamas**.

> **Toolkit pašalinimas neliečia jūsų vejapjovės.** Jūsų žemėlapiai, zonos ir pačios vejapjovės
> nustatymai saugomi vejapjovėje ir jūsų Lymow paskyroje. Tvarkaraščiai, kuriuos sukūrėte *Toolkit programoje*,
> nustos veikti, nes jie paleidžiami iš jūsų kompiuterio — bet bet kuris tvarkaraštis, kurį sukūrėte oficialioje
> Lymow programėlėje, lieka nepaliestas.

## Windows

1. Settings → **Apps** → **Lymow Toolkit** → **Uninstall**.

Tai sustabdo ir pašalina `LymowToolkit` paslaugą, programos failus, nuorodas ir
užkardos taisyklę.

2. Kad ištrintumėte ir savo duomenis — **negrįžtamai**:

```
C:\ProgramData\Lymow
```

Ištrinkite tą aplanką. Pašalinimo programa jį sąmoningai išsaugo.

## macOS

Nuo **v1.44.0** macOS įdiegia foninę paslaugą ir darbalaukio programą, todėl pašalinimui reikia
`sudo` — ir jį reikia paleisti iš **tikro diegimo aplanko**, kuris yra `/usr/local/lymow-toolkit`, jei
diegimo metu diegimo programa pati ten persikėlė.

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Tada ištrinkite ir patį diegimo aplanką.

Praleidus `uninstall.sh`, foninė paslauga lieka: ji nustatyta pati persileisti, todėl
kiekvieno paleidimo metu vis bandytų startuoti iš jūsų ištrinto aplanko.

**Senesnėse versijose** (iki v1.44.0) paslaugos nebuvo — pakako `bash uninstall.sh` be `sudo`,
o jums tereikėjo ištrinti `lymow-mac` aplanką.

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

Tada pašalinkite `lymow-ubuntu` aplanką, jei norite jo visiškai atsikratyti.

## Docker

Sustabdykite ir pašalinkite konteinerį bei jo sukurtus atvaizdžius:

```bash
docker compose down --rmi all
```

Jūsų **`./data`** aplankas tai atliekant lieka nepaliestas. Kad ištrintumėte ir išsaugotą prisijungimą, žemėlapius bei
nustatymus — **negrįžtamai**, ir `docker compose down` to už jus sąmoningai *nepadaro*:

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

Kad viskas būtų visiškai švaru, dar išvalykite podėlyje esančius kūrimo sluoksnius:

```bash
docker builder prune
```

## Home Assistant

Lymow Toolkit programos puslapyje spustelėkite **Uninstall**. Tai kartu pašalina programą ir jos duomenis.

Kad nustotumėte sekti saugyklą: **Settings → Apps → Install app → ⋮ → Repositories** →
pašalinkite `https://github.com/AppGuy77/lymow-toolkit-v2-beta`.

*(Home Assistant 2026.2 pervadino **Add-ons** į **Apps**. Senesnėje versijoje tas meniu yra
**Settings → Add-ons → Add-on Store → ⋮ → Repositories**.)*

## Pirmiausia atsarginė kopija

Jei yra bent menkiausia tikimybė, kad sugrįšite, verta išsaugoti jūsų **žemėlapių atsargines kopijas**. Skiltyje
**[Nustatymai](Settings-Tab-lt)** → Žemėlapiai naudokite **Padaryti esamo žemėlapio atsarginę kopiją**, kad prieš ką nors trindami išsaugotumėte
kiekvieno žemėlapio debesies atkūrimo tašką — jie lieka jūsų paskyroje ir vėliau gali būti atkurti,
net į naują įdiegtį. Žr. **[Žemėlapiai, zonos ir atsarginės kopijos](Maps-Zones-and-Backups-lt)**.
