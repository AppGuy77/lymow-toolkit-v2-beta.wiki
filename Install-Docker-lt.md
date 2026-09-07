🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · **🇱🇹 Lietuvių** · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Diegimas su Docker

Paleidžia Toolkit konteineryje Linux sistemoje, NAS įrenginyje (Synology/QNAP), Raspberry Pi, macOS arba
Windows. Atvaizdas kompiliuojamas **natūraliai jūsų procesoriui** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) ir Apple Silicon.

Naudojate Home Assistant OS? Vietoj to naudokite **[Home Assistant priedą](Install-Home-Assistant-lt)**.

## Vienintelis dalykas, kurį būtina padaryti teisingai: kurį compose failą pasirinkti

Yra **du** compose failai, ir netinkamo pasirinkimas yra pati dažniausia Docker
problema.

| Jūsų sistema | Komanda |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Kodėl:** numatytasis `docker-compose.yml` naudoja `network_mode: host` — tai patikima
konfigūracija Linux/NAS/Pi sistemose, nes ten Docker tiltinis tinklas dažnai neperduoda paskelbto prievado
likusiam jūsų vietiniam tinklui, ir gaunate klasikinį simptomą „veikia per `localhost`, bet atmeta iš telefono“.
Docker Desktop (Mac/Windows) aplinkoje host režimas veikia tik per localhost, todėl ten naudojamas
`docker-compose.desktop.yml`, kuris tinkamai paskelbia 8787 prievadą (ir 8788, UDP + TCP, WiFi kameros
vaizdui kituose jūsų tinklo kompiuteriuose).

Patarimas, kad nereikėtų kaskart rašyti `-f`:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Įdiekite Docker

- **Linux:** Docker Engine + Compose papildinys — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (WSL 2 pagrindu) — https://docs.docker.com/desktop/install/windows-install/

> **Linux teisės:** jei jūsų naudotojas nėra root ir nepriklauso `docker` grupei, prieš kiekvieną
> `docker` komandą rašykite `sudo`. Kad to nereikėtų: `sudo usermod -aG docker $USER`, tada atsijunkite
> ir vėl prisijunkite.

## 2. Atsisiųskite ir išpakuokite

Iš **[naujausios laidos](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
atsisiųskite **`lymow-docker-vX.Y.Z.tar.gz`**, išpakuokite ir su `cd` pereikite į aplanką.

## 3. Paleiskite

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

Pirmą kartą paleidžiant sukuriamas atvaizdas — tai užtrunka kelias minutes (Pi įrenginyje ilgiau). Vėliau
paleidžiama iš karto.

## 4. Atidarykite

**http://localhost:8787** pačiame kompiuteryje arba **http://\<kompiuterio-IP\>:8787** iš telefono ar kito
kompiuterio tame pačiame tinkle. Tada sekite **[Pirmasis paleidimas ir prisijungimas](First-Run-and-Sign-In-lt)**.

**Prisijungimas su Google** čia veikia be jokių papildomų nustatymų: konteineryje yra Chromium, todėl
prisijungimo naršyklė atsidaro tiesiai valdymo skydelyje ir viską užbaigia pati — nieko kopijuoti nereikia.

## Jūsų duomenys

Viskas, kas jums svarbu — prisijungimas, žemėlapio atsarginės kopijos, nustatymai, istorija — yra aplanke **`./data`**
šalia `docker-compose.yml` (konteineryje jis prijungtas kaip `/app/data`). Jis išlieka po
`docker compose down`, `up` ir atvaizdo perkūrimo.

## Kasdienės komandos

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Mac/Windows sistemose prie kiekvienos pridėkite `-f docker-compose.desktop.yml`.)

## Konteineris veikia, bet puslapis neatsidaro

Eikite per šiuos žingsnius iš eilės. `0B / 0B` prie NET I/O `docker stats` išvestyje yra normalu ir
**nereiškia**, kad jis neveikia.

1. **Ar pats kompiuteris jį pasiekia?**
   ```bash
   curl -v http://localhost:8787
   ```
   Veikia vietoje, bet ne iš kitų įrenginių → užkarda arba neteisingas IP (3–4 žingsniai).
   Neveikia ir vietoje → 2 žingsnis.
2. **Ar jis paleistas be klaidų ir prie ko prisirišo?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Užkarda** —
   - Linux: `sudo ufw status verbose`; jei 8787 neleidžiamas,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (8788, UDP + TCP, perduoda WiFi kameros vaizdą naršyklėms kituose jūsų tinklo kompiuteriuose)
   - Windows: leiskite įeinantį TCP 8787 ir UDP + TCP 8788 (patvirtinkite Docker užklausas arba administratoriaus PowerShell lange:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: patvirtinkite užklausą arba System Settings → Network → Firewall.
4. **Teisingas IP?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) arba System Settings →
   Wi-Fi → Details (macOS). Tada naršyklėje atidarykite `http://<that-IP>:8787`.
5. **Prievadas jau užimtas?** Docker Desktop aplinkoje redaguokite `docker-compose.desktop.yml` ir pakeiskite
   kairįjį skaičių, pvz., `- "8888:8787"`, tada naudokite `http://localhost:8888`.

## Automatiniai atnaujinimai

Toolkit rodo ⚠️, kai išleista nauja versija, bet konteineris negali pats savęs pakeisti — tam
reikėtų Docker lizdo (socket), o tai yra root teisės kompiuteryje. Atnaujinkite taip:

```bash
docker compose pull
docker compose up -d
```

Kad tai vyktų už jus, šalia paleiskite [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Jūsų aplanko `./data` — prisijungimo, nustatymų, žemėlapio atsarginių kopijų — niekas iš to nepaliečia.

## Pašalinimas / švarus startas

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Jūsų `./data` tai nepaliečia.

Norėdami ištrinti ir išsaugotą prisijungimą, žemėlapius bei nustatymus — **negrįžtamai**, ir `docker compose
down` to sąmoningai *nedaro*:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
O norėdami išvalyti ir podėlyje laikomus kūrimo sluoksnius: `docker builder prune`.

## NAS programų parduotuvės: Unraid, UGREEN, Synology, QNAP

Nuo **v1.45.0** atvaizdas taip pat publikuojamas Docker Hub, todėl jį galima rasti per **paiešką**,
užuot įklijavus registro kelią.

- **Unraid** — kortelė **Apps**, ieškokite **lymow**, tada Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — Docker programoje registre ieškokite **lymow** arba pagal pavadinimą
  atsisiųskite `appguy77/lymow-toolkit`.
- **Docker Desktop / komandų eilutė**:

```bash
docker pull appguy77/lymow-toolkit
```

Jei norite, prisiriškite prie konkrečios versijos: `appguy77/lymow-toolkit:1.45.1`.

**Nustatykite tinklo režimą `host`** bet kuriame iš šių įrenginių, kaip ir numatytajame compose faile — NAS
tiltiniai tinklai labai dažnai neperduoda paskelbto prievado likusiam jūsų vietiniam tinklui, ir tada Toolkit
atrodo „paleistas, bet nepasiekiamas“. Žr. pastabą šio puslapio viršuje.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` vis dar veikia — būtent jį naudoja compose failas ir Home Assistant
priedas; abu registrai talpina identišką atvaizdą su tais pačiais „digest“ kodais. Docker Hub egzistuoja vien
todėl, kad NAS sąsajos gali ieškoti tik jame.

## Išplėstinė dalis: vienas atvaizdas visiems procesoriams

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Daugumai žmonių to nereikia — paprastas `docker compose up -d` jau sukuria atvaizdą jūsų procesoriui.
