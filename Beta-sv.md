🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · **🇸🇪 Svenska** · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Den här wikin och dess nedladdningar gäller v2-BETAN av Lymow Toolkit.** Den stabila verktygslådan (v1.54.x) har sina egna sidor: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Vem betan är till för

v2 är **flottläge**: att köra två eller fler klippare som en. Det fungerar också med en enda klippare, men rekommenderas tills vidare till dem som har **två eller fler klippare** — de får de nya funktionerna och det är de som kan berätta om det håller. Med en klippare förlorar du inget på att stanna på den stabila verktygslådan tills v2 blir den stabila verktygslådan.

## Vad "beta" betyder

- v2-linjen är komplett och testad på författarens egen flotta. Nu behöver den riktiga flottor, riktiga nätverk och riktiga misstag.
- Betabyggen publiceras på **det här** förrådet och uppdateras inifrån verktygslådan som vilken version som helst — men bara till nyare betor. Den stabila verktygslådan ser aldrig en beta, och en beta ser aldrig den stabila kanalen.
- När tillräckligt många är nöjda blir v2 den stabila verktygslådan och den här betakanalen stängs. Den sista betan talar om vart du ska.

## Vad som ändras på din dator

- Betan **installeras ovanpå** din nuvarande verktygslåda — samma program, samma bakgrundstjänst, samma datamapp. Din inloggning, kartor, inställningar, scheman, historik och värmekartor behålls.
- **Gå tillbaka:** installera den stabila verktygslådan igen från https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Dina data behålls åt båda håll.
- **Home Assistant:** betan är ett **separat tilläggsförråd** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant behandlar det som ett andra tillägg med egna data, så du loggar in igen i det, och du bör **stoppa v1-tillägget** medan betan körs — båda använder värdnätverket på port 8787. Se [Installation — Home Assistant](Install-Home-Assistant-sv).
- **Docker:** beta-avbilden är `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Compose-filerna i betapaketet pekar redan på den.
- Det finns **ingen Google Drive-mapp** för betor; nedladdningar finns bara på versionssidan.

## Versionsnummer

Betor heter `2.0.0-beta`, sedan `2.1.0-beta` för nya funktioner och `2.0.1-beta` (och så vidare) för rättningar — alltid med suffixet `-beta`. Verktygslådans uppdateringsnotis sorterar dem rätt.

## Så rapporterar du ett problem

1. Öppna **Avancerade data → Händelselogg** och kopiera raderna kring tidpunkten — varje kommando verktygslådan skickade, varje fel klipparen rapporterade och varje skrivning den bekräftade eller avvisade finns där med namn.
2. Notera klipparen (namn), vad du gjorde (vilken sida, vilken knapp) och vad du förväntade dig.
3. Öppna ett ärende: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — eller skriv i [Facebook-gruppen](https://www.facebook.com/share/g/1Jc7YfPStf/).

Säkerhetsproblem: se [Rapportera buggar och säkerhet](Reporting-Bugs-and-Security-sv).

## Kända begränsningar i den här betan

- Kartans kamerarutnät kör ett relä per kamera på din dator; en mycket stor flotta på en liten maskin (en Pi) kan få svårt med många WiFi-kameror samtidigt.
- Klippare på en annan plats visas bara när den platsen (eller "Alla platser") är vald i sidhuvudet.
- Ett schema som skapats i flottläge lagras per klippare; tar du bort en klippares egen kopia tas den klipparen bort från det.
