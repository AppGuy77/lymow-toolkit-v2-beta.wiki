🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt)

# Lymow Toolkit v2 Beta

**Tämä wiki ja sen lataukset koskevat Lymow Toolkitin v2-BETAA.** Vakaalla Toolkitilla (v1.54.x) on omat sivunsa: https://github.com/AppGuy77/lymow-toolkit-downloads/wiki

## Kenelle beta on

v2 on **laivastotila**: kahden tai useamman leikkurin ajaminen yhtenä. Se toimii myös yhdellä leikkurilla, mutta toistaiseksi sitä suositellaan niille, joilla on **kaksi tai useampi leikkuri** — he saavat uudet ominaisuudet, ja he voivat kertoa meille, kestääkö se. Yhden leikkurin käyttäjä ei menetä mitään pysymällä vakaassa Toolkitissa, kunnes v2:sta tulee vakaa Toolkit.

## Mitä "beta" tarkoittaa

- v2-linja on valmis ja testattu tekijän omalla laivastolla. Nyt se tarvitsee oikeita laivastoja, oikeita verkkoja ja oikeita virheitä.
- Betaversiot julkaistaan **tässä** arkistossa ja päivittyvät Toolkitin sisältä kuten mikä tahansa julkaisu — mutta vain uudempiin betoihin. Vakaa Toolkit ei koskaan näe betaa, eikä beta koskaan näe vakaata kanavaa.
- Kun riittävän moni on tyytyväinen, v2:sta tulee vakaa Toolkit ja tämä betakanava sulkeutuu. Viimeinen beta kertoo, minne siirtyä.

## Mikä koneellasi muuttuu

- Beta **asentuu nykyisen** Toolkitin päälle — sama ohjelma, sama taustapalvelu, sama datakansio. Kirjautuminen, kartat, asetukset, aikataulut, historia ja lämpökartat säilyvät.
- **Paluu:** asenna vakaa Toolkit uudelleen osoitteesta https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest. Tietosi säilyvät molempiin suuntiin.
- **Home Assistant:** beta on **erillinen lisäosa-arkisto** (https://github.com/AppGuy77/lymow-toolkit-v2-beta). Home Assistant käsittelee sitä toisena lisäosana, jolla on omat tietonsa, joten kirjaudut siihen uudelleen, ja **pysäytä v1-lisäosa** betan ollessa käynnissä — molemmat käyttävät isäntäverkkoa portissa 8787. Katso [Asennus — Home Assistant](Install-Home-Assistant-fi).
- **Docker:** betan image on `ghcr.io/appguy77/lymow-toolkit-v2-beta`. Betapaketin compose-tiedostot osoittavat siihen jo valmiiksi.
- Betoille **ei ole Google Drive -kansiota**; lataukset ovat vain julkaisusivulla.

## Versionumerot

Betat ovat `2.0.0-beta`, sitten `2.1.0-beta` uusille ominaisuuksille ja `2.0.1-beta` (ja niin edelleen) korjauksille — aina `-beta`-päätteellä. Toolkitin päivitysilmoitus järjestää ne oikein.

## Ongelmasta ilmoittaminen

1. Avaa **Lisätiedot → Tapahtumaloki** ja kopioi rivit tapahtuman ajankohdan ympäriltä — jokainen Toolkitin lähettämä komento, jokainen leikkurin ilmoittama vika ja jokainen vahvistettu tai hylätty kirjoitus on siellä nimeltä.
2. Merkitse muistiin leikkuri (nimi), mitä teit (mikä sivu, mikä painike) ja mitä odotit.
3. Avaa ilmoitus: https://github.com/AppGuy77/lymow-toolkit-v2-beta/issues — tai kirjoita [Facebook-ryhmään](https://www.facebook.com/share/g/1Jc7YfPStf/).

Tietoturvaongelmat: katso [Virheiden ja tietoturvan ilmoittaminen](Reporting-Bugs-and-Security-fi).

## Tämän betan tunnetut rajoitukset

- Kartan kameraruudukko ajaa yhden välityksen kameraa kohden tietokoneellasi; hyvin suuri laivasto pienellä laitteella (Pi) voi kärsiä monesta WiFi-kamerasta kerralla.
- Toisen sijainnin leikkurit näkyvät vain, kun se sijainti (tai "Kaikki sijainnit") on valittu yläpalkissa.
- Laivastotilassa luotu aikataulu tallennetaan leikkurikohtaisesti; leikkurin oman kopion poistaminen poistaa sen leikkurin aikataulusta.
