🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · **🇪🇪 Eesti** · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**See wiki ja selle allalaadimised on Lymow Toolkiti v2 BEETA jaoks.** Stabiilsel tööriistakomplektil (v1.54.x) on oma lehed: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Kellele beeta on mõeldud

v2 on **pargirežiim**: kahe või enama niiduki kasutamine ühena. See töötab ka ühe niidukiga, kuid praegu soovitatakse seda neile, kellel on **kaks või enam niidukit** — nemad saavad uued funktsioonid ja nemad saavad öelda, kas see peab vastu. Ühe niiduki omanik ei kaota midagi, jäädes stabiilse Toolkiti juurde, kuni v2 saab stabiilseks tööriistakomplektiks.

## Mida "beeta" tähendab

- v2 liin on valmis ja autori enda pargis testitud. Nüüd vajab see päris parke, päris võrke ja päris vigu.
- Beetaehitused avaldatakse **selles** hoidlas ja uuenevad tööriistakomplekti seest nagu iga väljalase — kuid ainult uuematele beetadele. Stabiilne tööriistakomplekt ei näe kunagi beetat ja beeta ei näe kunagi stabiilset kanalit.
- Kui piisavalt inimesi on rahul, saab v2-st stabiilne tööriistakomplekt ja see beetakanal suletakse. Viimane beeta ütleb, kuhu edasi minna.

## Mis sinu masinas muutub

- Beeta **paigaldatakse praeguse** tööriistakomplekti peale — sama programm, sama taustateenus, sama andmekaust. Sisselogimine, kaardid, seaded, ajakavad, ajalugu ja soojuskaardid säilivad.
- **Tagasi minemine:** paigalda stabiilne tööriistakomplekt uuesti aadressilt https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Andmed säilivad mõlemas suunas.
- **Home Assistant:** beeta on **eraldi lisandmoodulite hoidla** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant käsitleb seda teise lisandmoodulina oma andmetega, seega logid selles uuesti sisse ja **peata v1 lisandmoodul** beeta töötamise ajaks — mõlemad kasutavad hostivõrku pordil 8787. Vaata [Paigaldus — Home Assistant](Install-Home-Assistant-et).
- **Docker:** beeta tõmmis on `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Beetapaketi compose-failid viitavad sellele juba.
- Beetade jaoks **pole Google Drive'i kausta**; allalaadimised on ainult väljalasete lehel.

## Versiooninumbrid

Beetad on `2.0.0-beta`, seejärel `2.1.0-beta` uute funktsioonide ja `2.0.1-beta` (ja nii edasi) paranduste jaoks — alati sufiksiga `-beta`. Tööriistakomplekti uuendusteade järjestab need õigesti.

## Kuidas probleemist teatada

1. Ava **Täpsemad andmed → Sündmuste logi** ja kopeeri juhtumi aja ümber olevad read — iga tööriistakomplekti saadetud käsk, iga niiduki teatatud viga ja iga kinnitatud või tagasi lükatud kirjutus on seal nimeliselt.
2. Pane kirja niiduk (nimi), mida sa tegid (milline leht, milline nupp) ja mida ootasid.
3. Ava teema: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — või postita [Facebooki gruppi](https://www.facebook.com/share/g/1Jc7YfPStf/).

Turvaprobleemid: vaata [Vigadest ja turvalisusest teatamine](Reporting-Bugs-and-Security-et).

## Selle beeta teadaolevad piirangud

- Kaardi kaameraruudustik käivitab sinu arvutis ühe edastuse kaamera kohta; väga suur park väikesel seadmel (Pi) võib paljude WiFi-kaameratega korraga hätta jääda.
- Teise asukoha niidukid kuvatakse ainult siis, kui see asukoht (või "Kõik asukohad") on päises valitud.
- Pargirežiimis loodud ajakava salvestatakse niiduki kaupa; niiduki oma koopia kustutamine eemaldab selle niiduki ajakavast.
