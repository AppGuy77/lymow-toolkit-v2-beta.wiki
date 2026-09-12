🌐 [🇬🇧 English](Fleet-Mode) · [🇳🇱 Nederlands](Fleet-Mode-nl) · [🇩🇪 Deutsch](Fleet-Mode-de) · [🇫🇷 Français](Fleet-Mode-fr) · [🇪🇸 Español](Fleet-Mode-es) · [🇩🇰 Dansk](Fleet-Mode-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Fleet-Mode-sv) · [🇨🇿 Čeština](Fleet-Mode-cs) · [🇸🇰 Slovenčina](Fleet-Mode-sk) · [🇭🇺 Magyar](Fleet-Mode-hu) · [🇪🇪 Eesti](Fleet-Mode-et) · [🇱🇻 Latviešu](Fleet-Mode-lv) · [🇱🇹 Lietuvių](Fleet-Mode-lt) · [🇮🇹 Italiano](Fleet-Mode-it) · [🇵🇹 Português](Fleet-Mode-pt)

# Laivastotila

Laivastotila ajaa **kahta tai useampaa leikkuria yhtenä**. Se on syy v2:n olemassaoloon. Kaikki tässä vaatii yläpalkin 🚜-kytkimen, joka näkyy vain, kun Lymow-tililläsi on useampi kuin yksi leikkuri.

## Kytkin

🚜 yläpalkissa. **Päällä:** jokainen valitun sijainnin leikkuri näkyy yhdellä kartalla ja leikkuun ohjaimet vaikuttavat laivastoon. **Pois:** yhden leikkurin Toolkit täsmälleen kuten ennen, leikkurivalitsin yläpalkissa. Valinta muistetaan palvelimella, joten se säilyy uudelleenkäynnistyksissä, muissa selaimissa ja päivityksissä.

## Sijainnit

**Asetukset → Sijainnit.** Luo nimettyjä paikkoja ("Koti", "Vuokramökki") ja liitä jokainen leikkuri johonkin. Yläpalkin leikkurivalitsimesta tulee laivastotilassa **sijaintivalitsin**: kartta, kamerat, laivastovalitsimet ja jokainen leikkurivalitsin näyttävät vain sen sijainnin leikkurit. "Kaikki sijainnit" näyttää jokaisen leikkurin. Liittämätön leikkuri näkyy vain kohdassa "Kaikki sijainnit".

**Asetukset → Aikavyöhyke → Sijaintien aikavyöhykkeet:** jokaisella sijainnilla voi olla oma vyöhyke. Ajastetut leikkuut, yövalo ja sen paikan leikkureiden virallisen sovelluksen aikataulut noudattavat sitä. Jätä sijainti asetukseen "Toolkitin aikavyöhyke" käyttääksesi yllä olevaa vyöhykettä; ilman sijainteja se yksi vyöhyke kattaa jokaisen leikkurin.

## Laivastokartta

Jokaisen leikkurin alueet yhdellä kartalla, jokaisen leikkurin ääriviiva **omalla värillään**, lisäksi sen live-sijainti leikatessa tai telakka levossa. Kartta zoomaa sijaintiin avattaessa. Päälle kytkemäsi kerrokset — leikattu alue, tuoreus, tarkkuuslämpö, yhteyslämpö — piirretään jokaiselle leikkurille. Leikattu alue ja tuoreus tulevat jokaisen leikkurin omasta pilvihistoriasta, joten jokainen asennus näyttää saman kuvan.

**Leikkurien värit:** leikkurin nimen vieressä oleva piste koosteessa on värivalitsin. Toisen leikkurin jo käyttämä väri hylätään. Väri tallennetaan palvelimelle ja sitä käytetään kartalla, selitteessä, kalenterissa ja kameraruudukossa.

**Tilapilleri** kartan yläpuolella laskee laivaston: "1 Leikkaa · 1 Lataa · 0 Tauolla", sekä Odottaa, Telakoituu, Vika tai Kauko-ohjaus, kun jokin leikkuri on siinä tilassa.

## Leikkuun ohjaimet laivastotilassa

Kelluva palkki säilyy. Se, mikä muuttuu, on minne komento menee:

- **Aloita leikkuu:** Leikkaa-painike on aina palkissa, myös silloin kun toinen leikkuri on ulkona tai tauolla, joten voit lähettää leikkurit ulos yksi kerrallaan. Valitse alueita laivastokartalta — miltä tahansa leikkurilta — ja jokainen alue lähetetään sille leikkurille, jolle se kuuluu. Ei valintaa = valitset, mitkä leikkurit leikkaavat kaikki alueensa. Kummassakin tapauksessa valitsin tarjoaa vain leikkurit, jotka voivat aloittaa nyt — sellainen, joka jo leikkaa, on matkalla latausasemalle tai jolla on kesken jäänyt leikkuu jatkettavana, ei näy luettelossa.
- **Tauko, Jatka, Telakoi, Peru tehtävä, Tyhjennä vika:** avautuu valitsin, jossa on **vain ne leikkurit, joita toiminto juuri nyt koskee** — leikkaavat Taukoon, tauolla olevat Jatkaan, vikatilassa olevat Tyhjennä vikaan. Napauta valitaksesi, vahvista. Tauolla oleva leikkuri saa aina **Jatka**-painikkeen, jokaisella sivulla, myös toisen leikkurin leikatessa.
- Latautuvalle leikkurille, jolla on **kesken jäänyt leikkuu**, tarjotaan **Jatka**, ei koskaan Aloita leikkuu (Aloitus heittäisi loput leikkuusta pois). Telakoi on piilossa, kun leikkuri telakoituu, lataa tai on ladattu.
- **Monivaiheleikkuu** laivastotilassa: valitse alueet, aseta vaiheet, Aloita — jokainen leikkuri ajaa oman monivaiheleikkuunsa omilla alueillaan.

Jokainen laivaston lähettämä komento kirjataan sen leikkurin tapahtumalokiin: "Komento lähetetty: Tyhjennä vika (laivastovalitsin)".

## Leikkurikohtaiset välilehdet

Laivastotilassa **Kauko-ohjaus**, **Lisätiedot** ja **Asetukset** saavat yläreunaan **Leikkuri**-valitsimen, jossa on valitun sijainnin leikkurit. Valitse leikkuri, niin kaikki välilehdellä latautuu uudelleen sille: Kauko-ohjaus yhdistää socketin ja kameran uudelleen, Lisätiedot lataa jokaisen lokin ja paneelin uudelleen, Asetukset lataa leikkurikohtaiset osionsa uudelleen (Varoitukset ja virheet, Automaattilataus, Parametrit, Kartat). Sijainnin vaihto yläpalkissa täyttää valitsimet uudelleen ja siirtää jokaisen välilehden sen sijainnin leikkuriin.

## Kalenteri

Kalenteri listaa jokaisen leikkurin alueet. Valitse alueita miltä tahansa leikkurilta — jokainen ajaa omansa — tai ajasta "kaikki alueet" jokaiselle sijainnin leikkurille. Aikataulu tallennetaan leikkurikohtaisesti (yksi kopio kullekin, sidottuina yhteen), joten Ota käyttöön, Suorita nyt, Ohita ja Poista koskevat jokaisen leikkurin kopiota. Monikarttavalinnat ryhmitellään myös leikkureittain.

## Kamerat

- **Kameravalitsin:** kartan kamerassa on leikkurin pudotusvalikko — suuntaa se mihin tahansa leikkuriin.
- **Kameraruudukko:** 📷 kartalla laivastotilassa avaa jokaisen leikkurin kameran kerralla. Napauta kuvaa nähdäksesi vain sen kameran koko näytöllä (muut syötteet pysähtyvät); ⊞ Ruudukko palauttaa ruudukon ja käynnistää ne uudelleen. Jokaisella ruudulla on oma **Auto / WiFi / 4G** -yhteys (yksi asetus leikkuria kohden, sama kuin Kauko-ohjaus-välilehdellä ja Yleiskuvan kamerassa, tallennettu palvelimelle), punainen **✕** syötteen poistoon, **Pidä päällä** -kytkin (se kamera pysyy livenä sivun ollessa taustalla; muut pysähtyvät ja käynnistyvät uudelleen palatessasi), valopainike, telemetriapilleri ja leikkurin omat tehtäväpainikkeet.
- **Kodin ulkopuolella** (etälinkki, Nabu Casa) jokainen ruutu ottaa heti Toolkitin välityksen käyttöön sen sijaan, että
  yrittäisi suoraa yhteyttä, joka ei pääse tunnelin läpi (v2.1.8) — kuvat saapuvat sekunneissa, eivät puolen minuutin päästä.
- **Puhelimet:** ruudukko on pystyssä yksi sarake ja vaakasuunnassa kaksi; pyyhkäise loput. Koko näyttö on **vain vaakasuunnassa**: napauta ⛶ pystyasennossa, niin kuva näytetään sivuttain, kunnes käännät puhelimen; käännä takaisin pystyyn, niin koko näyttö päättyy.
- 4G-syötteet käyttävät leikkurin omaa dataliittymää. Toolkitin puolella ei ole rajaa — jokainen ruutu päättää itse.

## Leikkuuparametrien lähetys

**Asetukset → Lähetys** (tai yleinen Tallenna leikkuupaneelissa ilman valittuja alueita): yleiset leikkuuparametrit menevät valitsemillesi leikkureille — aluksi kaikki leikkurit ovat valittuina. **Säilytä mukautetut** jättää jokaisen leikkurin mukautetut alueet rauhaan; **Korvaa alueet** poistaa jokaisen mukautetun alueasetuksen valituilta leikkureilta. Jokaisen leikkurin kirjoitus luetaan takaisin ja vahvistetaan sen tapahtumalokissa. Aluekohtaisia asetuksia ei koskaan lähetetä: jokaisella leikkurilla on omat alueensa omalla kartallaan.

## Varoitukset ja virheet (leikkurikohtaisesti)

**Automaattinen jatkaminen pysähdyksen jälkeen** toimii nyt itsenäisesti. Vika pysäyttää leikkurin, Toolkit odottaa viiveesi, tyhjentää vian ja lähettää Jatka-komennon, enintään **Yrityksiä per vika** kertaa. Vikaluettelossa **kytket vian pois** (leikkuri odottaa silloin sinua) tai annat sille oman yritysmäärän. **Ota turvallisuuden automaattitauko käyttöön** määrää vain, pysäyttääkö Toolkit leikkurin itse, kun vika tai vastus ilmenee kesken leikkuun. Jokainen vika kirjataan nimeltä kytkimistä riippumatta, ja mukana on se, mitä Toolkit teki.
