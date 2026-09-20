🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · **🇫🇮 Suomi** · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt)

# Leikkurisi Home Assistantissa

Kaksi eri asiaa jakaa täällä nimen ”Home Assistant”, ja on hyvä tietää, kumman
haluat:

| | Mikä se on |
|---|---|
| **[Sovellus (lisäosa)](Install-Home-Assistant-fi)** | Koko Toolkitin ohjauspaneeli, joka pyörii Home Assistant -koneellasi. |
| **Tämä sivu** | Julkaisee leikkurisi **Home Assistantiin** laitteena, jonka entiteeteillä voit automatisoida. |

Ne toimivat yhdessä, ja voit ajaa kumman tahansa yksinäänkin. Tämä sivu käsittelee jälkimmäistä.

---

## Mitä saat

Laitteen, jossa on noin **70 entiteettiä**: akku, tila ja virheet, RTK-paikannus, tarkkuus, satelliitit
ja korjauksen ikä, WiFi tai 4G signaalin voimakkuuden kera, leikkuukorkeus, terien ja ajon nopeus, leikkuukerran
pinta-ala, aika ja edistyminen, elinaikaiset kokonaismäärät, karttaluettelo, laiteohjelmisto- ja sarjanumerot.

**RTK fix** on Toolkitin tuomio, ei raaka lippu: leikkurin paikannuslippu, jota RTK-vastaanottimen oma tuore lukema nostaa, kun se sanoo Kiinnitetty tai Kelluva — sama arvo, jota tarkkuusvalvonta arvioi (v2.2.2). Raaka lippu on edelleen saatavilla nimellä **Position quality**.

Kaksi hyödyllisintä ovat **Nykyinen alue** ja **Nykyinen käytävä**. Leikkuri ei ilmoita kumpaakaan —
Toolkit päättelee ne sijainnistaan karttaasi vasten. Siellä missä alueet menevät päällekkäin, Nykyinen alue on se alue, jota parhaillaan leikataan — alue, jonka käynnissä oleva leikkuu valitsi eikä ole vielä saanut valmiiksi — ei mikä tahansa monikulmio, jonka sisällä leikkuri sattuu olemaan. **Latausaseman käytävässä** -tilan syttyminen on
siisti autotallin oven avaaja, paljon parempi kuin pelkän tilan arvailu.

**Ohjauksen** kytkeminen päälle (oletuksena pois) lisää: Latausasemalle, Latausasemalle ja peru tehtävä, Peru tehtävä, Kuittaa vika,
Itsetesti, WiFi/4G-kytkin, Valot-kytkin, leikkuukorkeuden säädin ja ajopainikkeet. **Tehdasasetusten palautusta ei koskaan tarjota.**

> Versiosta v1.50.2 alkaen ei ole erillistä kameraentiteettiä eikä Kamera-kytkintä — livekamera on
> ohjauspaneelin kauko-ohjauskortissa (Toolkitin oma Kauko-ohjaus-välilehti, upotettuna alle). Jos sinulla oli vanha
> kameraentiteetti, päivitys poistaa sen puolestasi.

---

## Tarvitset MQTT-välittäjän

Home Assistant keskustelee tällaisten laitteiden kanssa MQTT:n yli, joten tarvitset välittäjän. Tavallinen valinta on
**Mosquitto broker** -sovellus, joka asennetaan Home Assistantin sovelluskaupasta samalla tavalla kuin mikä tahansa muu sovellus.
Merkitse muistiin sille antamasi käyttäjätunnus ja salasana.

---

## Käyttöönotto

**Asetukset → Home Assistant** Toolkitissa.

1. Kytke päälle **Julkaise Home Assistantiin**.
2. Täytä välittäjäsi osoite, portti, käyttäjätunnus ja salasana.
3. Valinnaisesti rastita **Salli Home Assistantin ohjata leikkuria**. Jätä pois, jos haluat vain
   lukemat — pois päältä painikkeita ja kytkimiä ei julkaista lainkaan.
4. Paina **Tallenna**.

Jo pelkästään tämä tuo sinulle laitteen ja sen entiteetit: Home Assistant löytää ne itse, eikä
YAML:ia tarvitse kirjoittaa.

### Anna Toolkitin hoitaa loput

Saman paneelin yläosassa on **Määritä Home Assistant**. Liitä pääsytunnus (access token), paina painiketta,
ja se:

- **asentaa ja käynnistää Mosquitto-välittäjän** ja luo sen kirjautumistunnukset — et tarvitse yllä olevaa
  ”Tarvitset MQTT-välittäjän” -vaihetta lainkaan
- lisää **MQTT-integraation** Home Assistantiin
- sijoittaa leikkurin **Nurmikko**-alueelle
- rakentaa leikkurille **ohjausnäkymän**

Se **tarkistaa ensin, mitä sinulla jo on** ja listaa sen, ja tekee vain sen mikä puuttuu — joten sen
painaminen uudelleen toimivassa asennuksessa kestää sekunteja. Jokainen vaihe näyttää **jäljellä olevan ajan**, ja työ
pyörii itse Toolkitissa: voit poistua sivulta, vaihtaa välilehteä tai ladata sivun uudelleen, ja se jatkaa. 
Raspberry Pillä ensimmäinen ajo kestää muutaman minuutin, lähes kokonaan välittäjän asentamiseen.

**Tunnuksen hankkiminen:** Home Assistantissa napsauta käyttäjänimeäsi sivupalkin alalaidassa, avaa
**Suojaus (Security)** -välilehti, vieritä kohtaan **Long-lived access tokens** ja napsauta **Create Token**. Kopioi se
ja liitä Toolkitiin. Se tallennetaan vain omalle koneellesi.

**Osoitteen** voi jättää tyhjäksi — silloin käytetään osoitetta `homeassistant.local` portissa `8123`. Kirjoita sen sijaan IP-osoite, jos
tuo nimi ei selviä verkossasi. Sinun ei tarvitse selvittää, käyttääkö se HTTPS:ää —
Toolkit kokeilee molempia ja pitää sen, joka vastaa.

Paina painiketta uudelleen milloin haluat. Se **päivittää** sen, mikä jo on paikallaan, sen sijaan että tekisi
kopioita, joten se on turvallista ajaa uudelleen päivityksen jälkeen — ja jos sinulla on useita leikkureita, jokainen saa
oman ohjausnäkymänsä, leikkurin mukaan nimettynä.

---

## Ohjausnäkymä, jonka se rakentaa

Anturit, ohjaimet ja — ylimpänä — Toolkitin **Kauko-ohjaus-välilehti itse**: livekamera, jonka
päällä on ohjaussauva, ajaessa tärkeä telemetria, valot sekä samat
leikkuukorkeuden ja terien säätimet, jotka saat Toolkitissa. Latausasemalle ja Peruuta toimivat ajon aikana,
ja **Pysäytä** poistuu kauko-ohjauksesta sen sijaan että jättäisi leikkurin siihen.

> ### ⚠️ Terät ja kamera
> Kuten Toolkitissa, kauko-ajo avautuu vain silloin kun livekameran kuva saapuu,
> ja terät pysähtyvät itsestään, jos kuva loppuu. Katso
> **[Turvallisuus ja vastuuvapaus](Safety-and-Disclaimer-fi)**.

### Jos tavoitat Home Assistantin HTTPS:n yli

Selain ei näytä `http`-sivua `https`-sivun sisällä — sitä ei voi kiertää, eikä
mikään asetus muuta sitä. Joten kun Home Assistantisi on julkaistu `https`:n yli (DDNS-nimi,
käänteinen välityspalvelin, Nabu Casa), kauko-ohjauskortti käyttää **kodin ulkopuolista linkkiäsi**, joka on
`https`. Toolkit päättelee tämän itse kysymällä Home Assistantilta, miten siihen otetaan yhteys.

Jos **Kodin ulkopuolinen käyttö** on pois päältä, ei ole `https`-osoitetta käytettäväksi, joten kortti jätetään pois
ja käyttöönottoraportti kertoo miksi. Kaikki muu — anturit, painikkeet, leikkuukorkeus —
toimii edelleen. Kytke kodin ulkopuolinen käyttö takaisin päälle, niin kortti palaa itsestään.

---

## Puhelinilmoitukset

Kun **Julkaise Home Assistantiin** on päällä, Toolkit lähettää leikkurin jokaisen liikkeen push-ilmoituksena puhelimesi Home Assistant -sovellukseen: leikkuu aloitettu, saapui leikkuuseen valitulle alueelle ja aloitti sen leikkuun (alueita, joiden läpi se vain ajaa matkalla, ei ilmoiteta), alue valmis, etenemisen välietapit, leikkuu valmis kokonaismäärineen, palaa latausasemalle, takaisin latausasemalla, täyteen ladattu, keskeytetty, virheet vian nimellä, jumissa, nostettu, ei yhteyttä — sekä sen, mitä Toolkit itse teki (ajastettu käynnistys, automaattinen jatkaminen, RTK- tai yhteysvartijan tauko, latausasemalle akun ollessa vähissä, turvapysäytys). Jokainen viesti nimeää leikkurin, joten laivaston viesti kuuluu ”Johnny 5: takaisin latausasemalla, lataa (62%)”.

Ne kulkevat Home Assistantin itsensä kautta jokaiseen puhelimeen, jossa on Home Assistant Companion -sovellus (lisäosassa käyttötunnusta ei tarvita). Kohdassa **Asetukset → Home Assistant → Puhelinilmoitukset** valitset puhelimet, kytket neljä tapahtumaryhmää päälle tai pois, asetat etenemisen välietapit ja täyteen ladatun tason ja painat **Lähetä testi-ilmoitus** nähdäksesi tarkalleen, mitä Home Assistant vastasi.

**Jokaisella ilmoituksella on oma kytkimensä** (v2.2.0). **Valitse ilmoitukset…** avaa täyden listan niistä 66 viestistä, jotka Toolkit voi lähettää — yksi rivi viestiä kohti, ei vain neljää ryhmää — kussakin päälle/pois-kytkin, tarkka teksti, jonka puhelin näyttää, ja **Testaa**-painike, joka lähettää sen yhden viestin puhelimiisi heti. Kaikki päälle / Kaikki pois ryhmittäin, Oletukset ja hakukenttä; painikkeen vieressä oleva lukumäärä kertoo, kuinka moni on päällä. Se on yksi lista koko tilille, tallennettuna Toolkitiin, joten jokainen selain näkee saman. Viesti lähetetään vain, kun Push-ilmoitukset on päällä, sen ryhmä on päällä ja sen oma kytkin on päällä; tapahtumaentiteetti laukeaa silti jokaisesta tapahtumasta. Viestit, niiden toimintopainikkeet ja esimerkkitekstit saapuvat Asetuksissa valitulla kielellä. Painikkeet **Keskeytä, Jatka, Latausasemalle, Peruuta tehtävä ja Kuittaa virhe** ovat ilmoituksessa ja käyttävät samaa komentoreittiä kuin kojelaudan painikkeet, joten ne vaativat asetuksen **Salli Home Assistantin ohjata leikkuria**. Jokainen tapahtuma laukaisee myös Home Assistantin **tapahtumaentiteetin** leikkuria kohti omille automaatioillesi ja kaiutinkuulutuksillesi.

Myös leikkurin omat viestit lähetetään — sade havaittu, latausongelma, geoaidan lukitus, uusi laiteohjelmisto, sen oma ajastettu käynnistys, latausasemalla virheen vuoksi — jokainen omalla rivillään listassa, siinä ryhmässä, johon se kuuluu.

Ilmoitukset eivät riipu tapahtumalokista: ne lähetetään, vaikka ”Kirjaa tapahtumat” olisi pois päältä.

---

## Alusta uudelleen — Tyhjennä tiedot

Määrityksen vieressä on **Tyhjennä tiedot**. Se poistaa kaiken, minkä Toolkit lisäsi Home Assistantiin — MQTT-
integraation, tämän leikkurin ohjausnäkymän (ja sen vanhan kameraentiteetin, jos sinulla on yhä sellainen), Nurmikko-alueen, luomansa kirjautumistunnukset ja
Mosquitto-lisäosan — ja tyhjentää sitten välittäjän asetukset, osoitteen ja tunnuksen, jotka on tallennettu koneellesi. Se kysyy
ensin ja listaa tarkalleen, mitä se poistaa.

Leikkuriisi, sen karttoihin ja historiaan ei koskaan kosketa, eikä mihinkään muuhun Home Assistantissa
kosketa. Yhdistä leikkuri ennen käyttöä, jos haluat myös ohjausnäkymän poistetuksi — ne
on nimetty tietyn leikkurin mukaan, joten se löytää ne vain kun leikkuri on yhdistettynä.

## Ongelmia?

**”Home Assistant already has an MQTT integration…”** — Home Assistant sallii vain yhden MQTT-
integraation, eikä yksikään leikkurisi entiteeteistä saapunut sen kautta joka sillä on, joten se osoittaa
eri välittäjään. Poista se kohdasta **Settings → Devices & Services → MQTT** ja paina Määritä uudelleen.
Jos kytkit syötteen juuri päälle, odota muutama sekunti ja yritä ensin uudelleen.

**Home Assistantissa ei näy mitään** — tarkista, että **Julkaise Home Assistantiin** on päällä ja paneeli
sanoo yhdistetyksi. Välittäjän osoite, käyttäjätunnus ja salasana ovat tavallisimmat syylliset.

**Painikkeet ja kytkimet puuttuvat** — **Salli Home Assistantin ohjata leikkuria** on pois.
Pois päältä niitä ei julkaista lainkaan, joten Home Assistantissa ei ole mitään löydettävää.

**”Home Assistant rejected the token”** — tunnukset voidaan mitätöidä eivätkä ne selviä joistakin palautuksista.
Luo uusi ja liitä se uudelleen.

**”Not connected. Check the address, port, username and password.”** — yleensä välittäjän kirjautumistunnukset on
poistettu Home Assistantista. Paina **Määritä Home Assistant** uudelleen: se huomaa, ettei kirjautuminen enää
toimi, luo uuden ja yhdistää uudelleen. Omaan välittäjääsi ei koskaan kosketa.

Lisää kohdassa **[Vianmääritys](Troubleshooting-fi)**.
