🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt)

# Instalace pomocí Dockeru

Spustí Toolkit v kontejneru na Linuxu, NAS (Synology/QNAP), Raspberry Pi, macOS nebo
Windows. Obraz se sestavuje **nativně pro váš procesor** — Intel/AMD (amd64), ARM / Raspberry Pi /
NVIDIA Jetson (arm64, armv7) a Apple Silicon.

Používáte Home Assistant OS? Použijte místo toho **[doplněk pro Home Assistant](Install-Home-Assistant-cs)**.

## Jediná věc, kterou je třeba udělat správně: který soubor compose

Existují **dva** soubory compose a výběr toho nesprávného je zdaleka nejčastější problém
s Dockerem.

| Váš systém | Příkaz |
|---|---|
| **Linux, NAS, Raspberry Pi, Home Assistant** | `docker compose up -d` |
| **macOS / Windows** (Docker Desktop) | `docker compose -f docker-compose.desktop.yml up -d` |

**Proč:** výchozí `docker-compose.yml` používá `network_mode: host`, což je spolehlivé
nastavení na Linuxu/NAS/Pi — síť bridge v Dockeru tam často nepředává publikovaný port do
zbytku vaší sítě LAN, což vede ke klasickému příznaku „na `localhost` to funguje, z telefonu
je spojení odmítnuto“. V Docker Desktopu (Mac/Windows) je režim host omezen jen na localhost, proto tam
se používá `docker-compose.desktop.yml`, který port 8787 publikuje správně (a 8788, UDP + TCP, pro obraz
WiFi kamery na dalších počítačích ve vaší síti).

Tip, jak nepsat pokaždé `-f`:
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. Nainstalujte Docker

- **Linux:** Docker Engine + zásuvný modul Compose — https://docs.docker.com/engine/install/
- **macOS:** Docker Desktop — https://docs.docker.com/desktop/install/mac-install/
- **Windows:** Docker Desktop (backend WSL 2) — https://docs.docker.com/desktop/install/windows-install/

> **Oprávnění na Linuxu:** pokud váš uživatel není root a není ve skupině `docker`, přidejte před každý
> příkaz `docker` slovo `sudo`. Abyste se tomu vyhnuli: `sudo usermod -aG docker $USER`, poté se odhlaste
> a znovu přihlaste.

## 2. Stáhněte a rozbalte

Z **[nejnovějšího vydání](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
stáhněte **`lymow-docker-vX.Y.Z.tar.gz`**, rozbalte jej a přejděte příkazem `cd` do složky.

## 3. Spusťte jej

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

První spuštění sestaví obraz, což trvá několik minut (na Pi déle). Poté už se
spouští okamžitě.

## 4. Otevřete jej

**http://localhost:8787** na hostiteli, nebo **http://\<IP-hostitele\>:8787** z telefonu či jiného
počítače ve stejné síti. Poté pokračujte podle **[Prvního spuštění a přihlášení](First-Run-and-Sign-In-cs)**.

**Přihlášení přes Google** zde funguje bez dalšího nastavování: kontejner obsahuje Chromium, takže
se přihlašovací prohlížeč otevře přímo v panelu a dokončí se sám — žádné kopírování a vkládání.

## Vaše data

Vše, na čem vám záleží — přihlášení, zálohy map, nastavení, historie — je uloženo ve složce **`./data`**
vedle souboru `docker-compose.yml` (připojené do kontejneru jako `/app/data`). Přežije
`docker compose down`, `up` i opětovné sestavení obrazu.

## Každodenní příkazy

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

(Na Macu/Windows přidejte ke každému `-f docker-compose.desktop.yml`.)

## Kontejner běží, ale stránka se nenačte

Projděte tyto kroky v uvedeném pořadí. `0B / 0B` ve sloupci NET I/O v `docker stats` je normální a
**neznamená**, že kontejner neběží.

1. **Dostane se k němu hostitel?**
   ```bash
   curl -v http://localhost:8787
   ```
   Funguje místně, ale ne z jiných zařízení → firewall nebo špatná IP adresa (kroky 3–4).
   Nefunguje ani místně → krok 2.
2. **Spustil se čistě a na co se navázal?**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **Firewall** —
   - Linux: `sudo ufw status verbose`; pokud port 8787 není povolen,
     `sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload`
     (8788, UDP + TCP, přenáší obraz WiFi kamery do prohlížečů na dalších počítačích ve vaší síti)
   - Windows: povolte příchozí TCP 8787 a UDP + TCP 8788 (potvrďte výzvy Dockeru, nebo v PowerShellu spuštěném jako správce:
     `New-NetFirewallRule -DisplayName "Lymow 8787" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 8788`
     `New-NetFirewallRule -DisplayName "Lymow camera 8788" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8788`)
   - macOS: potvrďte výzvu, nebo System Settings → Network → Firewall.
4. **Správná IP adresa?** `ip addr` / `hostname -I` (Linux), `ipconfig` (Windows) nebo System Settings →
   Wi-Fi → Details (macOS). Poté otevřete `http://<that-IP>:8787`.
5. **Port je už obsazený?** V Docker Desktopu upravte `docker-compose.desktop.yml` a změňte
   levé číslo, např. `- "8888:8787"`, a poté použijte `http://localhost:8888`.

## Automatické aktualizace

Toolkit zobrazí ⚠️, když vyjde nová verze, ale kontejner se nemůže nahradit sám — k tomu
by potřeboval socket Dockeru, což na hostiteli znamená práva root. Aktualizujte jej pomocí:

```bash
docker compose pull
docker compose up -d
```

Chcete-li, aby se to dělo automaticky, spusťte vedle něj [Watchtower](https://containrrr.dev/watchtower/):

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

Vaší složky `./data` — přihlášení, nastavení, zálohy map — se nic z toho nedotkne.

## Odinstalace / čistý start

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
Vaší složky `./data` se to nedotkne.

Chcete-li smazat i uložené přihlášení, mapy a nastavení — **nevratně**, a `docker compose
down` to záměrně *nedělá*:
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
A pro vymazání i vrstev sestavení v mezipaměti: `docker builder prune`.

## Obchody s aplikacemi na NAS: Unraid, UGREEN, Synology, QNAP

Od **v1.45.0** se obraz publikuje i na Docker Hub, takže jej najdete **vyhledáváním**
místo vkládání cesty k registru.

- **Unraid** — karta **Apps**, vyhledejte **lymow** a poté Install. (Community Applications.)
- **UGREEN / Synology / QNAP** — v aplikaci Docker vyhledejte v registru **lymow**, nebo stáhněte
  `appguy77/lymow-toolkit` podle názvu.
- **Docker Desktop / příkazový řádek**:

```bash
docker pull appguy77/lymow-toolkit
```

Pokud chcete, připněte konkrétní verzi: `appguy77/lymow-toolkit:1.45.1`.

**Nastavte síťový režim na `host`** na kterémkoli z nich, stejně jako ve výchozím souboru compose — bridge
na NAS velmi často nepředává publikovaný port do zbytku vaší sítě LAN a Toolkit pak
vypadá jako „spuštěný, ale nedostupný“. Viz poznámka v horní části této stránky.

`ghcr.io/appguy77/lymow-toolkit-v2-beta` stále funguje a používá jej soubor compose i doplněk pro Home
Assistant — oba registry obsahují totožný obraz se stejnými otisky (digest). Docker Hub existuje čistě
proto, že rozhraní NAS umí prohledávat jen jej.

## Pokročilé: jeden obraz pro všechny procesory

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
Většina lidí to nepotřebuje — obyčejné `docker compose up -d` už sestaví obraz pro váš procesor.
