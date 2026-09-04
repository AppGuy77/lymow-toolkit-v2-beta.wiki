🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · **🇨🇿 Čeština** · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Tato wiki a její soubory ke stažení patří k BETĚ v2 Lymow Toolkitu.** Stabilní Toolkit (v1.54.x) má vlastní stránky: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Pro koho je beta určena

v2 je **režim flotily**: provoz dvou a více sekaček jako jedné. Funguje i s jednou sekačkou, ale zatím je doporučena lidem se **dvěma a více sekačkami** — ti získají nové funkce a právě oni nám mohou říct, zda obstojí. Kdo má jednu sekačku, o nic nepřijde, když zůstane na stabilním Toolkitu, dokud se v2 nestane stabilním Toolkitem.

## Co znamená "beta"

- Řada v2 je hotová a otestovaná na vlastní flotile autora. Teď potřebuje skutečné flotily, skutečné sítě a skutečné chyby.
- Beta sestavení se vydávají v **tomto** repozitáři a aktualizují se z Toolkitu jako každé vydání — ale jen na novější bety. Stabilní Toolkit betu nikdy nevidí a beta nikdy nevidí stabilní kanál.
- Až bude dost lidí spokojeno, v2 se stane stabilním Toolkitem a tento beta kanál se uzavře. Poslední beta vám řekne, kam jít.

## Co se změní na vašem počítači

- Beta se **instaluje přes** váš stávající Toolkit — stejný program, stejná služba na pozadí, stejná datová složka. Přihlášení, mapy, nastavení, plány, historie i teplotní mapy zůstávají.
- **Návrat zpět:** znovu nainstalujte stabilní Toolkit z https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Data zůstávají v obou směrech.
- **Home Assistant:** beta je **samostatný repozitář doplňku** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant ji bere jako druhý doplněk s vlastními daty, takže se v ní znovu přihlásíte, a po dobu běhu bety byste měli **zastavit doplněk v1** — oba používají hostitelskou síť na portu 8787. Viz [Instalace — Home Assistant](Install-Home-Assistant-cs).
- **Docker:** beta image je `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Soubory compose v beta balíčku na něj již ukazují.
- Pro bety **neexistuje složka na Google Drive**; soubory ke stažení jsou jen na stránce vydání.

## Čísla verzí

Bety jsou `2.0.0-beta`, pak `2.1.0-beta` pro nové funkce a `2.0.1-beta` (a tak dále) pro opravy — vždy s příponou `-beta`. Upozornění Toolkitu na aktualizaci je řadí správně.

## Jak nahlásit problém

1. Otevřete **Pokročilá data → Protokol událostí** a zkopírujte řádky kolem dané chvíle — každý příkaz, který Toolkit poslal, každá závada, kterou sekačka nahlásila, a každý potvrzený či odmítnutý zápis tam jsou uvedeny jménem.
2. Poznamenejte si sekačku (název), co jste udělali (která stránka, které tlačítko) a co jste očekávali.
3. Založte issue: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — nebo napište do [skupiny na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/).

Bezpečnostní problémy: viz [Hlášení chyb a bezpečnost](Reporting-Bugs-and-Security-cs).

## Známá omezení této bety

- Mřížka kamer na mapě spouští na vašem počítači jedno přenosové relé na kameru; velmi velká flotila na malém zařízení (Pi) může mít s mnoha WiFi kamerami najednou potíže.
- Sekačky v jiné lokalitě se zobrazí jen tehdy, když je v záhlaví zvolena ta lokalita (nebo "Všechny lokality").
- Plán vytvořený v režimu flotily se ukládá pro každou sekačku zvlášť; smazání vlastní kopie sekačky ji z plánu odebere.
