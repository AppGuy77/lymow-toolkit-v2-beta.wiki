🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt)

# Wiki Lymow Toolkit v2 Beta

Bezplatný doplnkový panel pre robotickú kosačku **Lymow One**. Spustíte ho na vlastnom
počítači, prihlásite sa **svojím vlastným účtom Lymow** a on ovláda vašu skutočnú kosačku — a navyše
zvláda množstvo vecí, ktoré oficiálna aplikácia nedokáže: skutočný plánovač, kalendár histórie kosenia,
mapu čerstvosti jednotlivých zón, teplotné mapy RTK a rádiového spojenia a bezpečnostné ochrany, ktoré
kosačku samy pozastavia a znova rozbehnú.

> **Nezávislý komunitný projekt — nie je prepojený s firmou Lymow, nie je ňou schválený ani podporovaný.**
> Názvy „Lymow“ a „Lymow One“ sa používajú len na opis toho, s čím program funguje.

> **🧪 Toto je BETA v2 — režim flotily.** Zatiaľ odporúčaná ľuďom s **dvoma a viacerými kosačkami**. Najprv si
> prečítajte **[Beta](Beta-sk)**: čo sa zmení na vašom počítači, ako sa vrátiť späť, ako nahlásiť problém. Stabilný
> Toolkit je na https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

**[⬇️ Stiahnuť najnovšiu betu](https://github.com/AppGuy77/lymow-toolkit-v2-beta/releases/latest)**

---

## ⚠️ Skôr než začnete

Tento softvér ovláda **skutočný stroj s rotujúcimi nožmi** a poskytuje sa **bez akejkoľvek
záruky**. Prečítajte si, prosím, **[Bezpečnosť a vyhlásenie](Safety-and-Disclaimer-sk)** — je to krátke.

---

## Rozbehnite to za 5 minút

1. **Nainštalujte ho** — nižšie si vyberte svoju platformu.
2. **Otvorte panel** v prehliadači, zvyčajne `http://localhost:8787` (alebo
   `http://<that-computer's-IP>:8787` z telefónu).
3. **Nastavte heslo panela** a potom sa **prihláste svojím účtom Lymow** — rovnakým e-mailom a
   heslom (alebo účtom Google), aké používate v oficiálnej aplikácii Lymow.
4. **Nechajte ho bežať.** Plánovanie, bezpečnostné ochrany aj zaznamenávanie histórie bežia *z vášho
   počítača*. Karta prehliadača **nemusí** zostať otvorená — program však bežať musí.
   Každý inštalátor ho vie nastaviť ako stále bežiacu službu na pozadí.

Podrobný postup: **[Prvé spustenie a prihlásenie](First-Run-and-Sign-In-sk)**

---

## Návody na inštaláciu

| Platforma | Návod | Čo sťahujete |
|---|---|---|
| 🪟 **Windows 10/11** | **[Inštalácia na Windows](Install-Windows-sk)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS** (Intel alebo Apple Silicon) | **[Inštalácia na macOS](Install-macOS-sk)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[Inštalácia na Linux](Install-Linux-sk)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker** (ľubovoľný OS, NAS, Pi) | **[Inštalácia cez Docker](Install-Docker-sk)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[Inštalácia aplikácie pre HA (doplnok)](Install-Home-Assistant-sk)** | Repozitár obchodu s aplikáciami |

Ďalej: **[Aktualizácia](Updating-sk)** · **[Odinštalovanie](Uninstalling-sk)**

---

## Režim flotily (v2)

Prevádzka dvoch a viacerých kosačiek ako jednej: **[Režim flotily](Fleet-Mode-sk)** — lokality, mapa flotily, ovládanie flotily, karty pre jednotlivé kosačky, kalendár flotily, mriežka kamier a rozosielanie nastavení.

## Používanie — päť kariet

Panel má päť kariet. Každá má tu svoju vlastnú stránku:

| Karta | Čo na nej nájdete |
|---|---|
| 📊 **[Prehľad](Overview-Tab-sk)** | Živý stav, mapa, prekrytia a ovládacie prvky Kosiť / Pozastaviť / Do stanice |
| 📷 **[Ovládanie](Remote-Tab-sk)** | Živá kamera, ručné riadenie, otáčanie nožov, LED, zapnutie/vypnutie 4G |
| 🗓️ **[Kalendár a plánovanie](Calendar-and-Scheduling-sk)** | Kalendár histórie kosenia, čerstvosť zón a plánovač |
| 📜 **[Rozšírené údaje](Advanced-Data-Tab-sk)** | Denník udalostí, diagnostika, záznamy RTK, exporty |
| ⚙️ **[Nastavenia](Settings-Tab-sk)** | Bezpečnostné ochrany, zálohy mapy, účet, nočné svetlá, **časové pásmo**, jednotky, vzdialený prístup |

## Do hĺbky

- **[Nastavenia kosenia vysvetlené](Cutting-Settings-Explained-sk)** — výška, rýchlosť, vzor, poradie
  kosenia, rozostup a jediné pravidlo, ktoré rozhoduje o tom, či je nastavenie pre zónu alebo globálne.
- **[Mapy, zóny a zálohy](Maps-Zones-and-Backups-sk)** — premenovanie zón, kosenie na dvoch mapách,
  zálohovanie a obnovenie, kopírovanie mapy na druhú kosačku.
- **[Teplotné mapy RTK a spojenia](RTK-and-Link-Heat-Maps-sk)** — nájdite hluché miesta, umiestnite základňovú stanicu RTK
  a automaticky zachyťte náhodné výpadky.
- **[Bezpečnostné ochrany a automatické obnovenie](Safety-Guards-and-Auto-Recovery-sk)** — čo kosačku
  pozastaví, čo za vás vymaže chyby a čo zámerne neurobí.
- **[Vzdialený prístup a váš telefón](Remote-Access-and-Phone-sk)** — trvalý odkaz, QR
  kód a ako si ho pridať na domovskú obrazovku ako aplikáciu.

## 📖 Vstavaný slovník pojmov

Každý pojem v aplikácii je vysvetlený **priamo v aplikácii** — ťuknite na **📖** vedľa čísla verzie. Slovník je rozdelený podľa
kariet, dá sa v ňom vyhľadávať, rozpisuje každú skratku, vysvetľuje, čo robia jednotlivé možnosti každého nastavenia, a pokrýva
všetkých 113 chybových a varovných kódov kosačky. Otvorí sa na karte, na ktorej sa práve nachádzate.

## Keď niečo nefunguje

- **[Riešenie problémov](Troubleshooting-sk)** — začnite tu.
- **[Často kladené otázky](FAQ-sk)** — otázky, ktoré sa objavujú najčastejšie.
- **[Hlásenie chýb a bezpečnostných problémov](Reporting-Bugs-and-Security-sk)** — ako nahlásiť problém a
  čo nikdy nevkladať verejne.
- **[História vydaní](Release-History)** — čo sa zmenilo, najnovšie navrchu.

---

## ☕ Príspevky

Ak je pre vás Toolkit užitočný, môžete jeho vývoj podporiť na
**<https://ko-fi.com/lymow_toolkit>**.

Je a vždy bude bezplatný — príspevky potešia, ale nikdy sa neočakávajú.

## Komunita

👉 **Skupina na Facebooku:** https://www.facebook.com/share/g/1Jc7YfPStf/

Otázky, nápady na funkcie aj „stalo sa to aj vám?“ patria práve tam. Hlásenia chýb je
lepšie posielať ako [issues](https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues/new/choose).

## Poďakovanie

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** — integrácia Home Assistant
pre Lymow One a smerodajná referencia protokolu zariadenia, na ktorom je tento
projekt postavený. Veľká vďaka tomuto projektu a jeho autorom.
