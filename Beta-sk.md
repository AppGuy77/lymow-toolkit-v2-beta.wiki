🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · **🇸🇰 Slovenčina** · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Táto wiki a jej súbory na stiahnutie patria k BETE v2 Lymow Toolkitu.** Stabilný Toolkit (v1.54.x) má vlastné stránky: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Pre koho je beta určená

v2 je **režim flotily**: prevádzka dvoch a viacerých kosačiek ako jednej. Funguje aj s jednou kosačkou, ale zatiaľ sa odporúča ľuďom s **dvoma a viacerými kosačkami** — tí získajú nové funkcie a práve oni nám môžu povedať, či obstojí. Kto má jednu kosačku, o nič nepríde, ak zostane na stabilnom Toolkite, kým sa v2 nestane stabilným Toolkitom.

## Čo znamená "beta"

- Rad v2 je hotový a otestovaný na vlastnej flotile autora. Teraz potrebuje skutočné flotily, skutočné siete a skutočné chyby.
- Beta zostavenia sa vydávajú v **tomto** repozitári a aktualizujú sa z Toolkitu ako každé vydanie — ale len na novšie bety. Stabilný Toolkit betu nikdy nevidí a beta nikdy nevidí stabilný kanál.
- Keď bude dosť ľudí spokojných, v2 sa stane stabilným Toolkitom a tento beta kanál sa uzavrie. Posledná beta vám povie, kam ísť.

## Čo sa zmení na vašom počítači

- Beta sa **inštaluje cez** váš súčasný Toolkit — rovnaký program, rovnaká služba na pozadí, rovnaký dátový priečinok. Prihlásenie, mapy, nastavenia, plány, história aj teplotné mapy zostávajú.
- **Návrat späť:** znova nainštalujte stabilný Toolkit z https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Dáta zostávajú v oboch smeroch.
- **Home Assistant:** beta je **samostatný repozitár doplnku** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant ju berie ako druhý doplnok s vlastnými dátami, takže sa v nej znova prihlásite, a počas behu bety by ste mali **zastaviť doplnok v1** — oba používajú hostiteľskú sieť na porte 8787. Pozri [Inštalácia — Home Assistant](Install-Home-Assistant-sk).
- **Docker:** beta image je `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Súbory compose v beta balíku naň už ukazujú.
- Pre bety **neexistuje priečinok na Google Drive**; súbory na stiahnutie sú len na stránke vydania.

## Čísla verzií

Bety sú `2.0.0-beta`, potom `2.1.0-beta` pre nové funkcie a `2.0.1-beta` (a tak ďalej) pre opravy — vždy s príponou `-beta`. Upozornenie Toolkitu na aktualizáciu ich zoradí správne.

## Ako nahlásiť problém

1. Otvorte **Pokročilé údaje → Protokol udalostí** a skopírujte riadky okolo danej chvíle — každý príkaz, ktorý Toolkit poslal, každá porucha, ktorú kosačka nahlásila, a každý potvrdený či odmietnutý zápis sú tam uvedené menom.
2. Poznačte si kosačku (názov), čo ste urobili (ktorá stránka, ktoré tlačidlo) a čo ste očakávali.
3. Založte issue: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — alebo napíšte do [skupiny na Facebooku](https://www.facebook.com/share/g/1Jc7YfPStf/).

Bezpečnostné problémy: pozri [Hlásenie chýb a bezpečnosť](Reporting-Bugs-and-Security-sk).

## Známe obmedzenia tejto bety

- Mriežka kamier na mape spúšťa na vašom počítači jedno prenosové relé na kameru; veľmi veľká flotila na malom zariadení (Pi) môže mať s mnohými WiFi kamerami naraz ťažkosti.
- Kosačky v inej lokalite sa zobrazia len vtedy, keď je v hlavičke zvolená tá lokalita (alebo "Všetky lokality").
- Plán vytvorený v režime flotily sa ukladá pre každú kosačku zvlášť; vymazanie vlastnej kópie kosačky ju z plánu odoberie.
