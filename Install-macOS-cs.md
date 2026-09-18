🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Instalace na macOS

Funguje na Macích s **Apple Silicon** (řada M / řada A) i s procesorem **Intel**.

## 1. Stažení a rozbalení

Z **[nejnovějšího vydání](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
stáhněte **`lymow-mac-vX.Y.Z.tar.gz`** a rozbalte jej (dvojklikem nebo příkazem `tar xzf`). Získáte
složku `lymow-mac`.

## 2. Instalace

Otevřete **Terminál**, přejděte příkazem `cd` do této složky a spusťte:

```bash
sudo bash install.sh
```

### Proč je potřeba `sudo`

Nikdo by neměl rozdávat práva správce bez důvodu, takže tady je ten přesný.

macOS má funkci ochrany soukromí nazvanou **Přístup k místní síti**, která aplikacím brání komunikovat s dalšími
zařízeními ve vaší vlastní síti, dokud jim to neschválíte. Živá kamera vaší sekačky je přesně takový případ:
přímé spojení z tohoto Macu na sekačku ve vaší Wi-Fi.

macOS o toto schválení *žádá* jen u určitých druhů spojení a kamera mezi ně nepatří. Když je Toolkit
nainstalován jako běžná aplikace na pozadí, systém jeho spojení se sekačkou odmítne dřív, než vůbec opustí Mac —
hlásí se to jako **„No route to host“** — a v Nastavení systému není nic, co by se dalo zapnout. Kamera pak
navždy selhává v síti, která funguje naprosto správně.

Služby na pozadí nainstalované pomocí `sudo` tomuto omezení nepodléhají. To je celý důvod.

`sudo` se používá **pouze** k instalaci služby na pozadí (v `/Library/LaunchDaemons`) a aplikace
na Plochu. Nikam se nic neodesílá, žádný jiný software se do systému neinstaluje a
`sudo bash uninstall.sh` to celé zase odstraní.

### Může se sám přesunout, a to záměrně

Pokud jste jej rozbalili do složky **Stahování**, **Plocha** nebo **Dokumenty**, instalátor se zkopíruje do
`/usr/local/lymow-toolkit` a pokračuje odtud. macOS službám na pozadí brání číst z těchto složek —
i pod účtem root — takže Toolkit nainstalovaný v některé z nich by se nikdy nespustil. O přesunu vás
informuje. Skutečná instalace pak žije tam a kopii, kterou jste rozbalili, můžete
smazat.

Instalátor také stáhne malého pomocníka kamery **go2rtc** (nutný pro živou Wi-Fi kameru) a podporovanou verzi
**Pythonu**, pokud ji váš Mac nemá. Nic dalšího se do systému neinstaluje.

## 3. Otevření

Toolkit **už běží** — spouští se při startu systému a po zastavení se sám restartuje, stejně
jako verze pro Windows a Linux.

Dvakrát klikněte na **Lymow Toolkit** na Ploše. Otevře se **http://127.0.0.1:8787** a pokud je služba zastavená, nejprve ji spustí. Poté pokračujte podle
**[Prvního spuštění a přihlášení](First-Run-and-Sign-In-cs)**.

Z **iPhonu/iPadu** ve stejné Wi-Fi použijte odkaz `http://<your-Mac's-IP>:8787`, který
vypsal `install.sh`, a poté přes QR kód v aplikaci → **Přidat na plochu** si ji uložte jako
tlačítko aplikace. (IP adresu najdete v  → Nastavení systému → Wi-Fi → Podrobnosti.) Pokud se macOS zeptá, zda povolit
příchozí spojení, klikněte na **Povolit**.

## Zastavení

Použijte tlačítko **Vypnout** v Toolkitu, vedle tlačítka Odhlásit se. Nejprve se zeptá, protože dokud je
Toolkit vypnutý, sekačku nikdo nehlídá — žádná upozornění, žádné automatické pokračování, žádná bezpečnostní automatická pauza.

Znovu jej spustíte z aplikace **Lymow Toolkit** na Ploše. Restart Macu jej spustí
také; vypnutí jej nedeaktivuje.

## Přihlášení přes Google nebo Apple

Přihlášení e-mailem a heslem prostě funguje. **„Přihlásit se přes Google“** a **„Přihlásit se přes Apple“** potřebují prohlížeč,
který zachytí odpověď přihlášení, a `install.sh` to za vás nastaví:

- Vytvoří malou pomocnou aplikaci — **„Lymow Sign-In.app“**, sestavenou přímo na vašem Macu během
  instalace — která odpověď zachytí. Napoprvé se prohlížeč zeptá, zda smí otevřít
  **„Lymow Sign-In“**: povolte to a zaškrtněte **Vždy povolit**, aby se už nikdy neptal.
  `install.sh` vypíše `[2b] macOS — Google/Apple sign-in handler registered`.
- Otevření dashboardu **z telefonu nebo jiného počítače** funguje také: Toolkit
  pozná, že nejste přímo na Macu, a zobrazí přihlašovací prohlížeč přímo uvnitř
  dashboardu.

Více podrobností: **[První spuštění a přihlášení](First-Run-and-Sign-In-cs)**.

## Volitelné: ikona aplikace na kliknutí

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Otevřete soubor `.dmg` a přetáhněte aplikaci do složky Aplikace.

## Aby stále běžel

Od verze **v1.44.0** běží Toolkit na macOS jako služba na pozadí, stejně jako na Windows a Linuxu. Spouští se při
startu systému, po zastavení se sám restartuje a nepotřebuje otevřené okno Terminálu. Na tom záleží,
protože **plánovaná sekání a bezpečnostní pojistky fungují jen tehdy, když Toolkit běží**.

Před verzí v1.44.0 běžel jen po dobu, kdy zůstalo otevřené okno Terminálu, a po restartu se nikdy
sám nespustil, takže sledování skončilo bez varování. Pokud máte starší verzi, aktualizace to
napraví.

Mac ale musí zůstat vzhůru, aby mohl sekačku hlídat. Pokud ten váš usíná, zvažte, zda Toolkit raději neprovozovat na
stále zapnutém stroji: na Raspberry Pi, NAS nebo v Home Assistantu. Viz
**[Instalace s Dockerem](Install-Docker-cs)** a
**[Instalace aplikace pro HA (doplněk)](Install-Home-Assistant-cs)**.

Toolkit už nemusí být ve stejné síti jako sekačka — vše kromě
bezplatné cesty Wi-Fi kamery běží přes cloud. Co to znamená pro spotřebu dat kamery, najdete na kartě **[Ovládání](Remote-Tab-cs)**.

## Požadavky

Jen macOS a připojení k internetu. Toolkit potřebuje **Python 3.10 nebo novější** a pomocníka kamery **go2rtc**;
`install.sh` je najde, pokud je máte, a stáhne je, pokud ne — nic se neinstaluje
do systému a nikdy nebudete muset nic shánět sami.

(Apple dodává Python 3.9, který je příliš starý. Instalátor si toho všimne a stáhne podporovanou verzi
do vlastní složky, aniž by sahal na váš systém.)

Odkaz pro přístup mimo domov potřebuje malého pomocníka, který se stahuje stejným způsobem — na pozadí,
s průběhem zapsaným do `vendor/cloudflared/install.log`. Pokud se stahování nedokončí,
Toolkit si pomocníka nainstaluje sám při příštím spuštění (v1.46.3 a novější), takže kvůli vzdálenému přístupu nikdy
nemusíte nic přeinstalovávat. Viz **[Vzdálený přístup a telefon](Remote-Access-and-Phone-cs)**.

Dáváte přednost kontejneru? Použijte místo toho stažení pro **[Docker](Install-Docker-cs)**.

## Aktualizace

Od verze v1.44.0 vám Toolkit oznámí, že vyšla nová verze, a umí ji za vás nainstalovat —
**Nastavení → Aktualizace**, nebo ⚠️ v záhlaví. Chcete-li aktualizovat ručně, stáhněte novější
vydání `lymow-mac` a znovu spusťte `sudo bash install.sh`; přihlášení i zálohy zůstanou zachovány.
Viz **[Aktualizace](Updating-cs)**.

## Odinstalace

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Spusťte jej ze skutečné instalační složky — `/usr/local/lymow-toolkit`, pokud se tam instalátor sám
přesunul. Odstraní službu na pozadí i aplikaci na Ploše, stejně jako soubory.

Viz **[Odinstalace](Uninstalling-cs)**.
