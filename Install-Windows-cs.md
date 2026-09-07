🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt)

# Instalace na Windows

Windows 10 nebo 11, 64bitové. Jde o nejjednodušší instalaci — jeden soubor, který se sám nastaví jako
trvale běžící služba na pozadí.

## 1. Stažení

Z **[nejnovější verze](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
si stáhněte:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — použijte tento

Soubor `.msi` je doporučený instalátor. Windows Defender ho nechává na pokoji.

### `LymowToolkitSetup-vX.Y.Z.exe` — alternativa

Stejný program, jiný formát instalátoru. Je **nepodepsaný**, takže Windows Defender může zobrazit
varování před virem (často `Trojan:Script/Wacatac.H!ml`). **Jde o falešný poplach.** Je to
známá zvláštnost strojového učení, která postihuje nepodepsané instalátory tohoto typu v celém
oboru — netýká se konkrétně tohoto programu a nic v něm není škodlivé. Jediným skutečným
řešením je placený certifikát pro podepisování kódu. Soubor `.msi` se varování zcela vyhne, a přesně
proto je výchozí volbou. Pokud nemáte důvod dávat přednost `.exe`, použijte `.msi`.

## 2. Instalace

Poklepejte na soubor `.msi` a postupujte podle pokynů. Vyžaduje oprávnění správce, protože
instaluje službu Windows.

Co ve skutečnosti udělá:

| Co | Kde |
|---|---|
| Programové soubory | `C:\Program Files\Lymow Toolkit` |
| Vaše data (přihlášení, mapy, zálohy, nastavení) | `C:\ProgramData\Lymow` |
| Protokol služby | `C:\ProgramData\Lymow\logs\service.log` |
| Služba Windows | **`LymowToolkit`** — spouští se automaticky při startu systému |
| Firewall | Příchozí pravidla pro **TCP 8787** (dashboard) a **UDP + TCP 8788** (obraz WiFi kamery pro prohlížeče na dalších počítačích ve vaší síti), aby se k němu dostaly telefony a další počítače ve vaší Wi-Fi |
| Zástupci | Plocha + nabídka Start: **Lymow Toolkit** (otevře dashboard), **Lymow Tray** |

Obsahuje vlastní Python, `go2rtc` (živá kamera) a `cloudflared` — nic dalšího neinstalujete.

## 3. Otevření

Poklepejte na zástupce **Lymow Toolkit** nebo v prohlížeči otevřete:

```
http://localhost:8787
```

Pak pokračujte podle **[Prvního spuštění a přihlášení](First-Run-and-Sign-In-cs)**.

Z **telefonu nebo jiného počítače** ve stejné Wi-Fi použijte místo toho adresu počítače v místní síti —
spusťte v PowerShellu `ipconfig` a použijte hodnotu **IPv4 Address**, např. `http://192.168.1.50:8787`.
Viz **[Vzdálený přístup a váš telefon](Remote-Access-and-Phone-cs)**.

## Ikona v oznamovací oblasti

**Lymow Tray** je malý správce v oznamovací oblasti — spouští se s Windows a umožňuje službu spustit,
zastavit a restartovat a otevřít dashboard, aniž byste sahali na konzoli Služby.
Je to jen ovládací panel: **Toolkit běží bez ohledu na to, zda je Lymow Tray otevřený**,
protože skutečnou práci dělá služba `LymowToolkit`.

## Nechte ho běžet

Plánovaná sekání, bezpečnostní pojistky i záznam historie běží z tohoto počítače.
Služba se o to stará automaticky — spouští se při startu systému a běží dál **bez otevřeného
okna i bez otevřené karty prohlížeče**. Jen počítač nevypínejte v době, na kterou máte naplánované
sekání, a neuspávejte ho. (Uspaný počítač plán nespustí.)

## Ruční správa služby

Pokud to někdy budete potřebovat, v PowerShellu **spuštěném jako správce**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Protokoly najdete v `C:\ProgramData\Lymow\logs\service.log`.

## Aktualizace

Stáhněte novější `.msi` a spusťte ho — instalujte rovnou přes stávající verzi, libovolnou verzi přes
libovolnou jinou. Vaše přihlášení, mapy a nastavení v `C:\ProgramData\Lymow` zůstanou zachovány. Viz
**[Aktualizace](Updating-cs)**.

> **Přecházíte ze staré verze `.exe`?** Nejprve odinstalujte starou instalaci `.exe` přes
> Přidat nebo odebrat programy a poté nainstalujte `.msi`.

## Odinstalace

Nastavení → Aplikace → **Lymow Toolkit** → Odinstalovat. Viz **[Odinstalace](Uninstalling-cs)** —
včetně toho, jak smazat uložená data, která odinstalátor záměrně ponechává.

## Potíže?

- **Stránka se nenačte / „can't reach this site“** → služba možná neběží. Zkontrolujte
  `Get-Service LymowToolkit` a podívejte se do **[Řešení potíží](Troubleshooting-cs)**.
- **Funguje na tomto počítači, ale ne z telefonu** → firewall nebo špatná IP adresa.
  **[Řešení potíží](Troubleshooting-cs)** provede obojím.
- **Defender označil `.exe`** → viz poznámka v kroku 1; použijte `.msi`.
