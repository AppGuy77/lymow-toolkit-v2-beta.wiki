🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt)

# Instalace na Linux / Ubuntu / Raspberry Pi

Instaluje se jako **služba na pozadí běžící 24/7** na Ubuntu, Debianu, Raspberry Pi OS a podobných systémech.
Funguje na strojích Intel/AMD i ARM. Pro plánování je to nejlepší varianta, protože takový
stroj bývá obvykle stále zapnutý.

Dáváte přednost kontejneru? Použijte místo toho **[Docker](Install-Docker-cs)** — jde o stejnou aplikaci.

## 1. Stažení a rozbalení

Z **[nejnovějšího vydání](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**:

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. Instalace

```bash
sudo bash install.sh
```

To je celá instalace. Vytvoří místní prostředí Pythonu, nainstaluje malého pomocníka kamery **go2rtc** (nutný pro
živou Wi-Fi kameru), nainstaluje službu na pozadí, otevře firewall, volitelně stáhne
pomocníka pro vzdálený přístup a nakonec vypíše váš **místní odkaz a QR kód**.

Každý krok hlásí, co se skutečně stalo — pokud se něco nepodařilo nainstalovat, řekne to a
ukáže skutečnou chybu místo obecné hlášky. Odkaz, který vypíše, je před zobrazením
ověřen.

Pomocník pro vzdálený přístup se stahuje na pozadí, takže instalaci nikdy nezdrží, a co udělal,
se zapisuje do `vendor/cloudflared/install.log`. Pokud se stahování nedokončí, Toolkit
si pomocníka nainstaluje sám při příštím spuštění (v1.46.3 a novější) — nemusíte nic přeinstalovávat.

Opakované spuštění je bezpečné — je idempotentní a právě opakovaným spuštěním se aktualizuje.

## 3. Otevření

- Na tomto stroji: **http://127.0.0.1:8787**
- Z telefonu nebo jiného zařízení ve stejné Wi-Fi: odkaz `http://<this-ip>:8787`, který
  vypsal `install.sh`.

V telefonu použijte **Přidat na plochu**, abyste ji měli jako tlačítko aplikace. Poté pokračujte podle
**[Prvního spuštění a přihlášení](First-Run-and-Sign-In-cs)**.

## Přihlášení přes Google — desktop *i* server bez grafického prostředí

Přihlášení e-mailem/heslem funguje všude stejně, bez dalších kroků. **„Přihlásit se přes
Google“** potřebuje skutečný prohlížeč, který zachytí odpověď od Googlu, a `install.sh` nastaví tu variantu,
která odpovídá vaší situaci:

- **Ubuntu s grafickým prostředím** (tento stroj má grafickou plochu): zaregistruje obslužný program pro přihlášení,
  takže přihlášení přes Google se dokončí samo — kliknete, vyberete účet, hotovo. Uvidíte
  `[2b] Desktop detected — Google sign-in handler registered`.
  Otevření dashboardu z **telefonu nebo jiného počítače** funguje také: Toolkit pozná, že
  divák není na tomto stroji, a zobrazí přihlašovací prohlížeč přímo uvnitř dashboardu.
- **Server bez grafického prostředí** (Ubuntu Server, Pi bez plochy): není tu žádný místní prohlížeč, který by
  odpověď zachytil, takže `install.sh` nainstaluje malý prohlížeč přímo na stroj (Chromium) a „Přihlásit se
  přes Google“ se otevře **přímo uvnitř dashboardu** — přihlásíte se tam a dokončí se to
  samo, nic se nekopíruje ani nevkládá. Uvidíte
  `[2b] Headless server — Google sign-in opens an on-box browser…`.
  Pokud Chromium nelze nainstalovat, přejde se na vložení vrácené adresy — a
  **přihlášení e-mailem/heslem se tomu všemu na serveru vyhne**.

## Služba

Instalátor vytvoří službu systemd, která se spouští při startu systému a po selhání se restartuje:

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**Nechte ji běžet.** Plánovaná sekání, bezpečnostní pojistky i záznam historie se spouštějí z
tohoto stroje — karta prohlížeče nemusí být otevřená, ale služba musí běžet.

## Možnosti

| Proměnná | Účinek |
|---|---|
| `LYMOW_PORT=8791` | Změní port, na kterém naslouchá — pravidlo firewallu, vypsaný odkaz i služba se mu přizpůsobí |
| `LYMOW_NO_REMOTE=1` | Přeskočí stažení pomocníka pro vzdálený přístup během instalace |

Například: `sudo LYMOW_NO_REMOTE=1 bash install.sh`

## Aktualizace

Od verze **v1.44.0** vám Toolkit oznámí, že vyšla nová verze, a umí ji za vás nainstalovat —
**Nastavení → Aktualizace**, nebo ⚠️ v záhlaví. Chcete-li aktualizovat ručně, stáhněte novější
vydání, rozbalte je přes starou složku nebo vedle ní a znovu spusťte `sudo bash install.sh`. Přihlášení
i zálohy zůstanou zachovány. Viz **[Aktualizace](Updating-cs)**.

## Zastavení

Použijte tlačítko **Vypnout** v Toolkitu, vedle tlačítka Odhlásit se. Nejprve se zeptá, protože dokud je
Toolkit vypnutý, sekačku nikdo nehlídá.

Na serveru bez grafického prostředí pamatujte, že k opětovnému spuštění budete potřebovat terminál nebo přístup přes SSH:

```bash
sudo systemctl start lymow
```

Restart stroje ji spustí také — vypnutí službu nedeaktivuje.

## Odinstalace

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

Viz **[Odinstalace](Uninstalling-cs)**.

## Potíže?

- **Dostupný na `localhost`, ale z jiných zařízení odmítán** → firewall. Zkontrolujte
  `sudo ufw status verbose`; pokud port 8787 není povolen:
  ```bash
  sudo ufw allow 8787/tcp && sudo ufw allow 8788 && sudo ufw reload
  ```
  (8788, UDP + TCP, přenáší obraz WiFi kamery do prohlížečů na dalších počítačích ve vaší síti.)
- **Nedostupný vůbec** → zkontrolujte `sudo systemctl status lymow` a
  `sudo journalctl -u lymow -n 50`.

Více v **[Řešení potíží](Troubleshooting-cs)**.
