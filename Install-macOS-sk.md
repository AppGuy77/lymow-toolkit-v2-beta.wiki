🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt)

# Inštalácia na macOS

Funguje na Macoch s **Apple Silicon** (séria M / séria A) aj s procesorom **Intel**.

## 1. Stiahnutie a rozbalenie

Z **[najnovšieho vydania](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**
stiahnite **`lymow-mac-vX.Y.Z.tar.gz`** a rozbaľte ho (dvojklikom alebo cez `tar xzf`). Získate
priečinok `lymow-mac`.

## 2. Inštalácia

Otvorte **Terminál**, prejdite príkazom `cd` do tohto priečinka a spustite:

```bash
sudo bash install.sh
```

### Prečo je potrebné `sudo`

Nikto by nemal udeľovať práva správcu bez dôvodu, takže tu je ten presný dôvod.

macOS má funkciu ochrany súkromia s názvom **Prístup k lokálnej sieti**, ktorá aplikáciám bráni
komunikovať s inými zariadeniami vo vašej vlastnej sieti, kým ich neschválite. Živá kamera vašej
kosačky je presne taký prípad: priame spojenie z tohto Macu ku kosačke cez vašu Wi-Fi.

macOS o toto schválenie *žiada* iba pri určitých druhoch spojenia a kamera medzi ne nepatrí.
Ak je Toolkit nainštalovaný ako bežná aplikácia na pozadí, systém jeho spojenie s kosačkou odmietne
ešte skôr, než opustí Mac — hlási sa ako **„No route to host“** — a v Nastaveniach systému nie je
nič, čo by sa dalo zapnúť. Kamera potom zlyháva navždy, hoci sieť funguje bezchybne.

Služby na pozadí nainštalované cez `sudo` tomuto obmedzeniu nepodliehajú. To je celý dôvod.

`sudo` sa používa **iba** na inštaláciu služby na pozadí (v `/Library/LaunchDaemons`) a
aplikácie na ploche. Nič sa nikam neodosiela, žiadny iný softvér sa neinštaluje do systému a
`sudo bash uninstall.sh` to všetko odstráni.

### Môže sa sám presunúť, a je to zámer

Ak ste ho rozbalili v priečinku **Stiahnuté**, **Plocha** alebo **Dokumenty**, inštalátor sa
skopíruje do `/usr/local/lymow-toolkit` a pokračuje odtiaľ. macOS bráni službám na pozadí čítať
z týchto priečinkov — aj ako root — takže Toolkit nainštalovaný v niektorom z nich by sa nikdy
nespustil. Keď sa presúva, oznámi vám to. Skutočná inštalácia sa potom nachádza tam a kópiu, ktorú
ste rozbalili, môžete vymazať.

Inštalátor tiež stiahne malého pomocníka pre kameru **go2rtc** (potrebný pre živú kameru cez Wi-Fi) a podporovanú
verziu **Pythonu**, ak ju váš Mac nemá. Nič iné sa do systému neinštaluje.

## 3. Otvorenie

Toolkit **už beží** — spúšťa sa pri štarte systému a ak sa zastaví, sám sa reštartuje, rovnako
ako verzie pre Windows a Linux.

Dvakrát kliknite na **Lymow Toolkit** na ploche. Otvorí **http://127.0.0.1:8787** a ak je
služba zastavená, najprv ju spustí. Potom pokračujte podľa
**[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**.

Z **iPhonu/iPadu** v tej istej Wi-Fi použite odkaz `http://<your-Mac's-IP>:8787`, ktorý
vypísal `install.sh`, a potom cez QR kód v aplikácii → **Pridať na plochu** si ho uložte ako
tlačidlo aplikácie. (IP adresu nájdete v  → Nastavenia systému → Wi-Fi → Podrobnosti.) Ak sa
macOS opýta, či povoliť prichádzajúce spojenia, kliknite na **Povoliť**.

## Zastavenie

Použite tlačidlo **Vypnúť** v Toolkite, vedľa tlačidla Odhlásiť sa. Najprv sa opýta, pretože kým
je Toolkit vypnutý, kosačku nič nesleduje — žiadne upozornenia, žiadne automatické pokračovanie,
žiadne bezpečnostné automatické pozastavenie.

Znova ho spustíte z aplikácie **Lymow Toolkit** na ploche. Reštart Macu ho tiež spustí znova;
vypnutie ho nedeaktivuje.

## Prihlásenie cez Google alebo Apple

Prihlásenie e-mailom a heslom funguje bez ďalších krokov. **„Prihlásiť sa cez Google“** a **„Prihlásiť sa cez Apple“** potrebujú
prehliadač, ktorý zachytí odpoveď prihlásenia, a `install.sh` vám to nastaví:

- Vytvorí malú pomocnú aplikáciu — **„Lymow Sign-In.app“**, vytvorenú priamo na vašom Macu počas
  inštalácie — ktorá odpoveď zachytí. Pri prvom použití sa prehliadač opýta na povolenie otvoriť
  **„Lymow Sign-In“**: povoľte to a zaškrtnite **Vždy povoliť**, aby sa už nikdy nepýtal.
  `install.sh` vypíše `[2b] macOS — Google/Apple sign-in handler registered`.
- Otvorenie panela **z telefónu alebo iného počítača** funguje tiež: Toolkit si všimne, že
  nie ste priamo na Macu, a namiesto toho zobrazí prihlasovací prehliadač priamo v paneli.

Viac podrobností: **[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**.

## Voliteľné: klikateľná ikona aplikácie

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

Otvorte súbor `.dmg` a presuňte aplikáciu do priečinka Aplikácie.

## Aby stále bežal

Od verzie **v1.44.0** beží na macOS ako služba na pozadí, rovnako ako na Windows a Linuxe. Spúšťa
sa pri štarte systému, po zastavení sa sám reštartuje a nepotrebuje otvorené okno Terminálu. Je to
dôležité, pretože **plánované kosenia a bezpečnostné ochrany fungujú iba vtedy, keď Toolkit beží**.

Pred verziou v1.44.0 bežal iba dovtedy, kým zostalo otvorené okno Terminálu, a po reštarte sa
už nespustil, takže sledovanie sa bez varovania zastavilo. Ak máte staršiu verziu, aktualizácia to
vyrieši.

Mac však musí zostať prebudený, aby mohol ďalej sledovať. Ak sa váš Mac uspáva, zvážte radšej
spustenie na zariadení, ktoré beží nepretržite: Raspberry Pi, NAS alebo Home Assistant. Pozrite
**[Inštalácia cez Docker](Install-Docker-sk)** a
**[Inštalácia aplikácie pre HA (doplnok)](Install-Home-Assistant-sk)**.

Toolkit už nemusí byť v rovnakej sieti ako kosačka — všetko okrem bezplatnej cesty kamery cez
Wi-Fi beží cez cloud. Čo to znamená pre spotrebu dát kamery, nájdete v
**[karte Ovládanie](Remote-Tab-sk)**.

## Požiadavky

Len macOS a pripojenie na internet. Toolkit potrebuje **Python 3.10 alebo novší** a pomocníka pre kameru **go2rtc**;
`install.sh` ich nájde, ak ich máte, a stiahne ich, ak nie — nič sa neinštaluje do systému a
nikdy nemusíte nič zháňať sami.

(Apple dodáva Python 3.9, ktorý je príliš starý. Inštalátor si to všimne a stiahne podporovanú
verziu do vlastného priečinka bez zásahu do systému.)

Prístup mimo domova potrebuje malého pomocníka, ktorý sa sťahuje rovnakým spôsobom — na pozadí,
a čo urobil, sa zapíše do `vendor/cloudflared/install.log`. Ak sa toto sťahovanie nedokončí,
Toolkit si ho nainštaluje sám pri ďalšom spustení (v1.46.3 a novšie), takže kvôli vzdialenému
prístupu nikdy nemusíte nič preinštalovať. Pozrite **[Vzdialený prístup a telefón](Remote-Access-and-Phone-sk)**.

Dávate prednosť kontajneru? Použite namiesto toho **[Docker](Install-Docker-sk)**.

## Aktualizácia

Od verzie v1.44.0 vám Toolkit oznámi, keď vyjde nová verzia, a dokáže ju nainštalovať za vás —
**Nastavenia → Aktualizácie** alebo ⚠️ v hlavičke. Ak chcete radšej aktualizovať ručne, stiahnite
novšie vydanie `lymow-mac` a znova spustite `sudo bash install.sh`; použije vaše prihlásenie a
zálohy. Pozrite **[Aktualizácia](Updating-sk)**.

## Odinštalovanie

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

Spustite ho zo skutočného inštalačného priečinka — `/usr/local/lymow-toolkit`, ak sa tam inštalátor
sám presunul. Odstráni službu na pozadí a aplikáciu na ploche, ako aj súbory.

Pozrite **[Odinštalovanie](Uninstalling-sk)**.
