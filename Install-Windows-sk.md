🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt)

# Inštalácia na Windows

Windows 10 alebo 11, 64-bitový. Toto je najjednoduchšia inštalácia — jeden súbor, ktorý sa sám nastaví ako
stále bežiaca služba na pozadí.

## 1. Stiahnutie

Z **[najnovšieho vydania](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
si stiahnite:

### ✅ `LymowToolkitSetup-vX.Y.Z.msi` — použite tento

Súbor `.msi` je odporúčaný inštalátor. Windows Defender ho nechá na pokoji.

### `LymowToolkitSetup-vX.Y.Z.exe` — alternatíva

Rovnaký program, iný formát inštalátora. Je **nepodpísaný**, takže Windows Defender môže zobraziť
varovanie pred vírusom (často `Trojan:Script/Wacatac.H!ml`). **Ide o falošný poplach.** Je to
známa chyba strojového učenia, ktorá postihuje nepodpísané inštalátory tohto typu v celom
odvetví — netýka sa konkrétne tohto programu a nič v ňom nie je škodlivé. Jediné skutočné
riešenie je platený certifikát na podpisovanie kódu. Súbor `.msi` sa varovaniu úplne vyhne, a práve
preto je predvolený. Ak nemáte dôvod uprednostniť `.exe`, použite `.msi`.

## 2. Inštalácia

Dvakrát kliknite na súbor `.msi` a postupujte podľa pokynov. Vyžaduje práva správcu, pretože
inštaluje službu systému Windows.

Toto sa pri tom v skutočnosti deje:

| Čo | Kde |
|---|---|
| Programové súbory | `C:\Program Files\Lymow Toolkit` |
| Vaše údaje (prihlásenie, mapy, zálohy, nastavenia) | `C:\ProgramData\Lymow` |
| Denník služby | `C:\ProgramData\Lymow\logs\service.log` |
| Služba systému Windows | **`LymowToolkit`** — spúšťa sa automaticky pri štarte počítača |
| Firewall | Pravidlá pre prichádzajúce spojenia na **TCP 8787** (panel) a **UDP + TCP 8788** (obraz kamery cez WiFi pre prehliadače na iných počítačoch vo vašej sieti), aby sa k nemu dostali telefóny a iné počítače vo vašej Wi-Fi |
| Odkazy | Pracovná plocha + ponuka Štart: **Lymow Toolkit** (otvorí panel), **Lymow Tray** |

Obsahuje vlastný Python, `go2rtc` (živá kamera) a `cloudflared` — nič ďalšie neinštalujete.

## 3. Otvorenie

Dvakrát kliknite na odkaz **Lymow Toolkit** alebo v prehliadači otvorte:

```
http://localhost:8787
```

Potom pokračujte podľa **[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**.

Z **telefónu alebo iného počítača** v rovnakej Wi-Fi použite namiesto toho adresu počítača v lokálnej sieti —
v PowerShelli spustite `ipconfig` a použite **IPv4 Address**, napr. `http://192.168.1.50:8787`.
Pozrite **[Vzdialený prístup a váš telefón](Remote-Access-and-Phone-sk)**.

## Ikona v oznamovacej oblasti

**Lymow Tray** je malý správca v oznamovacej oblasti — spúšťa sa spolu so systémom Windows a umožňuje vám spustiť,
zastaviť a reštartovať službu a otvoriť panel bez toho, aby ste museli otvárať konzolu Služby.
Je to len ovládací panel: **Toolkit beží bez ohľadu na to, či je Lymow Tray otvorený**,
pretože skutočnú prácu vykonáva služba `LymowToolkit`.

## Nechajte ho bežať

Plánované kosenia, bezpečnostné ochrany aj zaznamenávanie histórie bežia z tohto počítača.
Služba sa o to stará automaticky — spustí sa pri štarte počítača a beží ďalej **bez otvoreného
okna aj bez otvorenej karty prehliadača**. Len počítač nevypínajte v čase, na ktorý máte naplánované
kosenie, a neuspávajte ho. (Uspatý počítač plán nespustí.)

## Ručná správa služby

Ak to niekedy budete potrebovať, v PowerShelli spustenom **ako správca**:

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

Denníky nájdete v `C:\ProgramData\Lymow\logs\service.log`.

## Aktualizácia

Stiahnite novší súbor `.msi` a spustite ho — inštaluje sa priamo cez existujúcu verziu, ľubovoľná verzia cez
ľubovoľnú inú. Vaše prihlásenie, mapy a nastavenia v `C:\ProgramData\Lymow` zostanú zachované. Pozrite
**[Aktualizácia](Updating-sk)**.

> **Prechádzate zo starej verzie `.exe`?** Najprv odinštalujte starú inštaláciu `.exe` cez
> Pridať alebo odstrániť programy a potom nainštalujte `.msi`.

## Odinštalovanie

Nastavenia → Aplikácie → **Lymow Toolkit** → Odinštalovať. Pozrite **[Odinštalovanie](Uninstalling-sk)** —
vrátane toho, ako odstrániť uložené údaje, ktoré odinštalátor zámerne ponecháva.

## Problémy?

- **Stránka sa nenačíta / „can't reach this site“** → služba pravdepodobne nebeží. Skontrolujte
  `Get-Service LymowToolkit` a pozrite **[Riešenie problémov](Troubleshooting-sk)**.
- **Funguje na tomto počítači, ale nie z telefónu** → firewall alebo nesprávna IP adresa.
  **[Riešenie problémov](Troubleshooting-sk)** prevedie oboma.
- **Defender označil súbor `.exe`** → pozrite poznámku v kroku 1; použite `.msi`.
