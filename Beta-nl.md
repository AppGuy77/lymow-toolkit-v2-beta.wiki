🌐 [🇬🇧 English](Beta) · **🇳🇱 Nederlands** · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Deze wiki en de downloads hier zijn voor de v2 BETA van de Lymow Toolkit.** De stabiele Toolkit (v1.54.x) heeft zijn eigen pagina's: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Voor wie de beta is

v2 is **vlootmodus**: twee of meer maaiers als één geheel besturen. Het werkt ook met één maaier, maar voorlopig is het aanbevolen voor mensen met **twee of meer maaiers** — zij krijgen de nieuwe functies en zij kunnen ons vertellen of het standhoudt. Wie één maaier heeft mist niets door op de stabiele Toolkit te blijven tot v2 de stabiele Toolkit wordt.

## Wat "beta" betekent

- De v2-lijn is compleet en getest op de vloot van de auteur. Nu heeft hij echte vloten, echte netwerken en echte fouten nodig.
- Betabuilds worden op **deze** repository gepubliceerd en updaten vanuit de Toolkit zoals elke release — maar alleen naar nieuwere beta's. De stabiele Toolkit ziet nooit een beta, en een beta ziet nooit het stabiele kanaal.
- Zodra genoeg mensen er tevreden mee zijn, wordt v2 de stabiele Toolkit en sluit dit betakanaal. De laatste beta vertelt u waar u heen moet.

## Wat er op uw machine verandert

- De beta **installeert over** uw huidige Toolkit heen — hetzelfde programma, dezelfde achtergrondservice, dezelfde datamap. Uw aanmelding, kaarten, instellingen, schema's, geschiedenis en heatmaps blijven bewaard.
- **Teruggaan:** installeer de stabiele Toolkit opnieuw vanaf https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Uw gegevens blijven in beide richtingen bewaard.
- **Home Assistant:** de beta is een **aparte add-on-repository** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant ziet hem als een tweede add-on met eigen gegevens, dus u meldt zich daarin opnieuw aan, en u moet de **v1-add-on stoppen** zolang de beta draait — beide gebruiken het hostnetwerk op poort 8787. Zie [Installatie — Home Assistant](Install-Home-Assistant-nl).
- **Docker:** de beta-image is `ghcr.io/appguy77/lymow-toolkit-v2-beta`. De compose-bestanden in de betabundel wijzen er al naar.
- Er is **geen Google Drive-map** voor beta's; downloads staan alleen op de releasepagina.

## Versienummers

Beta's zijn `2.0.0-beta`, daarna `2.1.0-beta` voor nieuwe functies en `2.0.1-beta` (enzovoort) voor fixes — altijd met het achtervoegsel `-beta`. De updatemelding van de Toolkit sorteert ze correct.

## Een probleem melden

1. Open **Geavanceerde gegevens → Gebeurtenislog** en kopieer de regels rond het tijdstip — elk commando dat de Toolkit stuurde, elke fout die de maaier meldde en elke schrijfactie die hij bevestigde of weigerde staat er met naam.
2. Noteer de maaier (naam), wat u deed (welke pagina, welke knop) en wat u verwachtte.
3. Open een issue: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — of plaats het in de [Facebookgroep](https://www.facebook.com/share/g/1Jc7YfPStf/).

Beveiligingsproblemen: zie [Bugs en beveiliging melden](Reporting-Bugs-and-Security-nl).

## Bekende beperkingen in deze beta

- Het cameraraster op de kaart draait per camera een relay op uw computer; een heel grote vloot op een klein apparaat (een Pi) kan moeite hebben met veel WiFi-camera's tegelijk.
- Maaiers op een andere locatie zijn alleen zichtbaar wanneer die locatie (of "Alle locaties") in de koptekst is gekozen.
- Een schema dat in vlootmodus is gemaakt wordt per maaier opgeslagen; de eigen kopie van een maaier verwijderen haalt die maaier eruit.
