🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Wiki Lymow Toolkit v2 Beta

Bezplatný doplňkový dashboard pro robotickou sekačku **Lymow One**. Spustíte ho na vlastním
počítači, přihlásíte se **svým vlastním účtem Lymow** a on ovládá vaši skutečnou sekačku — a navíc
umí spoustu věcí, které oficiální aplikace neumí: skutečný plánovač, kalendář s historií sekání,
mapu čerstvosti jednotlivých zón, teplotní mapy RTK a rádiového spojení a bezpečnostní pojistky, které
sekačku samy pozastaví a zase rozjedou.

> **Nezávislý komunitní projekt — není spojen s firmou Lymow, není jí schválen ani podporován.**
> Názvy „Lymow“ a „Lymow One“ se používají jen k popisu toho, s čím projekt funguje.

> **🧪 Toto je BETA v2 — režim flotily.** Zatím doporučena lidem se **dvěma a více sekačkami**. Nejprve si
> přečtěte **[Beta](Beta-cs)**: co se změní na vašem počítači, jak se vrátit zpět, jak nahlásit problém. Stabilní
> Toolkit je na https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Stáhnout nejnovější betu](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Než začnete

Tento software ovládá **skutečný stroj s rotujícími noži** a je poskytován **bez jakékoli
záruky**. Přečtěte si prosím **[Bezpečnost a vyloučení odpovědnosti](Safety-and-Disclaimer-cs)** — je to krátké.

---

## Zprovozněte ho za 5 minut

1. **Nainstalujte ho** — níže vyberte svou platformu.
2. **Otevřete dashboard** v prohlížeči, obvykle na adrese `http://localhost:8787` (nebo z telefonu
   `http://<that-computer's-IP>:8787`, tedy IP adresa toho počítače).
3. **Nastavte heslo k dashboardu** a pak se **přihlaste svým účtem Lymow** — stejným e-mailem a
   heslem (nebo účtem Google), které používáte v oficiální aplikaci Lymow.
4. **Nechte ho běžet.** Plánování, bezpečnostní pojistky i záznam historie běží *z vašeho
   počítače*. Karta prohlížeče otevřená zůstat **nemusí** — program ale běžet musí.
   Každý instalátor ho umí nastavit jako trvale běžící službu na pozadí.

Podrobný návod: **[První spuštění a přihlášení](First-Run-and-Sign-In-cs)**

---

## Návody k instalaci

| Platforma | Návod | Co stáhnout |
|---|---|---|
| 🪟 **Windows 10/11** | **[Instalace na Windows](Install-Windows-cs)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel nebo Apple Silicon) | **[Instalace na macOS](Install-macOS-cs)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Instalace na Linuxu](Install-Linux-cs)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (libovolný OS, NAS, Pi) | **[Instalace přes Docker](Install-Docker-cs)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Instalace aplikace pro HA (doplněk)](Install-Home-Assistant-cs)** | Repozitář obchodu s aplikacemi |

Dále: **[Aktualizace](Updating-cs)** · **[Odinstalace](Uninstalling-cs)**

---

## Režim flotily (v2)

Provoz dvou a více sekaček jako jedné: **[Režim flotily](Fleet-Mode-cs)** — lokality, mapa flotily, ovládání flotily, karty pro jednotlivé sekačky, kalendář flotily, mřížka kamer a rozesílání nastavení.

## Používání — pět karet

Dashboard má pět karet. Každá má zde vlastní stránku:

| Karta | Co na ní najdete |
|---|---|
| 📊 **[Přehled](Overview-Tab-cs)** | Živý stav, mapa, překryvné vrstvy a ovládání Sekat / Pozastavit / Do stanice |
| 📷 **[Ovládání](Remote-Tab-cs)** | Živá kamera, ruční řízení, roztočení nožů, LED, zapnutí/vypnutí 4G |
| 🗓️ **[Kalendář a plánování](Calendar-and-Scheduling-cs)** | Kalendář historie sekání, čerstvost a plánovač |
| 📜 **[Pokročilá data](Advanced-Data-Tab-cs)** | Protokol událostí, diagnostika, záznamy RTK, exporty |
| ⚙️ **[Nastavení](Settings-Tab-cs)** | Bezpečnostní pojistky, zálohy map, účet, noční světla, **časové pásmo**, jednotky, vzdálený přístup |

## Jděte hlouběji

- **[Nastavení sekání vysvětleno](Cutting-Settings-Explained-cs)** — výška, rychlost, vzor, pořadí
  sekání, rozestup a jediné pravidlo, které rozhoduje, zda nastavení platí pro zónu, nebo globálně.
- **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-cs)** — přejmenování zón, sekání napříč dvěma mapami,
  zálohování a obnova, kopírování mapy na druhou sekačku.
- **[Teplotní mapy RTK a spojení](RTK-and-Link-Heat-Maps-cs)** — najděte hluchá místa, umístěte základnovou stanici RTK
  a automaticky odhalte náhodné výpadky.
- **[Bezpečnostní pojistky a automatické obnovení](Safety-Guards-and-Auto-Recovery-cs)** — co sekačku
  pozastaví, co za vás vymaže poruchy a co záměrně neudělá.
- **[Vzdálený přístup a váš telefon](Remote-Access-and-Phone-cs)** — trvalý odkaz, QR
  kód a jak si ho přidat na plochu jako aplikaci.

## 📖 Vestavěný slovníček

Každý pojem v aplikaci je vysvětlen **přímo v aplikaci** — klepněte na **📖** vedle čísla verze. Je rozdělen podle
karet, dá se v něm hledat, rozepisuje každou zkratku, vysvětluje, co dělají jednotlivé možnosti každého nastavení, a pokrývá
všech 113 chybových a varovných kódů sekačky. Otevře se na kartě, na které se právě nacházíte.

## Když něco nefunguje

- **[Řešení potíží](Troubleshooting-cs)** — začněte zde.
- **[Časté otázky](FAQ-cs)** — otázky, které se objevují nejčastěji.
- **[Hlášení chyb a bezpečnostních problémů](Reporting-Bugs-and-Security-cs)** — jak hlásit a
  co nikdy nevkládat veřejně.
- **[Historie verzí](Release-History)** — co se změnilo, od nejnovějšího.

---

## ☕ Příspěvky

Pokud je pro vás Toolkit užitečný, můžete jeho vývoj podpořit na
**<https://ko-fi.com/lymow_toolkit>**.

Je a vždy bude zdarma — příspěvky potěší, ale nikdy se neočekávají.

## Komunita

👉 **Skupina na Facebooku:** https://www.facebook.com/share/g/1Jc7YfPStf/

Otázky, nápady na funkce i „stalo se to taky vám?“ patří právě tam. Hlášení chyb je
lepší zadat jako [issue](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Poděkování

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — integrace Home Assistant
pro Lymow One a autoritativní reference protokolu zařízení, na kterém tento
projekt stojí. Velký dík tomuto projektu a jeho autorům.
